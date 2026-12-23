# ResuMetric — Resume & Job Description Analyzer

**Live Demo:** [https://resumetric-resume-analyzer.onrender.com](https://resumetric-resume-analyzer.onrender.com)

**ResuMetric** is an interactive web application built with **Python**, **Gradio**, **`scikit-learn`**, **`PyPDF2`**, **`Matplotlib`**, and the **Groq API (`qwen/qwen3.8-27b`)**. It evaluates how closely a candidate's resume aligns with a target job description (JD) by combining deterministic skill-overlap and TF-IDF similarity scoring with structured AI feedback and bullet-point rewrites.

## Table of Contents
- [Problem Statement](#problem-statement)
- [How ResuMetric Solves It](#how-resumetric-solves-it)
- [Key Features](#key-features)
- [Scoring & Match Thresholds](#scoring--match-thresholds)
- [How It Works](#how-it-works)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Setup & Local Installation](#setup--local-installation)
- [Deployment (Render)](#deployment-render)
- [Usage Guide](#usage-guide)
- [Security & Notes](#security--notes)

## Problem Statement

Job seekers often struggle to tell how well their resume matches a specific job description—and relying purely on an LLM for match scores can feel inconsistent or vague. ResuMetric solves this by pairing a repeatable, mathematical baseline score with targeted LLM critique.

## How ResuMetric Solves It

- **Hybrid Scoring:** Combines skill-overlap analysis (`75%`) with TF-IDF cosine similarity (`25%`) using `scikit-learn` for a transparent, repeatable match score.
- **Skill Gap Extraction:** Categorizes detected skills into **Missing Target Skills** (present in JD, absent in resume) and **Extra / Bonus Skills** (present in resume, outside JD).
- **Visual Score Indicator:** Renders a `Matplotlib` horizontal score bar (`0–100%`) with color-coded match bands.
- **Targeted AI Critique:** Sends the target role, job description, and extracted resume text to Groq (`qwen/qwen3.8-27b`) to generate structured feedback and tailored bullet rewrites.

## Key Features

- **Resume & JD Input:** Upload a `.pdf` (parsed via `PyPDF2`) or `.txt` resume, optionally specify a **Target Role**, and paste the **Job Description**.
- **Curated Skill Alias Dictionary (`SKILL_ALIASES`):** Recognizes canonical skills and common aliases (such as `js`/`javascript`, `next.js`/`nextjs`, `sklearn`/`scikit-learn`, `postgres`/`postgresql`, `k8s`/`kubernetes`) using boundary-aware regular expressions.
- **Hybrid Weighted Match Score:**
  - **Skill-Overlap Score (`75%` weight):** Percentage of detected JD skills found in the resume.
  - **TF-IDF Cosine Similarity (`25%` weight):** Text similarity computed via `TfidfVectorizer(stop_words="english")` and `cosine_similarity`.
- **Visual Match Bar (`Matplotlib`):** Displays a compact horizontal progress bar for the weighted match score.
- **Structured AI Feedback (`qwen/qwen3.8-27b`):** Generates guidance across five sections:
  1. Overall Fit & ATS Readability
  2. Top Strengths
  3. Key Gaps & Missing Keywords
  4. Actionable Improvements
  5. Rewrite 3 Resume Bullet Points (strong action verbs + measurable impact placeholders)

## Scoring & Match Thresholds

$$\text{Weighted Match Score} = (0.75 \times \text{Skill Score}) + (0.25 \times \text{TF-IDF Score})$$

| Score Range | Status Label | Bar Color |
| :--- | :--- | :--- |
| `< 40%` | 🔴 Low Match | Red (`#E53935`) |
| `40% – 69.99%` | 🟡 Medium Match | Orange (`#FB8C00`) |
| `>= 70%` | 🟢 High Match | Green (`#4CAF50`) |

## How It Works

1. **Input Validation & Text Extraction:** Checks for a resume file (`.pdf` or `.txt`) and job description, then extracts text via `PyPDF2` or UTF-8 file reading.
2. **Skill & Similarity Calculation:** Extracts canonical skills from both texts using `SKILL_ALIASES`, computes skill overlap (`75%`) and TF-IDF cosine similarity (`25%`), and identifies missing and extra skills.
3. **Chart Generation:** Builds a horizontal `Matplotlib` bar chart (`figsize=(6, 0.9)`) showing the weighted match percentage.
4. **LLM Feedback Generation:** Calls Groq's chat completions API (`qwen/qwen3.8-27b`, `temperature=0.4`, `max_tokens=900`) using `GROQ_API_KEY` from the environment.
5. **Gradio UI Rendering:** Displays the match score summary, score bar chart, missing/extra skill lists, and AI feedback in the web interface.

## Tech Stack

- **UI Framework:** Gradio (`gr.Blocks`, `gr.Sidebar`, `gr.File`, `gr.Textbox`, `gr.Plot`, `gr.Markdown`)
- **Language:** Python
- **NLP & Similarity:** `scikit-learn` (`TfidfVectorizer`, `cosine_similarity`), Python `re`
- **PDF Parsing:** `PyPDF2`
- **Charting:** `Matplotlib`
- **LLM SDK & Config:** `groq`, `python-dotenv` (`load_dotenv`)
- **Deployment:** Render (binds to `0.0.0.0` and `PORT`)

## Project Structure

```text
resumetric-resume-analyzer/
├── resume.py          # Scoring engine, PDF/TXT extractor, Matplotlib chart, Groq client & Gradio UI
├── requirements.txt   # Python dependencies
├── .gitignore         # Ignores .env, .venv/, __pycache__/, and *.pyc
└── README.md          # Project documentation