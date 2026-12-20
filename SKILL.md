---
name: langcore-live2d-studio
description: >-
  End-to-end production workflow for creating a zero-SDK WebGL2
  Live2D character and interactive Studio (desktop + mobile) from a character
  reference sheet using AI layer decomposition (GPT Image / Nano Banana),
  Bézier FFD & Stencil masking, Physics3 coupled pendulums, local MediaPipe
  ARKit 52 face tracking, Playwright visual QA, and Cloudflare Workers Static
  Assets deployment. Use when the user wants to build, rig, polish, visually
  test, package, or deploy a web Live2D avatar/studio in Misakago/langcore-live2d-studio.
---

# LangCore Live2D Studio Workflow

Build a zero-SDK, commercial-grade Web Live2D character and responsive Studio (MD3 + Apple HIG) from a single character concept sheet, verified visually on desktop & mobile and shipped as a 100% self-contained static bundle on Cloudflare Workers Static Assets.

When working inside a checkout of `Misakago/langcore-live2d-studio`, read its `AGENTS.md` first.

## Choosing Your Scope

**Agree on the deliverable.** For independent original PNGs and rig data the creator controls, keep their chosen terms with the files. The local pack path does not set a license. Technical quality alone does not establish commercial rights.

- **Adding a new character to this Studio repository**: Complete **Phase 1** (master sheet, 4-pass layer split & missing parts, `rigkit` `schema: 2` pack extraction), wire a decoupled pack (`src/characters/<id>/pack.json` + `public/characters/<id>/` + `npm run check:packs`) or package a zero-deploy GitHub repo (`?pkg=owner/repo`), then verify with **Phase 5** (Playwright QA). Do not rebuild core Phases 2–4 or hardcode character IDs in `src/`.
- **Building a standalone Studio from scratch**: Follow all 6 phases in order.

## End-to-End Pipeline

Follow these 6 phases in order. Read the linked reference file before executing each phase so exact technical constraints and battle-tested fixes are applied from the start.

### Phase 1: Master Front Sheet, Layer Split & 47-Part Completion

**Check inputs first.** If the user already has aligned RGBA layers, validate them in step 4 and generate only missing parts. Otherwise use the active image generation backend:
- **GPT Image (`gpt-image-*` via Playground CLI / `codex-image2`)** — supported first-class backend for master generation and per-part / pass-order layer splitting (see [references/playground-fallback.md](./references/playground-fallback.md)).
- **Nano Banana (`image-generator` or `scripts/nb3-batch-split/batch_split.py`)** — supported when built-in `image-generator` or `GEMINI_API_KEY` is already configured. Never ask the user to paste `GEMINI_API_KEY` in chat when using GPT Image or built-in tools.

1. Establish a canonical symmetrical front A-pose / T-pose master image on a **true 2K `3:4` canvas (`>= 1536×2048`, e.g. `2048×2730` or `2556×3408`, visible character height `>= 1800 px`, tight margins)** from the user's character sheet. **Reject silent 1K downgrades (e.g. `864×1152`, `1086×1448`) and NEVER upscale a `< 1536×2048` image to fake 2K**—if built-in `image-generator` returns `< 1536×2048` or `429`, generate the native high-res master via `gpt-image-playground` instead. Inspect the master at 200% head zoom before splitting to confirm cohesive anime charm and round pupils. Finished high-res front-facing full-body art can serve as the master directly: place it on the `3:4` canvas without resampling.
2. **Generate for motion in LangCore pass order (P1 body → P2 face & P3 hair from head crop → P4 eyes from eye crop) while keeping visible pixels faithful to the master.**
   - When using the batch script (`scripts/nb3-batch-split/batch_split.py`), follow [references/nb3-batch-split-template.md](./references/nb3-batch-split-template.md) for the first ~21 parts plus background.
   - When using **GPT Image** or single-image per-part generation, follow [references/playground-fallback.md](./references/playground-fallback.md) and [references/nb3-part-decomposition.md](./references/nb3-part-decomposition.md): **keep visible face/eye/hair features faithful to the locked 2K master** (extract/clean from the 2K master or full-head anchored edits + local occlusion fill). **NEVER** generate `sclera`, `iris`, `highlights`, `lashes_upper`, `lashes_lower`, `brows`, and `bangs` as 6–9 disconnected from-scratch redraws (which causes uncanny-valley style clash: vertical slit pupils, sanpaku staring white rims, and harsh thick black hair lines), and **NEVER** draw closed eyelashes or mouths with `PIL ImageDraw` geometric arcs—generate expressions (`closed_eyes`, `open_mouth`, `starry_pout`) via full-head anchored image-to-image edits matching the master's line weight and color.
   - P1 must paint the opaque inner rear hair behind the entire face through the nape, continuing the local shadow color and strand direction. Keep outer highlights on exposed hair. Extend the neck under the jaw, overlap joints, and complete skin and eye surfaces under moving features.
