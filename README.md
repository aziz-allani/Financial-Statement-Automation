# 📊 Financial Statement Automation System

## Description

The Financial Statement Automation System is a simple application designed to extract important financial information from PDF statements automatically.  
The main goal is to reduce manual work by reading the PDF, extracting text with OCR, and identifying key financial values such as:

- Total Assets  
- Total Liabilities  
- Equity  
- Cash  
- Obligations  

The system uses Python for processing and OCR for reading scanned or non-editable PDFs.

---

## Features

- 📄 **PDF Upload**: Allows uploading financial statements in PDF format  
- 🔎 **Automatic Data Extraction**: Uses OCR and text-processing to read and extract numbers  
- 🧹 **Text Cleaning**: Removes noise and formats the text for easier processing  
- 📁 **Structured Output**: Extracted data is returned in a clean JSON or dictionary format  
- 🗂 **Organized Project Structure**: Processing modules are separated for clarity

---

## Technologies Used

- **Python**
- **OCR**: Tesseract or PaddleOCR
- **pdf2image / PyPDF2**: PDF handling
- **Regex**: text cleaning and pattern extraction
- **Django** (basic interface for uploading and processing)

---

## How It Works (Simple Overview)

1. The system receives a PDF file  
2. Converts each page to an image  
3. OCR extracts the raw text  
4. Regex and processing functions clean the extracted text  
5. Key financial indicators are detected  
6. Results are returned as structured JSON or displayed to the user

---

## Project Structure


---

## Example Output


---

## What I Learned

- How OCR works on scanned financial documents  
- Cleaning unstructured text  
- Extracting numeric values from financial reports  
- Organizing a Python/Django project  
- Automating manual data-entry tasks

---

## License

MIT License
