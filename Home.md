# 🧠 Overview

This application captures live video from the webcam, detects hand landmarks using **MediaPipe**, and adjusts system volume based on the distance between the thumb and index finger. The volume changes are visualized in real time using **OpenCV** graphics.

---

# 🛠️ Detailed Description of `volume_control.py`

## 1. 📦 Imports and Initial Setup

```python
import cv2
import mediapipe as mp
import math
import numpy as np
from ctypes import cast, POINTER
from comtypes import CLSCTX_ALL
from pycaw.pycaw import AudioUtilities, IAudioEndpointVolume
````

> * `cv2`: OpenCV for image capture and visualization
> * `mediapipe`: For real-time hand landmark detection
> * `math`: For Euclidean distance calculation
> * `numpy`: For linear interpolation
> * `ctypes`, `comtypes`: To access Windows COM interfaces
> * `pycaw`: Windows audio control library (required for volume manipulation)

---

## 2. 🧱 Class Definition: `VolumeGestureController`

All logic is encapsulated in a class `VolumeGestureController` for better modularity and maintainability.

### Constructor `__init__()`

```python
def __init__(self, cam_width=640, cam_height=480)
```

Initializes:

* Webcam resolution
* MediaPipe hand model
* Windows system volume interface

---

## 3. 🎛️ Volume Control Setup

```python
def _initialize_volume_interface(self)
```

* Uses **Pycaw** and **Windows COM** to access audio endpoint
* Gets minimum and maximum volume levels with:

```python
vol_range = self.volume.GetVolumeRange()
self.minVol = vol_range[0]
self.maxVol = vol_range[1]
```

---

## 4. 📷 Webcam Setup

```python
self.cam = cv2.VideoCapture(0)
self.cam.set(3, 640)
self.cam.set(4, 480)
```

Initializes webcam and sets frame size to 640×480 pixels.

---

## 5. ✋ Hand Detection

```python
self.hands = mp.solutions.hands.Hands(
    model_complexity=0,
    min_detection_confidence=0.5,
    min_tracking_confidence=0.5
)
```

Configures MediaPipe hand detection with lightweight settings.

---

## 6. 🎯 Landmark Extraction

```python
def _get_landmark_positions(self, hand_landmarks, image)
```

Converts normalized landmark coordinates to pixel values and returns a list of `(id, x, y)` tuples.

> Landmark IDs of interest:
>
> * `4`: Thumb tip
> * `8`: Index finger tip

---

## 7. 🖌️ Hand Drawing

```python
def _draw_hand_landmarks(self, image, hand_landmarks)
```

Draws the detected hand and connections using MediaPipe’s drawing utilities.

---

## 8. 🔁 Main Loop

```python
def run(self)
```

The core loop of the program:

* Captures webcam frame
* Converts BGR → RGB → BGR (for MediaPipe)
* Detects hand and processes landmarks
* Calculates the distance between thumb and index finger
* Converts that distance into a volume level using:

```python
vol = np.interp(length, [50, 220], [self.minVol, self.maxVol])
```

* Sets system volume:

```python
self.volume.SetMasterVolumeLevel(vol, None)
```

* Draws circles on fingers, connecting line, volume bar, and percentage label

---

## 9. 📊 Visual Feedback

```python
cv2.rectangle(image, (50, 150), (85, 400), (255, 0, 0), 3)
cv2.rectangle(image, (50, int(vol_bar)), (85, 400), (255, 0, 0), cv2.FILLED)
cv2.putText(image, f'{int(vol_per)} %', (40, 450), ...)
```

A vertical bar and percentage are displayed to indicate current system volume in real time.

---

## 10. 🧹 Exit and Cleanup

```python
if cv2.waitKey(1) & 0xFF == ord('q'):
    break
self.cam.release()
cv2.destroyAllWindows()
```

Allows clean exit when user presses `'q'`.

---

# ✅ Summary

| Feature               | Description                                |
| --------------------- | ------------------------------------------ |
| Real-time detection   | Uses webcam + MediaPipe                    |
| System volume control | Pycaw maps finger distance to volume level |
| Modular structure     | Organized with clean OOP design            |
| Easy to extend        | Can add more gestures or features          |
| Visual feedback       | Real-time drawing with OpenCV              |

---

# 👨‍💻 Author

**Fawole Oludotun**

**Chibhememe Elisha**

