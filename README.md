### Hi, I'm Ghazal Safarali 👋

**AI & Machine Learning Engineer** based in Tehran, focused on building production-ready **Hybrid RAG & Tool-Calling AI Agents**, **Persian Document Intelligence Pipelines**, and **Computer Vision** solutions in Python.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ghazal%20Safarali-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ghazal-safarali-ai/)
[![Email](https://img.shields.io/badge/Email-ghzlsfrly%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:ghzlsfrly@gmail.com)

---

### Core Stack

- **AI / ML & Agents:** Python, Scikit-learn, LLMs, Hybrid RAG (BM25 + Vector RRF), Tool-Calling Agents, Prompt Engineering
- **NLP & Document Intelligence:** Persian NLP, Tesseract OCR (`fas+eng`), PyMuPDF, Entity Resolution
- **Backend & Storage:** FastAPI, SQL (SQLite), REST APIs, Pytest
- **Computer Vision:** OpenCV, Image Segmentation, Contour & Morphological Processing
- **DevOps & Quality:** Docker, GitHub Actions CI, Modular Architecture

---

### Featured Projects

1. **[Persian Hybrid RAG & Tool-Calling AI Agent](https://github.com/Ghazalban001/persian-rag-agent)** *(Flagship)*
   - Hybrid RAG (**Okapi BM25** + **Scikit-learn TF-IDF/SVD** + **Reciprocal Rank Fusion**) combined with an in-memory SQLite **Entity-Resolution Knowledge Graph** and a **Tool-Calling AI Agent** (`OpenAI`-compatible + grounded offline mode).
   - Includes a **FastAPI** service with an interactive RTL Persian Web UI, Docker support, CI, `16` passing `pytest` tests, and a 12-query retrieval benchmark (`100% Hit@3`, `0.9167 MRR`).

2. **[Persian Document Intelligence Pipeline](https://github.com/Ghazalban001/persian-document-intelligence)** *(Flagship)*
   - End-to-end pipeline ingesting heterogeneous Persian corporate disclosures (`TXT`, `DOCX`, `HTML/XLS`, native & scanned `PDF`) with RTL reading-order reconstruction and Tesseract OCR (`fas+eng`) fallback.
   - Extracts entities, dates, financial amounts, and governance relationships into raw JSON provenance + an idempotent, de-duplicated SQLite database (`34` passing `pytest` tests, CI, Docker).

3. **[Shape Normalizer](https://github.com/Ghazalban001/Shape-Normalizer)**
   - Interactive Python/OpenCV tool converting hand-drawn shapes into clean geometric primitives in real time using contour approximation and morphological operations.

4. **[Children Bounding-Box Detection](https://github.com/Ghazalban001/bounding-box)**
   - Classical computer vision pipeline (Gaussian blur, adaptive thresholding, morphological closing, Canny edges, contour filtering) for subject localization without deep learning.
