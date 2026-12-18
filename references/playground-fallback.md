# GPT Image Playground Fallback

This protocol applies only when the repository's documented multi-layer batch backend cannot be used and the user has authorized Playground as the alternative. It does not redefine the LangCore pass sequence or quality gates.

## Before Generation

1. Read the current `parameters --json` result and query the selected model with the intended reference-image count. Do not assume a requested size, transparency mode, output format, or model name is supported just because the CLI accepts it.
2. Keep the user's active profile and model unless a temporary change is required and authorized. If changed, record the original values and restore them immediately after the experiment.
3. Choose one clear part from P1 as a capability check. Use the character's locked master as the reference. Do not use a previous failed layer as the new source of truth.
4. Save the exact prompt and record task ID, source master, model, requested format/size, and output path in the role's work log.

## Inspect Before Continuing

Check the actual returned file, not only the task status:

- Confirm PNG signature, native alpha, real dimensions, and non-empty alpha.
- Compare the layer against the master at the same coordinate space. Measure registration with the repository estimator where enough features exist; if estimation is unavailable, record that fact and visually compare unchanged landmarks rather than inventing a transform.
- Hide the face and inspect the rear-hair interior by itself. It must cover the movement region continuously, use local underside shading, and not contain a face-shaped hole, duplicate fringe, bright patch, or dark disk.
- Inspect the source and layer together for silhouette, strand, pose, and visible-art drift. Verify that stacking the approved layers reproduces the source.

Do not upscale or stretch an output to disguise a size mismatch. If a smaller result is otherwise usable, only register/resample it when the repository pipeline permits that transform and the result still passes visual inspection; record the operation. Size compliance alone never makes a bad layer usable.

## Stop Condition

If the test part fails a hard technical requirement or its visible geometry/hidden fill is wrong, do not proceed to dependent passes or batch the remaining characters with that setup. One targeted retry is reasonable when the prompt had a concrete ambiguity. If the same defect repeats, record the samples as rejected and switch to a compatible backend or ask for a source layer; do not keep spending generations on a demonstrated model limitation.

Rejected samples may remain in `generated/` for audit, but must never be copied into `parts/`, packed, or presented as finished.
