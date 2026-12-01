# Convert images tool

A command-line tool for batch image conversion and optimization. It exports WebP and AVIF versions from a source folder, with parallel processing and a cache that skips unchanged files.

## What it does

- Converts images from the `images/` folder, including subfolders.
- Exports WebP and AVIF with configurable quality and width.
- Processes files in parallel with a configurable worker count.
- Skips unchanged files using a cache.
- Reports duration, savings, and file count.
- Supports JPG, JPEG, PNG, TIFF, BMP, WebP, and GIF as inputs.

## Requirements

Node.js 20.9 or later and npm.

## Install

```bash
npm ci
npm run ci -- --help
```

## Usage

Place source images in `images/`, then run the interactive menu:

```bash
npm run ci
```

Arguments can be passed after `--`:

```bash
npm run ci -- [prefix] [options]
```

Examples:

```bash
# Custom WebP quality
npm run ci -- -w 90

# Disable AVIF and limit width
npm run ci -- -n -W 1500

# Eight workers
npm run ci -- -c 8

# Prefix plus options
npm run ci -- vacation -w 85 -a 60 -W 1920
```

Output is written to `optimized/`, preserving the source folder structure. Source and output folders are ignored by Git.

## Options

| Short | Long | Default | Purpose |
|---|---|---|---|
| `-w N` | `--webp-quality N` | 82 | WebP quality, 0 to 100 |
| `-a N` | `--avif-quality N` | 50 | AVIF quality, 0 to 100 |
| `-W N` | `--width N` | 2000 | Maximum width in pixels |
| `-n` | `--no-webp` | | Disable WebP output |
| `-A` | `--no-avif` | | Disable AVIF output |
| `-c N` | `--concurrency N` | 4 | Parallel workers |
| `-h` | `--help` | | Show help |

## License

No license file is included in this repository.