3. **Auto-register zoomed/shifted outputs back to master coordinates (standard LangCore post-processing).** Image models (both Nano Banana and GPT Image) frequently return isolated parts slightly zoomed or shifted on the canvas. Just like the upstream `batch_split.py` pipeline, **register and snap each valid transparent part back into master coordinates** using SIFT/RANSAC feature matching or silhouette/landmark alignment against the master, then verify the restacked composite visually. Only reject and regenerate a part when the art itself is corrupted (wrong design/pose, baked checkerboard instead of alpha, broken anatomy, or missing hidden surface).
4. **Inspect the actual sheets selected for the rig.** Check native alpha, alignment at the chosen canvas size, and absence of painted checkerboards. Inspect `rear_hair.png` before `compare.jpg`. Reject a face-shaped hole, a duplicate face, a bright crown behind the jaw, a dark painted disk or a hard seam. Compare with the adjacent shadow of the same hair, including pale hair. For supplied sheets or custom pipelines, run `python scripts/nb3-batch-split/check_rear_hair.py BACK.png FACE.png QA_DIR` on aligned full-canvas layers (or hide the face and inspect rear hair alone on contrasting backgrounds). **Before packing, inspect a side-by-side `Master Head 200% vs Restacked Head 200%` comparison**: reject immediately if pupils became vertical/slit, sclera exposes staring white rims, outlines thickened into harsh black coloring-book lines, or overall facial appeal/likeness drifted from the master.
5. Use `pngjs` and `scripts/rigkit/index.mjs` to validate the actual source sheets with `extractLayerAlpha(..., { mode: 'native' })`. Keep native-alpha requests native throughout generation and export—never run hard-threshold binary alpha matting that destroys anti-aliased line edges. Enforce a minimum facial part pixel budget before packing (`face_base >= 384×384 px`, recommended `>= 512×512 px`; `eye_*_sclera >= 120 px` wide; `mouth_closed >= 96 px` wide): when a tall full-body master makes the cropped head fall below this budget, work on a 2×–3× logical canvas with high-res head/eye crop aligned passes instead of slicing a 1× full-body image straight into `rig.json`. Ensure `face_base` and `eye_*_sclera` are 100% solid (zero center holes so Stencil masking never clips irises) with anti-aliased edges, and keep `"visible": true` on expression-driven layers (`eye_*_closed`, `eye_*_starry`, `mouth_cavity/tongue/teeth/pout`) in `rig.json`. Use `createAtomicPackWriter` for cropped parts, schema 2 pixel pivots and z-order. Write each artwork license after the directory swap. Verify `npm run check:packs`. For contact poses, place each grip at a shared opaque point of the hand and target and keep the shoulder pivot separate. Test both tilt directions.
- 4-pass batch split template: [references/nb3-batch-split-template.md](./references/nb3-batch-split-template.md)
- Detailed 47-part spec, prompt rules & extraction pipeline: [references/nb3-part-decomposition.md](./references/nb3-part-decomposition.md)
- GPT Image / per-part splitting & registration guide: [references/playground-fallback.md](./references/playground-fallback.md)

### Phase 2: Zero-SDK WebGL2 Rig, Physics3 & Anime Rendering
1. Implement `bezierWarp.ts` (4×4 Cubic Bézier surface FFD + 1D Cubic Bézier path deformer + `MultiPendulumChain`).
2. Implement `webglRenderer.ts` with WebGL2 Hardware Stencil Buffer masking (`sclera` → iris/highlights, `mouth_cavity` → tongue/teeth, `body_inner` → `neck_shadow`).
3. Enforce unified **`Body → Neck → Head` Forward Kinematics** (`evalBodyPoint` + `applyNeckDeform` + `liveHeadPivot`) on a high-density `16×36` torso/neck mesh to prevent head-neck detachment at large body tilts.
4. Keep eye deformation free of linear X/Y diagonal shear (`tiltShearY`), and implement authentic anime conventions:
   - **Translucent Brows Over Bangs** at `~68%` alpha
   - **Translucent Upper Lashes Over Bangs** at `~28%` alpha
   - **Dynamic Bangs Cast Shadow** on forehead (`u_mode == 3`)
