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





---

## 10. Project Overview

This project focuses on credit card customer segmentation using unsupervised machine learning. The main goal is to identify different groups of customers based on their spending habits, credit card usage, payment behaviour and cash-advance activity.

Not all credit card customers behave in the same way. Some customers frequently use their cards for purchases, some regularly pay their balances in full, and others mainly use cash advances.

By identifying these different customer groups, financial institutions can better understand their customers and develop more suitable services, marketing campaigns and customer support strategies.

Since the dataset does not contain predefined customer segment labels, we use an unsupervised learning algorithm called K-means clustering to discover these groups.

## 11. Project Objectives

- Understand credit card customer behaviour through data analysis.
- Identify missing values, unusual values and other data quality issues.
- Select suitable features for customer segmentation.
- Prepare the data for machine learning.
- Apply K-means clustering to identify customer groups.
- Compare different clustering models and select a suitable number of clusters.
- Understand and explain the characteristics of each customer segment.
- Suggest practical business actions for each segment.

## 12. Dataset

The dataset contains credit card activity recorded over a six-month period.

| Property | Description |
| --- | --- |
| Dataset | `Project1_dataset.csv` |
| Number of customers | 8,500 |
| Total columns | 18 |
| Numerical features | 17 |
| Customer identifier | `customer_id` |
| Observation period | 6 months |
| Learning type | Unsupervised learning |
| Target variable | Not available |

Each row represents one customer, and each column provides information about their credit card activity.

The dataset contains information related to:

- Account balances
- Purchase amounts
- Purchase frequencies
- Installment purchases
- Cash advances
- Credit limits
- Payments and minimum payments
- Full-payment proportions

The currency of the financial amounts is not specified in the project description. Therefore, all financial amounts are presented in their original recorded units.

## 13. Project Structure

| File / Folder | Description |
| --- | --- |
| `01_EDA_Sandeep.ipynb` | Exploratory data analysis and identification of data quality issues |
| `02_clustering_Manikanta.ipynb` | Data preprocessing, feature selection, clustering and model evaluation |
| `03_segment_profiles_Kevin.ipynb` | Customer segment analysis and business recommendations |
| `Project1_dataset.csv` | Original credit card customer dataset |
| `outputs/customer_segments.csv` | Final customer cluster assignments |
| `pyproject.toml` | Python project configuration and dependencies |
| `uv.lock` | Locked dependency versions |
| `.python-version` | Required Python version |
| `.gitignore` | Files and folders excluded from Git |
| `README.md` | Project documentation and setup instructions |

## 14. Project Workflow

The project is divided into three main stages.

| Stage | Process | Output |
| --- | --- | --- |
| 1 | Exploratory Data Analysis | Understanding of the dataset and recommendations for preprocessing |
| 2 | Data Preprocessing and Clustering | Four customer clusters and customer assignments |
| 3 | Customer Segment Profiling | Customer profiles and business recommendations |

The original dataset is used throughout the project. The first notebook investigates the data without modifying the original CSV file. The second notebook prepares the data, builds the clustering model and exports the customer assignments. The third notebook combines these assignments with the original dataset to understand each customer segment.

## 15. Exploratory Data Analysis (EDA)

**Notebook:** [01_EDA_Sandeep.ipynb](01_EDA_Sandeep.ipynb)

The purpose of exploratory data analysis is to understand the dataset before applying machine learning.

The following activities were completed:

- Dataset structure and data type analysis
- Missing value analysis
- Duplicate record detection
- Data range and consistency checks
- Descriptive statistical analysis
- Feature distribution analysis
- Outlier investigation
- Purchase and cash-advance behaviour analysis
- Pearson and Spearman correlation analysis
- Exploration of additional features

### Key Findings

| Finding | Result |
| --- | ---: |
| Total customers | 8,500 |
| Unique customer IDs | 8,500 |
| Duplicate records | 0 |
| Customers with missing values | 299 |
| Missing minimum-payment values | 298 |
| Missing credit-limit values | 1 |
| Negative numerical values | 0 |
| Customers with zero purchase spending | 22.84% |
| Customers with no recorded cash advances | 51.81% |
| Customers with zero recorded full-payment proportion | 66.19% |

The analysis showed that several financial features have strongly right-skewed distributions. For example, the median purchase amount was 360, while the maximum purchase amount was 49,039.57.

