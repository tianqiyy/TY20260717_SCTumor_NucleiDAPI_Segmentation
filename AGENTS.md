# AGENTS.md

## Project Purpose

This project evaluates methods for segmenting DAPI-stained nuclei in
subcutaneous tumor images. Work should be reproducible, biologically sensible,
and organized so segmentation methods can be compared fairly.

## Working Agreement

- Follow the user's instructions one step at a time.
- Do not begin a later step without an explicit user request.
- Before editing files, briefly state what will be changed.
- Keep each change small and limited to the requested task.
- Do not create, modify, move, or delete anything outside the project folder
  without the user's explicit permission.
- Do not delete, rename, or overwrite image data without explicit permission.
- Treat all 50 files in the `Images` folder as immutable raw images: do not
  modify, rename, move, delete, or overwrite them.
- Never modify original microscopy images. Write derived files to a separate
  output directory.
- Do not install packages, download models, or access the network without first
  explaining why they are needed and obtaining any required approval.
- Report assumptions instead of silently inventing experimental details.

## Scientific Practice

- Preserve image bit depth and metadata when loading microscopy files.
- Record pixel size, channel selection, preprocessing, parameters, software
  versions, and random seeds when applicable.
- Separate parameter tuning images from final evaluation images.
- Compare methods on the same images and annotations.
- Prefer instance masks when individual nucleus counts and touching nuclei
  matter; use `0` for background and a unique positive integer per nucleus.
- Evaluate both pixel-level overlap and object-level detection quality.
- Inspect overlays for merged nuclei, split nuclei, missed dim nuclei,
  artifacts, and edge effects; metrics alone are not sufficient.
- Avoid conclusions from synthetic data or unannotated images.

## Code Quality

- Use Python for analysis unless the user requests another environment.
- Favor clear, testable functions and explicit configuration over notebook-only
  state or hard-coded paths.
- Use relative project paths in configuration and command examples.
- Add focused tests for metrics, image loading, and segmentation behavior.
- Validate input dimensions, channel choice, mask alignment, and output types.
- Keep generated results, caches, and large image data out of version control.

## Verification

- Run the narrowest relevant tests after each implementation step.
- For image-processing changes, verify outputs on a small representative image
  and inspect a saved boundary overlay.
- State what was tested, what was not tested, and any remaining uncertainty.
