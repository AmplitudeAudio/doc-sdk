---
title: The Rendering Loop
description: Amplitude has been built in a way it will adapt to your game framerate, through its update procedure.
diataxis: how-to
---

Amplitude has been built in a way it will adapt to your game framerate. For that, any update to the internal state is done in a _rendering loop_ (which may be your main game loop), where you provide to the engine the time elapsed since the last update.

## Basic Integration

A typical rendering loop may look like this:

```cpp
// A rendering loop running at 60 FPS
while (true)
{
  if (!mIsRunning)
    break;

  // ... Update Amplitude state ...

  const AmTime delta = kAmSecond / 60.0; // The duration of a frame at 60 FPS (~16.67 ms), in milliseconds
  amEngine->AdvanceFrame(delta); // Apply the engine state updates
  Thread::Sleep(static_cast<AmInt32>(delta)); // Wait for the next frame to start
}
```

!!! warning
    `AdvanceFrame()` takes the elapsed time in **milliseconds**. If your game engine gives it in seconds, multiply it by `kAmSecond`. Fades, delays, and the speeds used by the Doppler effect are wrong otherwise.

In most cases, you will just need to place the `AdvanceFrame()` method somewhere in your game update procedure.

!!! tip
    The recommended place to update Amplitude is after the update of the physics system, and before the update of the render system.

## What AdvanceFrame() Does

The `AdvanceFrame()` method is the heartbeat of the Amplitude engine. It updates the internal state of all audio systems in a specific order:

1. **Dispatch Playback Events** — The callbacks registered with `Channel::On()` run for the events reported by the mixer
2. **Execute Pending Callbacks** — The callbacks given to `OnNextFrame()` run
3. **Cleanup Finished Sounds** — Completed sound playbacks are removed from the active list
4. **Notify Plugins** — The frame callbacks of the plugins run, before the update
5. **Update RTPC Values** — All [Real-Time Parameter Control](../project/rtpc.md) values are updated based on elapsed time
6. **Update Effects** — Effect parameters are refreshed
7. **Update Game Objects** — Listeners, environments, rooms, then entities recalculate their transforms, speeds, and properties. The engine computes the environment factors too, when the game does not [track the environments](../project/engine-config.md#track_environments)
8. **Notify Plugins** — The frame callbacks of the plugins run, after the update
9. **Update Buses** — Bus gains, fades, and ducking are recalculated from the master bus
10. **Update Channels** — Gain, attenuation, pitch, and priority are computed for each channel
11. **Sort Channels** — Channels are sorted by priority, to choose the ones rendered and the virtual ones
12. **Update Running Events** — Active events run their next actions
13. **Publish the New State** — The mixer receives the changes made during the frame

`AdvanceFrame()` does not process the audio itself. Amplimix does it in the audio thread, from the state published by the last frame. Read the [Threading Model](../deep-dive/threading-model.md) to learn more.

## Frame Timing

The `delta` parameter you pass to `AdvanceFrame()` represents the time elapsed since the last frame, **in milliseconds** (`AmTime` is `AmReal64`):

```cpp
// Using a fixed timestep
AmTime fixedDelta = kAmSecond / 60.0; // ~16.67 ms at 60 FPS
amEngine->AdvanceFrame(fixedDelta);

// Using actual elapsed time
AmTime actualDelta = timer.GetElapsedMilliseconds();
timer.Reset();
amEngine->AdvanceFrame(actualDelta);
```

!!! warning
    Passing inconsistent or very large delta values can cause audio artifacts or timing issues. For best results, use consistent frame timing or cap your delta value to a reasonable maximum (e.g., `kAmSecond / 30.0` ≈ 33 ms).

## Thread Safety

Call the engine from a single thread: the one that calls `AdvanceFrame()`. This includes the methods of the engine, and the ones of the objects it gives you (channels, entities, listeners, etc.). The engine protects itself from its own threads.

To use the engine from another thread, give your code to [`OnNextFrame()`](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_engine.md#public-functions). It runs on the thread of the engine, at the beginning of the next `AdvanceFrame()`:

```cpp
// From any thread
amEngine->OnNextFrame([](AmTime delta) {
    amEngine->Play("level_loaded");
});
```

## Recommended Update Order

For best results, integrate Amplitude into your game loop in this order:

```cpp
void GameLoop::Update(AmTime delta)
{
    // 1. Process input
    ProcessInput();

    // 2. Update game logic
    UpdateGameLogic(delta);

    // 3. Update physics
    UpdatePhysics(delta);

    // 4. Update Amplitude positions from game objects
    UpdateAudioPositions();  // Sync entity/listener positions

    // 5. Advance Amplitude frame
    amEngine->AdvanceFrame(delta);

    // 6. Render graphics
    RenderFrame();
}

void GameLoop::UpdateAudioPositions()
{
    // Update listener from camera
    Listener listener = amEngine->GetListener(1);
    listener.SetLocation(camera.GetPosition());
    listener.SetOrientation(Orientation(camera.GetForward(), camera.GetUp()));

    // Update entities from game objects
    for (auto& gameObject : gameObjects)
    {
        Entity entity = amEngine->GetEntity(gameObject.GetId());
        if (entity.Valid())
        {
            entity.SetLocation(gameObject.GetPosition());
            entity.SetOrientation(Orientation(gameObject.GetForward(), gameObject.GetUp()));
        }
    }
}
```

## Pausing the Engine

You can pause and resume the engine without stopping the game loop:

```cpp
// Pause all audio processing
amEngine->Pause(true);

// ... Game is paused but loop continues ...

// Resume audio processing
amEngine->Pause(false);
```

When paused, `AdvanceFrame()` returns early, and the audio clock does not advance, but your game loop can continue running normally.

## Performance Considerations

The engine works on two sides:

- **`AdvanceFrame()`**, on your thread — Attenuation, priorities, fades, RTPCs, and events, for every channel and game object
- **The audio thread** — Decoded audio, effects, panning, HRTF, and reverberation, for every active channel

For optimal performance:

- Keep the number of simultaneous sounds within your configured limits
- Keep `active_channels` low, and let the engine virtualize the other sounds with `virtual_channels`
- Consider using lower-complexity spatialization for less important sounds
- Profile your audio performance alongside graphics and physics

!!! tip
    The engine automatically virtualizes low-priority sounds when voice limits are reached. Virtual sounds continue to track position and timing but don't consume DSP resources. Collections and switch containers are not tracked: they stop when they lose their channel.
