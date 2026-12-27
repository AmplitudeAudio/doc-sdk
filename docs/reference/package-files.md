---
title: Package Files
description: Reference for the Amplitude package file format (.ampk).
diataxis: reference
---

The `.ampk` format is Amplitude's package file format for distributing project assets. This reference documents the file structure, compression options, and runtime usage.

## Overview

An `.ampk` file is a single binary archive that contains a compiled Amplitude project. It allows games to ship audio assets as one file instead of thousands of individual files.

| Feature | Description |
|---------|-------------|
| **Format** | Binary archive with index |
| **Compression** | None or LZ4 |
| **Block size** | Configurable for LZ4 (default 64 KB) |
| **Seeking** | Random access via index |
| **Platform** | All supported platforms |

## Creating Packages

Use the [`ampk`](cli-tools.md#ampk) CLI tool:

```bash
# Uncompressed (fastest loading)
ampk ./my_project/build/ output.ampk

# LZ4 compressed (smaller file)
ampk -c 1 -s 128 ./my_project/build/ output.ampk
```

The package holds the files at the root of the project, like the engine configurations and the buses, and the ones of these directories, which must all exist: `attenuators`, `collections`, `data`, `effects`, `events`, `pipelines`, `rtpc`, `soundbanks`, `sounds`, `switch_containers`, and `switches`.

## File Structure

All the values are in little-endian:

```
Header
├── Magic number (4 bytes): "AMPK"
├── Version (2 bytes)
├── Compression mode (1 byte)
└── Item count (8 bytes)

Index, for each item
├── Path length (4 bytes), then the path in UTF-8
├── Offset in the data (8 bytes)
├── Size (8 bytes)
├── Compression block size (8 bytes), 0 without compression
├── Chunk count (8 bytes)
└── For each chunk: offset, size, compressed size (8 bytes each)

Data
├── Item 1
├── Item 2
└── ...
```

The paths are relative to the project, with `/` separators.

## Runtime Loading

At runtime, use `PackageFileSystem` to load assets from an `.ampk` file:

```cpp
// Create a package file system
auto packageFs = AmSharedPtr<PackageFileSystem, eMemoryPoolKind_IO>::Make();

// Tell it how to read the .ampk file itself — here, from local disk.
// This must be set before SetBasePath(), which resolves the path through it.
packageFs->SetPlatformFileSystem<DiskFileSystem>();
packageFs->SetBasePath(AM_OS_STRING("assets/audio.ampk"));

packageFs->StartOpenFileSystem();
while (!packageFs->TryFinalizeOpenFileSystem())
    Thread::Sleep(1);

// Set it as the engine's file system
amEngine->SetFileSystem(packageFs);
```

`SetPlatformFileSystem()` has a second overload that takes an already-constructed `std::shared_ptr<FileSystem>` instead of constructing one in place — useful if you need to configure that file system further before handing it over, or want to reuse one you already have.

The engine will then load all assets (sound banks, configs, etc.) from the package transparently.

## Compression Modes

| Mode | Value | Ratio | Decompression Speed |
|------|-------|-------|---------------------|
| Uncompressed | `0` | 1.0 | N/A (direct read) |
| LZ4 | `1` | ~2.0–3.0× | Very fast |

LZ4 is recommended for mobile and console builds where storage space is limited. Desktop builds may prefer uncompressed packages for the fastest possible load times on SSDs.

## Best Practices

- **Group projects by platform**: Create separate packages for each platform if asset sets differ.
- **Use uncompressed for streaming**: LZ4 decompression adds a small CPU cost; uncompressed is better for streamed music.

## Next Steps

- Review the [`ampk` CLI tool reference](cli-tools.md#ampk).
- Explore the [PackageFileSystem API Reference](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_package_file_system.md).
