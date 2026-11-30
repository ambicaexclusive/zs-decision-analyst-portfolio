# ZS Decision Analyst Portfolio

Three consulting-style analytics case studies: **MedNova** (pharmaceutical commercial growth), **ShopEase** (customer retention), and **QuickCare** (clinic capacity). Each case includes business framing, PRD, guardrails, synthetic data, SQLite, SQL, Python analysis, dashboard source, decision memo, report and implementation roadmap.

## Explore
- [MedNova](mednova/README.md)
- [ShopEase](shopease/README.md)
- [QuickCare](quickcare/README.md)
- [Portfolio homepage](index.html)
- [Resume bullets](RESUME_BULLETS.md)
- [Final QA](FINAL_QA.md)

## Reproduce
Install `requirements.txt`; from each project directory run `python analysis.py`; run its dashboard with `streamlit run dashboard/app.py`; rebuild SQLite with `python database/load_data.py`. Run `python shared/validation/run_validation.py` for source-data checks.

**Disclosure:** all companies, entities, records and outcomes are hypothetical and simulated. No real client, customer or patient data is included. Scenario estimates are not realized business impact.

GitHub Pages deployment workflow is configured in `.github/workflows/deploy.yml`; set the repository Pages source to **GitHub Actions** to publish the static homepage.
