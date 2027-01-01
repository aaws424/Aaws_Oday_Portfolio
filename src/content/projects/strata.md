---
title: STRATA
role: Creator and developer · My own product
period: '2026'
order: 1
featured: true
summary: A Blender add-on for whole landscapes, from the first noise layer to the last tree — GPU-eroded terrain, materials, forests, seasons and game-engine export. Designed, built and sold by me on Superhive.
tags: [Python, GLSL compute, Blender gpu module, Geometry Nodes, Simulation]
stats:
  - { value: '40', label: 'GLSL compute shaders' }
  - { value: '28', label: 'layer types' }
  - { value: '23', label: 'terrain presets' }
  - { value: '56', label: 'plant and rock species' }
highlights:
  - Non-destructive layer stack that runs on the GPU through Blender's gpu module and GLSL compute shaders, with a per-layer cache so live updates resume from the first changed layer.
  - Three hydraulic erosion models — droplet particles, a shallow-water pipe model (Mei et al.) and stream-power fluvial erosion — plus soil and bedrock, thermal, snow and wind erosion.
  - 'Forests that follow the terrain: Match Terrain plants trees, ground plants, rocks and cliffs between the shore and the snow line, with automatic level of detail.'
  - Seasons and wind for the whole forest. Leaves turn or fall, grass dries, evergreens stay, and gusts travel over the land.
  - Several terrains in one scene, each with its own layers, colours, materials and size.
  - 'Displace in Shader: renders lift a flat grid to full height with adaptive subdivision in Cycles, while the viewport stays light.'
  - A stack of 47 CC0 PBR materials placed by data maps such as slope, wear, deposit and flow.
  - Export for Unreal and Unity — height and data maps, splat maps, tiles, and the forest as a placement table with FBX or glTF models.
cover: ../../assets/projects/strata/cover.webp
coverAlt: The STRATA logo as snow-covered rocky ridges rising from dark green forest, seen from above
gallery:
  - { src: ../../assets/projects/strata/alpine-lake.webp, alt: 'Alpine lake under snow-capped peaks, with conifers down to the shore' }
  - { src: ../../assets/projects/strata/volcano-jungle.webp, alt: 'Volcano rising out of dense jungle' }
  - { src: ../../assets/projects/strata/autumn-lake.webp, alt: 'Autumn forest on the shores of a mountain lake' }
  - { src: ../../assets/projects/strata/canyon.webp, alt: 'Banded red canyon walls cut by erosion' }
  - { src: ../../assets/projects/strata/snow-forest.webp, alt: 'Snow-covered conifer forest below a mountain range' }
  - { src: ../../assets/projects/strata/mediterranean-bay.webp, alt: 'Turquoise bay between layered cliffs' }
  - src: ../../assets/projects/strata/seasons.webp
    alt: 'One landscape in spring, summer, autumn and winter, changed with the Season setting.'
    wide: true
  - src: ../../assets/projects/strata/workflow.webp
    alt: 'The same scene step by step: noise, erosion, materials, forest and winter.'
    wide: true
  - src: ../../assets/projects/strata/forests.webp
    alt: 'Forest presets inspired by real places: the Hallerbos bluebells, the Pando aspens and the Arashiyama bamboo grove.'
    wide: true
  - { src: ../../assets/projects/strata/arid-ridges.webp, alt: 'Arid ridges cut by radial erosion gullies, with volumetric clouds' }
  - { src: ../../assets/projects/strata/dendritic-valleys.webp, alt: 'Dendritic valley network carved through rolling uplands' }
  - src: ../../assets/projects/strata/erosion-models.webp
    alt: 'One base terrain through each hydraulic model, with the resulting flow maps: droplets cut fine gullies, the pipe model carves dendritic channels, stream power builds long valley networks.'
    wide: true
videos:
  - { id: SnZA4j8lxjo, title: 'Strata promo: six landscapes in 34 seconds' }
links:
  - { label: 'View on Superhive', url: 'https://superhivemarket.com/products/strata' }
---

## Overview

Strata takes a landscape from an empty Blender scene to a finished shot or a game-engine export. It is my own
product: I designed it, wrote it and sell it on Superhive for Blender 5.2 and newer.

