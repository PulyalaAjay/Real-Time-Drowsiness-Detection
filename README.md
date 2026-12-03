# Real-Time Driver Drowsiness Detection System

A computer-vision project that monitors facial activity through a camera and detects signs associated with driver fatigue. The repository includes a Python desktop application and browser-based demo source files.

## Features

- Face landmark tracking with MediaPipe
- Eye closure monitoring using Eye Aspect Ratio (EAR)
- Yawn detection using Mouth Aspect Ratio (MAR)
- Head-position monitoring
- Visual status indicators and warning messages
- Audio alerts in the Python application

## Tech Stack

- Python
- OpenCV
- MediaPipe
- NumPy
- Pygame
- HTML, CSS, and JavaScript (browser demo)

## Run the Python Application

### Prerequisites

- Python 3.8 or later
- A working webcam

### Setup

```bash
git clone https://github.com/PulyalaAjay/Real-Time-Drowsiness-Detection.git
cd Real-Time-Drowsiness-Detection
pip install -r requirements.txt
python main.py
```

Press `q` to quit the application.

## Run the Browser Demo Locally

The repository also contains `index.html`, `styles.css`, and `app.js` for a browser-based version.

1. Open the project directory in a local development environment.
2. Serve the directory using a local HTTP server (for example, VS Code Live Server).
3. Open the local address in a modern browser and allow camera access.

Camera access generally requires localhost or a secure HTTPS origin. The browser demo source is included in this repository; no third-party demo URL is presented as the project's own deployment.

## Project Structure

```text
index.html             Browser demo entry point
styles.css             Browser demo styling
app.js                 Browser demo logic
main.py                Python application entry point
detector.py            Face and fatigue detection logic
alert.py               Audio alert handling
face_landmarker.task   MediaPipe face landmark model
requirements.txt       Python dependencies
```

## Demo

A verified public deployment URL is not currently listed. Both versions can be run locally using the instructions above.

## Author

**Pulyala Ajay Kumar**

- GitHub: https://github.com/PulyalaAjay
- LinkedIn: https://www.linkedin.com/in/ajay-kumar-pulyala
- Portfolio: https://ajay-kumar-portfolio-phi.vercel.app
