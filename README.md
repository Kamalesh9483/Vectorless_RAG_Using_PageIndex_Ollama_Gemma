# 📄 Vectorless RAG using PageIndex + Ollama (Gemma 2B)

A lightweight **Retrieval-Augmented Generation (RAG)** pipeline that avoids traditional vector databases by leveraging **document structure (tree + summaries)** from PageIndex and a **local LLM (Gemma 2B via Ollama)** for reasoning.

---

## 🚀 Overview

This project demonstrates a **vectorless retrieval approach**:

* No embeddings
* No vector database
* Uses **document hierarchy + summaries**
* LLM performs **semantic navigation over tree structure**

---

## 🧠 Architecture Flow

```
User Query
   ↓
Document Upload (PDF)
   ↓
PageIndex Processing (Tree + Summaries)
   ↓
Tree Retrieval
   ↓
LLM Tree Search (node selection)
   ↓
Fetch Relevant Node Content
   ↓
Answer Generation (LLM)
   ↓
Final Output
```

---

## 🛠️ Tech Stack

* Python
* Ollama (Local LLM runtime)
* Gemma 2B model
* PageIndex (vectorless document indexing)
* python-dotenv
* httpx (async API calls)

---

## ⚙️ Setup Instructions

### 1️⃣ Install Ollama

Download and install:

👉 https://ollama.com

---

### 2️⃣ Pull and run Gemma model

```bash
ollama pull gemma:2b
ollama run gemma:2b
```

Start server:

```bash
ollama serve
```

API will be available at:

```
http://localhost:11434
```

---

### 3️⃣ Get PageIndex API Key

Sign up and create API key:

👉 https://dash.pageindex.ai/api-keys

---

### 4️⃣ Setup Environment Variables

Create `.env` file in project root:

```env
PAGEINDEX_API_KEY=your_api_key_here
```

---

### 5️⃣ Install Dependencies (uv recommended)

```bash
uv add pageindex python-dotenv httpx
```

---

## 📥 Document Ingestion

Upload PDF:

```python
doc_id = pi_client.submit_document(pdf_path)["doc_id"]
```

---

## 🌳 Tree-Based Retrieval

* Document is converted into a **hierarchical tree**
* Each node contains:

  * `node_id`
  * `title`
  * `summary`

---

## 🔍 Node Selection (Vectorless Retrieval)

* LLM selects relevant nodes using:

  * Title matching
  * Summary semantics
  * Document structure

Example output:

```json
{"node_list": ["0016"]}
```

---

## 📄 Fetch Context

```python
node = pi_client.get_node(doc_id=doc_id, node_id=node_id)
```

---

## ✍️ Answer Generation

```python
answer_prompt = f"""
Answer the question based on the context:

Question: {query}
Context: {relevant_content}
"""
```

---

## ⚡ Key Features

* ✅ No vector database required
* ✅ Fully local LLM (privacy-friendly)
* ✅ Structured document understanding
* ✅ Works well for PDFs, reports, research papers

---

## ⚠️ Limitations

* Depends on LLM reasoning (non-deterministic)
* Slower than vector search at scale
* Requires good summaries from PageIndex

---

## 🔥 Future Improvements

* Hybrid retrieval (keyword + LLM)
* Fully local pipeline (remove PageIndex)
* UI dashboard for querying documents
* Caching and performance optimization

---

## 🧠 Key Insight

> Instead of searching embeddings, we **navigate documents like a human**—using structure, titles, and summaries.

---

## 📌 Example Use Cases

* Research paper analysis
* Technical documentation Q&A
* Internal knowledge base search
* Report summarization

---

