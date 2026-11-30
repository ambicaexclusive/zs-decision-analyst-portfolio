# Portfolio build QA

## Included deliverables
- Three synthetic analytics case studies: MedNova, ShopEase and QuickCare.
- Business context, problem statements, hypothesis trees, research plans, PRDs, guardrails and project plans.
- CSV datasets, processed scorecards, SQLite databases, SQL query files, Python analysis scripts, Jupyter notebooks and Streamlit dashboard sources.
- Findings reports, decision memos, implementation roadmaps, presentations and portfolio homepage.

## Data disclosure
All companies, people, customers, doctors, clinics, transactions and results are hypothetical and simulated. They are not client outcomes or real-world operating data.

## Validation status
Source CSV files were checked for non-empty content, missing cells and duplicate rows. The analysis source files were syntax-checked. A syntax check does not establish analytical validity or successful dashboard runtime. Run `python shared/validation/run_validation.py`; from each project folder run `python analysis.py`; run dashboards with `streamlit run dashboard/app.py` after installing `requirements.txt`.

## Important limitations
The datasets are generated from explicit simulation assumptions. Correlation is not causation. Predictions and scenario estimates are not realized impact. The Streamlit dashboards require Streamlit hosting; GitHub Pages hosts only the static homepage and project documentation.
