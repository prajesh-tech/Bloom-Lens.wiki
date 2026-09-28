# API Specification

The BloomLens backend provides RESTful endpoints mounted under the versioned prefix `/api/v1/`.

Interactive Swagger documentation is available at `http://localhost:8000/docs`.

---

## Authentication

When `AUTH_ENABLED=true`, endpoints performing writes, human reviews, or analytics require an API key passed via:
- Header: `X-API-Key: <your_api_key>`
- Or Header: `Authorization: Bearer <your_api_key>`

---

## Key Endpoints Summary

### 1. Health Checks
- `GET /api/v1/health` — Basic liveness probe.
- `GET /api/v1/health/deep` — Deep readiness probe verifying database connectivity and disk write access.

### 2. Question Papers
- `POST /api/v1/papers/upload` — Upload PDF/DOCX paper with multipart metadata (`subject`, `year`, `term`, `exam_type`).
- `GET /api/v1/papers` — List ingested papers with pagination (`page`, `limit`).
- `GET /api/v1/papers/{id}` — Retrieve paper status and summary.
- `DELETE /api/v1/papers/{id}` — Delete paper and associated questions.

### 3. Questions & Review
- `GET /api/v1/questions` — Filter and search extracted questions (`paper`, `bloom_level`, `topic`, `min_marks`, `max_marks`).
- `PATCH /api/v1/questions/{id}/review` — Human override for Bloom level, topic, marks, or question text.

### 4. Analytics
- `GET /api/v1/analytics/overview` — Aggregated counts of papers, total questions, marks, and processing status.
- `GET /api/v1/analytics/bloom` — Question-count and marks-weighted Bloom distributions.
- `GET /api/v1/analytics/trends` — Multi-year cognitive trends across examination terms.
