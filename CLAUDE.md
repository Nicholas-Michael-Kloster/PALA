# PALA — operational reference for coding agents

PALA is a deleted-file recovery tool that writes recovered output without modifying the source image or device. It scans disk images and raw block devices for file signatures and can also use filesystem metadata through Sleuth Kit, NTFS cluster runs, and FAT32 deleted entries.

The authoritative operator guide is `docs/operations.md`; `README.md` is the compact project overview.

## Build and verify

```sh
cargo fmt --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked
cargo build --release --locked
python3 tests/test_pala.py
```

Binary: `target/release/pala`

## Safe recovery rules

- Stop writes to the source. Do not modify an image while PALA has it mapped.
- Put recovered output on a different physical device from a raw source device.
- A normal run needs an empty output directory; PALA never overwrites recovered files.
- Use `--resume` only with the original source and output directory.
- Do not use `--allow-same-device` during ordinary recovery. It explicitly permits destructive output placement.
- Recovered files may contain sensitive or hostile content. Protect output and validate files before opening them.

On Unix, new output directories are `0700`; recovered files and checkpoints are `0600`.

## CLI

```sh
pala <source> <output_dir> [options]
```

Common commands:

```sh
# List canonical type names
pala --list

# Carve selected types from an image
pala disk.img /media/usb/recovered/ -t jpeg,png,pdf

# Write JSON to stdout, not to an automatic findings.json file
pala disk.img /media/usb/recovered/ -q --json --meta > findings.json

# Use Sleuth Kit deleted-inode recovery first (requires fls and icat)
pala disk.img /media/usb/recovered/ --filesystem=auto

# Resume an interrupted run
pala disk.img /media/usb/recovered/ --resume
```

Important options:

| Option | Purpose |
|---|---|
| `-t, --types <csv>` | Restrict signature names |
| `-c, --corpus <path>` | Load a PALA v1 custom signature corpus |
| `--min-size <bytes>` | Global minimum output size |
| `--max-size <bytes>` | Override per-type carve window and per-member ZIP limit |
| `-n, --count <n>` | Stop after N recoveries in this invocation |
| `--align <bytes>` | Require aligned signature offsets |
| `--triage-mode <mode>` | Use a signature preset; no AI service is called |
| `--skip-high-entropy` | Skip findings starting in sectors above entropy 7.5 |
| `--container-depth` | Extract ZIP-based members with resource limits |
| `--frag-gap <bytes>` | Permit zero-filled gaps during fragment merging |
| `--degraded[=ms]` | Delay raw-device reads after bad sectors; default 1 ms |
| `--no-fat32-stage2` | Disable FAT32 deleted-entry post-processing |
| `-V, --version` | Print version |

Run `pala --help` for the complete interface.

## Recovery phases

1. Optional Sleuth Kit deleted-inode recovery (`--filesystem`).
2. Signature carving with validation, boundary parsing, deduplication, and limited fragment merging.
3. NTFS non-resident cluster-run recovery for regular image files.
4. FAT32 deleted-entry recovery for regular image files.
5. Optional one-level ZIP member extraction for regular image files.

Raw devices use 256 MiB windows with 64 MiB overlap. NTFS, FAT32, and ZIP post-processing currently run only for regular image files.

## JSON findings

`--json` writes one report to stdout. Diagnostics go to stderr.

Each finding can contain:

```json
{
  "offset": 4096,
  "type": "jpeg",
  "extension": "jpg",
  "description": "JPEG Image",
  "size": 524288,
  "path": "/media/usb/recovered/jpg_0001.jpg",
  "truncated": false,
  "quality": "complete",
  "sha256": "…",
  "meta": {}
}
```

`quality` is `complete`, `partial`, or `fragmented`. Finding `source` values identify `inode:`, `mft:`, `fat32:`, or `zip:` recovery; it is omitted for ordinary signature hits. `sha256` covers recovered bytes and does not prove fidelity unless compared with a trusted original hash.

## Custom signatures

The PALA v1 binary corpus format is specified in `src/corpus.rs`. `README.md` contains a Python builder example.

Corpus extensions must be 1–16 ASCII letters, digits, hyphens, or underscores. Empty magic, invalid flags, implausible record counts, inconsistent sizes, trailing bytes, and fields exceeding the format's `u8` lengths are rejected.

## Recovery limits

- Overwritten data cannot be recovered.
- Encrypted content is detected but not decrypted.
- Arbitrary fragmented files and original directory structures are not guaranteed.
- Formats without reliable boundaries may include trailing data or be truncated.
- FAT32 prediction and fragment merging can produce imperfect assemblies; review `quality` and validate content.

When reporting a problem, include `pala --version`, the operating system, command, stderr, source type, and relevant JSON summary. Do not share sensitive disk images or recovered secrets.
