# Face and Attendance Monitoring

## Overview
This repository implements a simple face-recognition-based attendance monitoring system using OpenCV. It captures training images, trains a face recognizer, and marks attendance when known faces are detected.

## Features
- Face detection with Haar cascades
- Face recognition using OpenCV recognizer (LBPH or similar)
- Image collection, training, and attendance logging

## Prerequisites
- Python 3.8+ installed
- Required Python packages listed in `requirements.txt`

## Installation
1. Create and activate a virtual environment (recommended):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
pip install -r requirements.txt
```

## Quick Usage
- To run the main app that captures images and marks attendance, run:

```powershell
python main.py
```

- Use the provided UI/console prompts to add new students, capture images, train the model, and run attendance detection.

## Training and Data
- Training images are stored in the `TrainingImage/` directory, organized per person (example: `Name_id/`).
- Labels and trainer files are in `TrainingImageLabel/` (e.g., `Trainer.yml`).
- To retrain the model after adding images, run the training script provided in the project (see project scripts or `main.py`).

## Project Structure
- `main.py`: Main entry point for capture, training, and attendance marking.
- `haarcascade_frontalface_default.xml`: Haar cascade used for face detection.
- `TrainingImage/`: Folder with captured face images grouped per student.
- `Attendance/`: Stores attendance logs (CSV or text files depending on implementation).
- `StudentDetails/`: Student information storage (IDs, names, etc.).
- `TrainingImageLabel/`: Labels and trained model files.

## Adding a New Student
1. Use the "Add Student" option in the app (or follow the script prompts) to provide a name and ID.
2. Capture multiple clear face images from different angles.
3. Retrain the model so the recognizer includes the new student.

## Notes and Tips
- Ensure good lighting and a clear background when capturing images for better recognition.
- If recognition quality drops, add more images per student and retrain.
- Keep backups of `TrainingImageLabel/Trainer.yml` and student data.

## Troubleshooting
- If the camera fails to start, verify that no other application is using the camera and that correct device index is set in `main.py`.
- If faces are not detected, confirm that `haarcascade_frontalface_default.xml` is present and the Haar path in `main.py` is correct.

## License & Credits
This project may contain third-party components (OpenCV). Check `requirements.txt` for package details. Modify or add a license file as needed for your use.

## Contact
For questions or further help, update the repo or open an issue in your project tracker.
