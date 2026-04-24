# Contributing

Thank you for your interest in improving the LC/MS Analysis Tool!  
Below are the steps to set up a development environment and submit a pull request.

---

## 1. Fork & clone

```bash
git clone https://github.com/<your-username>/LCMS_Analysis_Tool.git
cd LCMS_Analysis_Tool
```

## 2. Create a virtual environment

```bash
python -m venv .venv
# Windows
.venv\Scripts\Activate.ps1
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

## 3. Run the app locally

```bash
streamlit run app/main.py
```

Open <http://localhost:8501> in your browser.

## 4. Make your changes

- **Parser** logic lives in `app/parsing/lcms_parser.py`.
- **Analysis** functions (role assignment, conversion, yield) are in `app/analysis.py`.
- **Visualisations** (heatmaps, pie charts, confidence map) are in `app/visuals.py`.
- **Utility** helpers are in `app/utils.py`.
- **UI / orchestration** is in `app/main.py`.

Please keep functions typed and add a short docstring if you add a new public function.

## 5. Submit a pull request

1. Create a branch: `git checkout -b feature/my-improvement`
2. Commit with a clear message: `git commit -m "feat: add XYZ"`
3. Push and open a PR against `main`.

---

## Code style

- Follow [PEP 8](https://peps.python.org/pep-0008/).
- Keep line length ≤ 100 characters where practical.
- No external API keys or secrets should ever be committed.

---

## Reporting bugs

Open a [GitHub Issue](../../issues) and include:
- OS and Python version
- Steps to reproduce
- The `.rpt` file if possible (redact any proprietary sample names)
