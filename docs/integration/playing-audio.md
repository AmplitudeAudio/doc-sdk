---
title: Playing audio
description: Use the Channel API to play and manage sound sources. You also have the ability to listen to playback events and run actions in realtime.
diataxis: how-to
---

## Handles

Handles represent an instance to specific sound object. There are many handle types, each of them corresponding to a [sound object] type.

```cpp
// Sounds
SoundHandle backgroundSound = amEngine->GetSoundHandle("bg_forest");

// Collections
CollectionHandle gunFires = amEngine->GetCollectionHandle("ak47_gunfires");

// Switch Containers
SwitchContainerHandle footsteps = amEngine->GetSwitchContainerHandle("footsteps");
```

In the case you don't care about your sound object type and want a generic sound object handle, you can do it by using the [`GetSoundObjectHandle()`](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_engine.md#public-functions) method. The returned handle will be one of the previous ones, according to the type of sound object you are querying.

```cpp
// Get a generic sound handle
SoundObjectHandle handle = amEngine->GetSoundObjectHandle("dialogue_01");
```

!!! note
    When using the `GetSoundObjectHandle()` method, Amplitude will scan your assets in this order: **Sounds**, then **Collections**, and then **Switch Containers**.

It's always safe to check if your handle is valid before using it. Once you get your handle, you can check for its validity by comparing it to the [`AM_INVALID_HANDLE`](../api/group__engine.md#macros) macro, or by directly using the [`AM_IS_VALID_HANDLE()`](../api/group__engine.md#macros) macro function.

```cpp
// Get a handle
auto handle = amEngine->GetSoundHandle("footsteps"); // This is instead a switch container, but we are querying it as a sound, which will return an invalid handle

if (handle == AM_INVALID_HANDLE)
    amLogError("The returned handle is invalid");

// Same as doing
if (!AM_IS_VALID_HANDLE(handle))
    amLogError("The returned handle is invalid");
```

## Channels

Each time you play a [sound object], you have a [Channel] that will help you manage the playback of that sound object.

