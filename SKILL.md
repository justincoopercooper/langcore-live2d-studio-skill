---
name: langcore-live2d-studio
description: Create, rig, package, QA, or deploy characters and the zero-SDK WebGL2 Studio in the LangCore Live2D Studio repository. Use its repository workflow and gates; this is not a Cubism model-authoring skill.
---

# LangCore Live2D Studio

Use this skill when working in `Misakago/langcore-live2d-studio` or building a character pack for its WebGL2 player. Read the checked-out repository's `AGENTS.md` and this repository skill first when available; the references bundled here are the workflow source when only this skill is installed.

## Choose the Deliverable

- **New character pack:** Complete the repository's Phase 1 asset pipeline, create a decoupled schema-2 pack, then perform per-character Studio QA. Do not rebuild the shared engine or hardcode character IDs into `src/`.
- **Standalone Studio or engine work:** Follow the repository phases in order: asset pipeline, WebGL2 rig and physics, local face tracking, responsive Studio UI, visual QA, then packaging/deployment. Read each detailed reference before implementing that phase.
- **Existing aligned layers:** Validate them and produce only missing or failed parts. Do not regenerate or replace passing assets without a demonstrated defect.

Agree on the deliverable and rights before work that publishes or distributes artwork. The Studio code and character assets have separate licenses; a technically valid pack does not establish permission to publish it.

## Character Asset Workflow

1. **Lock the master.** Use the user's approved front-facing full-body artwork or reference sheet. Preserve the source pose, expression, proportions, and visible pixels. Record source path, dimensions, alpha, crop/placement, hash, and known limitations. Do not upscale low-resolution faces and present invented detail as original.
2. **Route image generation by host environment.** For a new redraw, generate the master from the approved identity reference. Split finished art in LangCore order: P1 whole body, then P2 face and P3 hair from the same registered head crop, then P4 eyes from the registered P2 eye crop, following the part roles and hidden-surface contracts in [the 47-part specification](references/nb3-part-decomposition.md).
   - **In Antigravity** (when built-in Nano Banana / `image-generator` is available): prefer **Nano Banana (`image-generator`)** as the primary image backend for pixel-locked layer splitting and hidden-surface completion.
   - **In Codex** (or when built-in Nano Banana is unavailable): use **GPT Image Playground** via **full-context anchored editing + in-place extraction/diff** (keep the character/head crop in frame as a coordinate anchor to prevent auto-zooming; see [the Playground image-splitting protocol](references/playground-fallback.md)).
   - Never ask the user for `GEMINI_API_KEY` or silently switch to an unauthorized backend. The legacy batch template is reference material for layer names and QA only unless that backend is explicitly requested.
3. **Register and inspect actual outputs.** Confirm native-alpha PNG, canvas and coordinates, no fake checkerboard, clean alpha, and correct overlap. SIFT/RANSAC is an automatic registration estimator, not a universal quality verdict: record when a fit is unavailable and inspect the original-position layer. Visually inspect `rear_hair.png` with the face hidden, then the contact sheet and restack comparison. Reject face-shaped gaps, duplicate features, mismatched hair shading, changed visible artwork, or misplaced parts. Never resize a failed result just to claim the canvas contract passed.
4. **Gate later passes.** Continue to P2/P3 only after P1 has usable registered layers and complete hidden surfaces. Continue to P4 only after the face/hair crops are correct. Retain the last passing sheet while testing a replacement; do not put rejected or exploratory outputs in a pack.
5. **Complete missing motion parts.** Add character-appropriate layers such as independent arms, ears, neck shadow, mouth kit, closed eyes, clothing, and accessories. Keep each moving feature under one motion owner and preserve covered surfaces. Follow the part-role hierarchy in the decomposition reference rather than inventing incompatible IDs.
6. **Build and verify the pack.** Use `scripts/rigkit/index.mjs`, native alpha extraction, pixel-space pivots, and the atomic pack writer. Add the character's own `LICENSE.md` and `src/characters/<id>/pack.json`; run `npm run check:packs`. In Studio, inspect neutral, independent head axes, both arm limits, blinks, expressions, and mouth shapes on desktop and mobile. Run the repository's Playwright QA and resolve console, page, and asset-load errors before calling it complete.

## Image Backend Rules

Choose the image backend based on the active host environment:

- **Antigravity (built-in Nano Banana / `image-generator` available):** Use **Nano Banana (`image-generator`)** first for master generation and P1–P4 pixel-locked layer decomposition.
- **Codex (or no built-in Nano Banana):** Use **GPT Image Playground** CLI with the user's currently active profile/model; inspect actual reference-image, transparency, format, and size capabilities before generation.

Never ask the user to expose any secret (`GEMINI_API_KEY`, tokens, etc.) in chat or save credentials in the repository, and never silently switch to an unauthorized backend.

**No code-drawn art layers (hard rule):** Never synthesize, draw, or fill character art parts with Python, Pillow, Canvas, or SVG code (including closed eyes, lashes, mouth cavity/teeth/tongue, rectangular `neck_shadow`, or flat-color cutout `back_hair`), and never pack hard-cut limbs whose occluded sleeves/shoulders were not completed. Scripts are only for registration, alpha/bounds verification, rig packaging, and QA.

For each character, test one clear P1 part before generating the remaining layers. Preserve the LangCore pass order, and record task ID, backend/model, exact prompt, reference files, requested settings, actual dimensions, and QA decision. A successful API response, transparent PNG, or matching aspect ratio is not proof of a usable layer.

If a layer fails, retry on that model only when a specific ambiguity is identifiable and the revised prompt directly resolves it; allow at most one such retry. If explicit constraints were already ignored or the defect repeats, stop that model for the affected part. A different Playground route counts as materially different only when the model ID or image-generation implementation changes, not merely the profile name or endpoint. Do not spend quota on cosmetic prompt variations, do not substitute code-drawn placeholders, and do not move rejected output into a pack. Artist-authored layers means source artwork or masks created/approved by a human, kept in the master coordinate space and independently checked for alpha, registration, visible-pixel fidelity, and hidden-surface coverage. If the current backend cannot pass the P1/part gate (for example, GPT Image Playground auto-zooming isolated layers in Codex), stop and report the precise blocker and minimum user action needed (such as running the split in Antigravity with Nano Banana or supplying human-authored layers).

See [the Playground image-splitting protocol](references/playground-fallback.md) for the Playground generation and inspection checklist.

## Rig and Studio Invariants

- Keep `src/engine/` character-agnostic; put character-specific behavior in `rig.json` and supported canonical part roles.
- Maintain connected Body → Neck → Head motion, intact joints, correctly layered face masks, and continuous shaded rear hair. Avoid diagonal eye shear.
- Respect the repository's native-alpha handling and source-resolution coordinates; never key a native-alpha asset unless the artist explicitly requests a legacy chroma-key import.
- Follow the detailed [WebGL2 rig and physics](references/webgl2-rig-physics-anime.md), [Studio UI and tracking](references/studio-ui-tracking-mobile.md), and [QA/package/deployment](references/packaging-qa-cloudflare.md) references only when those phases are in scope.

## Rights and Distribution

Preserve upstream notices and the bundled AGPL-3.0 license for adapted skill material. For artwork, inspect the individual source and pack terms; do not infer commercial rights from Studio use. Before publishing a pack, confirm its license and credits. Before pushing code, inspect the target remote and staged diff; never push a character asset, credential, or unrelated worktree change by accident.
