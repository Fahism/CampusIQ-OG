# CampusIQ – Smart College Information Assistant

**[🚀 Live Demo](https://campus-iq-eight.vercel.app/login.html)**

**CampusIQ** is an AI-powered campus information assistant designed for St. Joseph's College. It provides accurate, verified, and context-aware answers to student and staff queries using a sophisticated **Dual-Source Retrieval-Augmented Generation (RAG)** architecture.

---

## 📸 Demo Gallery

### App Preview
![CampusIQ Demo](screenshots/demo.gif)

### 1. Modern User Authentication
Clean, intuitive login interface supporting both student and administrative roles.
![User Login](screenshots/01-login.png)

### 2. Intelligent Chat Dashboard
A system-aware, modern chat UI providing seamless interaction.
![Chat Dashboard](screenshots/02-dashboard.png)

### 3. Context-Aware Responses
The bot provides detailed, structured answers based strictly on institutional knowledge.
![Chat Response](screenshots/03-chat-response.png)

### 4. Secure Admin Panel
Restricted access for college administrators to upload documents and manage the knowledge base.
![Admin Panel](screenshots/04-admin-login.png)

---

## 🏗️ Technical Architecture

CampusIQ uses a hybrid RAG pipeline that combines static institutional documents with real-time web search fallback.

```mermaid
graph TD
    A[User Query] --> B{Query Normalizer}
    B --> C[Vector Search - Supabase]
    C --> D{Confidence Score}
    D -- High --> E[Gemini-2.5-Flash LLM]
    D -- Low --> F[Web Search API - Serper]
    F --> G[Website Scraper]
    G --> E
    E --> H[Contact Extractor]
    H --> I[Final Answer]
```

---

## 🚀 Key Features

### 1. Dual-Source RAG
- **Primary Source:** Admin-uploaded PDFs, circulars, and official notices stored as vector embeddings in **Supabase (pgvector)**.
- **Secondary Source:** If a query cannot be answered via documents, the system triggers a **real-time web search** on the official college website.

### 2. Dynamic Model Switching
Uses **OpenRouter** as a unified AI gateway. The system defaults to cost-efficient models like `Gemini 2.5 Flash` and automatically falls back to more powerful models for complex queries.

### 3. Automated Data Processing
- **Smart Chunking:** Documents are split into optimized chunks for better retrieval accuracy.
- **Contact Extraction:** Automatically identifies and formats phone numbers, emails, and URLs within responses for immediate accessibility.

### 4. Institutional Knowledge Base
Ingests data across multiple departments, including:
- Admissions & Fees
- Departmental Faculty & Research
- Exam Schedules & Invigilation Duties
- Hostels, Scholarships, & Placement Cell

---

## 🛠️ Tech Stack

- **Frontend:** Vanilla JS, CSS3, HTML5
- **Backend:** Python (FastAPI)
- **Database:** Supabase (PostgreSQL + pgvector)
- **AI/ML:** OpenRouter API (Gemini, OpenAI Embeddings)
- **Infrastructure:** Vercel (Edge Functions Support)

---

## 📝 Note on Source Code
This repository is for **showcase purposes only**. The source code for CampusIQ is proprietary and is not available as open source.

---

© 2026 CampusIQ Team. All Rights Reserved.
