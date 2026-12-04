# SIH-26188 — Document Verification Pipeline

Smart India Hackathon project: a backend verification pipeline for
checking document authenticity, built around OCR, ML tampering detection,
and a risk score.

## What it does

- **Verification API** — backend API that runs a document through the
  verification pipeline and returns a result with a risk score
- **OCR / MRZ validation** — extracts and validates text and the
  machine-readable zone (MRZ) from documents
- **Tampering detection (ML)** — forensic feature extraction and a
  trained tampering model, with regional features, evaluated on a
  synthetic dataset
- **Risk score** — combines the checks above into a single score

## Status

Hackathon prototype. The ML artifacts are generated locally and are
not committed — see `.gitignore`.

## Stack

Python, with an ML verification pipeline and a backend API.
