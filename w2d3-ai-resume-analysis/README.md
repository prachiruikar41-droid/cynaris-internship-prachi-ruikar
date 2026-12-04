# AI Resume Analyzer

An AI-powered resume analysis application integrated with Frappe HRMS Job Applicant module.

## Features
- Extract text from uploaded PDF resumes using PyPDF.
- Generate AI-powered resume summaries.
- Groq as the primary AI provider.
- OpenRouter as automatic fallback if Groq fails.
- Save generated summaries in the Job Applicant record.
- Display summaries in the Job Applicant form.
- Validate PDF attachments.
- Handle API errors and log failures.

## Technology Stack
- Python
- JavaScript
- Frappe Framework v15
- Frappe HRMS
- PyPDF
- Requests
- Groq API
- OpenRouter API
- Railway

## Project Structure
```text
w2d3-ai-resume-analysis/
├── backend/
│   └── resume_analyzer.py
├── frontend/
│   └── job_applicant.js
├── docs/
│   ├── cia-logs/
│   │   └── interaction-log.md
│   └── testing.md
├── frappe_app/
│   ├── README.md
│   ├── requirements.txt
│   └── resume_analyzer/
│       ├── ai_resume_analyzer/api.py
│       ├── hooks.py
│       └── public/js/job_applicant.js
└── README.md
```

## How It Works
1. Open a saved Job Applicant record.
2. Upload a PDF resume.
3. Click Generate AI Resume Summary.
4. The backend extracts resume text.
5. Groq generates the summary.
6. OpenRouter is used if Groq fails.
7. The summary is saved in the Job Applicant record.

## API Configuration
Configure these keys in Frappe site configuration:
- groq_api_key
- openrouter_api_key
- groq_model (optional)
- openrouter_model (optional)

Default models:
- Groq: llama-3.3-70b-versatile
- OpenRouter: openai/gpt-oss-20b:free

Never commit API keys or passwords to GitHub.

## Installation
From an existing Frappe Bench directory:

```bash
bench get-app /path/to/frappe_app
bench --site your-site.local install-app resume_analyzer
bench build --app resume_analyzer
bench clear-cache
```

Frappe HRMS must be installed before using the Job Applicant integration.

## Testing
See [docs/testing.md](docs/testing.md) for test cases.

Documented tests:
- Groq summary generation: PASS
- OpenRouter fallback: PASS
- Missing resume validation: PASS
- Invalid file format validation: PASS
- Summary persistence after refresh: PASS

## Deployment
See the repository's [DEPLOYMENT.md](../../DEPLOYMENT.md).

Railway deployment is currently under troubleshooting. The application URL is not yet verified as operational.

## Developer
Prachi Ruikar

Cynaris Solutions – Full Stack Development Internship
