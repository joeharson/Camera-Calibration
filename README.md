# Camera Calibration

A Python-based camera calibration tool using OpenCV and chessboard pattern detection.

## Project Structure

- **calibration.py** - Main calibration script for processing camera images
- **calibration copy.py** - Backup calibration script
- **getImages.py** - Utility script for capturing/retrieving calibration images
- **images/** - Directory containing calibration images

## Requirements

- Python 3.x
- OpenCV (cv2)
- NumPy

## Usage

### Step 1: Capture Calibration Images
Run the image capture script to collect calibration images from your camera:
```bash
python getImages.py
```
**Instructions:**
- Press `s` to save an image
- Press `Esc` to exit the camera feed
- Ensure the chessboard pattern is visible in each captured image
- Capture multiple images (at least 10-15) from different angles for better calibration

### Step 2: Run Camera Calibration
Once you have captured images, run the calibration script to compute camera parameters:
```bash
python calibration.py
```
The script will:
- Detect chessboard corners in all captured images
- Compute the camera matrix and distortion coefficients
- Save calibration results for later use

## Features

- Automatic chessboard corner detection
- Camera matrix and distortion coefficient computation
- Supports customizable chessboard dimensions
- Saves calibration results for later use

## Notes

The calibration process uses a 7x4 chessboard pattern with 35mm square spacing for accurate camera parameter estimation.