Some features also contained similar information. Purchase amount and full purchases had a strong Pearson correlation of approximately 0.92, while cash-advance frequency and cash-advance count had a Spearman correlation of approximately 0.98.

Using several features that represent the same behaviour could give that behaviour too much importance during clustering.

We also identified some unclear feature definitions and unusual values. These were investigated instead of automatically removing them.

### EDA Outcome

Based on these findings, we recommended testing log transformations, feature scaling, median imputation and a smaller set of features that represent different types of customer behaviour.

The original dataset was kept unchanged.

## 16. Data Preprocessing

**Notebook:** [02_clustering_Manikanta.ipynb](02_clustering_Manikanta.ipynb)

Data preprocessing prepares the original dataset for the clustering algorithm.

K-means is a distance-based algorithm. Therefore, features with large numerical values can have too much influence on the clustering results if the data is not prepared correctly.

### Missing Value Handling

Median imputation was used to replace missing values in the selected model features.

The median was selected because it is less affected by extremely large values than the mean.

### Log Transformation

The `log1p()` transformation was applied to selected features with right-skewed distributions.

This transformation reduces the influence of extremely large values while keeping zero values unchanged.

### Feature Scaling

`StandardScaler` was used to standardize the features.

This allows features with different numerical ranges, such as purchase amounts and purchase frequencies, to contribute to the clustering process on a more comparable scale.

### Feature Engineering

A new feature called `balance_to_limit` was calculated.

**Balance-to-limit ratio = Account balance / Credit limit**

This feature helps us understand how much of a customer's recorded credit limit is being used by their account balance.

For example, a customer with a balance of 500 and a credit limit of 1,000 has a balance-to-limit ratio of 50%.

Values above 100% were retained because they may represent meaningful customer behaviour or differences in how the data was recorded.

### Final Selected Features

The final clustering model uses seven features.

| Feature | Purpose |
| --- | --- |
| `purchases_amount` | Understand how much customers spend |
| `purchases_frequency` | Understand how frequently customers make purchases |
| `nr_cash_advances` | Identify cash-advance activity |
| `balance_account` | Understand recorded account balances |
| `balance_to_limit` | Measure balance relative to the credit limit |
| `payments` | Understand recorded payment amounts |
| `full_payment_prc` | Understand full-payment behaviour |

The customer ID was excluded from clustering because it is only an identifier and does not describe customer behaviour.

Other features were excluded because they contained overlapping information, unclear definitions, missing values or limited variation.

## 17. K-Means Clustering

K-means is an unsupervised machine learning algorithm that groups similar data points into clusters.

The algorithm works by selecting cluster centres, assigning customers to their nearest cluster centre and repeatedly updating the centres until the clustering process converges.

We selected K-means because:

- The dataset does not contain predefined customer labels.
- The selected features are numerical.
- The algorithm is suitable for grouping similar customers.
- The resulting customer groups are relatively easy to understand and explain.

### Model Development

Three different feature configurations were tested.

| Configuration | Description |
| --- | --- |
| Raw scaled | Original selected features with standardization |
| Log scaled | Selected skewed features transformed using `log1p`, followed by standardization |
| Log with balance ratio | Log transformation and standardization, with credit limit replaced by the balance-to-limit ratio |

For each configuration, we tested between 2 and 8 clusters, resulting in 21 model configurations.

The dataset was divided into two parts.

| Data subset | Percentage | Customers |
| --- | ---: | ---: |
| Fitting data | 80% | 6,800 |
| Check data | 20% | 1,700 |

The preprocessing parameters and cluster centres were calculated using only the fitting data during model evaluation.

The check data was used to compare the clustering results.

## 18. Model Evaluation and Selection

Since this is an unsupervised learning problem, there are no predefined labels to calculate traditional classification accuracy.

Instead, we used the following evaluation methods.

| Evaluation method | Purpose |
| --- | --- |
| Elbow Method | Understand how clustering inertia changes as the number of clusters increases |
| Silhouette Score | Measure how well customers fit within their own clusters compared with other clusters |
| Adjusted Rand Index (ARI) | Measure the stability of cluster assignments across repeated model fits |
| Cluster Size Analysis | Check whether the model produces reasonably sized customer groups |
| Customer Profile Analysis | Understand whether the resulting clusters have meaningful differences |

