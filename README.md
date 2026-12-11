# Linear Algebra Fall 2026 — Semester Project
## Linear Regression & the Rayleigh Quotient

**Group Members:**
- Daniyal Ali — 24-3123
- Talha Anwar — 24-3080
- Muhammad Ibrahim Shoaib — 24-3046

---

## Requirements

- Python 3.10+
- Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Running the Notebooks

### Part A: Linear Regression from Scratch

```bash
jupyter notebook part_A.ipynb
```

Or execute non-interactively:

```bash
jupyter nbconvert --to notebook --execute part_A.ipynb --output part_A.ipynb
```

### Part B: The Rayleigh Quotient and Its Applications

```bash
jupyter notebook part_B.ipynb
```

Or execute non-interactively:

```bash
jupyter nbconvert --to notebook --execute part_B.ipynb --output part_B.ipynb
```

---

## Project Structure

```
.
├── part_A.ipynb              # Part A: Linear Regression from Scratch
├── part_B.ipynb              # Part B: Rayleigh Quotient & Applications
├── report.pdf                # Written report (LaTeX compiled)
├── requirements.txt          # Python dependencies
└── README.md                 # This file
```

---

## Notes

- Both notebooks use `np.random.seed(42)` and `random_state=42` for full reproducibility.
- All notebooks must be run from top to bottom without skipping cells.
- An internet connection is needed the first time seaborn downloads the Auto MPG dataset. If offline, download `mpg.csv` from https://github.com/mwaskom/seaborn-data/blob/master/mpg.csv and place it in the working directory.
- All manual implementations follow the project rules: no `np.linalg.inv`, `np.linalg.lstsq`, `np.linalg.pinv`, `np.linalg.qr`, `np.linalg.eig` inside implementations. `np.linalg.eigh` is used only for verification.
