# U.S. county digital divide

Open **County_Digital_Divide.ipynb** first. It is the technical report and contains
the executable workflow, explanations, tables and figures for research questions
1 through 4. The saved notebook includes its outputs.

## Reproduce the portfolio

Extract the entire ZIP before running it. It includes the source snapshots used
by the notebook, so a raw-data download is unnecessary. Allow several gigabytes
of free disk space for extraction, dependencies and rerun outputs.

Use Python 3.12. From the extracted directory on Windows:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt -c requirements-lock.txt
.\.venv\Scripts\python.exe -m pip install -r notebook-requirements.txt
.\.venv\Scripts\python.exe -m ipykernel install --user --name county-divide --display-name "Python (county-divide)"
```

On macOS or Linux use `.venv/bin/python`. Open the notebook in Jupyter or VS Code,
select the environment above, and choose **Restart Kernel and Run All**. No cell
edits are required.

- **Cleaned dataset** — `processed_data/final/county_digital_divide_cleaned.parquet`
- **Exported analysis** — tables and maps in `outputs/notebook/`
- **Definitions and decisions** — `documentation/data_dictionary.md` and
  `documentation/processing_log.md`
- **Source provenance** — `documentation/source_manifest.json`

Use text types for county identifiers when importing CSV files. The leading
zeros are preserved in the cleaned Parquet.
