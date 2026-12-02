# Lighting proposals for OpenYAMM

I'm building Medusa, a dark underground city campaign in OpenYAMM. I compared the OpenYAMM 3.4 renderer with Arx Libertatis 1.3-dev and the Arx Fatalis DX11 Enhanced 0.1.0 fork. The test scene is the Arx Fatalis prologue, converted locally from my purchased copy. The proposals below are ordered by how much they would help dark indoor maps. The liquids notes also cover the OpenYAMM 3.5 code. A later section applies the bake proposals to the Xeen and Hesper maps that OpenYAMM ships.

[Current stand, all eight views](images/stand-c9-soft-cobwebs.jpg) · [Directional light on the same C9 bake](#1-directional-baked-lighting) · [C2 → current stand, torch corridor](images/torch-05.gif)

The current Arx test stand uses the C9 denoised bake (96 Cycles samples plus OIDN) and reduced cobweb opacity. All eight views use the same updated scene. The change is most visible in the torch corridor (05) and goblin hall (06). The C2 → C9 overview combines visible flame, dressing, lamp calibration and directional baking.

[Prototype and review steps](patches/PR.md) · [Xeen and Hesper](#applying-the-bake-proposals-to-xeen-and-hesper) · [Research notes in Russian](#research-and-patches) · [Medusa city pilot](#medusa-city-pilot) · [Liquids](#liquids)

## What OpenYAMM already does well

OpenYAMM already has per-pixel dynamic lights through LightGrid (up to 256 per frame on High), normal, roughness, metal, height and parallax maps, screen-space and planar reflections, lava, AO, bloom, grading and sharpening. Cycles bakes provide soft shadows and bounced light. Mist layers and volumes, animated flames with halos, and translucent dressing made the original test scene much closer to Arx Libertatis through map work alone.

The stand sheets use fixed camera positions. **L1** is the Arx Libertatis reference. **C2** is the original OpenYAMM stand. **C8** is the calibrated directional bake with continuous charts, and **C9** adds chart-local denoising and a larger sample budget. The low-priority proposals and several fire and ambience ideas use visual references or illustrations, as indicated in their captions.

The archived sheets record earlier experiments at their original settings. The J28 C9 sheet still uses the original cobweb opacity. [J27 stand, L1 | C2 | C8](images/sheet-final.jpg) · [J28 denoising, L1 | C8 | C9](images/sheet-final-c9.jpg) · [J17 baseline](images/sheet-j17.jpg)

## 1. Directional baked lighting

**Top priority for the prototype.** The current indoor RGBM lightmaps supply baked colour. Dynamic lights can bring out a normal map and specular response, but with the party's Torch Light off, a fixed baked lamp leaves that material response missing. Enhanced evaluates up to 24 nearby static lights per pixel for specular. OpenYAMM's surface-materials plan already mentions a dominant direction for room bakes. [Surface materials plan, §8](https://github.com/pjasicek/openyamm/blob/77fa3d828/devdocs/SURFACE_MATERIALS_PLAN.md)

Bake one direction page alongside each RGBM page in `bake_indoor.py`. Use Cycles visibility to weight the dominant direct-light direction. The weight falls in shadow, where bounce dominates and where opposing light contributions cancel. The wall shader uses the direction and baked colour to relight the material normal and add a bounded specular highlight.

The OpenYAMM 3.4 prototype stored a signed direction in `.lighting` v3. Upstream main has since added baked outdoor lamps with a direction page in `<map>.lamps` (`e5d1cd00c`). The current indoor series follows that format: the stock `.lighting` stays unchanged, and a `.lightdir` sidecar stores the direction with the `.lamps` codec (BGR = unit vector zyx, A = share of the light along it), read through the same lamp shader functions. The runtime setting defaults to off. When enabled, the extra direction page costs four bytes per atlas texel and one bilinear texture sample per eligible fragment, plus the material response. The shader needs no depth or frame history. Android GLES shader variants compiled on the host. On-device validation and GPU timings remain open. [Prototype and review steps](patches/PR.md)

![The same C9 masonry beside torch 05 with directional lighting off and on](images/direction-c9.jpg)

*Torch 05, same camera, lamps, denoised C9 bake and reduced cobweb opacity in both captures. Switching direction affects the fine relief and brightness of individual stones on the left wall. These captures use the 3.4 prototype's signed format. In the current `.lamps`-format series, direction mostly brightens and highlights stones that face the lamp; the darkening of stones turned away from it is not reproduced yet. A `direction_share_scale` bake option (1.5 suggested) strengthens the effect per map.*

[Animated toggle on the same crop](images/direction-c9.gif)

[Early J24 prototype](images/sheet-j24.jpg) · [J24 toggle and RGBM controls](images/sheet-j24-control.jpg) · [J25 lamp calibration and LLF comparison](images/sheet-j25.jpg)

## 2. Cleaner bakes with continuous charts, dilation and denoising

**High impact.** The stock baker merges exactly coplanar faces into one chart. The converted Arx geometry is built from thin, nearly coplanar triangles, so most of them still got separate charts and left brightness steps along shared edges. Joining shallow, nearly coplanar triangles into continuous charts, dilating each chart from its own covered texels and using the same lightmap filtering for RGBM and direction reduces those steps. The J26 floor crop at pose 06 went from 36 sampled shared edges above the RGBM jump threshold of 0.04 to 2. Some wall edges remain visible. Across the whole converted scene, the current series reduces such jumps on shallow shared edges from 2,868 to 383. It keeps every stock chart group whole: an intermediate version split a few and left a straight step on a Xeen floor.

Low Cycles sample counts also left broad blotches. The sixth patch adds chart-local Open Image Denoise in linear HDR before the lightmap is packed. The J28 comparison bundles OIDN with a higher sample budget, and the research notes include a 96-sample control without OIDN. [J26 and J28 results](patches/PR.md#j26-checks-and-results)

![Wall 02 with the 20-sample C8 bake and the 96-sample denoised C9 bake](images/bake-noise-c8-c9.jpg)

*J28 bake comparison. Both frames use the same lamps, exposure, UVs and original cobweb settings. C9 reduces the broad blotches. A separate 256-sample bake also produced a brighter wall, so the lamp balance on this wall still needs calibration.*

[Floor 06 seam comparison](images/floor-06.jpg) · [J25 seam close-ups](images/sheet-j25-seams.jpg) · [J26 wall close-up](images/wall-02.jpg) · [Full J26 sheet](images/sheet-j26.jpg) · [Full C8 and C9 comparison](images/sheet-final-c9.jpg)

### Dark bands in the torch corridor

![Torch 05 with original cobweb opacity and with softer cobwebs on the same C9 bake](images/torch-05-overlays.jpg)

*Torch 05, same camera and C9 bake. A test with the cobweb layers at zero opacity isolated the dark hanging bands. Reducing their opacity to 25% of the original value removes most of the bands while keeping the layers in the scene. The decorative flame can be at a different phase.*

## 3. Darker rooms from map data

**Medium impact.** The indoor sector ambient path clamps the base at roughly 0.18 after mapping darkness level to `(248 − 8 × level) / 255`. An optional floor override per map or room would let authors keep unlit pockets dark while preserving readable fire pools. The cave reference shows the desired separation between near surfaces and recesses. [Indoor lighting paths](research/OPENYAMM_NOW.md#как-свет-доходит-до-кадра)

[Archived C2 and Arx Libertatis look reference at pose 07](images/room-ambient.jpg). Lighting and scene details differ across the two renders. The room-level ambient control is a design proposal.

## 4. Flicker curve for fire lights

**Medium impact.** OpenYAMM's pulsing lights use a sine wave. A low-cost fire curve could add random, slightly different variation per colour channel, as in Arx's `ex_flicker`, and share a phase or seed with the flame model's emission so the light pool and the visible flame change together.

**Design proposal.** A fixed-camera clip of the flame and its light pool would show whether the two stay in sync.

Archived stand captures: [J18 visible fire and dressing](images/sheet-j18.jpg) · [J19 flame, grate and ceiling hangings](images/sheet-j19.jpg)

## 5. Bloom from scene colour

**Medium impact.** OpenYAMM gathers bloom from emissive models and additive effects. An optional soft threshold on the rendered frame colour, as in Enhanced, would let bright non-emissive surfaces such as stone beside a fire contribute a little glow.

**Design proposal.** A rendered comparison requires the scene-colour pass and identical exposure in both views.

## 6. Material maps for legacy textures

**Medium impact.** Deriving height and normals directly from albedo with a Sobel filter made some dry masonry look wet or molten in the stand. Ceilings also picked up pale specular blobs. A legacy-texture cook option could separate broad albedo variations from detail, give dry stone weaker relief and set conservative roughness classes by texture name for MM6–MM8.

![Medusa warren entrance rock under the same torch with material maps off and on](images/materials-j23-rock.jpg)

*J23 close-up at the Medusa warren entrance, maps off → hand-tuned maps. The same party torch lights both views. The response of the stone texture changes subtly.*

[Matched J23 material comparisons](images/city-j23-materials.jpg) · [Material research and map recipes](research/RULES.md)

## 7. Halo fade on occlusion

**Low impact.** Arx fades light flares in and out over a few frames based on visibility. Easing the halo intensity after a visibility change would reduce popping as the camera moves past a doorway or a corner.

![Torch 05 on the C9 stand with softer cobwebs, above schematic curves for an abrupt cutoff and a timed fade](images/halo-occlusion.jpg)

*The C9 frame shows the torch after the cobweb opacity adjustment. The curves illustrate the proposed change in halo visibility over time. A fixed-exposure clip moving past an occluder would show the transition in the engine.*

## 8. Shadows from a few key point lights

**Low impact.** Add optional cubemap shadows for one to six marked lights, as in the Arx VR 0.5.0 fork. Updating those cubemaps is expensive. Static fixtures already benefit from baking. Reserve the runtime path for lights or occluders that move, such as a dynamic lamp near a gate.

![The cells arch in C2 and the same arch with a grate on the current C9 test stand](images/point-shadow-reference.jpg)

*The C2 open arch and C9 grate show the kind of local occluder a point light should respect. The C9 frame uses a static bake and the updated cobweb settings. A runtime shadow test would move the gate or light.*

## Applying the bake proposals to Xeen and Hesper

MM6–MM8 maps use legacy indoor lighting, so I repeated the bake proposals on maps that ship Cycles bakes: three Xeen and two Hesper dungeons, each with its own bake profile. These results use the current series on main `e5d1cd00c`, listed below. All columns are game captures at the same camera. The reference is the stock baker with only the sample count raised. On `xeen_dd12` a stock rebake renders identically to the shipped bake.

![xeen_dd12 at the same camera: shipped bake, proposed bake, 2,048-sample reference](images/xeen-dd12-wall.gif)

*xeen_dd12, same camera. Shipped bake → proposed bake → reference. The dark patches on the far wall are bake noise: the stock baker at 2,048 samples has none.* [Side by side](images/xeen-dd12-wall.jpg)

| Map and view | Stock bake | Proposed bake |
| --- | ---: | ---: |
| `xeen_dd12`, wall above | 31.7 ± 1.1 | 13.7 ± 2.6 |
| `xeen_dd12`, seam view | 4.1 ± 0.5 | 3.0 ± 0.4 |
| `xeen_xd22`, plank view | 12.4 ± 1.4 | 9.9 ± 1.2 |
| `xeen_xd22`, seam view | 3.1 ± 0.2 | 2.1 ± 0.2 |
| `hh_d12`, three views | 1.5 / 2.3 / 1.7 | 1.0 / 1.2 / 1.1 |

*Frame RMSE against the reference in 0–255 levels. Mean ± standard deviation over four Cycles seeds; three for `hh_d12`, whose reference uses 512 samples.*

How the Arx findings carry over:

- **Chart-local OIDN** gives the clearest gain on Xeen. Its bakes use coarse texels (32 units) and a strong bounce (×5), so 128 samples leave broad blotches. OIDN removes most of them, as on the wall above.
- **Continuous charts** change little on hand-built rooms, because the stock baker already merges their coplanar faces. They matter for converted geometry with many shallow triangles, as in the Arx scene.
- **Direction** mostly adds a soft highlight on Xeen and Hesper. On the measured Xeen walls the normal maps tilt only 1.6–5°, so relighting moves brightness by about one level; Hesper shows the same sheen. Strong normal maps, as in the Arx stand, show more.
- **Hesper** bakes (64 samples, 12 units per texel) are already clean. The gain there is under two levels and hard to see.

For a new campaign, the bake changes pay off most with coarse texels and strong bounce, as on Xeen, or with converted geometry. Direction pays off with strong normal maps.

**A baker issue found on the way (fix in test).** The baker's lamps use a constant falloff with a window at `radius`. Cycles' light tree, on by default in Blender 5.x, estimates each lamp's contribution from its power and distance, without the custom falloff, and every lamp has `energy = 1`.

All the direct light on the wall above comes from one distant lamp (`radius` 4,316, about 2,190 units away), and the tree rarely picks it. At 128 samples, 37% of the wall's texels get no direct light (reference: 0.3%), and `max_lighting` clips the surviving spikes. The result is the dark patches in the shipped bake and the weaker ones left after OIDN.

Turning the tree off brings the proposed bake on this view to 5.7 (one seed so far). But it makes views lit by many nearby lamps worse: on the relief view, 1.5 becomes 5.7. A variant that keeps the tree but tells it each lamp's reach is being tested now. It would help any campaign with large-radius lamps, not only Xeen.

The current series, five commits on main `e5d1cd00c`:

1. **Charts.** Keep every stock chart group whole and add nearly coplanar neighbours.
2. **Chart-local OIDN** on the direct and indirect HDR passes before packing.
3. **Direction page** in a `.lightdir` sidecar with the `.lamps` codec.
4. **Material relight** through the shared lamp shader functions, off by default.
5. **`direction_share_scale`** bake option.

A seam stitch and two OIDN tweaks were tested and dropped: they gained nothing beyond seed-to-seed variation. 3.7 changed four of the series' files, so it needs a rebase. The `patches/` folder still holds the earlier 3.4 prototype.

## Medusa city pilot

Medusa is my own campaign. In J21 I added visible fires, local pools of light, translucent dressing and mist using existing OpenYAMM map features. In J23 I tightened the pools, tuned board and masonry materials, and kept the dark span between crossings. The bridge C–D comparison uses the same camera looking from C. These views use the independent Medusa city pilot settings.

![Medusa bridge C–D before the city lighting pass and after J23 at the same camera](images/medusa-bridge.gif)

[Original city](images/city-before.jpg) · [J21 first lighting pass](images/city-after.jpg) · [J23 second pass](images/city-j23.jpg)

## Liquids

J29 compared the Arx Libertatis lake and waterfall against the stock OpenYAMM water path on the private test scene. OpenYAMM's lake has broader grey-blue waves and shows more reflected cave shape with planar reflections enabled. The Arx waterfall reads as a dark, finely broken sheet. The OpenYAMM recipe uses brighter bands with more visible transitions between faces. The camera angles were matched before OpenYAMM snapped the camera to floor geometry. Phase, lighting and composition can differ across the captures.

![Lake and waterfall in Arx Libertatis, then OpenYAMM with planar reflections on and off](images/liquids-comparison.jpg)

*J29 water control. The OpenYAMM captures use the C9 scene with directional relighting disabled. Compare reflections off → on (right → centre), then use Arx Libertatis (left) as an appearance reference. Watch the pool for reflection changes and the falling sheet for differences in blending.*

1. Add optional coverage, dark blending, band width and foam controls for falling water, with a continuous UV phase across faces.
2. Let authors mark a landing point or line that ties together drops, ripples, local mist and sound under a per-source budget.
3. Let the importer group a nearly flat lake into one planar reflection surface while preserving its shoreline and distinct levels.
4. Project the existing caustics onto underwater room surfaces within the liquid bounds.

[Additional Arx liquid reference views](images/liquids-libertatis.jpg) · [J29 research and acceptance cases](research/LIQUIDS.md)

## Research and patches

The research notes are in **Russian**. Start with the [research overview](research/README.md) or the [test stand and capture notes](research/lab/README.md). The notes use `<local>/…` for private inputs and paths from the original experiments.

| Topic | Notes |
| --- | --- |
| Renderer comparison | [Arx techniques](research/ARX_TECHNIQUES.md), [OpenYAMM renderer](research/OPENYAMM_NOW.md), [feature matrix](research/MATRIX.md) |
| Map authoring | [Medusa lighting plan](research/PLAN.md), [lighting and materials rules](research/RULES.md) |
| Engine experiments | [directional bake research](research/DIRECTIONAL_BAKE.md), [upscalers](research/UPSCALERS.md), [liquids](research/LIQUIDS.md) |
| Prototype | [Six 3.4 patches and review instructions](patches/PR.md); the current series on main is summarised in [Applying the bake proposals to Xeen and Hesper](#applying-the-bake-proposals-to-xeen-and-hesper) |

The request focuses on lighting and keeps OpenYAMM's existing bgfx backend approach. DLSS, FSR, frame generation and a separate DirectX 11 renderer were outside the lighting proposals.

Claude and Codex assisted with source review, the test stand and documentation.

## License and screenshots

The text and code are licensed under the [GNU General Public License v3](LICENSE), matching OpenYAMM. The Arx Fatalis screenshots and captures are illustrations from my purchased copy, and the OpenYAMM Xeen and Hesper captures are game screenshots. All are provided solely for visual comparison. The screenshot notice is separate from the GPLv3 grant for text and code. Game data, including original assets and HD packs, is not distributed here.
