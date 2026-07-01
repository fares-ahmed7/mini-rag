# 🧠 Mini-RAG

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Relational%20DB-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![pgvector](https://img.shields.io/badge/pgvector-Vector%20Store-4169E1)](https://github.com/pgvector/pgvector)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-ORM-red)](https://www.sqlalchemy.org/)
[![Alembic](https://img.shields.io/badge/Alembic-Migrations-lightgrey)](https://alembic.sqlalchemy.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![License](https://img.shields.io/badge/License-Apache%202.0-green.svg)](LICENSE)

A minimal, production-style implementation of a **Retrieval-Augmented Generation (RAG)** pipeline for question answering — built with FastAPI.

> This branch (`feat-014`) marks the migration from **MongoDB** to **PostgreSQL + pgvector**: relational data (documents, chunks, projects...) is now stored in PostgreSQL via SQLAlchemy/Alembic, while embeddings/vector search run through **pgvector** instead of a separate vector database — reducing the stack to a single database engine.

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Database Evolution](#-database-evolution)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Requirements](#-requirements)
- [Installation](#️-installation)
- [Database Migrations](#-database-migrations)
- [Running with Docker](#-running-with-docker)
- [Running the API](#-running-the-api)
- [Testing the API](#-testing-the-api)
- [Roadmap](#-roadmap)
- [License](#-license)
- [Author](#-author)

---

## 📌 Overview

Retrieval-Augmented Generation (RAG) combines a retrieval system (to fetch relevant context from a knowledge base) with a language model (to generate grounded, accurate answers). **Mini-RAG** is a minimal, self-contained implementation of this pattern, built incrementally as a learning project covering the full stack: file upload & processing, chunking, embeddings, vector search, and LLM-based answer generation, deployed behind a FastAPI service.

---

## 🗄 Database Evolution

This project intentionally evolved across multiple database backends as it grew, and different branches reflect different stages:

| Stage | Relational / Document Store | Vector Store |
|---|---|---|
| Early branches | MongoDB (via Motor) | Separate vector DB (via a pluggable Vector DB Factory) |
| **This branch (`feat-014`)** | **PostgreSQL** (via SQLAlchemy + Alembic) | **pgvector** (embeddings stored directly in Postgres) |

The **LLM Factory** and **Vector DB Factory** patterns used in this project make it straightforward to swap the underlying LLM provider or vector store without rewriting business logic.

---

## ✨ Features

- File upload & processing pipeline
- Text chunking for indexing
- Embeddings generation and semantic search
- Pluggable **LLM Factory** (e.g. OpenAI, Ollama)
- Pluggable **Vector DB Factory**
- PostgreSQL as the single source of truth (relational data + vectors via pgvector)
- Database migrations with Alembic
- Fully containerized with Docker Compose
- FastAPI backend with interactive Swagger docs
- Postman collection included for quick API testing

---

## 🛠 Tech Stack

| Category | Tools |
|---|---|
| Language | Python 3.10 |
| Backend Framework | FastAPI |
| Server | Uvicorn |
| Relational DB | PostgreSQL |
| Vector Store | pgvector |
| ORM / Migrations | SQLAlchemy, Alembic |
| LLM Provider(s) | OpenAI / Ollama (via LLM Factory) |
| Containerization | Docker, Docker Compose |

---

## 📁 Project Structure

```
MINI-RAG/
│
├── src/                     # Application source code
│   ├── main.py              # FastAPI entry point
│   ├── models/               # SQLAlchemy models
│   ├── assets/
│   ├── helpers/
│   ├── controllers/
│   ├── routes/                # API routes/controllers
│   └── stores/                 # LLM Factory & Vector DB Factory
│
├── docker/                  # Docker Compose setup (app + PostgreSQL)
│   └── .env.example
│
│   
│
├── .vscode/
├── .env.example
├── requirements.txt
├── LICENSE
└── README.md
```

---

## ✅ Requirements

- Python **3.10**
- Docker & Docker Compose
- An OpenAI API key (or a local Ollama server)

System packages (for PostgreSQL driver compilation):

```bash
sudo apt update
sudo apt install libpq-dev gcc python3-dev
```

---

## ⚙️ Installation

**1. Clone the repository and switch to this branch**

```bash
git clone https://github.com/fares-ahmed7/MINI-RAG.git
cd MINI-RAG
git checkout feat-014
```

**2. Create a virtual environment**

Using MiniConda:

```bash
conda create -n mini-rag python=3.10
conda activate mini-rag
```

Or using venv:

```bash
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Set up environment variables**

```bash
cp .env.example .env
```

Update `.env` with your credentials, e.g.:

```
OPENAI_API_KEY=your_openai_api_key
POSTGRES_USER=your_db_user
POSTGRES_PASSWORD=your_db_password
POSTGRES_DB=minirag
```

---

## 🔄 Database Migrations

After the database is up and running, apply the Alembic migrations:

```bash
alembic upgrade head
```

---

## 🐳 Running with Docker

Start PostgreSQL (with pgvector) and any supporting services:

```bash
cd docker
cp .env.example .env
# update .env with your credentials
docker compose up -d
```

---

## 🚀 Running the API

Run the FastAPI server in development mode:

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 5000
```

The API will be available at:

```
http://localhost:5000
```

Interactive API docs (Swagger UI):

```
http://localhost:5000/docs
```

---

## 🧪 Testing the API

A ready-made Postman collection is included:

```
assets/mini-rag-app.postman_collection.json
```

Import it into Postman to quickly test all available endpoints (upload, process, index, search, answer, etc.).

---

## 🗺 Roadmap

- [ ] Add authentication
- [ ] Add automated tests
- [ ] Add CI/CD pipeline
- [ ] Support additional vector store backends
- [ ] Add background task processing (e.g. Celery)
- [ ] Add monitoring/observability (Prometheus/Grafana)

---

## 📜 License

This project is licensed under the **Apache-2.0 License**. See the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Fares Ahmed**
GitHub: [@fares-ahmed7](https://github.com/fares-ahmed7)

---

⭐ If you found this project useful, consider giving it a star!
