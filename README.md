# HelpMateAI: Building Effective Search Systems

A Retrieval-Augmented Generation (RAG) system designed to **search through documents efficiently** and generate **accurate, well-informed answers** — demonstrated on a **comprehensive life insurance policy**.

---

## Background
HelpMateAI is a robust generative search system that leverages RAG to provide **precise, citation-backed answers** from large documents.  
This project focuses on a **single, real-world insurance policy**, making it a practical template for similar use cases.

---

## Problem Statement
Insurance policies can be **long, complex, and difficult to navigate**.  
Our goal is to create a **highly accurate search & answer system** capable of:
- Understanding nuanced policy details  
- Locating relevant clauses quickly  
- Generating clear, trustworthy answers  

---

## Approach

The system implements **all three layers of a RAG pipeline**:  
1. **Embedding Layer** – Process and embed documents  
2. **Search Layer** – Retrieve the most relevant chunks  
3. **Generation Layer** – Use LLMs to produce informed answers  

We experiment with multiple strategies in each layer for maximum performance.

---

### Embedding Layer
- **Document Processing:** Parse and clean PDF policy documents using [`pdfplumber`](https://github.com/jsvine/pdfplumber)  
- **Chunking Strategy:** Test multiple chunking methods (fixed-size, semantic-based)  
- **Embedding Models:**  
  - [OpenAI Embeddings](https://platform.openai.com/docs/guides/embeddings)  
  - [SentenceTransformers](https://www.sbert.net/) (`all-MiniLM-L6-v2`)

---

### Search Layer
- **Query Design:** Craft at least 3 realistic insurance-related queries  
- **Vector Search:** Store embeddings in [ChromaDB](https://www.trychroma.com/)  
- **Caching:** Speed up repeated queries  
- **Re-Ranking:** Use a cross-encoder from HuggingFace for improved relevance

---

### Generation Layer
- **Prompt Engineering:** Create structured prompts for the LLM  
- **Few-Shot Learning:** (Optional) Provide examples for better output quality  
- **LLM:** Use OpenAI’s `gpt-3.5` to generate answers with citations

---

## System Layers & Implementation Details

| Layer | Tools & Techniques |
|-------|--------------------|
| **PDF Parsing** | `pdfplumber` |
| **Document Chunking** | Fixed-size & experimental strategies |
| **Embeddings** | SentenceTransformer (`all-MiniLM-L6-v2`) |
| **Vector Storage** | ChromaDB |
| **Search Optimization** | Query caching + cross-encoder re-ranking |
| **Generation** | OpenAI GPT-3.5 with engineered prompts |

---

