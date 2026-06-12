# PDF Agreement Analysis & RAG System

## Overview

This project implements a Retrieval-Augmented Generation (RAG) pipeline for analyzing PDF agreements and contracts using Large Language Models.

The system allows users to upload PDF documents, create embeddings, store vectors, retrieve relevant information, and ask questions about agreements.

## Features

- PDF document ingestion
- Text extraction and preprocessing
- Document chunking
- Embedding generation
- FAISS vector database storage
- Semantic search
- RAG-based question answering
- AI-powered agreement analysis

## Tech Stack

- Python
- LangChain
- FAISS
- PyPDF
- Vector Embeddings
- LLM APIs

## Project Structure

```
.
├── Data_Insertion_and_RAG(1).ipynb
└── README.md
```

## Installation

Install dependencies:

```bash
pip install langchain
pip install langchain-community
pip install langchain-openai
pip install pypdf
pip install faiss-cpu
pip install python-dotenv
```

## API Key Security

No API keys or secrets are included in this repository.

Use environment variables:

```python
import os

os.environ["API_KEY"] = "YOUR_SECRET_KEY"
```

Do not:
- Upload .env files
- Hardcode keys in notebooks
- Commit credentials to GitHub

## Workflow

```
PDF Upload
     |
     ↓
Document Loading
     |
     ↓
Text Splitting
     |
     ↓
Embedding Creation
     |
     ↓
Vector Database
     |
     ↓
Retriever
     |
     ↓
LLM Response
```

## Example Questions

- What are the termination conditions?
- Summarize the agreement
- What are the payment obligations?
- Find important clauses

## Future Improvements

- Qdrant vector database integration
- Multi-document RAG
- Web application using Streamlit
- LangSmith monitoring
- AI agents for document analysis

## License

Educational project.
