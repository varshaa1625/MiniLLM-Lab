# MiniLLM-Lab 🧠

**Exploring Large Language Models through practical implementation.**

MiniLLM-Lab is a hands-on AI project focused on understanding how Large Language Models (LLMs) work and building practical applications using modern NLP techniques.

## 🚀 Project Overview

This project explores the LLM pipeline, including tokenization, embeddings, inference, prompt engineering, and Retrieval-Augmented Generation (RAG).

It also includes a PDF-based question-answering application that retrieves relevant information from uploaded documents and generates answers using an LLM.

## ✨ Key Features

- LLM fundamentals and experimentation
- Tokenization and text processing
- Semantic embeddings and similarity search
- Prompt engineering
- PDF text extraction and chunking
- Retrieval-Augmented Generation (RAG)
- Context-based question answering
- Source-page references
- Interactive Gradio interface

## 🛠️ Technologies Used

- Python
- Hugging Face Transformers
- Qwen2.5-0.5B-Instruct
- Sentence Transformers
- PyTorch
- Gradio
- PyPDF

## 🤖 Models

**Language Model:** Qwen/Qwen2.5-0.5B-Instruct

**Embedding Model:** sentence-transformers/all-MiniLM-L6-v2

## 🔄 RAG Workflow

PDF Upload → Text Extraction → Chunking → Embeddings → Similarity Search → Context Retrieval → LLM Response

## 📁 Project Structure

```text
MiniLLM-Lab/
├── app.py
├── model.py
├── rag.py
├── pdf_utils.py
├── requirements.txt
└── README.md
```

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/varshaa1625/MiniLLM-Lab.git
cd MiniLLM-Lab
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
python app.py
```

## 🎯 Learning Objectives

- Understand the internal workflow of LLMs.
- Explore inference and text generation.
- Understand semantic search and vector embeddings.
- Implement a basic RAG pipeline.
- Build practical applications using open-source models.

## 👩‍💻 Author

**Varshaa K S**

Artificial Intelligence and Data Science Student

GitHub: [varshaa1625](https://github.com/varshaa1625)
## Installation and Setup

### 1. Download the source code
Download `StudyMate_source.zip` from this repository and extract it.

### 2. Open the project folder
Navigate into the extracted `StudyMate` folder.

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
python app.py
```

### 5. Open StudyMate
Open the local Gradio URL displayed in your terminal.

**Note:** The application downloads the required Qwen model and embedding model when first run. Internet access is required for the initial model download.

## System Architecture

The StudyMate application follows a Retrieval-Augmented Generation (RAG) architecture.

```mermaid
flowchart TD
    A[User uploads PDF] --> B[PDF Text Extraction]
    B --> C[Text Chunking]
    C --> D[Embedding Generation]
    D --> E[Vector Embeddings]

    F[User Question] --> G[Question Embedding]
    G --> H[Similarity Search]
    E --> H

    H --> I[Retrieve Relevant Chunks]
    I --> J[Qwen 2.5 Instruct Model]
    F --> J
    J --> K[Generated Answer]
    K --> L[Display Answer with Source Pages]

    subgraph Interface
        A
        F
        L
    end
```

### Technology Stack

- **Programming Language:** Python
- **Language Model:** Qwen2.5-0.5B-Instruct
- **Embeddings:** Sentence Transformers (all-MiniLM-L6-v2)
- **PDF Processing:** PyPDF
- **Interface:** Gradio
- **Deep Learning:** PyTorch and Hugging Face Transformers

### How StudyMate Works

1. The user uploads a PDF document.
2. PyPDF extracts text from the document.
3. The extracted text is divided into smaller chunks.
4. Sentence Transformers converts chunks into embeddings.
5. When a user asks a question, the system converts it into an embedding.
6. Similarity search retrieves relevant document chunks.
7. The Qwen model generates an answer using the retrieved context.
8. StudyMate displays the answer along with its source page numbers.
