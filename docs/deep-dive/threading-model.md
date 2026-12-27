---
title: Threading Model
description: Understand how Amplitude uses threads, queues, and synchronization for real-time audio.
diataxis: explanation
---

Amplitude's threading model is designed to deliver glitch-free audio while minimizing contention with the game thread. This document explains the threads, and how they work together that make this possible.

## Thread Overview

| Thread | Purpose | Created by |
|--------|---------|------------|
| **Game thread** | Your game's main loop: calls the engine and `AdvanceFrame()` | Your game |
| **Audio thread** | Renders the audio each time the device needs some | The [driver](../tutorials/custom-driver.md) |
| **Streaming thread** | Decodes the streamed sounds ahead of their playback | The engine |
| **Loading threads** | Decode the sound files which are not streamed | `StartLoadSoundFiles()` |

```mermaid
graph LR
    A[Game thread] -->|New state, at each frame| B[Audio thread]
    B -->|Playback events| A
    C[Streaming thread] -->|Decoded audio| B
    D[Loading threads] -->|Decoded sounds| A
    B -->|Mix| E[Audio device]
```

## Game Thread

The game thread is the one that calls the engine. It is responsible for:

- Updating entity positions, listener orientation, and RTPC values
- Triggering events and playing sounds
- Calling `Engine::AdvanceFrame()` once per game frame

Call the engine from **a single thread**: the one that calls `AdvanceFrame()`. This includes the methods of the objects the engine gives you, like channels and entities.

To use the engine from another thread, give your code to `OnNextFrame()`. It runs on the game thread, at the beginning of the next frame:

```cpp
// From any thread
const bool queued = amEngine->OnNextFrame([](AmTime delta) {
    amEngine->Play("level_loaded");
});
```

`OnNextFrame()` returns `false` when its queue is full. Your code will not run in that case.

## Audio Thread

The audio thread is created and managed by the audio driver (e.g., MiniAudio). At each buffer:

1. The audio device requests a buffer.
2. The driver calls `Amplimix::MixInterleaved()` to render it.
3. The driver gives it to the device.

This thread has a few milliseconds to do so, or the sound is cut. That is why the code that runs there must **never**:

- Read or write files
- Allocate memory
- Wait for a lock held by another thread
- Call your game code

These rules apply to your [effects](../tutorials/custom-effect.md), [pipeline nodes](../tutorials/custom-pipeline-node.md), [resamplers](../tutorials/custom-resampler.md), and [reverbs](../tutorials/custom-reverb.md) too.

## Streaming Thread

Streamed sounds are not decoded on the audio thread. The streaming thread decodes them ahead, and keeps a reserve of audio for each one. The audio thread only reads from that reserve.

If the storage is too slow to fill the reserve in time, the sound has a short silence. Two [settings](../project/engine-config.md#streaming) of the engine change this:

- `buffer_ms` is the size of the reserve. Increase it for slow storage.
- `prefill_ms` is the audio needed before a streamed sound starts. Lower it to start sounds faster.

With `streaming.synchronous`, the audio thread decodes the sounds itself. Use it only to render audio offline.

## AdvanceFrame()

`Engine::AdvanceFrame()` is where the game and the audio thread meet:

```cpp
void GameLoop(AmTime deltaInMilliseconds)
{
    UpdateGameState();
    UpdateAudioObjects();

    // Update the engine, and give its new state to the audio thread
    amEngine->AdvanceFrame(deltaInMilliseconds);
}
```

During `AdvanceFrame()`, the engine:

1. Dispatches the events the audio thread reported, such as the end of a sound.
2. Runs the code given to `OnNextFrame()`.
3. Updates RTPCs, effects, game objects, buses, channels, and events.
4. Publishes the new state of all the playing sounds to the audio thread.

The audio thread uses the last state published. It never waits for the game, and never sees a frame that is half updated. In return, a change you make is heard only after the next `AdvanceFrame()`.

Call `AdvanceFrame()` **once per game frame**. It does not need to match the rate of the audio thread: gains and positions are smoothed between two frames. See [The Rendering Loop](../integration/the-rendering-loop.md) for the full order of the updates.

## Async Loading

Sound files are decoded by background threads, so they don't block the game:

```cpp
// Start loading the sound files of all the loaded banks
amEngine->StartLoadSoundFiles();

// Each frame, check if loading is complete
if (amEngine->TryFinalizeLoadSoundFiles())
{
    // All the sounds are ready for playback
}
```

See [Loading Sound Banks](../integration/loading-sound-banks.md) for more.

## File System Threading

File systems can open and close in the background too. The [`PackageFileSystem`](../reference/package-files.md) reads the index of the package this way:

```cpp
amEngine->StartOpenFileSystem();
while (!amEngine->TryFinalizeOpenFileSystem())
    Thread::Sleep(1);
```

The sound files are read by the loading threads and by the streaming thread, so a [custom file system](../integration/custom-file-system.md) must accept calls from several threads.

## Best Practices

- **Keep the audio thread light**: Allocate all your buffers when your node or your effect is created, not when it processes audio.
- **Avoid locks in custom extensions**: Use atomic variables to share values with the game thread.
- **Give your work back to the game thread**: Use `OnNextFrame()` in your loading and network threads.

## Next Steps

- Review the [Rendering Loop Guide](../integration/the-rendering-loop.md) for frame timing details.
- Learn about [custom file systems](../integration/custom-file-system.md) for async I/O.
