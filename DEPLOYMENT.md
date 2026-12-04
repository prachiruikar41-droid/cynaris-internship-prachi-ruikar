# AI Resume Analyzer – Deployment Guide

## 1. Project Overview

AI Resume Analyzer is a Frappe v15 application integrated with Frappe HRMS. It extracts text from uploaded PDF resumes and generates AI-powered candidate summaries.

## 2. Technology Stack

- Frappe Framework v15
- Frappe HRMS
- Python
- JavaScript
- MariaDB
- Redis
- PyPDF
- Requests
- Groq API
- OpenRouter API
- Docker
- Railway

## 3. Application Location

Custom Frappe app:

`w2d3-ai-resume-analysis/frappe_app/`

App name: `resume_analyzer`

## 4. Required Services

The Frappe deployment requires:

- Frappe web application
- MariaDB database
- Redis cache and queue
- Background worker
- Scheduler
- Socket.IO service

## 5. Environment and API Configuration

Configure database connection details, Redis URLs, Frappe site settings, and administrator credentials in the deployment environment.

Configure AI provider keys in Frappe site configuration:

- `groq_api_key`
- `openrouter_api_key`
- `groq_model` (optional)
- `openrouter_model` (optional)

Never commit passwords, API keys, or private credentials to GitHub.

## 6. Application Installation

From an existing Frappe Bench directory:

    bench get-app /path/to/frappe_app
    bench --site your-site.local install-app resume_analyzer
    bench build --app resume_analyzer
    bench clear-cache

Frappe HRMS must also be installed.

## 7. Railway Deployment

The application has been configured and tested in a Railway environment.

Current deployment status: Troubleshooting.

The Railway application URL is returning HTTP 502 and is not currently verified as operational.

## 8. Application Testing

1. Open the Frappe site.
2. Open the Job Applicant form.
3. Upload a PDF resume.
4. Click Generate AI Resume Summary.
5. Verify that the summary is generated and saved.
6. Refresh the record and verify summary persistence.

See `w2d3-ai-resume-analysis/docs/testing.md` for documented test results.

## 9. Security

- Keep API keys and database credentials private.
- Store secrets in environment variables or Frappe site configuration.
- Do not commit secrets to GitHub.

## 10. Developer

Prachi Ruikar

Cynaris Solutions – Full Stack Development Internship
