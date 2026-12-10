# SCM
# Welcome to the Repository!

Before you start coding, here's what you need to do to make sure everyone has the same setup and to avoid library-related bugs.

## 🛠️ Initial Setup (One-Time Only)

### 1. Create the Virtual Environment

Open a terminal in the project directory and run:

```bash
python -m venv .venv
```

A `.venv` folder will be created. It is already ignored by Git thanks to the `.gitignore` file.

---

### 2. Activate the Environment in VS Code

1. Press **`Ctrl + Shift + P`**.
2. Type **`Python: Select Interpreter`**.
3. Select the interpreter whose path contains **`.venv`**.

**On Windows:** If you encounter a red error message when activating the terminal, open PowerShell as an **Administrator** and run:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

---

### 3. Install the Required Dependencies

Once you see `(.venv)` at the beginning of your terminal prompt, install all the project's dependencies by running:

```bash
pip install -r requirements.txt
```

---

## 🔄 Workflow (For Everyone)

### Adding a New Library

If you need a new library (e.g., `seaborn`), always follow these three steps:

1. **Install it:**
   ```bash
   pip install library_name
   ```

2. **Update the dependency list:**
   ```bash
   pip freeze > requirements.txt
   ```

3. **Share the changes:**

   Commit and push the updated `requirements.txt` file to Git so everyone can access the new dependencies.

### Getting the Latest Changes from Others

When you run `git pull` and notice that the `requirements.txt` file has changed, simply run:

```bash
pip install -r requirements.txt
```

---

## Biogeme Generated Files

Biogeme automatically generates output files during model estimation, such as `.html`, `.yaml`, and `.iter` files, as well as configuration files such as `biogeme.toml`.

To keep the Git repository clean and focused on source code and notebooks, these generated files are ignored by Git in `code/weekly_projects/`, `code/main_project/` (they are written to `code/main_project/outputs/biogeme/`) and `code/geopolis_project/`.

**Important:**
- These files are still generated and saved locally on your computer when running Biogeme.
- They can be opened and used locally to inspect estimation results.
- They are not included in Git commits or pushed to the remote repository, as long as they remain untracked and ignored by Git.

This setup helps prevent automatically generated files from cluttering the shared repository while allowing each team member to run and inspect their models locally.

**Note:** `.gitignore` does not delete local files or provide a backup. If estimation results need to be shared with the team, they should be exported or committed explicitly using an agreed-upon workflow.

---

## 📁 Project Structure

The repository is organized as follows:

```text
SCM/
├── .venv/                      # Local environment, not tracked by Git
├── .gitignore
├── README.md                   # Setup instructions
├── requirements.txt            # Python dependencies
│
├── data/
│   ├── DCE/
│   │   ├── Investment Preferences Survey_ ... (réponses).xlsx   # raw survey export (76 responses)
│   │   └── DCE_estimation_data.csv                              # dataset used for estimation (written by 02)
│   ├── GEOPOLIS/
│   │   ├── SCM_2026_transactions_student_FINAL.xlsx
│   │   └── SCM_menus_sustainability_student_FINAL.xlsx
│   └── week3/, week4/, week5/  # data of the weekly exercises
│
└── code/
    ├── weekly_projects/        # weekly exercises (one folder per member)
    │
    ├── main_project/           # Part 1: DCE on investment funds
    │   ├── 01_DCE_design.ipynb       # design of the choice experiment
    │   ├── 02_DCE_estimation.ipynb   # data preparation, models and results
    │   └── outputs/
    │       ├── design/         # design files written by 01 (CSV)
    │       ├── tables/         # result tables written by 02 (CSV)
    │       ├── figures/        # figures written by 02 (PNG)
    │       └── biogeme/        # Biogeme result files (.html, .yaml, .iter), not tracked by Git
    │
    └── geopolis_project/       # Part 2: Géopolis cafeteria choices
        ├── geopolis_model.ipynb
        └── output/             # choice datasets (long and wide format)
```

## ▶️ How to Reproduce Part 1 (DCE)

1. Install the environment (see *Initial Setup* above).
2. *(Optional)* Run `code/main_project/01_DCE_design.ipynb`: it regenerates the design files in `outputs/design/`. The estimation notebook does not need them.
3. Run `code/main_project/02_DCE_estimation.ipynb` from top to bottom. It reads the raw survey export in `data/DCE/`, writes the estimation dataset `data/DCE/DCE_estimation_data.csv`, the tables in `outputs/tables/`, the figures in `outputs/figures/` and the Biogeme files in `outputs/biogeme/`.
