# HastaAI 🤟
### A Two-Way Sign Communication Prototype
HastaAI is a Python-based dual sign communication prototype designed to explore communication between sign gestures and written text.
## 🌟 Features

### 1. Sign-to-Text Recognition
- Uses a webcam to capture hand gestures.
- Uses MediaPipe to detect hand landmarks.
- Uses a machine learning model to recognise alphabet gestures.
- Supports six trained dynamic gestures:
  - HELLO
  - HELP
  - I_LOVE_YOU
  - PLEASE
  - SORRY
  - THANK_YOU
- Builds sentences using recognised gestures.

### 2. Text-to-Sign Support
- Allows users to type text.
- Displays the text as individual letters for fingerspelling.
- Provides access to the official Indian Sign Language dictionary.
- Uses fingerspelling as a fallback rather than claiming full sign-language translation.

## 💡 Project Novelty

HastaAI explores two-way communication:
1. Sign gestures can be converted into text.
2. Typed text can be represented through fingerspelling, with links to verified ISL learning resources.
The aim is to make basic communication more accessible through an interactive prototype.

## 🛠️ Technologies Used
- Python
- OpenCV
- MediaPipe
- NumPy
- Pandas
- Scikit-learn
- Joblib
- Streamlit

## 🚀 Installatio
Clone or download the project.
Open the project folder in VS Code.
Create and activate a virtual environment:
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
