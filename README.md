# ask-dan
A structured ingestion pipeline that builds a semantic knowledge base from code, documentation, and databases for RAG-based assistants.

# Ask Dan

**Ask Dan** is an open source structured knowledge ingestion system that turns source code, documentation, and database metadata into a semantic index for use in Retrieval-Augmented Generation (RAG) applications.

> *“Automating the answers people ask me every day.”*

---

## Features

- Chunk C#/.NET, Angular, DOCX, TXT, PDF, and SQL Server schema
- Embed locally using HuggingFace models (FastAPI server)
- Track changes with fingerprinting (no Git dependency)
- Store semantic vectors in ChromaDB
- Configurable for multiple solutions and environments

---

## Project Structure

- `/src/` - Ingestion pipeline (.NET 8 C#)
- `/embedder/` - Local embedding server (Python + FastAPI)
- `/configs/` - Solution config templates
- `/docs/` - Project documentation
- `/scripts/` - Setup tools, examples
- `/tracker/` - Fingerprint tracking data

---

## Getting Started

See [`docs/setup.md`](docs/setup.md) for full setup instructions, or try the one-line Docker dev start:

```bash
docker-compose up -d
