# GPT Image (Playground / codex-image2) Layer-Splitting Guide

GPT Image (`gpt-image-2 / 2.5 / 2.6`) is a fully supported backend for Phase 1 master generation and Live2D layer splitting (P1 → P2/P3 → P4). Follow the same LangCore pass order and part contracts as [nb3-part-decomposition.md](./nb3-part-decomposition.md).

## 1. Two Practical Splitting Modes (Use Whichever Fits the Part)

1. **Direct Native-Alpha Part Generation + Auto-Registration (Default, matches upstream LangCore):**
   - Pass the locked `3:4` master (or registered head/eye crop) as the reference and request a native-alpha RGBA PNG for the target part (e.g. `arms`, `back_hair`, `body_inner`, `face_base`, `hair_bangs`, `mouth_kit`, `eye_closed`).
   - **Auto-register zoomed or shifted outputs back to master coordinates:** Just like upstream Nano Banana 3 (where `batch_split.py` runs SIFT registration on every pass because models routinely return isolated parts enlarged or shifted), **never discard a clean, art-faithful transparent part merely because it zoomed or shifted on the canvas**. Align/snap it back to the master canvas using SIFT/RANSAC feature matching (the same approach as `scripts/nb3-batch-split/batch_split.py`) or silhouette/landmark registration, and keep the original master pixels on visible regions where appropriate while preserving the generated hidden-surface extensions.
2. **Full-Context Anchored Edit + Extraction (Optional for small facial/occluded parts):**
   - For small facial parts (closed eyes, mouth shapes) or heavily occluded sleeves/rear hair, you may keep the full character or head crop anchored in frame and instruct GPT Image to remove only the occluding element (or edit the expression in place), then extract the changed region directly in master coordinates.

## 2. Practical Quality Checks (Keep Moving, Don't Over-Block)

- Confirm native transparent RGBA PNG (no baked checkerboard background).
- After auto-registration back to master coordinates, stack the layers over the master and inspect visually:
  - Silhouette, lineart, palette, and proportions match the master cleanly.
  - `rear_hair.png` has continuous underside hair behind the face with no face-shaped hole (`check_rear_hair.py` or visual check with face hidden).
  - Occluded shoulder caps / extended neck / hidden skin behind bangs are filled so head tilt and arm swing do not expose gaps.
- Only regenerate a part if the artwork itself is broken (wrong character/pose, baked checkerboard, missing hidden fill, or bad anatomy).
- Never ask the user for `GEMINI_API_KEY` when using GPT Image, and never commit API keys to the repository.
