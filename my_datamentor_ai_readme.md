# ✦ My DataMentor AI

> **Don't Just Learn Data Analytics. Learn How to Think Like a Data Analyst.**

**My DataMentor AI** is a browser-based, interactive mentoring platform built specifically for **freshers and beginners in Data Analytics**. Instead of cleaning data *for* the user, it guides learners through the exact real-world workflow—**upload → diagnose → reason → clean → validate → plan dashboards**—so they build true analytical judgment using Excel and Power Query.

🔗 **Live Demo:** [https://mydata-aimentor-2f2690.netlify.app/](https://mydata-aimentor-2f2690.netlify.app/)  
👩‍💻 **Creator:** Ayesha Ashfaque Husain ([@ayeshaanjum2005-wq](https://github.com/ayeshaanjum2005-wq))

---

## 💡 Why I Built This

When starting out as a Data Analyst beginner, tutorials often teach *how* to click buttons or make charts—but rarely teach:
- **Which data quality issues actually matter** and why blindly deleting rows causes bias.
- **Which chart best represents a specific business question** instead of making cluttered dashboards.
- **How to catch and fix common beginner mistakes** (like removing duplicates on only one column or ignoring numbers stored as text).

I built **My DataMentor AI** around the exact struggles I faced as a fresher, turning a practice dataset into a step-by-step mentor that helps beginners *investigate, decide, implement, and verify*.

---

## ✨ Core Features (Analyzed from the App)

1. **Privacy-First Dataset Upload (`.csv`, `.xlsx`, `.xls`)**
   - Runs **100% locally in the browser** using `SheetJS` (`xlsx`)—no files are ever uploaded to a server.
   - Multi-sheet Excel support with instant preview and automatic data type detection.

2. **Automated Data Quality Report**
   - Detects missing values, empty rows/columns, exact duplicate rows, extra spaces, inconsistent casing/spelling, numbers/dates stored as text, mixed date formats, IQR statistical outliers, negative values, invalid emails, and suspicious phone numbers.
   - Categorizes dataset difficulty (**Beginner**, **Intermediate**, **Advanced**) with a recommended learning path.

3. **Guided Cleaning (Hint-First Learning)**
   - Presents **progressive hints** before revealing solutions so learners think first.
   - Includes **"Think Like an Analyst"** reflection prompts with feedback.
   - Gives clear **Excel formulas** (`TRIM`, `COUNTBLANK`, `PROPER`, `DATEVALUE`, `SUBSTITUTE`) and **Power Query** steps for every issue.

4. **Excel & Power Query Interactive Mode**
   - Step-by-step expandable reference guides for 12 core Excel cleaning methods and 12 Power Query transformations (including optional M-code).

5. **Before vs. After Validation**
   - Upload your cleaned file to automatically compare row counts, column counts, missing cells, duplicates, and **mean shifts (>5%)** against the original raw file.

6. **Dashboard Planner**
   - Automatically separates **Dimensions**, **Measures**, **Date fields**, and **Entities**.
   - Recommends business questions paired with the **right chart type** (Bar, Line, KPI cards) and ready-to-use Excel KPI formulas.

7. **Learning Library & "Explain My Mistake"**
   - Visual chart selection guide (when to use Bar, Line, Pie/Donut, Scatter, Histogram, KPI cards, Matrix/Treemap/Map).
   - Interactive **"Explain My Mistake"** tool covering common beginner errors.

8. **Analyst Learning Journal & Progress Tracker**
   - 8-step cleaning checklist and a personal journal saved in `localStorage`.
   - Achievement badges that reward *reflection and verification*, not just clicking.

---

## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3 (Responsive Dark Navy & Gold UI), Vanilla JavaScript (ES6+)
- **Libraries:** [SheetJS (xlsx.js)](https://sheetjs.com/) for client-side CSV/Excel parsing
- **Storage:** Browser `localStorage` (privacy-first, zero backend required)
- **Hosting:** Netlify

---

## 🚀 How to Run Locally

1. Clone this repository:
   ```bash
   git clone https://github.com/ayeshaanjum2005-wq/my-datamentor-ai.git
   ```
2. Open `index.html` (or `My DataMentor AI Final.html`) in any modern web browser.
3. Upload any sample `.csv` or `.xlsx` dataset and start analyzing!

---

## 📬 Connect With Me

- **GitHub:** [@ayeshaanjum2005-wq](https://github.com/ayeshaanjum2005-wq)
- **Live App:** [mydata-aimentor-2f2690.netlify.app](https://mydata-aimentor-2f2690.netlify.app/)

*Built with care to help aspiring Data Analysts learn how to think—not just follow tutorials.*