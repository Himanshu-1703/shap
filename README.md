# XAI : Explainable AI Case Studies with SHAP and LIME

[![Repo Size](https://img.shields.io/github/repo-size/Himanshu-1703/XAI)](https://github.com/Himanshu-1703/XAI)
[![License](https://img.shields.io/github/license/Himanshu-1703/XAI)](https://github.com/Himanshu-1703/XAI)
[![Last Commit](https://img.shields.io/github/last-commit/Himanshu-1703/XAI)](https://github.com/Himanshu-1703/XAI/commits)
[![Open Issues](https://img.shields.io/github/issues/Himanshu-1703/XAI)](https://github.com/Himanshu-1703/XAI/issues)
[![Stars](https://img.shields.io/github/stars/Himanshu-1703/XAI?style=social)](https://github.com/Himanshu-1703/XAI/stargazers)
[![Forks](https://img.shields.io/github/forks/Himanshu-1703/XAI?style=social)](https://github.com/Himanshu-1703/XAI/network/members)

A hands-on collection of notebooks and examples that demonstrate Explainable AI techniques, primarily SHAP and LIME,across classification, regression, and deep learning models. The project includes ready-to-run environments via requirements.txt and a uv.lock for fast, reproducible setups.

## Highlights

- End-to-end case studies for regression and classification
- SHAP and LIME usage for global and local explanations
- Examples spanning tree-based, linear, boosted, and deep learning models
- Reproducible environments with `requirements.txt`, `pyproject.toml`, and `uv.lock`

## Repository Structure

- Shap-introduction : Introductory notebooks for SHAP concepts and workflows
- Regression-Case-Study : End-to-end regression case study with model explainability
- Classification-Case-Study : End-to-end classification case study with model explainability
- Deep-Learning-SHAP : SHAP usage with deep learning models
- main.py : Simple entry script stub

## Getting Started

Prerequisites:
- Git
- Python 3.10+ (the repository includes a .python-version file set to 3.13; 3.10 or newer is recommended)
- Optional: uv (for fast, deterministic installs)
- Optional: JupyterLab or VS Code for working with notebooks

### 1) Clone the repository

```bash
git clone https://github.com/Himanshu-1703/XAI.git
cd XAI
```

### 2) Set up the environment

Choose one of the methods below.

#### Option A: Python venv + pip

```bash
# Create and activate a virtual environment
python -m venv .venv
# On macOS/Linux
source .venv/bin/activate
# On Windows (Powershell)
.venv\Scripts\Activate.ps1

# Upgrade pip and install dependencies
pip install --upgrade pip
pip install -r requirements.txt

# (Optional) Install JupyterLab to run notebooks locally
pip install jupyterlab
```

#### Option B: uv (recommended for speed and reproducibility)

If you don't have uv installed:

```bash
# Using pipx (recommended)
pipx install uv
# or using pip
pip install uv
```

Then sync the environment from pyproject.toml and uv.lock:

```bash
uv sync
```

This will create a .venv and install all dependencies deterministically. To run commands in this environment:

```bash
uv run python main.py
# Launch JupyterLab (if installed in the env)
uv run jupyter lab
# or run a temporary tool without installing it to the env
uvx jupyterlab
```

Alternatively, to install from requirements.txt with uv:

```bash
uv pip install -r requirements.txt
```

## Usage

- Run the example script:

```bash
# venv
python main.py

# uv
uv run python main.py
```

- Work with notebooks:
  - Open the notebooks in your preferred IDE (e.g., VS Code) and select the .venv kernel.
  - Or start JupyterLab:
    - venv: `jupyter lab` (if installed)
    - uv: `uv run jupyter lab` or `uvx jupyterlab`

Some notebooks may fetch datasets using kagglehub. If prompted or if a notebook expects it, configure your Kaggle API credentials. See: https://github.com/Kaggle/kaggle-api#api-credentials

## Configuration and Dependencies

- Core dependencies are declared in pyproject.toml.
- requirements.txt lists a compatible set of packages for pip users.
- uv.lock pins exact versions for deterministic installs with uv.

If you encounter version-related issues, consider using the uv workflow (`uv sync`) or a Python version that matches .python-version.

## Contributing

Contributions are welcome! Feel free to open issues for bugs, questions, or feature requests, and submit pull requests with improvements. If contributing notebooks, please ensure cells are cleared before committing or use tools to minimize output size.

## License

This repository currently does not include an explicit license file. If you intend to use or distribute this work, please add a license to clarify permissions. Learn more: https://docs.github.com/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository

## Acknowledgments

- SHAP (SHapley Additive exPlanations)
- LIME (Local Interpretable Model-agnostic Explanations)
- The open-source ML ecosystem that makes explainability practical
