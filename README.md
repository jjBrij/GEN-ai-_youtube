# 🚀 ProposeAI — Intelligent Proposal Generation Engine

## 🧠 Overview

ProposeAI is an AI-powered system that generates **high-conversion freelance proposals** from job descriptions using LLMs.
It transforms raw client requirements into **personalized proposals, pricing strategies, timelines, and follow-ups** in seconds.

Built with a modular AI pipeline, the system focuses on **context-awareness, personalization, and structured outputs** — making it practical for real-world freelance platforms.

---

## ✨ Key Features

* 🔹 AI-generated freelance proposals tailored to job descriptions
* 🔹 Smart pricing strategy suggestions (fixed/hourly + justification)
* 🔹 Timeline estimation based on project scope
* 🔹 Follow-up message generation for better response rates
* 🔹 Context-aware personalization using freelancer profile data
* 🔹 Modular LLM pipeline for scalability and control

---

## 🏗️ System Architecture

```
User Input
   ↓
Django API Layer
   ↓
AI Engine (LangChain Pipelines)
   ↓
OpenAI LLM
   ↓
Structured Response (JSON → UI)
```

### Core Idea:

Instead of a single prompt, ProposeAI uses a **multi-step AI pipeline**:

1. Job understanding
2. Context injection
3. Proposal generation
4. Pricing strategy
5. Timeline estimation
6. Follow-up creation

---

## ⚙️ Tech Stack

### Backend

* Django + Django REST Framework

### AI Layer

* LangChain (LLM orchestration)
* OpenAI APIs (LLM inference)

### Database & Caching

* PostgreSQL
* Redis

### Async Processing

* Celery (background jobs)

### DevOps

* Docker
* REST API architecture

---

## 🧩 Project Structure

```
proposeai/
│
├── backend/        # Django APIs & business logic
├── ai_engine/      # LLM pipelines, prompts, parsers
├── frontend/       # (optional UI)
├── tests/          # unit + integration tests
├── docs/           # architecture & design docs
├── configs/        # environment configs
```

---

## 🚀 Getting Started

### 1. Clone Repository

```
git clone https://github.com/your-username/proposeai.git
cd proposeai
```

### 2. Setup Environment

```
cp .env.example .env
```

Add your API keys:

```
OPENAI_API_KEY=your_key
```

### 3. Run with Docker

```
docker-compose up --build
```

### 4. Run Locally (Alternative)

```
pip install -r requirements.txt
python manage.py runserver
```

---

## 🔌 API Endpoints (Sample)

### Generate Proposal

```
POST /api/generate-proposal
```

**Input:**

```
{
  "job_description": "...",
  "user_profile": {...}
}
```

**Output:**

```
{
  "proposal": "...",
  "pricing": "...",
  "timeline": "...",
  "follow_up": "..."
}
```

---

## 🧪 Testing

```
pytest tests/
```

Includes:

* API tests
* Prompt validation
* AI output structure tests

---

## 📊 Design Highlights

* ✔️ Modular AI pipeline (not single prompt)
* ✔️ Structured JSON outputs for reliability
* ✔️ Context-aware personalization
* ✔️ Scalable backend with async processing
* ✔️ Separation of concerns (API vs AI engine)

---

## 🔮 Future Improvements

* Multi-language proposal generation
* Fine-tuned models for niche domains
* Proposal scoring & optimization engine
* Analytics dashboard (conversion tracking)

---

## 💡 Why This Project Stands Out

Most AI projects stop at text generation.
ProposeAI goes further by building a **decision-making system** that combines:

* Natural language understanding
* Business logic (pricing + timelines)
* Personalization

This makes it closer to a **real production AI system** rather than a demo.

---

## 👨‍💻 Author

Brijmohan Prasad

---

## ⭐ If you found this useful, consider giving it a star!
