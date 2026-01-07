## HustleAI — AI Job Matching & Resume Generation Platform

**Role:** Backend-oriented Full Stack Engineer

**Description:**  
Built a full-stack platform that matches candidates to jobs using semantic similarity and generates resumes and cover letters using LLMs.

**Tech Stack:**  
- Backend: Python, FastAPI, MongoDB  
- Frontend: Next.js  
- AI/ML: Sentence-BERT (all-MiniLM-L6-v2), LLMs  
- Infra: API-first, container-ready

**Key Responsibilities:**  
- Designed and implemented REST APIs for job–candidate matching  
- Built a Next.js frontend to consume backend APIs  
- Integrated Sentence-BERT for semantic job matching  
- Integrated LLMs for dynamic resume and cover letter generation  
- Implemented ranking logic using cosine similarity  
- Managed MongoDB persistence and data access  
- Structured system with clear API, service, ML, and utility layers  

**Key Engineering Decisions:**  
- Backend-first architecture with frontend as a consumer  
- Singleton ML model loading to reduce inference overhead  
- Modular ML pipeline separating embeddings and LLM usage  
- Environment-based configuration for deployment flexibility  

**Core APIs:**  
- `GET /api/v1/jobmatches/{user_id}`  
- `POST /api/v1/generate/resume`  
- `POST /api/v1/generate/cover-letter`

**Outcome:**  
Demonstrates end-to-end system ownership, backend-heavy full-stack development, ML + LLM integration, and production-oriented design.
