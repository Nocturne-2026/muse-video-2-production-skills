---
name: scene-consistency
description: Hard rules for keeping locations consistent across AI-generated shots and episodes: locked master plates, reverse-angle plates, a drift registry, a reference contract for generation, and cross-shot QA. Use when creating, referencing, replacing, or reviewing scene/location reference images for AI video production (built for Muse Video 2 workflows, applicable to any reference-driven video model).
tags: [scene, consistency, video, qa, muse-video]
---

# Scene Consistency

Characters get reference contracts; locations usually don't — so locations drift:
layout changes, light flips, props change color. Most scene drift is not created
during generation. It is baked into an unaudited scene image and then faithfully
reproduced by every shot that references it. This skill governs scene assets
from lock-in to QA.

## 1. Locked master plates (pre-production gate)

1. Every recurring location gets a **locked master plate**: one wide shot that
   fixes the spatial layout, door/window positions, major furniture and props
   (position *and* color), key light direction, color temperature, and time of
   day. No shot may be generated for a location that has no locked plate.
2. For every camera angle used more than once (reverse angles, side angles),
   add an **empty plate** for that angle — the location with no characters in
   it. A single master view cannot hold a reverse angle; the model will invent
   the other side of the room.
3. **Audit the plate itself before first use.** Any mismatch against the script
   (wrong bedding color, wrong furniture, a missing or extra prop) is a
   source error: every referencing shot will inherit it. Fix the plate, not
   the shots.

## 2. Drift registry (one per location)

At lock-in, write down every driftable attribute so QA can check against it:

- **Layout**: relative positions of doors, windows, furniture
- **Light**: key light direction, color temperature, time of day
- **Props**: name, position, *specific* color, material — write checkable
  values ("dark grey duvet"), never vague ones ("dark bedding")
- **Forbidden changes**: elements that must never change (signage text,
  signature props, structural features)

## 3. Reference contract (generation)

1. Pass the locked scene plate in the reference images of **every** shot set
   in that location. Reference order: lead character → supporting characters →
   scene plate last.
2. One locked plate set per location, across all shots **and all episodes**.
   Never re-generate a "fresh" scene image mid-production, and never use a
   frame from a generated clip as the scene reference (clip frames carry
   characters and compression artifacts; drift compounds).
3. Plate upgrades: a new plate version must pass audit before it replaces the
   old one; retire the old version, label it superseded, and swap **every**
   reference to the new version — never mix versions. Log the change
   (date, reason).

## 4. Cross-shot QA

1. Review shots of the same location **side by side** (contact sheet), never
   in isolation.
2. Check each shot against the drift registry: layout / light direction /
   color temperature / prop positions / prop colors / forbidden changes.
   Any mismatch is a reject: first diagnose the source (wrong plate
   referenced? plate itself wrong? this shot drifted?) before deciding
   whether to fix the plate or re-generate the shot.
3. When a new episode reuses a location, compare its first shot against the
   previous episode's same-location shots *before* generating the rest.

## 5. Division of labor

- This skill owns scene **assets**: lock-in, registry, referencing, replacement.
- Character identity gates, per-frame rejection checklists, and cross-shot
  reference chaining are separate concerns — pair this with your character
  consistency and frame-QA skills.
- Model note (Muse Video 2): keep scene-critical shots as single-shot
  requests; multi-shot requests have been reported to drop or reorder later
  shots once the total runs past ~20 seconds, which silently breaks the
  reference contract above.