### Model Comparison

| Feature configuration | Clusters | Silhouette Score | Mean ARI |
| --- | ---: | ---: | ---: |
| Raw scaled | 2 | 0.407 | 0.955 |
| Log scaled | 4 | 0.278 | 0.970 |
| Log with balance ratio | 2 | 0.285 | 0.992 |
| Log with balance ratio | 3 | 0.296 | 0.981 |
| **Log with balance ratio** | **4** | **0.317** | **0.979** |
| Log with balance ratio | 5 | 0.299 | 0.977 |

### Final Model Selection

The selected model uses four clusters, log-transformed features and the balance-to-limit ratio.

| Evaluation metric | Result |
| --- | ---: |
| Number of clusters | 4 |
| Number of input features | 7 |
| Check-set silhouette score | 0.317 |
| Mean Adjusted Rand Index | 0.979 |
| Minimum Adjusted Rand Index | 0.957 |
| Smallest check-set cluster | 14.7% |

Although the two-cluster baseline achieved a higher silhouette score in its own feature space, it provided a more basic understanding of customer behaviour.

The four-cluster model was selected because it identified more meaningful differences in spending, repayment and cash-advance behaviour while maintaining high clustering stability.

The effect of including minimum payments was also tested. Adding this feature produced a silhouette score of 0.291 and an ARI of 0.859 compared with the selected model. Therefore, we kept the smaller feature set.

After selecting the final model, it was fitted again using all 8,500 customers.

### Cluster Visualisation

Principal Component Analysis (PCA) was used to reduce the prepared data to two dimensions for visualisation.

PCA was only used to display the customer clusters. The actual clustering model uses all seven selected features.

## 19. Customer Segment Analysis

**Notebook:** [03_segment_profiles_Kevin.ipynb](03_segment_profiles_Kevin.ipynb)

After clustering, the customer assignments were combined with the original dataset using the customer ID.

We analysed each cluster using its original feature values to understand the characteristics of each customer group.

The median was used for several financial measurements because it is less affected by extreme values.

### Final Customer Segments

| Cluster | Customer Segment | Customers | Share |
| --- | --- | ---: | ---: |
| 0 | Light purchasers | 1,803 | 21.21% |
| 1 | Frequent purchasers with higher balances | 3,069 | 36.11% |
| 2 | Frequent purchasers with high full-payment rates | 1,347 | 15.85% |
| 3 | Cash-advance users | 2,281 | 26.84% |
| **Total** | **All customers** | **8,500** | **100%** |

Individual percentages are rounded.

### Segment Comparison

| Metric | Cluster 0 | Cluster 1 | Cluster 2 | Cluster 3 |
| --- | ---: | ---: | ---: | ---: |
| Median purchase amount | 240.47 | 983.77 | 939.51 | 0.00 |
| Median purchase frequency | 33.33% | 83.33% | 91.67% | 0.00% |
| Median account balance | 45.46 | 1,534.29 | 92.01 | 1,667.27 |
| Median balance-to-limit ratio | 1.75% | 51.92% | 2.58% | 67.79% |
| Median payment amount | 286.31 | 1,333.45 | 1,142.08 | 809.81 |
| Median full-payment proportion | 0.00% | 0.00% | 81.82% | 0.00% |
| Median cash-advance count | 0 | 0 | 0 | 5 |
| Customers using cash advances | 15.20% | 48.48% | 8.31% | 97.41% |

### Cluster 0 — Light Purchasers

These customers generally have lower purchase amounts, lower purchase frequencies and very low account balances.

They use their credit cards less frequently compared with the two frequent-purchase groups.

### Cluster 1 — Frequent Purchasers with Higher Balances

This is the largest customer segment.

These customers frequently use their credit cards for purchases and have relatively high purchase amounts. They also maintain higher balances relative to their credit limits.

Their recorded full-payment proportions are generally low.

### Cluster 2 — Frequent Purchasers with High Full-Payment Rates

These customers frequently use their credit cards for purchases and have relatively high purchase amounts.

However, compared with Cluster 1, they maintain much lower account balances and have a much higher full-payment proportion.

This shows why payment behaviour is important when identifying customer segments.

### Cluster 3 — Cash-Advance Users

