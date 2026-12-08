# 🐀 Where Did the Rat Go? Open-Field Behaviour Tracking

![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white) ![DeepLabCut](https://img.shields.io/badge/DeepLabCut-pose%20data-5A2D82) ![SciPy](https://img.shields.io/badge/SciPy-ndimage-8CAAE6?logo=scipy&logoColor=white) ![Colab](https://img.shields.io/badge/Run%20in-Colab-F9AB00?logo=googlecolab&logoColor=white)

> Turning 12 minutes of video of a rat in an open field into behaviour measures (path, speed, activity, place preference), then building my own tracker and checking it against DeepLabCut.

**[Notebook](rat_behaviour_tracking.ipynb)** · **[Figures](figures/)** · **[Portfolio](https://nomize.github.io/Nneoma_Portfolio/)** · *Neuroscience practical, M1 AIRE, Université Paris Cité, 2026*

## At a glance

| | |
|---|---|
| **Question** | What does a rat do in a novel 1 m × 1 m arena, and can a simple image method locate it as well as deep-learning pose estimation? |
| **Data** | DeepLabCut body coordinates for **36,001 frames** (50 fps, 720 s) + the raw video |
| **Methods** | trajectory analysis, speed and smoothing, behavioural state classification, 2D occupancy histograms, image thresholding, background subtraction |
| **Headline** | **39 m** walked, but moving only **30%** of the time; my tracker lands within **5 cm** of DeepLabCut |

## Results

| Measure | Value | How |
|---|---:|---|
| Distance walked | **39.1 m** | sum of frame-to-frame steps |
| Time moving | **30%** | smoothed speed > 5 cm/s |
| Speed when moving / still | **14.0 / 1.7 cm/s** | mean per state |
| Arena coverage | wall to wall | > 90 cm range in x and y |
| Most visited 5 × 5 cm cell | 5,130 frames (≈1.7 min) | 20 × 20 histogram |
| Own tracker vs DeepLabCut | **median < 5 cm** | 10 frames across the session |

**Reading:** exploration comes in short bursts separated by long pauses, and time is concentrated in a few favoured spots rather than spread evenly over the arena.

## Approach

1. **Path:** plot DeepLabCut body positions and check coverage of the arena.
2. **Speed:** distance per frame × 50 fps, then a **1-second moving average**, because pose jitter alone creates fake movement.
3. **States:** threshold smoothed speed at 5 cm/s → *moving* vs *still*, compare mean speeds.
4. **Place preference:** `np.histogram2d` (20 × 20 bins) → occupancy heatmap.
5. **My tracker:** greyscale → crop to the arena (pixel corners from metadata) → 21-px uniform blur → brightest 0.5% of pixels → centroid → px to cm. Wrapped in a function and run on 10 frames.
6. **Background model:** the per-pixel median of 10 frames gives an empty arena; subtracting it isolates the rat from fixed bright spots.

## Figures

| Trajectory | Occupancy heatmap |
|---|---|
| ![](figures/trajectory.png) | ![](figures/occupancy_heatmap.png) |
| **Raw vs smoothed speed** | **Background subtraction** |
| ![](figures/speed_raw_vs_smoothed.png) | ![](figures/background_subtraction.png) |

## What I learned

- **Smoothing choices change behaviour labels:** without it, jitter makes a still rat look active.
- A transparent image method can come within centimetres of a deep-learning tracker on a clean video, which makes it a useful **sanity check** for pose estimation.
- Vectorised NumPy (boolean masks, histograms) keeps a 36,000-frame analysis to a few lines.

## Next steps

Thigmotaxis (time near the walls vs the centre) as an anxiety index, tracking every frame with the background-subtraction method, and comparing several animals.

## Repository

```
rat_behaviour_tracking.ipynb   path → speed → states → occupancy → own tracker → background subtraction
figures/                       exported plots
```

**Run:** open the notebook in Google Colab and run all cells; the first cell downloads the positions and the video.
