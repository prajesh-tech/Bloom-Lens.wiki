# Roadmap & Scope Boundaries

BloomLens development is split across clear milestone scopes to preserve architectural focus and prevent premature complexity.

---

## V1 Scope (Active)

The primary goal of V1 is reliable historical question paper digestion, cognitive classification, and analytics.

- [x] Multi-format document parser (PDF, DOCX, PaddleOCR fallback)
- [x] Question segmentation, hierarchy, and mark validation
- [x] 5-stage Hybrid Revised Bloom's Taxonomy Classifier (L1–L6) with explainable reasoning
- [x] FAISS CPU vector index for repeated/similar questions
- [x] Single-query aggregated analytics (count & marks-weighted Bloom distributions, trends)
- [x] Human-in-the-loop review interface preserving original AI classifications
- [x] API key authentication and role authorization hooks
- [x] React + TypeScript dashboard with light/dark theme

---

## V2 Scope Boundaries (Future)

The following features are strictly reserved for V2:
- Course Outcomes (CO) mapping, attainment matrices, and NBA/NAAC accreditation scoring
- Student performance predictive analytics
- Automated question paper generation from syllabus banks
