<pre> ask-dan/
├── .github/
│   └── ISSUE_TEMPLATE/
│       ├── bug_report.md
│       └── feature_request.md
├── configs/
│   └── sample_solution_config.json
├── docs/
│   └── setup.md
│   └── architecture.md
│   └── roadmap.md
├── embedder/
│   └── embed_server.py
│   └── requirements.txt
├── scripts/
│   └── docker-start.sh
│   └── ingest-all.ps1
├── src/
│   └── AskDan.Ingestor/
│       ├── AskDan.Ingestor.csproj
│       ├── Chunker/
│       │   └── CodeChunker.cs
│       │   └── DocChunker.cs
│       ├── Fingerprinter/
│       │   └── FingerprintService.cs
│       ├── SyncEngine/
│       │   └── ChromaSyncService.cs
│       ├── Config/
│       │   └── SolutionConfig.cs
│       ├── Tracker/
│       │   └── TrackerStore.cs
│       ├── Models/
│       │   └── Chunk.cs
│       └── Program.cs
├── .gitignore
├── docker-compose.yml
├── README.md
├── CONTRIBUTING.md
├── LICENSE (MIT or Apache 2.0) </pre>
