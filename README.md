# Hand Gesture Controlled Presentation System

A lightweight system to control slideshow presentations using hand gestures captured from a webcam. Designed for hands-free slide navigation and simple presentation controls (next, previous, start/stop, laser pointer) using common hand gestures.

> Note: This README is a draft — replace the placeholders below with details from your `main.py` or confirm and I can commit it for you.

## Features
- Control presentation slides with hand gestures detected via webcam.
- Map gestures to common presentation actions (Next, Previous, Start/Stop, Pointer).
- Works with local presentation files (PowerPoint/PDF/Images) or a separate presentation window.
- Simple, low-dependency Python implementation (see `requirements.txt`).

## Demo / Screenshot
Add a short GIF or screenshots in the `Presentation/` folder and reference them here:

![Demo GIF](Presentation/demo.gif)  <!-- replace with your actual file -->

## Prerequisites
- Python 3.8+
- Webcam (built-in or USB)
- OS: Windows/macOS/Linux (some key-sending libraries behave differently across OSes)

Dependencies are listed in `requirements.txt`. Typical packages used for this type of project:
- opencv-python
- mediapipe
- numpy
- pyautogui

Install dependencies:
```
pip install -r requirements.txt
```

## Quick Start / Usage
1. Clone the repository:
```
git clone https://github.com/SindhuraShankeshi/Hand-Gesture-Controlled-Presentation-System.git
cd Hand-Gesture-Controlled-Presentation-System
```

2. Install dependencies:
```
pip install -r requirements.txt
```

3. Run the application:
```
python main.py
```

Optional command-line flags (update according to your implementation):
- `--camera` Camera index (default 0)
- `--sensitivity` Gesture sensitivity
- `--presentation` Path to presentation file or folder

If your `main.py` directly opens a presentation file or expects specific args, replace the above with exact usage.

## Gesture mappings (example)
Replace these example mappings with the actual gestures implemented in `main.py`.

- Open palm (5 fingers) — Start/Stop presentation
- Swipe right / Open + point right — Next slide
- Swipe left / Open + point left — Previous slide
- Index finger only (point) — Laser pointer / Move cursor
- Fist — Pause or mute

## Presentation files
Put your slides in the `Presentation/` folder or pass the path to `main.py` (if supported). Supported formats: PowerPoint (.pptx), PDF, image sequences — update this section if your implementation supports only a subset.

## Configuration & Tuning
- Camera selection: If you have multiple cameras, add a `--camera` option or change the index in code.
- Gesture sensitivity and detection thresholds: Tune parameters in `main.py` (look for variables like `threshold`, `min_detection_confidence`, `min_tracking_confidence`).
- Key/mouse control: `pyautogui` is often used to send keyboard events — ensure permissions are configured (macOS requires Accessibility permission).

## Troubleshooting
- Camera not detected: Check camera index and permissions.
- Gestures not recognized reliably: Improve lighting, use plain background, or adjust detection thresholds.
- Keyboard commands not working on macOS: Grant Accessibility permissions to the Python interpreter.

## Contributing
Contributions are welcome! Please:
1. Fork the repo
2. Create a branch (feature/your-feature)
3. Open a PR with a clear description of changes

Suggested improvements:
- Add unit tests for gesture detection pipeline
- Add support for remote slide control (e.g., integration with Google Slides)
- Add a GUI for mapping gestures to actions

## License
Add a license file (e.g., MIT) and update this section accordingly.

## Acknowledgements
- MediaPipe / OpenCV for hand detection and tracking
- pyautogui for keyboard/mouse automation

## Contact
If you want me to finalize and commit this README to the repository, tell me and I will push it to `main`. Alternatively, paste the relevant parts of `main.py` (or give me permission to read the file) and I will update this README with exact commands, real gesture mappings, and sample output.
