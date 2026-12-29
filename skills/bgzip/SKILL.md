---
name: bgzip
description: Build, test, lint, and use the pure-Blood RFC 1952 bgzip CLI and pkg/gzip library.
---

# bgzip

Pure-Blood RFC 1952 `gzip` + RFC 1951 DEFLATE/INFLATE + CRC32 library (`pkg/gzip`) and CLI (`apps/bgzip`) with zero FFI.

## Workspace Layout

- `pkg/gzip/` — Library package (`crc32.blood`, `deflate.blood`, `inflate.blood`, `gzip.blood`, `gzip_tests.blood`)
- `apps/bgzip/` — CLI package (`main.blood`, `bgzip_tests.blood`)

## Development Commands

Run from the `bgzip/` directory:

```sh
blood test
blood lint
blood build
```

## CLI Usage

```sh
bgzip [OPTIONS] FILE...
```

- `-d`, `--decompress` — Decompress `.gz` files
- `-t`, `--test` — Test archive integrity
- `-l`, `--list` — List compressed/uncompressed sizes, ratio, members, and name
- `-k`, `--keep` — Keep input files
- `-f`, `--force` — Overwrite existing output files
- `-o`, `--output PATH` — Write output to `PATH` (single input file)
- `-0` .. `-9` — Compression level (`0` stored, `1` fast, `6` default, `9` best)
- `-h`, `--help` — Print help
