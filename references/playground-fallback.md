# GPT Image (Playground / codex-image2) Layer-Splitting Guide

GPT Image (`gpt-image-2 / 2.5 / 2.6`) is a fully supported backend for Phase 1 master generation and Live2D layer splitting (P1 → P2/P3 → P4). Follow the same LangCore pass order and part contracts as [nb3-part-decomposition.md](./nb3-part-decomposition.md), with the following battle-tested rules verified on single-image GPT Image workflows.

## 1. Resolution Architecture (True 2K Full-Body + Native `1536×1536` HD Head + Supersampled Parts)

- **Work strictly 1 character per conversation** and lock the character's authentic personality/expression from their original reference (e.g., calm aristocratic closed mouth, melancholic half-lidded gaze, bright smile — never apply a generic smile across characters).
- **Full-body master (`>= 1536×2048` on `3:4` canvas, visible height `>= 1800 px`, tight margins):**
  - Verify actual output dimensions immediately. If any backend returns `< 1536×2048` (`864×1152`, `1086×1448`) or hits `429`, **NEVER upscale it to fake 2K**—generate natively via `gpt-image-playground`.
- **MANDATORY Native `1536×1536` HD Head Master (NEVER crop & upscale a tiny head from the full-body sheet!):**
  - On a `1536×2048` full-body sheet, an anime head is only ~`180–250 px` wide (`eye_L_iris` ~`33×36 px`). Cropping a `560×560` square out of the full-body sheet and Lanczos-upscaling it to `1536×1536` creates a blurry garbage-in anchor that ruins every eye, lash, and mouth detail.
  - Instead, pass the user's **original high-res character reference** directly into `gpt-image-playground` to generate a **true native `1536×1536` front symmetrical head+neck+collar portrait (`hd_master_1536.png`)** where face width is `>= 550 px` and each iris is `>= 140 px` wide, with crisp cel anime lineart and exact character likeness. Verify 100% native pixel sharpness before splitting.
- **Supersampled Head/Face Part Output (`seria` Architecture — Do NOT Shrink HD Parts to 1:1 Full-Body Pixels!):**
  - `src/engine/webglRenderer.ts` natively maps high-res part PNGs (`img.naturalWidth × img.naturalHeight`) onto full-body logical `meta.bounds` (`x, y, w, h`), just like official flagship `seria` (`eye_L_iris.png` is `200×204` mapped onto `28×28` logical bounds).
  - Do **NOT** inflate the entire full-body canvas to 4K (which wastes 4× VRAM and risks mobile GPU limits). Keep the full-body logical canvas lean (`1872×2496` or `864×1536`), and **write the cropped head/face/eye/mouth/bangs parts directly at native HD resolution** into `public/characters/<id>/parts/*.png` while recording their aligned full-body logical `bounds` and `pivot` in `rig.json`.
  - **Hard exported PNG pixel floors (`public/characters/<id>/parts/`):**
    - `face_base.png` `>= 450×550 px`
    - `eye_L_iris.png` & `eye_R_iris.png` `>= 120×120 px`
    - `eye_L_closed.png`, `eye_R_closed.png`, `mouth_closed.png`, `mouth_lip_open.png` width `>= 100 px`

## 2. Clean Layer Splitting & Batching (Stop OpenCV Carving Light-on-Light Hair/Garments)

1. **Direct Native-Alpha Part Generation + Auto-Registration (P1 Body / Garments AND Overlapping Hair):**
   - Pass the locked `3:4` 2K full-body master for body/garment layers (`back_hair`, `body_inner`, `arms`, `skirt`, `coat_torso`) and the **native `1536×1536` HD Head Master** for overlapping head/hair layers (`hd_face_base`, `hd_hair_bangs`, `hd_hair_side_L`, `hd_hair_side_R`) to obtain clean native-alpha RGBA PNGs.
   - **FORBIDDEN: bare OpenCV color/edge-threshold carving of overlapping low-contrast hair & outfits** (e.g., silver/white hair over white capes/collars/pale skin). Heuristic color carving shreds edges into gray/black speckles, floating strands, and broken seams on ±25° head yaw.
   - **Auto-register zoomed or shifted outputs** via SIFT/RANSAC or landmark alignment; verify restacked alignment visually. Never discard a clean, art-faithful transparent part merely because it zoomed or shifted.
