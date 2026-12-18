# GPT Image Playground Image-Splitting Workflow

GPT Image Playground is the image-generation backend when running in Codex (or when Antigravity's built-in Nano Banana / `image-generator` is unavailable). This workflow preserves the LangCore pass sequence and quality gates. When running in Antigravity with built-in Nano Banana available, prefer Nano Banana for pixel-locked splitting instead of this Playground workflow.

## Core Strategy: Full-Context Anchored Editing (Avoid Empty-Canvas Auto-Zoom)

General image-editing models (`gpt-image-2 / 2.5 / 2.6`) strongly tend to **auto-zoom and recenter** when asked to isolate a small part (such as a single arm, closed eyelid, or mouth) on an 80–90% empty transparent canvas. Do **not** rely on "delete 90% of the character to transparent, keep only one small part" prompts.

Instead, keep the full character (P1) or registered head crop (P2–P4) in frame as a **fixed coordinate anchor**, and use two pixel-locked edit patterns:

1. **Subtractive / Occlusion-Removal Edits (for hidden surfaces):**
   - **Arms (`arm_R`, `arm_L`)**: Keep the full character standing in the exact same frame and pose; remove only the occluding capelet, jacket flap, or hair covering the target arm so Playground reveals the complete continuous sleeve and shoulder cap in place. Then extract the arm layer in master coordinates (retaining original master pixels where visible, and taking generated pixels for the newly revealed occluded sections).
   - **Rear hair (`back_hair`)**: Keep the full hair silhouette and shoulders anchored in place; remove only the face, bangs, and side locks so Playground paints continuous shadowed underside hair behind the face.
   - **Clean face (`face_base`)**: Keep the registered head crop anchored in place; remove only the eyes, brows, mouth, and overlapping bangs so Playground paints clean skin without flat patch boundaries.
2. **In-Place Expression Edits + Registered Diff (for facial motion kits):**
   - **Closed eyes (`eye_*_closed`) & mouth kit (`mouth_cavity`, `mouth_teeth`, `mouth_tongue`, `mouth_pout`)**: Edit the registered head crop in place into closed eyes or open mouth shapes (A/O/smile) while leaving hair, head contour, and unaffected features untouched. Extract the art-drawn eyes/mouth in place by comparing against the neutral head crop so the lineart, shading, and coordinates stay 100% faithful to the master.

This keeps 100% of the visual art drawn by the image model while preventing auto-zoom drift. Scripts are used only to align/diff/extract the edited result in master coordinates—never to synthesize or draw art layers from scratch.

## Before Generation

1. Read the current `parameters --json` result and query the selected model with the intended reference-image count. Do not assume a requested size, transparency mode, output format, or model name is supported just because the CLI accepts it.
2. Keep the user's active profile and model. If the user authorizes testing another configured Playground profile/model, record the original values and restore them immediately after the test.
3. Choose one clear P1 occlusion-removal edit (e.g., removing the occluding capelet/hair to reveal `arm_R` in place, or removing the face to reveal `back_hair` in place) as the capability check. Use the character's locked master as the reference. Do not use a previous failed layer as the new source of truth.
4. Save the exact prompt and record task ID, source master, model, requested format/size, and output path in the role's work log.
5. Do not invoke Gemini or request `GEMINI_API_KEY` unless the user explicitly asks to change image backends.

## Inspect Before Continuing

Check the actual returned file and extracted layer, not only the task status:

- Confirm PNG signature, native alpha (when requested), real dimensions, and non-empty alpha.
- Overlay the edited full-context output directly on the locked master: unchanged anchor landmarks (head contour, torso, legs, opposite arm) must stay pixel-locked with no zoom or shift. Measure registration with the repository estimator where enough features exist; if estimation is unavailable, record that fact and visually verify unchanged landmarks rather than inventing a transform.
- Hide the face and inspect the rear-hair interior by itself. It must cover the movement region continuously, use local underside shading, and not contain a face-shaped hole, duplicate fringe, bright patch, or dark disk.
- Inspect the extracted part on the master for silhouette, strand, pose, and visible-art drift. Verify that stacking the approved layers reproduces the source.

Do not upscale or stretch an output to disguise a size mismatch. If a smaller result is otherwise usable, only register/resample it when the repository pipeline permits that transform and the result still passes visual inspection; record the operation. Size compliance alone never makes a bad layer usable.

## Stop Condition

If the anchored full-context edit still drifts, zooms, or fails its hidden-surface / visible-art check, do not proceed to dependent passes or batch the remaining characters with that setup. Retry only if a concrete prompt ambiguity explains the defect and the revised prompt resolves it, at most once. If explicit constraints were already ignored or the defect repeats, record the samples as rejected and stop that model for the affected part. A different route counts as materially different only when its model ID or image-generation implementation changes; changing only a profile name or endpoint is insufficient. Never substitute Python/Pillow/Canvas code-drawn art parts (closed eyes, lashes, mouth parts, rectangular neck shadow, or flat-color back hair) or hard-cut uncompleted limbs. Continue with human-authored source layers/masks only when they stay in master coordinates and pass the same alpha, registration, visible-art, and coverage checks. Do not keep spending generations on a demonstrated model limitation or silently switch to an unauthorized backend; instead report the blocker (for example, recommend switching to Antigravity with built-in Nano Banana).

Rejected samples may remain in `generated/` for audit, but must never be copied into `parts/`, packed, or presented as finished.
