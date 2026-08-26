# Blind Assistance - YOLOv3 Object Detection

A Python-based blind assistance prototype that uses a webcam and YOLOv3 to detect objects, estimate approximate distance, and provide voice feedback.

## Project Structure

```text
Blind Assistance Yolo/
│
├── detect.py
├── yolov3.cfg
├── yolov3.weights
├── coco.names
├── requirements.txt
└── venv/
```

### Required Files

Make sure these files are in the **same folder**:

- `detect.py` - Main Python program
- `yolov3.cfg` - YOLOv3 configuration
- `yolov3.weights` - YOLOv3 trained weights
- `coco.names` - COCO object class names

## Requirements

- Windows
- Python 3.10 or 3.11 recommended
- VS Code
- Working webcam
- Internet connection for installing Python packages

## 1. Open the Project in VS Code

Open the project folder in VS Code:

```text
File → Open Folder → Blind Assistance Yolo
```

Open:

```text
Terminal → New Terminal
```

## 2. Create a Virtual Environment

Run:

```powershell
python -m venv venv
```

Activate it:

```powershell
venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, run:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Then activate again:

```powershell
venv\Scripts\Activate.ps1
```

You should see `(venv)` at the beginning of the terminal prompt.

## 3. Install Dependencies

Install the required packages:

```powershell
python -m pip install --upgrade pip
python -m pip install opencv-python==4.10.0.84 numpy pyttsx3
```

Or, if `requirements.txt` is already present:

```powershell
pip install -r requirements.txt
```

## 4. Check the YOLO Files

Before running the program, verify that the folder contains:

```text
detect.py
yolov3.cfg
yolov3.weights
coco.names
```

The YOLO weights file is large. Make sure `yolov3.weights` is fully copied into the project folder.

The program loads the YOLO model using these files, so their names and locations must match the code.

## 5. Check Your Webcam

The program uses the default webcam:

```python
cap = cv2.VideoCapture(0)
```

If the camera does not open, try changing `0` to `1`:

```python
cap = cv2.VideoCapture(1)
```

Make sure no other application is exclusively using the webcam.

## 6. Run the Project

With the virtual environment activated, run:

```powershell
python detect.py
```

A camera window named:

```text
Blind Assistance
```

should open.

The system will:

1. Capture video from the webcam.
2. Detect objects using YOLOv3.
3. Draw bounding boxes around detected objects.
4. Estimate an approximate distance.
5. Display the detected object and distance.
6. Provide voice feedback using `pyttsx3`.
7. Give a warning when the estimated distance is below the configured minimum.

## 7. Stop the Camera

Click the camera window and press:

```text
Q
```

You can also use:

```text
ESC
```

If the camera does not close, go back to the VS Code terminal and press:

```text
Ctrl + C
```

## 8. Troubleshooting

### `ModuleNotFoundError: No module named 'cv2'`

Run:

```powershell
python -m pip install opencv-python==4.10.0.84
```

### `ModuleNotFoundError: No module named 'numpy'`

Run:

```powershell
python -m pip install numpy
```

### `ModuleNotFoundError: No module named 'pyttsx3'`

Run:

```powershell
python -m pip install pyttsx3
```

### `cv2.dnn` does not have `readNetFromDarknet`

Check the installed OpenCV version:

```powershell
python -c "import cv2; print(cv2.__version__); print(cv2.__file__)"
```

If necessary, reinstall OpenCV:

```powershell
python -m pip uninstall opencv-python opencv-contrib-python opencv-python-headless -y
python -m pip install opencv-python==4.10.0.84
```

Then verify:

```powershell
python -c "import cv2; print(cv2.__version__); print(hasattr(cv2.dnn, 'readNetFromDarknet'))"
```

The final value should be:

```text
True
```

### `yolov3.weights` cannot be found

Make sure the file is in the same directory as `detect.py`:

```text
Blind Assistance Yolo/
├── detect.py
├── yolov3.cfg
├── yolov3.weights
└── coco.names
```

Do not type Python statements such as:

```python
cap = cv2.VideoCapture(0)
```

directly into the PowerShell terminal. Python code belongs inside `.py` files. The terminal is used to run the program with:

```powershell
python detect.py
```

### Camera does not open

Try:

```python
cap = cv2.VideoCapture(1)
```

instead of:

```python
cap = cv2.VideoCapture(0)
```

Also check Windows camera permissions and close other applications using the webcam.

### Voice output causes the program to become slow

The current implementation uses `pyttsx3` inside the detection loop. Voice playback can block processing when many objects are detected. If the application becomes slow or difficult to close, temporarily comment out the `engine.say()` and `engine.runAndWait()` calls while testing the camera and YOLO detection.

## 9. Important Note About Distance

The distance calculation in the current implementation is an **approximation** based on the detected bounding-box height, focal length, and an assumed object height.

It should not be treated as a precise measurement for every object.

The current configuration includes:

```python
FOCAL_LENGTH = 1000
OBJECT_HEIGHT = 0.5
MIN_DISTANCE = 2
```

These values may need calibration for your camera and intended use.

## 10. Quick Start

After the initial setup, every time you want to run the project:

```powershell
cd "C:\path\to\Blind Assistance Yolo"
venv\Scripts\Activate.ps1
python detect.py
```

Then use:

```text
Q / ESC → Stop camera
Ctrl + C → Force stop from terminal
```

## Project Flow

```text
Webcam
   ↓
OpenCV
   ↓
YOLOv3
   ↓
Object Detection
   ↓
Bounding Box
   ↓
Approximate Distance
   ↓
Voice Feedback / Warning
```

## Disclaimer

This is a prototype computer-vision project. Object detection and distance estimation may be inaccurate under different lighting, camera positions, object sizes, and environmental conditions. It should not be relied upon as a sole safety or navigation system.
