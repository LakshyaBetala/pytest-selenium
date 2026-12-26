# E-Commerce Web Testing Framework (Selenium + PyTest + POM)

> A scalable UI test automation framework targeting the demo e-commerce site [Sauce Demo](https://www.saucedemo.com), designed for **SDET workflows** with reporting, CI/CD, and parallel execution.

**On this page** · [Highlights](#-highlights) · [Project Structure](#-project-structure) · [Quick Start](#-quick-start) · [Test Coverage](#-test-coverage) · [Reports](#-reports)

## ✨ Highlights
- **Tech**: Python, Selenium WebDriver, PyTest, Page Object Model (POM), Allure Reports
- **CI/CD**: Jenkins pipeline & GitHub Actions workflows
- **Scalable**: Parallel runs, headless mode, Selenium Grid / AWS EC2 support
- **SDET-ready**: PyTest markers (smoke, regression), screenshots on failure, retry logic

---

## 🧱 Project Structure
```
ecommerce-web-testing-framework/
├─ tests/
│  ├─ smoke/test_login.py
│  ├─ regression/test_cart_checkout.py
│  └─ regression/test_search_sort.py
├─ pages/           # Page Object Model classes
│  ├─ login_page.py
│  ├─ inventory_page.py
│  ├─ cart_page.py
│  └─ checkout_page.py
├─ utils/
│  ├─ config.py
│  ├─ logger.py
│  └─ helpers.py
├─ reports/
│  └─ allure-results/
├─ requirements.txt
├─ pytest.ini
├─ Jenkinsfile
└─ README.md
```

---

## 🚀 Quick Start
```bash
# create venv
python -m venv .venv && source .venv/bin/activate
# install dependencies
pip install -r requirements.txt

# run smoke suite
pytest -m smoke -n auto --headless --alluredir=reports/allure-results

# run full regression
pytest -m "regression or smoke" -n auto --headless --alluredir=reports/allure-results
```

---

## ✅ Test Coverage

* **Login:** valid, invalid, locked user
* **Inventory:** sorting (price/name), filters, product details
* **Cart & Checkout:** add/remove items, totals, successful checkout
* **Negative paths:** empty cart checkout, invalid inputs

---

## 📊 Reports

* **Allure Reports:**
```bash
allure serve reports/allure-results
```

---

## 🔄 CI/CD

* Jenkinsfile for pipeline execution
* GitHub Actions workflow (`.github/workflows/ci.yml`) included

---

## 📦 Requirements
```
selenium>=4.22.0
pytest>=8.2.0
pytest-xdist>=3.6.1
pytest-rerunfailures>=13.0
allure-pytest>=2.13.5
python-dotenv>=1.0.1
```
