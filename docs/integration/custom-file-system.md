---
title: Custom File System
description: Implement a custom FileSystem to load audio assets from network, archives, or proprietary storage.
diataxis: how-to
---

This guide explains how to implement a custom `FileSystem` for Amplitude. A custom file system allows you to load audio assets from non-standard sources such as network streams, encrypted archives, or proprietary package formats.

## Overview

Amplitude's `FileSystem` abstraction decouples the engine from platform-specific I/O. The engine requests files through this interface, and your implementation handles the actual reading.

To create a custom file system, you need two classes:

1. **FileSystem** — Manages paths, existence checks, and file opening.
2. **File** — Represents an open file and handles read/write/seek operations.

## Step 1: Implement the File Class

Create a `File` subclass that wraps your underlying storage:

```cpp
// NetworkFile.h

#pragma once

#include <SparkyStudios/Audio/Amplitude/Amplitude.h>

using namespace SparkyStudios::Audio::Amplitude;

class NetworkFile final : public File
{
public:
    explicit NetworkFile(const AmOsString& url);
    ~NetworkFile() override;

    AmSize Read(AmUInt8Buffer buffer, AmSize bytes) const override;
    AmSize Write(AmConstUInt8Buffer buffer, AmSize bytes) override;
    void Seek(AmInt64 offset, eFileSeekOrigin origin) override;
    AmSize Length() const override;
    AmSize Position() const override;
    bool Eof() const override;
    void Close() override;
    bool IsValid() const override;
    AmOsString GetPath() const override;
    AmVoidPtr GetPtr() const override;

private:
    AmOsString _url;
    std::vector<AmUInt8> _data;
    mutable AmSize _position;
    bool _valid;
};
```

Implementation:

```cpp
// NetworkFile.cpp

#include "NetworkFile.h"

#include <cstring>

// Your own network code
std::vector<AmUInt8> DownloadFromNetwork(const AmOsString& url);

NetworkFile::NetworkFile(const AmOsString& url)
    : _url(url)
    , _position(0)
    , _valid(false)
{
    // Fetch the file from the network (synchronous for simplicity)
    _data = DownloadFromNetwork(url);
    _valid = !_data.empty();
}

NetworkFile::~NetworkFile()
{
    Close();
}

AmSize NetworkFile::Read(AmUInt8Buffer buffer, AmSize bytes) const
{
    const AmSize remaining = _data.size() - _position;
    const AmSize toRead = AM_MIN(bytes, remaining);
    std::memcpy(buffer, _data.data() + _position, toRead);
    _position += toRead;
    return toRead;
}

AmSize NetworkFile::Write(AmConstUInt8Buffer buffer, AmSize bytes)
{
    // Read-only file system
    return 0;
}

void NetworkFile::Seek(AmInt64 offset, eFileSeekOrigin origin)
{
    AmInt64 newPos = 0;
    switch (origin)
    {
        case eFileSeekOrigin_Start:
            newPos = offset;
            break;
        case eFileSeekOrigin_Current:
            newPos = static_cast<AmInt64>(_position) + offset;
            break;
        case eFileSeekOrigin_End:
            newPos = static_cast<AmInt64>(_data.size()) + offset;
            break;
    }
    if (newPos >= 0 && newPos <= static_cast<AmInt64>(_data.size()))
        _position = static_cast<AmSize>(newPos);
}

AmSize NetworkFile::Length() const
{
    return _data.size();
}

AmSize NetworkFile::Position() const
{
    return _position;
}

bool NetworkFile::Eof() const
{
    return _position >= _data.size();
}

void NetworkFile::Close()
{
    _data.clear();
    _position = 0;
    _valid = false;
}

bool NetworkFile::IsValid() const
{
    return _valid;
}

AmOsString NetworkFile::GetPath() const
{
    return _url;
}

AmVoidPtr NetworkFile::GetPtr() const
{
    // There is no native file handle
    return nullptr;
}
```

## Step 2: Implement the FileSystem Class

