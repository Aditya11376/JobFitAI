# JobFitAI - AI Resume ATS Checker & Matching Engine

JobFitAI is an intelligent Applicant Tracking System (ATS) parsing and candidate evaluation engine powered by LLMs (Groq / `openai/gpt-oss-20b`) and Pydantic structured data schemas.

It extracts structured candidate profiles from resumes (PDF/DOCX) and analyzes job descriptions to perform multi-criteria semantic matching and calculate an accurate weighted ATS fit score.

---

## 🚀 Features

- **Multi-Format Resume Ingestion**: Supports `.pdf` (via `pypdf`) and `.docx` (via `python-docx`) documents.
- **Strict Structured Information Extraction**: Leverages Pydantic models to parse resumes into clean, validated JSON containing:
  - Technical skills (languages, frameworks, tools, platforms, soft skills)
  - Detailed projects with tech stacks and key features
  - Itemized work experience history (company, role, duration in months, responsibilities, technologies used)
  - Aggregate total experience calculation
  - Academic credentials and contact/social profiles
- **Job Description (JD) Parsing**: Automatically separates mandatory requirements from optional/preferred qualifications, experience thresholds, and key tools.
- **Semantic Multi-Criteria Matching**: Evaluates candidates beyond exact keyword matching by understanding synonyms and related technologies across 5 distinct dimensions:
  - Required Skills
  - Preferred Skills
  - Experience Alignment
  - Educational Qualifications
  - Project Relevance
- **Weighted Scoring Algorithm**: Generates an overall ATS match score (0–100%) with dynamic weight normalization for omitted or non-applicable criteria.

---

## 📊 Evaluation & Scoring Criteria

| Dimension | Weight | Description |
| :--- | :--- | :--- |
| **Required Skills** | **40%** | Mandatory skills specified in the JD compared against candidate skills, projects, and work history. |
| **Experience** | **20%** | Total relevant experience measured against the minimum required years. |
| **Preferred Skills** | **15%** | Desirable / optional skills that give the candidate an extra edge. |
| **Qualifications** | **15%** | Alignment with required degree level and relevant academic fields. |
| **Project Relevance** | **10%** | Demonstrated complexity, tech stack similarity, and relevance of past projects to job responsibilities. |

---

## 📁 Project Structure

```text
project1/
├── src/
│   └── project1/
│       └── __init__.py           # Package entry point
├── resume_ats_checker            # Step 1: Ingestion & structured JSON extraction script
├── resume_matching_engine        # Step 2: Semantic evaluation & ATS score calculation script
├── JD.txt                        # Target Job Description input file
├── hr_jd.json                    # Structured JSON output generated from JD.txt
├── pyproject.toml                # Project metadata & dependencies (uv compatible)
├── uv.lock                       # Lockfile for reproducible dependencies
├── .env                          # API keys and environment variables
└── README.md                     # Project documentation
```

---

## 🛠️ Prerequisites

- **Python**: `3.12` or higher
- **Package Manager**: [uv](https://github.com/astral-sh/uv) (recommended) or `pip`
- **Groq API Key**: Obtainable from the [Groq Console](https://console.groq.com)

---

## 📦 Installation & Setup

1. **Clone or navigate to the project directory**:
   ```bash
   cd C:\Users\iamad\padho_with_pratyush_course\week1\project1
   ```

2. **Create and activate a virtual environment**:
   Using `uv`:
   ```bash
   uv venv
   .venv\Scripts\activate
   ```
   Or using standard Python:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   ```

3. **Install dependencies**:
   Using `uv`:
   ```bash
   uv sync
   ```
   Or using `pip`:
   ```bash
   pip install groq pydantic email-validator pypdf python-docx python-dotenv
   ```

4. **Configure environment variables**:
   Create or edit the `.env` file in the root directory:
   ```env
   GROQ_API_KEY=your_groq_api_key_here
   ```

---

## 🖥️ Usage Workflow

### Step 1: Parse Resume & Job Description

1. Ensure your target job description is placed in `JD.txt`.
2. Run the ATS checker script:
   ```bash
   python resume_ats_checker
   ```
3. When prompted, enter the file path to the candidate's resume (e.g. `C:\path\to\resume.pdf` or `.docx`):
   ```text
   Enter your resume file path: path/to/candidate_resume.pdf
   ```
4. **Outputs generated**:
   - `<CandidateName>.json`: Structured profile containing skills, projects, academics, and experience.
   - `hr_jd.json`: Structured requirements extracted from `JD.txt`.

### Step 2: Run Matching Engine & Generate ATS Report

1. Open `resume_matching_engine` and verify the candidate JSON filename (e.g., `AdityaGupta.json`).
2. Run the matching engine:
   ```bash
   python resume_matching_engine
   ```
3. **Sample Output**:
   ```text
   ========== ATS REPORT ==========
   Candidate: Aditya Gupta
   Job: Python Backend Developer (Entry-Level)

   Detailed Evaluation:
   {
       "required_skills": {
           "score": 90,
           "matched": ["Python", "OOP", "REST APIs", "Git", "SQL"],
           "missing": ["Data Structures and Algorithms (explicit mention)"],
           "reason": "Strong demonstration in backend projects with Python, SQL, and REST APIs."
       },
       "preferred_skills": {
           "score": 80,
           "matched": ["FastAPI", "Docker"],
           "missing": ["Redis", "AWS"],
           "reason": "Has projects built with FastAPI and containerized using Docker."
       },
       "experience": {
           "score": 100,
           "reason": "Meets 0-1 years entry level requirement."
       },
       "qualifications": {
           "score": 100,
           "reason": "Holds relevant Bachelor's degree in Computer Science / IT."
       },
       "project_relevance": {
           "score": 85,
           "reason": "Projects highlight backend development and RESTful API integration."
       }
   }

   Overall ATS Match: 89.5 %
   ```

---

## 🔒 Security & Best Practices

- **API Keys**: Keep your `.env` file excluded from version control (listed in `.gitignore`).
- **Data Privacy**: Resume and candidate data are parsed and stored locally as JSON. Do not commit candidate-specific `.json` files to public repositories.

---

## 👤 Author

- **Aditya Gupta** ([iamaditya1.gupta@gmail.com](mailto:iamaditya1.gupta@gmail.com))
