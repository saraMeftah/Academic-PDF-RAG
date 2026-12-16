# Academic PDF RAG

A Retrieval-Augmented Generation (RAG) chatbot that answers questions using information retrieved from academic PDF documents.

The project combines document processing, semantic search, and a language model to generate answers grounded in the content of uploaded PDFs.

## How It Works

The system follows a basic RAG pipeline:

1. **PDF ingestion** — Extract text from uploaded academic PDF documents using PyMuPDF.
2. **Chunking** — Split the extracted text into smaller passages.
3. **Embedding generation** — Convert text chunks into vector representations using Sentence Transformers.
4. **Indexing** — Store the embeddings in a FAISS vector index.
5. **Retrieval** — Retrieve the most relevant chunks for a user's question.
6. **Answer generation** — Use Qwen2.5-3B-Instruct to generate an answer based on the retrieved context.

## Technologies

| Component | Technology |
|---|---|
| PDF text extraction | PyMuPDF |
| Embeddings | Sentence Transformers |
| Vector search | FAISS |
| Language model | Qwen2.5-3B-Instruct |
| User interface | Gradio |
| Development environment | Google Colab |

## Project Structure

```text
Academic-PDF-RAG/
├── README.md
├── rag.ipynb
├── attention.pdf
├── bert.pdf
└── rag.pdf
```

The PDF files in the repository are example documents used with the notebook.

## Getting Started

### Requirements

- A Google account to use Google Colab.
- Access to the notebook and the academic PDF documents you want to query.
- A runtime with sufficient resources to load the embedding model and language model.

### Run with Google Colab

1. Open [rag.ipynb](rag.ipynb) in Google Colab.
2. Select a suitable runtime.
3. Run the notebook cells in order.
4. Upload the academic PDF documents when prompted.
5. Wait for document processing, embedding generation, and model loading to complete.
6. Open the Gradio interface and ask questions about the uploaded documents.

## Example Questions

- What is RAG?
- How does Retrieval-Augmented Generation work?
- What is the role of attention in a Transformer?
- Explain the main concepts discussed in the uploaded document.

The answers depend on the documents provided to the system and the context retrieved for each question.

## Limitations

- Answer quality depends on the quality and content of the uploaded PDFs.
- Retrieval can miss relevant information if it is not represented well by the indexed chunks.
- Model loading and inference require sufficient computational resources.
- The system is intended to answer from retrieved document context; generated answers should still be checked against the source documents.

## Possible Future Improvements

- Experiment with different chunking strategies and retrieval configurations.
- Add source/page references to retrieved passages.
- Evaluate retrieval quality and answer faithfulness.
- Support additional document formats.
- Improve the interface and document-management workflow.

## Repository

This repository contains the notebook, README, and example PDF documents used for the project.

**Environment:** Google Colab  
**Main approach:** Retrieval-Augmented Generation (RAG)
