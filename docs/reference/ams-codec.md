---
title: AMS Codec
description: Reference for the Amplitude Media Stream (AMS) ADPCM compression format.
diataxis: reference
---

The AMS (Amplitude Media Stream) codec is Amplitude's audio compression format, based on ADPCM. It provides a good balance between compression ratio, decode speed, and audio quality for game sound effects and music.

## Overview

| Property | Value |
|----------|-------|
| **Algorithm** | ADPCM (Adaptive Differential Pulse-Code Modulation) |
| **Compression** | ~4:1 vs 16-bit PCM |
| **Decode speed** | Very fast (single multiply-accumulate per sample) |
| **Seeking** | Sample-accurate |
| **Bit depth** | 16-bit equivalent |
| **Channels** | Mono or stereo |

## Encoding

Use the [`amac`](cli-tools.md#amac) CLI tool to create AMS files:

```bash
# Basic encoding
amac -e input.wav output.ams

# High quality with increased look-ahead
amac -e -5 input.wav output.ams

# Disable noise shaping (faster encode, slightly lower quality)
amac -e -f input.wav output.ams

# Custom block size
amac -e -b 12 input.wav output.ams
```

### Encoding Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| Look-ahead level (`-0`…`-8`) | `-3` | Look-ahead level for better prediction. Higher values improve quality at the cost of encode time. |
| Noise shaping (`-f` disables it) | Enabled | Applies noise shaping to push quantization error into less audible frequencies. |
| `-b, --block-size-shift` | `0` (auto) | Controls the ADPCM block size as a power-of-two shift. Must be in `[8, 15]`; `0` computes it automatically from channel count and sample rate. |
| `-r, --resample` | Disabled | Resamples the input to a target sample rate (`[8000, 384000]` Hz) before encoding. |

See the [`amac` reference](cli-tools.md#amac) for the full flag list.

## Decoding

The AMS decoder is included in Amplitude by default. It is automatically selected from the content of the file.

```json
{
  "id": 1,
  "name": "compressed_sfx",
  "path": "sounds/explosion.ams"
}
```

## File Format

An AMS file is a RIFF/WAVE file whose audio is compressed with IMA ADPCM. All the values are in little-endian:

```
RIFF header ("RIFF", size, "WAVE")
├── "fmt " chunk
│   ├── Format tag: 0x11 (IMA ADPCM)
│   ├── Channels (1 or 2), sample rate, bytes per second
│   ├── Block size, bits per sample (4)
│   └── Samples per block
├── "fact" chunk (optional)
│   └── Total number of frames
└── "data" chunk
    ├── Block 1: predictor state + compressed samples
    ├── Block 2: predictor state + compressed samples
    └── ...
```

Each block starts with a fresh predictor state, so the decoder can start from any of them. To seek, it goes to the start of the block, then skips the frames before the requested one.

## Performance

Decoding takes a few additions and table lookups per sample, which is much less work than MP3 or Vorbis. This makes AMS ideal for games with many simultaneous sounds or tight CPU budgets.

## Quality

AMS is a lossy format. The quality is comparable to:

- **IMA ADPCM** made by other encoders: the format is the same, but `amac` looks ahead to choose better values
- **Low-bitrate MP3** (~96–128 kbps for music)

AMS is **not** suitable for:

- Professional music mastering (use uncompressed WAV)
- Content requiring transparent quality (use FLAC or WAV)
- Heavy transient material (drums, impacts may show artifacts)

## When to Use AMS

| Use Case | Recommendation |
|----------|---------------|
| Sound effects (gunshots, UI) | ✅ Excellent |
| Ambient loops | ✅ Good |
| Music (mobile) | ✅ Acceptable |
| Music (desktop/console) | ⚠️ Consider FLAC or uncompressed |
| Voice/dialogue | ✅ Good |

## Next Steps

- Use [`amac`](cli-tools.md#amac) to encode your audio.
- Learn about the [built-in codecs](codecs.md) for other format options.
