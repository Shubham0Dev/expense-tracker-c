
# Expense Tracker CLI (C)

![Language](https://img.shields.io/badge/Language-C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey?style=for-the-badge)
![Release](https://img.shields.io/github/v/release/Shubham0Dev/expense-tracker-c?style=for-the-badge&color=brightgreen)
![Downloads](https://img.shields.io/github/downloads/Shubham0Dev/expense-tracker-c/total?style=for-the-badge&color=blue)

A fast, lightweight, zero-dependency **command-line Expense Tracker** built from scratch in **C**. Designed to feel like a clean desktop CLI app, it combines **dynamic memory allocation**, **safe input/file handling**, **custom `qsort` sorting**, and **UTF-8 ANSI terminal graphics** with persistent local storage.

---

## Preview

| Main Menu | Total category & Bar Charts |
| :---: | :---: |
<img width="379" height="299" alt="1" src="https://github.com/user-attachments/assets/3085d4e7-94d8-4b1a-9fbb-06169f2e78ab" /> | <img width="569" height="352" alt="ShowAll" src="https://github.com/user-attachments/assets/f1df4fd0-03b1-4644-a04b-576bc2d23c00" />


---

## Quick Download

### Windows (Pre-built Executable — Recommended)
1. Download **`ExpenseTracker-Windows.zip`** from the **[Latest Release (`v1.0.0`)](https://github.com/Shubham0Dev/expense-tracker-c/releases/latest)**.
2. Extract the ZIP folder.
3. Double-click **`ExpenseTracker.exe`** to launch.
4. `expenses.txt` will be created automatically in the same folder on first run.

### macOS (Pre-built Universal Binary)
1. Download **`ExpenseTracker-macOS.zip`** from the **[Latest Release (`v1.0.0`)](https://github.com/Shubham0Dev/expense-tracker-c/releases/latest)** and extract it.
2. Double-click **`RunExpense Tracker.command`** to launch (this keeps `expenses.txt` inside the same folder).
   * *If macOS warns that it cannot be opened:* right-click **`RunExpenseTracker.command`** → **Open** → **Open** again.
   * *Or via Terminal inside the extracted folder:*
     ```bash
     xattr -d com.apple.quarantine ExpenseTracker RunExpenseTracker.command
     ./ExpenseTracker
     ```

---

## Use Cases

- **Daily Personal Budgeting:** Track groceries, transit, bills, food, and subscriptions without spreadsheets, accounts, or cloud subscriptions.
- **Offline-First & Private:** 100% of your financial data stays on your own machine in a plain-text `expenses.txt` file.
- **Monthly Spending Reviews:** Instantly spot your highest-spending months and categories using color-coded visual bar charts.
- **Learning Reference for C Developers:** A clean, real-world codebase demonstrating `struct` design, `malloc`/`realloc`/`free`, safe string parsing, custom `qsort` comparators, and cross-platform ANSI terminal UI.

---

## Features

| Option | Feature | What It Does |
| :---: | :--- | :--- |
| `1` | **Add Expense** | Logs date (with leap-year validation), category, amount, and notes with unique auto-incrementing IDs |
| `2` | **View All Expenses** | Displays a neatly aligned table of all saved records |
| `3` | **Search by Category** | Case-insensitive lookup to filter spending for any specific category |
| `4` | **Delete Expense** | Safely removes a record by ID and updates storage immediately |
| `5` | **Show Totals** | Breaks down total spending per category with percentages and visual bars |
| `6` | **Sort Expenses** | Reorders records dynamically using custom `qsort` comparators |
| `7` | **Monthly Summary** | Aggregates spending by month with color-coded amounts and 20-block UTF-8 bar charts |
| `0` | **Exit** | Exits cleanly with all data already persisted |

### Terminal UI Polish
- **Screen Management:** Uses ANSI escape sequences (`\033[2J\033[H`) to clear the screen cleanly on every menu transition without spawning slow `system()` shell calls.
- **Boxed UTF-8 Layout:** Crisp double-line borders (`╔ ═ ╗ ║ ╠ ╣ ╚ ╝`) with centered titles and live `Saved expenses: N` status footer built safely with `snprintf`.
- **Zero-Leak ANSI Coloring:** Carefully scoped color macros (`GREEN`, `CYAN`, `RESET`) so full 100% bar charts and right-aligned amounts never bleed color into adjacent lines.
- **Clean Input Handling:** Every prompt uses bounded line reading (`fgets` + helper functions) to prevent leftover newlines or buffer overflows.

---

## Under the Hood

This project was built using core C fundamentals with zero third-party libraries:

- **Dynamic Memory:** `ExpenseList` grows automatically on the heap with `malloc` / `realloc` and cleans up with `free` on exit.
- **Defensive I/O:** Uses `fgets`, `sscanf`, and `snprintf` instead of unsafe `scanf` / `gets` / `sprintf`. Strips delimiter characters (`|`) from user notes/categories so `expenses.txt` never corrupts.
- **Date Validation:** Validates days per month including leap-year rules.
- **Persistence Format:** Stores records as pipe-delimited plain text in `expenses.txt`:
  ```text
  id|YYYY-MM-DD|category|amount|notes
