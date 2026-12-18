# GPT Image Playground Image-Splitting Workflow

GPT Image Playground is the image-generation backend when running in Codex (or when Antigravity's built-in Nano Banana / `image-generator` is unavailable). This workflow preserves the LangCore pass sequence and quality gates; Playground generates one explicit part per image rather than implementing the repository's multi-layer API. When running in Antigravity with built-in Nano Banana available, prefer Nano Banana for pixel-locked splitting instead of this Playground fallback.

## Before Generation

1. Read the current `parameters --json` result and query the selected model with the intended reference-image count. Do not assume a requested size, transparency mode, output format, or model name is supported just because the CLI accepts it.
2. Keep the user's active profile and model. If the user authorizes testing another configured Playground profile/model, record the original values and restore them immediately after the test.
3. Choose one clear part from P1 as a capability check. Use the character's locked master as the reference. Do not use a previous failed layer as the new source of truth.
4. Save the exact prompt and record task ID, source master, model, requested format/size, and output path in the role's work log.
5. Do not invoke Gemini or request `GEMINI_API_KEY` unless the user explicitly asks to change image backends.

## Inspect Before Continuing

Check the actual returned file, not only the task status:

- Confirm PNG signature, native alpha, real dimensions, and non-empty alpha.
- Compare the layer against the master at the same coordinate space. Measure registration with the repository estimator where enough features exist; if estimation is unavailable, record that fact and visually compare unchanged landmarks rather than inventing a transform.
- Hide the face and inspect the rear-hair interior by itself. It must cover the movement region continuously, use local underside shading, and not contain a face-shaped hole, duplicate fringe, bright patch, or dark disk.
- Inspect the source and layer together for silhouette, strand, pose, and visible-art drift. Verify that stacking the approved layers reproduces the source.

Do not upscale or stretch an output to disguise a size mismatch. If a smaller result is otherwise usable, only register/resample it when the repository pipeline permits that transform and the result still passes visual inspection; record the operation. Size compliance alone never makes a bad layer usable.

## Stop Condition

If the test part fails a hard technical requirement or its visible geometry/hidden fill is wrong, do not proceed to dependent passes or batch the remaining characters with that setup. Retry only if a concrete prompt ambiguity explains the defect and the revised prompt resolves it, at most once. If explicit constraints were already ignored or the defect repeats, record the samples as rejected and stop that model for the affected part. A different route counts as materially different only when its model ID or image-generation implementation changes; changing only a profile name or endpoint is insufficient. Never substitute Python/Pillow/Canvas code-drawn art parts (closed eyes, lashes, mouth parts, rectangular neck shadow, or flat-color back hair) or hard-cut uncompleted limbs. Continue with human-authored source layers/masks only when they stay in master coordinates and pass the same alpha, registration, visible-art, and coverage checks. Do not keep spending generations on a demonstrated model limitation or silently switch to an unauthorized backend; instead report the blocker (for example, recommend switching to Antigravity with built-in Nano Banana).

Rejected samples may remain in `generated/` for audit, but must never be copied into `parts/`, packed, or presented as finished.
