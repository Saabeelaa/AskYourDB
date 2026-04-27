# AskYourDB 💬

**AskYourDB** is an intelligent conversational assistant that allows non-technical users to query a SQLite database using natural language.  
It automatically generates SQL queries, executes them safely, displays results as tables, generates relevant charts (bar, line, pie), and provides business-friendly explanations in French.

> This project was developed as part of an internship at **Tasmim Web** (Casablanca, Morocco) and achieved **100% syntactic and semantic success** on a test suite of 12 questions across 6 difficulty levels.

---

## ✨ Features

- 🔍 **Natural language to SQL** – using a fine-tuned LLM (`defog/llama-3-sqlcoder-8b`)
- 📂 **Flexible database loading** – upload a local file, provide a Google Drive path, or a Google Drive share link
- 🛡️ **Secure execution** – blocks destructive commands (`DROP`, `DELETE`, `UPDATE`, …)
- 📊 **Automatic visualisation** – infers chart type (bar, line, pie) and renders it with Matplotlib
- 📝 **Business explanation** – generates a human-readable interpretation of the results (in French)
- 🖥️ **Interactive UI** – built with Gradio, runs in Colab or locally

---

## 🖼️ Screenshots

![AskYourDB UI](images/im1.png)
![AskYourDB UI](images/im2.png)
![AskYourDB UI](images/im3.png)
![AskYourDB UI](images/im4.png)
![AskYourDB UI](images/im5.png)

---

## 🧰 Technologies used

| Component             | Technology                                           |
| --------------------- | ---------------------------------------------------- |
| Language              | Python 3.10                                          |
| LLM                   | `transformers` + `bitsandbytes` (4‑bit quantisation) |
| Model                 | `defog/llama-3-sqlcoder-8b`                          |
| Database abstraction  | SQLAlchemy + SQLite                                  |
| UI framework          | Gradio                                               |
| Data manipulation     | Pandas                                               |
| Charting              | Matplotlib                                           |
| SQL formatting        | `sqlparse`                                           |
| Google Drive download | `gdown`                                              |

---

## 📦 Installation

### 1. Clone the repository

```bash
git clone https://github.com/Saabeelaa/AskYourDB.git
cd AskYourDB
```

### 2. Install dependencies

```bash
pip install torch transformers bitsandbytes accelerate sqlparse gradio sqlalchemy pandas matplotlib gdown
```

> **Note:** The project is optimised to run on **Google Colab (T4 GPU)**. For local GPU execution, ensure CUDA is available.

---

## 🚀 Usage

### Option A – Run the original Jupyter Notebook

Open `AskYourDB.ipynb` in Google Colab or Jupyter and execute all cells.  
The final cell launches a Gradio interface with a public link.

### Option B – Run as a Python script (after exporting)

Convert the notebook to a `.py` file and run:

```bash
python app.py
```

Make sure to adjust the global variables (`current_engine`, `current_schema`, etc.) if needed.

### Step-by-step interaction

1. **Load a SQLite database**  
   Choose the source: upload a file, provide a Google Drive path, or use a Google Drive share link.  
   Click _Load_ – the schema (tables, columns, foreign keys) is extracted automatically.

2. **Ask a question** (in French or English)  
   Example: _"Quel est le montant total des ventes par pays ?"_

3. **Get results**
   - Generated SQL query
   - Result table
   - Auto‑generated chart
   - Business explanation in French

---

## ⚙️ How it works

The system follows a sequential pipeline:

1. **Database loader** – creates a SQLAlchemy engine and extracts the schema as a text description (including foreign key relations).
2. **SQL generation** – the LLM receives a carefully engineered prompt containing:
   - the user’s question
   - the complete database schema
   - strict rules (SQLite syntax, `SELECT` only, proper quoting, etc.)
3. **Safety filter** – checks for forbidden keywords (`DROP`, `DELETE`, `INSERT`, …).
4. **Execution** – runs the query via SQLAlchemy.
5. **Visualisation** – converts results to a Pandas DataFrame, heuristically selects a chart type (line if a date column is present, pie if ≤6 unique categorical values, otherwise bar), and renders it.
6. **Explanation** – a second LLM call produces a business-friendly interpretation (in French).
7. **UI** – Gradio displays all outputs.

The model is loaded in **4‑bit quantisation** when GPU memory is <20 GB, which fits a T4 Colab GPU.

---

## 📊 Test results (from the internship report)

| Metric                  | Value           |
| ----------------------- | --------------- |
| Syntax success rate     | 100% (12/12)    |
| Semantic success rate   | 100% (12/12)    |
| Average response time   | 19.1 seconds    |
| Fastest / slowest query | 11.0 s / 32.2 s |

_Test database: `sales.db` with 6 tables (Boutiques, Geographie, Produits, Sales, …)._

---

## 🚧 Limitations

- **Response time** – average 19 s (target was 10 s). Optimisation is needed (vLLM, lighter model).
- **SQLite only** – no native support for PostgreSQL, MySQL, etc.
- **No iterative correction** – if the generated SQL fails, the system does not retry.
- **Fixed chart selection** – the user cannot manually choose the chart type.
- **Colab dependent** – the prototype runs on Colab; it is not yet deployed as a persistent service.

---

## 🔮 Future improvements

- Use **vLLM** or a smaller fine‑tuned model for faster inference.
- Add **multi‑database support** (PostgreSQL, MySQL) by adapting prompts.
- **Automatic error correction** – feed SQL errors back to the LLM for self‑correction.
- **User‑selectable chart types** and export options (CSV, PDF).
- **Conversation history** to avoid re‑asking the same question.
- Deploy as a **Docker container** on a cloud GPU instance.

---

## 📄 License

This project is open‑source under the **MIT License**.  
Feel free to use, modify, and distribute with attribution.

---

## 🙏 Acknowledgements

- Tasmim Web for hosting the internship and providing the business context.
- The authors of `defog/llama-3-sqlcoder-8b` and the Hugging Face team.
- Gradio, SQLAlchemy, and the open‑source Python data ecosystem.

```

```
