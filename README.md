# RAG — Data Ingestion & Parsing

A hands-on project exploring the **data ingestion layer of a Retrieval-Augmented Generation (RAG) pipeline** using [LangChain](https://python.langchain.com/). It shows how to load, parse, and chunk data from many source formats into LangChain `Document` objects, ready for embedding and storage in a vector database.

## Features

- Load single files and whole directories of text files
- Parse Word documents (`.docx`)
- Parse structured data from CSV and Excel files
- Extract text from PDFs with several loaders (PyPDF, PDFMiner, PyMuPDF, Unstructured) and compare them
- Parse JSON files, including nested structures, with `jq`
- Extract content from SQLite and PostgreSQL databases
- Text-splitting strategies (character, recursive, token-based) for chunking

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
├── src/rag/                               # Package source
├── pyproject.toml
├── requirements.txt
└── uv.lock
```

## Tech Stack

- **Python** 3.14+
- **LangChain** (core, community, text-splitters, OpenAI, Groq)
- **Vector stores:** ChromaDB, FAISS
- **Embeddings:** Sentence-Transformers, OpenAI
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

Open the notebooks in `data_ingestion/` with Jupyter or VS Code and run them in order.

## Roadmap

- [x] Data ingestion and parsing for multiple formats
- [ ] Embedding generation
- [ ] Vector store indexing (ChromaDB / FAISS)
- [ ] Retrieval and LLM-powered question answering

## License

This project is for learning and educational purposes.
