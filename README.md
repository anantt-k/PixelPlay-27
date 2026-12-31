# PixelPlay '27 — VLG IIT Roorkee

Satellite image restoration and building change detection using deep learning.

## Participant

- Name: Anant Kumar
- Enrollment Number: 26125004
- Institute: IIT Roorkee
- Branch: Data Science and Artificial Intelligence
- Kaggle Team: vibecoder

## Competition

[PixelPlay '27 — Kaggle](https://www.kaggle.com/competitions/vlg-pixel-play-27)

## Original Problem Statement

The objective is to reconstruct clean satellite images from corrupted
128 × 128 RGB images while preserving structural details, colour
consistency and spatial information.

## Dataset

| Split | Images |
|-------|-------:|
| Training | 3,600 |
| Validation | 400 |
| Testing | 3,000 |

## Approach

- Residual image restoration
- Corruption-aware feature extraction
- Multi-scale encoder-decoder architecture
- Exponential Moving Average (EMA)
- Composite restoration loss
- Mixed-precision training
- Cosine learning rate scheduling
- Eight-way test-time augmentation
- Local contrast refinement

## Experimental Results

| Experiment | Public Leaderboard Score |
|------------|-------------------------:|
| Earlier model | 0.78869 |
| V3 initial training | 0.82815 |
| V3 extended training | 0.83369 |
| V3 contrast refinement | **0.83680** |

## Evaluation Metrics

- FSIMc — 60%
- MS-SSIM — 40%

## Technologies Used

- Python
- PyTorch
- NumPy
- OpenCV
- SciPy
- Pandas
- Matplotlib
- CUDA

## Hardware

- NVIDIA Tesla T4
- Kaggle Notebooks

## HOTS — Did the Building Really Change?

The additional challenge involves restoring satellite images captured
at two different times and detecting building construction or removal.

Status: Pending

## Documentation

The competition report will document the methodology, experiments,
results, challenges and limitations.

## Acknowledgements

Vision and Language Group (VLG), IIT Roorkee, for organizing
PixelPlay '27.
