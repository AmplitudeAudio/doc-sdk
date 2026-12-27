---
title: Multi-Listener Setup
description: Configure multiple simultaneous listeners for split-screen, multiplayer, and broadcast audio scenarios.
diataxis: how-to
---

This guide explains how to set up and manage multiple listeners in Amplitude. Multiple listeners are useful for split-screen multiplayer, broadcast cameras, and any scenario where more than one point of audition exists in the game world.

## Overview

Amplitude does not create any listener for you: add the ones you need, up to the number set in the engine configuration.

Each sound is rendered **once**, for a single listener. The engine chooses it according to the `listener_fetch_mode` setting. With `Nearest`, a sound close to the second player is heard from the point of view of the second player, and not at all from the one of the first player.

## Engine Configuration

First, ensure the engine is configured to support multiple listeners. This is an excerpt of an [engine configuration](../project/engine-config.md#game):

```json
{
  "game": {
    "listener_fetch_mode": "Nearest",
    "listeners": 4
  }
}
```

| Option | Description |
|--------|-------------|
| `listeners` | Maximum number of simultaneous listeners. |
| `listener_fetch_mode` | How the engine chooses the listener of each sound. |

### Listener Fetch Modes

| Mode | Behavior |
|------|----------|
| `None` | No listener is fetched. The spatialized sounds are silent. |
| `Nearest` | Each sound uses the closest listener. |
| `Farthest` | Each sound uses the farthest listener. |
| `Default` | All sounds use the listener set via `Engine::SetDefaultListener()`. |
| `First` | All sounds use the first available listener. |
| `Last` | All sounds use the last available listener. |

Use `Nearest` for a split-screen game.

## Creating Listeners

Create listeners at runtime after engine initialization:

```cpp
// Create two listeners for split-screen multiplayer
amEngine->AddListener(1); // Player 1
amEngine->AddListener(2); // Player 2

// Get handles
Listener player1 = amEngine->GetListener(1);
Listener player2 = amEngine->GetListener(2);
```

## Updating Listener Transforms

Update each listener's position and orientation every frame:

```cpp
// Player 1 (top half of screen)
player1.SetLocation(player1Position);
player1.SetOrientation(player1Orientation);

// Player 2 (bottom half of screen)
player2.SetLocation(player2Position);
player2.SetOrientation(player2Orientation);
```

## Per-Listener Settings

Each listener has its own spatial properties:

```cpp
// Set directivity for each listener
player1.SetDirectivity(0.5f, 2.0f);
player2.SetDirectivity(0.5f, 2.0f);
```

## Split-Screen Audio Example

A typical split-screen setup:

```cpp
void UpdateAudio()
{
    // Update listener transforms from game cameras
    listener1.SetLocation(camera1.GetPosition());
    listener1.SetOrientation(camera1.GetOrientation());

    listener2.SetLocation(camera2.GetPosition());
    listener2.SetOrientation(camera2.GetOrientation());

    // Each sound is then rendered for the listener chosen by the engine
}
```

## Output Routing

All the sounds are mixed into a single output, whatever their listener. Amplitude can't give a separate output to each player.

## Performance Considerations

Since each sound is rendered once, adding listeners costs almost nothing. The engine only compares their distances to choose one for each sound.

## Removing Listeners

Clean up listeners when they are no longer needed:

```cpp
amEngine->RemoveListener(2);
```

## Next Steps

- Review the [Managing Game Objects](managing-game-objects.md) guide for entity setup.
- Learn about [Rooms and Environments](managing-game-objects.md#acoustic-spaces) to add acoustics to each listener's space.