2. **Native-HD Full-Context Anchored Edits (MANDATORY for Face, Eyes & Expressions):**
   - **All face/eye/mouth extraction happens in native `1536×1536` HD Head Master space** (never downscaled first): preserve the exact cel lineart, round iris rings, gaze, and delicate closed mouth of `hd_master_1536.png`.
   - **NEVER split an eye or head into 6–9 disconnected from-scratch AI redraws** (causes uncanny-valley cat-slit pupils, staring sanpaku sclera, and thick black outlines), and **NEVER draw closed eyelashes or mouths with `PIL ImageDraw` geometric arcs.**
   - Always generate `hd_face_base` (clean faceless skin+neck+ears), `hd_closed_eyes`, `hd_open_mouth`, and `hd_starry_pout` via **Full-Context Anchored Edits** on `hd_master_1536.png`.
3. **Group independent parts into 3 parallel batches:**
   - **Batch 1 (Body/P1)**: `back_hair`, `body_inner`, `arms`, and major garment layers (`skirt`, `jacket/coat_torso`, `collar_bow`).
   - **Batch 2 (Native `1536×1536` HD Head & Hair/P2+P3)**: `hd_face_base` (clean bare face), `hd_hair_bangs` (isolated transparent front bangs + hairpins), `hd_hair_side_L/R` (isolated transparent side locks cleanly separated from collar/cape), `hd_closed_eyes`, `hd_open_mouth`, `hd_starry_pout`.
   - **Batch 3 (Native HD Eye Cleanup/P4 if needed)**: clean solid sclera / occluded-iris completion anchored on the HD eye region.
   - Submit each batch via multi-prompt `gpt-image-playground generate` or `codex-image2 generate-batch` (respecting Playground's single-active-batch rule; retry with backoff on 429).

## 3. Face, Eye & Expression Integrity Gates (Non-Negotiable)

- **250% Live Studio Zoom Gate (Mandatory before sign-off):** Inspect **individual full-res 250% head zoom screenshots** (NOT only tiny downscaled 6-panel montages!) across `neutral`, `blink`, `mouth_open`, `starry`, `yaw -25°`, and `yaw +25°`. **Reject immediately** if:
  - Eyes/mouth look pixelated or crushed (`mouth_closed` collapsed into two dots, iris `< 120 px`),
  - Blink shows an upper-lid **double-eyelid crease ghost** above the closed lashes,
  - `yaw ±25°` shows floating hair locks, jagged gray/black cutout fringes, or neck/collar gaps,
  - Pupils drifted into vertical slits, sclera shows staring sanpaku white borders, or expression drifted away from the character's locked persona.

- **NEVER extract `face_base` from the full-featured master using bare RGB thresholds.** That punches transparent holes at eyes/nose/mouth and leaks hair pixels onto the face. Always extract `face_base` from a clean faceless head (`face_base` anchored edit) as a **100% solid skin egg** extending smoothly behind the bangs, with an anti-aliased jawline.
- **`eye_R_sclera` and `eye_L_sclera` MUST be 100% solid closed almond shapes with ZERO center hole.** Because the WebGL2 renderer uses `clipBy: "eye_*_sclera"` hardware Stencil masking, a hollow sclera cut by white-pixel RGB thresholding clips away the center of the iris! Build a solid closed eye-aperture mask (sclera corners + iris disc convex hull, excluding peach skin), apply natural subtle upper-lid shadow gradient and 1px soft anti-aliased edge.
- **Complete anti-aliased iris & soft lineart:** Keep the entire iris gradient intact (no luminance cutoff biting holes out of bright lower irises), separate specular highlights cleanly into `eye_*_highlight_main` and locally `cv2.inpaint` the tiny highlight spots on the iris. Use smooth continuous alpha ramps (never 1-bit `0/255` binary thresholds) for lashes, creases, brows, closed eyes, nose, and mouth.
- **Expression-driven layers MUST keep `"visible": true` in `rig.json`:** Keep `visible: true` on `eye_R/L_closed`, `eye_R/L_starry`, `mouth_cavity`, `mouth_tongue`, `mouth_teeth`, and `mouth_pout`. The WebGL2 engine dynamically fades their opacity based on parameters; setting `"visible": false` permanently mutes blinks, smiles, and mouth shapes.

## 4. Fast QA & Context Hygiene (Prevent Multi-Hour Bloat)

- **Inspect tiled contact sheets (at most 2–3 images per review round):** Combine master, registered part, restack, and close-up crops into a single `contact.jpg` / `compare.jpg` plus standalone `rear_hair.png` check (`check_rear_hair.py`). Do NOT inspect dozens/hundreds of individual raw PNGs one by one (which bloats context and triggers repeated compactions).
- **Avoid extreme persistent reasoning effort modes** for routine packaging/QA loops; use standard/high reasoning and fix root layers rather than stacking dozens of ad-hoc pixel-mask patches in the recipe script.
- Only regenerate a part if the artwork itself is broken (wrong character/pose, baked checkerboard, broken anatomy, or missing hidden fill).
- Never ask the user for `GEMINI_API_KEY` when using GPT Image, and never commit API keys to the repository.
