# 🖱️ Virtual Mouse using OpenCV & MediaPipe

This project implements a **virtual mouse** that can control your computer cursor using **hand gestures**.  
Built with **OpenCV** and **Google’s MediaPipe**, it uses real-time hand tracking to perform mouse actions such as movement, clicking, and scrolling.

---

## ✨ Features
- 🎥 Real-time hand tracking using webcam
- 🖐️ Control mouse cursor with finger movement
- 👆 Perform left/right click gestures
- 📜 Scroll using hand gestures
- 🚀 Lightweight and works without special hardware

---

## 🛠️ Tech Stack
- [Python 3](https://www.python.org/)
- [OpenCV](https://opencv.org/) - for image processing
- [MediaPipe](https://developers.google.com/mediapipe) - for hand tracking
- [PyAutoGUI](https://pyautogui.readthedocs.io/) - for controlling mouse

---

## 📂 Project Structure
Virtual-Mouse/
│-- virtual_mouse.py # Main program
│-- requirements.txt # Dependencies
│-- README.md # Documentation


---

## ⚙️ Installation & Setup

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/Virtual-mouse.git
   cd Virtual-mouse

2. Create a virtual environment (optional but recommended):

python -m venv venv
source venv/bin/activate   # On Linux/Mac
venv\Scripts\activate      # On Windows


3. Install dependencies:

pip install -r requirements.txt


4. Run the program:

python virtual_mouse.py

🎮 Usage

Move cursor → Move your index finger in front of the camera

Left click → Touch index finger and thumb together

Right click → Touch middle finger and thumb together

Scroll → Move hand up or down with fingers extended

🙌 Acknowledgements

OpenCV

MediaPipe

PyAutoGUI

📜 License

This project is licensed under the MIT License - feel free to use and modify it.