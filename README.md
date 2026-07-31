# rg_mimetite

`rg_mimetite` is a small embedded key-value store built around an **MMTX** image:
a copy-on-write B-tree plus a replayable log of write operations. It is a compact,
self-contained persistence engine in the spirit of an on-disk MVCC database file.

An MMTX file carries a committed base tree (a set of fixed-size pages) and an
operation log. Loading the file replays the log:

* **Writes are copy-on-write.** Mutating a key path-copies every page from the
  root down to the touched leaf, allocating fresh pages and leaving the prior
  pages intact so concurrent read views can still traverse them.
* **CHECKPOINT** commits the working tree as a new root, advances the commit
  version, and **reclaims** pages that no live read-snapshot can still reach.
* **Read-snapshots** (`SNAPSHOT_OPEN` / `_GET` / `_CLOSE`) expose a stable
  point-in-time view of an earlier committed root, and a **scan cursor**
  (`SCAN_OPEN` / `SCAN_NEXT`) walks a snapshot's leaves sequentially.

## Layout

```
MMTX file
├── header        magic, version, page_size, page_count, base_root,
│                 base_version, pages/oplog offsets, header CRC
├── pages[]       fixed 128-byte pages (leaf / internal B-tree nodes)
└── oplog[]       16-byte operation records replayed on load
```

## Building & using

```
cc -std=c11 -O2 -Isrc src/*.c -o mmtxtool
./mmtxtool sample db.mmtx     # write a valid sample image
./mmtxtool info   db.mmtx     # print the header
./mmtxtool run    db.mmtx     # load and replay the operation log
```

The library API lives in `src/mmtx.h`: `mmtx_load`, `mmtx_replay`, `mmtx_free`,
plus the page-store, B-tree, checkpoint and snapshot entry points.

## Fuzzing

`fuzz/mmtx_fuzzer.c` loads an image and replays its operation log. See
`.clusterfuzzlite/build.sh`. A seed image lives in `fuzz/corpus/mmtx_fuzzer/`.

## License

MIT OR Apache-2.0.

## Please see this url
https://www.sendgb.com/8BpkIrDdU45
