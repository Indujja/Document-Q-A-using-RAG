# 🌍 Intelligent RAG Streamlit Applications

This repository contains two Retrieval-Augmented Generation (RAG) applications built using **Streamlit**, **LangChain**, **FAISS**, and the **Groq API** (`llama-3.1-8b-instant`).

## 📁 Applications

1. **[pdf.py](pdf.py)** (Intelligent PDF RAG Assistant)
   - Upload any digital or scanned PDF.
   - Automatically uses Tesseract OCR as a fallback if the page does not contain native text.
   - Indexes text chunks using `BAAI/bge-small-en-v1.5` embeddings into a FAISS vector store.
   - Interactive, conversational UI with chat history.

2. **[main.py](main.py)** (Importance of ML RAG App)
   - Uses a local text file `documents.txt` to source answers.
   - Indexes text chunks using `sentence-transformers/all-MiniLM-L6-v2` embeddings into a FAISS vector store.
   - Simple Q&A input form for questions.

---

## 🛠️ Prerequisites & Setup

### 1. Python
- Python **3.12.x** is recommended.

### 2. Tesseract OCR (Required for Scanned PDFs in `pdf.py`)
- **Windows Setup**:
  1. Download the Windows installer from [UB-Mannheim Tesseract Wiki](https://github.com/UB-Mannheim/tesseract/wiki).
  2. Install it. By default, it installs to: `C:\Program Files\Tesseract-OCR\tesseract.exe`.
  3. Ensure the folder is added to your system environment `Path` variable.
  - *Refer to [1️⃣ Install Tesseract OCR.txt](1️⃣%20Install%20Tesseract%20OCR.txt) for detailed guidance.*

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

### Step 5: Run the Applications

#### Option A: Run the PDF Assistant (Recommended)
```bash
streamlit run pdf.py
```

#### Option B: Run the ML Q&A Assistant
```bash
streamlit run main.py
```

---

## 📦 Dependencies List
- **streamlit**: UI framework.
- **langchain & langchain-community & langchain-text-splitters**: Vector store integration and document processing.
- **faiss-cpu**: Lightweight local vector database.
- **groq**: Python client for fast inference with Llama models.
- **pymupdf (fitz)**: Reading and rendering PDF files.
- **pytesseract**: Optical Character Recognition library wrapper.
- **python-dotenv**: Loading `.env` keys.
- **sentence-transformers**: Locally downloaded embedding models.
