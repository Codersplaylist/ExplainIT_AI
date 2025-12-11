# ExplainIT AI - Project Setup Instructions

This guide provides step-by-step instructions to set up and run the ExplainIT AI project on both **macOS** and **Windows** using **VS Code**.

## Prerequisites

1.  **Python 3.8+**: Ensure you have Python installed. [Download Python](https://www.python.org/downloads/)
2.  **VS Code**: [Download Visual Studio Code](https://code.visualstudio.com/)

---

## 1. Install System Dependencies

This project relies on **Tesseract OCR** (for reading text from images) and **Poppler** (for converting PDFs to images). You **MUST** install these for the app to work correctly.

### **macOS**
Open your terminal and use [Homebrew](https://brew.sh/):
```bash
brew install tesseract
brew install poppler
```

### **Windows**
1.  **Tesseract OCR**:
    *   Download the installer from [UB-Mannheim/tesseract/wiki](https://github.com/UB-Mannheim/tesseract/wiki).
    *   Run the installer. **IMPORTANT**: Note the installation path (usually `C:\Program Files\Tesseract-OCR`).
    *   Add this path to your System Environment Variables (Path).

2.  **Poppler**:
    *   Download the latest binary from [Poppler for Windows](https://github.com/oschwartz10612/poppler-windows/releases/).
    *   Extract the zip file.
    *   Copy the `bin` folder path (e.g., `C:\Program Files\poppler-xx\bin`).
    *   Add this path to your System Environment Variables (Path).

---

## 2. Open Project in VS Code

1.  Unzip the project file.
2.  Open **VS Code**.
3.  Go to **File > Open Folder...** and select the unzipped `updated_ai` folder.

---

## 3. Create a Virtual Environment

It is best practice to run Python projects in a virtual environment.

### **Using VS Code Command Palette (Easiest)**
1.  Open the `main.py` file.
2.  Open the Command Palette (`Cmd+Shift+P` on Mac, `Ctrl+Shift+P` on Windows).
3.  Type and select **Python: Create Environment**.
4.  Select **Venv**.
5.  Select your Python interpreter (e.g., Python 3.x).
6.  VS Code will create a `.venv` folder and may ask to install requirements. If it creates the environment but doesn't install requirements automatically, proceed to step 4.

### **Manually via Terminal**
If you prefer the terminal (open via `` Ctrl+` `` in VS Code):

**macOS:**
```bash
python3 -m venv venv
source venv/bin/activate
```

**Windows:**
```cmd
python -m venv venv
venv\Scripts\activate
```

---

## 4. Install Python Dependencies

With your virtual environment activated (you should see `(venv)` or `(.venv)` in your terminal prompt), run:

```bash
pip install -r requirements.txt
```

---

## 5. Run the Application

1.  In the VS Code terminal, run:
    ```bash
    python main.py
    ```
2.  You should see output indicating the server is running (usually `Running on http://127.0.0.1:5000`).
3.  Open your browser and go to `http://127.0.0.1:5000`.

---

## Troubleshooting

-   **"Tesseract not found" error**: Ensure Tesseract is installed and added to your system PATH. You may need to restart VS Code after installing it.
-   **"Poppler not found" error**: Ensure Poppler is installed and the `bin` folder is in your system PATH.
-   **Audio/TTS issues on Windows**: The `pywin32` dependency is included for Windows, but if you have issues, ensure your system audio is working.
