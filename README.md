Here's the Python File Types Cheat Sheet below -- 
# 🐍 Python File Types Cheat Sheet

A beginner-friendly guide to the most common file types used in Python, Data Science, Machine Learning, AI Engineering, and Software Development.

---

# 📚 Table of Contents

- Python Scripts (.py)
- Jupyter Notebook (.ipynb)
- Markdown (.md)
- Text Files (.txt)
- JSON (.json)
- CSV (.csv)
- Excel (.xlsx)
- Parquet (.parquet)
- Pickle (.pkl)
- Joblib (.joblib)
- Environment Files (.env)
- Requirements.txt
- Git Ignore (.gitignore)
- YAML (.yaml)
- SQL (.sql)
- HTML, CSS & JavaScript
- Which File Should I Use?
- Typical AI Project Structure

---

# 📌 File Types Overview

| File Extension | Description | Executable | Primary Use |
|---------------|-------------|------------|-------------|
| `.py` | Python Script | ✅ Yes | Python Programs |
| `.ipynb` | Jupyter Notebook | ✅ Yes | Learning & Data Science |
| `.md` | Markdown | ❌ No | Documentation |
| `.txt` | Text File | ❌ No | Notes |
| `.json` | JSON File | ❌ No | APIs & Configuration |
| `.csv` | CSV File | ❌ No | Dataset |
| `.xlsx` | Excel Workbook | ❌ No | Reports |
| `.parquet` | Apache Parquet | ❌ No | Big Data |
| `.pkl` | Pickle File | ❌ No | Save Python Objects |
| `.joblib` | Joblib Model | ❌ No | Save ML Models |
| `.env` | Environment Variables | ❌ No | API Keys & Secrets |
| `requirements.txt` | Python Libraries | ❌ No | Install Packages |
| `.gitignore` | Git Ignore File | ❌ No | Ignore Files |
| `.yaml` | YAML File | ❌ No | Configuration |
| `.sql` | SQL Script | ❌ No | Database Queries |
| `.html` | HTML | ❌ No | Web Pages |
| `.css` | CSS | ❌ No | Web Styling |
| `.js` | JavaScript | ❌ No | Web Development |

---

# 🐍 Python Script (.py)

Example

```python
print("Hello AI Engineer")
```

Run

```bash
python hello.py
```

Use for

- Python Programs
- Automation
- APIs
- Streamlit Apps
- Production Code

---

# 📓 Jupyter Notebook (.ipynb)

Contains

- Python Code
- Markdown
- Images
- Charts
- Tables
- Equations

Example

```python
x = 100
print(x)
```

Output appears directly below the code cell.

Best for

- Python Learning
- NumPy
- Pandas
- Machine Learning
- Deep Learning
- AI Experiments

---

# 📝 Markdown (.md)

Example

```markdown
# Python Basics

## Variables

Variables are used to store data.
```

Used for

- GitHub README
- Notes
- Documentation

---

# 📄 Text File (.txt)

Example

```text
Install Python
Install Git
Install VS Code
```

Used for

- Notes
- Simple Documentation

---

# 📦 JSON (.json)

Example

```json
{
  "name": "Swarnatama",
  "age": 40,
  "city": "Bengaluru"
}
```

Used for

- APIs
- Configuration
- Data Exchange

---

# 📊 CSV (.csv)

Example

```csv
Name,Salary
John,50000
Alice,70000
```

Load using Pandas

```python
import pandas as pd

df = pd.read_csv("employees.csv")
```

---

# 📈 Excel (.xlsx)

Used for

- Business Reports
- Dashboards
- Data Analysis

Load

```python
df = pd.read_excel("sales.xlsx")
```

---

# ⚡ Parquet (.parquet)

Advantages

- Faster than CSV
- Smaller file size
- Better Performance

Used in

- Spark
- Databricks
- Microsoft Fabric
- Azure
- Big Data

---

# 💾 Pickle (.pkl)

Save Model

```python
import pickle

pickle.dump(model, open("model.pkl", "wb"))
```

Load Model

```python
model = pickle.load(open("model.pkl", "rb"))
```

---

# 🤖 Joblib (.joblib)

Preferred for Scikit-learn Models

```python
import joblib

joblib.dump(model, "model.joblib")
```

---

# 🔐 Environment File (.env)

Example

```text
OPENAI_API_KEY=xxxxxxxx
DATABASE_PASSWORD=abcd1234
```

Load

```python
from dotenv import load_dotenv

load_dotenv()
```

Never upload `.env` files to GitHub.

---

# 📦 requirements.txt

Example

```text
numpy
pandas
matplotlib
scikit-learn
streamlit
langchain
```

Install

```bash
pip install -r requirements.txt
```

---

# 🚫 .gitignore

Example

```text
.env
__pycache__/
.ipynb_checkpoints/
```

Used to ignore files while pushing to GitHub.

---

# ⚙️ YAML (.yaml)

Example

```yaml
version: "3"

services:
  app:
    image: python
```

Used in

- Docker
- Kubernetes
- GitHub Actions

---

# 🗄 SQL (.sql)

Example

```sql
SELECT *
FROM Employees;
```

Used for

- Databases
- Data Warehouses

---

# 🌐 HTML, CSS & JavaScript

| File | Purpose |
|------|----------|
| `.html` | Web Page |
| `.css` | Styling |
| `.js` | Interactivity |

---

# 🎯 Which File Should I Use?

| Scenario | Recommended File |
|-----------|------------------|
| Learning Python | `.ipynb` |
| Practice Programs | `.py` |
| Machine Learning | `.ipynb` |
| Streamlit App | `.py` |
| Documentation | `.md` |
| Dataset | `.csv` |
| Large Dataset | `.parquet` |
| Save ML Model | `.joblib` |
| Configuration | `.json` |
| API Keys | `.env` |

---

# 📂 Typical AI Project Structure

```text
AI_Project/

│
├── notebooks/
│     analysis.ipynb
│
├── src/
│     train.py
│     predict.py
│
├── datasets/
│     train.csv
│
├── models/
│     model.joblib
│
├── images/
│
├── README.md
├── requirements.txt
├── .gitignore
└── .env
```

---

# ⭐ Recommended Learning Order

1. Python (.py)
2. Jupyter Notebook (.ipynb)
3. Markdown (.md)
4. CSV
5. JSON
6. Requirements.txt
7. Git Ignore
8. Environment Variables
9. Joblib
10. Parquet

---

# 🚀 Happy Coding!

If you found this repository helpful, consider giving it a ⭐ on GitHub.

Happy Learning!
