---
title: Codec Architecture
description: Understand how Amplitude's codec system handles audio file decoding and encoding.
diataxis: explanation
---

Amplitude's codec architecture provides a flexible, plugin-based system for reading and writing audio files. This document explains the design, key classes, and how data flows through the codec system.

## Design Goals

The codec system is designed around four goals:

1. **Extensibility**: New formats can be added without engine modifications.
2. **Streaming**: Large files can be played without loading everything into memory.
3. **Background decoding**: Files are decoded on their own threads, never on the audio thread.
4. **Uniform output**: All codecs produce the same internal format regardless of source.

## Key Classes

```mermaid
classDiagram
    class Codec {
        +CreateDecoder() shared_ptr~Decoder~
        +CreateEncoder() shared_ptr~Encoder~
        +CanHandleFile(file) bool
    }

    class Decoder {
        +Open(file) bool
        +Close() bool
        +Load(out) AmUInt64
        +Stream(out, bufferOffset, seekOffset, length) AmUInt64
        +Seek(offset) bool
    }

    class Encoder {
        +Open(file) bool
        +Close() bool
        +SetFormat(format)
        +Write(in, offset, length) AmUInt64
    }

    Codec --> Decoder : factory
    Codec --> Encoder : factory
```

### Codec

The `Codec` base class defines:

- **Name**: Used for lookup (e.g., `"wav"`, `"mp3"`). It must be unique.
- **Factory methods**: `CreateDecoder()` and `CreateEncoder()`.
- **File detection**: `CanHandleFile()` determines if this codec can handle a given file.

### Decoder

The `Decoder` base class handles reading:

- **Open()**: Validates the file and prepares internal state.
- **Load()**: Reads the entire file into an `AudioBuffer`.
- **Stream()**: Reads a specific range of frames into an `AudioBuffer`.
- **Seek()**: Moves the read cursor to a specific frame.

`Stream()` and `Seek()` are called from the streaming thread during playback, and `Load()` from the threads which load the sounds. Each playing sound has its own decoder, so a decoder is never used by two threads at once. Data shared between decoders must be protected.

### Encoder

The `Encoder` base class handles writing:

- **Open()**: Creates or opens the output file.
- **SetFormat()**: Configures the output sample format before writing.
- **Write()**: Writes frames from an `AudioBuffer` to the file.
- **Close()**: Finalizes the file and releases resources.

## Data Flow

### Loading a Sound (Memory Mode)

```
Sound Bank Load
    --> Codec::CanHandleFile() checks the content
    --> Codec::CreateDecoder()
    --> Decoder::Open(file)
    --> Decoder::Load(buffer)
    --> AudioBuffer (de-interleaved float32)
```

### Streaming a Sound

```
Playback Requested
    --> Codec::CanHandleFile()
    --> Codec::CreateDecoder()
    --> Decoder::Open(file)

Streaming Thread, ahead of the playback:
    --> Decoder::Stream(buffer, offset, seek, length)
    --> Reserve of decoded audio (de-interleaved float32)

Audio Thread, for each buffer:
    --> Reads the reserve
    --> Mixer
```

## Uniform Output Format

Regardless of the source format, all codecs output:

- **Sample type**: 32-bit float (`eAudioSampleFormat_Float32`)
- **Layout**: De-interleaved channels (planar)
- **Range**: Typically [-1.0, 1.0], though some formats may exceed this

This uniformity means the mixer, effects, and pipeline nodes never need to know the original file format.

## Codec Selection

When loading a sound file, Amplitude asks each registered codec if it can read the file, with `CanHandleFile()`. The first one that answers `true` is used. If there is none, the sound fails to load, and the error is logged.

The codecs are asked in the **alphabetical order of their names**, whatever the order in which you registered them. A codec whose name is already registered is refused, so you can't replace a built-in codec with another one of the same name.

The built-in codecs look at the **content** of the file, not at its extension. Do the same in yours, so each file is accepted by a single codec.

## Memory Management

Codec allocations should use the `eMemoryPoolKind_Codec` pool:

```cpp
void* buffer = ampoolmalloc(eMemoryPoolKind_Codec, size);
```

This keeps codec memory isolated and trackable.

## Streaming Buffers

For streaming playback, Amplitude keeps a reserve of decoded audio for each sound. The streaming thread fills it, and the audio thread reads it:

```
Streaming Thread     Audio Thread
    |                      |
    v                      v
[Decode chunk] --> [Reserve] --> [Mixer]
```

If the audio thread empties the reserve before new audio is decoded, the sound has a short silence. To prevent this, increase [`streaming.buffer_ms`](../project/engine-config.md#buffer_ms) for slow storage.

## Error Handling

Codecs should handle errors gracefully:

- **Corrupt files**: Return `false` from `Open()` and log an error.
- **Truncated files**: Return fewer frames than requested from `Stream()`.
- **Unsupported sub-formats**: Reject the file in `CanHandleFile()`.

## Next Steps

- Learn how to write a [custom codec](../tutorials/custom-codec.md).
- Review the [built-in codecs](../reference/codecs.md).
- Explore the [Codec API Reference](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_codec.md).
