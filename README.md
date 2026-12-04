# MIT103 Assessment 3 - Personal Finance Tracker

## Project Overview

The Personal Finance Tracker is a Python program that allows users to manage and review income and expense transactions stored in a CSV file. It includes login authentication, role-based permissions, input validation, transaction searching, category totals, and CSV file saving.

The program has two demo roles:

- **Admin** - can add, search, display, and delete transactions, and view category totals.
- **Viewer** - can search and display transactions and view category totals. A viewer cannot add or delete transactions.

All data in this project is fictional.

## Features

- **Login system:** Users log in as `admin` or `viewer`.
- **Password verification:** Passwords are processed using PBKDF2-HMAC with SHA-256 and a random salt. The program stores password verifiers in memory rather than saving the passwords.
- **Role-based access:** The program checks permissions before allowing users to add or delete transactions.
- **Add transactions:** Admin users can record income and expenses.
- **Search transactions:** Search using an exact transaction ID or part of a category name.
- **Display transactions:** View all saved transactions.
- **Delete transactions:** Admin users can delete a transaction by its ID.
- **Category totals:** View the combined amount for each category.
- **Input validation:** The program checks dates, amounts, menu choices, and required text fields.
- **CSV persistence:** Changes are saved to `my_transactions.csv` so they are available the next time the program is run.

## Requirements

The program uses Python and standard-library modules only (`csv`, `datetime`, `getpass`, `hashlib`, `hmac`, `os`, `pathlib`, `shutil`). No third-party packages are required.

## Repository Contents

| File | Description |
|---|---|
| `MIT103_A3.ipynb` | The completed notebook |
| `MIT103_A3_Revised_T3_2026_Sample_Transactions.csv` | The supplied sample data. The program never overwrites this file |
| `.gitignore` | Keeps the working CSV and credential files out of the repository |

The program also creates `my_transactions.csv`, the working copy where new transactions and deletions are saved. It is not stored in the repository.

## Setup and Running in Google Colab

1. Open the notebook in **Google Colab**.
2. In the left sidebar, select the **folder icon** to open the Files panel.
3. Select the **upload icon** and upload `MIT103_A3_Revised_T3_2026_Sample_Transactions.csv`.
4. Check that the CSV file appears in the `/content` folder alongside the notebook.
5. Run all notebook cells using **Runtime > Run all**.
6. Check the first cell's message:
   - `Sample file available: True` means the sample CSV is available.
   - `Sample file available: False` means the file was not uploaded to the correct folder. Upload it again.
7. On the first run, the program creates `my_transactions.csv` by copying the supplied sample file. The original sample CSV is kept unchanged.
8. Follow the prompts to set a password for `admin` and then for `viewer`.
9. Log in using one of those usernames and the password you just created.

## Login Information

At the start of each program run, you are asked to choose passwords for both demo accounts.

| Username | Role | Permissions |
|---|---|---|
| `admin` | Administrator | Add, search, display, delete, and view category totals |
| `viewer` | Viewer | Search, display, and view category totals |

- Passwords are hidden while being entered.
- The program does not save the passwords or store them in the notebook or GitHub.
- Password verifiers are created for the current program session, so you set the passwords again on the next run.
- You have **3 login attempts**. If all 3 fail, the program exits.

## Menu Options

After a successful login, the menu shows the options available to the user's role. Select **6** to exit.

| Option | Action | Access |
|---|---|---|
| 1 | Add a new transaction | Admin |
| 2 | Delete a transaction | Admin |
| 3 | Search for a transaction | Admin and Viewer |
| 4 | Display all transactions | Admin and Viewer |
| 5 | Show category totals | Admin and Viewer |
| 6 | Exit | Admin and Viewer |

## Transaction Data

Transactions are stored in CSV format with these fields:

| Field | Description |
|---|---|
| `transaction_id` | Unique ID for the transaction, such as `T009` |
| `date` | Transaction date in `DD/MM/YYYY` format |
| `category` | Transaction category, such as Food or Transport |
| `description` | Short description of the transaction |
| `amount` | Transaction amount |

Income is stored as a positive amount. Expenses are stored as negative amounts. When adding a transaction, enter the amount as a positive number and select whether it is income or an expense; the program applies the negative sign to expenses.

## Restoring Data After a Colab Reset

Colab deletes the files in `/content` when the runtime resets. Before the session ends, download `my_transactions.csv` from the Files panel. In the next session, upload the sample CSV and your saved `my_transactions.csv`, then run all cells. The first cell keeps the existing working file, so your saved transactions are loaded.

To start again from the original sample data, remove `my_transactions.csv` and run the notebook again.

## Input Validation and Error Handling

The program checks that:

- Required text fields are not empty.
- Dates use the `DD/MM/YYYY` format and represent valid dates.
- Amounts are numeric and greater than zero.
- Menu selections are valid.
- New transaction IDs are not empty or already in use.
- Invalid or duplicate rows in the CSV file are skipped when loading, with a message.
- File read and save errors are handled with an error message.

## Important Notes

- The working file is created from the sample only if `my_transactions.csv` does not already exist.
- The login accounts are demonstration accounts. Their passwords are not kept between program runs.
- This project is an educational assessment program, not a production financial-management or security system.