5. Wire `physics.ts` with coupled Physics3 pendulum chains (hair mid/tip cascades, ahoge, articulated ears/headgear, 2D eye jelly X/Y, outer lash micro-wiggle, skirt, dangling ribbons, sleeves, and optional `tail` / `tail_*` S-wave tail, with legacy `whale_tail*` aliases still supported). For organic/white animal ears, use `head_fin_L/R` instead of `cat_ear_L/R` to get identical bounce without cyber LED cyan tinting; set `"bust": false` in `rig.json` for petite/flat-chested/loose-uniform rigs.
- Complete math, shader passes, and distortion pitfall fixes: [references/webgl2-rig-physics-anime.md](./references/webgl2-rig-physics-anime.md)

### Phase 3: Local ARKit 52 Face Tracking & Privacy Mode
1. Bundle MediaPipe Vision WASM + `face_landmarker.task` locally under `public/mediapipe/` (zero runtime CDN dependencies).
2. Apply per-channel **One-Euro Filter** (jitter-free when still, instant response on fast motion) + optional Web Audio microphone lip-sync.
3. Implement **Privacy Mode (point-cloud mode)**: hide raw RGB `<video>` and render a dark cyan/green facial landmark wireframe instead.
4. Always trigger UI telemetry sync immediately whenever `faceDetected` flips (never throttle boolean edge transitions behind a slow UI timer).

### Phase 4: Minimal Professional Studio UI (Desktop + Mobile)
1. Strictly follow **Material Design 3** surface tokens + **Apple HIG** frosted glass. Keep chrome ultra-clean: no redundant top-left logos, no verbose technical subtitles/badges, and no decorative colored dots inside expression pills.
2. Desktop (`>= 1024px`): floating top mode toolbar + left expressions & tracking dock + right tabbed inspector (`Params / Layers / Physics / Speak`) + bottom zoom/FPS pill.
3. Mobile (`< 1024px`): dedicated `MobileStudioChrome.tsx` with safe-area top bar, 6-tab MD3 bottom dock, non-blocking translucent bottom sheet (`max-height: 42dvh`, swipe-down dismiss, no backdrop dim), persistent mounted `<video>` container (visible as compact top-right PiP **only** when `telemetry.active`), gentle auto-framing lift (`panYOffset: 0.08–0.10`, `zoomAdd: 0`), and native multi-touch gestures (1-finger look-at/pan, 2-finger pinch-zoom/pan, double-tap reset).
- UI tokens, tracking architecture & mobile interaction checklist: [references/studio-ui-tracking-mobile.md](./references/studio-ui-tracking-mobile.md)

### Phase 5: Automated Visual QA & Showcase Verification
1. Build with Vite (`base: './'`) and launch Playwright with WebGL enabled (`--use-gl=angle --use-angle=metal --enable-webgl --ignore-gpu-blocklist`).
2. Open `?char=<id>` (or `?pkg=owner/repo`), pre-set first-visit `localStorage` keys (`live2d-studio-tour-done`, `live2d-studio-bgm-consent`) so onboarding modals do not block clicks, stub optional `/api/presence` & `/api/iphone/status` routes on bare static servers, and capture + **visually inspect** screenshots (`read_file`) across:
   - Desktop `1440×900` (neutral, expressions, extreme head/body poses, wireframe)
   - Mobile `390×844` @ 2x touch (home, expression sheet open, dark mode tracking idle, active privacy PiP)
3. **Test each character separately.** Hold the torso still. Check neutral and yaw, pitch and roll independently at both limits. Isolate both arm sliders at ±0.5 and ±1. Then combine head motion, body lean and opposite arm movements. Inspect close-ups of the jaw and shoulder joins as well as the full silhouette. Check that tails stay attached to the waist, garments stay with the torso, hands keep contact and no second sleeve or prop appears. Repeat after any asset replacement. Require zero console errors, page errors and failed asset requests. Recheck eye shear, toolbar clearance and idle PiP.

