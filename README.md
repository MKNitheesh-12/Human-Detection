# Real-Time Human Detection using YOLOv8 and OpenCV

A Python application that uses a pre-trained **YOLOv8** model to detect humans in real time from a live webcam feed. The script counts the number of people visible in each frame, draws bounding boxes around them, and displays a live counter on screen.

## 🎯 Features

- Real-time object detection using **YOLOv8s** (small variant for a good speed/accuracy balance)
- Filters detections to count and highlight only the **person** class (COCO class ID `0`)
- Draws bounding boxes with confidence scores around each detected human
- Displays a live "Humans detected" counter on the video feed
- Prints detection counts to the console for each frame
- Clean exit via keyboard interrupt (`q` key)

## 🛠️ Tech Stack

- [Python 3.9+](https://www.python.org/)
- [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) — object detection model
- [OpenCV](https://opencv.org/) — video capture and frame rendering

## 📦 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   cd <your-repo>
   ```

2. **Create a virtual environment (recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install ultralytics opencv-python
   ```

   > The YOLOv8 model weights (`yolov8s.pt`) will be downloaded automatically by the `ultralytics` library on first run.

## ▶️ Usage

Run the script (or the notebook cell) with a webcam connected:

```bash
python human_detection.py
```

- The app will open a window titled **"Human Detection"** showing your webcam feed.
- Detected humans will be outlined with blue bounding boxes and a confidence score.
- The total human count is displayed in the top-left corner of the frame.
- Press **`q`** at any time to stop the detection and close the window.

## 🧠 How It Works

1. The pre-trained `yolov8s.pt` model is loaded via the `ultralytics` `YOLO` class.
2. OpenCV captures frames continuously from the default webcam (`cv2.VideoCapture(0)`).
3. Each frame is passed through the YOLO model, returning detected objects with class IDs, confidence scores, and bounding box coordinates.
4. Detections are filtered for `class_id == 0` (the `person` class in the COCO dataset).
5. For every detected human:
   - A bounding box is drawn on the frame
   - A label showing the confidence score is added
6. The total human count is overlaid on the frame and printed to the console.
7. The annotated frame is displayed live until the user presses `q`.

## 📋 Example Output

Console output during a detection session:
```
0: 480x640 1 person, 572.8ms
Speed: 8.0ms preprocess, 572.8ms inference, 8.0ms postprocess per image at shape (1, 3, 480, 640)
Humans detected: 1

0: 480x640 2 persons, 1 chair, 515.0ms
Speed: 9.1ms preprocess, 515.0ms inference, 8.0ms postprocess per image at shape (1, 3, 480, 640)
Humans detected: 2
```

## ⚙️ Configuration

| Parameter | Description | Default |
|---|---|---|
| Model | YOLOv8 weights file | `yolov8s.pt` |
| Camera index | Webcam source for `cv2.VideoCapture()` | `0` |
| Detected class | COCO class filtered for counting | `0` (person) |

To use a lighter/faster model, swap `yolov8s.pt` for `yolov8n.pt` (nano). For higher accuracy at the cost of speed, try `yolov8m.pt` or `yolov8l.pt`.

## 📌 Notes & Limitations

- Performance (~480–600ms per frame in testing) depends heavily on your hardware; a GPU will significantly speed up inference.
- Requires a connected and accessible webcam.
- Only the `person` class is highlighted/counted, though YOLO detects other COCO objects (e.g., chairs, cell phones, kites) in the background.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙌 Acknowledgments

- [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) for the object detection model
- [OpenCV](https://opencv.org/) for real-time video processing
