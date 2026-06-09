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

1. Place calibration images (with chessboard pattern) in the `images/` directory
2. Run the calibration script:
   ```bash
   python calibration.py
   ```
3. The script will detect chessboard corners and compute camera calibration parameters

## Features

- Automatic chessboard corner detection
- Camera matrix and distortion coefficient computation
- Supports customizable chessboard dimensions
- Saves calibration results for later use

## Notes

The calibration process uses a 7x4 chessboard pattern with 35mm square spacing for accurate camera parameter estimation.
