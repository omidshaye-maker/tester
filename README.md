# noahS
# PermitAI

AI-powered building permit pre-evaluation tool for California.

Upload building plans → get an approval likelihood score and detailed code compliance issues before submitting to the city.

---

## 🚀 Core Features

- Upload DWG, DXF, or PDF building plans  
- Extract dimensions, annotations, and layout data  
- Compare against California Building Code + local zoning  
- AI-powered evaluation using Claude  
- Structured output:
  - Approval likelihood score
  - Critical issues
  - Minor issues
  - Compliant items
  - Missing information

---

## 🧠 How It Works

1. User uploads plans + selects jurisdiction  
2. Files are parsed:
   - DXF/DWG → structured JSON + rendered image  
   - PDF → text extraction + manual dimension input  
3. Relevant building + zoning codes are retrieved from vector store  
4. Data is sent to Claude for evaluation  
5. Structured JSON response is returned and displayed in dashboard  

---

## 🛠 Tech Stack

Frontend
- React + Vite  

Backend
- FastAPI (Python)  

Database
- PostgreSQL  

Storage
- Supabase  

Vector Store
- Chroma  

AI
- Claude (Anthropic API)  

CAD Parsing
- ezdxf  

---

## 📁 Project Structure

permitai/ ├── frontend/ │   ├── src/ │   │   ├── pages/ │   │   │   ├── Upload.jsx │   │   │   ├── Results.jsx │   │   │   └── Dashboard.jsx │   │   ├── components/ │   │   │   ├── ApprovalGauge.jsx │   │   │   ├── IssueCard.jsx │   │   │   └── RevisionCompare.jsx │   │   └── main.jsx │   └── index.html ├── backend/ │   ├── main.py │   ├── routes/ │   │   ├── upload.py │   │   ├── evaluate.py │   │   └── projects.py │   ├── services/ │   │   ├── pdf_parser.py │   │   ├── vector_store.py │   │   ├── claude_engine.py │   │   └── report_generator.py │   ├── models/ │   │   └── schemas.py │   ├── db/ │   │   ├── database.py │   │   └── migrations/ │   ├── data/ │   │   └── codes/ │   └── seed_codes.py ├── CONTEXT.md ├── .env.example └── requirements.txt

---

## ⚙️ Setup

### 1. Clone the repo
git clone <your-repo-url> cd permitai

### 2. Backend setup
cd backend python -m venv venv source venv/bin/activate   # Mac/Linux pip install -r requirements.txt

### 3. Frontend setup
cd ../frontend npm install

### 4. Environment Variables

Create a .env file in /backend:

ANTHROPIC_API_KEY= SUPABASE_URL= SUPABASE_KEY= DATABASE_URL=postgresql://user:password@localhost:5432/permitai CHROMA_PERSIST_DIR=./chroma_db

---

### 5. Run the app

Backend
cd backend uvicorn main:app --reload

Frontend
cd frontend npm run dev

---

## 🧪 Development Workflow (IMPORTANT)

- Build one feature at a time
- Always describe implementation plan before coding
- Test components in isolation:
  - test_eval.py (Claude)
  - test_retrieval.py (vector store)
- Paste full stack traces when debugging (no summaries)
- Keep dependencies pinned
- Keep CONTEXT.md updated

---

## 📊 Database Schema

- projects — id, name, address, jurisdiction, created_at  
- plans — id, project_id, version, file_url, parsed_text, dimensions_json, uploaded_at  
- evaluations — id, plan_id, approval_likelihood, issues, summary  
- code_documents — id, jurisdiction, chunk_text, embedding_id  

---

## ⚠️ Known Limitations (v1)

- PDF files do not reliably contain structured dimension data  
- Manual dimension entry is required for PDFs  
- Some data is not publicly accessible:
  - HOA rules  
  - Utility constraints  
  - Prior permit history  

---

## 📚 Full Project Context

👉 IMPORTANT: Read CONTEXT.md before making architectural decisions.

It contains:
- Full system design  
- CAD parsing pipeline  
- Code ingestion strategy  
- Claude prompt structure  
- Expansion roadmap  

---

## 🎯 Goal

Reduce permit approval delays by catching 70–80% of rejection issues before submission, saving weeks to months per project.

--
