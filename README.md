# Face detection with Haar cascades

Dhayalaprabu.S   /   212224230065

[Lab report](Experiment_12.pdf)

## Run
Use Python 3.12 with Jupyter, numpy, matplotlib and opencv-python 4.11.0.86. Open [the executed notebook](Face-Detection.ipynb) in this directory and run all cells. Set RUN_WEBCAM to True only on a local computer with a camera. Use an interactive Matplotlib backend for Escape.

## Method and observations
1. Load the three supplied grayscale images and both XML cascades.
2. Draw white 10-pixel boxes on copies. Compare baseline and tuned settings.
3. Crop a face ROI and search the upper face for eyes.
4. Draw labels on video frames and release the capture on exit.

| Input | Baseline faces | Final faces | Eye candidates |
|---|---:|---:|---:|
| Portrait | 1 | 1 | 2 |
| Glasses | 1 | 1 | 2 |
| Group | 25 | 16 | 14 |

The adjusted group pass reduced false detections on clothing. The size bounds are specific to the photo. Three generated video frames each returned one face. Live webcam capture was not hardware-tested.

[Course template and materials](https://github.com/michaelmahesh/Face-Detection-with-Haar-Cascades). Original license retained.
