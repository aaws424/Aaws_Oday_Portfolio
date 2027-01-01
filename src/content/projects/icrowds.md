---
title: iCrowds
role: Blender Add-on Developer & Designer
period: Winter 2026
company: Parametra
order: 3
summary: A suite of six connected crowd systems for Blender — static scatter, stadiums, walkers, task-driven city agents, crowd flow and ragdolls — that share agents and tools and plug into iCity's procedural cities.
tags: [Python, Blender API, Crowd simulation, Ragdoll physics]
stats:
  - { value: '400+', label: 'product sales on Superhive' }
  - { value: '6', label: 'connected crowd systems' }
  - { value: '2.21', label: 'current version' }
highlights:
  - Worked across six connected crowd systems — scatter, stadium, walkers, city, fluid and ragdoll — so a crowd made in one system can be handed to another.
  - Built static crowds on the ground, curves, mesh vertices and stadium seats, tied into procedural stadium generation, with density, rotation, clothing, LOD and animation controls.
  - Created walkers that follow drawn curves with density and speed controls and self-collision avoidance.
  - Implemented task-driven city agents on iCity sidewalks (eat, use the restroom…) prioritised by importance, moving on to the next task when one is done.
  - Developed a crowd-flow system that takes crowds from any other system and steers them with guide curves, attractors and repellers.
  - Built ragdolls with smooth animation-to-ragdoll blending, triggered by hitbox, time or distance, assembled from Blender physics and constraints.
cover: ../../assets/projects/icrowds/stadium.webp
coverAlt: A packed stadium populated with the iCrowds stadium system
gallery:
  - { src: ../../assets/projects/icrowds/city-street.webp, alt: 'A busy city intersection populated with iCrowds' }
  - { src: ../../assets/projects/icrowds/distribution-ui.webp, alt: 'The fluid system steering a crowd around an obstacle, with the iCrowds panel: density, spacing, seed and weight paint' }
  - { src: ../../assets/projects/icrowds/queue-path.webp, alt: 'Walkers following a drawn curve through a gate' }
  - { src: ../../assets/projects/icrowds/night-street.webp, alt: 'Pedestrians on a dark, wet city street' }
videos:
  - { id: QRKDR6zPRIY, title: 'iCrowds 2 — the ragdoll system' }
  - { id: zrHNITv1fE0, title: 'iCrowds trailer — realistic 3D crowd animation in Blender' }
  - { id: u001cFpy_Eo, title: 'Ragdoll physics: realistic falls and collisions' }
  - { id: kGtb19F2J6Q, title: 'Full tutorial: animating crowds step by step (52 min)' }
links:
  - { label: 'View on Superhive', url: 'https://superhivemarket.com/products/icrowds' }
---

## Overview

iCrowds is Parametra's crowd add-on for Blender. It is not one tool but a set of crowd systems that work together. Static systems fill stadiums, parks
and streets with people; dynamic systems make them walk, follow daily tasks or flow as a crowd; the ragdoll
system turns any of them into physics-driven characters. Crowds created by one system can be passed to
another, and the city and stadium systems connect directly to procedural generation. It ships on Superhive
(formerly Blender Market) for Blender 4.5, rendering in both Cycles and EEVEE.

## Breakdown

### Static crowds

**Scatter systems** place people on the ground, along curves or on mesh vertices. Every scattered crowd
exposes density, rotation, clothing, LOD and animation controls, so the same tool covers a few background
figures or thousands of spectators.

**Stadium system.** Works with instancing to put crowds on objects such as chairs, and connects to chair
systems and procedural stadium generation, so the stands and the people in them are built together.

### Dynamic crowds

**Walkers.** Crowds move along drawn curves with animations, density and speed controls, and avoid
colliding with each other.

**City agents.** Paired with iCity's city generation, this system populates walkable areas such as
sidewalks. Each agent follows a task system — eat, use the restroom and so on — with importance levels,
and moves on to its next task when one is done.

**Crowd flow (fluid system).** Takes crowds from any other system as input and moves them as a flow,
guided by drawn curves, attractor objects and repel objects.

### Ragdolls

Placeholders are scattered and moved with the same tools as the fluid system. Pressing **Populate**
replaces them with animated characters that blend smoothly into ragdolls. Ragdoll physics can be triggered
by a hitbox, a time or a distance, and the ragdolls themselves are built from Blender physics and
constraints.

### Procedural outfits

Clothing is assembled per agent. Weights are transferred from the body automatically so garments deform
with the rig, and overlapping layers are pushed apart so they don't intersect.
