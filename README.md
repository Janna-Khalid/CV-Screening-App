# 📄 CV Screening System - User Guide

## 🧭 Overview

The **CV Screening System** is an application designed to **automate the resume screening process** for job applications. It analyzes PDF resumes, extracts relevant information (candidate details, skills), and scores them against job requirements to determine suitable candidates.

---

## ✨ Features

- **Job Management**: Create and manage job postings with customizable skill requirements  
- **Automated CV Analysis**: Extract text from PDF resumes  
- **Skills Matching**: Automatically identify skills from resumes and match them with job requirements  
- **Candidate Scoring**: Score candidates based on matching mandatory and preferred skills  
- **Decision Support**: Automated accept/reject decisions based on configurable thresholds  
- **Results Export**: Export candidate analysis as CSV files  

---

## ⚙️ Prerequisites

- **Python 3.6+**

### Required Packages:

- `pandas`  
- `gradio`  
- `PyPDF2`  

### Optional Packages (for enhanced features):

- `spaCy` (with `en_core_web_sm` model) — for better name extraction  
- `PyMuPDF` (`fitz`) — for improved resume layout parsing  

---

## 🚀 How to Run in VS Code

### Step 1: Set Up Environment

1. Open **VS Code**
2. Install the **Python extension** (if not already installed)
3. Create a new folder for the project

### Step 2: Install Required Packages

Open a terminal in VS Code (`Terminal > New Terminal`) and run:

```bash
pip install pandas gradio PyPDF2
```

Optional packages (recommended for better results):

```bash
pip install spacy
python -m spacy download en_core_web_sm
pip install PyMuPDF
```
### Step 3: Create and Run the Application
1. Create a new Python file (e.g., cv_screening_app.py)
2. Copy all code from the notebook into this file
  - Make sure to format the notebook cells as valid Python code
  - Remove any Jupyter-specific or magic commands
3. Run the application:
Click the Play button (▶️) in the editor
Or run via terminal:

```bash
python cv_screening_app.py
```

**Alternatively**, you can run the Jupyter notebook directly:
1. Copy CV_Screening_System.ipynb into your project folder
2. Open the notebook in VS Code
3. Run all cells using the "Run All" button or manually run each cell

### Step 4: Access the Application
Once running, the app will be available at:
Local URL:

http://127.0.0.1:7861

> The URL is displayed in the terminal or notebook output.
---
### 🧑‍💼 Using the Application
✅ **Create a Job**
- Enter the **Job Title** and paste the full **Job Description**
- The system will automatically extract **mandatory** and **preferred** skills
- Click **"Create Job"**

📤 **Process Resumes**
- Select a job from the dropdown menu
- Upload PDF resumes using the file upload section
- Click **"Process Uploaded CVs"**

📊 **View Results**
- The table will show:
  - Candidate info
  - Skills extracted
  - Match scores

 - Candidates are automatically marked **ACCEPT** or **REJECT**
 - Use **"Refresh Candidates"** to update the table

📁 **Export Results**
- Click **"Export Candidates CSV"** to download a CSV file of the results
---
🗃️ **Database**

- The app uses `SQLite` to store data
- A file named `cv_screening.db` is created in the same directory
- This allows data to **persist between runs**
---
🛠️ **Troubleshooting**

❗ **Import errors?**
Make sure all required packages are installed.

📄 **Resume not processed correctly?**
Ensure the PDF is text-based (not a scanned image).

🚫 **App not starting?**
Check if port 7861 is already in use.

---

### 🎉 Happy Screening!
  
