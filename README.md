# Semantic POS & RAG Analytics Engine

## Project Description
This repository contains the architecture and implementation of a next-generation **Semantic Search Engine and Retrieval-Augmented Generation (RAG) Analytics Platform** tailored for inventory management and Point of Sale (POS) systems. 

Built with **FastAPI**, **LangChain**, and **PostgreSQL (`pgvector`)**, this engine bridges structured inventory relational databases with unstructured text/product data. It enables companies to perform hyper-accurate semantic lookups, forecast analysis, and execute complex business queries using natural language instead of traditional rigid SQL commands.

---

## Technical Stack
* **Backend Framework:** FastAPI (Asynchronous, High-Performance REST API)
* **LLM Orchestration:** LangChain (Chains, Document Loaders, and Prompt Templates)
* **Vector Database:** PostgreSQL with `pgvector` extension (Hybrid Relational & Vector Storage)
* **Embeddings Model:** OpenAI `text-embedding-3-small` / HuggingFace SentenceTransformers (Configurable)
* **Database Toolkit:** SQLAlchemy ORM / Alembic (Migrations)
* **Language & Validation:** Python 3.10+, Pydantic v2

---

## Core System Features & Architecture

### 1. Hybrid Relational-Vector Data Model
* **Unified Database Stack:** Leverages **PostgreSQL** to simultaneously store standard relational POS transactional data (prices, stock quantities, sales invoices) and their corresponding high-dimensional vector embeddings within the same database engine.
* **Vector Similarity Distance:** Employs optimized distance metrics (such as Cosine Similarity or Inverted File with Dot Product Index - IVFFlat) via `pgvector` to resolve natural language product lookups in milliseconds.

### 2. Semantic Inventory Search Pipeline
* **Context-Aware Retrieval:** Understands user intent. Searching for *"something warm for winter clothes"* goes beyond keyword matching to retrieve items like "Heavy Wool Jackets" or "Thermal Hoodies" based on descriptive text metadata.
* **Synonym & Typo Resilience:** Overcomes linguistic variations and misspellings by mapping inputs directly into a multi-dimensional mathematical latent space.

### 3. RAG Analytics Dashboard (Natural Language to Business Insights)
* **Insight Synthesis:** Allows managers to ask complex analytical questions like: *"Which eco-friendly products are low on stock but had high sales velocity this month?"*
* **Context-Rich Ingestion:** LangChain extracts historical sales data, appends it as contextual data inside the LLM system prompt, and outputs highly coherent, production-ready enterprise summaries.

---

## Software Architecture Blueprint

The micro-services architecture is compartmentalized into scalable, decoupled layers:

```text
├── app/
│   ├── api/            # FastAPI Routers & Endpoint Definitions
│   ├── core/           # Configuration files, security, and environment variables
│   ├── models/         # SQLAlchemy relational and vector database models
│   ├── schemas/        # Pydantic schemas for strict request/response data validation
│   ├── services/       # Core business logic
│   │   ├── ai_core.py  # LangChain pipelines, Embeddings generation, and LLM orchestration
│   │   └── database.py # PostgreSQL connections, vector indexing, and relational CRUD
│   └── main.py         # Application entry point and lifespan manager
```

---

## Proposed Installation, Deployment & Setup

To replicate this environment locally or prepare it for a cloud native environment, follow this operational checklist:

### 1. Clone & Enter Environment Workspace
```bash
git clone https://github.com
cd Semantic-POS-RAG-Analytics-
```

### 2. Install Project Dependencies
```bash
pip install fastapi uvicorn langchain pgvector psycopg2-binary pydantic sqlalchemy
```

### 3. PostgreSQL Vector Environment Configuration
Ensure you have a PostgreSQL instance running with the `pgvector` extension enabled. You can spin up a production-ready container instantly using Docker:
```bash
docker run --name semantic-pos-db -e POSTGRES_PASSWORD=mysecretpassword -p 5432:6432 -d ankane/pgvector
```

### 4. Vector Extension Activation
Connect to your database instance and run the following command to register the vector engine data types:
```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

### 5. Launch the Asynchronous Gateway
Execute the FastAPI development server to spin up the local Swagger documentation:
```bash
uvicorn app.main:app --reload
```
Once the service is active, navigate to `http://127.0.0` to access interactive API testing interfaces.
