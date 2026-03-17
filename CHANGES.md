# Changes Made to Air Canvas Project

## Overview

This document outlines the changes made to fix compatibility issues with the latest version of Mediapipe and provides a comprehensive guide on how the Air Canvas application works, including its features and usage.

## Changes Made

### 1. Mediapipe API Update

- **Issue**: The original code used Mediapipe's deprecated `solutions` API, which was removed in Mediapipe 0.10+.
- **Solution**: Updated the code to use the new `tasks` API.
- **Specific Changes**:
  - Added imports: `from mediapipe.tasks import python` and `from mediapipe.tasks.python import vision`
  - Downloaded the hand landmarker model file (`hand_landmarker.task`) from Google's storage.
  - Modified `HandSystem.__init__()` to use `vision.HandLandmarker` with proper options including `running_mode=vision.RunningMode.IMAGE`.
  - Updated `HandSystem.process()` to create a `mp.Image` object and use the `detect()` method instead of the old `process()`.

### 2. Dependencies

- Ensured Mediapipe 0.10.32 is installed (latest version).
- The model file `hand_landmarker.task` is required and has been downloaded to the project directory.

## How the Application Works

### Core Technology

- **Hand Tracking**: Uses Google's Mediapipe for real-time hand landmark detection.
- **Computer Vision**: OpenCV for video capture and image processing.
- **Drawing Engine**: Custom implementation for smooth drawing and visual effects.

### Key Components

#### HandSystem Class

- Initializes the hand landmarker with the downloaded model.
- Processes each camera frame to detect hand landmarks.
- Converts normalized landmark coordinates to pixel coordinates.
- Returns a list of 21 hand landmark points (fingertips, joints, etc.).

#### Drawing System

- Tracks cursor position using the index finger tip (landmark 8).
- Detects pinch gesture between thumb (landmark 4) and index finger.
- Draws smooth lines when pinch is active.
- Applies neon glow effects to strokes.

#### Color Palette (ArcPalette Class)

- Displays a circular color selection interface at the top of the screen.
- Colors include: Red, Green, Blue, Yellow, Purple, Orange, Pink, Cyan, White, and Clear.
- Hover detection over color arcs.
- Pinch gesture to select colors.

#### Canvas Management

- Maintains a drawing canvas overlay.
- Supports clearing the entire canvas.
- Real-time blending of drawing with camera feed.

### Features in Detail

#### Real-time Hand Tracking

- Detects hand presence and landmarks at ~30 FPS.
- Robust tracking with configurable confidence thresholds.
- Works with single hand (can be extended for multiple hands).

#### Gesture Recognition

- **Cursor Control**: Index finger tip controls drawing cursor.
- **Drawing Activation**: Pinch between thumb and index finger toggles drawing mode.
- **Color Selection**: Pinch while hovering over color palette selects color.
- **Canvas Clear**: Select the CLEAR option to reset the canvas.

#### Visual Effects

- **Neon Glow**: Strokes have a glowing effect using OpenCV blending.
- **Smooth Drawing**: Interpolates between points for fluid lines.
- **HUD Overlay**: Sci-fi styled hand skeleton visualization.
- **Pinch Indicator**: Visual bar showing pinch distance and activation status.

#### Audio Feedback (Optional)

- Plays sound effects when drawing (Windows only, using winsound).
- Beeps for drawing activation/deactivation.

#### Performance Optimizations

- Processes frames at camera resolution.
- Efficient landmark extraction and coordinate conversion.
- Background processing for smooth real-time operation.

#### Finger Controls and Gestures

The application uses specific hand landmarks for different functions:

- **Index Finger (Landmark 8)**: Primary cursor control. Move this finger to position the drawing cursor on screen.
- **Thumb (Landmark 4)**: Used in combination with index finger for pinch gestures.
- **Other Fingers**: Not directly used for controls, but their positions help with overall hand tracking stability.

**Drawing Process**:

1. Position your hand in front of the camera with palm facing the lens.
2. Use your index finger as the "pen" - its tip controls where you draw.
3. To start drawing: Bring your thumb and index finger close together (pinch gesture) - this activates the drawing mode.
4. Move your index finger to draw lines while maintaining the pinch.
5. To stop drawing: Release the pinch (move thumb and index finger apart).
6. For color selection: Move the cursor (index finger) over the color palette arc at the top, then pinch to select.
7. To clear the canvas: Select the "CLEAR" option in the palette using the same pinch method.

**Tips for Better Control**:

- Keep your hand steady and well-lit for accurate tracking.
- Use smooth, deliberate movements.
- The pinch threshold is configurable (default: 60 pixels distance).

#### Stability & Noise Reduction

**Current Limitation**: Like many air-canvas projects, this application can produce "shaky" or jittery lines due to:

- Natural hand tremors
- Lighting variations affecting landmark detection
- Camera noise or low frame rates
- Sudden movements causing tracking instability

**Proposed Solution - Advanced Filtering**:

To address this, we recommend implementing signal smoothing algorithms such as:

- **Kalman Filter**: Estimates the true position by modeling the system's dynamics and measurement noise.
- **One Euro Filter**: A simple, fast filter specifically designed for interactive systems, effective at reducing jitter while preserving responsiveness.

**Implementation Approach**:

1. Apply filtering to the index finger landmark coordinates before using them for cursor positioning.
2. Use a buffer of recent positions to smooth transitions.
3. Tune filter parameters for optimal balance between smoothness and responsiveness.

**Research Angle**: "A comparative study of signal smoothing algorithms in real-time skeletal tracking."

- Compare Kalman Filter, One Euro Filter, and exponential smoothing.
- Evaluate metrics: line smoothness, latency, computational cost.
- Test with various hand movement patterns and lighting conditions.

This feature would significantly improve drawing quality and user experience, making the canvas more professional and usable.

### Usage Instructions

1. **Setup**:
   - Ensure webcam is connected.
   - Install dependencies: `pip install opencv-python mediapipe numpy pyautogui playsound`
   - The model file `hand_landmarker.task` should be in the project directory.

2. **Running the Application**:
   - Execute `python canvas.py` (or `python3 canvas.py` on some systems).
   - The application will open a window showing camera feed with overlay.

3. **Controls**:
   - **Hand Gesture**: Show your hand to the camera.
   - **Cursor Movement**: Move index finger to position cursor.
   - **Drawing**: Pinch thumb and index finger to start/stop drawing.
   - **Color Selection**: Move cursor over the top arc, pinch to select color.
   - **Clear Canvas**: Select the CLEAR option in the palette.
   - **Exit**: Press 'Q' key.

### Technical Architecture

```text
Camera Feed → Hand Detection → Landmark Extraction → Gesture Recognition → Drawing Engine → Display Output
```

- **Input**: Raw camera frames.
- **Processing**: Hand landmark detection and gesture analysis.
- **Output**: Augmented reality drawing overlay on live video.

### Configuration Options

- Screen resolution (configurable in Config class).
- Detection confidence thresholds.
- Color palette customization.
- Audio feedback toggle.

### Future Enhancements

- Multi-hand support.
- Shape recognition and drawing tools.
- Save/load drawings.
- Pressure sensitivity simulation.
- Cross-platform audio support.

## Author

Sameena Parvin
Artificial Intelligence & Machine Learning Student

## License

This project is open-source and available for educational and personal use.
