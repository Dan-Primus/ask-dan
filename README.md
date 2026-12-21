# Ask Dan

**Ask Dan** is an open source knowledge ingestion system. It turns source code and documentation into a searchable semantic index that Retrieval-Augmented Generation (RAG) assistants can draw on.

> *"Automating the answers people ask me every day."*

This repository is the front door to the project: overview, architecture and contribution guide. The code lives in two companion repositories.

| Repository | Role | Stack |
|---|---|---|
| [AskDan.Ingestor](https://github.com/Dan-Primus/AskDan.Ingestor) | Reads solutions from disk, splits them into chunks and sends them for embedding | C# / ASP.NET Core (.NET 9), with Node and Python helpers |
| [AskDan.Embedder](https://github.com/Dan-Primus/AskDan.Embedder) | Creates embeddings, stores them in ChromaDB and provides a web UI for browsing them | Python / FastAPI, React / TypeScript |

## How it works

```mermaid
flowchart LR
    cfg["Solution configs<br/>(JSON)"] --> ing
    src["Source code<br/>and documents"] --> ing
    ing["AskDan.Ingestor<br/>localhost:5230"] -- "POST /embed<br/>POST /count_tokens" --> emb
    emb["AskDan.Embedder<br/>localhost:8001"] --> db[("ChromaDB<br/>chroma_store/")]
    ui["Admin UI<br/>localhost:3000"] -- "GET /chunks" --> emb
```

1. **Configure.** Each solution to index has a small JSON file naming it and pointing to its root folder.
2. **Chunk.** The Ingestor scans those folders at startup and then every hour, and splits what it finds into chunks.
3. **Embed.** Each chunk goes to the Embedder, which runs the `all-MiniLM-L6-v2` model locally. Your code is not sent to a hosted AI service.
4. **Store.** The Embedder saves the text, its 384-dimension vector and its metadata in a local ChromaDB collection.
5. **Browse.** The admin UI pages through and searches the stored chunks.

## Project status

Ask Dan is an early-stage work in progress.

| Capability | Status |
|---|---|
| Scheduled ingestion of C# classes | Working (first 800 characters of each `public class`) |
| Local embedding and ChromaDB storage | Working |
| Admin UI for browsing chunks | Working, with [filter limitations](https://github.com/Dan-Primus/AskDan.Embedder#known-limitations) |
| Syntax-aware C# chunking (Roslyn), by class and method | Written, not yet used by the scheduled run |
| TypeScript, Angular and HTML/Razor chunking | Written, not yet used by the scheduled run |
| DOCX and PDF chunking | Written, not yet used by the scheduled run |
| Change tracking by fingerprint | Placeholder: every chunk is sent on every run |
| A separate ChromaDB collection per solution | Setting exists, but everything goes into one `askdan` collection |
| TXT files and SQL Server schema | Planned |
| Semantic search endpoint and chat assistant | Planned |
| Docker setup | Planned |

## Getting started

You need Git, the [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0), Python 3.10 or later, and Node.js.

**1. Clone the two code repositories side by side**

```bash
git clone https://github.com/Dan-Primus/AskDan.Embedder.git
git clone https://github.com/Dan-Primus/AskDan.Ingestor.git
```

**2. Start the Embedder first.** The Ingestor depends on it. Follow the [Embedder quick start](https://github.com/Dan-Primus/AskDan.Embedder#quick-start), then check that it is up:

```bash
curl http://localhost:8001/ping
```

**3. Point the Ingestor at your code and run it.** Follow the [Ingestor quick start](https://github.com/Dan-Primus/AskDan.Ingestor#quick-start). Edit the sample configs before the first run, because ingestion begins as soon as the app starts.

**4. Browse the results.** Start the [admin UI](https://github.com/Dan-Primus/AskDan.Embedder#admin-ui) and open <http://localhost:3000>.

### Default ports

| Service | Address |
|---|---|
| Embedder API | `http://localhost:8001` (interactive docs at `/docs`) |
| Ingestor | `http://localhost:5230` (Swagger at `/swagger`) |
| Admin UI | `http://localhost:3000` |

## In this repository

| File | Purpose |
|---|---|
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to propose changes |
| [ProjectStructure.md](ProjectStructure.md) | A proposed single-repository layout. It does not describe the current code |
| [feature_request.md](feature_request.md) | Feature request template |
| [.github/workflows/ci.yml](.github/workflows/ci.yml) | Build workflow written for that proposed layout. It expects `src/` and `embedder/` folders that are not here yet |

## Security

The services have no authentication and are meant for local development. Indexed source code is stored as readable text in `chroma_store/`, so treat that folder as being as sensitive as the code itself, and keep it out of public repositories.

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md), and open code changes in the repository they belong to.

## License

This repository is released under the [MIT License](LICENSE).
