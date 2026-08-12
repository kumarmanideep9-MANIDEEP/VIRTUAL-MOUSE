# VIRTUAL-MOUSE

# 🖱️ Virtual Mouse Using Hand Gesture Recognition

A computer vision-based **Virtual Mouse** that allows users to control their computer using **hand gestures** instead of a physical mouse. The project uses a webcam to detect hand movements and translates specific gestures into mouse actions such as moving the cursor, clicking, and scrolling.

## 🚀 Features

* 🖱️ Control the mouse cursor using hand movements
* 👆 Perform left-click using hand gestures
* ✌️ Perform right-click using hand gestures
* 🤏 Perform additional mouse actions using finger gestures
* 🔄 Scroll through pages using hand movements
* 📷 Real-time hand detection through a webcam
* ⚡ Smooth and responsive cursor control
* 🖥️ Works without requiring a physical mouse

## 🛠️ Technologies Used

* **Python**
* **OpenCV** – Image processing and webcam access
* **MediaPipe** – Hand landmark detection
* **PyAutoGUI** – Controlling the mouse and performing system actions

## 📂 Project Structure

```text
Virtual-Mouse/
│
├── virtual_mouse.py
├── README.md
└── requirements.txt
```

> The filenames may be different depending on your project structure.

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/virtual-mouse.git
cd virtual-mouse
```

### 2. Install the required libraries

```bash
pip install opencv-python mediapipe pyautogui
```

Or, if a `requirements.txt` file is included:

```bash
pip install -r requirements.txt
```

## ▶️ How to Run

Run the main Python file:

```bash
python virtual_mouse.py
```

Allow the application to access your webcam.

Once the program starts, position your hand in front of the camera and use the supported gestures to control the mouse.

## ✋ Gesture Controls

| Gesture                  | Action                  |
| ------------------------ | ----------------------- |
| ☝️ Index finger movement | Move cursor             |
| 🤏 Thumb + index finger  | Left click              |
| ✌️ Two-finger gesture    | Right click             |
| 🖐️ Hand movement        | Scroll / navigation     |
| ✊ Specific gesture       | Additional mouse action |

> Gesture mappings may vary depending on the implementation of the project.

## 🔄 How It Works

The system follows these basic steps:

1. The webcam captures live video.
2. OpenCV processes the video frames.
3. MediaPipe detects the hand and identifies finger landmarks.
4. The program analyzes the positions of the fingers.
5. Recognized gestures are mapped to mouse operations.
6. PyAutoGUI performs the corresponding action on the computer.

```text
Webcam
   ↓
OpenCV
   ↓
MediaPipe Hand Detection
   ↓
Gesture Recognition
   ↓
Mouse Action
   ↓
Computer
```

## 💡 Applications

* Touchless computer interaction
* Accessibility solutions
* Human-computer interaction projects
* Computer vision demonstrations
* Educational and academic projects
* Contactless control systems

## 🔮 Future Improvements

* Add more customizable gestures
* Improve cursor stabilization and accuracy
* Add gesture-based volume control
* Add keyboard control using hand gestures
* Support multiple hands
* Improve performance in different lighting conditions
* Create a graphical user interface for gesture customization

## ⚠️ Limitations

* Requires a working webcam
* Performance can depend on lighting conditions
* Hand detection may become less accurate when the hand is partially hidden
* Continuous camera processing may require additional CPU resources

## 👨‍💻 Author

**Manideep Kumar Tamadapally**

This project was developed as a practical implementation of **Computer Vision, Hand Gesture Recognition, and Human-Computer Interaction using Python**.

## 📄 License

This project is available for educational and personal use. You may modify and improve the project according to your requirements.
