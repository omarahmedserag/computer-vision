# Comp Assignment

This folder contains the report and MATLAB script for the ball-segmentation
assignment.

## Files

- `report.pdf` — the report originally named `Computer vision copy.pdf`.
- `src/comp_assignment.m` — the submitted segmentation script.

## Script inputs and outputs

The script expects RGB frames in `balls_frames/img/` and matching ground-truth
masks in `balls_frames/msk/`, relative to MATLAB's current working directory.
It is intended to create segmentation masks, compare them with the ground truth
using Dice similarity, and save output images in an `output/` directory.

The image data is not included in this repository. The MATLAB source has been
preserved as supplied; this reorganization does not repair or validate the
script.
