# Air Canvas with Kalman Filter: Enhanced Stability & Full Project Explanation

## Overview
The Air Canvas project is an augmented reality drawing application that uses computer vision and hand tracking to let users draw on a screen with hand gestures, without physical tools. It overlays a virtual canvas on a live camera feed, creating an "air drawing" experience. This document explains the full project and highlights the improvements in `canvas_with_filter.py`, which incorporates Kalman Filter for noise reduction.

## Full Project Explanation

### Core Technology Stack
- **Mediapipe**: Google's library for real-time hand landmark detection. It identifies 21 key points on the hand (e.g., fingertips, joints) from camera input.
- **OpenCV**: Handles video capture, image processing, and visual effects like blending drawings with the camera feed.
- **Python**: The main programming language, with libraries like NumPy for calculations and PyAutoGUI for potential automation (though not heavily used here).

### Data Flow
1. **Input**: Webcam captures live video frames (typically at 30 FPS).
2. **Processing**:
   - The `HandSystem` class initializes a hand landmarker model (downloaded as `hand_landmarker.task`).
   - For each frame, it converts the image to Mediapipe's format, detects hand landmarks, and returns their pixel coordinates.
   - Gesture recognition: Tracks the index finger tip (landmark 8) as the cursor. A "pinch" gesture (thumb and index finger close together) toggles drawing mode.
   - Drawing: When active, it interpolates points to create smooth lines, applies neon glow effects, and blends them onto the canvas.
3. **Output**: Displays the augmented video with drawings, a color palette, and optional HUD (hand skeleton overlay).

### Key Classes and Functions
- **`HandSystem`**: Manages hand detection and landmark extraction.
- **`ArcPalette`**: Renders a circular color selector at the top of the screen.
- **`main()`**: Orchestrates the loop: capture frame → process hand → update drawing → display.
- Visual effects use OpenCV's drawing functions (e.g., lines, circles) with blending modes for glow.

### Features
- **Gesture-Based Drawing**: Use index finger to move the cursor; pinch to draw lines.
- **Color Selection**: Pinch over a circular palette to choose colors (red, blue, etc.) or clear the canvas.
- **Visual Effects**: Neon glow on strokes, smooth interpolation for fluid lines.
- **Audio Feedback**: Optional beeps (Windows-only) for drawing actions.
- **HUD**: Shows hand landmarks for debugging/visual feedback.

### Performance
Runs in real-time on a standard webcam. It's optimized for single-hand use but could be extended.

## Betterments in `canvas_with_filter.py`

### Overview of Improvements
The original `canvas.py` uses basic exponential smoothing for cursor movement, which reduces some jitter but doesn't account for process dynamics or measurement noise. `canvas_with_filter.py` introduces a Kalman Filter, a more advanced algorithm that models the system's state (position and velocity) to provide superior noise reduction while maintaining responsiveness.

### Specific Enhancements

#### 1. Kalman Filter Implementation
- **Algorithm**: A 2D Kalman Filter tracks position (x, y) and velocity (vx, vy) as state variables.
- **Process Model**: Assumes constant velocity motion with Gaussian process noise.
- **Measurement Model**: Updates with noisy position measurements from Mediapipe.
- **Benefits**:
  - **Predictive Smoothing**: Uses velocity estimates to anticipate movements, reducing lag compared to simple averaging.
  - **Adaptive Noise Handling**: Automatically adjusts to varying noise levels (e.g., lighting changes, hand tremors).
  - **Optimal Estimation**: Minimizes mean squared error for position estimates.

#### 2. Integration in Hand Tracking
- Applied specifically to the index finger tip (landmark 8), the primary cursor control point.
- Filter runs in real-time: Predict step per frame, update step when new measurements arrive.
- Maintains all other functionality (gesture recognition, drawing, etc.) unchanged.

#### 3. Performance Improvements
- **Reduced Jitter**: Eliminates shaky lines caused by hand tremors, camera noise, or unstable lighting.
- **Maintained Responsiveness**: Low latency due to efficient matrix operations in NumPy.
- **Configurable Parameters**: `process_variance` and `measurement_variance` can be tuned for different environments.

#### 4. Research Suitability
- **Quantitative Analysis**: Enables measurement of metrics like Root Mean Square Error (RMSE), smoothness index, and latency.
- **Comparative Studies**: Can be benchmarked against other filters (e.g., One Euro Filter) or no filtering.
- **Real-Time Constraints**: Demonstrates algorithmic feasibility for interactive skeletal tracking.

### Technical Details of Kalman Filter
- **State Vector**: `[x, y, vx, vy]` (position and velocity in 2D).
- **State Transition**: Constant velocity model with time step dt=1 (per frame).
- **Measurement**: `[x_meas, y_meas]` from landmark detection.
- **Tuning**:
  - `process_variance`: Controls trust in motion model (lower = smoother, higher = more responsive).
  - `measurement_variance`: Controls trust in measurements (higher = more smoothing).

### Usage and Comparison
- **Original (`canvas.py`)**: Basic exponential smoothing; shows raw noise effects.
- **Filtered (`canvas_with_filter.py`)**: Kalman-smoothed; demonstrates reduced noise.
- Run both side-by-side to observe differences in line stability.

### Limitations and Future Work
- Kalman assumes linear motion; may not handle abrupt changes perfectly.
- Could be extended to full hand pose filtering or multi-hand scenarios.
- Potential integration with machine learning for adaptive parameter tuning.

## Author
Sameena Parvin
Artificial Intelligence & Machine Learning Student

## License
This project is open-source and available for educational and personal use.