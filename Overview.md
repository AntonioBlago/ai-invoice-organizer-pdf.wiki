# 🧾 AI-Assisted PDF Invoice Sorter

An intelligent Python script that automatically sorts PDF invoices into monthly folders — powered by GPT-4o.

---

## 📖 Overview

The **AI-Assisted PDF Invoice Sorter** helps you automatically organize invoice PDFs from a source folder into subfolders based on the invoice issue date (`YYYY-MM`).

It first tries to extract the date from the **filename** using a regex. If that fails, it falls back to **GPT-4o**, which intelligently detects the date from the invoice **content**.

This tool is especially useful for freelancers, small businesses, and accountants who want to streamline document organization.

---

## 🔧 Key Features

- ✅ Extracts `YYYY-MM` from the filename using regex
- 🧠 Uses GPT-4o to detect the invoice date from text inside the PDF
- 🗂️ Automatically moves files into folders like `Sorted/2023-01/`
- 📁 Falls back to `Sorted/Unsorted/` if no date is found
- 🔐 Loads your OpenAI API key securely from a `.env` file

---

## 📦 Requirements

- **Python 3.8+**
- **OpenAI API Key** (https://platform.openai.com/)
- `.env` file with:
  ```env
  OPENAI_API_KEY=sk-...
```

### 🛠️ Installation

```bash
pip install openai pdfplumber python-dotenv
```

---

## 📁 Output Folder Structure

```
INVOICES/
├── invoice_sample.pdf
└── Sorted/
    ├── 2023-01/
    │   └── invoice_sample.pdf
    └── Unsorted/
        └── no_date_detected.pdf
```

---

## 🚀 Usage

1. **Adjust the source folder**
   In the script, set the `SOURCE_FOLDER` variable to the path of your invoice directory.

2. **Run the script**

   ```bash
   python organize_invoices.py
   ```

---

## 💡 Notes

* Uses `pdfplumber` to extract text from PDFs
* GPT-4o is only queried **if no date is found in the filename**
* Efficient and cost-saving design
* Ideal for bookkeeping, pre-accounting, or automated digital filing

---

## 🧪 Potential Enhancements

* ✅ Detect and flag duplicates
* 🔍 Extract invoice numbers, amounts, vendors
* 📊 Generate monthly summaries
* 🤖 GitHub Actions for automation
* ☁️ Upload to cloud storage (Google Drive, Dropbox, etc.)

---

## 👤 Contact

For questions, feedback, or custom automation solutions related to accounting, document processing, or AI-powered workflows:

**Antonio Blago**
* 📩 [[info@antonioblago.de](mailto:kontakt@antonioblago.de)](mailto:kontakt@antonioblago.de)
* 🌐 [[www.antonioblago.de](https://antonioblago.de/)](https://antonioblago.de)
* 🔧 Specialized in Data Automation, Python Workflows & SEO Intelligence

# 
```