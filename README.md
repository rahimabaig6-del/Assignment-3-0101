# Sales Data Exploratory Analysis — Assignment 3

**Course:** CS-3703 Artificial Intelligence  
**Program:** BS (AI)  
**Campus:** Riphah International University, Sahiwal Campus  
**Deadline:** 6 December 2026

## Folder contents
- `data/` — place the Sample Superstore CSV here.
- `notebooks/Sales_Data_EDA.ipynb` — step-by-step data inspection, cleaning, statistics, charts and insight prompts.
- `reports/Business_Report_Template.md` — concise business report template.
- `outputs/charts/` — charts are saved here when notebook cells run.
- `outputs/` — cleaned CSV is saved here.

## Setup (Windows / VS Code)
1. Extract this folder.
2. Download the **Sample Superstore** dataset as a CSV and put it inside `data/`.
3. Rename the file to `SampleSuperstore.csv` (recommended).
4. Open this folder in VS Code.
5. Open Terminal and run:

```powershell
py -m venv venv
.env\Scriptsctivate
pip install -r requirements.txt
```

If PowerShell blocks activation, run:
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.env\Scriptsctivate
```

6. Open `notebooks/Sales_Data_EDA.ipynb`, select the `venv` Python kernel, then choose **Run All**.

## Dataset note
This starter folder does not include a third-party dataset file. Add the Sample Superstore CSV yourself. Dataset versions differ, so the notebook checks the available columns and reports the actual row and column counts.

## Before submitting to GitHub
- Run every notebook cell and check that charts and figures are visible.
- Replace every `[WRITE ...]` prompt in the report with your own findings from the notebook.
- Add your cleaned CSV and final report/presentation.
- Do not claim that discount causes losses: this analysis can show association, not prove causation.
