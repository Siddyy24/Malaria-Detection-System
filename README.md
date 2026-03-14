# 🔬 Malaria Detection System using Deep Learning

An AI-powered web application that classifies microscopic blood smear images as **Infected** or **Uninfected** using a CNN (MobileNetV2) model and validates results with user-reported symptoms.

---

## 📁 Project Structure

```
malaria-detection/
├── backend/
│   ├── app.py               ← Flask REST API
│   └── scan_history.json    ← Auto-created scan log
├── frontend/
│   ├── index.html           ← Single-page frontend
│   └── static/
│       ├── css/style.css
│       ├── js/app.js
│       └── uploads/         ← Scan thumbnails (auto-created)
├── model/
│   ├── train_model.py       ← Training script (MobileNetV2)
│   └── malaria_model.h5     ← Trained model (add after training)
├── requirements.txt
└── README.md
```

---

## 🚀 Quick Start (Local)

### 1 · Clone & install

```bash
git clone <your-repo>
cd malaria-detection
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 2 · (Optional) Train the model

Download the dataset from Kaggle:  
https://www.kaggle.com/datasets/iarunava/cell-images-for-detecting-malaria

```bash
# Extract to model/data/cell_images/
# Expected layout:
#   model/data/cell_images/
#     Parasitized/   ← ~13,779 images
#     Uninfected/    ← ~13,779 images

cd model
python train_model.py --data_dir ./data/cell_images --epochs 10
# Saves model to model/malaria_model.h5
```

> **No GPU?** The app works in *simulation mode* if no `.h5` file is found — great for demos.

### 3 · Run the Flask server

```bash
cd backend
python app.py
```

Open **http://localhost:5000** in your browser.

---

## 🧠 How It Works

### Image Classification (70% weight)
- **Architecture**: MobileNetV2 (ImageNet pre-trained) + custom classification head
- **Input**: 224×224 RGB blood smear image
- **Output**: Probability of infection (0–1)
- **Dataset**: NIH Malaria Cell Images Dataset — 27,558 labelled cells
- **Typical accuracy**: 95–97% on the validation set

### Symptom Analysis (30% weight)

| Symptom  | Weight |
|----------|--------|
| Fever    | 30%    |
| Chills   | 20%    |
| Headache | 15%    |
| Sweating | 15%    |
| Nausea   | 10%    |
| Fatigue  | 10%    |

### Combined Score & Verdict

```
combined = image_probability × 0.70 + symptom_score × 0.30
```

| Combined Score | Verdict                |
|----------------|------------------------|
| ≥ 0.60         | Malaria Likely Detected |
| 0.40 – 0.59    | Possible — See a doctor |
| < 0.40         | Not Detected           |

---

## 🌐 API Endpoints

| Method | Path            | Description                     |
|--------|-----------------|---------------------------------|
| GET    | `/`             | Serves the frontend             |
| POST   | `/api/predict`  | Run malaria prediction          |
| GET    | `/api/history`  | Retrieve last 50 scan records   |
| GET    | `/api/stats`    | Aggregate statistics            |

### POST `/api/predict` — Request body

```json
{
  "image": "<base64-encoded image, with or without data-URL prefix>",
  "symptoms": ["fever", "chills", "headache"]
}
```

### Response

```json
{
  "scan_id": "a1b2c3d4",
  "timestamp": "2025-01-15T10:30:00",
  "image": {
    "infected_probability": 0.87,
    "uninfected_probability": 0.13,
    "classification": "Infected"
  },
  "symptoms": {
    "submitted": ["fever", "chills"],
    "matched": { "fever": 0.30, "chills": 0.20 },
    "score": 0.50
  },
  "combined_score": 0.759,
  "verdict": "MALARIA_DETECTED",
  "severity": "high",
  "message": "Malaria likely detected – please consult a doctor immediately.",
  "thumbnail": "/static/uploads/a1b2c3d4.jpg"
}
```

---

## ☁ Cloud Deployment

### Render / Railway / Fly.io

```bash
# Add a Procfile
echo "web: python backend/app.py" > Procfile

# Push to GitHub, connect to Render
# Set PORT env var; app.py reads it automatically
```

### Docker

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "backend/app.py"]
```

```bash
docker build -t malaria-detection .
docker run -p 5000:5000 malaria-detection
```

---

## ⚠ Disclaimer

This tool provides a **preliminary assessment only** and is **not a substitute for professional medical advice, diagnosis, or treatment**. Always consult a qualified healthcare provider. Malaria is a medical emergency — if in doubt, seek immediate care.

---

## 📚 References

- NIH Malaria Cell Images Dataset: https://lhncbc.nlm.nih.gov/LHC-research/LHC-projects/image-processing/malaria-datasheet.html
- Kaggle mirror: https://www.kaggle.com/datasets/iarunava/cell-images-for-detecting-malaria
- MobileNetV2 paper: Sandler et al., 2018
- TensorFlow: https://tensorflow.org
