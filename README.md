# Curved Lane Detection

## Demo

![Example Output](e.png)

## Curved Lane Detection Using Hough Circle Transform

This project uses OpenCV to detect curved road lanes by fitting circular arcs rather than straight lines. The program captures video frames from a webcam, applies edge detection, and uses the Hough Circle Transform to identify lane curvature. A two-stage detection pipeline first finds circles in the full frame, then refines detection within a region of interest. An alternative line-based detection approach using slope analysis is also included.

## Features

- **Curved Lane Detection:** Detects lanes as circular arcs using the Hough Circle Transform, handling curves that straight-line detectors miss.
- **Two-Stage Detection:** Refines initial circle detections by masking a region of interest and running a second pass.
- **Real-Time Processing:** Processes live webcam feed frame by frame.
- **Line-Based Alternative:** Includes a separate module for detecting lanes via Hough Line Transform with slope grouping.

## Project Structure

- `main.py`: Main script. Captures live video from webcam, runs the two-stage circle detection pipeline, and displays results.
- `test.py`: Test script. Same detection pipeline as `main.py` but uses a static image (`ee.png`) instead of live video.
- `Paralleldetection.py`: Alternative detection module. Contains `linedetect()` for Hough Line detection with slope analysis and `maskout()` for applying a rectangular ROI mask.
- `ee.png`: Sample input image of curved lanes.
- `e.png`: Example output showing detected circular arcs overlaid on the input.

## How It Works

1. **Capture Frame:** Read a frame from the webcam (or load a static image in test mode).
2. **Preprocess:** Convert to grayscale and apply Gaussian blur (15x15 kernel) to reduce noise.
3. **Edge Detection:** Run Canny edge detection on the blurred image.
4. **Stage 1 - Circle Detection:** Detect circles in the full edge map using `cv2.HoughCircles()`.
5. **Stage 2 - ROI Refinement:** Build a rectangular mask around the detected circle, apply it to the edge map, and run circle detection again within the masked region.
6. **Draw Results:** Overlay detected circles, center points, ROI bounds, and an averaged circle on the original frame.
7. **Display:** Show the edge map ("Camera" window) and annotated frame ("Lines" window).

## Usage

### Run Live Detection

```
python main.py
```

Uses your default webcam. Press `i` to exit.

### Run on a Static Image

```
python test.py
```

Processes `ee.png` and displays results. Press `i` to exit.

## Functions

### main.py / test.py

- **Video Capture Loop:** Reads frames, runs the full two-stage detection pipeline, and displays output in two windows.
- **Stage 1:** `cv2.HoughCircles()` on the full Canny edge map (dp=1.5, minDist=999, param1=120, param2=70).
- **Stage 2:** Masks a rectangle within the detected circle bounds (20px inset), runs `cv2.HoughCircles()` again on the masked edges.
- **Averaging:** Draws a final circle using the average radius from both stages.

### Paralleldetection.py

- **`linedetect(frame)`**: Converts frame to grayscale, applies blur and Canny edge detection, detects lines via `cv2.HoughLinesP()`, calculates slopes, and groups lines with similar slopes (within +/-0.2 tolerance). Returns the annotated frame.
- **`maskout(frame, point1, point2, point3, point4)`**: Creates a rectangular polygon mask from four points and applies it to the edge map. Returns the masked image.

## Requirements

- Python 3.x
- OpenCV (`cv2`)
- NumPy

Install dependencies:

```
pip install opencv-python numpy
```

## References

- [Building a Lane Detection System - Analytics Vidhya](https://medium.com/analytics-vidhya/building-a-lane-detection-system-f7a727c6694)
