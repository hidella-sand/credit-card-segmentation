# Credit Card Customer Segmentation

A group project for the **AI Use Cases** module at SRH University of Applied Sciences. The project uses Python and unsupervised machine learning to explore credit card customer behaviour and identify meaningful customer segments.

## 1. Prerequisites

Install the following tools before setting up the project:

- [Git](https://git-scm.com/downloads)
- [Python 3.12](https://www.python.org/downloads/) (uv can also install this version for you)
- [uv](https://docs.astral.sh/uv/getting-started/installation/)
- [Visual Studio Code](https://code.visualstudio.com/)
- VS Code extensions: [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python) and [Jupyter](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter)

Open PowerShell (Windows) or a terminal (macOS/Linux) and verify that Git and uv are available:

```bash
git --version
uv --version
```

If uv is not recognised after installation, restart your terminal and try again.

## 2. Clone the repository

Open a terminal in the parent directory where you want to store the project. Run:

```bash
git clone https://github.com/hidella-sand/credit-card-segmentation.git
cd credit-card-segmentation
```

Open the cloned repository in VS Code:

```bash
code .
```

If the `code` command is unavailable, open VS Code manually and select **File > Open Folder**, then select `credit-card-segmentation`.

## 3. Set up the Python environment

Open the integrated terminal in VS Code (**Terminal > New Terminal**) and make sure you are in the root of the cloned repository.

Install Python 3.12 if it is not already available to uv:

```bash
uv python install 3.12
```

Create and synchronise the project environment using the committed dependency configuration:

```bash
uv sync --locked
```

This command uses `pyproject.toml` and `uv.lock` to create the local `.venv` directory and install the locked package versions, including the default development dependencies.

**Important:** Do not run `uv init`, manually create a virtual environment or install the existing project dependencies one by one. The repository's dependency files are intended to handle the setup. Manual activation is not required when using `uv run` or `uv add`.

If `pyproject.toml` or `uv.lock` is missing, ask the project maintainer to commit and push those files before continuing. If uv reports that the lockfile is out of date, pull the latest changes and contact the maintainer if the error persists.

## 4. Project dependencies

| Package | Purpose |
| --- | --- |
| `numpy` | Numerical computations |
| `pandas` | Data manipulation and exploratory data analysis |
| `matplotlib` | Data visualisation |
| `seaborn` | Statistical visualisation |
| `scikit-learn` | Preprocessing, clustering and model evaluation |
| `scipy` | Scientific and statistical computations |
| `ipykernel` | Running Jupyter notebooks in VS Code (development dependency) |

The committed dependency files are the source of truth for the actual packages and versions. Do not use `pip install` to manage this project's dependencies.

## 5. Configure VS Code

### Select the Python interpreter

1. Press `Ctrl + Shift + P` on Windows/Linux or `Cmd + Shift + P` on macOS.
2. Search for **Python: Select Interpreter**.
3. Select the Python 3.12 interpreter from the project's `.venv` directory.

If the interpreter is not detected, select **Enter interpreter path** and locate it manually:

| Operating system | Interpreter path (relative to project root) |
| --- | --- |
| Windows | `.venv\Scripts\python.exe` |
| macOS / Linux | `.venv/bin/python` |

### Select the Jupyter kernel

1. Open a project `.ipynb` notebook in VS Code.
2. Click **Select Kernel** (or the current kernel name) in the top-right corner.
3. Choose **Python Environments**.
4. Select the Python 3.12 environment associated with this project's `.venv` directory.

If VS Code asks to install `ipykernel`, first check that the correct environment is selected and run `uv sync --locked` again. The project is intended to include `ipykernel` as a development dependency.

## 6. Verify the installation

Run the following commands in the terminal:

```bash
uv run --locked python --version
uv run --locked python -c "import numpy, pandas, matplotlib, seaborn, sklearn, scipy, ipykernel; print('All required packages imported successfully!')"
```

Expected output (the Python patch version may differ):

```text
Python 3.12.x
All required packages imported successfully!
```

To confirm that the notebook is using the correct Python environment, run this code in a notebook cell:

```python
import sys
print(sys.executable)
```

The printed path should point to the `.venv` directory inside this repository.

## 7. Run the project notebooks

Open the project notebooks in VS Code and select the correct kernel. Run the EDA notebook first, followed by any subsequent preprocessing, clustering or evaluation notebooks in their documented order.

Use **Run All** to execute a notebook from top to bottom. If a notebook requires input data or an output from an earlier notebook, make sure it is available at the path specified in that notebook. Keep the original folder structure and use relative file paths where possible.

## 8. Add or remove dependencies (only if needed)

If your part of the project needs an additional library, use uv rather than pip:

```bash
uv add package-name
```

Replace `package-name` with the actual package name. For development-only tools, use:

```bash
uv add --dev package-name
```

To remove an unused dependency:

```bash
uv remove package-name
```

When dependencies change, commit both `pyproject.toml` and `uv.lock` so that teammates can reproduce the updated environment.

## 9. Team collaboration with Git

The team uses the `main` branch for its sequential workflow. Coordinate with teammates to avoid overlapping changes. Before starting your work on an existing, clean local clone, get the latest changes and synchronise the environment:

```bash
git pull --ff-only origin main
uv sync --locked
```

After completing your assigned work, save your notebooks and review the changes:

```bash
git status
```

Stage only the files you intend to share, then commit and push:

```bash
git add -- path/to/changed-notebook.ipynb
git commit -m "Complete assigned project work"
git push origin main
```

Replace the example notebook path and commit message with the actual file path and a meaningful message. If you also changed dependency files or documentation, stage those as appropriate. Push requires write access to the repository. If a push is rejected or a pull cannot fast-forward, coordinate with the team rather than force-pushing.

### Files to share and files to ignore

| Commit to GitHub | Do not commit |
| --- | --- |
| `README.md` | `.venv/` |
| `pyproject.toml` | `__pycache__/` |
| `uv.lock` | `.ipynb_checkpoints/` |
| `.python-version` | `.env` or other secrets |
| `.gitignore` | Local IDE settings (unless shared intentionally) |
| Project notebooks and permitted project data | Private or unauthorised data |

## Quick start

For team members who already have Git, uv and VS Code installed:

```bash
git clone https://github.com/hidella-sand/credit-card-segmentation.git
cd credit-card-segmentation
uv sync --locked
code .
```

Select the `.venv` Python interpreter and Jupyter kernel in VS Code, then open and run the notebooks.
