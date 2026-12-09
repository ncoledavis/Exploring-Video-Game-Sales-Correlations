# Exploring Video Game Sales Correlations

Analysis of regional video game sales (North America, Europe, Japan, Other, Global). The notebook computes a Pearson correlation matrix, programmatically finds the strongest and weakest pairs of distinct variables, plots an annotated Seaborn heatmap, and summarizes the findings for a business audience.

**Results:** the strongest pair is `NA_Sales` and `Global_Sales` (r = 0.941). The weakest pair is `JP_Sales` and `Other_Sales` (r = 0.290).

## Project files

| File | Purpose |
| --- | --- |
| `sales_correlations.ipynb` | Executed notebook (cleaning, correlation matrix, pair extraction, heatmap, interpretation) |
| `video_game_sales.csv` | Dataset (16,598 games) |
| `pyproject.toml` | Project manifest and dependencies |
| `uv.lock` | Locked dependency versions |
| `.python-version` | Python version used by uv (3.14) |

## Run it from GitHub

### Prerequisites
- [Git](https://git-scm.com/downloads)
- [uv](https://docs.astral.sh/uv/getting-started/installation/). uv installs the required Python version and all dependencies for you.

Install uv:

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/ncoledavis/Exploring-Video-Game-Sales-Correlations.git
cd Exploring-Video-Game-Sales-Correlations

# 2. Create the environment and install the locked dependencies
uv sync

# 3a. Open the notebook in the browser
uv run jupyter notebook sales_correlations.ipynb

# 3b. Or re-execute it from the terminal (updates outputs in place)
uv run jupyter nbconvert --to notebook --execute --inplace sales_correlations.ipynb
```

### Running in VS Code
1. Open the cloned folder (File > Open Folder...).
2. Run `uv sync` in the integrated terminal.
3. Open `sales_correlations.ipynb`, click **Select Kernel**, choose **Python Environments...**, and pick the `.venv` that uv created.
4. Select **Run All**.

## How the project was built

1. **Project setup** with uv:
   ```bash
   uv init --name videogame-correlations --no-workspace .
   uv add pandas matplotlib seaborn notebook nbconvert ipykernel
   ```
2. **Notebook** `sales_correlations.ipynb`, generated and executed with `nbformat` and `jupyter nbconvert --execute`.
3. **Analysis steps**
   - Load the CSV with Pandas and check for missing values (only `Year` and `Publisher` had any).
   - Keep the five sales columns, so no rows needed to be dropped.
   - `DataFrame.corr(method="pearson")` for the correlation matrix.
   - Mask the lower triangle and diagonal with `numpy.triu(k=1)`, then `stack()`, `dropna()` and `sort_values()`. This removes self-correlations and mirrored duplicates. `idxmax()` finds the strongest pair, and the smallest absolute value finds the weakest.
   - `seaborn.heatmap()` with `annot=True`, the `coolwarm` palette, a title, and rotated axis labels.
   - A markdown interpretation for a business stakeholder.

## Tools and libraries

| Tool | Version | Use |
| --- | --- | --- |
| Python | 3.14 | Language |
| uv | 0.10.10 | Project, environment and lockfile management |
| pandas | 3.1.2 | Loading, cleaning, `.corr()` |
| NumPy | (installed with pandas) | Triangle mask to exclude self-correlations |
| seaborn | 0.13.2 | Heatmap |
| matplotlib | 3.11.2 | Figure, title, label rotation |
| notebook | 7.6.6 | Jupyter notebook interface |
| nbconvert | 7.17.2 | Executing the notebook from the command line |
| ipykernel | 7.4.0 | Notebook kernel for the uv environment |
| nbformat | (installed with notebook) | Building the notebook file programmatically |
| Kiro | | AI assistant used to scaffold the project and draft the notebook and interpretation |
