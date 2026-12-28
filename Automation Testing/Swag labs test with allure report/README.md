# SauceDemo Data-Driven Automation Framework

An automated end-to-end testing framework for [SauceDemo](https://saucedemo.com) built using **Python**, **Selenium WebDriver**, **Pytest**, and **Allure Reports**. This project implements the **Page Object Model (POM)** and reads test data dynamically from an Excel workbook.

## Features

- **Page Object Model (POM):** Encapsulates web elements and user actions inside the `SauceDemo` class for clean, maintainable code.
- **Data-Driven Testing:** Reads login credentials and customer checkout details from `saucedemo_username_password.xlsx` using `openpyxl`.
- **Positive & Negative Validation:** Verifies both successful user journeys and expected error messages for invalid inputs.
- **Allure Reporting:** Categorizes test runs by feature, story, and title for detailed test reporting.

## Prerequisites

- **Python 3.8+** installed on your system.
- **Microsoft Edge** browser installed (Selenium Manager automatically handles the EdgeDriver binary).
- *(Optional)* **Allure Commandline** tool installed to generate and view HTML reports.

## Project Structure

```text
├── saucedemo_username_password.xlsx   # Input Excel file containing test data
├── test_saucedemo.py                  # Main test script (POM + Pytest cases)
├── requirements.txt                   # Project dependencies
└── README.md                          # Project documentation
```

## Excel Test Data Setup

Ensure `saucedemo_username_password.xlsx` is placed in the same directory as the test script and contains the following two sheets (with headers in Row 1):

1. **`Login` Sheet**

   | Column A (`username`) | Column B (`password`) |
   | :--- | :--- |
   | `standard_user` | `secret_sauce` |
   | `locked_out_user` | `secret_sauce` |

2. **`Customer_details` Sheet**

   | Column A (`firstname`) | Column B (`lastname`) | Column C (`postalcode`) |
   | :--- | :--- | :--- |
   | `John` | `Doe` | `12345` |

## Installation

1. **Create and activate a virtual environment:**
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

2. **Install the required packages:**
   ```powershell
   pip install -r requirements.txt
   ```

## Running the Tests

### Standard Pytest Execution
Run the test suite with console output enabled (`-s`):
```powershell
pytest -v -s
```

### Generating Allure Reports
1. Execute tests and save Allure results to a directory:
   ```powershell
   pytest --alluredir=allure-results
   ```
2. Serve the interactive report in your browser:
   ```powershell
   allure serve allure-results
   ```
