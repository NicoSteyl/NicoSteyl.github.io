---
layout: default
title: FAQ
permalink: /proceduralgait/faq/
---

[Overview](/proceduralgait/) · [Installation](/proceduralgait/installation/) · [Usage](/proceduralgait/usage/) · [Node Reference](/proceduralgait/node-reference/) · [FAQ](/proceduralgait/faq/)

# FAQ

## Does Procedural Gait end up in my shipped game?

Yes, and it should. The main module, `ProceduralGait`, is a **Runtime** module — the solver runs
in your cooked and packaged builds, because foot placement happens at runtime. The second module,
`ProceduralGaitEditor` (type `UncookedOnly`), is editor-only: it provides the AnimGraphNode and the
compile-time validation, contributes nothing to a cooked or shipping build, and ships no automation
test code in a Shipping target.

## Which engines and platforms?

Unreal Engine 5.8, on Windows (Win64) and Linux (x86_64). Both modules declare a
`PlatformAllowList` of exactly `Win64` and `Linux`, so the editor on any other platform simply
ignores the plugin. Earlier 5.x may compile but is untested.

## Does it replace my walk-cycle animation?

No. It is a skeletal control node: it reads the pose your AnimBlueprint already produces and only
writes the feet (and, optionally, a body bone on top of it). Your idle / walk-cycle / blend-space
animation keeps working; the node adjusts where the paws actually meet the ground.

## Can I use it with a Control Rig?

Yes — set **Foot Drive** to `Virtual foot bone`. The node then writes a virtual foot bone instead
of solving its own chain, and your Control Rig builds the limb by reading that bone. This keeps the
plugin's chain solver out of the way of the rig's own IK.

## Can I feed in my own ground instead of the plugin's traces?

Yes. `FGaitGroundProbe::GroundOverride` is a callback
(`bool(const FGaitGroundQuery&, FGaitGroundHit&)`). Assign it and the solver stops tracing the
world entirely — every ground query is answered by your code. That is the seam for a host that
already has raycasts, a heightfield terrain, or a lidar-derived height map. The plugin's own solver
tests use an analytic height field through exactly this hook, so they need no level and no physics
scene.

## My feet sink into or float above the floor. What do I check?

Almost always the contact plane: set each leg's `AnchorOffset.Z` so the contact sits where the paw
meets the ground (conventionally the capsule bottom), and confirm the **GroundProbe** trace channel
actually hits your floor. `MaxGroundDropFactor` also rejects surfaces a leg could not reach, so a
floor far below a gap is ignored on purpose.

## The body reacts on one axis but the feet solve on another, or the animal walks sideways.

**MeshForwardAxis** does not match how the mesh is authored. Set it to the axis the mesh's nose
points along in component space (the node logs the axis it settled on, and suggests the axis that
reads longest if the frame looks turned). Because leg anchors are read from the reference pose at
initialisation, an axis change takes full effect on the next re-init — recompile the AnimBlueprint
or restart the anim instance.

## A leg bends the spine/neck/tail instead of its own joints.

The leg's `UpperBone` is not above its `FootBone` in the skeleton, so those two bones are not one
limb. The node warns when the AnimBlueprint compiles and, at runtime, moves the foot bone on its own
rather than solving a chain that runs up through the body. Pick an `UpperBone` at the top of that
limb.

## The body sinks below the shoulders, or rocks away from its own legs on a slope.

A limb is only carried by the body when it hangs below `BodyBone`. Name a `BodyBone` above the legs
(the pelvis or the root). The node warns about any leg whose `UpperBone` is not below the
`BodyBone`; if that warning is absent but the body still drifts, something further down the
AnimGraph (a Control Rig, or a Transform (Modify) Bone after this node) is rewriting the hip bones —
put Procedural Gait last, or let it carry what it moves with `bBodyBoneCarriesSubtree`.

## Nothing steps at all.

The pawn is being treated as airborne, or no usable ground is found (the foot sits in the
`Searching` state). Check `AirborneCheck` and the ground search band
(`SearchClearance` / `SearchDepth`) and trace channel. Turn on **Draw Debug** to see the foot
targets and ground contacts directly.

## Can I react to footsteps for audio or gameplay?

Yes. Implement `IGaitListener` on the pawn **or** the AnimInstance (Blueprint events work on both)
and you get `OnGaitFootPlanted`, `OnGaitFootLifted`, `OnGaitFootSetPlanted` /
`OnGaitFootSetLifted`, and `OnGaitPawnLanded`. They are deferred onto the game thread, so it is
safe to touch gameplay state or spawn effects from them.

## Any other plugin or third-party assets required?

No. All dependencies are engine modules, and the plugin installs no content, assets or config into
your project.

## How do I get support?

Support details are on the product's Fab page. Please include your engine version and the
**LogProceduralGait** output from the Output Log — when the node builds it logs the gait pattern,
the mesh forward axis in use, and per-leg hip/paw contact points, which is usually enough to
diagnose a new skeleton.
