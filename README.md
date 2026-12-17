# 🇮🇳 IS-SPEC AI

### AI-Powered Indian Standards Recommendation & Compliance Assistant

**Intelligent Standards Discovery for Procurement and Compliance**

## 📌 Overview

IS-SPEC AI is an intelligent recommendation platform designed to help organizations, procurement teams, engineers, and businesses identify relevant Indian Standards (IS) based on their technical requirements and tender documents.

The platform combines Artificial Intelligence, Natural Language Processing (NLP), semantic search, vector embeddings, and hybrid retrieval to generate relevant and explainable standard recommendations.

## 🎯 Problem Statement

Identifying appropriate Indian Standards manually is a complex and time-consuming process. Procurement teams often face difficulties in understanding technical specifications, identifying applicable standards, checking amendments, and evaluating regulatory requirements.

IS-SPEC AI simplifies this process through an intelligent, automated recommendation system.

## 💡 Proposed Solution

IS-SPEC AI analyzes user requirements and uploaded tender documents, extracts relevant technical information, and recommends applicable Indian Standards using AI-powered semantic search and a structured compliance validation pipeline.

## ✨ Key Features

- 🤖 AI-powered Indian Standards recommendations
- 🔍 Semantic and keyword-based search
- 📄 PDF and tender document processing
- 🧠 Natural Language Processing (NLP)
- 📊 Vector-based similarity matching
- ⚡ Automated technical requirement extraction
- 🔗 Related standards discovery
- 📋 Standard version and amendment information
- 🛡️ Certification and regulatory information
- 🏛️ Quality Control Order (QCO) information
- 💡 Explainable recommendation results
- 📱 Responsive and user-friendly interface

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | Next.js, React.js, TypeScript |
| UI Design | Tailwind CSS, Shadcn UI, Lucide Icons |
| Backend | Python, FastAPI, Uvicorn |
| Database | PostgreSQL |
| Vector Database Extension | pgvector |
| Artificial Intelligence | Sentence Transformers |
| AI Framework | PyTorch, Hugging Face Transformers |
| Search Technology | Semantic Search, Hybrid Search |
| Machine Learning | Scikit-learn, NumPy, Pandas |
| PDF Processing | PyMuPDF |
| ORM | SQLAlchemy |
| API | REST API |
| Containerization | Docker |
| Frontend Deployment | Vercel |
| Backend Deployment | AWS EC2 |
| Version Control | Git and GitHub |

## 🧠 Artificial Intelligence Implementation

IS-SPEC AI uses a pretrained Sentence Transformer model to convert textual procurement requirements and Indian Standards descriptions into numerical vector embeddings.

**AI Model:** `intfloat/multilingual-e5-small`

The AI recommendation process includes:

1. Natural language input processing.
2. Technical requirement extraction.
3. Vector embedding generation.
4. Semantic similarity calculation.
5. Hybrid candidate retrieval.
6. Candidate ranking and requirement matching.
7. Related standards discovery.
8. Recommendation explanation generation.

The system uses a pretrained AI model rather than training a new large language model from scratch.

## 🔄 System Workflow

User Requirement / Tender Document

↓

Text and Document Processing

↓

Technical Requirement Extraction

↓

AI Vector Embedding Generation

↓

Semantic and Keyword Search

↓

Candidate Retrieval and Ranking

↓

Related Standards Discovery

↓

Version and Regulatory Information

↓

Explainable Recommendations

↓

Human Review

## 🏗️ System Architecture

The application follows a modular client-server architecture.

- **Presentation Layer:** Next.js and React-based user interface.
- **Application Layer:** FastAPI backend and REST API services.
- **AI Layer:** Sentence Transformers, NLP, embeddings, and hybrid search.
- **Database Layer:** PostgreSQL with pgvector extension.
- **Deployment Layer:** Vercel, AWS EC2, and Docker.

## 📁 Project Structure

    indianstandards/
    │
    ├── backend/
    │   ├── app/
    │   │   ├── models/
    │   │   ├── routes/
    │   │   ├── services/
    │   │   ├── database.py
    │   │   └── main.py
    │   ├── generate_embeddings.py
    │   ├── seed_cement_standards.py
    │   ├── seed_transformer_standards.py
    │   ├── seed_transformer_relationships.py
    │   ├── requirements.txt
    │   ├── Dockerfile
    │   └── .env
    │
    ├── frontend/
    │   ├── app/
    │   ├── components/
    │   ├── lib/
    │   ├── public/
    │   ├── package.json
    │   ├── next.config.mjs
    │   └── tsconfig.json
    │
    └── README.md

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.11
- Node.js
- npm
- Docker Desktop
- PostgreSQL with pgvector
- Git

