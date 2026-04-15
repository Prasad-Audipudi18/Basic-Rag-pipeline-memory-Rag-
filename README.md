# ☕ Coffee Memory RAG System

A Retrieval-Augmented Generation (RAG) system that answers coffee-related questions using document retrieval + user memory.

## 🚀 Features

- 🔍 Semantic search using embeddings
- 🧠 Memory-aware responses (stores user preferences)
- 📄 Context-based answering (no hallucination)
- ☕ Domain-specific: Coffee knowledge (recipes, blends, etc.)

---

## 🛠️ Tech Stack

- Python
- Sentence Transformers (embeddings)
- Pinecone (vector database)
- Google Generative AI (LLM)
- BeautifulSoup (data parsing)

---

---

## ⚙️ How It Works

1. User asks a question
2. System retrieves:
   - Relevant documents (context)
   - Relevant memory (user preferences)
3. Combines them into a prompt
4. LLM generates a grounded answer

---

## 🧪 Example

**Question:**
> How to make ashwagandha coffee?

**Answer:**
> Step-by-step recipe using retrieved context (no hallucination)

---

## 🔐 Environment Variables

Create a `.env` file:
