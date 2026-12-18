# 🐍 SobanPy – Python Error Detector & AI Explanation Tool

SobanPy is an AI-powered Python error detection and explanation tool built with Python, Streamlit, and the Google Gemini API. It helps beginner programmers understand Python errors through code analysis and beginner-friendly AI explanations.

## 🎯 Problem Statement

Python beginners can find technical error messages difficult to understand. SobanPy aims to make debugging more approachable by identifying errors and explaining what went wrong, why it happened, and how to fix it.

## ✨ Features

- 🔍 Detects Python syntax errors and runtime exceptions.
- 📍 Displays the error line number when available.
- 📝 Shows the original Python error message.
- 🤖 Uses Gemini AI to explain detected errors in simple language.
- 💡 Provides a small corrected-code example.
- 🖥️ Offers an interactive Streamlit interface for desktop and mobile browsers.
- 🔐 Loads the Gemini API key from an environment variable.

## 🌟 How SobanPy Analyzes Code

1. The user enters Python code in the application.
2. SobanPy compiles the code to check for syntax errors.
3. If compilation succeeds, SobanPy executes the code to identify runtime exceptions.
4. The detected error type, message, and line number are sent to Gemini for an explanation.
5. Gemini returns a concise explanation and a corrected-code example.

> **Safety note:** SobanPy executes submitted code to detect runtime errors. It is not a sandbox. Only analyze code you trust, and do not expose an untrusted, publicly accessible deployment without adding appropriate isolation.

## 🛠️ Technologies Used

- Python
- Streamlit
- Google Gemini API
- Google GenAI SDK
- Python compilation and traceback tools
- python-dotenv

## 🤖 AI Integration & Prompt Design

SobanPy uses the Google GenAI SDK to send detected error details to the Gemini API. A structured prompt guides Gemini to explain the error, its cause, a possible fix, and a small example in simple English.

## 📚 Learning Outcomes

This project applies concepts in Python programming, error handling, code analysis, API integration, generative AI, prompt design, Streamlit development, and environment-variable management.

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/soban-tech/SobanPy.git
cd SobanPy
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure your Gemini API key

Create a `.env` file in the project directory and add your API key:

```env
GEMINI_API_KEY=your_api_key_here
```

Never commit or upload your actual API key to a public repository.

### 4. Start the application

```bash
streamlit run app.py
```

## 🎓 Project Purpose

SobanPy was developed as a practical application of Python programming and generative AI. Its goal is to help beginners understand programming errors, improve their debugging skills, and learn Python more effectively.

## 👨‍💻 Developer

**Muhammad Soban**  
BS Software Engineering Student  
NFC Institute of Engineering and Technology, Multan

## 🔗 Project Repository

[GitHub: soban-tech/SobanPy](https://github.com/soban-tech/SobanPy)

## 📌 Project Category

Artificial Intelligence · Python · Educational Technology · Generative AI
