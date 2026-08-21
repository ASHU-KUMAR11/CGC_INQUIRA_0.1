# CGC Inquira System Architecture

## Overview

CGC Inquira is an AI-powered student information assistant designed to provide
students with accurate, grounded, and source-backed information about CGC.

## High-Level Flow

Student
→ React Frontend
→ FastAPI Backend
→ RAG / AI Pipeline
→ Knowledge Retrieval
→ Qwen
→ Grounding Check
→ Answer + Sources
→ Frontend

## Main Components

### Frontend
Provides the chat interface through which students interact with CGC Inquira.

### Backend
FastAPI handles API requests and coordinates the application.

### AI / RAG
Responsible for query processing, embeddings, retrieval, reranking,
prompt construction, model inference, and grounding.

### Knowledge Base
Contains verified CGC documents and structured knowledge used by the RAG system.

### Qwen
Acts as the language model responsible for generating responses using
the retrieved evidence.

## Basic Runtime Flow

1. Student submits a question.
2. React sends the question to the FastAPI backend.
3. FastAPI passes the question to the AI/RAG pipeline.
4. The RAG pipeline retrieves relevant CGC information.
5. Relevant evidence is provided to Qwen.
6. Qwen generates an answer.
7. The system checks the answer against the retrieved evidence.
8. The answer and sources are returned to the frontend.
9. The student sees the response.
