# ITPM-Assignment-01-opton-01-Test-Automation

## Student Information
- Student ID: IT23548664  
- Group: Y3.S1.WD.IT.02.01  

---

## Project Description

In this project, a real-world web system was tested using automated testing.

The selected system:
https://www.pixelssuite.com/chat-translator

This system converts **Singlish input into Sinhala output**.

A total of **50 test cases** were created to identify failing scenarios.  
Automation was implemented using **Python and Playwright**.

---

## Project Files

- `test_automation.py` → Automation script  
- `IT23548664_Assignment 1 - Test cases.xlsx` → Test cases  
- `README.md` → Project instructions  

---

## GitHub Repository

https://github.com/Rosh2313/IT23548664-Test-Automation  

⚠️ The repository is **publicly accessible** for evaluation.

---

## Technologies Used

- Python  
- Playwright  
- openpyxl  
- Microsoft Excel  

---

## Prerequisites

Make sure the following are installed:

- Python 3.11 or above  
- Google Chrome browser  

---

## Added Dependencies

- playwright  
- openpyxl  

---

## How to Setup the Project

### 1. Clone the repository

```bash
git clone https://github.com/Rosh2313/IT23548664-Test-Automation.git

Open a new terminal

Install dependencies
pip install -U pip
pip install playwright openpyxl

Install Playwright browsers
playwright install

How to Run the Tests

⚠️ IMPORTANT:

Close the Excel file before running
Ensure a stable internet connection

Run the following command:
python test_automation.py --excel "IT23548664_Assignment 1 - Test cases.xlsx" --url "https://www.pixelssuite.com/chat-translator" --wait-ms 8000 --type-delay-ms 120 --slow-mo-ms 200 --retry-wait-ms 2000 --save-every 1 --keep-open

What the Automation Script Does

Opens the Chat Translator website
Reads Singlish inputs from Excel
Enters inputs into the system
Captures Sinhala output
Compares Expected vs Actual output
Updates Excel with PASS / FAIL results

make sure your actual output column and staus column to be empty