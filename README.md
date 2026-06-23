# AI Resume ATS System

An intelligent, enterprise-grade **Applicant Tracking System (ATS)** built to evaluate, score, and analyze candidate resumes against job descriptions. This project uses a decoupled, scalable architecture featuring a fast frontend dashboard, a robust REST API backend, and deep semantic natural language processing (NLP) models.

---

## 🛠️ System Architecture & Tech Stack

This system is built using a modern, decoupled microservices pattern:

### 1. Frontend Technologies
* **Framework:** [Streamlit](https://streamlit.io/) – Provides an interactive, clean data dashboard interface for users to upload resumes and view matching analytics.
* **Styling:** Custom [CSS3](https://developer.mozilla.org/en-US/docs/Web/CSS) styling injected to create a polished, corporate user experience.

### 2. Backend Technologies
* **Framework:** [FastAPI](https://fastapi.tiangolo.com/) – A high-performance, asynchronous Python web framework used to build production-ready REST APIs.
* **Architecture:** Strictly follows **REST Architecture** guidelines for stateless request-response message exchanges using JSON payloads.

### 3. AI/ML Models & NLP Tools
* **Semantic Embeddings:** [BERT / Sentence-Transformers](https://www.sbert.net/) (`all-MiniLM-L6-v2`) – Extracts dense semantic vector embeddings to calculate deep match metrics beyond simple keyword counting.
* **Industrial NLP:** [spaCy](https://spacy.io/) (`en_core_web_sm`) – Utilizes robust pipelines for advanced tokenization, vocabulary matching, and Entity Recognition (NER).
* **Machine Learning:** [scikit-learn](https://scikit-learn.org/) – Implements distance metrics and feature scoring calculations.

### 4. Document Parsing
* Handles raw files dynamically using high-performance Python libraries:
  * **Word Documents:** `python-docx` for structured text and table extraction.
  * **PDF Documents:** `PyPDF2` (and compatible engines) for accurate text layout parsing.

### 5. Security & Authentication System
* Secures backend routes securely via JSON Web Tokens (JWT).
* **Providers:** Integrated with modern authentication flows like **Clerk** / **Supabase Auth**.

### 6. Cloud Deployment Platform
* **Production Hosting:** [Amazon Web Services (AWS)](https://aws.amazon.com/) utilizing **AWS Elastic Beanstalk** for automated scaling, provisioning, and environment tracking.
* **Alternative Preview Platforms:** Frontend rendering configured for quick hosting previews via [Vercel](https://vercel.com/).

---

## 🔄 System Workflow & Authentication Flow

The application handles user interactions and API calls securely through a two-step token lifecycle:
