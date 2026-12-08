---
layout: default
title: Usage
permalink: /proceduralgait/usage/
---

[Overview](/proceduralgait/) · [Installation](/proceduralgait/installation/) · [Usage](/proceduralgait/usage/) · [Node Reference](/proceduralgait/node-reference/) · [FAQ](/proceduralgait/faq/)

# Usage

## Adding the node

Open the AnimBlueprint that drives the character's `SkeletalMeshComponent` and add **Procedural
Gait** between your existing pose and **Output Pose**. It is a skeletal control node, so it can
sit before or after other IK / Control Rig nodes; the usual order is
`... → Procedural Gait → Output Pose`. It reads the pose underneath it and only writes the feet
and (optionally) the body bone, leaving everything else as authored.

The node runs on any `SkeletalMeshComponent` owned by an `APawn`. A pawn driven by an
`ACharacter` gets a free airborne signal from the movement component; a raw pawn uses a ground
volume test instead (see `AirborneCheck`).

## Legs

One entry in **Legs** per physical leg. Each names:

- **UpperBone** — the first bone the solver is allowed to rotate (usually the hip/thigh).
- **FootBone** — the bone the solver parks on the ground (the ankle/paw, or a virtual bone).
- **AnchorOffset** — corrects where the leg is attached and where the paw contact sits,
  measured in the mesh's own frame. `UpperBone`'s rest location plus `AnchorOffset` is the hip;
  `AnchorOffset.Z` sets the contact plane (conventionally the bottom of the capsule). If the
  paws are modelled below the `FootBone`, add the difference here.
- **bClampJointAngles** / **JointAngleLimits** — an optional per-bone angle budget (degrees,
  ordered from `UpperBone` to `FootBone`) so a chain cannot fold through the body. The editor
  resizes this array to the chain depth automatically.

A leg must be one limb: `FootBone` has to sit **below** `UpperBone` in the skeleton. If it does
not, the node says so when the AnimBlueprint compiles and then just moves the foot bone instead
of solving a chain that would run up through the spine.

## Foot sets — the gait

**FootSets** *is* the gait definition. Each set lists leg indices (0-based into `Legs`); the sets
step in the order they are listed, wrapping around. For a four-legged character with legs ordered
`0 = front-left, 1 = front-right, 2 = rear-left, 3 = rear-right`:

| Gait | FootSets | Typical `FootSetGateProgress` |
|---|---|---|
| Trot (diagonal pairs) | `{0,3}`, `{1,2}` | 1.0 strict, 0.5 more fluid |
| Pace (lateral pairs) | `{0,2}`, `{1,3}` | 1.0 |
| Bound (front/rear) | `{0,1}`, `{2,3}` | 1.0 |
| Walk (4-beat) | `{0}`, `{2}`, `{3}`, `{1}` | 0.5 – 0.75 |

**FootSetGateProgress** is the phasing control: how complete the set that lifted *last* must be
before the next set may lift. `1` is strict alternation; `0` lets any set lift the moment it needs
to. It also bounds how many sets may be in the air at once, which is what stops every leg stepping
at the same time and reading as a bounce.

## Mesh forward axis

**MeshForwardAxis** is the axis the mesh's nose points along, in the component's own space
(a `+Y` Spot-style convention, or `+X` for a typical humanoid). It is not cosmetic: the solver
plans the whole gait in the mesh's frame, so this axis decides the stride direction, how velocity
is read, which legs count as front/back/left/right, a planted paw's heading, and the direction the
body leans. A mismatch shows up as the body reacting on one axis while the feet solve on another,
or the animal appearing to walk sideways. When the node builds it logs the axis it settled on and,
if the frame looks turned around, suggests the axis that reads longest.

## Foot drive

`FootDrive` is the main integration decision — how the solved foot position reaches the skeleton:

| Mode | What it does | Use when |
|---|---|---|
| **IK chain** | Rotates the bone chain from `UpperBone` down to `FootBone` so the foot reaches the target, with optional per-bone angle limits. | Default. The limb is left to the animation and only needs to reach a point. |
| **Foot bone only** | Moves the `FootBone` itself; the rest of the limb stays as animated/blended. | The animation already poses the limb and you only want to correct the end contact. |
| **Virtual foot bone** | Same, but `FootBone` is expected to be a **virtual bone** that a downstream Control Rig reads. | Control Rig setups — the node writes a virtual foot bone and your rig builds the limb. |

## Ground probing

The node finds the ground with traces (or with ground data you supply — see the FAQ):

- **GroundSearch** — `Line` for a single plumb trace, `Line then sphere` to refine a miss or an
  implausible hit with a wider sphere (`SphereSearchRadius`).
- **GroundProbe** — the trace channel and complex-trace flag. The owning pawn is always ignored,
  so the capsule is never its own ground.
- **SearchClearance** / **SearchDepth** — the vertical band searched around each leg anchor.
- **MaxGroundDropFactor** — rejects hits further below the anchor than `leg length × factor`, so a
  foot will not snap onto a floor metres down through a gap, and rejects surfaces a leg could never
  reach. Over-steep surfaces are rejected too, so a foot will not stand on a wall.

## Body compensation

The solver produces a body offset (rotation + translation) that is applied to **BodyBone** when
you set one. Leave `BodyBone` unset to keep the body exactly as animated.

Whatever that bone does, everything hanging below it goes along, so a head, tail or shoulder blade
rides the body's heave instead of being left behind (`bBodyBoneCarriesSubtree`, on by default). A
limb rooted *above* `BodyBone` cannot follow it — the node warns about that when the AnimBlueprint
compiles. Pick a `BodyBone` above the legs (the pelvis or the root) so every limb hangs off it.

- **Heave** — `BodyHeaveGain`, `BodySlopeDropGain` (lowers the body on slopes), `BodyHeightOffset`
  (static trim), `BodyHeaveSpeed`.
- **Tilt** — `SlopeTiltGain` (follow the ground slope), `LeanGain` (lean into acceleration and
  yaw), `BodyTiltSpeed`, clamped by `MaxBodyPitch` / `MaxBodyRoll`.
- `SlopeStrideReduction` (in **Stepping**) shortens the stride on steep ground so the support
  polygon stays inside the leg's reach.

The full list, with defaults, is on the [node reference](/proceduralgait/node-reference/).

## Events

Implement **`IGaitListener`** on the pawn **or** on the AnimInstance (Blueprint-implementable
events work on both) to react to the gait — footstep audio, contact reporting, suspension state:

| Event | Fires when |
|---|---|
| `OnGaitFootPlanted(LegIndex, FootBone, Hit)` | one foot snapped onto the ground |
| `OnGaitFootLifted(LegIndex, FootBone, Location)` | one foot left the ground |
| `OnGaitFootSetPlanted` / `OnGaitFootSetLifted(FootSetIndex)` | a whole set landed / lifted |
| `OnGaitPawnLanded(Location, Hit)` | the pawn's airborne phase ended |

The callbacks are deferred off the animation worker thread onto the game thread, so it is safe to
touch gameplay state or spawn effects from them.

## Debugging a setup

Turn on **Draw Debug** to see foot targets, ground contacts and step arcs in the viewport. The
**LogProceduralGait** category logs what the node made of your configuration when it builds — one
line for the pattern (`mesh faces +Y ...; 4 leg(s), 4 foot set(s): ...`) and one line per leg
(hip and paw contact points, leg length, how far the paw is authored off the mesh's nose, and
whether the two bones are on the same limb at all). Those lines are what to look at first when a
new skeleton behaves oddly.

The AnimGraphNode also runs the same checks when the AnimBlueprint compiles, so most problems
appear as node errors or warnings rather than a silent no-op. See the
[FAQ](/proceduralgait/faq/) for a symptom-to-cause list.
