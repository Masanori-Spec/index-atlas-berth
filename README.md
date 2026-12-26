# IndexAtlasBerth 1.0

[配布ZIPをダウンロード](./IndexAtlasBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Align indexed PNG sprites to one reference palette, keeping the original RGBA of every pixel while changing its palette index.** This is useful for pixel art assets that need a stable index convention for controlled palette swaps, sprite libraries or custom indexed-data workflows. The output remains an indexed PNG, not a truecolor PNG or a quantized approximation.

Use the same reference for each sprite. The CLI works one target at a time, so individual sprites can be reviewed before a batch is adopted. Matching all source palette entries, including currently unused slots, preserves intentional palette capacity and distinguishes identical-looking but semantically separate slots.

## Quick start

Python 3.10+ standard library only for conversion. No account, external packages, network, or payment. Keep the reference and target originals. Optional verification uses Pillow, ImageMagick and GIMP.

```sh
# Dry run: print exact map and metadata plan
python index_atlas.py examples/one_to_four/reference.png examples/one_to_four/target.png

# Output a separate aligned index PNG and receipt
python index_atlas.py examples/one_to_four/reference.png examples/one_to_four/target.png --output aligned.png --receipt review.json

# Duplicate color slots: intentionally specify the ambiguous correspondences
python index_atlas.py examples/duplicate_explicit/reference.png examples/duplicate_explicit/target.png --mapping examples/duplicate_explicit/mapping.json --output duplicate-aligned.png

# Without that explicit map, the same fixture deliberately holds
python index_atlas.py examples/duplicate_explicit/reference.png examples/duplicate_explicit/target.png
```

--mapping is an optional array of length equal to the target's original PLTE entry count. Each element is a reference slot index (zero-based) or null, to be uniquely inferred. Example [null,5,3,null]. All supplied and inferred pairs must be injective and match **all four RGBA samples**, including RGB when alpha=0, not simply perceived colors. If the remaining assignment is ambiguous or impossible, HOLD. If the ordered RGBA palettes already match exactly and no mapping is supplied, identity is preferred to retain the current slots. Explicit maps may intentionally exchange duplicate RGBA slots (including two equal-order palettes). No nearest-color selection, quantization, coalescing, color-space conversion or guessed duplicate meaning.

Exit 0 accepted; 2 HOLD with diagnostic in stderr. Omit --output for preview. Optional --receipt creates review JSON. Input, output and receipt must be distinct; no existing file overwrite. A disk error can leave a partial new file; do not use it. The receipt lists every source/ref slot, full RGBA, source pixel count, changed index pixel count, palette sizes/depths, interlace, background mapping, histogram and checksums.

## Lossless index matching and preservation

- Decode static indexed PNG (color type 3, 1/2/4/8-bit) including all five standard scanline filters and both noninterlaced and Adam7 layouts. Respect packed sample order, filters operate on packed bytes, skip empty Adam7 passes and ignore nonpixel row padding. CRCs, bounds, chunk order, decoded stream length and all index ranges checked.
- Build per-RGBA groups. User-supplied index choices are checked first. All remaining source slots of one RGBA can map to all remaining reference slots of that exact RGBA. With r remaining inputs and c destinations, an injection exists iff c≥r. It is unique only for zero remaining inputs or exactly one remaining input and one matching destination. Any other positive r has multiple choices and receives a HOLD. Groups do not interfere because distinct RGBA values cannot share an index. Thus the ambiguity check is exact, not a heuristic.
- Map each target pixel's index with that injection. Preserve exact unassociated RGBA, including hidden transparent RGB, and all original alpha values. Output uses the reference's *actual PLTE, tRNS and IHDR indexed bit depth*, retaining target dimensions, interlace setting and other image metadata. A larger reference palette/subset relationship is allowed; all old slots must match distinct reference slots. A different target bit depth can be repacked either direction.
- Remap the target bKGD index (which may be unused) and hIST frequency entries. Additional reference slots get zero histogram frequencies, and the target's approximate hIST values are not recalculated or replaced by the reference's image-dependent histogram. Reference background/histogram/sprite pixels are not copied. Encode new index rows losslessly with filter None and zlib; no compression optimality claim, padding bits zeroed. Output is parsed again and checked against the intended indices, palette, remapped ancillary fields and preserved chunks before writing.
- Require exact presence and payload equality of recognized color-management/significance metadata (cHRM, gAMA, iCCP, sBIT, sRGB, cICP, mDCV, cLLI). This conservative check prevents treating identical numeric palette values in differently tagged spaces as interchangeable. Even semantically equivalent differently encoded profiles can HOLD; the tool does not interpret ICC profiles.
- Preserve other known ancillary chunks and unknown safe-to-copy ancillary chunks from the target byte-for-byte, retaining before/after-IDAT location. Unknown unsafe-to-copy or critical chunks HOLD instead of being discarded or carried through a critical-data edit. The tRNS representation is explicitly the reference's raw representation. Original tIME/EXIF/text are retained, not edited; no attempt to interpret custom metadata or sanitize personal metadata. Recompressing IDAT and updating palette-related chunks changes file bytes, not RGBA. If no actual index/depth/palette/chunk changes are needed, output is byte-identical; re-aligning an aligned output without override is a byte-identical no-op.

## Bounded scope

- File cap 64 MiB, image cap 16,777,216 pixels and 65,536 chunks. Static indexed PNG only, no truecolor, grayscale, APNG (acTL/fcTL/fdAT), GIF application chunks, malformed zlib, unknown critical or unsafe ancillary chunks. Strict recognized singleton/order rules; current PNG Third Edition eXIf/pHYs/sPLT before IDAT. Legacy variants may HOLD. This is a bounded converter, not a comprehensive PNG or ICC validator; expect structurally valid input.
- Only palette metadata being changed: PLTE, tRNS, indexed IHDR depth, bKGD, hIST, IDAT. Known others copied intact; hIST zero for used slot held, unfamiliar semantics not interpreted. No maximum-quality palette generation or hidden-color restoration where source pixels have already been changed by another application.
- Game engines often import PNG as RGBA textures and discard the palette indices. This tool aligns the *PNG's encoded indexed data*, not engine import settings or GPU shader behavior. Do not assume a runtime exposes those indices; verify your own pipeline.

## Synthetic examples

All images are original patterned geometric samples, deliberately exercising rare cases. Each folder has reference.png, target.png, aligned.png, receipt.json and mapping.json when needed. Run python -B make_examples.py to regenerate.

| Example | Purpose |
|---|---|
| one_to_four | 1-bit subset to 4-bit ref, Adam7 |
| eight_to_two | 8-bit source to 2-bit ref |
| partial_alpha | Duplicate RGB but different alpha, transparency |
| adam7_filters | 8-bit Adam7, all five predictor types |
| duplicate_explicit | Identical RGBA slots: explicit choices + HOLD example |
| metadata | Color tags, hIST/bKGD and synthetic private safe chunk before/after IDAT |
| same_palette_noop | Byte-preserving identity |
| tiny_adam7 | Width 1, empty pass handling |
| unused_background | Unused palette slot used by bKGD |
| opaque_subset | Opaque input, expanded ref containing unused transparent slots |
| hidden_rgb | Distinct fully transparent RGB values |
| swap_equal_slots | Explicit exchange of two equal RGBA slots |

## Verification and real application findings

```sh
# Optional Pillow 13.0.0
python -B tests/test_oracle.py
# Optional GIMP 3.0.4 console, ImageMagick 7.1.1-43, Pillow
python -B tests/test_native.py
```

- 412 synthetic input pairs, 368 accepted and 44 deliberately held for ambiguous duplicates; independent Pillow decoder, separate PNG chunk reader and exhaustive valid assignment sets (528 valid assignments). 59,699 RGBA pixels byte-identical, including 11,491 fully transparent and 27,196 partial-alpha pixels. 37 negative/CLI cases, exact index mapping, hIST/bKGD, unchanged ancillary bytes, 2 original byte-identical no-ops and repeat-run identity verified. Fixtures independently encode all five filters and all four packed depths, both scan modes.
- ImageMagick 7.1.1-43 read 12 native before/after pairs and emitted identical RGBA across 2,669 pixels. GIMP 3.0.4 actual indexed palette bytes, native GEGL index/alpha buffers and RGBA matched the independent expected inputs/outputs (5,338 encoded-index pixel checks, 2,669 before/after RGBA pixels). 24 native XCF files were temporarily saved/reopened, with all indexed data preserved exactly. XCF projects themselves are not distributed.
- **Important observed GIMP re-export limitation:** Default, noninteractive indexed PNG re-export inside GIMP 3.0.4 of these 12 aligned images kept both RGBA and palette+index data exactly in only 4 cases. Eight gained a palette entry and moved every pixel index. Across all cases, 215 pixels changed alpha, another 704 changed hidden RGB at alpha=0, and zero had an RGB-only change at equal nonzero alpha. All 12 exported PNGs dropped hIST; the actual GIMP import also emitted 24 libpng hIST out-of-place warnings on files whose hIST ordering (after PLTE, before IDAT) was independently checked. These are observed version/settings behaviors, not a PNG format constraint or a claim about all GIMP exporters. The direct aligned PNGs and reopened XCF buffers were exact; keep the aligned PNG master when index/alpha/metadata fidelity matters. A later lossy export cannot recover missing hidden RGB or partial alpha with this CLI.
- Verification JSON and a diagnostic example under verification/render_examples. aligned-rgba.png and gimp-reexport-rgba.png are decoded actual pixels from the partial-alpha case (not lossless palette representations); the enlarged difference mask marks alpha changes red, hidden RGB changes purple, RGB-only visible changes orange, unchanged light gray. The evidence is not a replacement for the original indexed artifacts.

## Official sources and existing alternatives

- [W3C PNG Third Edition](https://www.w3.org/TR/png/): indexed depth, PLTE/tRNS, Adam7, prediction, hIST/bKGD, safe-to-copy/editor rules and color management.
- [GIMP 3.0 Rearrange Colormap](https://docs.gimp.org/3.0/en_GB/plug-in-colormap-remap.html): existing palette reorder, cannot add/remove colors in that dialog. [GIMP 3.0 PNG export](https://docs.gimp.org/3.0/en_GB/file-png-export.html) describes exporter options/transparent RGB handling.
- [Aseprite color mode](https://aseprite.org/docs/color-mode/), [color bar](https://aseprite.org/docs/color-bar/): existing indexed palette editing and index meaning.
- [ImageMagick](https://imagemagick.org/): general image manipulation including palette workflows.

Palette permutation is established. This focused standard-library CLI combines exact RGBA/injective reference matching across palette subsets and bit depths, explicit duplicate ambiguity handling, ancillary-index remapping, metadata guards and real decoder/application evidence. It is not a claim of unique implementation or superiority to full editors.

MIT license covers original code and synthetic assets. Third-party apps/specifications retain their licenses.
