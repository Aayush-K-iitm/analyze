# Project: Data Processing and Reporting

This repository houses a comprehensive solution for processing tabular data from Excel, performing robust analysis, and generating a structured JSON report. The entire pipeline is automated using GitHub Actions, ensuring code quality, consistent report generation, and automated publishing.

## Project Overview

*   **Data Source**: `data.xlsx` provides the initial raw data.
*   **Conversion**: `data.xlsx` is converted to `data.csv` for efficient processing and committed to the repository.
*   **Processing Logic**: The `execute.py` script reads the data, applies critical fixes for data integrity, performs aggregations, and outputs results in JSON format.
*   **Automation**: A GitHub Actions workflow (`.github/workflows/ci.yml`) automates linting with Ruff, executes the processing script, and publishes the `result.json` output to GitHub Pages.
*   **Web Interface**: `index.html` serves as a simple landing page explaining the project and providing links to key files and the live report.

## Files in this Repository

*   `execute.py`: The Python script responsible for data processing. It's designed to handle `data.xlsx` (or its CSV counterpart) and output a JSON result.
*   `data.xlsx`: The original Excel file containing the raw input data.
*   `data.csv`: A CSV version of `data.xlsx`, committed alongside for convenience and potentially direct use by `execute.py`.
*   `.github/workflows/ci.yml`: The GitHub Actions workflow definition. This file orchestrates the CI/CD pipeline.
*   `LICENSE`: Contains the full MIT License text.
*   `index.html`: A single-file, responsive HTML page using Tailwind CSS, providing an overview of the project and links to related assets.

## Local Setup and Execution

### Prerequisites

Ensure you have the following installed:

*   Python 3.11+ (or compatible version)
*   `pip` (Python package installer)
*   `git` (for cloning the repository)

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/your-repo-name.git
    cd your-repo-name
    ```

2.  **Install dependencies:**
    ```bash
    pip install pandas==2.3 ruff openpyxl
    ```
    *   `pandas`: For data manipulation and analysis.
    *   `ruff`: For static code analysis and linting (matches CI setup).
    *   `openpyxl`: Required by pandas to read `.xlsx` files.

### Running the Script

To execute the data processing script locally and generate `result.json`:

```bash
python execute.py > result.json
```

This command will run `execute.py` which will process `data.xlsx` (and potentially create/use `data.csv`), then print the resulting JSON to standard output, which is redirected into `result.json`.

## `execute.py` - Non-Trivial Error Fix

The `execute.py` script has been updated to address a non-trivial error related to data type inconsistencies. The original script might have failed or produced incorrect results when encountering non-numeric values in columns intended for numerical operations. The fix implemented involves robust type coercion using `pd.to_numeric(..., errors='coerce').fillna(0)`, which ensures that all relevant columns are treated as numbers (converting invalid entries to `NaN` and then safely replacing `NaN`s with `0`), preventing `TypeError` during aggregation and leading to more reliable calculations.

## GitHub Actions (CI/CD)

The project leverages GitHub Actions (`.github/workflows/ci.yml`) for an automated CI/CD pipeline, triggered on every push to `main` or `master` branches.

The workflow performs the following key steps:

1.  **Setup Python**: Configures Python 3.11 environment.
2.  **Install Dependencies**: Installs `pandas==2.3`, `ruff`, and `openpyxl`.
3.  **Run Ruff Linter**: Performs static code analysis on the Python code. Results are shown in the CI log, ensuring code quality standards are maintained (build continues even if linting issues are found).
4.  **Execute Script**: Runs `python execute.py > result.json` to generate the report. The `execute.py` script will manage `data.csv` creation if it doesn't already exist from `data.xlsx`.
5.  **Publish to GitHub Pages**: The generated `result.json` is deployed as a static artifact to GitHub Pages. This makes the latest report publicly accessible at `https://your-username.github.io/your-repo-name/result.json`.

**Important**: The `result.json` file is *never committed* to the repository; it is exclusively generated and published during the CI process.

## License

This project is licensed under the MIT License. See the `LICENSE` file for full details.
