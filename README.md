# RAG — Retrieval-Augmented Generation with LangChain

A hands-on project building a **Retrieval-Augmented Generation (RAG) pipeline** step by step using [LangChain](https://python.langchain.com/): loading and parsing data from many formats, generating embeddings, storing them in vector databases (ChromaDB and FAISS), and answering questions with an LLM over the retrieved context.

![RAG Architecture](rag_architecture.png)

## Features

- Load single files and whole directories of text files
- Parse Word documents (`.docx`)
- Parse structured data from CSV and Excel files
- Extract text from PDFs with several loaders (PyPDF, PDFMiner, PyMuPDF, Unstructured) and compare them
- Parse JSON files, including nested structures, with `jq`
- Extract content from SQLite and PostgreSQL databases
- Text-splitting strategies (character, recursive, token-based) for chunking
- Generate embeddings with Hugging Face Sentence-Transformers (`all-MiniLM-L6-v2`)
- Measure similarity between embeddings (cosine similarity) and run semantic search
- Build persistent vector stores with **ChromaDB** and **FAISS**, plus LangChain's `InMemoryVectorStore`
- Turn a vector store into a retriever
- **Semantic chunking**: split text at sentence boundaries where embedding similarity drops
- Similarity search, search with scores, and metadata filtering
- End-to-end RAG chain: retriever + prompt template + LLM (Groq / Ollama)

## Project Structure

```
RAG/
├── data_ingestion/
│   ├── 1-data_ingestion.ipynb             # Text loaders, directory loader, splitting strategies
│   ├── 2-data_parsging_doc.ipynb          # Word document processing
│   ├── 3-data_parshing_csv_excel.ipynb    # CSV and Excel files
│   ├── 4-data_parshing_pdf.ipynb          # PDF loaders comparison
│   ├── 4.1-data_parshing_pdf2.ipynb       # PDF processing and chunking
│   ├── 5-data_parsing_json.ipynb          # JSON parsing
│   ├── 6-data_parsing_database.ipynb      # SQL database extraction
│   └── data/data/                         # Sample data (txt, docx, csv, pdf, json, sqlite)
├── VectorEmbeddingAndDatabase/
│   ├── 0-emdedding.ipynb                  # Embedding basics and similarity measurement
│   ├── 1-creating_emdedding.ipynb         # Creating embeddings with Hugging Face models
│   └── 2-semanticsearchembedding.ipynb    # Semantic search over embeddings
├── vector_store/
│   ├── 1-chromadb.ipynb                   # ChromaDB vector store + full RAG chain with an LLM
│   ├── 2-Faiss.ipynb                      # FAISS vector store, scored & filtered search
│   ├── 3-othervectorstore.ipynb           # InMemoryVectorStore and retrievers
│   ├── data/                              # Sample documents used for indexing
│   ├── chroma_db/                         # Persisted ChromaDB index
│   └── faiss_index/                       # Persisted FAISS index
├── advancedchunking/
│   ├── 1-semantic_chunking.ipynb          # Semantic chunking with sentence embeddings
│   └── langchain_intro.txt                # Sample text for chunking
├── rag_architecture.png                   # RAG pipeline diagram
├── src/rag/                               # Package source
├── pyproject.toml
├── requirements.txt
└── uv.lock
```

## Tech Stack

- **Python** 3.14+
- **LangChain** (core, community, classic, text-splitters, Hugging Face, OpenAI, Groq, Ollama)
- **Vector stores:** ChromaDB, FAISS, LangChain InMemoryVectorStore
- **Embeddings:** Sentence-Transformers / Hugging Face (`all-MiniLM-L6-v2`), OpenAI
- **LLMs:** Groq (`openai/gpt-oss-120b`), Ollama (local)
- **Parsing:** pypdf, python-docx, docx2txt, unstructured, pandas, jq
- **Databases:** SQLite, PostgreSQL (psycopg2)

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/suyogkarki1/RAG.git
cd RAG
```

### 2. Install dependencies

With [uv](https://docs.astral.sh/uv/) (recommended):

```bash
uv sync
```

Or with pip:

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_openai_api_key
GROQ_API_KEY=your_groq_api_key
```

### 4. Run the notebooks

Open the notebooks with Jupyter or VS Code and run them in this order:

1. `data_ingestion/` — loading, parsing, and chunking data
2. `VectorEmbeddingAndDatabase/` — embeddings and semantic search
3. `vector_store/` — ChromaDB, FAISS, and in-memory vector stores and the RAG chain
4. `advancedchunking/` — semantic chunking

For the Ollama examples, install [Ollama](https://ollama.com/) and pull a model locally first.

## Roadmap

- [x] Data ingestion and parsing for multiple formats
- [x] Embedding generation
- [x] Vector store indexing (ChromaDB / FAISS)
- [x] Retrieval and LLM-powered question answering
- [x] Semantic chunking
- [ ] Advanced retrieval (hybrid search, re-ranking)
- [ ] Packaged application / API in `src/rag`

## License

This project is for learning and educational purposes.
