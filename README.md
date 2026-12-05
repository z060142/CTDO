# CORTDO for CRYENGINE 5.7.1

Circular occluder ray-traced directional occlusion (CORTDO, CTDO for short): a replacement for the sampling of CRYENGINE's SSDO that keeps its place in the
renderer (same buffer, same lighting code) but measures about five times closer to ray traced occlusion.

This repository holds the change as a patch against CRYENGINE 5.7.1, the tools that measure it and the design notes.
[繁體中文說明](README.zh-TW.md)

> **SVOGI hand-over:** the [`svogi-handoff`](https://github.com/z060142/CTDO/tree/svogi-handoff) branch additionally lets the voxel GI (SVOGI) use the ray masks of CORTDO and carves the voxels with the depth buffer: less light leaking and over-darkening, contact shadows from objects smaller than a voxel. Experimental, with a patch of its own. This branch leaves SVOGI untouched.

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

Shared by methods 1 and 2:

- a 16x16 interleaved sampling pattern with two edge aware 4x4 filter passes, so it is free of visible noise without temporal anti aliasing
- a temporal accumulation of its own (`r_ssdoCTTemporal`) for the modes without jitter, built like the temporal anti aliasing of the engine: the history is reprojected with the camera and the velocity of moving objects and clipped by the deviation of the neighborhood. With SMAA 2TX and TSAA the anti aliasing of the engine resolves the occlusion and it switches itself off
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

## Applying the patch

The patch touches seven files of the renderer and its shaders:

```
Code/CryEngine/RenderDll/Common/RendererCVars.cpp
Code/CryEngine/RenderDll/Common/RendererCVars.h
Code/CryEngine/RenderDll/XRenderD3D9/GraphicsPipeline/ScreenSpaceObscurance.cpp
Code/CryEngine/RenderDll/XRenderD3D9/GraphicsPipeline/ScreenSpaceObscurance.h
Code/CryEngine/RenderDll/XRenderD3D9/GraphicsPipeline/StandardGraphicsPipeline.cpp
Code/CryEngine/RenderDll/XRenderD3D9/GraphicsPipeline/TiledShading.cpp
Engine/Shaders/HWScripts/CryFX/DeferredShading.cfx
```

From the root of a CRYENGINE 5.7.1 source tree:

```
git apply --check path/to/CORTDO/patches/cortdo-cryengine-5.7.1.patch
git apply path/to/CORTDO/patches/cortdo-cryengine-5.7.1.patch
```

Then rebuild the renderer modules (`CryRenderD3D11`, `CryRenderD3D12`, `CryRenderVulkan`). No other module changes.
The patch file keeps the line endings of the engine sources (CRLF), so don't let an editor or git convert it.

To try it on a binary installation of the engine, copy the three renderer DLLs into `bin/win_x64` and
`DeferredShading.cfx` as a loose file into `engine/Shaders/HWScripts/CryFX/`. `Tools/SSDOEval/ssdo_eval.py deploy` does that.

## Console variables

| cvar | default | |
|---|---|---|
| `r_ssdoMethod` | 0 | 0 SSDO, 1 CORTAO, 2 CORTDO, 3 reference |
| `r_ssdoCTQuality` | 2 | samples per pixel: 8, 12, 16, 24, 32 for 0 to 4 |
| `r_ssdoCTRadius` | 1.5 | radius in meters |
| `r_ssdoCTMaxScreenRadius` | 0.3 | limit of the radius on screen |
| `r_ssdoCTTemporal` | 1 | temporal accumulation of its own, switches itself off with SMAA 2TX and TSAA |
| `r_ssdoCTTemporalFrames` | 8 | length of the accumulation in frames |
| `r_ssdoCTDetail` | 2 | occlusion of normal map detail, CORTDO only. 1 is the analytic amount, 0 off, 3 is about what the native SSDO shows |
| `r_ssdoCTOverlap` | 2 | overlap correction of CORTDO: 0 none, 1 per occluder, 2 global |
| `r_ssdoCTRays` | 32 | rays of the overlap mask: 16, 32, 64 |
| `r_ssdoCTPattern` | 2 | 0 automatic, 1 4x4, 2 16x16 |
| `r_ssdoCTBackfaceBoost` | 0.5 | how much back facing occluders are extended |
| `r_ssdoCTAmountDirect` | 1.8 | strength on direct light for methods 1 to 3 |
| `r_ssdoCTAmountReflection` | 1.8 | strength on probe specular for methods 1 to 3 |
| `r_ssdoDebug` | 0 | 1 shows the visibility, 2 the occlusion direction |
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
```

## Known limits

- Only run on DX11. DX12 and Vulkan compile but were not executed.
- Measured in the game launcher without anti aliasing. With TSAA and the own accumulation off, CORTAO and CORTDO flicker slightly more than the native SSDO on fine geometry in one game level; the cause has not been looked into.
- The temporal accumulation reads the velocity buffer for moving objects, but that has not been measured: the test scene has none.
- GPU cost has not been measured.
- At the same strength the new methods darken direct light next to occluders more than the native SSDO, because the contact occlusion is stronger.
- On low polygon curved meshes the normal detail term also sees the difference between vertex and face normals. Not checked on such meshes yet.

## Credits and licenses

- CORTAO is a port of the CORTAO reference implementation, Copyright (c) 2026 Daniel Isheden, MIT license. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
- The patch modifies source code of CRYENGINE and contains lines of it as context. Using it requires a CRYENGINE license and is subject to the CRYENGINE license agreement.
- The Sponza model in the screenshots is Crytek's, from the Khronos glTF sample models. It is not part of this repository.
