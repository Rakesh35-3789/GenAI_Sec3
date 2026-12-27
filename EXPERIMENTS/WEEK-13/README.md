# Week 13 — Retrieval Comparison

Compares **TF-IDF**, **BM25**, and **Sentence-Transformers** (`all-MiniLM-L6-v2`) on course-material queries.

## Setup & Run in VS Code
1. Place your course dataset files inside the `data/` folder:
   - `data/documents.csv` (columns: `doc_id`, `text`)
   - `data/queries.csv` (columns: `query_id`, `type`, `query`, `relevant`)
2. Open this folder in VS Code (`File` -> `Open Folder...`).
3. Open a terminal (`Terminal` -> `New Terminal`) and install dependencies:
   ```bash
   pip install -r requirements-2.txt
   ```
4. Run the script:
   ```bash
   python "week 13.py"
   ```
5. After running, your `results/` folder will contain:
   - `per_query.csv`
   - `summary.csv`
   - `summary_by_type.csv`
   - `mrr_by_type.png`
6. Take a screenshot of the VS Code terminal output and save it as `output.png` in this folder before uploading to GitHub.
