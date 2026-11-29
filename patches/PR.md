# Directional indoor lightmaps

Add a signed BGRA8 page alongside each indoor RGBM lightmap page. The Cycles baker traces selected static lights
individually and weights their directions by visible direct light. Ambient and bounce reduce the weight, and opposing
lights cancel. Full BLV surface materials in the main view use the signed tangent component of the material normal
to adjust the baked diffuse response. The diffuse response uses 2.25 times the moment weight and a 2.6 scale on the
tangent perturbation, with a 0.35–1.65 limit on the fully weighted response. A GGX highlight uses the original
moment strength, a roughness floor of 0.42 and a hue-preserving peak limit of 0.018. The flag
`[video] directional_lightmaps` defaults to false. The loader accepts v1, v2 and v3. RGBM, daylight and
direction use the same lightmap sampler profile and a single mip level.

The opt-in `continuous_charts` bake profile joins shallow, edge-connected static triangles in one projected
chart. Growth is bounded by surface orientation, plane distance and extent, and rejects projected overlap.
Cycles traces the original geometry. RGBM and direction copy the same nearest covered texel inside each chart
for padding. The binary layout and direction codec are the same across all v3 sidecars.

The `denoise` profile option defaults on with continuous charts. The baker saves Cycles diffuse albedo and
object-space geometric normals, then runs the bundled Open Image Denoise 2 CPU filter on each chart in
linear HDR. Empty space is extended from that chart's covered texels. It applies the same filtering to
individual lights before normalizing the signed moment. Set `"denoise": false` to use raw lighting passes.
The default Cycles budget is 128 samples, with a profile override and `--samples`.
[OIDN filter API](https://www.openimagedenoise.org/documentation.html#rt)

## Review steps

1. Apply the six patches to `113901f8e` in order and build the game and shaders. Applying the series to a clean
   index at that base reproduces the tree at prototype commit `025067734`.
2. On a BLV with normal and detail maps, bake with `--directional scene:ID` for each selected static light or
   `--directional extra:INDEX` for a bake-only light. Use `--rgbm-only-output FILE` to export v1 with the same color.
   The format and selectors are documented in `devdocs/INDOOR_BAKED_LIGHTING.md`.
3. Install the v3 sidecar beside the BLV. Enable lightmaps and full surface materials, leave the party's Torch Light
   off and run `render directional_lightmaps on/off` at a fixed camera. Compare masonry near a static light and
   across a cast shadow. Install the v1 export and verify that the toggle leaves the RGBM rendering unchanged.
4. The private Arx reproduction also has an exporter for C6. It transfers the original C4 RGBM payloads verbatim
   and calculates direction from the Arx static lamps with the original two-radius falloff. Compare C4, C6 off and
   C6 on for matching wall brightness and local relief. The J25 scripts include a three-pose lamp calibration
   and an atlas density trial for C5. [J25 results and reproduction](../research/DIRECTIONAL_BAKE.md#j25-доводка)
5. Reuse the calibrated Cycles profile with `continuous_charts: true` and compare C4, C5′ from J25 and C7 at the
   same poses. The J26 probes compare shared edge midpoints in the raw direct pass, RGBM and the filtered moment.
   [J26 results and reproduction](../research/DIRECTIONAL_BAKE.md#j26-швы)
6. Compare the eight J27 views in L1 (Libertatis with Felldude), C2 (the original OpenYAMM stand) and C8
   (the calibrated continuous-chart bake). The 1:1 crops show the 05 torch, 02 wall, 06 hanging details and 07
   cave vault. [Final sheet](../images/sheet-final.jpg)
   · [J27 reproduction](../research/lab/README.md#j27-итог-стенда)
7. Re-bake the same calibrated lights in Blender 5.3 with `samples: 96` and `denoise: true`. Compare L1,
   C8 and C9 at the eight fixed cameras and inspect the wall, floor, cave and torch crops.
   [J28 reproduction](../research/lab/README.md#j28-шум-запекания)

## Cost and backends

Enabled direction needs 4 bytes per atlas texel, one additional bilinear sample and up to one GGX evaluation on
eligible fragments. Direction textures use no GPU memory when disabled. Bake time grows by one direct Cycles
pass per selected light per page. In the J24 Arx run, eight direction passes took 23.7 seconds on four CPU threads.
The sidecar grew by 310,183 bytes and the decoded direction pages needed 7.50 MiB of GPU texture storage.

The LLF transfer in J25 uses five 1024×1024 page pairs. Its direction pages add about 14.7 MiB to the sidecar
and 20 MiB of decoded GPU texture storage.

## J25 checks and results

- Linux OpenGL screenshots ran on llvmpipe. The loader and mover suite passed 8 cases and 97 assertions.
  Host shaderc compiled both Android/GLES ESSL 3.00 fragment variants and their shared vertex shader.
  Android device rendering and GPU timing remain open. Metal needs native compilation and a smoke test.
- The five C6 RGBM payloads from C4 match byte for byte. The three wall crops have at most one level of
  channel error between C6 off and C4. The C6 on mean wall change ranged from +0.44 to +1.86 out of 255.
  Both tuned variants produced zero new near-white pixels in those crops with the party’s Torch Light off.
- Calibrating lamp energy around the three walls reduced the Cycles RMS relative brightness error to 4.9%.
  On pose 05, the calibrated bake’s on/off wall difference spanned −19.39 to +22.45 between the 5th and 95th
  percentiles. The LLF variant gave a smaller range of −2.86 to +3.35 on the same wall.
- The sampled seams already occur in the Cycles direct passes across charts. Moving to 12 BLV units per texel
  with four texels of padding increased the count of sampled floor seams above 0.04 from 53 to 56. The comparison
  uses the original density for C5′. [Comparison sheet](../images/sheet-j25.jpg)

## J26 checks and results

- At 24 BLV units per texel with a two-texel margin, shared-edge RGBM jumps above 0.04 fell from 44 to 19 in
  the wall crop at 02, from 4 to 0 at 05 and from 36 to 2 on the floor at 06. The largest triangle in the 02
  crop and several abrupt diagonals on the 06 floor disappear in the game. The torch still brings out relief
  on pose 05. Some edges and a redistribution of light remain in 02.
- C7 uses one 1024×769 page pair with 787,456 texels, down from 1,967,346 texels in C5′. The sidecar is
  3,417,746 bytes, with 98,926 bytes of compressed direction and 3.00 MiB of decoded direction texture data.
- The C7 v1 export matches the v3 RGBM payload and UV mapping. The patch series reproduces the committed
  tree from the base. [Comparison sheet](../images/sheet-j26.jpg)

## J27 checks and results

- C8 uses the J26 chart layout and Arx-specific lamp energies. Relative to C7, the five cell lamps have 2.70×
  energy, three hall lamps have 2.00×, and the bake-only torch for pose 05 has 0.52×. The ambient floor and
  bounce settings are inherited from C7. [Calibration and visual review](../research/lab/README.md#j27-итог-стенда)
- The mean wall luma differs from L1 by at most 0.31% across the three calibrated crops. On pose 05,
  enabling direction on the same bake gives a wall-luma delta of −14.96 at p05 and +17.08 at p95 on a
  0–255 scale, with zero new near-white pixels in the crop.
- C8 uses one 1024×769 RGBM/direction pair. Its v3 sidecar is 3,418,681 bytes, including 99,247 bytes of
  compressed direction. The v1 export matches the v3 RGBM payload and face UVs. The final mount passed
  `stale_bakes.py --check`. Bake report (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/final/work/C8/bake/report.json`)
- The original C8 calibration and capture scripts are referenced in the lab notes.

## J28 checks and results

- With the same lamp positions, energies and UVs, the 96-sample bake reduced RGBM luminance RMSE from
  0.15124 to 0.05218 and direction vector RMSE from 0.23391 to 0.12029 against a 256-sample raw bake.
  At 48 samples with OIDN the same errors were 0.06920 and 0.14780. At 96 samples without OIDN they were
  0.06157 and 0.13741.
  Atlas measurements (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/final/bake-checks-c9.json`)
- C9 took 58.8 seconds through the Cycles passes and 9.5 seconds for OIDN on four CPU threads. The C8 bake
  took 18.3 seconds at 20 samples. The v3 sidecar grew from 3,418,681 to 3,442,266 bytes.
  C9 bake report (`<local>/projects/openyamm-mapstudio/output/maps/arx_lab/final/work/C9/bake/report.json`)
- The 01/02 wall and 06 floor crops lose the broad blotches, and the 05 torch still brings out the stone relief
  in the direction on/off test. The 07/08 caves remain darker than L1. The 02 wall is brighter in C9 and in the
  unfiltered 256-sample control using the same lighting.
  [Final C9 sheet](../images/sheet-final-c9.jpg)
- The 19 bake geometry tests passed. The v1 and v3 exports share RGBM and UVs, the recomposed files match the
  fresh bake byte for byte, and the C9 mount passed `stale_bakes.py --check`.
- Regenerated the six patches with `git format-patch 113901f8e..025067734` and applied them to a separate
  index at the base. The index matches `025067734`.