### 1. Clone the Repository

    git clone <your-github-repository-url>
    cd indianstandards

### 2. Backend Installation

    cd backend
    python -m venv venv
    .\venv\Scripts\Activate.ps1
    python -m pip install -r requirements.txt

### 3. Database Setup

For a fresh installation, create a PostgreSQL container with pgvector support.

    docker run --name indian-standards-db -e POSTGRES_PASSWORD=YOUR_PASSWORD -e POSTGRES_DB=indian_standards -p 5433:5432 -d pgvector/pgvector:pg18-trixie

If the database container already exists, start it instead.

    docker start indian-standards-db

Connect to PostgreSQL:

    docker exec -it indian-standards-db psql -U postgres -d indian_standards

Enable the pgvector extension:

    CREATE EXTENSION IF NOT EXISTS vector;

### 4. Environment Variables

Create or update the `.env` file inside the backend directory.

    DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@127.0.0.1:5433/indian_standards

Replace `YOUR_PASSWORD` with your PostgreSQL password. URL-encode special characters if required.

Never upload database credentials or sensitive environment variables to GitHub.

### 5. Run the Backend

    cd backend
    $env:USE_TF="0"
    $env:USE_TORCH="1"
    python -m uvicorn app.main:app --reload --port 8000

Backend URL:

http://localhost:8000

Swagger API Documentation:

http://localhost:8000/docs

### 6. Generate Database Embeddings

For a fresh database, populate the required standards using the relevant seed scripts before generating embeddings.

    python generate_embeddings.py

Existing databases containing standards and embeddings do not require unnecessary reseeding.

### 7. Frontend Installation

Open a new terminal from the project root.

    cd frontend
    npm install

For local development, update the backend destinations in `next.config.mjs` to use `http://127.0.0.1:8000` instead of the deployed backend address.

### 8. Run the Frontend

    npm run dev

Frontend URL:

http://localhost:3000

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | / | Backend status |
| GET | /api/health | API health check |
| GET | /api/db-test | Database connectivity test |
| POST | /api/recommend/ | Generate standard recommendations |
| POST | /api/upload/pdf/recommend | Generate recommendations from PDF documents |

Additional APIs for standards, relationships, versions, amendments, certifications, and Quality Control Orders are available through Swagger documentation.

## 🌐 Deployment

The application uses a distributed deployment architecture:

- **Frontend:** Vercel
- **Backend:** AWS EC2
- **Database:** PostgreSQL with pgvector
- **Containerization:** Docker

### Live Project

https://indianstandards.vercel.app/

The live application requires an active backend server and database connection to generate recommendations.

## 📚 Use Cases

- Government procurement
- Tender document analysis
- Industrial procurement
- Manufacturing industries
- Electrical equipment procurement
- Construction and cement industries
- Quality assurance
- Standards discovery
- Regulatory compliance assistance

## 🚀 Future Enhancements

- Multilingual voice-based search
- OCR-based scanned document processing
- Automated standards database updates
- Advanced AI-powered compliance reports
- Integration with official BIS data sources
- Personalized recommendation dashboards
- Expanded industrial standards coverage
- Real-time regulatory updates

## 🔐 Security and Privacy

- Environment-based database configuration
- Backend API-based database access
- Secure management of database credentials
- Separation of frontend and backend services
- Controlled access to production infrastructure

## ⚠️ Disclaimer

IS-SPEC AI is an intelligent standards discovery and compliance assistance platform. Recommendations are intended for informational and decision-support purposes.

Users should verify applicable standards, amendments, certifications, and regulatory requirements with the official Bureau of Indian Standards (BIS) before making procurement or compliance decisions.

## 👩‍💻 Developer

**Sanya Gupta**

B.Tech – Computer Science and Engineering

Interests: Artificial Intelligence, Machine Learning, Data Science and Full-Stack Development.

## 🤝 Contributions

Contributions, suggestions, feature requests, and improvements are welcome.

## ⭐ Support

If you find this project useful, consider giving the repository a star on GitHub.

---

**IS-SPEC AI — Simplifying Standards, Empowering Compliance.**

Made with ❤️ using Artificial Intelligence and Modern Web Technologies.
