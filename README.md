# Computer Vision Assignments

This repository contains two separate MATLAB assignments. Each assignment has its
own report, source files, and inputs or results; the projects are not one shared
pipeline.

## Assignment overview

| Assignment | Focus | Report |
| --- | --- | --- |
| [`comp-assignment`](assignments/comp-assignment/) | Segment balls in image frames and compare masks with ground truth using Dice similarity. | [`report.pdf`](assignments/comp-assignment/report.pdf) |
| [`computer-assignment-2`](assignments/computer-assignment-2/) | Shape and texture feature analysis, plus a Kalman-filter tracking experiment. | [`report.pdf`](assignments/computer-assignment-2/report.pdf) |

## Repository layout

```text
assignments/
  comp-assignment/
    README.md
    report.pdf
    src/
      comp_assignment.m
  computer-assignment-2/
    README.md
    report.pdf
    results/
      ball-shape-features.xlsx
      texture-features-per-ball.csv
    source/
      computer-assignment-2.zip
    src/
      shape.m
      t3.m
      texture1.m
```

## Requirements and data

The scripts are MATLAB files. The image-processing scripts use MATLAB Image
Processing Toolbox functions. The reports, source archive, and result files are
included, but the original image sequences, ground-truth masks, and tracking
coordinate CSVs are not.

Input paths in these scripts are relative to MATLAB's current working directory.
See the README in each assignment folder for the expected filenames and
directories. The source files have been organized without changing their
contents; they are preserved as supplied and have not been verified to run
end-to-end.
