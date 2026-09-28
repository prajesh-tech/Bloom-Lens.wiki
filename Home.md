# Welcome to the BloomLens Wiki

**BloomLens** is an AI-powered historical question-paper analysis and cognitive level evaluation system designed for higher education institutions.

This wiki serves as the central knowledge base for BloomLens architecture, AI pipeline specifications, API contracts, and developer onboarding workflows.

---

## Quick Navigation

| Section | Description |
|---|---|
| 📐 [System Architecture](System-Architecture) | End-to-end pipeline diagrams, OCR fallback, vector search, and DB models |
| 🧠 [Bloom Taxonomy Engine](Bloom-Taxonomy-Engine) | 5-stage classifier (L1–L6), verb hierarchies, embeddings, and explainable AI |
| 🔌 [API Specification](API-Specification) | REST endpoints, authentication (`X-API-Key`), request/response schemas |
| 💻 [Developer Guide & Setup](Developer-Guide-&-Setup) | Environment prerequisites, virtual environments, migrations, and test commands |
| 🗺️ [Roadmap & Scope Boundaries](Roadmap-&-Scope-Boundaries) | V1 Core deliverables vs V2 Outcomes & Prediction scope boundaries |

---

## Core Vision

Higher education examination assessments are frequently evaluated against accreditation frameworks. BloomLens answers three foundational questions:

1. **What has been asked historically?** (Hierarchical question segmentation & OCR)
2. **How frequently has it been asked?** (FAISS vector similarity & duplicate detection)
3. **At what cognitive level has it been asked?** (Revised Bloom's Taxonomy L1–L6 classification)

---

## Key System Highlights

- **Multi-Format Ingestion**: High-fidelity extraction for PDF (PyMuPDF), DOCX (`python-docx`), and image PDFs (PaddleOCR).
- **Hybrid Classifier**: Combines action verbs, cognitive operations, SentenceTransformers embeddings (`all-MiniLM-L6-v2`), and Google Gemini LLM fallback verification.
- **Fast Single-Query Analytics**: Aggregated metrics for cognitive distribution (count & marks-weighted), topic trends, and historical distributions.
- **Human-in-the-Loop Override**: Edit questions, topics, marks, and taxonomy levels while preserving raw AI predictions for auditability.
