---
layout: default
title: Events
permalink: /metapath/events/
---

[Overview](/metapath/) · [Installation](/metapath/installation/) · [User guide](/metapath/user-guide/) · [Editing tools](/metapath/editing-tools/) · [Events](/metapath/events/) · [Blueprint API](/metapath/blueprint-api/)

# Events

Event points are named triggers placed at a distance along the path. They fire when a
mover **crosses** that distance during a tick — not when it happens to be near it — so a
fast mover cannot skip one.

Points live on the path and are shared by every mover following it. A mover can keep its
own set instead: enable **Override Events** and edit the **Mover Events** list (or the
mover's own points in the viewport).

## Point fields

| Field | Meaning |
|---|---|
| **Name** | Case-insensitive identifier, used for lookup from Blueprint |
| **Distance** | Distance along the path at which the point fires |
| **Payload Class** | Any `UObject` subclass; its class default object is handed to the receiver |
| **Direction** | `Moving Forward`, `Moving Backward` or `Any Direction` |
| **Fire Limit** | `-1` fires forever, `0` never fires (muted), `n` fires exactly `n` times |

Direction and fire limit are the reason most gameplay logic needs no state machine of its
own: a checkpoint that should only count when the actor runs the path in reverse, or only
once, is configured on the point rather than coded at the call site.

## Binding in Blueprint

1. `Get Event Delegate By Name("Checkpoint A")` — or `Get Event Point Delegate(Index)`,
   or `Get Any Event Delegate` for a single handler covering every point.
2. Drag off the returned `MetaPathEventDelegate` pin and pick **Bind Event to On Event
   Reached** (or **Create Event** on the object).
3. Fill in the generated custom event:

| Parameter | Meaning |
|---|---|
| `Mover` | The mover component that crossed the point |
| `Distance` | Path distance of the point that fired |
| `Payload` | The point's payload object, or `null` when no payload class is set |

Unbinding uses the same delegate reference. Points can be added and removed at runtime:

```
Add Event Point (Name, Distance, PayloadClass, Direction, FireLimit)
Remove Event Point By Name("Checkpoint A")
Find Event Point By Name("Checkpoint A") -> Index
```

## Journey delegates

Separate from event points, the mover exposes three delegates of its own, bound directly
on the component reference:

| Delegate | Fires when |
|---|---|
| `On Travel Started` | The journey begins |
| `On Reached Path End` | The mover arrives at the end of the path |
| `On Reached Path Start` | The mover arrives back at the start |

These are what you wire up to chain a sequence — for example, playing the next camera shot
when a courier reaches the end of its route.
