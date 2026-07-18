# 📘 Intelligent PDF RAG Assistant

A Streamlit-based Retrieval-Augmented Generation (RAG) application that lets you upload digital or scanned PDF files and chat with them using the Groq API (`llama-3.1-8b-instant`).

## ✨ Features
- **PDF Upload**: Supports digital PDFs and scanned documents.
- **OCR Support**: Falls back to Tesseract OCR automatically when no digital text is found on a page.
- **Local Embedding Indexing**: Chunks document text and creates a local vector database using `BAAI/bge-small-en-v1.5` embeddings and FAISS.
- **Interactive Chat Interface**: Maintains conversation history within the session.

---

## 🛠️ Prerequisites & Setup

### 1. Python
- Python **3.12.x** is recommended.

### 2. Tesseract OCR (Required for Scanned PDFs)
- **Windows Setup**:
  1. Download the Windows setup installer from [UB-Mannheim Tesseract Wiki](https://github.com/UB-Mannheim/tesseract/wiki).
  2. Install it. By default, it installs to: `C:\Program Files\Tesseract-OCR\tesseract.exe`.
  3. Ensure the folder is added to your system environment `Path` variable.
  - *Refer to [1️⃣ Install Tesseract OCR.txt](1️⃣%20Install%20Tesseract%20OCR.txt) for more details.*

---

## 🚀 Installation & Running

### Step 1: Create a Virtual Environment
Create a clean virtual environment to manage dependencies:
```powershell
python -m venv venv
```

### Step 2: Activate the Virtual Environment
- **Windows (PowerShell)**:
  ```powershell
  .\venv\Scripts\Activate.ps1
  ```
- **Windows (Command Prompt)**:
  ```cmd
  .\venv\Scripts\activate.bat
  ```

### Step 3: Install Required Packages
Install dependencies listed in `requirements.txt`:
```bash
pip install -r requirements.txt
```

### Step 4: Configure the Environment Variables
Create a file named `.env` in the root folder (or use the existing one) and add your Groq API Key:
```env
GROQ_API_KEY=your_actual_groq_api_key_here
```

### Step 5: Run the Application
Start the Streamlit application by running:
```bash
streamlit run pdf.py
```
After running, view the application in your browser at `http://localhost:8501`.
