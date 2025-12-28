# CV Task 1 – Object Boundary Tracking

## Overview
This project implements a classical computer vision pipeline to detect and track
the boundary of a moving object in video frames.

## Pipeline
1. Grayscale conversion
2. Gaussian blur for noise reduction
3. Canny edge detection
4. Morphological closing for edge stabilization
5. Contour extraction
6. Largest contour selection
7. Bounding box visualization
8. Convex hull for shape smoothing
9. Centroid tracking for motion trajectory

## Input
- Video file (`input.mp4`)
- The same pipeline supports webcam input using `cv2.VideoCapture(0)`

## Output
- Object contour
- Bounding box
- Convex hull
- Centroid trajectory across frames

## Limitations
- Assumes the target object corresponds to the largest contour
- Sensitive to background clutter and lighting conditions

## Future Improvements
- Background subtraction
- Motion-based filtering
- Robust multi-object tracking
