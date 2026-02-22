# 🏦 AI Loan Pre-Screening System for Banks

![n8n](https://img.shields.io/badge/Built%20With-n8n-orange)
![Groq](https://img.shields.io/badge/LLM-Groq-blue)
![Automation](https://img.shields.io/badge/Automation-AI-green)

An AI-powered automated loan pre-screening workflow that extracts financial data from uploaded income documents and instantly approves or rejects applications.

---

## 📌 Table of Contents

- [Motivation](#-motivation)
- [Key Features](#-key-features)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation-steps)
- [Usage](#-usage-examples)
- [Configuration](#-configuration)
- [Workflow Architecture](#-workflow-architecture)
- [Roadmap](#-roadmap)
- [Contributing](#-contribution-guidelines)
- [License](#-license)
- [Author](#-author--contact)
- [Acknowledgements](#-acknowledgements)

---

## 🚀 Motivation

Banks traditionally verify income documents manually, which:

- Takes 15–20 minutes per applicant
- Requires human review
- Introduces bias
- Slows down customer response time
- Increases fraud exposure

This project automates income verification using AI, reducing manual screening effort by up to 70% while providing instant decisions.

---

## ✨ Key Features

- 📄 PDF income proof upload via Webhook
- 🤖 AI extraction of salary, company, and tenure using Groq LLM
- 📊 Automated eligibility decision logic
- 📁 Google Sheets integration as lightweight database
- 📧 Instant approval/rejection email notification
- 🛡 Fraud-resistant JSON parsing logic
- ⚡ Fully automated, zero human intervention workflow

---

Example flow:
Webhook → PDF Extract → Groq AI → Eligibility Check → Google Sheets → Gmail

---

## 🛠 Prerequisites

Before running this project, ensure you have:

- Self-hosted n8n (v2.7+ recommended)
- Groq API Key
- Google Account (for Sheets + Gmail integration)
- Postman or HTML form for testing webhook
- Node.js (if running n8n locally)
- Docker (optional)

---

## ⚙ Installation Steps

### 1️⃣ Clone Repository

git clone https://github.com/yourusername/ai-loan-pre-screening.git
cd ai-loan-pre-screening

### 2️⃣ Start n8n (Docker Example)

docker run -it --rm \
  -p 5678:5678 \
  -e N8N_BASIC_AUTH_ACTIVE=true \
  -e N8N_BASIC_AUTH_USER=admin \
  -e N8N_BASIC_AUTH_PASSWORD=password \
  n8nio/n8n

3️⃣ Import Workflow

Open n8n
Click "Import"
Upload provided workflow JSON file

4️⃣ Add Credentials

Configure:
Groq API (via HTTP Header Auth)
Google Sheets OAuth
Gmail OAuth

▶ Usage Examples
Submit Loan Application via Postman

POST to:
http://localhost:5678/webhook/loan-application

Body (form-data):

Key	        Type	Value
name	      Text	John Smith
email 	    Text	john@email.com
incomeProof	File	Upload PDF


Example AI Extraction Output
{
  "salary": 5000,
  "company": "ABC Corp",
  "tenure_months": 24
}

Eligibility Rules
salary > 3000
tenure_months >= 12

⚙ Configuration
Environment Variables
GROQ_API_KEY=your_groq_api_key
N8N_HOST=localhost
N8N_PORT=5678


Google Sheet Columns Required

| Name | Email | Salary | Company | Tenure | Status |

Ensure headers match exactly.

🧠 Workflow Architecture

Webhook (Upload PDF)
      ↓
PDF Extract
      ↓
Groq LLM (Salary Extraction)
      ↓
Set Node (Safe JSON Parsing)
      ↓
IF Node (Eligibility Rules)
      ↓
Google Sheets (Append Row)
      ↓
Gmail (Auto Notification)


🗺 Roadmap

 Fraud detection scoring
 Credit bureau API integration
 PostgreSQL database integration
 Risk scoring model
 Admin dashboard
 WhatsApp notification support
 Multi-document verification


🤝 Contribution Guidelines

Contributions are welcome!
