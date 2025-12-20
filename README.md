# Intelligent Document Q&A System

**NLP-powered document question-answering with layout-aware parsing and GPT-5-mini**

A production-grade system for uploading documents (PDF, images, DOCX) and asking natural-language questions to receive AI-generated answers with precise citations.

**Course:** COMP 4750 — Natural Language Processing (Final Year)  

---

## Project Structure

```
may-project/
├── backend/                       # FastAPI backend (Python)
│   ├── models/                    # Pydantic data models
│   ├── routes/                    # API endpoints
│   ├── services/                  # Business logic (parsing, embedding, etc.)
│   ├── utils/                     # Config & logging
│   ├── index.py                   # FastAPI app entry point
│   └── requirements.txt           # Python dependencies
├── frontend/                      # Next.js frontend (TypeScript + React)
│   ├── src/
│   │   ├── app/                   # Next.js 14 pages
│   │   ├── components/            # React components
│   │   └── utils/                 # Frontend utilities
│   ├── public/                    # Static assets
│   ├── package.json               # Node.js dependencies
│   └── tsconfig.json              # TypeScript config
├── docs/                          # Documentation
│   ├── phase1-prd.md              # Comprehensive PRD
│   ├── SETUP.md                   # Detailed setup guide
│   └── TESTING.md                 # Testing procedures
├── project-proposal.md            # Final project proposal
├── env.example                    # Environment variables template
├── .gitignore                     # Git ignore rules
└── README.md                      # This file
```

---

### Technical Highlights
- **Layout metadata preservation**: Bounding boxes, page numbers, block types (paragraph/table/heading)
- **Intelligent chunking**: Up to 512 tokens per chunk with table isolation and section awareness
- **Pure NLP retrieval**: Dense embeddings → YAKE keywords → Score Fusion → Neural Reranking
- **Query understanding**: Dependency parsing and multi-hop detection with spaCy
- **Confidence validation**: ROUGE-L scoring with extractive QA fallback
- **Real-time processing**: Document → Parse → Chunk → Embed → Index in vector store
- **Modern UI**: Clean Next.js + Tailwind CSS interface with confidence indicators
- **API-first design**: FastAPI with auto-generated OpenAPI docs
- **Session-based operation**: No document history or persistence (fresh state on each restart)
- **Educational focus**: Pure NLP components, no external databases required

---

## Quick Start

### Prerequisites
- **Node.js** 18+ and **Python** 3.10+
- API keys from:
  - OpenAI (GPT-5-mini + embeddings)
  - Upstash Vector
  - Unstructured.io

### Installation

```bash
# 1. Clone and navigate to project
cd document-qa-system-main

# 2. Install Python dependencies (backend)
cd backend
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt

# 3. Download spaCy model
python -m spacy download en_core_web_sm

# 4. Configure environment variables
cd ..
cp env.example .env
# Edit .env with your actual API keys

# 5. Install Node.js dependencies (frontend)
cd frontend
npm install
cd ..

# 6. Run backend (in one terminal)
cd backend
source venv/bin/activate
uvicorn index:app --reload --port 8000

# 7. Run frontend (in another terminal)
cd frontend
npm run dev
```

**Frontend:** http://localhost:3000  
**Backend API Docs:** http://localhost:8000/api/docs

⚠️ **IMPORTANT**: This system does **NOT preserve document history**. All uploaded documents and indexes are **automatically cleared** when the backend restarts. You must re-upload documents after each restart. This is intentional to maintain clean state and avoid stale data.

📖 **Detailed setup guide:** See `docs/SETUP.md`

---

## Architecture

```
┌─────────────────────┐
│  Next.js Frontend   │  ← User uploads docs, asks questions
│  (TypeScript + TW)  │
└──────────┬──────────┘
           │ HTTP/JSON
┌──────────▼──────────┐
│   FastAPI Backend   │  ← Orchestrates NLP pipeline
│   (Python 3.11)     │
└──────────┬──────────┘
           │
    ┌──────┴──────┬───────────────┬────────────┐
    │             │               │            │
┌───▼────┐  ┌────▼─────┐  ┌──────▼─────┐  ┌──▼──────┐
│Unstruct│  │  OpenAI  │  │  Upstash   │  │ Logging │
│ured.io │  │Embeddings│  │   Vector   │  │ & Conf  │
│        │  │  + GPT-5-mini │  │     DB     │  │         │
└────────┘  └──────────┘  └────────────┘  └─────────┘
```

### Data Flow
1. **Upload**: User drops PDF → FastAPI receives file
2. **Parse**: Unstructured.io extracts text + layout (bboxes, pages, types)
3. **Chunk**: Smart chunking preserves sections, max 512 tokens
4. **Embed**: OpenAI generates 1536-dim vectors per chunk
5. **Index**: Upstash Vector stores embeddings + metadata
6. **Query**: User asks question → embed query → cosine search → top-5 chunks
7. **Generate**: GPT-5-mini composes answer citing `[chunk_X]` IDs
8. **Display**: UI shows answer with expandable citations

---


## Documentation

- **`docs/NO_HISTORY_DESIGN.md`**: ⚠️ **READ FIRST** - Why documents don't persist (intentional design)
- **`docs/SETUP.md`**: Detailed setup guide for all phases
- **`docs/phase1-prd.md`**: Comprehensive PRD with architecture, API specs, testing
- **`project-proposal.md`**: Academic project proposal

---

## License

Academic project for COMP 4750. All rights reserved.

---

## Academic Project

- **Course**: COMP 4750 - Natural Language Processing
- **Semester**: Fall 2025

