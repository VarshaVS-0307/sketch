# Pencil Sketch & Cartoon Image Effects

A Jupyter Notebook that applies two non-photorealistic rendering effects to an image using OpenCV, and displays the original, sketch and cartoon side by side.

## Effects

| Effect | OpenCV function | Parameters |
|--------|-----------------|------------|
| Pencil sketch | `cv2.pencilSketch` | `sigma_s=80`, `sigma_r=0.10`, `shade_factor=0.04` |
| Cartoon / stylisation | `cv2.stylization` | `sigma_s=120`, `sigma_r=0.20` |

- `sigma_s` controls smoothing (range 0–200).
- `sigma_r` controls how edges and detail are averaged (range 0–1).
- `shade_factor` controls the darkness of the sketch (range 0–0.1).

## Project Structure

```
.
├── sketchcartoon.ipynb
├── input.jpg            # your own test image
└── README.md
```

## Requirements

- Python 3.8+
- `opencv-python` (the main package, **not** headless, so `cv2.pencilSketch` and `cv2.stylization` are available)
- `matplotlib`
- `jupyter`

```bash
pip install opencv-python matplotlib jupyter
```

## Usage

1. Place an image named `input.jpg` next to the notebook (or change the path in the first cell).
2. Launch Jupyter:
   ```bash
   jupyter notebook sketchcartoon.ipynb
   ```
3. Run all cells. A three-panel figure (Original, Pencil Sketch, Cartoon) is shown.

## Core Code

```python
import cv2
import matplotlib.pyplot as plt

img = cv2.imread("input.jpg")

sketch, _ = cv2.pencilSketch(img, sigma_s=80, sigma_r=0.10, shade_factor=0.04)
cartoon = cv2.stylization(img, sigma_s=120, sigma_r=0.20)
```
