# 🤖 AI Job Application Automation System

An AI-powered job search automation workflow built with **n8n**, **Apify**, **Ollama**, and **Google Workspace**.

This project automates the tedious process of job searching by scraping LinkedIn jobs, evaluating how well they match a candidate's resume using a local Large Language Model (LLM), and storing qualified opportunities in Google Sheets.

---

## 🚀 Features

- 🔍 Scrape LinkedIn job listings automatically using Apify
- 📄 Read candidate resume directly from Google Docs
- 🤖 AI-powered resume-to-job matching using Ollama (Gemma 3:4B)
- 📊 Generate a match score for every job
- ✅ Determine whether the candidate is a good fit
- 🔄 Process all scraped jobs using n8n Loop Over Items
- 📁 Save qualified job opportunities to Google Sheets
- 💻 Run AI locally with Ollama (No OpenAI or Gemini API costs)

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| n8n | Workflow Automation |
| Ollama | Local LLM Runtime |
| Gemma 3:4B | Resume Matching AI Model |
| Apify | LinkedIn Job Scraping |
| Google Docs | Resume Storage |
| Google Sheets | Job Tracker |
| JavaScript | Data Processing |

---

## 📌 Workflow

```
Manual Trigger
       │
       ▼
Read Resume from Google Docs
       │
       ▼
Scrape LinkedIn Jobs (Apify)
       │
       ▼
Loop Over Each Job
       │
       ▼
AI Resume Relevance Check
       │
       ▼
Parse JSON Response
       │
       ▼
Is Candidate a Good Fit?
       │
 ┌─────┴──────────┐
 │                │
 ▼                ▼
Yes              No
 │                │
 ▼                ▼
Save to      Continue Loop
Google Sheet
```

---

## 📋 How It Works

### Step 1 — Read Resume

The workflow retrieves the candidate's resume from Google Docs.

---

### Step 2 — Scrape Jobs

Apify automatically scrapes LinkedIn job listings and collects information such as:

- Job Title
- Company Name
- Job Description
- Location
- Job URL

---

### Step 3 — Process Each Job

Using **Loop Over Items**, every scraped job is processed individually.

---

### Step 4 — AI Resume Matching

The job description and resume are sent to a locally running **Gemma 3:4B** model through Ollama.

The AI evaluates:

- Skills Match
- Experience Match
- Education Match
- Overall Relevance

Example AI Response:

```json
{
  "isGoodFit": true,
  "matchScore": 89,
  "reason": "The candidate's experience aligns well with the required skills and responsibilities."
}
```

---

### Step 5 — Decision

If:

```text
isGoodFit = true
```

the workflow stores the job in Google Sheets.

Otherwise, it skips the job and continues processing the remaining listings.

---

### Step 6 — Store Results

Qualified opportunities are automatically saved to Google Sheets.

Example:

| Company | Job Title | Match Score | Status |
|----------|-----------|------------|--------|
| OpenAI | AI Automation Engineer | 91 | Good Fit |
| Microsoft | AI Developer | 87 | Good Fit |

---


## 🤝 Contributing

Contributions, ideas, and feedback are always welcome.

If you'd like to improve this workflow, feel free to fork the repository and submit a pull request.

--

## ⭐ Support

If you found this project useful, consider giving it a **Star ⭐** on GitHub.

It helps others discover the project and motivates me to build more AI automation solutions.

---
