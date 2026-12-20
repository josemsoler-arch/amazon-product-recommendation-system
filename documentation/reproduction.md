# Private reproduction (Windows, VS Code)

The saved aggregate notebook outputs can be viewed without the dataset. No raw dataset is distributed. The professional master records Python 3.12.10 and pinned direct package versions. This is not a complete environment lockfile; a fresh execution has not been validated for the GitHub publication copy.

From the repository root in PowerShell:

```powershell
New-Item -ItemType Directory -Path private -Force
Copy-Item notebooks/Amazon_Product_Recommendation_V2_GitHub_Publication.ipynb private/
Copy-Item requirements.txt private/
Set-Location private
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Place an authorized copy of ratings_Electronics.csv inside the private folder. Open the private notebook in VS Code, select its .venv Python 3.12 kernel, and execute from a kernel working directory containing the dataset. Do not run the publication copy in place. The original code requires the relative filename and recreates individual outputs upon execution.

Compare any fresh results with the saved V2 metrics. The reserved evaluation is enabled with assertions for the fixed rating and ranking configurations. Do not tune using final results. Fresh results and environment changes should be recorded separately; do not overwrite the preserved professional master or publication notebook.

The raw data has approximately 7.8 million rows. Execution may require substantial memory/time, particularly full-catalog ranking and cold evaluation. This workflow was prepared using the previously executed source and was not rerun in a clean environment.
