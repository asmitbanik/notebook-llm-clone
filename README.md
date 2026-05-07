# GreenGlow RAG Chat

A minimalist **document-grounded chat UI** with a green, animated “aurora” look — built on **Next.js (App Router)** and **LangChain**. The `/api/chat` route retrieves relevant chunks from **Qdrant** and generates answers with **Gemini (Google AI Studio)**, returning both the answer and the supporting snippets.

## What it does
- **Chat with your indexed knowledge base**: asks a question → retrieves top chunks → generates an answer **strictly from retrieved context**.
- **Shows sources**: returned chunks are displayed under assistant messages (useful for quick verification).
- **Fast, modern UI**: green accent theme + subtle motion (micro-interactions and ambient glow).

## Tech stack
- **Next.js 16** + **React 19**
- **LangChain**
  - Embeddings: `sentence-transformers/all-MiniLM-L6-v2` via Hugging Face Inference
  - Vector DB: Qdrant
  - LLM: Gemini (Google AI Studio)
- **Framer Motion** for animations

## Requirements
- **Node.js 18+**
- Accounts/keys for:
  - **Google AI Studio (Gemini API key)**
  - **Hugging Face** (Inference API)
  - **Qdrant** (Cloud or self-hosted)

## Environment variables
Create a `.env.local` in the project root:

```env
GOOGLE_API_KEY=...
HUGGINGFACEHUB_API_KEY=...
QDRANT_URL=...
QDRANT_API_KEY=...
```

## Run locally

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

## Notes (important)
- **Indexing route currently returns a debug response**: `src/app/api/upload/route.ts` is a stub (“server is alive”). The UI has an upload panel, but ingestion/indexing is not wired up yet in this repo state.
- **Qdrant collection name**: the chat route uses the collection `notebooklm-rag`. Make sure it exists and contains embeddings compatible with `all-MiniLM-L6-v2`.

## Deploy
Deploy anywhere that can run Next.js (Vercel recommended). Set the same environment variables in your host.

## License
MIT (or replace with your preferred license).
