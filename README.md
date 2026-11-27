# Python-project
Foundational procedural Python solutions to 10 real-world case studies using variables, loops, conditionals, strings, lists, nested lists, and tuples—without functions, dicts, sets, classes, or external libraries.
# Python Activity-Based Learning — 10 Case Studies Portfolio

A structured collection of 10 procedural Python case studies designed for activity-based learning and classroom evaluation. Each case study includes problem specifications, objectives, assumptions, algorithms, pseudocode, test cases, and runnable Python source code.

## Syllabus Compliance Statement

Every program in this repository is strictly authored using foundational procedural Python constructs from the prescribed syllabus:
- **Included:** Variables, data types, arithmetic/logical/comparison operators, conditionals (`if`/`elif`/`else`), `for` loops, string operations, numeric patterns, lists, 2D/nested lists, tuples, and tuple unpacking.
- **Excluded:** User-defined functions (`def`), dictionaries, sets, classes, and external third-party libraries.

This ensures every script aligns directly with introductory classroom instruction and passes strict syllabus-constrained evaluations cleanly.

---

## Repository Structure

```text
Python-Activity-Based-Learning/
├── README.md                                 # Overview of the 10 selected case studies
├── Python_Activity_Based_Learning_Report.pdf # Complete 42-page case studies report
└── src/
    ├── case01_scholarship.py
    ├── case02_electricity.py
    ├── case03_payroll.py
    ├── case04_atm.py
    ├── case05_pattern.py
    ├── case06_password_policy.py
    ├── case07_rle_compression.py
    ├── case08_marks_matrix.py
    ├── case09_shift_conflicts.py
    └── case10_canteen.py
```

---

## Case Studies Overview

| Case # | Problem # | Case Study Title | Script | Core Syllabus Concepts Applied |
| :--- | :--- | :--- | :--- | :--- |
| **Case 01** | Problem 1 | University Scholarship Allocation | `src/case01_scholarship.py` | Nested lists, multi-criteria conditionals, manual bubble sort, deterministic tie-breaking |
| **Case 02** | Problem 2 | Progressive Electricity Billing | `src/case02_electricity.py` | Slab-wise arithmetic operators, loop state tracking, month-over-month spike detection |
| **Case 03** | Problem 4 | Employee Payroll and Deduction Analysis | `src/case03_payroll.py` | Tuples, tuple unpacking, progressive tax brackets, formatted string tables |
| **Case 04** | Problem 13 | ATM Transaction Sequence Simulation | `src/case04_atm.py` | Lists of tuples, tuple unpacking, balance/limit state tracking, constraint validation loops |
| **Case 05** | Problem 27 | Advanced Numeric Pattern Generator | `src/case05_pattern.py` | Input range validation, nested `for` loops, hollow numeric diamond spacing & alignment |
| **Case 06** | Problem 29 | Password Policy Validation Engine | `src/case06_password_policy.py` | String traversal, character classification, 3+ repetition checks, substring scanning |
| **Case 07** | Problem 35 | Text Compression Using Character Runs | `src/case07_rle_compression.py` | Run-length encoding (RLE), index iteration, compression ratio & length comparison |
| **Case 08** | Problem 42 | Student Marks Matrix Analysis | `src/case08_marks_matrix.py` | 2D nested lists, row/column aggregation, topper tracking, low-average subject flagging |
| **Case 09** | Problem 48 | Tuple-Based Employee Shift Conflict Detection | `src/case09_shift_conflicts.py` | Tuples, tuple unpacking, pairwise nested comparisons, time interval overlap logic |
| **Case 10** | Problem 57 | Smart Canteen Order and Stock Management | `src/case10_canteen.py` | Parallel lists, nested order tuples, live inventory updates, EOD sales reconciliation |

---

## Detailed Summary of Case Studies

### Case 01: University Scholarship Allocation (`case01_scholarship.py`)
Evaluates scholarship applicants stored as nested lists `[student_id, name, [math, physics, chemistry], attendance_pct, family_income]`. Filters candidates on subject minimums ($\ge 60$), aggregate percentage ($\ge 75.0\%$), attendance ($\ge 80.0\%$), and family income ($\le 500,000$), then ranks qualifying applicants via bubble sort with tie-breaking by higher Math score and higher attendance.

