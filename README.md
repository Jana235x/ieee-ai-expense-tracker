# IEEE - AI Track: Personal Expense Tracker

## Selected Project
**Option A: Personal Expense Tracker** — A command-line application built with Python fundamentals, Object-Oriented Programming (OOP), and SQLite database persistence.

## Features
- **Add Record:** Log new `Income` or `Expense` entries and persist them in SQLite (`expense_tracker.db`).
- **View & Filter:** Display records in a formatted table and filter by **category** or **type** (`Income` / `Expense`).
- **Edit & Delete:** Update an entry's amount or category by `ID`, or permanently delete a record by `ID`.
- **Financial Summary:** Calculate and display total income, total expenses, net balance, and total spending per category.
- **SQLite Security & Initialization:** Automatically creates the `transactions` table on startup (`CREATE TABLE IF NOT EXISTS`) and uses parameterized queries (`?`) for all CRUD operations.

## How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/Jana235x/ieee-ai-expense-tracker.git](https://github.com/Jana235x/ieee-ai-expense-tracker.git)
   cd ieee-ai-expense-tracker
