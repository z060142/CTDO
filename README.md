# CORTDO for CRYENGINE 5.7.1

Circular occluder ray-traced directional occlusion (CORTDO, CTDO for short): a replacement for the sampling of CRYENGINE's SSDO that keeps its place in the
renderer (same buffer, same lighting code) but measures about five times closer to ray traced occlusion.

This repository holds the change as a patch against CRYENGINE 5.7.1, the tools that measure it and the design notes.
[繁體中文說明](README.zh-TW.md)

![Sponza with CORTDO, light propagation volumes, height map AO and TSAA](docs/images/sponza_atrium.jpg)

Left: lighting without ambient occlusion. Right: with CORTDO. Both with light propagation volumes as the only indirect light.

![Without AO and with CORTDO](docs/images/lit_noao_vs_ctdo.jpg)

The occlusion buffer of the native SSDO (left) and of CORTDO (right):

![Occlusion buffers](docs/images/ao_buffer_ssdo_vs_ctdo.jpg)

## What it is

`r_ssdoMethod` selects how the directional occlusion buffer is computed:

| value | method |
|---|---|
| 0 | native SSDO (unchanged, default) |
| 1 | CORTAO: a port of the [reference implementation](https://github.com/theagentd/CORTAO) by Daniel Isheden. Depth buffer samples become discs that mark the rays of a fixed set they block, the visibility is the share of unmarked rays |
| 2 | CORTDO: the analytic spherical cap amounts of the native SSDO, with the ray masks of CORTAO only used to correct for occluders that overlap |
| 3 | a screen space reference that accumulates rays marched through the depth buffer over many frames, for debugging |
| 4 | experimental: the picture of the native SSDO (method 0), a reduced pass of CORTDO only draws the ray masks for SVOGI (`r_ssdoCTVoxelHandoff`), unfiltered and with rays that change every frame |

Shared by methods 1 and 2:

- a 16x16 interleaved sampling pattern with two edge aware 4x4 filter passes, so it is free of visible noise without temporal anti aliasing
- a temporal accumulation of its own (`r_ssdoCTTemporal`) built like the temporal anti aliasing of the engine: the history is reprojected with the camera and the velocity of moving objects and clipped by the deviation of the neighborhood. It also runs next to SMAA 2TX and TSAA, the anti aliasing of the engine then works on its result (until 2026-12-31 it switched itself off there; set `r_ssdoCTTemporal 0` for that behavior)
- height map AO applies as with the native SSDO

CORTDO adds occlusion of normal map detail (`r_ssdoCTDetail`): the mortar lines and scratches the native SSDO shows are kept. CORTAO stays the plain port and does not have it.

Everything else is untouched: the result goes into the same bent normal target and tiled shading applies it as before.

## Measured

Against a ray traced geometric truth (a test level of boxes, the occlusion of every pixel traced offline from its captured world position), 1280x720, radius 1 m, 16 samples, no temporal AA:

| method | MSE x1e4 | bias | grain x1e3 | blotch x1e3 |
|---|---|---|---|---|
| native SSDO | 41.73 | +0.0165 | 2.14 | 2.98 |
| CORTAO | 7.24 | +0.0009 | 1.39 | 2.19 |
| CORTDO | 8.22 | +0.0027 | 1.02 | 1.84 |
| CORTAO, temporal accumulation | 6.80 | +0.0011 | 1.53 | 2.56 |
| CORTDO, temporal accumulation | 7.60 | +0.0028 | 1.12 | 2.15 |

After a camera move at 6 m/s the error is back to that of a resting camera within 4 to 8 frames.
How this is measured, and what is not covered, is in [docs/CORTDO-design.zh-TW.md](docs/CORTDO-design.zh-TW.md) (Traditional Chinese).

## SVOGI hand-over (experimental)

From the `svogi-handoff` branch on, the patch also changes the diffuse tracing of the voxel GI (SVOGI, `e_svoTI_*`). Use `main` for CORTDO alone, with SVOGI untouched.

![Cornell box: stock SVOGI and the hand-over](docs/images/svogi_cornell_stock_vs_handoff.jpg)

SVOGI at its default precision (left) and with the hand-over switched on (right).

![Bistro: stock SVOGI and the hand-over with carving](docs/images/svogi_bistro_stock_vs_handoff_carve.jpg)

Stock SVOGI (left) and hand-over 1 with carving (right). The overall brightness is the same; recesses are no longer murky, and the scooter and the menu boards get contact shadows.

The modes with light bounces (`e_svoTI_IntegrationMode` 1 and 2, multiple bounces) were run in both scenes as well, with hand-over, bounce and carving all on:

![Cornell box: multiple bounces, hand-over and carving](docs/images/svogi_cornell_bounces.jpg)

![Bistro: multiple bounces, hand-over and carving](docs/images/svogi_bistro_bounces.jpg)

The voxels of SVOGI are coarser and thicker than the geometry, so recesses come out too dark, small objects don't block light and voxel data bleeds to the other side of walls. On this branch its diffuse rays use the ray masks of CORTDO:

- **Hand-over** (`r_ssdoCTVoxelHandoff`): the first `r_ssdoCTRadius` meters of a ray are decided by the mask. A ray blocked by an occluder on screen ends there; a ray known to be free starts tracing voxels behind the mask radius; a ray the mask can't decide (off screen, hidden behind a closer surface) is traced through the voxels as before.
- **Screen-space voxel carving** (`r_ssdoCTVoxelHandoffCarve`): during the trace, every voxel sample at a place the camera sees through (in front of the depth buffer) counts as empty. The voxel data itself is untouched.
- **Bounce** (`r_ssdoCTVoxelHandoffBounce`): in the modes with light bounces, a blocked ray takes the colour of the surface blocking it from the last frame.

To switch it on:

```
r_ssdoMethod 2
r_ssdoCTVoxelHandoff 1
r_ssdoCTVoxelHandoffCarve 1
```

Against the truth of "what SVOGI would output if its rays were exact", sky light occlusion only, mean squared error x1e4:

| setting | far view | close view |
|---|---|---|
| stock SVOGI | 190.3 | 378.1 |
| SVOGI x CORTDO (how the engine stacks them) | 284.0 | 498.9 |
| hand-over 1 | 57.1 | 145.3 |
| carving alone | 25.7 | 46.9 |
| hand-over 1 + carving | 13.5 | 25.7 |
| hand-over 2 + carving | 15.7 | 16.3 |

The method, how it was measured, the variants that were tried and removed and what is not covered are in [docs/SVOGI-handoff.zh-TW.md](docs/SVOGI-handoff.zh-TW.md) (Traditional Chinese).

## Wide depth

Next to the SVOGI hand-over this branch lets CORTAO and CORTDO count occluders outside of the picture as well. It does not need SVOGI.

![Sponza lion wall: reference, off, near layer](docs/images/wide_depth_sponza_lion.jpg)

Occlusion buffer. Left: reference (the same position drawn with twice the field of view and cropped to its center, so it sees the geometry outside of the picture). Middle: off, the occlusion at the bottom and at both sides is missing. Right: near layer on.

Screen-space occlusion only knows what is in the depth buffer. A sample outside of the picture has no data, so the occlusion fades towards the edges of the screen and changes as the camera turns. Close to an object the radius gets larger on screen, and so does the affected area.

This branch draws one or two depth-only views from the position of the camera with a wider field of view (through the pipeline of the sun shadows). Samples outside of the picture read them instead:

- **Near layer** (`r_ssdoCTWideDepth 1`): twice the extent of the screen, drawn up to about ten times the radius.
- **Far layer** (`r_ssdoCTWideDepth 2`): one more view with 1.25 times the extent that draws further. In the measured views it was no better than the near layer alone.
- **Limit of the radius on screen**: `r_ssdoCTMaxScreenRadius` now goes up to 2 instead of 0.5, and the near layer grows with it (up to 4.5 times the screen). Occlusion that disappears when getting close to an object is this limit at work, not the radius.

To enable it (needs a sun with shadows):

```
r_ssdoMethod 2
r_ssdoCTWideDepth 1
r_ssdoCTMaxScreenRadius 0.6
```

Mean squared error x1e4 in a band along each edge of the screen (against the reference described above), off → near layer:

| View | left | right | top | bottom |
|---|---|---|---|---|
| Sponza court, level | 37 → 0.6 | 358 → 1.9 | 45 → 1.6 | 68 → 3.1 |
| Sponza lion wall, level | 232 → 0.5 | 265 → 0.9 | 0.2 → 0.1 | 747 → 0.7 |
| Sponza court, 45° down | 48 → 0.7 | 150 → 3.1 | 37 → 4.8 | 31 → 0.1 |
| Sponza court, 35° up | 19 → 0.7 | 242 → 4.1 | 31 → 1.4 | 48 → 5.2 |

It costs about 0.1 to 0.3 ms in Sponza at 1600x900. The method, how it was measured and what is not covered are in [docs/wide-depth.zh-TW.md](docs/wide-depth.zh-TW.md) (Traditional Chinese).

## Applying the patch

The patch touches 25 files of the 3D engine, the renderer and its shaders (the ten of CORTDO and the SVOGI hand-over and fifteen of the wide depth):

```
Code/CryEngine/Cry3DEngine/3dEngine.cpp
Code/CryEngine/Cry3DEngine/LightEntity.cpp
Code/CryEngine/Cry3DEngine/LightEntity.h
Code/CryEngine/Cry3DEngine/ObjectsTree.cpp
Code/CryEngine/Cry3DEngine/ObjectsTree.h
Code/CryEngine/Cry3DEngine/cvars.cpp
Code/CryEngine/Cry3DEngine/terrain.cpp
Code/CryEngine/Cry3DEngine/terrain_sector_render.cpp
Code/CryEngine/RenderDll/Common/RenderView.cpp
Code/CryEngine/RenderDll/Common/RenderView.h
Code/CryEngine/RenderDll/Common/RendererCVars.cpp
Code/CryEngine/RenderDll/Common/RendererCVars.h
Code/CryEngine/RenderDll/Common/Shadow_Renderer.h
Code/CryEngine/RenderDll/XRenderD3D9/D3DShadows.cpp
Code/CryEngine/RenderDll/XRenderD3D9/D3D_SVO.cpp
Code/CryEngine/RenderDll/XRenderD3D9/GraphicsPipeline/ScreenSpaceObscurance.cpp
Code/CryEngine/RenderDll/XRenderD3D9/GraphicsPipeline/ScreenSpaceObscurance.h
Code/CryEngine/RenderDll/XRenderD3D9/GraphicsPipeline/ShadowMap.cpp
Code/CryEngine/RenderDll/XRenderD3D9/GraphicsPipeline/ShadowMap.h
Code/CryEngine/RenderDll/XRenderD3D9/GraphicsPipeline/StandardGraphicsPipeline.cpp
Code/CryEngine/RenderDll/XRenderD3D9/GraphicsPipeline/TiledShading.cpp
Engine/Shaders/HWScripts/CryFX/CommonSVO.cfi
Engine/Shaders/HWScripts/CryFX/CommonShadowGenPass.cfi
Engine/Shaders/HWScripts/CryFX/DeferredShading.cfx
Engine/Shaders/HWScripts/CryFX/Total_Illumination.cfx
```

From the root of a CRYENGINE 5.7.1 source tree:

```
git apply --check path/to/CORTDO/patches/cortdo-wide-depth-cryengine-5.7.1.patch
git apply path/to/CORTDO/patches/cortdo-wide-depth-cryengine-5.7.1.patch
```

Then rebuild `Cry3DEngine` and the renderer modules (`CryRenderD3D11`, `CryRenderD3D12`, `CryRenderVulkan`). No other module changes.
The patch contains everything of `main` and goes onto a clean 5.7.1; don't apply it on top of the patch of `main`.
The patch file has the line endings of the engine sources as git stores them (LF), so don't let an editor or git convert it.

To try it on a binary installation of the engine, copy `Cry3DEngine.dll` and the three renderer DLLs into `bin/win_x64` and
`DeferredShading.cfx`, `Total_Illumination.cfx`, `CommonSVO.cfi` and `CommonShadowGenPass.cfi` as loose files into `engine/Shaders/HWScripts/CryFX/`. `Tools/SSDOEval/ssdo_eval.py deploy` does that.

## Console variables

| cvar | default | |
|---|---|---|
| `r_ssdoMethod` | 0 | 0 SSDO, 1 CORTAO, 2 CORTDO, 3 reference, 4 SSDO with the masks of CORTDO for SVOGI |
| `r_ssdoCTQuality` | 2 | samples per pixel: 8, 12, 16, 24, 32 for 0 to 4 |
| `r_ssdoCTRadius` | 1.5 | radius in meters |
| `r_ssdoCTMaxScreenRadius` | 0.3 | limit of the radius on screen (fraction of the screen height, 0.01 to 2). Close to an object this is what limits the radius; above 0.4 it needs `r_ssdoCTWideDepth` |
| `r_ssdoCTWideDepth` | 0 | depth around the screen for methods 1 and 2, needs a sun with shadows. 1 near layer (twice the extent of the screen), 2 adds the far layer (1.25 times) |
| `r_ssdoCTWideDepthResolution` | 1024 | resolution of each layer |
| `r_ssdoCTWideDepthNearDistance`, `r_ssdoCTWideDepthFarDistance` | 0, 0 | how far the near and the far layer draw (meters). 0 is automatic: about ten times `r_ssdoCTRadius` for the near layer, four times that for the far layer |
| `r_ssdoCTTemporal` | 1 | temporal accumulation of its own, also runs next to SMAA 2TX and TSAA |
| `r_ssdoCTTemporalFrames` | 8 | length of the accumulation in frames |
| `r_ssdoCTDetail` | 2 | occlusion of normal map detail, CORTDO only. 1 is the analytic amount, 0 off, 3 is about what the native SSDO shows |
| `r_ssdoCTOverlap` | 2 | overlap correction of CORTDO: 0 none, 1 per occluder, 2 global |
| `r_ssdoCTRays` | 32 | rays of the overlap mask: 16, 32, 64 |
| `r_ssdoCTPattern` | 2 | 0 automatic, 1 4x4, 2 16x16 |
| `r_ssdoCTBackfaceBoost` | 0.5 | how much back facing occluders are extended |
| `r_ssdoCTAmountDirect` | 1.8 | strength on direct light for methods 1 to 3 |
| `r_ssdoCTAmountReflection` | 1.8 | strength on probe specular for methods 1 to 3 |
| `r_ssdoCTVoxelHandoff` | 0 | the diffuse rays of SVOGI use the masks of CORTDO, needs `r_ssdoMethod 2` or `4` and `r_ssdoCTRays 32`. 1 three states, 2 two states (undecided counts as free) |
| `r_ssdoCTVoxelHandoffBounce` | 1 | blocked rays take bounce light from the last frame, only with `e_svoTI_IntegrationMode` 1 and 2 |
| `r_ssdoCTVoxelHandoffCarve` | 0 | screen-space voxel carving. Made for hand-over 1 and 2; alone it is too bright next to occluders |
| `r_ssdoDebug` | 0 | 1 shows the visibility, 2 the occlusion direction; 12 to 16 check the two layers of the wide depth |
| `r_ssdoRefThickness`, `r_ssdoRefFrames` | 1.0, 256 | of the reference method |

The existing `r_ssdo` and `r_ssdoAmountAmbient` keep working for all methods. `r_ssdoAmountDirect` and `r_ssdoAmountReflection` only act on the native SSDO, which keeps its look; the new methods have the two cvars above.

The defaults are a set tuned by eye in a game level, not the measured one. `Tools/SSDOEval/defaults_measured.cfg` holds the former values, the ones the numbers above were measured with (`r_ssdoCTDetail` 3, automatic pattern, strengths of the native SSDO).

## Tools

`Tools/SSDOEval` goes into the same place of the engine source tree. Run with [uv](https://docs.astral.sh/uv/):

```
uv run Tools/SSDOEval/check_shader.py                               # compiles the shader section with fxc, checks for constructs CryFX can't parse
uv run Tools/SSDOEval/ssdo_eval.py setup  --engine <binary engine>  # creates the test project
uv run Tools/SSDOEval/ssdo_eval.py deploy --engine <binary engine>
uv run Tools/SSDOEval/ssdo_eval.py suite  --engine <binary engine>  # static camera against the geometric truth
uv run Tools/SSDOEval/ssdo_eval.py sweep  --engine <binary engine>  # back face boost and temporal length, one value at a time
uv run Tools/SSDOEval/ssdo_eval.py motion --engine <binary engine>  # moving camera and flicker
uv run Tools/SSDOEval/svogi_eval.py setup --engine <binary engine>  # test project with the boxes marked for static voxelization
uv run Tools/SSDOEval/svogi_eval.py suite --engine <binary engine>  # SVOGI with and without hand-over and carving against the truth (--view far|close)
uv run Tools/SSDOEval/svogi_eval.py split --engine <binary engine>  # where the surfaces blocking the rays are: on screen, off screen or hidden
uv run Tools/SSDOEval/cornell_box.py setup --engine <binary engine> # Cornell box project
uv run Tools/SSDOEval/cornell_box.py play  --engine <binary engine> # starts the launcher with SVOGI on, the rest is up to the console
```

## Known limits

- Only run on DX11. DX12 and Vulkan compile but were not executed.
- Measured in the game launcher without anti aliasing. With TSAA and the own accumulation off, CORTAO and CORTDO flicker slightly more than the native SSDO on fine geometry in one game level; the cause has not been looked into.
- The own accumulation next to SMAA 2TX and TSAA was measured in Sponza only (section 10.13 of the design document): the lit image shows no difference worth mentioning either way, the occlusion buffer is 5 to 8 percent softer and takes longer to settle after a camera move. Moving objects, the editor and the cost were not measured.
- The temporal accumulation reads the velocity buffer for moving objects, but that has not been measured: the test scene has none.
- GPU cost has not been measured.
- SVOGI hand-over: D3D12 and Vulkan crash in the SVOGI test scene, but so do the stock DLLs of the engine at the same place, so it could not be verified on these two back ends.
- SVOGI hand-over: the gain in accuracy fades as the camera backs away (a thirteenth of the stock error at 4.6 m, a little under half at 24.6 m), mainly limited by `e_svoTI_ResScaleBase`. The modes 1 and 2 with light bounces were checked by eye in the Cornell box and the Bistro, not measured against a truth; dynamic objects and stability in motion have not been measured either.
- Wide depth: only measured in the game launcher, on DX11, with a still camera. Whether vegetation and characters outside of the picture get into the depth views was not tested; performance and noise with a raised limit of the screen radius were not measured; Bistro was not tested.
- Wide depth: it does nothing in a level without a sun or with a sun that casts no shadows.
- At the same strength the new methods darken direct light next to occluders more than the native SSDO, because the contact occlusion is stronger.
- On low polygon curved meshes the normal detail term also sees the difference between vertex and face normals. Not checked on such meshes yet.

## Credits and licenses

- CORTAO is a port of the CORTAO reference implementation, Copyright (c) 2026 Daniel Isheden, MIT license. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
- The patch modifies source code of CRYENGINE and contains lines of it as context. Using it requires a CRYENGINE license and is subject to the CRYENGINE license agreement.
- The Sponza model in the screenshots is Crytek's, from the Khronos glTF sample models. It is not part of this repository.
- The Bistro scene in the screenshots is the Amazon Lumberyard Bistro (Open Research Content Archive, CC BY 4.0). It is not part of this repository.