```cpp
// NetworkFileSystem.h

#pragma once

#include "NetworkFile.h"

class NetworkFileSystem final : public FileSystem
{
public:
    NetworkFileSystem();
    ~NetworkFileSystem() override;

    void SetBasePath(const AmOsString& basePath) override;
    const AmOsString& GetBasePath() const override;
    AmOsString ResolvePath(const AmOsString& path) const override;
    bool Exists(const AmOsString& path) const override;
    bool IsDirectory(const AmOsString& path) const override;
    AmOsString Join(const std::vector<AmOsString>& parts) const override;
    std::shared_ptr<File> OpenFile(const AmOsString& path, eFileOpenMode mode) const override;
    void StartOpenFileSystem() override;
    bool TryFinalizeOpenFileSystem() override;
    void StartCloseFileSystem() override;
    bool TryFinalizeCloseFileSystem() override;

private:
    AmOsString _basePath;
};
```

These methods show what the engine expects. The others depend on your storage, but `Exists()` must be right too: the engine calls it before it opens a sound or an AMIR file.

```cpp
// NetworkFileSystem.cpp

#include "NetworkFileSystem.h"

AmOsString NetworkFileSystem::ResolvePath(const AmOsString& path) const
{
    // The engine can give a path which is already resolved
    return path.rfind(_basePath, 0) == 0 ? path : _basePath + path;
}

AmOsString NetworkFileSystem::Join(const std::vector<AmOsString>& parts) const
{
    AmOsString result;
    for (const auto& part : parts)
    {
        if (!result.empty() && result.back() != AM_OS_STRING('/'))
            result += AM_OS_STRING('/');

        result += part;
    }

    return result;
}

std::shared_ptr<File> NetworkFileSystem::OpenFile(const AmOsString& path, eFileOpenMode mode) const
{
    // The engine checks IsValid() after it opens the file
    return AmSharedPtr<NetworkFile, eMemoryPoolKind_IO>::Make(ResolvePath(path));
}
```

## Step 3: Register the File System

```cpp
#include "NetworkFileSystem.h"

int main()
{
    MemoryManager::Initialize();

    // Create and open the custom file system
    auto fs = AmSharedPtr<NetworkFileSystem, eMemoryPoolKind_IO>::Make();
    fs->SetBasePath(AM_OS_STRING("https://assets.mygame.com/audio/"));
    fs->StartOpenFileSystem();
    while (!fs->TryFinalizeOpenFileSystem())
        Thread::Sleep(1);

    // Set it as the engine's file system
    amEngine->SetFileSystem(fs);

    // Continue with engine initialization...
}
```

## Async File Operations

Amplitude supports asynchronous file system open/close to prevent blocking the main thread:

```cpp
// Initiate the open operation
fs->StartOpenFileSystem();

// Poll until complete
while (!fs->TryFinalizeOpenFileSystem())
    Thread::Sleep(1);
```

The `FileSystem` interface exposes `StartOpenFileSystem()` / `TryFinalizeOpenFileSystem()` and `StartCloseFileSystem()` / `TryFinalizeCloseFileSystem()` for async lifecycle management. There is no per-file async open API on the `FileSystem` base class.

## Built-in File Systems

Amplitude includes several built-in file system implementations:

| FileSystem | Description | Use Case |
|------------|-------------|----------|
| [`DiskFileSystem`](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_disk_file_system.md) | Standard OS file I/O | Desktop and mobile default |
| [`PackageFileSystem`](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_package_file_system.md) | Reads from `.ampk` packages | Distributed builds |
| [`AssetManagerFileSystem`](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_asset_manager_file_system.md) | Android `AAssetManager` | Android native apps |
| [`NSFileSystem`](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_n_s_file_system.md) | iOS `NSFileManager` | iOS native apps |

## Best Practices

- **Implement `IsValid()` accurately**: The engine relies on this to detect failed opens.
- **Support seeking**: Codecs need to seek for streaming and loop support.
- **Use async initialization**: `StartOpenFileSystem()` / `TryFinalizeOpenFileSystem()` prevents frame hitches.
- **Cache when possible**: Network and archive file systems benefit from aggressive caching.
- **Thread safety**: `OpenFile()` is called from several threads at once: the game thread, the threads which load the sounds, and the streaming thread. A `File` is used by one thread at a time, but the data shared between files must be protected.

## Next Steps

- Review the [FileSystem API Reference](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_file_system.md).
- Learn how to use the [PackageFileSystem](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_package_file_system.md) for `.ampk` files.
- Explore the [DiskFileSystem API Reference](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_disk_file_system.md) for the default implementation.
