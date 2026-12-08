---
layout: default
title: Procedural Gait
permalink: /proceduralgait/
---

[Overview](/proceduralgait/) · [Installation](/proceduralgait/installation/) · [Usage](/proceduralgait/usage/) · [Node Reference](/proceduralgait/node-reference/) · [FAQ](/proceduralgait/faq/)

# Procedural Gait — Procedural Foot Placement for Legged Characters in Unreal Engine

![Procedural Gait]({{ "/proceduralgait/assets/proceduralgait-icon.png" | relative_url }})

**Copyright Metatek Group (Pty) Ltd. All Rights Reserved.**

Procedural Gait makes legged characters place their own feet. One AnimGraph node reads how
the pawn is moving, traces for ground under each predicted foot, decides when a group of feet
has to be lifted and put down again, and writes the resulting foot positions — plus a body
tilt and heave — into the pose. Nothing is animated by hand: the feet find their own level on
ramps, stairs, uneven terrain and moving platforms.

It is a skeletal control node, so it stacks on top of whatever animation the AnimBlueprint
already produces (idle, walk cycle, blend spaces) instead of replacing it.

## What it does

- **Procedural foot placement** — each foot is traced onto the ground and re-planted as the
  pawn moves, so contacts match the surface rather than a canned walk cycle.
- **Gait definition by foot sets** — you say which legs lift together and in what order;
  trot, pace, bound and a four-beat walk all fall out of that one array.
- **Body compensation** — the body heaves, lowers on slopes, and leans into acceleration and
  turns, driven by the feet, applied to a bone you choose.
- **Works with your existing rig** — drive the limb with an IK chain, move the foot bone only,
  or write a virtual bone for a Control Rig to read downstream.
- **Ground data you can feed in** — swap the plugin's own traces for your own ground
  (vehicle raycasts, heightfield, lidar map) with a single callback.
- **Gameplay events** — Blueprint-implementable notifications for foot planted, foot lifted,
  foot-set landed, and pawn landed, so you can wire footstep audio or contact reporting.
- **Editor-time validation** — the AnimGraphNode checks bone names, hierarchy and foot sets
  when the AnimBlueprint compiles, so most setup mistakes surface as a node message.

## Sixty-second start

1. Open the pawn's AnimBlueprint and add **Procedural Gait** just before **Output Pose**.
2. Add one entry to **Legs** per physical leg: the first bone the solver may turn
   (`UpperBone`) and the bone that must land (`FootBone`).
3. Add **FootSets**: which legs lift together, listed in the order the gait steps.
4. Set **Mesh Forward Axis** to the axis the mesh's nose points along in component space.
5. Enable **Draw Debug** and play — you should see foot targets, ground contacts and step arcs.

Continue with the [usage guide](/proceduralgait/usage/) for gaits, foot drive and tuning.

## Contents

| Page | Covers |
|---|---|
| [Installation](/proceduralgait/installation/) | Engine and platform support, installing and enabling the plugin |
| [Usage](/proceduralgait/usage/) | Adding the node, legs and foot sets, gait patterns, foot drive, ground probing, body compensation, events, debugging |
| [Node Reference](/proceduralgait/node-reference/) | Every AnimGraph node property, grouped by category, with defaults and what it controls |
| [FAQ](/proceduralgait/faq/) | Engine versions, packaged builds, Control Rig, feeding in custom ground, troubleshooting |