### Phase 6: Self-Contained Packaging, Zero-Deploy `?pkg=` & Cloudflare Deployment
1. **Zero-deploy sharing (recommended for new characters)**: Publish a public GitHub repo using `Misakago/langcore-live2d-package-template` (`langcore.json` schema 1, `characters/<id>/pack.json` with `assetBase: "."`, `rig.json` with `parts/<id>.png`, `avatar.png`, `LICENSE.md`) and share `https://langcore-live2d-studio.togetherconsider.workers.dev/?pkg=<owner>/<repo>` (tracks `main`, or pin `@v1.0.0` for immutable jsDelivr caching).
2. **Self-contained bundle**: Delete `.DS_Store` inside `dist/`, refresh static handoff archive (`zip -qr`), and verify zero external CDN/font URLs.
3. **Cloudflare Workers Static Assets** (if self-hosting the full Studio): Configure `config/wrangler.jsonc` (`assets.directory` pointing at `dist/`, `not_found_handling: "single-page-application"`, current `compatibility_date`), run `npm run deploy`, then smoke-test the live URL (`/` + `rig.json` + a part PNG + `mediapipe/face_landmarker.task`) for `HTTP 200`.
- Packaging, QA scripts, demo recording & Cloudflare deploy commands: [references/packaging-qa-cloudflare.md](./references/packaging-qa-cloudflare.md)

## Non-Negotiable Quality Gates

| Check | Requirement |
|---|---|
| **Self-containment** | `base: './'`, local `public/mediapipe/*`, system fonts only, zero external CDN calls |
| **Anatomy integrity** | Unified Body → Neck → Head motion, connected joints, continuous shaded hair behind moving faces, no diagonal eye shear |
| **Anime fidelity** | translucent brows (~68% alpha over bangs), translucent upper lashes (~28% alpha over bangs), dynamic bangs forehead shadow |
| **Studio minimalism** | Zero redundant top-left logo, zero verbose subtitles/badges, zero decorative dots in buttons |
| **Mobile ergonomics** | `100dvh`, `viewport-fit=cover`, non-blocking `42dvh` sheet, gentle `0.08–0.10` lift, idle PiP hidden (`1×1 opacity: 0`) |
| **Engine neutrality** | Keep `src/engine/` character-agnostic; put character behavior in `rig.json` and canonical roles from `partRole.ts` |
| **Security & hygiene** | Never store API keys in repo/scripts; scrub `.DS_Store` before zip/deploy |
| **Single-master unity** | Strictly 1 character per session; split all head, face, expression, and outfit layers from the same unified full-body `master.png` (never graft a separate HD head or overlay a replacement coat/cape) |
| **Blush layer naming** | Always name cheek blush parts `blush_R` / `blush_L` (never plain `blush`) so neutral default pose never renders unintended pink cheeks |
| **Clean seam & cutout QA** | Keep `neck_shadow` subtle directly beneath the chin (do not darken the whole neck); strip rectangular white/gray background leftovers behind shoulders/hair; remove stray hair/outline ghosts above closed eyelids |
| **1:1 Live vs Master QA** | Always inspect `qa_master_vs_live_1to1.png` (master art vs live Studio 250% neutral, blink, and open-mouth captures) before signing off |
| **Head/face pixel budget & AA** | Require `face_base >= 384×384 px` (rec. `>= 512×512 px`), `eye_*_sclera >= 120 px` wide, and `mouth_closed >= 96 px` wide with smooth anti-aliased alpha (no binary threshold matting); upscale to a 2×–3× logical canvas + aligned head/eye crop passes if the full-body master leaves the head too small |
| **Extreme-angle tear QA** | Reject `qa_desktop_head_grid.png` if `Yaw ±25°` or `Pitch +15° / Roll +12°` shows vertical cheek tear lines, misaligned collar/shoulder triangles, or stray inner/outer corner specks above closed eyelids |
| **Pure `back_hair` & limb-dup QA** | Inspect `back_hair.png` alone before packing: it must contain **only hair** (zero residual torso, shirt, tie, arms/hands, skirt, stockings, or shoes behind moving limbs). Confirm `d09_body_extreme.png` shows exactly 2 arms with zero doubled silhouettes |
