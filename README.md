# Simon's Algorithm — Quantum Computing Assignment 2

## Secret String

Chosen 5-bit secret string: `s = 10110`

## Repository Contents

| File                             | Description                                           |
| -------------------------------- | ----------------------------------------------------- |
| `partA_workbook.ipynb`         | Part A — Reference 3-bit Simon circuit (`s = 011`) |
| `partB_workbook.ipynb`         | Part B — 5-bit Simon implementation (`s = 10110`)  |
| `part_c_simon_solver.py`       | Part C — Classical post-processing to recover `s`  |
| `simon_assignment_report.docx` | Report with explanations and results                  |

## How to Run

**1. Install dependencies**

```bash
pip install qiskit qiskit-aer matplotlib
```

**2. Run Part A** — Open `partA_workbook.ipynb` and run all cells.
Verifies the 3-bit reference implementation for `s = 011`.

**3. Run Part B** — Open `partB_workbook.ipynb` and run all cells.
Executes the 5-bit Simon circuit (2000 shots) and prints all measured bitstrings `u` (excluding `00000`).

**4. Run Part C**

```bash
python part_c_simon_solver.py
```

Solves the system `Us = 0 (mod 2)` using the measured bitstrings from `Part B`  to recover `s`.

## Result

The quantum circuit produced 15 distinct non-trivial bitstrings.
Classical post-processing solves `Us = 0 (mod 2)` and recovers:

```
s = 01101  (Qiskit bit order)
s = 10110  (actual secret string, after reversing bit order)
```

The recovered string matches the original secret string `10110`. ✓
