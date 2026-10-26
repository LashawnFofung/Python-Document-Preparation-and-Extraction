<div align="center">

# 📚 Python Document Preparation & Extraction
### 14 notebooks on turning messy mortgage PDFs and scans into clean, structured data

**Step 1 of the [AI-Powered Document Automation Platform](https://github.com/LashawnFofung/AI-Powered-Document-Automation-Platform)** (🏆 Top Performer Award, Top 10%) · Oct 2025 – Jan 2026

[![Next Step](https://img.shields.io/badge/Next_Step-RAG_Pipelines-6E40C9?style=flat&logo=github&logoColor=white)](https://github.com/LashawnFofung/RAG-Pipelines)
[![Final Platform](https://img.shields.io/badge/Final_Platform-Repo-2EA44F?style=flat&logo=github&logoColor=white)](https://github.com/LashawnFofung/AI-Powered-Document-Automation-Platform)
[![AI Portfolio](https://img.shields.io/badge/AI_Portfolio-View-181717?style=flat&logo=github&logoColor=white)](https://github.com/LashawnFofung/AI-Portfolio)

</div>

---

## Contents
[TL;DR](#tldr) · [The Pipeline](#the-pipeline) · [Key Finding: OCR Engines](#key-finding-choosing-an-ocr-engine) · [Module 1: Clean](#module-1--clean--standardize) · [Module 2: Extract](#module-2--extract-from-digital-pdfs) · [Module 3: OCR](#module-3--ocr-for-scanned-documents) · [Libraries](#libraries) · [Lessons](#what-i-learned) · [Repo Guide](#repo-guide)

---

## TL;DR

| | |
|---|---|
| **Problem** | AI can only answer from data it can read. Mortgage files arrive as messy CSVs, digital PDFs, and low-quality scans, and the key numbers are buried in tables and forms. |
| **What's here** | Hands-on notebooks covering data cleaning, text and table extraction, regex field capture, and OCR on scanned documents |
| **Key decision** | Compared three OCR engines on the same mortgage worksheet. PaddleOCR and EasyOCR read it far more accurately than Tesseract. |
| **Why it matters** | This is the groundwork for the [RAG Pipelines](https://github.com/LashawnFofung/RAG-Pipelines) and the award-winning [Document Automation Platform](https://github.com/LashawnFofung/AI-Powered-Document-Automation-Platform) |
| **Stack** | Python · pandas · PyMuPDF · pdfplumber · PyPDF2 · regex · OpenCV · Tesseract · PaddleOCR · EasyOCR · Google Colab |

---

## The Pipeline

```mermaid
flowchart LR
    A[📄 Raw inputs<br/>CSV, JSON, text,<br/>PDFs, scans] --> B[Clean &<br/>standardize]
    B --> C{Digital or<br/>scanned?}
    C -- Digital PDF --> D[Extract text,<br/>tables & positions<br/>PyMuPDF, pdfplumber]
    C -- Scanned --> E[Preprocess image<br/>then OCR<br/>OpenCV + Paddle/Easy]
    D --> F[Capture key fields<br/>regex & anchor phrases]
    E --> F
    F --> G[🧱 Structured data<br/>ready for RAG]
```

---

## Key Finding: Choosing an OCR Engine

*From [Compare 3 OCR Engines on a Mortgage PDF](src/Task_Compare_3_OCR_Engines_on_a_Mortgage_PDF.ipynb), all run on the same [Lender Fees Worksheet](data/LenderFeesWorksheetNew.pdf)*

| What the page says | Tesseract read | PaddleOCR read |
|---|---|---|
| Total Loan Amount $380,000 | "Teaal Lash Amount $380,000" | "Total Loan Amount: $ 380,000" |
| Borrower | "Bterawer" | "Borrower" |
| Administration Fee … $445.00 | "Adminisiration Fee … $ 44500" | "Administration Fee" … "445.00" |

| Engine | Strengths | Weaknesses | Verdict |
|---|---|---|---|
| **Tesseract** | Lightweight, quick to set up | Garbled labels and dropped decimal points on this form | Not reliable enough for financial fields |
| **PaddleOCR** | Layout-aware; tight bounding boxes; clean text | Heavier install | ✅ Best for structured forms |
| **EasyOCR** | Easiest to install; clean bounding boxes | Slow without a GPU | ✅ Good alternative |

**Decision:** use PaddleOCR or EasyOCR for scanned financial documents. Clearer bounding boxes mean cleaner words and lines, which makes it easier to pull specific fields later. A misread amount in a loan file is worse than a slow one.

---

## Module 1 — Clean & Standardize
*Get raw data into a consistent shape before anything else.*

| Notebook | What it does | Data | Open |
|---|---|---|---|
| [Cleaning Mortgage Loan Data](src/cleaning_mortgage_loan_data.ipynb) | Checks a loan dataset for missing values and removes duplicates with pandas | [bank_loan.csv](data/bank_loan.csv) | [Colab](https://colab.research.google.com/github/LashawnFofung/Python-Document-Preparation-and-Extraction/blob/main/src/cleaning_mortgage_loan_data.ipynb) |
| [Work with JSON Data](src/Work_with_JSON_Data.ipynb) | Loads nested JSON and flattens it into a table | [sample.json](data/sample.json) | [Colab](https://colab.research.google.com/github/LashawnFofung/Python-Document-Preparation-and-Extraction/blob/main/src/Work_with_JSON_Data.ipynb) |
| [Text Cleaning & Standardization](src/Perform_Text_Cleaning_and_Standardization.ipynb) | Normalizes whitespace, case, and punctuation in raw text | [text_sample.txt](data/text_sample.txt) | [Colab](https://colab.research.google.com/github/LashawnFofung/Python-Document-Preparation-and-Extraction/blob/main/src/Perform_Text_Cleaning_and_Standardization.ipynb) |
| [Enhance a Scanned Document](src/Enhance_a_Scanned_Document_Using_PreProcessing.ipynb) | Cleans a noisy scan with OpenCV: denoising and contrast enhancement (CLAHE, histogram equalization) | [noisy_image_sample.jpg](data/noisy_image_sample.jpg) | [Colab](https://colab.research.google.com/github/LashawnFofung/Python-Document-Preparation-and-Extraction/blob/main/src/Enhance_a_Scanned_Document_Using_PreProcessing.ipynb) |

---

## Module 2 — Extract from Digital PDFs
*Pull text, tables, positions, and key fields from PDFs that already have a text layer.*

| Notebook | What it does | Data | Open |
|---|---|---|---|
| [Python Libraries for Data Extraction](src/Task_Python_Libraries_for_Data_Extraction.ipynb) | Compares PyPDF2, pdfplumber, and PyMuPDF on the same title report | [sample_title_report.pdf](data/sample_title_report.pdf) | [Colab](https://colab.research.google.com/github/LashawnFofung/Python-Document-Preparation-and-Extraction/blob/main/src/Task_Python_Libraries_for_Data_Extraction.ipynb) |
| [Resume Parser with PyMuPDF](src/Task_Resume_Parser_with_PyMuPDF.ipynb) | Extracts text by page, block, and position, then pulls key fields | [sample_resume.pdf](data/sample_resume.pdf) | [Colab](https://colab.research.google.com/github/LashawnFofung/Python-Document-Preparation-and-Extraction/blob/main/src/Task_Resume_Parser_with_PyMuPDF.ipynb) |
| [Extract & Structure Data from Mortgage PDFs](src/Task_Extract_and_Structure_Data_from_Mortgage_PDFs.ipynb) | Captures text with bounding boxes to keep a loan worksheet's layout | [Lender Fees Worksheet](data/LenderFeesWorksheetNew.pdf) | [Colab](https://colab.research.google.com/github/LashawnFofung/Python-Document-Preparation-and-Extraction/blob/main/src/Task_Extract_and_Structure_Data_from_Mortgage_PDFs.ipynb) |
| [Regular Expressions (Regex)](src/Task_Regular_Expressions_%28Regex%29_Documentation.ipynb) | Captures loan IDs, names, emails, phone numbers, dates, dollar amounts, and addresses, and masks names for privacy | [loan_application.txt](data/loan_application.txt) | [Colab](https://colab.research.google.com/github/LashawnFofung/Python-Document-Preparation-and-Extraction/blob/main/src/Task_Regular_Expressions_%28Regex%29_Documentation.ipynb) |
| [Table Extraction from a PDF](src/Task_Table_Extraction_From_Sample_PDF.ipynb) | Detects and extracts tables with pdfplumber | [foo.pdf](data/foo.pdf) | [Colab](https://colab.research.google.com/github/LashawnFofung/Python-Document-Preparation-and-Extraction/blob/main/src/Task_Table_Extraction_From_Sample_PDF.ipynb) |
| [Extract Key Fields from the Loan Worksheet](src/Task_Extract_Key_Fields_from_the_Loan_Worksheet.ipynb) | Finds fields like Loan Amount, Interest Rate, and Term using anchor phrases | [Lender Fees Worksheet](data/LenderFeesWorksheetNew.pdf) | [Colab](https://colab.research.google.com/github/LashawnFofung/Python-Document-Preparation-and-Extraction/blob/main/src/Task_Extract_Key_Fields_from_the_Loan_Worksheet.ipynb) |

---

## Module 3 — OCR for Scanned Documents
*When there's no text layer, read the image.*

| Notebook | What it does | Data | Open |
|---|---|---|---|
| [Text & Bounding Boxes from Scanned PDFs](src/Task_Extracting_Text_%26_Bounding_Boxes_from_Scanned_PDFs.ipynb) | Runs OCR and keeps each word's position on the page | [sample_mortgage_document.pdf](data/sample_mortgage_document.pdf) | [Colab](https://colab.research.google.com/github/LashawnFofung/Python-Document-Preparation-and-Extraction/blob/main/src/Task_Extracting_Text_%26_Bounding_Boxes_from_Scanned_PDFs.ipynb) |
| [Analyze a Scanned PDF (End to End)](src/Task_Analyze_a_Scanned_PDF_%28End_to_End%29.ipynb) | Cleans scanned mortgage pages (denoise, adaptive threshold, upscale), then runs Tesseract | [MTG_10009588.pdf](data/MTG_10009588.pdf) | [Colab](https://colab.research.google.com/github/LashawnFofung/Python-Document-Preparation-and-Extraction/blob/main/src/Task_Analyze_a_Scanned_PDF_%28End_to_End%29.ipynb) |
| [Layout OCR Demo](src/Task_Layout_OCR_Demo.ipynb) | Converts PDF pages to images, runs PaddleOCR, and draws bounding boxes; EasyOCR as an alternative | [Lender Fees Worksheet v2](data/LenderFeesWorksheetNew-2.pdf) | [Colab](https://colab.research.google.com/github/LashawnFofung/Python-Document-Preparation-and-Extraction/blob/main/src/Task_Layout_OCR_Demo.ipynb) |
| [Compare 3 OCR Engines](src/Task_Compare_3_OCR_Engines_on_a_Mortgage_PDF.ipynb) | Tesseract vs. PaddleOCR vs. EasyOCR on the same form, with a written recommendation | [Lender Fees Worksheet](data/LenderFeesWorksheetNew.pdf) | [Colab](https://colab.research.google.com/github/LashawnFofung/Python-Document-Preparation-and-Extraction/blob/main/src/Task_Compare_3_OCR_Engines_on_a_Mortgage_PDF.ipynb) |

---

## Libraries

| Library | Best for |
|---|---|
| **PyMuPDF** (`fitz`) | Fast text, image, and position extraction from PDFs |
| **pdfplumber** | Tables and precise text from digital PDFs |
| **PyPDF2** | Basic PDF reading and page operations |
| **pandas** | Cleaning and structuring extracted data |
| **OpenCV** | Image cleanup before OCR (denoising, thresholding) |
| **Tesseract / PaddleOCR / EasyOCR** | Reading text from scanned pages |

---

## What I Learned

- **Know your document first.** Checking whether a PDF has a text layer decides the whole approach: direct extraction or OCR.
- **Position is data.** Bounding boxes keep the link between a label ("Loan Amount") and its value, which plain text extraction loses.
- **OCR choice is a product decision.** On a loan form, a garbled number is a risk, not a typo. Testing engines on real documents beat picking the most popular one.
- **Clean input, better AI.** Everything in the later RAG work depended on getting this step right.

---

## Repo Guide

| Folder | What's inside |
|---|---|
| [`src/`](src) | All 14 notebooks |
| [`data/`](data) | Sample files used in the notebooks: loan CSV, JSON, text, a resume, mortgage PDFs, scanned images, and a merged "blob" PDF |

**To run a notebook:** click its Colab link and run the cells in order. OCR notebooks install their engines in the first cell.

---

## Where This Led

1. **This repo** — clean and extract the data
2. [RAG Pipelines](https://github.com/LashawnFofung/RAG-Pipelines) — retrieve and answer from it
3. [AI-Powered Document Automation Platform](https://github.com/LashawnFofung/AI-Powered-Document-Automation-Platform) — the final MVP, 🏆 Top Performer Award (Top 10%)

<div align="center">

**Lashawn Fofung** · Technical Product Manager · [LinkedIn](https://www.linkedin.com/in/lashawnfofung/) · [AI Portfolio](https://github.com/LashawnFofung/AI-Portfolio)

</div>
