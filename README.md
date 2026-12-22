# Carfeine — Driver Drowsiness Risk Detection

A mobile app that uses a YOLOv8 object detection model to monitor a driver's
eyes and mouth through the camera, calculates a drowsiness risk score (0–100),
and alerts the driver at four risk levels.

## How it works
1. The front camera feeds the driver's face, frame by frame, into a YOLOv8 model
   that runs on the phone and detects eye and mouth states in real time.
2. A scoring system adds or subtracts points based on those detections over time.
3. The score maps to one of four risk levels, each with its own alert.

## Risk levels
| Score | Level | Behavior |
|---|---|---|
| 0–29 | Normal | No interruption |
| 30–49 | Caution | Warning message shown on screen |
| 50–69 | Warning | Alert sound starts; asks the driver to be careful |
| 70–100 | Alarm | Alert sound plus a voice warning (text-to-speech) telling the driver to stop in a safe place and rest |

## Scoring rules
| Signal | Condition | Points |
|---|---|---|
| Eyes closed | Closed for ≥ 1.3 s | +10 |
| Eyes closed (long) | Closed for ≥ 2 s | +10 more (+20 in total) |
| Frequent blinking | ≥ 8 blinks within 30 s (15 s cooldown) | +5 |
| Yawn | Yawning state held ≥ 2.5 s, then the mouth closes | +10 |
| Repeated yawn | Another yawn within 5 min | +15 |
| Head tilt | Head pitch beyond 20° for ≥ 0.6 s (4 s cooldown) | +15 |
| Eyes not visible | Both eyes not detected for ≥ 1.5 s (5 s cooldown) | +10 |
| Eyes not visible (critical) | Not detected for ≥ 4 s | Score set to 100 immediately |
| Combined signals | 2 different signal types within 6 s | +10 |
| Combined signals | 3 or more types within 6 s | +20 |
| Recovery | Every 8 s | −1 |

Normal blinks shorter than 1.3 s do not add points, and the score is clamped
between 0 and 100. The YOLO model detects only eye and mouth states; the head-tilt
check was added separately by the app team. All thresholds are constants in the
`RiskScoreManager` class of the Flutter app, so they are easy to tune.

### Design notes
- The eye-closure threshold was raised from 1.0 s to 1.3 s after testing showed
  that normal blinks, especially when tired, can approach 1 s (fewer false positives).
- A yawn must last at least 2.5 s so that talking or laughing is not counted.
- The lost-face rule was added after feedback from the course instructor. Losing
  the face for 4 s forces the highest level at once, because a slowly decaying
  score could be too late in an emergency (e.g., phone dropped, driver slumped).

## Model
- **Classes:** `eye_opened`, `eye_closed`, `yawning`, `not yawn`
- **Dataset:** 1,759 annotated source images (Roboflow), including night-time images;
  the training set was augmented to 3,678 images, with 358 validation and 175 test images
- **Training:** YOLOv8n on Google Colab (`epochs=100`, `imgsz=640`, early stopped at epoch 97; best at epoch 77)
- **Result:** 95.9% mAP@50 on the validation set
- **Notebook:** `model/drowsiness_training.ipynb`
- **Weights:** Download `best.tflite` from [Releases (v1.0.0)](https://github.com/Salllll2548/Carfeine_DriverDrowsinessRiskDetection/releases/tag/v1.0.0)

## Mobile app (Flutter)
Carfeine is an Android app built with Flutter that warns drivers of drowsiness.
It watches the driver through the front camera and uses AI to detect signs of
drowsiness in real time.

- The model is exported as `best.tflite` and bundled with the app.
- While driving, the `ultralytics_yolo` plugin passes each camera frame to the
  model on the device. The model returns what it sees and how confident it is.
- The detections feed the scoring system above, which sets the risk level and
  triggers the alerts.

- **Features:** Login (Firebase), live monitoring with risk score and alerts, trip statistics (stored in Firebase).

- **Privacy:** All camera processing runs on-device; no video or images are recorded or sent to any server. Firebase is used solely for user authentication (login) and trip statistics.

## Try the app
Android only (not available on iOS).

- Download the APK: [Latest release](https://github.com/Salllll2548/Carfeine_DriverDrowsinessRiskDetection/releases/latest)
- Installation and user guide (PDF): [User guide](docs/user_guide.pdf)

## Team and roles
| Member | Responsibilities |
|---|---|
| **Kunyaruch Panpin** | Screen-rotation bug fix; UI design (Figma); slides and pitch |
| **Nuttida Kanjanalikhit** | Login screen; Firebase; UI design (Figma); slides and pitch |
| **Nadnaree Meaytom** | AI model (annotation, training, evaluation, night-time retraining); co-designed the scoring rules and risk-level thresholds with the team; README |
| **Thanapa Piyayodilokchai** | UI design (Figma); slides and pitch |
| **Wanwisa Mankhong** | Code integration; all feature screens except login; alert function; statistics function; head-tilt detection; running, testing and debugging |

## Tech stack
Roboflow, Google Colab, YOLOv8, TensorFlow Lite, Flutter (`ultralytics_yolo` plugin), Firebase, Figma

## Limitations
- Android only (no iOS version)

## Future work
- Automatic Bluetooth pairing when the driver enters the car
- Automatic start of monitoring with a single tap
- Play alerts through the car's speakers