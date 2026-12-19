# GPT Image (Playground / codex-image2) Layer-Splitting Guide

GPT Image (`gpt-image-2 / 2.5 / 2.6`) is a fully supported backend for Phase 1 master generation and Live2D layer splitting (P1 → P2/P3 → P4). Follow the same LangCore pass order and part contracts as [nb3-part-decomposition.md](./nb3-part-decomposition.md), with the following battle-tested rules verified on single-image GPT Image workflows.

## 1. Resolution Floor (2K Canvas — Never Crush to 1K)

- **Require a true 2K master canvas (`>= 1536×2048`, e.g. `2048×2730` or `2556×3408`, with visible character height `>= 1800 px`).**
  - Verify actual output dimensions immediately after master generation. If the API/profile silently downgrades a 2K request to 1K (e.g. `1086×1448`), **reject and regenerate with a verified 2K profile** before running any layer splits.
- **Single-step direct warp from native `1536` sources into the 2K pack canvas:**
  - Head/face/eye/hair outputs generated at `1536×1536` or `1536×2048` must be warped **directly in one premultiplied-alpha `cv2.warpAffine(..., INTER_LANCZOS4)` step** into the 2K pack canvas. Never pre-resize to a 1K canvas and warp a second time.

## 2. Two Practical Splitting Modes & Batching (Fast 3-Batch Workflow)

1. **Direct Native-Alpha Part Generation + Auto-Registration (Default, matches upstream LangCore):**
   - Pass the locked `3:4` 2K master (or registered `1536×1536` head/eye crop) as the reference and request a native-alpha RGBA PNG for each target part.
   - **Auto-register zoomed or shifted outputs back to master coordinates** using SIFT/RANSAC feature matching or bounds/landmark alignment, then verify the restacked composite visually. Never discard a clean, art-faithful transparent part merely because it zoomed or shifted.
2. **Full-Context Anchored Edit + Extraction (Recommended for `face_base`, `closed_eyes`, `open_mouth`, `starry_pout`, and occluded underlays):**
   - Keep the full character or `1536×1536` head crop anchored in frame and instruct GPT Image to remove only the occluding element or edit the expression in place, then register once to the 2K canvas and extract the clean target region.
3. **Group independent parts into 3 batches (avoid serial 1-by-1 loops):**
   - **Batch 1 (Body/P1)**: `back_hair`, `body_inner`, `arms`, and major garment layers (`skirt`, `jacket`, `shoulder_underlay`).
   - **Batch 2 (`1536×1536` Head/P2+P3)**: `face_base` (faceless anchored head), `hair_bangs`, `hair_side`, `closed_eyes`, `open_mouth`, and optional `starry_pout`.
   - **Batch 3 (`1536×1536` Eyes/P4 if needed)**: clean eye-white/iris refinements if not cleanly extractable from the 2K head anchor.
   - Submit each batch via multi-prompt `gpt-image-playground generate --prompt ... --prompt ...` or `codex-image2 generate-batch` (respecting Playground's single-active-batch rule; retry with backoff on 429).

## 3. Face, Eye & Expression Integrity Gates (Non-Negotiable)

- **NEVER extract `face_base` from the full-featured master using bare RGB thresholds.** That punches transparent holes at eyes/nose/mouth and leaks hair pixels onto the face. Always extract `face_base` from a clean faceless head (`face_base` anchored edit) as a **100% solid skin egg** extending smoothly behind the bangs, with an anti-aliased jawline.
- **`eye_R_sclera` and `eye_L_sclera` MUST be 100% solid closed almond shapes with ZERO center hole.** Because the WebGL2 renderer uses `clipBy: "eye_*_sclera"` hardware Stencil masking, a hollow sclera cut by white-pixel RGB thresholding clips away the center of the iris! Build a solid closed eye-aperture mask (sclera corners + iris disc convex hull, excluding peach skin), apply natural subtle upper-lid shadow gradient and 1px soft anti-aliased edge.
- **Complete anti-aliased iris & soft lineart:** Keep the entire iris gradient intact (no luminance cutoff biting holes out of bright lower irises), separate specular highlights cleanly into `eye_*_highlight_main` and locally `cv2.inpaint` the tiny highlight spots on the iris. Use smooth continuous alpha ramps (never 1-bit `0/255` binary thresholds) for lashes, creases, brows, closed eyes, nose, and mouth.
- **Expression-driven layers MUST keep `"visible": true` in `rig.json`:** Keep `visible: true` on `eye_R/L_closed`, `eye_R/L_starry`, `mouth_cavity`, `mouth_tongue`, `mouth_teeth`, and `mouth_pout`. The WebGL2 engine dynamically fades their opacity based on parameters; setting `"visible": false` permanently mutes blinks, smiles, and mouth shapes.

## 4. Fast QA & Context Hygiene (Prevent Multi-Hour Bloat)

- **Inspect tiled contact sheets (at most 2–3 images per review round):** Combine master, registered part, restack, and close-up crops into a single `contact.jpg` / `compare.jpg` plus standalone `rear_hair.png` check (`check_rear_hair.py`). Do NOT inspect dozens/hundreds of individual raw PNGs one by one (which bloats context and triggers repeated compactions).
- **Avoid extreme persistent reasoning effort modes** for routine packaging/QA loops; use standard/high reasoning and fix root layers rather than stacking dozens of ad-hoc pixel-mask patches in the recipe script.
- Only regenerate a part if the artwork itself is broken (wrong character/pose, baked checkerboard, broken anatomy, or missing hidden fill).
- Never ask the user for `GEMINI_API_KEY` when using GPT Image, and never commit API keys to the repository.
