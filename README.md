# Document Q&A System using RAG

A Retrieval-Augmented Generation (RAG) application that allows users to ask questions about PDF documents using natural language.

The project converts PDF documents into searchable vector embeddings, stores them in ChromaDB, retrieves relevant content for a user query, and uses a Large Language Model (LLM) to generate answers based on the retrieved context.

## Overview

Traditional language models generate answers from their training data and may not know the contents of your private documents.

This project addresses that limitation using **Retrieval-Augmented Generation (RAG)**.

Instead of asking the LLM to answer directly, the application:

1. Reads PDF documents from a directory.
2. Extracts and splits document text into smaller chunks.
3. Converts each chunk into a numerical vector using an embedding model.
4. Stores the vectors and associated metadata in ChromaDB.
5. Converts the user's question into an embedding.
6. Retrieves the most relevant document chunks using similarity search.
7. Passes the retrieved context to an LLM to generate an answer.

## Architecture

```text
              PDF Documents
                    |
                    v
             PDF Text Loader
                    |
                    v
              Text Splitter
           (Chunk Size: 800)
          (Overlap: 80)
                    |
                    v
             Embedding Model
                    |
                    v
               ChromaDB
          (Vector Database)
                    |
                    |
              User Question
                    |
                    v
             Query Embedding
                    |
                    v
           Similarity Search
              (Top 5 Chunks)
                    |
                    v
           Retrieved Context
                    |
                    v
             Prompt Template
                    |
                    v
              Ollama / Mistral
                    |
                    v
              Generated Answer
```

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application logic |
| LangChain | Document loading, splitting and embedding integration |
| ChromaDB | Vector storage and similarity search |
| Ollama | Local LLM execution |
| Mistral | Answer generation |
| AWS Bedrock | Embedding generation (default configuration) |
| PyPDF | PDF text extraction |

An Ollama-based embedding model (`nomic-embed-text`) is also available as an alternative in the configuration.

## Project Structure

```text
Document-QA-RAG/
│
├── data/
│   └── books/
│       └── sample.pdf
│
├── chroma/
│   └── Vector database storage
│
├── populate_database.py
├── query_data.py
├── test_rag.py
├── requirements.txt
└── README.md
```

## How It Works

### 1. Document Ingestion

PDF documents are loaded from the input directory using a PDF directory loader.

The extracted text is divided into smaller chunks.

Current configuration:

- Chunk size: 800 characters
- Chunk overlap: 80 characters

Chunking makes it easier to retrieve relevant sections instead of processing an entire document for every query.

### 2. Embedding Generation

Each text chunk is converted into a numerical vector using an embedding model.

An embedding represents the semantic meaning of text in a multidimensional vector space.

For example:

```text
"How does memory management work?"
                 |
                 v
          Embedding Model
                 |
                 v
       [0.12, 0.45, 0.78, ...]
```

Similar text generally produces vectors that are close together in the embedding space.

### 3. Vector Database Storage

The generated embeddings, original text chunks, and metadata are stored in ChromaDB.

Each chunk receives an identifier based on its source document, page, and chunk index.

This allows the application to associate retrieved text with its original PDF location.

### 4. Query Processing

When a user submits a question:

- The question is converted into an embedding.
- ChromaDB searches for semantically similar document chunks.
- The five most relevant chunks are retrieved.
- The retrieved text is assembled into a context prompt.

### 5. Answer Generation

The retrieved context and user question are passed to the Mistral model running through Ollama.

The model generates an answer using the provided document context.

The application also displays source information associated with the retrieved chunks.

## Installation and Setup

### Prerequisites

- Python 3.10+
- Ollama
- AWS credentials and Bedrock access for the default embedding configuration

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd Document-QA-RAG
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Linux / macOS**

```bash
source venv/bin/activate
```

**Windows**

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Ollama

Install Ollama and download the Mistral model:

```bash
ollama pull mistral
```

Make sure Ollama is running before executing queries.

### 5. Configure AWS Bedrock

The default embedding configuration uses AWS Bedrock.

Configure your AWS credentials and ensure that your account has access to the required embedding model.

Alternatively, configure the Ollama embedding model (`nomic-embed-text`) in the project code.

```bash
ollama pull nomic-embed-text
```

## Usage

### Step 1: Add PDF Documents

Place your PDF documents inside:

```text
data/books/
```

### Step 2: Generate Embeddings and Populate ChromaDB

Run:

```bash
python populate_database.py
```

This process loads the PDFs, splits their contents, generates embeddings, and stores them in ChromaDB.

### Step 3: Ask Questions

Run:

```bash
python query_data.py "What is the main topic of this document?"
```

The application retrieves relevant chunks and generates an answer using the LLM.

### Step 4: Run Tests

```bash
python test_rag.py
```

The test script evaluates generated answers using an LLM-based evaluation approach.

## Key Concepts

- **RAG:** Combines information retrieval with language model generation.
- **Embeddings:** Numerical representations of text meaning.
- **Vector Database:** Stores and searches high-dimensional vectors.
- **Semantic Search:** Finds relevant content based on meaning rather than exact keyword matches.
- **Chunking:** Divides large documents into smaller searchable sections.
- **Similarity Search:** Retrieves vectors closest to a query vector.

## Current Limitations

- The system primarily processes PDF documents.
- Retrieval is limited to the five most similar chunks.
- The current incremental ingestion logic checks existing chunk IDs but does not fully handle modified or deleted source documents.
- Answer quality depends on document extraction, chunking, embedding quality, and LLM performance.
- The application is currently designed as a command-line tool rather than a web application.

## Future Improvements

- Support additional document formats such as DOCX and TXT.
- Implement document modification and deletion detection.
- Add metadata filtering for more precise retrieval.
- Experiment with different embedding models.
- Implement hybrid search using keyword and vector retrieval.
- Add a conversational interface with chat history.
- Build a web-based interface for document uploads and queries.

## Learning Objectives

This project explores the internal workflow of a RAG system:

- Understanding how text becomes numerical embeddings.
- Understanding vector databases and similarity search.
- Building document ingestion and retrieval pipelines.
- Connecting locally hosted LLMs to external knowledge sources.
- Understanding how retrieved context influences LLM-generated answers.

---

**Core idea:** Retrieve relevant information first, then generate an answer using that information instead of relying entirely on the language model's internal knowledge.
