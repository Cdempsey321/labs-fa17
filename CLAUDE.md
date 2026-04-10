# CLAUDE.md — AI Assistant Guide for labs-fa17

## Project Overview

This repository contains Jupyter notebook assignments for **Georgia Tech CSE 6040: Intro to Computing for Data Analysis (Fall 2017)**. It is an educational/courseware repository — not a traditional software project. The primary artifacts are `.ipynb` notebooks organized into 17 labs (Lab 0–16) covering Python fundamentals through machine learning.

## Repository Structure

```
labs-fa17/
├── lab0-sample/          # Sample notebook (orientation)
├── lab1-pyboot/          # Python bootcamp (basics, collections, exercises)
├── lab2-assoc_rule_mining/ # Association rule mining
├── lab3-mathrev/         # Math prerequisites review (PDF only)
├── lab4-fp/              # Floating-point arithmetic
├── lab5-regex/           # Regular expressions
├── lab6-www/             # Mining the web (HTML, BeautifulSoup, APIs)
├── lab7-tidy-pandas/     # Tidy data + Pandas
├── lab8-viz/             # Data visualization (matplotlib, seaborn, bokeh)
├── lab9-sql/             # SQL
├── lab10-numpy/          # Numpy
├── lab11-markov_chains/  # Markov chains / PageRank
├── lab12-linreg/         # Linear regression
├── lab13-logreg/         # Logistic regression
├── lab14-kmeans/         # K-means clustering
├── lab15-pca-svd/        # PCA + SVD
├── lab16-eigenfaces/     # Eigenfaces (optional)
├── datasets/             # Shared data files (CSV, NPY, HTML, TXT, ZIP)
└── README.md             # Lab index with links
```

## Notebook Conventions

### Naming
- Labs with a single notebook use `main.ipynb`
- Labs with multiple parts use `part0.ipynb`, `part1.ipynb`, etc. or numbered prefixes like `0-basics.ipynb`
- Some labs include supplemental notebooks prefixed with `notes-` (e.g., `notes-linreg.ipynb`)
- Optional content is marked with `--OPTIONAL` in the filename

### Exercise Structure
Each notebook follows a consistent pattern:
1. **Markdown cell** describes the exercise (e.g., `**Exercise 0** (1 point)`)
2. **Code cell** with stub: contains `# YOUR CODE HERE` and `raise NotImplementedError()`
3. **Test cell** with inline assertions: labeled `# <test_name>_test: Test cell`, uses `assert` statements, prints `"\n(Passed!)"` on success

### Testing
- Tests are **inline** in the notebooks — there is no separate test suite or test runner
- Tests use Python `assert` statements and occasionally `numpy.testing` utilities
- Some test cells load solution data from `datasets/` (files with `_soln` suffix: `.csv`, `.npy`, `.npz`)
- Test cells often use randomized inputs to prevent hardcoding

## Technology Stack

- **Language**: Python 3 (kernel: `python3`)
- **Notebook format**: Jupyter Notebook v4 (nbformat 4)
- **Key libraries**: numpy, pandas, scipy, matplotlib, seaborn, bokeh, requests, re, sqlite3
- **Platform references**: Azure Notebooks, Vocareum (autograder — `on_vocareum()` helper in some notebooks)

## Data Files

The `datasets/` directory contains shared data used across labs:
- CSV files (groceries, flights, tidy data, tips, titanic, iris, etc.)
- NumPy binary files (`.npy`, `.npz`) for solution verification
- HTML files for web scraping exercises
- Solution/reference files suffixed with `_soln`

Some labs also contain local data files and solution CSVs within their own directories (e.g., `lab9-sql/`, `lab11-markov_chains/`).

## Guidelines for AI Assistants

### Do
- Treat this as **read-only courseware** — changes should preserve the pedagogical structure
- Keep exercise stubs (`# YOUR CODE HERE` / `raise NotImplementedError()`) intact when modifying exercise cells
- Preserve test cells exactly — they are part of the grading contract
- Use the same Python libraries already present in the notebooks (numpy, pandas, scipy, etc.)
- When adding content, match the existing markdown style: `**Exercise N** (K points)` format
- Ensure notebooks remain compatible with Python 3 and Jupyter Notebook v4

### Don't
- Don't fill in student exercise stubs unless explicitly asked
- Don't modify or remove `_soln` data files — they are ground truth for test verification
- Don't add heavy dependencies beyond what's already used in the course
- Don't change the notebook kernel metadata
- Don't restructure the lab directory naming scheme (`labN-topic/`)

## Build / Run Commands

There is no build system. To work with the notebooks:

```bash
# Install Jupyter (if not already available)
pip install jupyter numpy pandas scipy matplotlib seaborn requests

# Run a notebook
jupyter notebook lab1-pyboot/0-basics.ipynb

# Execute a notebook non-interactively (for validation)
jupyter nbconvert --to notebook --execute <notebook.ipynb>
```

## Git Conventions

- Commits are descriptive and reference the lab number (e.g., "Released Lab 15 (PCA+SVD)")
- The `master` branch contains all released lab content
- No CI/CD pipeline is configured
