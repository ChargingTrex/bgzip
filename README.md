# bgzip

Pure-Blood RFC 1952 `gzip` compressor, decompressor, and CLI — featuring RFC 1951 DEFLATE/INFLATE and CRC32 with zero FFI.

## Packages

- **`pkg/gzip`** — Pure-Blood library implementing:
  - CRC32 (`crc32.blood`)
  - RFC 1951 DEFLATE compression (`deflate.blood`, levels 0–9)
  - RFC 1951 INFLATE decompression (`inflate.blood`)
  - RFC 1952 gzip framing, multi-member streams, and inspection (`gzip.blood`)
  - Unit & round-trip tests (`gzip_tests.blood`)
- **`apps/bgzip`** — Drop-in gzip-compatible CLI (`main.blood`, `bgzip_tests.blood`) built on `pkg/gzip`.

## Build & Test

```sh
blood test
blood lint
blood build
```

## CLI Usage

```sh
bgzip [OPTIONS] FILE...
```

### Options

| Flag | Description |
| --- | --- |
| `-d`, `--decompress` | Decompress `.gz` files |
| `-t`, `--test` | Test compressed file integrity |
| `-l`, `--list` | List compressed/uncompressed sizes, compression ratio, member count, and filename |
| `-k`, `--keep` | Keep input files (do not delete after compress/decompress) |
| `-f`, `--force` | Overwrite existing output files |
| `-o`, `--output PATH` | Write output to `PATH` (single input file) |
| `-0` .. `-9` | Compression level (`0` = stored, `1` = fast, `6` = default, `9` = best) |
| `-h`, `--help` | Show help message |

### Examples

```sh
# Compress a file (keeps original)
bgzip -k notes.txt

# Compress at maximum level to an explicit path
bgzip -9 -f -o notes.txt.gz notes.txt

# Test archive integrity
bgzip -t notes.txt.gz

# List archive metadata
bgzip -l notes.txt.gz

# Decompress a file (keeps .gz archive)
bgzip -d -k notes.txt.gz
```

## License

MIT License — see [LICENSE](LICENSE).
