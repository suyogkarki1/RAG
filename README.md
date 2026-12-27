# RAG, LangChain & LangGraph

A hands-on project building a **Retrieval-Augmented Generation (RAG) pipeline** step by step using [LangChain](https://python.langchain.com/): loading and parsing data from many formats, generating embeddings, storing them in vector databases (ChromaDB and FAISS), advanced chunking, hybrid search and re-ranking, query enhancement (expansion, decomposition, HyDE), and answering questions with an LLM over the retrieved context.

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
- **Semantic chunking**: split text at sentence boundaries where embedding similarity drops — a custom threshold-based chunker and LangChain's `SemanticChunker`, both wired into a RAG chain
- Similarity search, search with scores, and metadata filtering
- End-to-end RAG chain: retriever + prompt template + LLM (Groq / Ollama)
- **Hybrid search**: combine dense (FAISS) and sparse (BM25) retrievers with `EnsembleRetriever`
- **Re-ranking**: use an LLM to re-order retrieved documents by relevance
- **MMR (Maximal Marginal Relevance)** retrieval for relevant yet diverse results
- **Query expansion**: rewrite the user's query with an LLM (synonyms, technical terms) before retrieval
- **Query decomposition**: break a complex question into smaller sub-questions, retrieve for each, and combine the answers
- **HyDE (Hypothetical Document Embeddings)**: have an LLM write a hypothetical answer and retrieve with its embedding, both manually and with LangChain's `HypotheticalDocumentEmbedder`
- Load Wikipedia articles with `WikipediaLoader`
- **Updated LangChain (v1) fundamentals**: model integration, tools, messages, structured output, and middleware
- **LangGraph basics**: state, nodes, edges, conditional edges, and a Groq-powered chatbot graph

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
│   ├── 1-semantic_chunking.ipynb          # Custom threshold semantic chunker + RAG chain
│   ├── 2-semantic_chunking_langchain.ipynb # LangChain SemanticChunker + FAISS + RAG chain
│   └── langchain_intro.txt                # Sample text for chunking
├── hybrid Search Stategies/
│   ├── 1- dense_Sparse.ipynb              # Hybrid retriever (FAISS + BM25) and RAG pipeline
│   ├── 2- Reranking.ipynb                 # LLM-based re-ranking of retrieved documents
│   ├── 3-MMR.ipynb                        # Maximal Marginal Relevance retrieval
│   └── *.txt                              # Sample datasets
├── Query Enhancement/
│   ├── 1-Query_expansion.ipynb            # LLM query expansion before retrieval
│   ├── 2- Query Decomposition.ipynb       # Split complex queries into sub-questions + RAG
│   ├── 3- HyDE.ipynb                      # Hypothetical Document Embeddings (manual + LangChain)
│   ├── langchain_crewai_dataset.txt       # Sample dataset
│   └── output/                            # Persisted Chroma stores for HyDE
├── updated LangChain/
│   ├── 1-model_integration.ipynb          # Initializing and calling chat models
│   ├── 2-tools.ipynb                      # Defining and using tools
│   ├── 3-messages.ipynb                   # Message types and conversation handling
│   ├── 4-Structued_output.ipynb           # Structured output from models
│   └── 5-middleware.ipynb                 # Agent middleware
├── langgraph/
│   ├── 1-langgraph basic/
│   │   ├── 1- simplegraph.ipynb           # State, nodes, edges, conditional routing
│   │   └── 2-chatbott.ipynb               # Chatbot graph with add_messages + Groq
│   └── 2- langgraph pro/                  # Advanced topics (coming soon)
├── rag_architecture.png                   # RAG pipeline diagram
├── src/                                   # Package source (rag, langchain_updated)
├── pyproject.toml
├── requirements.txt
├── requirement.txt                        # Minimal deps for the LangChain/LangGraph notebooks
└── uv.lock
```

## Tech Stack

- **Python** 3.14+
- **LangChain** (core, community, classic, experimental, text-splitters, Hugging Face, OpenAI, Groq, Ollama)
- **Vector stores:** ChromaDB, FAISS, LangChain InMemoryVectorStore
- **Orchestration:** LangGraph
- **Retrieval:** BM25 (`rank_bm25`), EnsembleRetriever, MMR, HyDE
- **Embeddings:** Sentence-Transformers / Hugging Face (`all-MiniLM-L6-v2`), OpenAI
- **LLMs:** Groq (`openai/gpt-oss-120b`, `openai/gpt-oss-20b`), Ollama (local)
- **Parsing:** pypdf, python-docx, docx2txt, unstructured, pandas, jq, wikipedia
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
5. `hybrid Search Stategies/` — hybrid search, re-ranking, and MMR
6. `Query Enhancement/` — query expansion, query decomposition, and HyDE
7. `updated LangChain/` — model integration, tools, messages, structured output, and middleware
8. `langgraph/` — simple graph, then the chatbot

For the Ollama examples, install [Ollama](https://ollama.com/) and pull a model locally first.

## Roadmap

- [x] Data ingestion and parsing for multiple formats
- [x] Embedding generation
- [x] Vector store indexing (ChromaDB / FAISS)
- [x] Retrieval and LLM-powered question answering
- [x] Semantic chunking
- [x] Advanced retrieval (hybrid search, re-ranking, MMR)
- [x] Query enhancement (query expansion, query decomposition, HyDE)
- [x] Updated LangChain fundamentals (models, tools, messages, structured output, middleware)
- [x] LangGraph basics (state, nodes, conditional edges, chatbot)
- [ ] LangGraph advanced (tools, memory, human-in-the-loop, agents)
- [ ] Packaged application / API in `src/rag`

## License

This project is for learning and educational purposes.
