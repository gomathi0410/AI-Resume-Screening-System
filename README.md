# AI Resume Screening System

An AI-powered Resume Screening System built using Python, Flask, NLP, and Machine Learning techniques.  
This application helps recruiters automatically analyze resumes, extract skills, compare them with a job description, and rank candidates based on matching scores.

---

- Upload multiple PDF resumes
- Extract candidate details automatically
- Skill extraction using NLP
- TF-IDF similarity matching
- Resume ranking system
- Candidate shortlisting
- Interactive UI with score visualization
- Automatic skill gap detection

---

# Technologies Used

- Python
- Flask
- Scikit-learn
- PDFPlumber
- HTML/CSS
- NLP (Natural Language Processing)

---

# Project Structure

AI_Resume_Screener/

├── app.py  
├── screener.py  
├── uploads/  

└── templates/  
  ├── index.html  
  └── results.html  

---

# Installation

## 1. Clone or Download Project

Place all project files inside one folder.

---

## 2. Install Required Packages

Open terminal inside project folder and run:

pip install flask pdfplumber scikit-learn numpy

---

# How to Run

Run the Flask application:

python app.py

You will see:

Running on http://127.0.0.1:5000

Open browser and visit:

http://localhost:5000

---

# Usage

1. Enter Job Description
2. Upload PDF resumes
3. Click Screen
4. View ranked candidates and matching scores

---

# Output Features

- Candidate Ranking
- Resume Match Percentage
- Skill Match Analysis
- Missing Skills Detection
- Resume Text Preview
- Shortlisted Candidates

---

# Machine Learning Logic

The system uses:

- TF-IDF Vectorization
- Cosine Similarity
- Keyword-based Skill Extraction

Final Score Formula:

Final Score = (60% TF-IDF Score) + (40% Skill Match Score)

---

# Supported Resume Format

- PDF only

---

# Future Enhancements

- OCR support
- AI-based semantic matching
- Database integration
- Admin dashboard
- Email notifications
- Cloud deployment

---

# Author

Gomathi E
B.Sc Computer Science  

