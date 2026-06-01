# DeepScan — Full Stack Setup Guide

## Architecture

```
deepscan/
├── backend/                   ← Flask API (port 8000)
│   ├── app.py                 ← Application factory
│   ├── config.py              ← Environment configs
│   ├── requirements.txt
│   ├── .env.example
│   ├── routes/
│   │   ├── predict.py         ← POST /predict/{image,video,audio}
│   │   └── health.py          ← GET /health, GET /status
│   ├── services/
│   │   ├── model_registry.py  ← Singleton — loads all 3 models once
│   │   ├── predict_service.py ← Orchestrates inference
│   │   ├── file_validator.py  ← MIME + size validation
│   │   └── runners/
│   │       ├── image_runner.py  ← EfficientNet-B4
│   │       ├── video_runner.py  ← ResNeXt101 + MTCNN
│   │       └── audio_runner.py  ← CNN Log-Mel
│   ├── utils/
│   │   ├── file_utils.py      ← Secure temp file I/O
│   │   ├── error_handlers.py  ← Global Flask error handlers
│   │   └── logger.py          ← Rotating file + stdout logger
│   ├── models/
│   │   └── weights/           ← DROP YOUR .pth / .keras FILES HERE
│   ├── uploads/               ← Temp files (auto-deleted after inference)
│   ├── logs/                  ← Rotating log files
│   └── tests/
│       └── test_predict.py
└── frontend/                  ← Your existing React app (unchanged)
    └── src/services/api.js    ← Replace with frontend_api.js
```

---

## 1. Backend Setup

### Prerequisites
- Python 3.10 or 3.11
- pip 23+

### Install

```bash
cd backend
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

> **GPU note:** The requirements install CPU versions of PyTorch.
> For CUDA, replace `torch==2.2.2 torchvision==0.17.2` with the
> appropriate CUDA wheel from https://pytorch.org/get-started/locally/

### Configure

```bash
cp .env.example .env
# Edit .env — set your model paths and SECRET_KEY
```

### Drop in your model weights

```
backend/models/weights/
├── best_image_model.keras        ← EfficientNet-B4 (from Google Drive)
├── best_resnext101_deepfake.pth  ← ResNeXt101 (from Google Drive)
└── best_audio_model.keras        ← CNN-LogMel  (from Google Drive)
```

Set the paths in `.env` (or leave defaults if you use the exact filenames above).

> **No weights yet?** The backend runs in **DEMO mode** — same API contract,
> random model weights. Perfect for testing the full frontend→backend flow.

### Run

```bash
python app.py
# Server starts at http://localhost:8000
```

Production (gunicorn):
```bash
gunicorn app:app --bind 0.0.0.0:8000 --workers 2 --timeout 120
```

---

## 2. Frontend Setup

```bash
cd your-react-app
# Replace src/services/api.js with the provided frontend_api.js
cp ../deepscan/frontend_api.js src/services/api.js

# Set backend URL
echo "REACT_APP_API_BASE_URL=http://localhost:8000" > .env

npm install
npm start
# Opens at http://localhost:3000
```

---

## 3. API Documentation

### `POST /predict/image`

Detects deepfakes in a still image using EfficientNet-B4.

**Request**
```
Content-Type: multipart/form-data
Field: file  (JPG, PNG, WEBP, GIF, BMP — max 500 MB)
```

**Success Response** `200 OK`
```json
{
  "prediction":      "Fake",
  "confidence":      97.30,
  "processing_time": "1.24s",
  "model":           "EfficientNet-B4",
  "raw_score":       0.9730
}
```

**Error Response** `422 Unprocessable`
```json
{
  "detail": "Invalid file type 'audio/mpeg' for image analysis. Accepted formats: JPG, PNG, WEBP, GIF, BMP."
}
```

---

### `POST /predict/video`

Detects deepfakes in a video using ResNeXt101 + MTCNN face extraction.

**Request**
```
Content-Type: multipart/form-data
Field: file  (MP4, AVI, MOV, MKV, WEBM — max 500 MB)
```

**Success Response** `200 OK`
```json
{
  "prediction":      "Fake",
  "confidence":      78.50,
  "processing_time": "4.31s",
  "model":           "ResNeXt101-32x8d",
  "raw_score":       0.7850,
  "frames_analyzed": 14
}
```

**Note:** If no faces are detected, returns `Real` with `confidence: 50.0`
and a `note` field explaining why.

---

### `POST /predict/audio`

Detects synthetic speech using a CNN trained on ASVspoof2019-LA.

**Request**
```
Content-Type: multipart/form-data
Field: file  (MP3, WAV, FLAC, OGG, M4A — max 500 MB)
```

**Success Response** `200 OK`
```json
{
  "prediction":      "Real",
  "confidence":      91.20,
  "processing_time": "0.87s",
  "model":           "CNN-LogMel (ASVspoof)",
  "raw_score":       0.0880
}
```

---

### `GET /health`

Liveness probe.

```json
{ "status": "ok", "service": "DeepScan API" }
```

### `GET /status`

Model load status (powers the "3 Models Active" badge in the Navbar).

```json
{
  "status": "ok",
  "active_count": 3,
  "models": {
    "image": { "loaded": true,  "name": "EfficientNet-B4" },
    "video": { "loaded": true,  "name": "ResNeXt101-32x8d" },
    "audio": { "loaded": true,  "name": "CNN-LogMel (ASVspoof)" }
  }
}
```

---

### All Error Responses

Every error follows `{ "detail": "human-readable message" }` —
consumed by the Axios interceptor in `api.js`:

```js
error.response?.data?.detail
```

| Status | Scenario |
|--------|----------|
| 400 | No `file` field in request |
| 404 | Unknown endpoint |
| 405 | Wrong HTTP method |
| 413 | File exceeds 500 MB |
| 422 | Wrong MIME type for the endpoint |
| 500 | Model inference crashed |

---

## 4. Run Tests

```bash
cd backend
pip install pytest
python -m pytest tests/ -v
```

---

## 5. Model Weight Locations

Download from your Google Drive saves and place here:

| Model | File | Source notebook |
|-------|------|-----------------|
| EfficientNet-B4 | `models/weights/best_image_model.keras` | image_model.py |
| ResNeXt101 | `models/weights/best_resnext101_deepfake.pth` | video_model_.py |
| CNN-LogMel | `models/weights/best_audio_model.keras` | image_model.py (audio) |

All three `.env` keys (`IMAGE_MODEL_PATH`, `VIDEO_MODEL_PATH`, `AUDIO_MODEL_PATH`)
can be absolute paths if your weights live elsewhere.
