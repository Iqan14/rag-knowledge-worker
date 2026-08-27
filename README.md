# RAG Knowledge Worker

An AI-powered expert knowledge assistant for Insurellm, an Insurance Tech company. Built using advanced RAG (Retrieval Augmented Generation) techniques with LLM-based chunking, semantic embeddings, query rewriting, and reranking.

## What It Does

- Loads and processes company documents from a knowledge base
- Uses GPT-4.1-nano to intelligently chunk documents with headlines and summaries
- Stores chunks as vectors in ChromaDB using OpenAI's text-embedding-3-large
- Rewrites user queries for better retrieval
- Retrieves and reranks the most relevant chunks using LLM-based reranking
- Answers questions accurately using retrieved context
- Displays retrieved context alongside the chat for full transparency

## Tech Stack

- Python, Jupyter Notebook
- OpenAI API (GPT-4.1-nano, text-embedding-3-large)
- ChromaDB (vector store)
- Gradio
- Pydantic
- python-dotenv

## Setup

1. Clone the repository:
```
git clone https://github.com/Iqan14/rag-knowledge-worker
cd rag-knowledge-worker
```

2. Install dependencies:
```
pip install -r requirements.txt
```

3. Add your API key:
```
cp .env.example .env
```
Then open `.env` and add your actual OpenAI API key.

4. Add your knowledge base documents in the `knowledge-base` folder:
```
knowledge-base/
├── employees/
├── products/
├── contracts/
└── company/
```

5. Run the notebook:
```
jupyter notebook rag_knowledge_worker.ipynb
```

## How It Works

1. Documents are loaded from the knowledge base and chunked using GPT-4.1-nano
2. Chunks are embedded using text-embedding-3-large and stored in ChromaDB
3. User questions are rewritten for better retrieval
4. Relevant chunks are retrieved and reranked by the LLM
5. The final answer is generated using the top ranked chunks as context
6. Both the answer and retrieved context are displayed in the Gradio UI

## Note

Run cells 1-6 only once to build the vector database. After that, run only cells 7-9 to launch the chat interface.