# GPT Image (Playground / codex-image2) Layer-Splitting Guide

GPT Image (`gpt-image-2 / 2.5 / 2.6`) is a fully supported backend for Phase 1 master generation and Live2D layer splitting (P1 → P2/P3 → P4). Follow the same LangCore pass order and part contracts as [nb3-part-decomposition.md](./nb3-part-decomposition.md), with the following battle-tested rules verified on single-image GPT Image workflows.

## 1. Resolution Floor (True 2K Canvas — Never Upscale 1K to Fake 2K)

- **Require a true 2K master canvas (`>= 1536×2048`, e.g. `2048×2730` or `2556×3408`, with visible character height `>= 1800 px` and tight margins).**
  - Verify actual output dimensions immediately after master generation. If the API/profile or built-in `image-generator` returns `< 1536×2048` (e.g. `864×1152` or `1086×1448`) or hits `429`, **NEVER bicubic/Lanczos-upscale it to pretend it is 2K**—generate the master directly at true 2K via `gpt-image-playground` (or use a verified `>= 1536×2048` finished full-body art master).
  - **Master Head Pre-Check**: Inspect a 200% head zoom of the 2K master before splitting; confirm soft cohesive anime lineart, round gentle pupils, balanced eye proportions, and natural charm.
- **Single-step direct warp from native `1536` sources into the 2K pack canvas:**
  - Head/face/eye/hair outputs generated at `1536×1536` or `1536×2048` must be warped **directly in one premultiplied-alpha `cv2.warpAffine(..., INTER_LANCZOS4)` step** into the 2K pack canvas. Never pre-resize to a 1K canvas and warp a second time.

## 2. Two Practical Splitting Modes & Batching (Fast 3-Batch Workflow)

1. **Direct Native-Alpha Part Generation + Auto-Registration (Best for P1 Body / Garments):**
   - Pass the locked `3:4` 2K master as the reference and request a native-alpha RGBA PNG for each body/garment part.
   - **Auto-register zoomed or shifted outputs back to master coordinates** using SIFT/RANSAC feature matching or bounds/landmark alignment, then verify the restacked composite visually. Never discard a clean, art-faithful transparent part merely because it zoomed or shifted.
2. **Full-Context Anchored Edit + Faithful Master Extraction (MANDATORY for Face, Eyes, Hair & Expressions):**
   - **Visible pixels stay as drawn**: For visible foreground features (`hair_bangs`, `hair_side`, `eye_*_iris`, `eye_*_lashes_upper`, `eye_*_lashes_lower`, `brow_*`, `mouth_closed`), preserve the **exact lineart, color, round pupil geometry, and gaze of the locked 2K master** (extract cleanly from the 2K master or full-head anchored edits + local occlusion fill).
   - **NEVER split an eye or head into 6–9 disconnected from-scratch AI redraws** (`sclera`, `iris`, `highlights`, `lashes_upper`, `lashes_lower`, `brows`, `bangs` each imagined separately in isolation). Disconnected redraws produce uncanny-valley "Frankenstein faces" (vertical cat-slit pupils, staring sanpaku white rims, harsh thick black coloring-book hair outlines on a soft face).
   - **NEVER draw closed eyelashes or mouths with `PIL ImageDraw` geometric arcs.** Always generate `face_base` (faceless head), `closed_eyes`, `open_mouth`, and `starry_pout` via **Full-Context Anchored Edit** on the full `1536×1536` head crop so line weight, brush taper, shading, and facial harmony match the 2K master 1:1.
3. **Group independent parts into 3 batches (avoid serial 1-by-1 loops):**
   - **Batch 1 (Body/P1)**: `back_hair`, `body_inner`, `arms`, and major garment layers (`skirt`, `jacket`, `shoulder_underlay`).
   - **Batch 2 (`1536×1536` Anchored Head/P2+P3)**: `face_base` (faceless anchored head), `closed_eyes` (smiling closed-eye anchored head), `open_mouth` (open-mouth anchored head), `starry_pout` (optional anchored head), plus hair-layer separation only when occluded strands cannot be cleanly extracted from the 2K master (keeping exact master line color/weight).
   - **Batch 3 (`1536×1536` Anchored Eye Cleanup/P4 if needed)**: clean solid sclera / occluded-iris completion anchored on the full eye region (never isolated out-of-context redraws).
   - Submit each batch via multi-prompt `gpt-image-playground generate --prompt ... --prompt ...` or `codex-image2 generate-batch` (respecting Playground's single-active-batch rule; retry with backoff on 429).

## 3. Face, Eye & Expression Integrity Gates (Non-Negotiable)

- **200% Master-vs-Restack Facial Likeness Gate (Mandatory before packing):** Always render and visually inspect a side-by-side `Master Head 200% | Restacked Head 200% | Hand-Drawn Blink 200% | Open Mouth 200%` sheet. **Reject immediately** if pupils drifted into vertical slits, sclera shows staring sanpaku white borders, outlines thickened into harsh black comic strokes, lashes look like flat PIL arcs, or the restacked face looks less human/charming than the 2K master.

- **NEVER extract `face_base` from the full-featured master using bare RGB thresholds.** That punches transparent holes at eyes/nose/mouth and leaks hair pixels onto the face. Always extract `face_base` from a clean faceless head (`face_base` anchored edit) as a **100% solid skin egg** extending smoothly behind the bangs, with an anti-aliased jawline.
- **`eye_R_sclera` and `eye_L_sclera` MUST be 100% solid closed almond shapes with ZERO center hole.** Because the WebGL2 renderer uses `clipBy: "eye_*_sclera"` hardware Stencil masking, a hollow sclera cut by white-pixel RGB thresholding clips away the center of the iris! Build a solid closed eye-aperture mask (sclera corners + iris disc convex hull, excluding peach skin), apply natural subtle upper-lid shadow gradient and 1px soft anti-aliased edge.
- **Complete anti-aliased iris & soft lineart:** Keep the entire iris gradient intact (no luminance cutoff biting holes out of bright lower irises), separate specular highlights cleanly into `eye_*_highlight_main` and locally `cv2.inpaint` the tiny highlight spots on the iris. Use smooth continuous alpha ramps (never 1-bit `0/255` binary thresholds) for lashes, creases, brows, closed eyes, nose, and mouth.
- **Expression-driven layers MUST keep `"visible": true` in `rig.json`:** Keep `visible: true` on `eye_R/L_closed`, `eye_R/L_starry`, `mouth_cavity`, `mouth_tongue`, `mouth_teeth`, and `mouth_pout`. The WebGL2 engine dynamically fades their opacity based on parameters; setting `"visible": false` permanently mutes blinks, smiles, and mouth shapes.

## 4. Fast QA & Context Hygiene (Prevent Multi-Hour Bloat)

- **Inspect tiled contact sheets (at most 2–3 images per review round):** Combine master, registered part, restack, and close-up crops into a single `contact.jpg` / `compare.jpg` plus standalone `rear_hair.png` check (`check_rear_hair.py`). Do NOT inspect dozens/hundreds of individual raw PNGs one by one (which bloats context and triggers repeated compactions).
- **Avoid extreme persistent reasoning effort modes** for routine packaging/QA loops; use standard/high reasoning and fix root layers rather than stacking dozens of ad-hoc pixel-mask patches in the recipe script.
- Only regenerate a part if the artwork itself is broken (wrong character/pose, baked checkerboard, broken anatomy, or missing hidden fill).
- Never ask the user for `GEMINI_API_KEY` when using GPT Image, and never commit API keys to the repository.
