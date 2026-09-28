# System Architecture

BloomLens is built as a modular system separating document processing, AI taxonomy classification, vector search, and presentation layers.

```mermaid
graph TD
    A[Question Paper PDF/DOCX] --> B[Document Parsing & OCR]
    B --> C[Question Segmentation Engine]
    C --> D[Marks & Hierarchy Extractor]
    D --> E[Hybrid Bloom Classifier L1-L6]
    E --> F[FAISS Vector Similarity Index]
    E --> G[SQLAlchemy 2.0 Async Storage]
    F --> G
    G --> H[FastAPI REST APIs]
    H --> I[React + Vite Frontend Dashboard]
```

---

## 1. Document Extraction Pipeline
- **Digital PDFs**: PyMuPDF (`fitz`) parses structured layout text.
- **DOCX Documents**: `python-docx` parses headings, tables, and paragraph blocks.
- **Scanned Image PDFs**: PaddleOCR activates fallback optical character recognition.

---

## 2. Segmentation & Hierarchy
The segmentation engine recognizes:
- Top-level main questions (`Q1`, `1.`, `Question 1`)
- Nested sub-questions (`1.(a)`, `1(b)(i)`)
- Marks allocated per question (`[5 marks]`, `(10)`, `[16]`)
- Optional grouping constraints (`Answer any 4 questions out of 5`)

---

## 3. Database Layer
The persistence layer utilizes **SQLAlchemy 2.0 Async** with **Alembic** migrations:
- `question_papers`: Stores paper metadata (subject, year, term, total marks, processing status).
- `questions`: Stores question text, marks, hierarchical parent IDs, unit/topic, and review status.
- `bloom_levels`: Pre-seeded taxonomy reference definitions (L1 Remember to L6 Create).
- `bloom_classifications`: Stores predicted level, confidence scores, detected action verbs, and explainability breakdown.
- `human_reviews`: Audit log capturing user overrides of AI predictions.
