# Academic PDF RAG & ResearchFlow

This repository contains two related but distinct experiments in working with academic literature using language models:

1. **Academic PDF RAG** — a question-answering chatbot that retrieves relevant passages from uploaded academic PDFs and uses Qwen to answer questions from that context.
2. **ResearchFlow** — an autonomous literature-research assistant that plans searches, discovers and filters papers from arXiv, analyzes available paper full text, synthesizes findings, critiques a draft, and exports research reports.

Both notebooks run in Google Colab. They address different stages of academic research: document-grounded question answering and multi-stage literature exploration.

---

## Projects

### 1. Academic PDF RAG

A Retrieval-Augmented Generation (RAG) chatbot that answers questions using information retrieved from academic PDF documents.

**Workflow**

1. Extract text from PDF files using PyMuPDF.
2. Split the extracted text into chunks.
3. Generate embeddings with Sentence Transformers.
4. Store embeddings in a FAISS vector index.
5. Retrieve relevant chunks for each question.
6. Use Qwen2.5-3B-Instruct to generate an answer based on the retrieved context.
7. Present the chatbot through a Gradio interface.

**Notebook:** [rag.ipynb](rag.ipynb)

**Technologies:** PyMuPDF, Sentence Transformers, FAISS, Qwen2.5-3B-Instruct, Gradio, Google Colab.

### 2. ResearchFlow — Autonomous Research Assistant

ResearchFlow takes a research question and coordinates a multi-stage literature-research workflow using LangChain, LangGraph, and Google Gemini.

**Workflow**

1. Gemini creates focused academic search queries from the research question.
2. A LangChain discovery agent uses an arXiv search tool to find candidate papers.
3. A relevance-filtering stage evaluates papers against the research question and filters unrelated results.
4. The workflow attempts to download and extract available arXiv PDFs using PyMuPDF. When full text is unavailable, it falls back to abstract/metadata-based analysis and records that limitation.
5. Gemini analyzes selected papers using a structured evidence-oriented schema.
6. A synthesis stage compares methods, datasets, reported results, limitations, and research themes.
7. A critic checks relevance, evidence coverage, unsupported claims, and report quality. The graph allows one bounded revision pass.
8. LangGraph coordinates the stages and their shared workflow state.
9. The notebook exports a Markdown report, a PDF report, and JSON evidence/checkpoint files.

**Notebook:** [ResearchFlow_Gemini_LangGraph(1).ipynb](ResearchFlow_Gemini_LangGraph%281%29.ipynb)

[Open ResearchFlow in Google Colab](https://colab.research.google.com/github/saraMeftah/Academic-PDF-RAG/blob/main/ResearchFlow_Gemini_LangGraph%281%29.ipynb)

**Technologies:** LangChain, LangGraph, Google Gemini (configured as `gemini-2.5-flash` in the notebook), arXiv API, PyMuPDF, Pydantic, ReportLab, Google Colab.

**Important scope and limitations**

- The default scholarly discovery source is arXiv. It does not cover every publisher, database, or discipline.
- Full-text retrieval is attempted for arXiv PDFs. If a PDF cannot be retrieved or extracted, the notebook labels the analysis as abstract/metadata-based.
- The workflow is not a registered systematic review and should not be presented as one.
- Gemini-generated analysis and citations may contain errors. Verify claims and references against the original papers before using the report in academic work.
- Search results and the number of papers analyzed are bounded to manage runtime and API usage.
- Stage outputs are checkpointed for inspection and recovery, but the current notebook does not automatically resume a failed graph from the last checkpoint; a rerun starts a new run.

---

## Repository Structure

```text
Academic-PDF-RAG/
├── README.md
├── rag.ipynb
├── ResearchFlow_Gemini_LangGraph(1).ipynb
├── attention.pdf
├── bert.pdf
└── rag.pdf
```

The PDF files are example academic documents used with the PDF RAG notebook.

---

## Getting Started

### Academic PDF RAG

1. Open [rag.ipynb](rag.ipynb) in Google Colab.
2. Select a runtime with sufficient resources for the embedding and language models.
3. Run the notebook cells in order.
4. Upload the academic PDF documents when prompted.
5. Wait for document processing, embedding generation, and model loading.
6. Open the Gradio interface and ask questions about the uploaded documents.

### ResearchFlow

1. Open [ResearchFlow_Gemini_LangGraph(1).ipynb](ResearchFlow_Gemini_LangGraph%281%29.ipynb) in Google Colab.
2. Create a Gemini API key in [Google AI Studio](https://aistudio.google.com/app/apikey).
3. Run the dependency-installation and setup cells.
4. Enter the API key privately when prompted. Do not hard-code it in the notebook or commit it to GitHub.
5. Run the notebook cells in order and enter a research question when prompted.
6. Review the generated report and evidence files. Check the linked papers and supporting evidence before relying on the conclusions.

---

## Example Questions

For the Academic PDF RAG notebook:

- What is Retrieval-Augmented Generation?
- How does attention work in a Transformer?
- Explain the main concepts discussed in the uploaded document.

For ResearchFlow, enter a research topic or question, for example:

- What are recent approaches to object detection in autonomous driving?
- How are vision transformers used for medical image analysis?

These are example prompts; the papers found and the resulting analysis depend on the question and the available arXiv literature.

---

## Notes

- Both notebooks are research/learning projects and should be evaluated critically before their outputs are used in academic work.
- Never publish API keys, access tokens, or other credentials in notebooks or repository files.
- Check the notebooks for current dependency and runtime compatibility when running them.