1. **Shape.** Generate an eroded terrain from a preset or your own layers.
2. **Texture.** Place rock, grass, scree and snow where the ground calls for them.
3. **Plant.** Match Terrain adds a forest, rocks and cliffs that suit the terrain.
4. **Set the scene.** Choose the season and the wind.
5. **Deliver.** Render it, or export maps, plants and models for Unreal and Unity.

Every step stays editable: move a mountain, and the materials and the forest follow.

## What's new

- **1.5, December 2026:** several terrains in one scene, each with its own layers, materials and size.
- **1.4, December 2026:** forests, seasons and wind became part of Strata, along with Displace in Shader, splat
  maps, tiled export and a Generate that shows its progress and can be cancelled.
- **1.3, December 2026:** soil and bedrock erosion, gradient colouring, and a GPU preview that cuts a live update on
  a 2048² grid from 1.3 s to about 0.25 s.

## Architecture

```text
layer 0 ─► layer 1 ─► … ─► layer N ─► heightmap ─► data maps ─► color bake ─► mesh + attributes
          (each layer is one or more compute dispatches on a single R32F texture)
```

- **One heightmap, many passes.** Each layer reads and writes the same R32F image; its mask is evaluated on
  the "before" state, and a mask-apply pass blends before/after.
- **Layer cache.** The pipeline snapshots after every layer and resumes from the first changed one, which is
  what makes live slider updates usable at 2048². A `Bake` layer freezes everything above it on demand.
- **Data maps on demand.** Flow, slope, curvature, occlusion and lakes are computed from the heightmap only
  when a mask, the color bake or an export asks for them; wear and deposit add up every erosion layer.
- **Outputs.** A mesh with float attributes for Geometry Nodes, 32-bit EXR / 16-bit PNG export of every map, splat
  maps for the material layers, and the forest as a table of plants with their models.

## Three hydraulic models

**Droplet erosion.** Thousands of particles per dispatch, each following the gradient, picking up sediment
while its capacity (slope × speed × water) exceeds its load and dropping it when it doesn't. Erosion is
spread with a radial brush to avoid single-cell trenches, a rock-hardness map scales it, and wear, deposit
and water are accumulated with integer atomics into data maps.

**Shallow-water pipe model** (Mei, Decaudin & Hu 2007). Water flows between cells through virtual pipes;
sediment capacity follows either discharge (velocity × depth, for channels) or velocity (sheet erosion).
Stability tools — 3×3 erosion spreading, talus relaxation, a per-iteration height clamp and a dry-out phase
at the end — keep it from producing spikes and checkerboards.

**Stream-power erosion.** A landscape-evolution model, `dh = −K · A^m · S^n`, iterated with GPU flow
accumulation (warm-started from the previous iteration), hillslope diffusion and optional uplift. It produces
the long dendritic river valleys that particle methods cannot.

## Resolution independence

All erosion parameters are defined on a 512 reference grid. For a grid of size N, with r = N / 512:

| Quantity | Scaled by | Why |
|---|---|---|
| droplet count | r² | the same rain density over more cells |
| droplet lifetime | r | a cell is 1/r of a reference cell, so droplets travel the same world distance |
| slopes | × r | gradients are measured per reference cell |
| erosion per visit | ÷ r | each cell is visited r times more often |
| evaporation, inertia | per-step rate ^ (1/r) | per-step rates become per-reference-cell rates |

A stack tuned at 512² therefore keeps the same look at 2048². It just costs more work: 16× the droplets, each
living 4× longer.

## Engineering for the GPU

- **No watchdog resets.** A single long dispatch trips the Windows GPU timeout (TDR) and takes Blender down. Long
  simulations run in bounded batches, and the interval between GPU syncs adapts to how fast each batch finishes.
- **40 compute shaders**, one per pass, compiled through Blender's `gpu` module.
- **Cancellable.** Generate reports the layer it is on, and stopping it keeps the previous terrain and the layers
  already cached.

## Performance

On a mid-range RTX 3050, half of the 23 presets build in under 3 seconds at 1024 × 1024, and the slowest takes
about 9.
