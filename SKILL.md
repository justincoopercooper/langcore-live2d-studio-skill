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
2. **Run the default four-pass split** on finished full-body art: P1 whole body, then P2 face and P3 hair from the same registered head crop (parallel when the backend permits), then P4 eyes from the registered P2 eye crop. Follow the exact layer contracts and prompts in [the batch template](references/nb3-batch-split-template.md). If that backend is unavailable, use the per-part prompts and rules in [the 47-part specification](references/nb3-part-decomposition.md).
3. **Register and inspect actual outputs.** Confirm native-alpha PNG, canvas and coordinates, no fake checkerboard, clean alpha, and correct overlap. SIFT/RANSAC is an automatic registration estimator, not a universal quality verdict: record when a fit is unavailable and inspect the original-position layer. Visually inspect `rear_hair.png` with the face hidden, then the contact sheet and restack comparison. Reject face-shaped gaps, duplicate features, mismatched hair shading, changed visible artwork, or misplaced parts. Never resize a failed result just to claim the canvas contract passed.
4. **Gate later passes.** Continue to P2/P3 only after P1 has usable registered layers and complete hidden surfaces. Continue to P4 only after the face/hair crops are correct. Retain the last passing sheet while testing a replacement; do not put rejected or exploratory outputs in a pack.
5. **Complete missing motion parts.** Add character-appropriate layers such as independent arms, ears, neck shadow, mouth kit, closed eyes, clothing, and accessories. Keep each moving feature under one motion owner and preserve covered surfaces. Follow the part-role hierarchy in the decomposition reference rather than inventing incompatible IDs.
6. **Build and verify the pack.** Use `scripts/rigkit/index.mjs`, native alpha extraction, pixel-space pivots, and the atomic pack writer. Add the character's own `LICENSE.md` and `src/characters/<id>/pack.json`; run `npm run check:packs`. In Studio, inspect neutral, independent head axes, both arm limits, blinks, expressions, and mouth shapes on desktop and mobile. Run the repository's Playwright QA and resolve console, page, and asset-load errors before calling it complete.

## Image Backend Rules

Prefer the repository's documented batch backend when it is configured. Never ask the user to expose a secret in chat, save credentials in the repository, or imply that a different image tool implements the same multi-layer API.

When using GPT Image Playground or another per-image tool as a fallback:

- Read the relevant repository prompt and inspect the active model's actual reference-image, transparency, format, and size capabilities before generating.
- Keep the pass order and exact part definitions, but submit one explicit part per output. Record task ID, model, prompt, reference files, requested settings, actual output dimensions, and QA decision.
- Use one P1 part as a capability check before spending a batch of generations. A transparent PNG or successful API response is not evidence of correct isolation, registration, or hidden-surface completion.
- If the output changes visible source art, misses native alpha, cannot be registered, has an incorrect hidden fill, or repeatedly ignores the required framing, stop that backend for the affected part and report the blocker. Do not burn repeated retries on a demonstrated capability mismatch.

See [the Playground fallback protocol](references/playground-fallback.md) for the specific checks and stopping rule.

## Rig and Studio Invariants

- Keep `src/engine/` character-agnostic; put character-specific behavior in `rig.json` and supported canonical part roles.
- Maintain connected Body → Neck → Head motion, intact joints, correctly layered face masks, and continuous shaded rear hair. Avoid diagonal eye shear.
- Respect the repository's native-alpha handling and source-resolution coordinates; never key a native-alpha asset unless the artist explicitly requests a legacy chroma-key import.
- Follow the detailed [WebGL2 rig and physics](references/webgl2-rig-physics-anime.md), [Studio UI and tracking](references/studio-ui-tracking-mobile.md), and [QA/package/deployment](references/packaging-qa-cloudflare.md) references only when those phases are in scope.

## Rights and Distribution

Preserve upstream notices and the bundled AGPL-3.0 license for adapted skill material. For artwork, inspect the individual source and pack terms; do not infer commercial rights from Studio use. Before publishing a pack, confirm its license and credits. Before pushing code, inspect the target remote and staged diff; never push a character asset, credential, or unrelated worktree change by accident.
