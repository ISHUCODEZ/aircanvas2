# Air Canvas Project Explanation

## Overview

The Air Canvas project is an augmented reality drawing application that uses computer vision and hand tracking to let users draw on a screen with hand gestures, without physical tools. It overlays a virtual canvas on a live camera feed, creating an "air drawing" experience.

## How It Works (Technical Overview)

1. **Core Technology Stack**:
   - **Mediapipe**: Google's library for real-time hand landmark detection. It identifies 21 key points on the hand (e.g., fingertips, joints) from camera input.
   - **OpenCV**: Handles video capture, image processing, and visual effects like blending drawings with the camera feed.
   - **Python**: The main programming language, with libraries like NumPy for calculations and PyAutoGUI for potential automation (though not heavily used here).

2. **Data Flow**:
   - **Input**: Webcam captures live video frames (typically at 30 FPS).
   - **Processing**:
     - The `HandSystem` class initializes a hand landmarker model (downloaded as `hand_landmarker.task`).
     - For each frame, it converts the image to Mediapipe's format, detects hand landmarks, and returns their pixel coordinates.
     - Gesture recognition: Tracks the index finger tip (landmark 8) as the cursor. A "pinch" gesture (thumb and index finger close together) toggles drawing mode.
     - Drawing: When active, it interpolates points to create smooth lines, applies neon glow effects, and blends them onto the canvas.
   - **Output**: Displays the augmented video with drawings, a color palette, and optional HUD (hand skeleton overlay).

3. **Key Classes and Functions**:
   - **`HandSystem`**: Manages hand detection and landmark extraction.
   - **`ArcPalette`**: Renders a circular color selector at the top of the screen.
   - **`main()`**: Orchestrates the loop: capture frame → process hand → update drawing → display.
   - Visual effects use OpenCV's drawing functions (e.g., lines, circles) with blending modes for glow.

4. **Performance**: Runs in real-time on a standard webcam. It's optimized for single-hand use but could be extended.

## Features

- **Gesture-Based Drawing**: Use index finger to move the cursor; pinch to draw lines.
- **Color Selection**: Pinch over a circular palette to choose colors (red, blue, etc.) or clear the canvas.
- **Visual Effects**: Neon glow on strokes, smooth interpolation for fluid lines.
- **Audio Feedback**: Optional beeps (Windows-only) for drawing actions.
- **HUD**: Shows hand landmarks for debugging/visual feedback.

## Stability & Noise Reduction

The current implementation does **not** include advanced filtering for stability and noise reduction. It acknowledges this as a significant limitation: shaky lines often result from hand tremors, lighting noise, camera instability, or sudden movements, leading to jittery drawings.

- **Current State**: The code processes raw landmark coordinates directly, without smoothing. This can make lines appear noisy or unstable, especially in varying conditions.
- **Proposed Enhancement**: The documentation suggests implementing algorithms like Kalman Filter (for predictive smoothing based on dynamics) or One Euro Filter (a fast, responsive filter for interactive systems). This would involve buffering recent positions and applying mathematical smoothing to reduce jitter while preserving responsiveness.
- **Research Angle**: It frames this as a "comparative study of signal smoothing algorithms in real-time skeletal tracking," evaluating metrics like smoothness, latency, and computational cost across filters.

To implement this, you'd need to add filtering logic (e.g., using libraries like `filterpy` for Kalman) in the `HandSystem.process()` method, applying it to landmark coordinates before cursor positioning.
