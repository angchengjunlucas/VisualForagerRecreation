# Paper Reproduction Guide

This repository mirrors the full code and data needed to reproduce the CVPR 2025 paper:
"Gazing at Rewards: Eye Movements as a Lens into Human and AI Decision-Making in Hybrid Visual Foraging".

## Quick Start

1) Create the conda environment

```
conda env create -f environment.yml
```

2) Download the image stimuli

- Source: http://olivalab.mit.edu/MM/uniqueObjects.html
- If you want the exact stimulus set used in the paper, download:
  https://drive.google.com/drive/folders/1OoaAXTsjB_PIhKMw3SuBBG4POq2ReCro?usp=share_link
- Place the images into:
  - `first-training-stage/visual_foraging_gym/envs/`
  - `second-training-stage/visual_foraging_gym/envs/`

3) Download pretrained models

- Download from: https://drive.google.com/drive/folders/1JMXkr1bNewBRpggOIRc8nfRi0grh76OB?usp=share_link
- Replace the `second-training-stage/data/` folder with the downloaded data.

4) Stage 1 training (visual forager PPO)

```
cd first-training-stage
python train.py
```

5) Stage 2 training (iterative fixation model)

```
cd second-training-stage
./runSecondStageTrain.sh
```

6) Evaluation

```
cd second-training-stage
./test_full_vf.sh
```

## Paper Figure Recreation

- Convert model outputs for analysis:
  - `human-foraging-data-analysis/npy2csv.ipynb`
- Plot the main paper figures in MATLAB:
  - `human-foraging-data-analysis/plot_cumulativeScore.m`
  - `human-foraging-data-analysis/plot_saccade.m`
  - `human-foraging-data-analysis/plot_spyder.m`
  - `human-foraging-data-analysis/plot_ClickBiasRatio.m`

## Human Data

For instructions on human data download and preparation, see:
- `human-foraging-data-analysis/README.md`

## Project Map

- `first-training-stage/`: Train the initial RL visual forager model and ablations.
- `second-training-stage/`: Train/test the fixation model and iterative RL stage.
- `human-foraging-data-analysis/`: MATLAB and CSV data to reproduce paper plots.
- Root images (`*.png`, `*.jpg`, `*.gif`): Figures and animations used in the paper.

For a per-file explanation, see `docs/FILE_CATALOG.md`.
