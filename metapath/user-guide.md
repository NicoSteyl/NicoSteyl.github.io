---
layout: default
title: User guide
permalink: /metapath/user-guide/
---

[Overview](/metapath/) · [Installation](/metapath/installation/) · [User guide](/metapath/user-guide/) · [Editing tools](/metapath/editing-tools/) · [Events](/metapath/events/) · [Blueprint API](/metapath/blueprint-api/)

# User guide

## The two components

MetaPath splits a journey into two pieces that live on different actors:

| Component | Lives on | Role |
|---|---|---|
| **MetaPath Spline** (`UMetaPathSplineComponent`) | The *path* actor | The trajectory, plus the bank/speed/event data authored on it |
| **MetaPath Mover** (`UMetaPathMoverComponent`) | The *travelling* actor | Moves that actor along a path, applying speed, orientation and events |

Because they are separate, one path can be reused by many movers, and a mover can be
switched between paths at runtime.

## 1. Author the path

1. Create an empty actor (say `BP_Path`) and add a **MetaPath Spline** component.
2. In the viewport, drag the control points to shape the trajectory. The spline behaves
   exactly like a stock engine spline — add points, set tangents, close the loop.
3. Optional: enable **Mirror Along X** to reflect the trajectory along the component Y
   axis. The API exposes mirrored positions so gameplay code sees the mirrored geometry.

The path itself carries three data sets, edited in the viewport (see
[editing tools](/metapath/editing-tools/)):

- **Bank keys** — auto-generated roll angles from the curve geometry
- **Speed keys** — the speed profile along the path
- **Event points** — named triggers at a distance (see [events](/metapath/events/))

## 2. Attach a mover

1. Create the actor that should move (say `BP_Follower`) and add a **MetaPath Mover**
   component.
2. Set **Path Owner** to the path actor instance. The first MetaPath spline found on that
   actor is used.
   Alternatively assign the spline directly with `Set Path Spline` from Blueprint.
3. Leave **Auto Start At Play** enabled for a journey that begins on `BeginPlay`, or
   trigger it yourself with `Start Travel`.

## 3. Control the speed

Three mutually exclusive ways to set pace, all in the **MetaPath|Travel** category:

**Constant speed** — set **Speed**. The actor covers that many units per second for the
whole journey.

**Speed curve** — enable **Use Speed Curve**. By default the curve maps
*distance → speed*: the actor travels faster or slower depending on where it is on the
path. Enable **Curve Maps Time To Distance** instead to author a fixed-time journey where
the curve maps *time → distance*. Enable **Own Speed Curve** to keep a mover-specific
curve instead of using the one authored on the path.

**Fixed journey duration with easing** — pick an **Easing Mode**. Thirteen profiles are
available: `Linear`, `Circle In/Out/In-Out`, `Ease In/Out/In-Out`,
`Exponential In/Out/In-Out` and `Wave In/Out/In-Out`. **Easing Strength** shapes the
`Ease*` profiles as a power. `Get Journey Duration` reports how long the resulting journey
takes in seconds.

**Speed modifier** — **Speed Modifier** scales or offsets the curve value; the combine
mode chooses `Ignore`, `Add` or `Multiply`.

## 4. Control the orientation

Orientation is handled independently of position, in the **MetaPath|Rotation** category.

- **Follow Rotation** — align the actor to the path tangent.
- **Use Bank Curve** — drive roll from the auto-generated bank curve instead. When
  enabled, **Bank Use Path Pitch Yaw**, **Bank Sample Count**, **Bank On Spline Points**,
  **Bank Sample Window**, **Clamp Bank Angles** with **Bank Angle Min/Max**, and
  **Bank Interpolation** control how the curve is generated and smoothed
  (`Constant`, `Linear`, `Quaternion Lerp`, `Cubic`, `Cubic Flat`).
- **Flip Rotation When Reversed** — keep the actor facing its travel direction when the
  mover runs backwards.
- **Look Ahead** — sample the orientation slightly ahead on the path.
- **Rotation Offset** with **Rotation Combine Mode** — apply an euler offset, added or
  multiplied onto the computed orientation.
- **Rotation Mask** / **Location Mask** — per-axis masks (`1` take the new value,
  `0` keep the current one) so a mover can drive only some axes. **Local Rotation Mask**
  applies the mask in local space before the path transform.
- **Look At Target** — face a component instead of the path. With **Look At Always
  Active**, the actor keeps facing it even when not travelling.

### Splitting the transform across components

By default the owner's root component is moved and rotated. The **MetaPath|Drivers**
category lets you split that:

| Driver | Receives | Default |
|---|---|---|
| **Location Driver** | Position | Owner root |
| **Rotation Driver** | Pitch and yaw | Owner root |
| **Bank Driver** | Roll only | Rotation Driver |

This is how one actor keeps a turret aimed one way while its chassis follows the path.

## 5. Repeat behaviour

Enable **Repeat Path**, then choose **Repeat Mode**:

| Mode | Behaviour |
|---|---|
| `Rewind` | Wrap to the opposite end and keep moving in the same direction |
| `Restart` | Jump back to the configured **Start Distance** |
| `Bounce` | Turn around and travel back along the path |

## 6. Runtime control

- **Start Delay** — wait this many seconds before the journey begins.
- **Start Distance** — begin part-way along the path rather than at its start.
- **Move Backwards** — travel from the end towards the start.
- **Tick Period** — update on a slower interval (`0` updates every tick). Handy for
  behaviour that should not run at full frame rate.
- **Teleport Physics** — move simulated components with `SetActorLocationAndRotation`
  rather than direct component updates.
- **Align Actor To Path** — whether the actor itself is aligned as it travels.

## 7. Blueprint-driven journeys

Every knob above is Blueprint-visible. A typical scripted journey:

```
Set Path Owner Actor  →  Start Travel (DelaySeconds)
        ↓
On Reached Path End (delegate)
```

`Set Distance Along Path` jumps the actor to a position (clamped to the path length),
`Pause Travel` / `Resume Travel` / `Stop Travel` control the journey mid-flight, and
`Reinitialize` re-resolves the path, re-measures the journey and re-places the actor at
**Start Distance** — call it after changing the spline's shape at runtime.

For last-minute tweaks to the transform, implement the Blueprint overrides
`AdjustProposedLocation`, `AdjustProposedRotation` and `ComputeLookAtRotation`.

The full node list is in the [Blueprint API reference](/metapath/blueprint-api/).
