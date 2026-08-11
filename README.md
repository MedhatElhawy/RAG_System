#  Multi-Task PDF RAG System

A modular **Retrieval-Augmented Generation (RAG)** system that lets you ask natural-language questions over multiple categories of PDF documents — lecture slides, textbooks, and even a CV — and get answers grounded strictly in the source content, complete with file name and page number citations.

Built as part of my **NLP Track Summer Training at the National Telecommunication Institute (NTI)**, under the supervision of Eng. **Fady Atia**.

---

##  Overview

Instead of one generic chatbot, this project organizes documents into **independent knowledge bases** (categories), each with its own retriever, and exposes them through a clean multi-tab **Gradio** interface:

| Tab | Description |
|---|---|
|  **Lectures Task** | Ask questions across a full set of AI/Multi-Agent lecture PDFs |
|  **ML Book Task** | Ask questions about *Hands-On Machine Learning with Scikit-Learn, Keras & TensorFlow* |
|  **CV Task** | Ask questions about a personal CV/Resume |
|  **Unified Search** | Search across all categories simultaneously |

Every answer includes the **source file** and **page number** it was retrieved from, and the system explicitly responds with *"I don't know"* when the answer isn't found in the provided context — avoiding hallucination.

---

##  Tech Stack

- **[LangChain](https://www.langchain.com/)** — RAG pipeline orchestration
- **[Cohere](https://cohere.com/)** — `embed-v4.0` for embeddings, `command-a-03-2025` as the LLM
- **[ChromaDB](https://www.trychroma.com/)** — vector database for storage & similarity search
- **[PyMuPDF](https://pymupdf.readthedocs.io/)** — PDF text extraction (via `PyMuPDFLoader`)
- **[Gradio](https://www.gradio.app/)** — interactive multi-tab chat UI

---

##  How It Works

1. **Load & Tag** — PDFs are grouped by category (`lecture`, `book`, `cv`) and loaded with `PyMuPDFLoader`. Each resulting document is tagged with its category in metadata.
2. **Chunk** — Documents are split into overlapping chunks (`chunk_size=800`, `chunk_overlap=100`) using `RecursiveCharacterTextSplitter` for better retrieval granularity.
3. **Embed & Store** — Chunks are embedded with Cohere's `embed-v4.0` and stored in a persistent Chroma collection, uploaded in rate-limited batches.
4. **Retrieve** — A separate retriever is created per category using metadata filtering (`{"category": "..."}`), plus one unrestricted retriever for unified search.
5. **Generate** — A strict prompt template forces the LLM to answer **only** from retrieved context, preventing hallucinated answers.
6. **Cite** — Retrieved chunks' source file and page number are appended to every answer as references.
7. **Serve** — Four `gr.ChatInterface` instances are combined into a single `gr.TabbedInterface`.

---

---

##  Setup & API Key

The app supports two environments:

- **Google Colab** — reads the key from `google.colab.userdata` under the name `coherekey`
- **Local / other environments** — reads `coherekey` from a `.env` file via `python-dotenv`

```bash
# .env
coherekey=YOUR_COHERE_API_KEY
````

---

##  Installation

```bash
pip install gradio langchain-chroma langchain-cohere langchain-community langchain-text-splitters pymupdf python-dotenv
```

---

##  Usage

1. Place your PDF files in `/content/` (or update the paths in `pdf_groups`).
2. Add your Cohere API key to `.env`.
3. Run the app:

```bash
python app.py
```

4. Open the local Gradio link (or the public `share=True` link) and start asking questions in any tab.

---

##  Key Design Choice: Modular Retrievers

Rather than a single retriever over all documents, each category gets its **own filtered retriever**. This means:

* Adding a new document category is as simple as adding a new key to `pdf_groups` and creating a new retriever/interface.
* Answers stay scoped and relevant — lecture questions don't get polluted with book content, and vice versa.
* A unified retriever is still available for cross-category search when needed.

---

##  Status

This project is a work in progress as part of an ongoing summer training program — more features and improvements are planned.

---


---

##  License

This project is for educational purposes as part of the NTI Summer Training program.
