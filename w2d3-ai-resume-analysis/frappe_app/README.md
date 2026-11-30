# AI Resume Analyzer – Frappe App

An AI-powered resume analysis application integrated with the Frappe HRMS Job Applicant module.

## Features

- Extract resume text from PDF files using PyPDF.
- Generate AI-powered candidate summaries.
- Use Groq as the primary AI provider.
- Automatically use OpenRouter if Groq fails.
- Save generated summaries in the Job Applicant record.
- Validate uploaded PDF files.
- Log errors for troubleshooting.

## Requirements

- Frappe Framework v15
- Frappe HRMS
- Python 3.10 or later
- PyPDF
- Requests
- Groq API key and/or OpenRouter API key

## Installation

From your Frappe Bench directory:

    bench get-app /path/to/frappe_app
    bench --site your-site.local install-app resume_analyzer
    bench build --app resume_analyzer
    bench clear-cache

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

## Usage

1. Open a saved Job Applicant record.
2. Upload a PDF resume.
3. Click Generate AI Resume Summary.
4. Wait for AI analysis.
5. Review the generated summary in the Job Applicant form.

## Dependencies

- pypdf>=5.0.0
- requests>=2.31.0

## License

MIT
