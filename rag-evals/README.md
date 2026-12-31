# RAG Evals

This project indexes WebVTT transcripts with LangChain, Chroma, and OpenAI embeddings.

## Setup

From this directory, install the project dependencies and create a local environment:

```powershell
uv sync
```

Create a `.env` file containing your OpenAI API key:

```dotenv
OPENAI_API_KEY=your-key-here
```

Place transcript `.vtt` files in a `data/` directory, then run:

```powershell
uv run python src\retriever.py
```

The local Chroma database is stored in `chroma_store/`. API keys, transcript data,
and generated databases are intentionally not tracked by Git.
