# Banking API Testing Project

A simple Flask-based banking API with Python scripts that send HTTP requests to test the GET, POST, PUT, and DELETE operations.

## Project Structure

```text
Banking_API_Testing/
│
├── Bank_app.py
├── test_bank_api_get.py
├── test_bank_api_post.py
├── test_bank_api_put.py
├── test_bank_api_delete.py
├── requirements.txt
└── README.md
```

## Technologies Used

- Python
- Flask – to build the REST API
- Requests – to send HTTP requests to the API
- JSON – for request and response data

## Requirements

- Python 3.8 or later
- pip
- The Python packages listed in `requirements.txt`

## Installation

1. Open a terminal in the project folder.
2. (Optional but recommended) Create and activate a virtual environment:

   ```bash
   python -m venv venv
   ```

   Windows PowerShell:

   ```powershell
   .\venv\Scripts\Activate.ps1
   ```

3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

## Run the Flask API

Start the server:

```bash
python Bank_app.py
```

The API is configured to run at:

```text
http://127.0.0.1:5001
```

Keep this terminal running while executing the test scripts. Open another terminal in the same project folder to run the scripts.

## API Endpoints

All endpoints except login require this authorization header:

```text
Authorization: Bearer demo-token-123
```

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/login` | Validate the demo username and password and return a token |
| GET | `/api/accounts/101/balance` | Retrieve the account balance |
| POST | `/api/beneficiaries` | Add a beneficiary |
| GET | `/api/beneficiaries` | Retrieve all beneficiaries |
| PUT | `/api/beneficiaries/1` | Update a beneficiary |
| DELETE | `/api/beneficiaries/1` | Delete a beneficiary |
| POST | `/api/transfers` | Transfer money to an existing beneficiary |
| GET | `/api/transactions` | Retrieve transaction history |

### Demo login credentials

```text
Username: rahul
Password: rahul123
```

The test scripts currently use the demo bearer token directly.

## Run the API Test Scripts

Run each script from the project folder while the Flask server is running:

```bash
python test_bank_api_get.py
python test_bank_api_post.py
python test_bank_api_put.py
python test_bank_api_delete.py
```

The scripts print the HTTP status code and response. They also check selected response values using Python `assert` statements.

**Suggested execution order:** run the POST script before the PUT and DELETE scripts, because those scripts target beneficiary ID `1`. The GET balance script can be run independently.

## Expected Results

- GET balance: HTTP `200`; account ID `101`, balance `50000`, currency `INR`.
- POST beneficiary: HTTP `201`; a beneficiary record is created.
- PUT beneficiary: HTTP `200`; the beneficiary details are updated.
- DELETE beneficiary: HTTP `200`; the beneficiary is deleted.

The exact result depends on the current in-memory application state and the order in which the scripts are run.

## Important Notes

- This is a demo application. Account data, beneficiaries, and transactions are stored in Python lists/dictionaries in memory; they are not saved to a database.
- Restarting the Flask application resets the demo data.
- The credentials and bearer token are hard-coded for demonstration only. Do not use them in a real banking application.
- The current test scripts are standalone Python request scripts, not pytest test cases. They can be run directly with `python <script_name>.py`.
- In `Bank_app.py`, the `if __name__ == "__main__": app.run(...)` block appears before the PUT route definition. When the file is run directly, the server starts before that route is registered. Move the `app.run(...)` block to the very bottom of the file (after all route definitions) so the PUT endpoint is registered before the server starts.

## Project Purpose

This project demonstrates basic REST API development and manual API testing with Python's Requests library, including authentication headers, JSON request bodies, HTTP methods, status-code checks, and response validation.
