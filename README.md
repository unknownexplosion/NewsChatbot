# News RAG with Gemini + Chroma

A RAG (Retrieval-Augmented Generation) system that scrapes business news and answers questions using Google Gemini and ChromaDB.

## Features

- **Automated News Ingestion**: Scrapes from multiple business news sources
- **Vector Search**: Uses Gemini embeddings and ChromaDB for semantic search
- **Chat Interface**: Web-based Q&A with source citations
- **API Endpoints**: RESTful API for integration

## Quick Start

```bash
# Setup
git clone <repo>
cd news_rag_gemini
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Configure
cp .env.example .env
# Edit .env with your Google API key

# Run
python -m app.ingest.run  # Initial data load
uvicorn app.main:app --host 0.0.0.0 --port 8001
```

Open http://localhost:8001

## Configuration

Required in `.env`:
- `GOOGLE_API_KEY`: Google AI Studio API key

## API Endpoints

- `GET /` - Web interface
- `GET /api/health` - Health check
- `POST /api/chat` - Ask questions
- `POST /api/ingest` - Refresh news data

## News Sources

- LiveMint (Business & Markets)
- Financial Express (Economy & Markets)  
- Business Standard
- The Hindu BusinessLine
- Reuters Business

## Architecture

```
News Sources → Scraper → Text Chunking → Gemini Embeddings → ChromaDB
                                                                    ↓
User Question → Gemini Embeddings → Vector Search → Context → Gemini LLM → Answer
```

## Cron Setup (Optional)

```bash
# Add to crontab for hourly updates
0 * * * * cd /path/to/news_rag_gemini && /path/to/.venv/bin/python -m app.ingest.run
```

## Troubleshooting

- **API Quota Exceeded**: Wait for quota reset or upgrade Google AI plan
- **Port in Use**: Change port or kill existing process: `lsof -ti:8001 | xargs kill -9`
- **No Results**: Run ingestion first: `python -m app.ingest.run`