To play an audio, you need either its name, its ID, or a [handle](#handles) to its sound object instance, and then use any overrides of the [`Play()`](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_engine.md#public-functions) method in the `Engine`

```cpp
// Using the name
Channel channel1 = amEngine->Play("dialogue_01");

// Using the ID
Channel channel2 = amEngine->Play(1234);

// Using a handle
SoundHandle handle = amEngine->GetSoundHandle(1234); // or amEngine->GetSoundHandle("dialogue_01")
Channel channel3 = amEngine->Play(handle);
```

!!! tip
    Playing a sound object using a handle is always faster than using its name or its ID. Thus, it's recommended to prefer using handles for sound objects you plan to frequently play.

For sound sources configured with [Position spatialization](../project/sound-object.md#spatialization) enabled, you can play them in the world by giving an initial location:

```cpp
// Play a sound source at a given position
Channel sound = amEngine->Play("voice_01", AmVector3{ 10, 20, 30 });
```

The given position can be updated later in realtime using the [Channel API](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_channel.md).

!!! note
    For sound sources configured with any other spatialization other than `Position`, you should use an `Entity` to play them. Read the [Managing Game Objects](./managing-game-objects.md#entities) documentation to learn more. A sound source using the `HRTF` spatialization and played at a location without an `Entity` is still attenuated with the distance, but it has no orientation.

When you obtain a Channel for a sound object, it's recommended to check if the returned Channel is valid before using it.

```cpp
// Get a channel
Channel sound = amEngine->Play(1234);

// Check if the channel is valid
if (!sound.Valid())
    amLogError("The returned channel is not valid");
```

!!! info
    Amplitude may return an invalid Channel when the maximum number of channels is exceeded, or the requested sound object was not found in any loaded sound bank. Calling the methods of an invalid Channel is safe: they do nothing, and the channel is reported as stopped.

Using a Channel, you can manage the playback state and other sound object properties:

```cpp
// Check whether the sound object in the channel is currently playing
bool isPlaying = channel.Playing();

// Stop the playback
channel.Stop();

// Pause the playback
channel.Pause();

// Resume the playback
channel.Resume();

// Get the current location of the sound object
AmVector3 location = channel.GetLocation();

// Set the sound object location
channel.SetLocation(newLocation);

// Get the current playback state of the channel
eChannelPlaybackState state = channel.GetPlaybackState(); // eChannelPlaybackState_Playing, _Paused, _Stopped, _FadingIn, _FadingOut, _SwitchingState, or _Pending
```

!!! note
    A sound object starts on the frame following the call to `Play()`. You can already control its Channel in the meantime: a sound object stopped before it starts is never heard, and a sound object paused before it starts will start from the beginning when resumed.

!!! tip "API Reference available"
    Check out the [API Reference](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_channel.md) to see the complete list of methods you can use with a Channel.

## Seeking and Scheduling

A Channel can report and change its own playback position, and align playback actions to the engine's audio clock for sample-accurate timing:

```cpp
// Get the current playback position, in milliseconds
AmTime position = channel.GetPlaybackPosition();

// Seek to a new position, in milliseconds
if (!channel.SetPlaybackPosition(5000.0))
    amLogWarning("The channel can't seek");
```

A Channel can't seek in the frame it was played, when it is virtual, when it plays several sounds at once, or when its [instances](#multi-position-channels) have their own positions.

`Stop()`, `Pause()`, `Resume()`, and `SetPlaybackPosition()` each have an overload that takes a `clock` parameter instead of acting immediately: the action is scheduled to take effect at that exact frame of [`Engine::GetAudioClock()`](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_engine.md#public-functions), rather than on whichever frame the game thread happens to call it from.

```cpp
// Schedule a seek to land in exactly half a second
AmUInt64 clock = amEngine->GetAudioClock() + amEngine->GetAudioClockRate() / 2;
channel.SetPlaybackPosition(0.0, clock);

// Schedule a stop with a fade, at the same clock frame
channel.Stop(kMinFadeDuration, clock);
```

A freshly played channel can also be scheduled to start at an exact clock frame. Call `ScheduleStart()` in the same frame as `Play()`:

```cpp
Channel sound = amEngine->Play("countdown_beep");
sound.ScheduleStart(amEngine->GetAudioClock() + amEngine->GetAudioClockRate()); // Starts in exactly one second.
```

The clock counts the frames rendered by the mixer: it does not advance while the engine is paused. A virtual channel ignores the time of a scheduled resume, and resumes at once.

## Playback Events

Amplitude allows you to register callbacks for notable playback events within a Channel:

```cpp
// Add a callback when the playback has started
channel.On(eChannelEvent_Begin, [](ChannelEventInfo info) {
    amLogDebug("Playback started");
});

// Add a callback when the playback is paused
channel.On(eChannelEvent_Pause, [](ChannelEventInfo info) {
    amLogDebug("Playback paused");
});

// Add a callback when the playback is resumed
channel.On(eChannelEvent_Resume, [](ChannelEventInfo info) {
    amLogDebug("Playback resumed");
});

// Add a callback when the playback is stopped
channel.On(eChannelEvent_Stop, [](ChannelEventInfo info) {
    amLogDebug("Playback stopped");
});

// Add a callback when the playback has looped
channel.On(eChannelEvent_Loop, [](ChannelEventInfo info) {
    amLogDebug("Playback looped");
});

// Add a callback when the playback has ended
channel.On(eChannelEvent_End, [](ChannelEventInfo info) {
    amLogDebug("Playback ended");
});
```

!!! note "Delivery timing"
    Events fire when the voice reports them, or on the next frame — never synchronously at the moment the thing they describe actually happens. There is no way to unregister a callback once added, so only register callbacks whose lifetime you control. Any `userData` you pass must outlive the channel's `Stop` event, including the `Stop` that `Engine::Deinitialize()` raises for channels still playing.

!!! tip "API Reference available"
    You can also pass arbitrary data to the method and access it in the callback through `info.m_userData`. Check out the [Channel API Reference](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_channel.md#public-functions) and the [ChannelEventInfo API Reference](../api/struct_sparky_studios_1_1_audio_1_1_amplitude_1_1_channel_event_info.md) to learn more.

## Multi-Position Channels

A Channel can play from more than one world position at once — useful for a sound that should be heard from several places simultaneously, such as a river running through a level, or a bank of identical, independently-timed machines.

```cpp
// Enable instancing before adding any instance
channel.EnableInstancing(eChannelInstanceMode_Blended);
```

Two modes are available:

| Mode | Behavior | Example |
|------|----------|---------|
| `eChannelInstanceMode_Blended` | All instances share one playback cursor; the sound is perceived from every position at once, with weighted-blend attenuation. | A river heard from multiple points along its path. |
| `eChannelInstanceMode_Separate` | Each instance has its own playback cursor, so the same sound plays independently and out of sync at each position. | Multiple torches sharing a fire sound, unsynchronized. |

Add and remove positions with `AddInstance()` / `RemoveInstance()`:

```cpp
ChannelInstance a = channel.AddInstance({ 0.0f, 0.0f, 0.0f });
ChannelInstance b = channel.AddInstance({ 50.0f, 0.0f, 0.0f });

// ... later
channel.RemoveInstance(a.GetId());

// Or remove every instance at once
channel.ClearInstances();
```

Each `ChannelInstance` has its own location, and can override the orientation, obstruction, occlusion, room, and (in `Blended` mode) the attenuation weight it would otherwise inherit from the channel's entity:

```cpp
// Give this instance its own orientation instead of following the entity's
instance.SetOrientation(Orientation({ 0.0f, 1.0f, 0.0f }, { 0.0f, 0.0f, 1.0f }));

// Give it its own obstruction and occlusion, independent of the entity
instance.SetObstruction(0.3f);
instance.SetOcclusion(0.0f);

// Put this instance in a specific room, independent of the entity's room tracking
instance.SetRoom(amEngine->GetRoom(2));

// Revert any of these back to following the entity
instance.ResetOrientation();
instance.ResetObstruction();
instance.ResetOcclusion();
instance.ResetRoom();

// Weight this instance's contribution in Blended mode (default 1.0)
instance.SetWeight(0.5f);
```

!!! info
    In `Blended` mode, obstruction, occlusion, and room are averaged across every instance, weighted by how much each one contributes to what the listener actually hears. In `Separate` mode, each instance is rendered — and so obstructed, occluded, and roomed — on its own, up to [`max_instance_pipelines`](../project/engine-config.md#max_instance_pipelines) instances. The [Doppler effect](../project/engine-config.md#doppler_factor) does not apply to multi-position channels.

!!! tip "API Reference available"
    Check out the [Channel](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_channel.md) and [ChannelInstance](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_channel_instance.md) API references for the complete list of methods.

[sound object]: ../project/sound-object.md
[Channel]: ../deep-dive/concepts.md#channels
