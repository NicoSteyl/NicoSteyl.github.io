---
layout: default
title: Blueprint API
permalink: /metapath/blueprint-api/
---

[Overview](/metapath/) · [Installation](/metapath/installation/) · [User guide](/metapath/user-guide/) · [Editing tools](/metapath/editing-tools/) · [Events](/metapath/events/) · [Blueprint API](/metapath/blueprint-api/)

# Blueprint API

Everything below is Blueprint-visible. Nodes are grouped by the palette category they
appear under. C++ signatures are in `MetaPathMoverComponent.h` and
`MetaPathSplineComponent.h`.

## UMetaPathMoverComponent

Attach to any actor and set **Path Owner** to the actor holding the
`UMetaPathSplineComponent` (its first spline is used).

### MetaPath Path

| Node | Notes |
|---|---|
| `Set Path Owner Actor` / `Get Path Owner Actor` | The spline is resolved from this actor |
| `Set Path Spline` / `Get Path Spline` | Assign the spline directly, bypassing the owner lookup |
| `Has Path` | True when a usable spline is assigned |
| `Is Curve Time Based` | Speed curve semantics: `true` = time→distance, `false` = distance→speed |
| `Generate Bank Curve` | Rebuilds every bank key from the current path shape; turns **Follow Rotation** off and **Use Bank Curve** on |
| `Get Journey Time Samples (SampleCount)` | Array of (distance, seconds-since-start) samples approximating the whole journey — useful for pacing and animation length |

### MetaPath Travel

| Node | Notes |
|---|---|
| `Start Travel (DelaySeconds)` | Begins the journey; a delay greater than zero defers the start |
| `Pause Travel` / `Resume Travel` / `Stop Travel` | Pause freezes in place; stop also disables the travel tick (unless look-at is active) |
| `Reinitialize` | Re-resolves the path, re-measures the journey and re-places the actor at **Start Distance** |
| `Set Travel Tick Active` | Manual control of the travel tick |
| `Set Move Direction Backwards` / `Is Moving Backwards` | Flip travel direction at runtime |
| `Set Distance Along Path` / `Get Distance Along Path` | Jump to a position, clamped to the path length |
| `Get Path Length` | Usable length of the followed path |
| `Get Journey Duration` | Seconds a full journey takes with the current speed settings |
| `Get Speed At Distance` | Effective speed (base, curve and modifier combined) at a distance |
| `Get Move Direction` / `Get Velocity` | Last movement step vectors |
| `Is Traveling` / `IsPaused` | Journey state |

`CurrentDistance` is a read-only Blueprint variable holding the mover's current position on
the path.

Delegates, bound directly on the component reference: `On Travel Started`,
`On Reached Path End`, `On Reached Path Start`.

### MetaPath Events

See [events](/metapath/events/) for the binding workflow.

| Node | Returns |
|---|---|
| `Add Event Point (Name, Distance, PayloadClass, Direction, FireLimit)` | The point's `UMetaPathEventDelegate`, or `null` |
| `Get Event Delegate By Name (Name)` | The point's delegate, `null` if the name is unknown. Case-insensitive |
| `Get Event Point Delegate (Index)` | The point's delegate by list index |
| `Get Any Event Delegate` | One delegate that fires for **every** point |
| `Remove Event Point (Index)` / `Remove Event Point By Name (Name)` | Delete a point |
| `Find Event Point By Name (Name) → Index` | Lookup without fetching the delegate |

### MetaPath Travel — Blueprint overrides

Implement these on a Blueprint subclass of the mover to take over the final transform:

| Event | Use |
|---|---|
| `AdjustProposedLocation` | Modify the position immediately before it is applied |
| `AdjustProposedRotation` | Modify the orientation immediately before it is applied |
| `ComputeLookAtRotation (TargetComponent, MoverLocation)` | Replace the default look-at orientation |

## UMetaPathSplineComponent

| Node | Notes |
|---|---|
| `Get Mirrored Location At Distance` | World position at a distance, honouring **Mirror Along X** |
| `Get Mirrored Location At Point (PointIndex)` | Spline point position, honouring the mirror setting |
| `Get Mirrored Location At Key (Key)` | Spline input key position, honouring the mirror setting |
| `Is Mirrored` | Whether **Mirror Along X** is enabled |
| `Get Path Length` | Usable length of the path |

All three mirrored helpers take a coordinate-space argument defaulting to world space.

## Enums

**`EMetaPathRepeatMode`** — `Rewind` (wrap to the opposite end, keep direction),
`Restart` (jump back to **Start Distance**), `Bounce` (turn around and travel back).

**`EMetaPathModulation`** — `Ignore` / `Add` / `Multiply`: how a modifier value combines
with a curve value.

**`EMetaPathEasing`** — `Linear`, `Circle In/Out/In-Out`, `Ease In/Out/In-Out`,
`Exponential In/Out/In-Out`, `Wave In/Out/In-Out`. Applied when travelling with a fixed
journey duration; **Easing Strength** shapes the `Ease*` profiles as a power.

**`EMetaPathBankInterpolation`** — `Constant`, `Linear`, `Quaternion Lerp`, `Cubic`,
`Cubic Flat`: how bank curve keys are interpolated.

**`EMetaPathEventDirection`** — `Moving Forward`, `Moving Backward`, `Any Direction`.

## Details-panel property categories

| Category | Contains |
|---|---|
| `MetaPath\|Path` | Path Owner, Teleport Physics, Tick Period, Align Actor To Path |
| `MetaPath\|Travel` | Speed, speed-curve options, Speed Modifier, Easing Mode, Easing Strength, Repeat Path, Repeat Mode, Auto Start At Play, Start Delay, Start Distance, Move Backwards, Flip Rotation When Reversed, Look Ahead, Location Mask |
| `MetaPath\|Rotation` | Follow Rotation, Use Bank Curve, bank-generation options, Bank Interpolation, Rotation Offset, Rotation Combine Mode, Rotation Mask, Local Rotation Mask, Look At Target, Look At Always Active |
| `MetaPath\|Drivers` | Location Driver, Rotation Driver, Bank Driver |
| `MetaPath\|Events` | Override Events, Mover Events |
| `MetaPath\|Editor` | Viewport display settings, Keep curve editor open, Hide Journey Info (editor-only) |
