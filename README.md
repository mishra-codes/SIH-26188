# AiroEase — AI-Powered Rapid Identity & Document Screening

**Live:** https://airoease.live/

Smart India Hackathon 2026, problem statement **SIH26188** — AI-Based Fake Identity & Document Screening System.

AiroEase is an AI-assisted passport screening system. It automates the initial verification of low-risk documents and prioritises suspicious documents for human inspection. It is a decision-support layer for officers, not a replacement for immigration officers or specialised passport readers.

> **Status: working PoC, not production / airport-grade.** Face verification, live face matching, RFID/NFC ePassport authentication, ICAO PKD, UV/IR verification, tampering-region localisation and cross-document consistency are future scope, not implemented. The current API returns `face` and `consistency` as `NOT_RUN`.

## What it does

- **Verification API** — `POST /verify` (multipart JPEG/PNG) runs a document through the pipeline and returns a risk score with explainable reasons
- **OCR / MRZ validation** — PaddleOCR text extraction, MRZ extraction, MRZ check-digit validation (document number, date of birth, expiry, composite) and expiry validation
- **Tampering detection (ML)** — forensic feature extraction and a Random Forest tampering model that outputs a tampering probability/signal, not proof of a fake
- **Risk engine** — combines the checks into a single score, 0–100:
  - MRZ failure +35, expiry failure +25, suspicious tampering up to +40
  - **CLEAR** 0–29, **REVIEW** 30–69, **HIGH-RISK** 70–100
- **Officer dashboard** — upload, processing, passenger info, OCR/MRZ/expiry/tampering statuses, risk score and classification, expandable risk factors, verification history

## Architecture

Four layers:

1. **Document Processing** — image preprocessing, PaddleOCR, MRZ extraction and check-digit validation, expiry validation
2. **AI Analysis** — forensic feature extraction, Random Forest tampering analysis
3. **Risk Engine** — signal fusion, weighted scoring, CLEAR / REVIEW / HIGH-RISK with explainable reasons
4. **Officer Dashboard** — verification results, risk score and factors, history; a human officer makes the final decision

Request flow: React frontend → FastAPI router → file validation and temp storage → verification service → OCR + MRZ, expiry validator, ML inference → risk engine → Pydantic response → JSON.

## Stack

- **Frontend:** React 19, Vite 8, JavaScript, React Router, Lucide React
- **Backend:** Python 3.12, FastAPI, Pydantic, Uvicorn
- **OCR:** PaddleOCR 3.7, PaddlePaddle 3.2 (PP-OCRv5 mobile detection/recognition, CPU inference)
- **ML:** scikit-learn Random Forest (200 estimators, 105 features), Pandas, Pillow, Joblib
- **Deployment (proposed):** Vercel for the React frontend, Render for the FastAPI backend + ML/OCR

OCR took ~5.4s in the test environment after optimisation with PaddleOCR mobile models.

## ML evaluation

- **v0.2 (historical, controlled test):** accuracy 80%, precision 100%, recall 75%, F1 85.71%
- **v0.3 experiment (not promoted to the working backend):** on a 105-sample demo set (25 genuine, 80 tampered) it reported accuracy 80.95%, precision 80%, recall 100%, F1 88.89%, but an 80% false-positive rate on a very small test set, so it was not promoted.
- **Limitation:** in real-world testing the forensic model sometimes gave high suspicious scores on apparently genuine passports even when the MRZ passed. Describe it as a PoC forensic anomaly detector, not a production-grade passport authenticity system.

## Run locally

```bash
# Backend
uvicorn backend.app.main:app --reload --port 8000

# Frontend
npm run dev
```

- React: http://localhost:5173
- FastAPI: http://localhost:8000, docs at `/docs`, health at `/health`

## Team

Six-person SIH 2026 team. Ayush Mishra — ML/AI, backend architecture, risk engine and integration. Other members covered OCR and MRZ extraction, backend and database support, the React frontend and officer dashboard, research and documentation, and dataset, testing and deployment support.
