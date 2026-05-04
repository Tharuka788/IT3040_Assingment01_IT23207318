Automated testing and categorization suite for **Singlish (Sinhala-English code-mixed)** inputs. This project uses Playwright to interact with the frontend and validates various linguistic patterns against a predefined set of 50 test cases.

## 📂 Project Structure

- `it23207318_test_automation.py`: Core Python script for automation.
- `it23207318_Test cases.xlsx`: Excel file containing input data and categorization rationales.

## 🛠 Installation & Setup

Follow these steps to install the environment and dependencies exactly as required:

### 1. Upgrade Pip
Ensure you have the latest version of pip:
```bash
pip install -U pip
```
## 2. Install the automation and Excel handling dependencies:
```bash
pip install playwright openpyxl
```
## 3. Install Browser Binaries:
```bash
playwright install
```
## 4. Running the Tests:
```bash
py it23207318_test_automation.py --excel "it23207318_Test cases.xlsx" --keep-open
```
