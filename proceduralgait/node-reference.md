---
layout: default
title: Node Reference
permalink: /proceduralgait/node-reference/
---

[Overview](/proceduralgait/) · [Installation](/proceduralgait/installation/) · [Usage](/proceduralgait/usage/) · [Node Reference](/proceduralgait/node-reference/) · [FAQ](/proceduralgait/faq/)

# AnimGraph Node Reference

Every property exposed on the **Procedural Gait** node, grouped by the category the details panel
shows. Distances are in centimetres (Unreal's default world units), angles in degrees, speeds in
units-per-second. Defaults are the node's starting values when you first drop it in.

## Gait

| Property | Default | Controls |
|---|---|---|
| `Legs` | empty | One entry per leg: `UpperBone` (first rotatable bone), `FootBone` (lands on the ground), `AnchorOffset`, optional `bClampJointAngles` + `JointAngleLimits`. See [Usage](/proceduralgait/usage/#legs). |
| `FootSets` | empty | Which legs lift together, by 0-based index into `Legs`; array order is the step order. |

## Feet

| Property | Default | Controls |
|---|---|---|
| `FootDrive` | `IK chain` | `IK chain` · `Foot bone only` · `Virtual foot bone`. How the solved foot reaches the skeleton. |
| `MeshForwardAxis` | `+Y` | `+X` · `-X` · `+Y` · `-Y`. The axis the mesh's nose points along in component space; rotates the whole gait frame. |
| `FootAlignSpeed` | 12 | How fast a foot aligns to the surface it stands on. |
| `AirborneFootSpeed` | 12 | How fast feet gather back toward the body while the pawn is in the air. |
| `AirborneCheck` | `Automatic` | `Automatic` · `Movement base` · `Ground volume`. How "the pawn is in the air" is decided. |

## Stepping

| Property | Default | Controls |
|---|---|---|
| `StrideForward` | 45 | Ground covered by one step along the actor's forward axis. |
| `StrideLateral` | 30 | Ground covered by one step along the actor's lateral axis. |
| `ArcHeight` | 22 | Peak height of a stepping foot above the ground line. |
| `LiftDistance` | 8 | How far a planted foot may fall behind its target before it is picked up again. |
| `FreezeTargetAfter` | 0.6 | Fraction of a step after which the landing point stops being revised (0–1). |
| `MinStepTime` | 0.2 s | Step duration used when the pawn is barely moving. |
| `FootSetGateProgress` | 1 | Phasing: how complete the previously-lifted set must be before the next lifts (1 strict … 0 free). Also caps sets in the air. |
| `SlopeStrideReduction` | 0.6 | How much steep ground shortens a step (0 none … 1 steps stop on vertical ground). |
| `ArcShape` | `Mechanical` | `Mechanical` · `Smooth` · `Custom curves`. Path a stepping foot follows. |
| `ArcCurves` | — | `LiftCurve` + `AdvanceCurve` used when `ArcShape` is `Custom curves`. |

## Ground

| Property | Default | Controls |
|---|---|---|
| `GroundSearch` | `Line then sphere` | `Line` · `Line then sphere`. How ground under a foot is located. |
| `GroundProbe` | — | Trace channel, complex-trace flag, ignore list, and the `GroundOverride` hook for supplying your own ground. |
| `SearchClearance` | 60 | How far above the leg anchor a ground search starts. |
| `SearchDepth` | 350 | How far below the leg anchor a ground search goes. |
| `SphereSearchRadius` | 60 | Radius of the refinement pass around the plumb line (used by `Line then sphere`). |
| `MaxGroundDropFactor` | 1.4 | A surface further below the anchor than `leg length × factor` is ignored. |

## Body

| Property | Default | Controls |
|---|---|---|
| `BodyBone` | unset | Torque/balance bone driven by the feet (pick the pelvis or root). Leave unset to leave the body to the animation. |
| `bBodyBoneCarriesSubtree` | true | Carry everything below `BodyBone` along with the body move. |
| `BodyHeaveGain` | 0.5 | Fraction of the average foot height change applied to the body. |
| `BodySlopeDropGain` | 0.5 | How much the body lowers itself on sloped ground. |
| `BodyHeaveSpeed` | 8 | Interpolation speed of the body height. |
| `BodyHeightOffset` | 0 | Constant body height adjustment. |
| `BodyTiltSpeed` | 3 | Interpolation speed of the body tilt. |
| `LeanGain` | 0.1 | How far the body leans into acceleration and turns. |
| `SlopeTiltGain` | 0.7 | How much of the ground slope the body follows (0–1). |
| `MaxBodyPitch` | 40° | Clamp on body pitch. |
| `MaxBodyRoll` | 40° | Clamp on body roll. |

## IK (used when `FootDrive = IK chain`)

| Property | Default | Controls |
|---|---|---|
| `ReachTolerance` | 1 | Distance at which the chain counts as having reached the foot target. |
| `MaxCorrectionIterations` | 10 | Maximum number of correction sweeps per leg per frame. |
| `bSweepFromTip` | false | Sweep the chain tip-to-root instead of root-to-tip (helps long chains reach far targets). |

Per-bone angle budgets (`bClampJointAngles` + `JointAngleLimits`) live on each entry in `Legs`;
`JointAngleLimits` is ordered from `UpperBone` to `FootBone`, defaults to 30° for missing entries,
and the editor resizes it to the chain depth automatically.

## Debug

| Property | Default | Controls |
|---|---|---|
| `bDrawDebug` | false | Draw foot targets, ground hits and step arcs in the viewport. |
| `bScaleWithMesh` | true | Multiply the configured distances by the mesh scale. |

## Per-foot runtime state

For gameplay and debugging, each foot reports an `EGaitFootState`: **Planted**, **Stepping**,
**Searching** (no ground found — the foot follows its rest position), or **Airborne** (pawn is in
the air — the foot is pulled toward its target). Read it from the AnimInstance or a debug widget.
