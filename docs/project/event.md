---
title: Event
description: Amplitude allows you to create and trigger a sequence of actions at runtime with events.
diataxis: reference
---

An event is a set of actions Amplitude has to execute once it has been triggered at runtime, during your game. Event assets are described with the following properties:

!!! info
    The flatbuffers schema of this file can be found [here](https://github.com/AmplitudeAudio/sdk/blob/main/schemas/event_definition.fbs).

## id

`uint64` `required`

A unique value across event assets that represents the ID of this object. It may be reused later to get the instance of this event from the engine at runtime.

## name

`string` `required`

A unique value across event assets that represents the name of this object. It may be reused later to get the instance of this event from the engine at runtime.

## run_mode

`EventActionRunningMode` `default: Parallel`

Specifies how the actions of this event should be scheduled when the event is triggered. The possible values of this enumeration are:

| ID  | Name       | Description                                                                                                                                                                                       |
| --- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 0   | Parallel   | All actions are executed at the same time, regardless of the order they are defined in the [`actions`](#actions) array. This is the default behavior.                                             |
| 1   | Sequential | Actions are executed one after another, in the order they are defined in the [`actions`](#actions) array. Each action waits for the previous one to complete before starting (when applicable). |

!!! info
    Only the `Wait` action has a meaningful "completion" point under `Sequential`. Other actions (e.g., `Play`, `Pause`) dispatch their work to the engine and complete immediately, so the next action in the sequence runs right after.

## actions

`EventActionDefinition[]` `required`

An array of actions to execute. The order of execution depends on the [`run_mode`](#run_mode) property. Each object of this array is defined by the given properties:

### type

`EventActionType` `default: None`

This specifies the type of action to execute. The possible values of this enumeration are:

| ID        | Description                                                                                          |
| --------- | ---------------------------------------------------------------------------------------------------- |
| None      | _noop_ action.                                                                                       |
| Wait      | Waits for the given amount of time. The `targets` property should contain a single value representing the number of milliseconds to wait. |
| Play      | Plays the sound objects with the identifiers given in the `targets` property.                        |
| Pause     | Pauses the sound objects with the identifiers given in the `targets` property.                       |
| Resume    | Resumes the sound objects with the identifiers given in the `targets` property.                      |
| Stop      | Stops the sound objects with the identifiers given in the `targets` property.                        |
| Seek      | Seeks the sound objects with the identifiers given in the `targets` property, to the given position. |
| MuteBus   | Mutes the buses with the identifiers given in the `targets` property.                                |
| UnmuteBus | Unmutes the buses with the identifiers given in the `targets` property.                              |

!!! warning
    The `Seek` action is not yet supported. Creating a `Seek` action will result in a _noop_.

### active

`bool` `default: true`

Defines whether the action is active or not. An inactive action will not be executed when the parent event will be triggered at runtime.

### targets

`uint64[]` `required`

A list of object identifiers on which execute the given `action`. For `Play`, `Pause`, `Resume`, `Stop` and `Seek` actions, this array should contain [Sound Objects] identifiers. For `MuteBus` and `UnmuteBus` actions, this array should contain [Buses] identifiers.

### scope

`Scope` `default: Entity`

Set the [Scope] in which this action will be executed. If this value is set to `Entity`, the event should be triggered with a valid entity at runtime.

## Example

```json {title="player_footstep.json"}
{
  "name": "player_footstep",
  "id": 876,
  "actions": [
    {
      "type": "Play",
      "active": true,
      "targets": [
      200
      ],
      "scope": "Entity"
    }
  ]
}
```

## Triggering at Runtime

Once built, an event is triggered from game code through `Engine::Trigger()`, by its name, ID, or [handle](../integration/playing-audio.md#handles):

```cpp
// By name
EventCanceler canceler = amEngine->Trigger("player_footstep", entity);

// By ID
EventCanceler canceler = amEngine->Trigger(876, entity);
```

Triggering an event with its `EventHandle` is faster than using its name or ID, since no lookup is needed. An `Entity` is always required: it is the one used to resolve any action whose [`scope`](#scope) is `Entity`.

`Trigger()` returns an `EventCanceler`, which wraps the running `EventInstance`:

```cpp
// Abort the event before it completes
canceler.Cancel();

// Run a callback when the event finishes, aborted or not
canceler.GetEvent()->OnFinish([](bool aborted) {
    amLogDebug(aborted ? "Event aborted" : "Event finished");
});
```

!!! tip "API Reference available"
    Check out the [Engine](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_engine.md), [EventCanceler](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_event_canceler.md), and [EventInstance](../api/class_sparky_studios_1_1_audio_1_1_amplitude_1_1_event_instance.md) API references to learn more.

[Sound Objects]: ./sound-object.md
[Buses]: ./buses-config.md
[Scope]: ./api.md
