# Motion Estimation for Video Compression

Block-matching motion estimation in MATLAB, done for CompE 565 Homework 3.

It takes frames 16 to 20 of the `walk_qcif` clip, uses frame 16 as the I-frame and predicts frames 17 to 20 from it. For every 16x16 block it tries every shift within a 30x30 search window (so -7 to +7 pixels each way), keeps the one with the lowest sum of absolute differences, and uses that to build the residual and rebuild the frame. Only the luma (Y) plane is searched.

## What you need

MATLAB R2020a or newer with the Image Processing Toolbox. The input video is already in `data/walk_qcif.avi`.

## Run it

From the project folder in MATLAB:

```matlab
run scripts/step11_runFullPipeline.m
```

This writes the residual frames, reconstructed frames, motion vector plots and a summary CSV to `results/`.

To get the operation counts for the search:

```matlab
run scripts/step13_computeLoad.m
```

The other `scripts/step*.m` files run single steps of the pipeline on their own.

## Tests

```matlab
runtests('tests')
```

The same tests run on GitHub Actions for every push and pull request to `main`.

## Layout

- `src/` the functions (block extraction, search, reconstruction, load counts)
- `scripts/` the steps of the homework
- `tests/` unit tests
- `docs/computational_load.md` how the operation counts are worked out
- `results/` output (ignored by git)
