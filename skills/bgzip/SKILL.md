---
name: bgzip
description: Build, test, lint, and use the pure-Blood RFC 1952 bgzip CLI and pkg/gzip library.
---

# bgzip

Pure-Blood RFC 1952 `gzip` + RFC 1951 DEFLATE/INFLATE + slice-by-4 CRC-32 library (`pkg/gzip`) and CLI (`apps/bgzip`) with zero FFI.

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
bgzip [OPTIONS] [FILE...]
```

Supports bundled short flags (e.g., `-dk`, `-dc`, `-kf9`, `-kv`, `-tf`, `-rkf`) and binary stdin/stdout when no files or `-` are given:

- `-c`, `--stdout`, `--to-stdout` — Write output to stdout, keeping input files
- `-d`, `--decompress`, `--uncompress` — Decompress compressed files
- `-f`, `--force` — Overwrite existing output files
- `-k`, `--keep` — Keep input files
- `-l`, `--list` — List compressed/uncompressed sizes, ratio, members, and name
- `-n`, `--no-name` — Omit FNAME and zero mtime
- `-N`, `--name` — Save original filename and mtime (default)
- `-o`, `--output PATH` — Write output to `PATH` (single input file)
- `-q`, `--quiet` — Suppress non-fatal messages and warnings
- `-r`, `--recursive` — Operate recursively on directories
- `-S`, `--suffix SUF` — Use suffix `SUF` instead of `.gz`
- `-t`, `--test` — Test archive integrity
- `-v`, `--verbose` — Print compression ratio per file to stderr
- `-0` .. `-9` — Compression level (`0` stored, `1` fast, `6` default, `9` best)
- `--fast` / `--best` — Aliases for `-1` / `-9`
- `-V`, `--version` — Print `bgzip 0.1.0 (pure Blood 0.0.26)`
- `-h`, `--help` — Print help
- `--` — End of options

## GNU `gzip` Parity & Performance

Covers ~85% of everyday GNU `gzip` workflows (remaining gaps: dynamic Huffman encoding, parallel block compression, `-a`/`--ascii`, `-L`/`--license`, `--rsyncable`).

Median of 3 runs on a 2,640,672-byte Blood source corpus in `blood-toolchain` (`gzip 1.12` vs `blood build -o /tmp/bgzip_bench`):

- `-1`: **24 ms** (864,468 B) vs GNU `gzip -1`: 31 ms (751,266 B) — **1.29x faster**
- `-6`: **37 ms** (741,064 B) vs GNU `gzip -6`: 78 ms (601,920 B) — **2.11x faster**
- `-d` (`gnu6.gz`): **14 ms** vs GNU `gzip -d`: 16 ms — **1.14x faster**
- `-d` (`blood6.gz`): **14 ms**
