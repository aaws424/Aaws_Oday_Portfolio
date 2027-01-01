---
title: iCars
role: Blender Add-on Developer & Designer
period: Winter 2025
company: Parametra
order: 4
summary: Vehicle animation, drivable physics and city traffic for Blender — a drift-aware path animation tool, a game-style driving system with full physics control, and traffic simulation on iCity's procedural cities.
tags: [Python, Blender API, Vehicle physics, Traffic simulation]
stats:
  - { value: '300+', label: 'product sales on Superhive' }
  - { value: '700+', label: 'product downloads' }
  - { value: '3', label: 'core systems' }
highlights:
  - Built a path-based animation system — draw a curve, and the car's drift is precomputed with a preview of where the car will be further along the path; drift angle and speed are edited in a GUI.
  - Developed a drivable physics system — keyboard-controlled like a game — on a custom Python physics model that exposes weight, suspension stiffness and the other vehicle properties.
  - Created a traffic system that connects to iCity's procedural city generation and simulates realistic traffic across a city block, with roundabouts, stops and speed limits.
  - Added dynamic tire marks that follow the car as it drifts.
cover: ../../assets/projects/icars/rain-street.webp
coverAlt: A double-decker bus and a sports car on a wet city street
gallery:
  - { src: ../../assets/projects/icars/aerial-traffic.webp, alt: 'City-scale traffic simulation, seen from above' }
  - { src: ../../assets/projects/icars/lane-debug.webp, alt: 'Vehicles following lane markers in the traffic debug view' }
  - { src: ../../assets/projects/icars/rig-controls.webp, alt: 'Vehicle rig with steering and wheel controls' }
  - { src: ../../assets/projects/icars/vehicle-lineup.webp, alt: 'The rigged vehicle library' }
videos:
  - { id: -u5-2Ciz9RQ, title: 'iCars 2 — smoke, rigging and traffic' }
  - { id: cBFsK-0L3eo, title: 'Cinematic traffic simulation, synchronized with iCity' }
  - { id: t1Fe5QZlaOk, title: 'iCars Free: curve-controlled driving, drift, speed and ghost preview' }
  - { id: lBhfQFehh-U, title: 'Cinematic crash VFX without keyframes' }
links:
  - { label: 'View on Superhive', url: 'https://superhivemarket.com/products/icars' }
---

## Overview

iCars is Parametra's vehicle add-on for Blender. It covers the three things artists need from cars in a scene: animating a hero car quickly, driving one
with believable physics, and filling a whole city with traffic. It is sold on Superhive as a full bundle or
as separate Vehicles, Animation and Traffic packs, plus a free edition.

## Breakdown

### Animation system

The artist draws a path and the system precomputes how the car will drift along it, previewing where the
car will be further down the curve. Drift angle and speed are adjusted in a GUI and the preview updates,
so a car animation becomes a matter of editing a curve and a few values instead of keyframing by hand.
Tire marks are generated as the car slides.

### Physics system

Any car can be driven with the keyboard, like in a game. Underneath is a custom physics model written in
Python, with every property exposed: weight, suspension stiffness and the rest of the vehicle's handling.

### Traffic system

Connected to iCity's procedural city generation, the traffic system simulates realistic traffic across a
city block — vehicles follow the lanes and handle roundabouts, stops and speed limits — so a generated city
comes with traffic already flowing.

### Vehicle library and rigging

Cars are rigged with steering and wheel controls and live in a vehicle browser, which custom car models
can be added to.
