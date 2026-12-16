# Auris Defence 🛡️
### Voice Authenticity & Acoustic Forensics

An AI-powered desktop application designed to analyze audio recordings and distinguish between potentially AI-generated synthetic voices and biological human voices using acoustic and respiratory characteristics.

## 🚀 Key Features

- Audio file upload and analysis.
- Live microphone voice scanning.
- Voice Activity Detection (VAD).
- LFCC-based acoustic feature extraction.
- Respiratory and pause-pattern analysis.
- ONNX Runtime model inference.
- AI and human probability visualization.
- Local CPU inference.
- Optional Snapdragon NPU acceleration.

## 🛠️ Technology Stack

- Python
- NumPy
- SciPy
- Librosa
- ONNX Runtime
- PySide6
- SoundDevice
- Git LFS

## 📂 Project Structure

```text
AurisDefence/
├── gui.py
├── test_onnx.py
├── AurisDefence_v5.onnx
├── requirements.txt
├── .gitignore
├── .gitattributes
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git lfs install
git clone https://github.com/Deepak2902/Aurisdefence.git
cd Aurisdefence
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the environment (Windows)

```bash
venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the application

```bash
python gui.py
```

## 🔬 Analysis Pipeline

1. Audio input acquisition.
2. Audio decoding and preprocessing.
3. Active speech extraction.
4. LFCC feature extraction.
5. Respiratory and pause feature extraction.
6. ONNX model inference.
7. Probability calculation.
8. Result visualization.

## 🔐 Privacy

Audio processing and model inference are designed to run locally on the user's device without requiring cloud-based audio uploads.

## ⚠️ Disclaimer

The classification represents a model-generated assessment and should not be considered definitive forensic proof of audio authenticity.

## 👨‍💻 Author

**Deepak Kumar**

GitHub: [Deepak2902](https://github.com/Deepak2902)

Project Repository: [AurisDefence](https://github.com/Deepak2902/Aurisdefence)

---

*Built with Python, ONNX Runtime and Acoustic Signal Processing.*