### Case 02: Progressive Electricity Billing (`case02_electricity.py`)
Processes monthly `(month, units)` tuples using progressive consumption slabs, a fixed charge (`100.00`), a `5%` rebate for usage $\le 150$ units, and a `10%` surcharge when subtotal exceeds `2,000.00`. Tracks consecutive bills to flag `> 30%` month-over-month spikes.

### Case 03: Employee Payroll and Deduction Analysis (`case03_payroll.py`)
Unpacks employee tuples `(emp_id, name, basic_pay, ot_hours, incentive)` to calculate HRA (`20%` of basic), DA (`15%` of basic), overtime pay (`250.00/hr`), gross pay, PF (`12%` of basic), and progressive income tax slabs (`0%` up to `30,000`, `10%` from `30,001–60,000`, `20%` above `60,000`), outputting a formatted payroll statement and total net disbursement.

### Case 04: ATM Transaction Sequence Simulation (`case04_atm.py`)
Simulates sequential `(txn_id, txn_type, amount)` deposits and withdrawals starting from a `15,000.00` balance. Enforces positive amounts, multiples of `100` for withdrawals, a `10,000` single-withdrawal cap, a `25,000` daily withdrawal cap, and sufficient balance checks while logging approved/rejected counts.

### Case 05: Advanced Numeric Pattern Generator (`case05_pattern.py`)
Validates integer dimensions in the range `2 <= n <= 9` and renders a symmetric hollow numeric diamond using nested `for` loops and string alignment, printing row numbers on outer boundaries and spacing interior cells cleanly.

### Case 06: Password Policy Validation Engine (`case06_password_policy.py`)
Audits candidate passwords without regular expressions for minimum length (`8`), uppercase, lowercase, digit, and allowed special characters (`!@#$%^&*-_+=?`), three or more consecutive identical characters, and case-insensitive prohibited substrings (`"password"`, `"admin"`, `"1234"`, `"qwerty"`), reporting every violation found.

### Case 07: Text Compression Using Character Runs (`case07_rle_compression.py`)
Applies Run-Length Encoding (`<char><count>`) across strings using index iteration, calculates percentage space savings when compressed length is shorter than the original, and flags cases where compression is not beneficial so the original text is retained.

### Case 08: Student Marks Matrix Analysis (`case08_marks_matrix.py`)
Analyzes a 2D nested list of student scores across subjects (`Math`, `Physics`, `Chemistry`, `English`). Computes row totals/averages to identify the top performer and column averages to flag subjects scoring below `65.0`.

### Case 09: Tuple-Based Employee Shift Conflict Detection (`case09_shift_conflicts.py`)
Compares unique pairs `(i, j)` with `i < j` of 5-element shift tuples `(emp_id, name, day, start_hour, end_hour)` on the same day and employee using interval overlap logic (`s1 < e2 and s2 < e1`), allowing adjacent back-to-back shifts (`end1 == start2`).

### Case 10: Smart Canteen Order and Stock Management (`case10_canteen.py`)
Processes multi-item orders `(order_id, [(item_code, qty), ...])` against parallel lists (`codes`, `names`, `prices`, `stock`, `sold`). Fulfills available items, rejects out-of-stock or unknown items individually, updates live stock, and prints an end-of-day inventory and revenue reconciliation report.

---

## Running the Scripts

Make sure you have Python 3 installed, then run any individual script from the repository root:

```bash
python3 src/case01_scholarship.py
python3 src/case02_electricity.py
python3 src/case03_payroll.py
python3 src/case04_atm.py
python3 src/case05_pattern.py
python3 src/case06_password_policy.py
python3 src/case07_rle_compression.py
python3 src/case08_marks_matrix.py
python3 src/case09_shift_conflicts.py
python3 src/case10_canteen.py
```

---

## Reference

Full documentation—including problem statements, algorithms, flowcharts, pseudocode, source listings, test cases, and console outputs—is available in `Python_Activity_Based_Learning_Report.pdf`.
````[cite: 1, 2, 6, 10, 14, 18, 22, 26, 30, 34, 38, 42]
