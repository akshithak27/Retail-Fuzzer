API Fuzz Testing – Retail Module (Quick Guide)

1. Requirements

* Python 3.x installed

2. Setup

* Open terminal in project folder
* Run:
  python -m venv venv
  venv\Scripts\activate

3. Install Dependencies

* pip install -r requirements.txt

4. Run Retail API

* python app_retail.py
* Runs on: http://127.0.0.1:5001/order

5. Configure Fuzzer

* Open config.py
* Set:
  API_URL = "http://127.0.0.1:5001/order"

6. Run Fuzzer

* python main.py

7. Output

* Terminal shows results
* Logs saved in results.csv

Notes:

* Tests product/order inputs (product_id, quantity)
* Detects logic flaws, IDOR-like issues, crashes
* Run only this API (do not run finance at same time)

For educational use only.
