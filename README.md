# credit-card-segmentation
AI Use Cases Project 1 — Credit card customer segmentation


# Credit Card Customer Segmentation

**AI Use Cases | Project 1**

This project explores credit card customer behaviour using unsupervised machine learning. The objective is to identify groups of customers with similar spending, payment and credit usage patterns, and interpret the resulting segments from a business perspective.

## Project Workflow

1. Exploratory Data Analysis (EDA)
2. Data preprocessing and clustering
3. Cluster evaluation and customer segment interpretation

## Getting Started

### 1. Prerequisites

- [Git](https://git-scm.com/downloads)
- [uv](https://docs.astral.sh/uv/getting-started/installation/)
- [Visual Studio Code](https://code.visualstudio.com/) with the Python and Jupyter extensions (if using VS Code)

### 2. Clone the Repository

Open a terminal and run:

```bash
git clone https://github.com/hidella-sand/credit-card-segmentation.git
cd credit-card-segmentation
```

### 3. Set Up the Virtual Environment and Dependencies

Once `pyproject.toml` and `uv.lock` are available in the repository, run:

```bash
uv sync
```

This automatically creates the project-specific `.venv` and installs the dependencies using the lockfile. No manual activation is required when using `uv run`.

**First-time project setup only:** If `pyproject.toml` does not exist yet, initialise the project and install the initial dependencies:

```bash
uv init --bare --python 3.12
uv add numpy pandas matplotlib seaborn scipy scikit-learn ipykernel jupyterlab
```

`uv add` creates the virtual environment automatically. The project maintainer should commit `pyproject.toml` and `uv.lock` so everyone can use `uv sync` thereafter. Add any additional notebook dependencies with `uv add <package-name>`.

### 4. Run the Jupyter Notebooks

**Option A — VS Code**

```bash
code .
```

Open the project folder in VS Code (manually if `code` is unavailable), open a notebook (`.ipynb`), select the `.venv` Python interpreter as the kernel, and click **Run All**. Once the notebooks and dataset are added, run the notebooks in workflow order, starting with EDA. Keep the dataset at the path expected by the notebooks.

**Option B — JupyterLab**

```bash
uv run jupyter lab
```

Open the notebooks in the browser, select the project's Python kernel, and run all cells in order.

## Updating an Existing Local Copy

```bash
git pull
uv sync
```

Run these commands before continuing work to retrieve the latest committed changes and synchronise dependencies (after the project dependency files have been committed).

> Do not commit the `.venv` folder. Commit the dependency files instead so that other contributors can reproduce the environment.