This group is mainly characterised by cash-advance activity rather than regular purchases.

Approximately 97.41% of customers in this segment have used cash advances. They also have the highest median balance-to-limit ratio among the four groups.

Although the median purchase amount is zero, some customers in this segment still use their credit cards for purchases.

## 20. Business Recommendations

Different customer groups have different needs and usage patterns. Therefore, financial institutions could test different strategies for each segment.

| Segment | Proposed Business Action | Success Measurement |
| --- | --- | --- |
| Light purchasers | Offer a small one-time reward for an eligible everyday purchase | Percentage making an eligible purchase within 30 days |
| Frequent purchasers with higher balances | Provide spending summaries and optional balance reminders | Percentage enabling balance reminders within 30 days |
| Frequent purchasers with high full-payment rates | Introduce a purchase reward for repeated card usage | Average purchase spending per assigned customer over 60 days |
| Cash-advance users | Provide information about cash-advance costs and repayment tools | Percentage opening a repayment tool within 30 days |

These recommendations are based on the observed behaviour of each customer segment.

They should be tested using treatment and control groups before being introduced to a larger customer population. The current dataset does not contain campaign-response information, so the effectiveness of these recommendations has not been measured.

## 21. Final Output

The final clustering results are stored in:

[outputs/customer_segments.csv](outputs/customer_segments.csv)

The output file contains 8,500 customer records and two columns.

| Column | Description |
| --- | --- |
| `customer_id` | Unique customer identifier |
| `cluster` | Assigned customer cluster (0, 1, 2 or 3) |

Every customer in the original dataset has exactly one cluster assignment.

The cluster numbers are identifiers only. They do not represent rankings, customer quality or financial risk levels.

The output file can be combined with the original dataset for further customer analysis and business reporting.

## 22. Project Limitations

Although the project identified meaningful customer segments, there are some limitations.

- The dataset represents only a six-month observation period.
- Some feature definitions are unclear.
- Some features contain missing or unusual values.
- K-means assigns every customer to a cluster, even when customer behaviours overlap.
- Customer groups may change over time.
- The dataset does not contain campaign-response or loan-default information.
- The clustering results have not been validated using an independent future dataset.

The identified customer segments should be used to understand customer behaviour and support business analysis. They should not be used directly to make credit approval or credit risk decisions.

## 23. Future Improvements

The project could be extended in several ways.

- Compare K-means with DBSCAN, hierarchical clustering and Gaussian Mixture Models.
- Test additional feature engineering methods.
- Evaluate the clustering model using newer customer data.
- Monitor how customer segments change over time.
- Develop an interactive dashboard to explore customer segments.
- Save the trained preprocessing pipeline and clustering model for future use.
- Test the proposed business recommendations using actual campaign-response data.

## 24. Team Contributions

The project was completed as a group, with each member responsible for a different stage of the machine learning workflow.

| Team Member | Responsibility |
| --- | --- |
| Sandeep Hidellarachchi 100008335| Exploratory data analysis, data quality investigation, statistical analysis and feature recommendations |
| Manikanta Engalligi 100008155 | Data preprocessing, feature engineering, K-means clustering, model comparison and evaluation |
| Kevin Luke Prashanth 100008184 | Customer segment profiling, visualisation, business recommendations and interpretation of results |

Each stage builds on the findings and outputs of the previous stage.

## 25. Conclusion

In this project, we applied unsupervised machine learning to identify meaningful customer segments from a dataset of 8,500 credit card customers.

We first explored the dataset to understand customer behaviour and identify data quality issues. We then prepared the data, selected suitable features and compared different K-means clustering models.

The final model identified four customer segments with different spending, repayment and cash-advance behaviours.

The results showed that customers with similar purchase amounts can have very different payment and account balance behaviours. This demonstrates the importance of considering multiple features rather than grouping customers based only on their spending.

Overall, this project demonstrates how exploratory data analysis, data preprocessing, unsupervised machine learning and business analysis can be combined to better understand customer behaviour and support business decisions.

---

**Academic Project**

- **University:** SRH University of Applied Sciences
- **Programme:** MSc Computer Science – Big Data and Artificial Intelligence
- **Module:** AI Use Cases
- **Project:** Project 1 – Credit Card Customer Segmentation
- **Year:** 2026

---
