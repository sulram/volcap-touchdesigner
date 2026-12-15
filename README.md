# Volumetric capture in TouchDesigner

TouchDesigner tools that open volumetric captures delivered as
`mesh.json` + `mesh_*.bin` + `.mp4` directly, with no conversion step.

| File | What it is |
|---|---|
| `viewer.toe` | v1 - the simplest viewer: copy it into the capture folder and open it |
| `volcap.tox` | v2 - a component to drop into any project: mesh or point cloud, with scene lighting |
| `viewer_v2.toe` | example project for `volcap.tox` (camera, light, shadow, floor) |
| `volcap_points.tox` | v3 - outputs the capture as a POP point cloud, made for node-based work |
| `pointcloud_render.tox` | v3 - draws any POP point cloud as lit discs |
| `viewer_v3.toe` | example project for v3, with a Noise POP in the middle of the chain |

Requires TouchDesigner 2025.32050 or newer. Nothing else to install.

No capture data is included in this repository.

## The format

This is not Gaussian splatting. It is a sequence of textured meshes.

- `mesh_*.bin` holds one complete mesh per frame (about 30,000 triangles).
- `mesh.json` says where each frame starts inside the `.bin` files.
- the `.mp4` is the texture: one video frame per mesh.

Per frame, `mesh.json` points at an index buffer (`uint16`, three per triangle) and a
vertex buffer (13 `float32` per vertex: `x y z`, `u v`, then 8 unused values).

Every frame has a different mesh and a different texture atlas, so the mesh and the
video must be on exactly the same frame. One frame apart and the texture looks scrambled.
All three versions lock the mesh to the video frame that is actually on screen.

## v1 - viewer.toe

1. Copy `viewer.toe` into the capture folder (the one that holds `mesh.json`).
2. Open it. The capture plays in a loop, unlit.

## v2 - volcap.tox

1. Drag `volcap.tox` into your project. It is a Geometry COMP.
2. In **Capture File**, choose the capture's `mesh.json` or its `.mp4`
   (either one; the other files must be in the same folder).
3. Add it to a Render TOP with a camera, like any other geometry.

| Parameter | What it does |
|---|---|
| Capture File | the capture's `mesh.json` or `.mp4` |
| Play / Speed | play, pause and playback speed |
| Scrub + Frame | with Scrub on, shows the frame set in Frame (drive it with a slider, LFO, audio...) |
| Render As | **Mesh** or **Point Cloud** |
| Point Count | how many points, spread evenly over the surface |
| Point Size | diameter of each point, in scene units (metres) |
| Lighting | 0 = as filmed, no scene lighting; 1 = lit by the scene's lights |
| Roughness / Specular Level | how shiny the surface is when lit |

With **Lighting** above 0 the capture is lit and shadowed by the Render TOP's
Light, Ambient Light and Environment Light COMPs (PBR), and it casts shadows on other
objects. With Lighting at 1 and no lights in the scene, the capture is black.

`viewer_v2.toe` shows it all wired up. Copy it into a capture folder and it opens that
folder's `mesh.json` by itself, or pick the file in **Capture File**.

## v3 - point cloud for node-based hacking

v3 hands you the capture as ordinary TouchDesigner point data, so you can put any
POP between the source and the renderer.

```
volcap_points  ->  [ your POPs: Noise, Transform, Math, Force, Particle, Feedback, GLSL... ]  ->  pointcloud_render
```

**`volcap_points.tox`** reads the capture and outputs:

- a POP with three attributes per point: `P` (position), `N` (surface normal),
  `Color` (colour from the video)
- the same data as TOPs (`pos`, `normal`, `color`), one pixel per point, for TOP-based work

Parameters: Capture File, Play, Speed, Scrub, Frame and **Resolution**.
The point count is Resolution x Resolution (512 gives 262,144 points).

**`pointcloud_render.tox`** is a Geometry COMP that draws a small disc on every point,
coloured by `Color` and turned to face `N`.

| Parameter | What it does |
|---|---|
| Points (POP) | the POP to draw |
| Point Size | diameter of each disc, in scene units |
| Lit by Scene Lights | PBR material lit by the scene, or a flat unlit material |
| Roughness | how shiny the discs are when lit |
| Receive Shadows | off by default: the cloud still casts shadows on other objects, but the discs do not shadow each other, which would show up as dark speckles |

To use them: drop both into a project, set **Capture File** on `volcap_points`, wire its
POP output through your own POPs into a Null POP, and put that Null POP in
**Points (POP)** on `pointcloud_render`. Then add `pointcloud_render` to a Render TOP.

`viewer_v3.toe` is the same thing already wired, with three examples behind a Switch POP.
Change **Index** on `switch1` to pick one:

| Index | Example |
|---|---|
| 0 | no noise: the points as captured |
| 1 | `noise_all`: a Noise POP on every point |
| 2 | `group_20` + `noise_20`: every 5th point (20%) goes into a group, and only that group gets the noise |

Add your own branch between `points_in` and `switch1`.

The points are re-sampled on every video frame, so point number 100 is not the same
spot on the body from one frame to the next.

## How it works

| Operator | What it does |
|---|---|
| `tex1` (Movie File In TOP) | plays the `.mp4` |
| `info1` (Info CHOP) | reports which video frame is on screen (`last_index_uploaded`) |
| `loader` (Script TOP) | reads that frame's mesh from the `.bin` files and writes the position, UV and normal of every triangle corner into a float texture. The Python is in `loader_callbacks` |
| `samples` (Script TOP, v2 and v3) | decides which triangle each point of the cloud sits on |
| `mat1` (GLSL MAT, v1 and v2) | the vertex shader places every vertex from the `loader` texture; the pixel shader applies the video and, in v2, PBR lighting |
| `pos`, `normal`, `color` (GLSL TOPs, v3) | turn the two textures above into one clean pixel per point |
| `points` (TOP to POP, v3) | turns those pixels into POP points |

The capture has no normals. v2 and v3 compute smooth normals on every frame.

## Measured performance

Measured with a 3840x3840 texture, on captures of 377 and 2,772 frames.

| Mode | Frame rate |
|---|---|
| v1 mesh | 60 fps |
| v2 mesh, lit or unlit | 60 fps |
| v2 point cloud, up to 200,000 points | 60 fps |
| v2 point cloud, 1,000,000 points | about 45-50 fps |
| v3, Resolution 512 (262,144 points), lit, no noise or noise on every point | 60 fps |
| v3, Resolution 512, lit, noise on 20% of the points | 42-61 fps (varied between runs) |
| v3, Resolution 1024 (1,048,576 points) | about 35-50 fps |

## Limitations

- A Non-Commercial licence caps textures at 1280x1280, so the capture looks softer
  than with an Educational, Commercial or Pro licence.
- The texture already contains the studio lighting it was filmed with. Scene lighting
  is applied on top of that, so the result is plausible but not physically exact.
- In point cloud modes the points move every frame (the whole mesh changes), so the
  cloud shimmers.
- Big jumps in time (Scrub) take a moment, because H.264 has to decode from the
  previous keyframe.

## Acknowledgements

Made at [Computational Media and Arts (CMA)](https://cma.hkust-gz.edu.cn/), HKUST(GZ),
as a teaching tool for students working with volumetric capture.

The captures these tools were built for come from
[DREAMS](https://dreamscrf.hkust-gz.edu.cn/) (Dynamic Reconstruction and Applied Meta
Studio), the HKUST(GZ) central laboratory for 3D reconstruction and its applications in
XR and robotics.
