# 🤖 GenAI, Agentic AI & LangGraph + LangChain Projects

<!-- Badges -->
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![LangChain](https://img.shields.io/badge/LangChain-%F0%9F%94%97-0A7CFF)
![LangGraph](https://img.shields.io/badge/LangGraph-Agents-6a5acd)
![License](https://img.shields.io/badge/License-MIT-green)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)

A **curated, hands‑on portfolio** of Generative AI systems: Retrieval‑Augmented Generation (RAG), Agentic AI, and graph‑orchestrated multi‑tool workflows using **LangChain** and **LangGraph**—with integrations for **OpenAI**, **Hugging Face**, **Neo4j**, **FAISS/Chroma**, and deploys on **Docker / HF Spaces / AWS**.

> *Empower intelligence through connected reasoning — where retrieval meets agency.*

---

## 🗂️ Repository Map (High‑Level)

```
.
├── rag/                       # RAG pipelines: classic → hybrid → graph‑aware
│   ├── basic/                 # VectorDB (FAISS/Chroma) + retriever + LLM
│   ├── hybrid/                # BM25 + dense + reranker (cross‑encoder)
│   ├── graph_rag/             # Neo4j + GraphCypherQAChain + LangGraph
│   └── multimodal/            # BLIP‑2 captioning + text retrievers
├── agents/                    # Agentic patterns & tools
│   ├── react/                 # ReAct / function‑calling agents
│   ├── toolformer/            # Tool‑augmented generation examples
│   └── router_rl/             # PPO‑trained router for tool selection
├── langgraph/                 # Graph orchestration examples
│   ├── state_memory/          # Shared state, memory stores
│   ├── branches_routes/       # Conditional control‑flow & error edges
│   └── crews/                 # CrewAI‑style multi‑agent workflows
├── openai/                    # GPT, Embeddings, Whisper, structured outputs
├── huggingface/               # Transformers, rerankers, local LLM inference
├── bedrock/                   # AWS Bedrock (Claude / Titan) recipes
├── apps/                      # Minimal runnable UIs (Streamlit)
│   ├── healthcare_rag/        # PubMed‑like QA demo
│   ├── finance_qa/            # 10‑K/earnings QA with reranking
│   ├── kg_rag/                # GraphRAG demo app
│   └── multimodal_rag/        # Image+text retrieval demo
├── deploy/                    # Docker, HF Spaces, AWS templates
│   ├── docker/                # docker-compose, multi‑service stacks
│   ├── hf_spaces/             # Space app scaffolds
│   └── aws/                   # IaC hints / sample configs
├── data/                      # Tiny samples & schema examples
└── docs/                      # Diagrams, READMEs, how‑tos
```

> **Tip:** Each folder contains a local README with setup + run instructions.

---

## 🌟 What You’ll Learn

1. **RAG end‑to‑end:** retrieval, reranking, chunking, eval (RAGAS).
2. **Agentic orchestration:** tool use, plans/reflect loops, error edges.
3. **Graph‑aware reasoning:** Neo4j + GraphCypherQAChain + hybrid search.
4. **Multimodality:** BLIP‑2 captions → text retrieval → answer synthesis.
5. **Deployment paths:** Docker, Hugging Face Spaces, and AWS Bedrock.

---

## 🧩 Project Gallery

| Project | Stack | Highlights |
|---|---|---|
| **Healthcare RAG Assistant** (`apps/healthcare_rag`) | Chroma + MiniLM + GPT | PubMed‑style retrieval, section‑aware chunking, citation answers |
| **Financial QA Bot** (`apps/finance_qa`) | FAISS + Cross‑Encoder | BM25+dense hybrid, reranked snippets, numeric grounding |
| **Agentic Router (RL)** (`agents/router_rl`) | LangGraph + SB3 PPO | Trains a router to pick tools/RAG vs KG vs both |
| **GraphRAG System** (`apps/kg_rag`) | Neo4j + LangGraph | Neighborhood expand → summarization → cite source subgraphs |
| **Multimodal RAG** (`apps/multimodal_rag`) | BLIP‑2 + Chroma | Image caption → query expand → retrieve → synthesize |

> Looking for a minimal start? Try `rag/basic` then graduate to `rag/graph_rag`.

---

## 🚀 Quickstart

### 1) Environment
```bash
python -m venv .venv && source .venv/bin/activate
pip install -U pip
pip install -r requirements.txt
```

### 2) Secrets
Create **`.env`** at repo root:
```ini
OPENAI_API_KEY=...
HF_TOKEN=...
NEO4J_URI=bolt://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=...
```

### 3) Run a demo (example: basic RAG)
```bash
cd rag/basic
python app.py  # or: streamlit run App.py
```

### 4) Docker (optional)
```bash
cd deploy/docker
docker compose up --build
# services: vector DB, api, ui
```

---

## 🧠 Concepts at a Glance

- **Chunking & Indexing:** recursive splitter, overlap strategy, metadata lenses.  
- **Retrievers:** dense (MiniLM), sparse (BM25), **hybrid** orchestration.  
- **Reranking:** cross‑encoder (e.g., `cross-encoder/ms-marco-MiniLM-L-6-v2`).  
- **Knowledge Graphs:** schema design, relation hops, subgraph summarization.  
- **Agents:** ReAct, function‑calling tools, evaluators, RL‑based routers.  
- **Evaluation:** RAGAS (faithfulness, answer relevancy, context precision), latency/throughput.  
- **Safety:** prompt‑level guardrails, toxicity filters, PII hints.  

See `docs/` for deeper notes and diagrams.

---

## 📊 Evaluation Recipes

```bash
# Example: evaluate a RAG pipeline
python -m eval.ragas_run   --dataset samples/rag_eval.jsonl   --pipeline rag/basic/config.yaml   --metrics faithfulness answer_relevancy context_precision
```

- Track experiments with **MLflow** or **Weights & Biases** (optional hooks included).
- Include **unit tests** for chunking, retrieval recall@k, and citation formatting.

---

## 🧱 Tech Stack

| Layer | Technologies |
|---|---|
| Language | Python 3.10+ |
| Core | LangChain, LangGraph |
| Models | OpenAI GPT, HF Transformers (MiniLM, BLIP‑2), rerankers |
| Vector DB | FAISS, Chroma |
| Graph | Neo4j, GraphCypherQAChain |
| UI | Streamlit, Gradio, FastAPI |
| Deploy | Docker, HF Spaces, AWS (Bedrock) |
| Metrics | RAGAS, MLflow/W&B |

---

## 📦 Minimal `requirements.txt` (excerpt)

```txt
langchain>=0.3
langgraph>=0.2
openai>=1.0
sentence-transformers>=3.0
faiss-cpu>=1.8
chromadb>=0.5
neo4j>=5.22
python-dotenv>=1.0
streamlit>=1.36
gradio>=4.0
transformers>=4.44
accelerate>=0.33
torch>=2.2
ragas>=0.1.14
uvicorn>=0.30
fastapi>=0.112
```

> Exact versions may vary across subprojects; see each subfolder’s README for pinned sets.

---

## 🗺️ Roadmap

- [ ] Add **multi‑tenant** memory stores for agents  
- [ ] Expand **KG schemas** + auto‑ingestion pipelines  
- [ ] Add **benchmark harness** for retrieval recall@k + latency  
- [ ] Optional **Bedrock** deploy for closed‑network settings  
- [ ] **Cookbook** notebooks for “pattern → runnable demo”

---

## 🤝 Contributing

1. Fork → create feature branch → open PR.  
2. Include a short demo (gif/video or Streamlit share link).  
3. Add tests where possible. We love small, focused PRs!

---

## 🧾 References

- Krish Naik — foundational ML/DL concepts: https://github.com/krishnaik06
- Diogo Alves de Resende — applied RAG & generative AI workflows: https://thedatahero.com/rag_generative_ai/

---

## 🪪 License

MIT — see `LICENSE`.

---



**Pankaj Somkuwar** — https://linkedin.com/in/pankajsomkuwar  
GitHub: https://github.com/Pankaj-Leo
