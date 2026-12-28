# 🎯 AI-Powered ATS Resume Analyzer

An intelligent Resume Analyzer that evaluates resumes against Applicant Tracking System (ATS) criteria, identifies skill gaps, matches resumes with job descriptions, and provides actionable feedback to improve job application success.

## 🚀 Overview

The **AI-Powered ATS Resume Analyzer** is a full-stack application designed to help job seekers understand how well their resumes align with Applicant Tracking Systems (ATS).

Users can upload their resumes, optionally provide a job description, and receive detailed analysis, including an ATS compatibility score, keyword matching, skill validation, improvement suggestions, and downloadable PDF reports.

The application combines Natural Language Processing (NLP), Machine Learning, and AI-powered analysis to provide meaningful resume insights.

## ✨ Key Features

- **ATS Resume Scoring:** Evaluates resumes using multiple scoring components.
- **Resume Parsing:** Extracts information from PDF and DOCX resumes.
- **Job Description Matching:** Compares resumes with job descriptions using keyword matching and semantic similarity.
- **Skill Gap Analysis:** Identifies matched and missing skills and keywords.
- **Skill Validation:** Provides insights into validated and unvalidated skills.
- **AI-Powered Feedback:** Generates actionable recommendations for resume improvement.
- **User Authentication:** Supports email/password authentication and Google OAuth through Supabase.
- **Analysis History:** Stores and retrieves users' previous resume analyses.
- **PDF Report Generation:** Generates downloadable resume analysis reports.
- **Responsive Interface:** Provides an interactive dashboard using Streamlit.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | Streamlit, Python |
| Backend | FastAPI, Uvicorn |
| Programming Language | Python |
| NLP | spaCy |
| Machine Learning | Sentence Transformers, NumPy |
| Semantic Similarity | all-MiniLM-L6-v2 |
| AI Integration | Groq |
| Database | Supabase |
| Authentication | Supabase Auth, JWT |
| API Communication | REST API, HTTPX, Requests |
| Resume Parsing | PDFPlumber, PyPDF2, python-docx |
| PDF Generation | WeasyPrint, Jinja2 |
| Version Control | Git, GitHub |

## 🏗️ Project Architecture

```text
RESUME_ATS_SCORE/
│
├── Backend/
│   ├── API/
│   │   ├── auth.py
│   │   └── routes.py
│   │
│   ├── core/
│   │   └── config.py
│   │
│   ├── database/
│   │   └── supabase_db.py
│   │
│   ├── models/
│   │   └── schemas.py
│   │
│   ├── services/
│   │   ├── ats_scorer.py
│   │   ├── feedback_engine.py
│   │   ├── groq_parser.py
│   │   ├── jd_matcher.py
│   │   ├── recommendation_engine.py
│   │   ├── resume_analyzer.py
│   │   ├── resume_parser.py
│   │   ├── report_generator.py
│   │   └── pdf_export.py
│   │
│   ├── utils/
│   └── main.py
│
├── frontend/
│   ├── assets/
│   ├── components/
│   ├── services/
│   │   ├── api_client.py
│   │   └── supabase_client.py
│   │
│   ├── views/
│   │   ├── landing.py
│   │   ├── scorer.py
│   │   ├── history.py
│   │   └── resources.py
│   │
│   └── streamlit_app.py
│
├── jupyter notebooks/
│
├── .gitignore
├── README.md
└── requirements.txt
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/AnubhavYadav7983/RESUME_ATS_SCORE.git

cd RESUME_ATS_SCORE
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Download the spaCy Language Model

```bash
python -m spacy download en_core_web_md
```

### 5. Configure Environment Variables

Create a `.env` file in the project root directory.

```env
# Supabase Configuration
SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_supabase_secret_key
SUPABASE_ANON_KEY=your_supabase_publishable_or_anon_key

# Authentication
SUPABASE_JWT_SECRET=your_supabase_jwt_secret

# Groq API
GROQ_API_KEY=your_groq_api_key
```

**Important:** Replace the placeholder values with your actual credentials. Never upload your `.env` file or expose secret API keys on GitHub.

### 6. Run the Backend (FastAPI)

Open the first terminal:

```bash
python -m uvicorn Backend.main:app --reload
```

Backend URL:

```text
http://127.0.0.1:8000
```

API Documentation:

```text
http://127.0.0.1:8000/docs
```

### 7. Run the Frontend (Streamlit)

Open a second terminal:

```bash
streamlit run frontend/streamlit_app.py
```

Frontend URL:

```text
http://localhost:8501
```

**Note:** Run both frontend and backend simultaneously. Configure the Supabase project and required authentication settings before using authentication-dependent features.

## 🔗 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/analyze-resume` | Analyze uploaded resume |
| GET | `/api/v1/health` | Check backend health |
| GET | `/api/v1/history` | Retrieve analysis history |
| DELETE | `/api/v1/history/{id}` | Delete history entry |
| POST | `/api/v1/generate-pdf` | Generate PDF report |
| GET | `/api/v1/history/{id}/pdf` | Download historical report |

## 📊 ATS Scoring Components

The application evaluates resumes using the following configured scoring weights:

| Component | Weight |
|---|---:|
| Formatting | 20% |
| Keywords | 25% |
| Content | 25% |
| Skill Validation | 15% |
| ATS Compatibility | 15% |
| **Total** | **100%** |

## 🔄 Application Workflow

1. User creates an account or signs in.
2. User uploads a resume in PDF or DOCX format.
3. User optionally enters a job description.
4. Backend extracts resume text and processes it.
5. NLP and ML models analyze resume content.
6. The system calculates ATS scores and evaluates job-description relevance.
7. The application generates feedback and recommendations.
8. Analysis results can be saved and viewed in history.
9. Users can generate downloadable PDF reports.

## 🔐 Security

- Environment variables are used for sensitive configuration.
- Supabase handles user authentication.
- JWT tokens are verified by the FastAPI backend.
- User-specific analysis history is associated with authenticated user IDs.
- API credentials should never be committed to version control.

## 🚧 Future Improvements

- Improve resume scoring accuracy with additional evaluation techniques.
- Add more advanced job-role recommendations.
- Enhance resume section detection and extraction.
- Add additional resume templates and optimization suggestions.
- Improve deployment and production monitoring.

## 👨‍💻 Developer

**Anubhav Yadav**

B.Tech Artificial Intelligence Student | Aspiring AI/ML Engineer

- GitHub: [AnubhavYadav7983](https://github.com/AnubhavYadav7983)
- Project Repository: [AI-Powered ATS Resume Analyzer](https://github.com/AnubhavYadav7983/RESUME_ATS_SCORE)

---

⭐ If you find this project useful, consider giving it a star!

**Built with Python, Machine Learning, NLP, FastAPI, Streamlit and Supabase.**
