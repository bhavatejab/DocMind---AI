# DocMind AI

RAG-based document Q&A: upload PDFs, ask questions, get answers with sources cited from your documents.

## Live demo

https://doc-mind-ai-lime.vercel.app

## Tech stack

- Backend: Python, FastAPI, FAISS, Sentence Transformers, Gemini API
- Frontend: React, Tailwind CSS
- Deployment: Railway (backend), Vercel (frontend)

## Features

- PDF upload and chunking
- Semantic search over document embeddings (FAISS)
- Source-cited answers so you can verify every response
- Chat-style UI

## Running locally

Backend: cd backend, create a virtualenv, pip install -r requirements.txt, set GEMINI_API_KEY in .env, run uvicorn main:app --reload

Frontend: cd frontend, npm install, npm run dev

## Author

Bhavateja Balagam — github.com/bhavatejab
