# 📚 RAG Pipeline — Retrieval-Augmented Generation

> A complete RAG system built from scratch — from raw PDF to an interactive, document-grounded Q&A console.

[![Python](https://img.shields.io/badge/Python-3.11.3-3776AB?logo=python&logoColor=white)](https://python.org)
[![LangChain](https://img.shields.io/badge/Framework-LangChain-1C3B5A)](https://github.com/langchain-ai/langchain)
[![FAISS](https://img.shields.io/badge/Vector%20Store-FAISS-00599C)](https://github.com/facebookresearch/faiss)
[![Groq](https://img.shields.io/badge/LLM-Groq%20%2F%20llama--3.3--70b-F55036)](https://groq.com)
[![HuggingFace](https://img.shields.io/badge/Embeddings-HuggingFace-FFD21E?logo=huggingface)](https://huggingface.co)

---

## What it does

RAG (Retrieval-Augmented Generation) solves one of the core problems with LLMs: **they can't answer questions about your documents.**

This pipeline takes a PDF, processes it into a searchable vector database, and connects it to an LLM — so the model answers questions based on actual document content, with source references, instead of hallucinating.

**Use case:** A German pharmaceutical package insert (Paracetamol 500mg) is used as the document corpus. The system answers medical questions grounded in the actual leaflet text, with page-level source attribution.

```
❓ Frage: Wie viel Paracetamol darf ich maximal pro Tag nehmen?

🤖 Antwort: Die maximale Tagesgesamtdosis von Paracetamol beträgt
   60 mg/kg Körpergewicht.

📚 Quellen: Seite(n) 1
```

---

## Why RAG — and not fine-tuning?

| | Fine-tuning | RAG |
|---|---|---|
| Updates knowledge | Requires retraining | Just update the documents |
| Source transparency | ❌ Black box | ✅ Returns source chunks |
| Cost | High (GPU training) | Low (inference only) |
| Hallucination risk | High | Significantly reduced |
| Best for | Style/behaviour | Domain knowledge Q&A |

---

## How RAG Works

The pipeline runs in two stages:

### Stage 1 — Ingestion (build the knowledge base)

```
📄 PDF
  │
  ▼
Load Document (PyPDFLoader)
  │
  ▼
Chunk Text (RecursiveCharacterTextSplitter)
  │   chunk_size=500, chunk_overlap=50
  ▼
Create Embeddings (HuggingFace: all-mpnet-base-v2)
  │
  ▼
Store in Vector Database (FAISS index)
```

### Stage 2 — Inference (answer a question)

```
👤 User Query
  │
  ▼
Embed Query (same embedding model)
  │
  ▼
Similarity Search → retrieve top-k relevant chunks
  │
  ▼
Augment prompt: Query + Retrieved Context
  │
  ▼
LLM Generation (Groq / llama-3.3-70b)
  │
  ▼
✨ Answer + Source References
```

---

## Workshop Structure

This repo follows a **7-exercise progression** — each step builds on the previous one:

| Exercise | Topic | Key Concept |
|---|---|---|
| 1 | LLM Setup | Connect to Groq API, instantiate Llama |
| 2 | PDF Loading | PyPDFLoader, document metadata |
| 3 | Text Chunking | RecursiveCharacterTextSplitter, overlap |
| 4 | Embeddings & Vector Store | HuggingFace embeddings → FAISS index |
| 5 | Retrieval | Similarity search, top-k retriever |
| 6 | RAG Chain | Connect retriever + LLM via LangChain |
| 7 | Interactive Console | Custom terminal Q&A interface (rag_chat.py) |

Two notebooks are provided:
- **RAG-Pipeline-Llama.ipynb** — complete walkthrough with explanations and working code
- **RAG_Exercise_Notebook.ipynb** — hands-on exercises with empty functions to implement yourself

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | [LangChain](https://github.com/langchain-ai/langchain) |
| Vector Store | [FAISS](https://github.com/facebookresearch/faiss) |
| Embeddings | HuggingFace · sentence-transformers/all-mpnet-base-v2 |
| LLM | Groq API · llama-3.3-70b-versatile |
| Document Loading | PyPDFLoader |
| Interface | Custom Python terminal console |
| Language | Python 3.11.3 |

---

## Real-World Applications

RAG is one of the most widely deployed AI patterns in production. Understanding it opens doors across industries:

**Healthcare** — medical literature search, drug interaction checking, clinical decision support

**Legal** — case law research, contract analysis, regulatory compliance Q&A

**Enterprise** — internal knowledge management, onboarding assistants, compliance Q&A

**Finance** — financial report analysis, investment research, risk assessment

**Customer Support** — knowledge base chatbots, technical support assistants

**Education** — personalized tutoring, interactive course assistants, research discovery

---

## Prerequisites

You need a free **Groq API Key** → [Get one here](https://console.groq.com/playground)

Create a `.env` file in the project root:

```env
GROQ_API_KEY="your_api_key_here"
```

---

## Installation

**macOS / Linux**

```bash
pyenv local 3.11.3
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

**Windows (PowerShell)**

```powershell
pyenv local 3.11.3
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

**Windows (Git Bash)**

```bash
pyenv local 3.11.3
python -m venv .venv
source .venv/Scripts/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

---

## Usage

**Work through the exercises in the notebook:**

```bash
jupyter notebook RAG_Exercise_Notebook.ipynb
```

**Or run the interactive terminal console directly:**

```bash
python rag_chat.py
```

---

## Further Reading

- Lewis et al. (2020) — [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) · *NeurIPS 2020*
- Gao et al. (2023) — [RAG for Large Language Models: A Survey](https://arxiv.org/abs/2312.10997)
- [RAG from scratch — beginner tutorial](https://learnbybuilding.ai/tutorial/rag-from-scratch/)

---

## Project Background

Built as part of the **AIPM Bootcamp** (neuefische, Cohort 1 · 2025/26).

This workshop covered the full RAG stack from first principles — no shortcuts. Starting from raw PDF loading, through chunking strategy, embedding models, and vector stores, to a complete LangChain Q&A pipeline with a custom terminal interface. The pharmaceutical domain (German package insert) was chosen to test retrieval precision on structured, domain-specific text.

---

## Author

**Sebastian** · AIPM Bootcamp · neuefische 2025/26
[GitHub](https://github.com/SebastiansJourney) · [LinkedIn](YOUR_LINKEDIN_URL_HERE)
