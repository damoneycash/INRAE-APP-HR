# 📊 INRAE HR & Finance Automation Tools

This repository showcases the outcome of a freelance data automation mission I completed for **INRAE** (French National Research Institute for Agriculture, Food and Environment). The tools were developed in **Python** using **Streamlit**, **pandas**, and **openpyxl**, and were tailored to support the **HR** and **Finance** departments in their daily operations, particularly in data entry, analysis, and decision-making workflows.

---

## 🛠️ Purpose of the Tools

Two main web-based applications were developed:

1. **INRAE Besoins Collectifs**:
   - Allows users to upload Excel files and interactively explore aggregated team/pôle-level data.
   - Cleans and extracts data from specific worksheets.
   - Provides dropdown selection to filter by organizational unit.
   - Displays clean and sorted data tables to assist in cross-functional decision making.

2. **INRAE Besoins Individuels**:
   - Designed for individual-level HR tracking.
   - Extracts personal data (e.g., name, position, department) from Excel spreadsheets.
   - Allows filtering and selection of individual staff members within a pôle.
   - Presents two views: per-agent detail and full list of agents in a unit.

---

## ⚙️ Features

- ✅ Excel file uploader and parser (`openpyxl`)
- ✅ Interactive filtering by pôle and agent (`Streamlit selectbox`)
- ✅ Data cleaning and anonymization
- ✅ Intuitive and lightweight interface using **Streamlit**
- ✅ Adapted for both **collective** and **individual** HR needs

---

## 📂 Structure

- `main_collective.py` → Script for "Besoins Collectifs"
- `main_individual.py` → Script for "Besoins Individuels"
- Each uses:
  - `openpyxl` for spreadsheet reading
  - `numpy` for efficient data cleaning
  - `pandas` for data structuring
  - `streamlit` for the web interface

---

## 🚀 Usage

### Requirements

Install the required libraries:

bash
pip install streamlit pandas openpyxl numpy
Running the apps
To launch the Streamlit interface:

bash
Copy
Edit
streamlit run main_collective.py
# or
streamlit run main_individual.py
Input Format
Files must be .xlsx or .xls Excel spreadsheets

The code expects a specific structure used internally by INRAE (i.e., data on certain sheets and columns)

👨‍💼 Context
These tools were built during a freelance mission in collaboration with INRAE’s HR and Financial departments. They were part of a broader digitalization effort, supporting:

Data centralization

Easier reporting for managers

Reduced manual entry and errors

Operational support for decision-making processes

📝 Notes
Internal logos and styles remain property of INRAE and the French government.

This project is anonymized and generalized for presentation purposes.

For privacy reasons, no real data is included.

📧 Contact
For any questions regarding this repository or related freelance work, feel free to contact me:

Damien Lemoine
📧 lemoinedamien21@gmail.com
🌐 LinkedIn

📄 License
This project is shared for educational and demonstrative purposes only. Do not reuse for commercial applications without prior permission.
