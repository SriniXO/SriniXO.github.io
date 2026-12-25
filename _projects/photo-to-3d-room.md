---
title: Photo to 3D room
order: 2
summary: One photo of a room becomes a 3D room you can walk around, with a size estimate for each object it finds. It runs on a laptop with a 6 GB graphics card.
tools: Depth Anything 3, SAM 3, SAM 3D Objects, three.js, Rapier
repo: https://github.com/SriniXO/Photo-to-3D-Scene-Twin
demo: https://srinixo.github.io/Photo-to-3D-Scene-Twin/
figure: room.jpg
alt: A home office rebuilt as a 3D model, with the original photo in the corner.
result: One photo of my room became a 3D model with six object meshes in 9.5 minutes, on an RTX 3050 laptop.
byline: Personal research project, on a 6 GB laptop GPU
caption: My room rebuilt in 3D, with the photo it came from.
tag: vision
---
## How it works

1. Depth Anything 3 estimates real distances, in metres, from the single photo.
2. SAM 3 or Mask2Former finds the floor, the walls and the objects.
3. A room builder turns those into simple shapes with sizes and positions.
4. SAM 3D Objects gives each object a realistic mesh.
5. A browser simulator, built with three.js and the Rapier physics engine, shows the room beside the photo.

## What works today

On a Windows laptop with an RTX 3050, one photo of my own room became a room with six real object shapes in 9.5 minutes. The photo never leaves the PC.

## Limits

This is a research prototype. Sizes are estimates, and the object finder still misses things. Without an NVIDIA card it can use Kaggle's free GPUs, but that route makes simple shapes only and has not been confirmed from start to finish.
