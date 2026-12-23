# UiPath REFramework – Transaction Processing & Outlook 365 Email Automation

An end-to-end **Robotic Enterprise Framework (REFramework)** automation built in **UiPath Studio** that processes transaction records, handles Business Rule Exceptions cleanly, generates an Excel summary report, and distributes it securely via **Microsoft Outlook 365 (OAuth / Broker-based)**.

---

## 📌 Project Overview

This project covers **Module 7 & Module 8** hands-on concepts, implementing a config-driven, fault-tolerant transactional workflow without hardcoded credentials or legacy Outlook dependencies.

### Key Highlights
- **REFramework State Machine:** Complete lifecycle (`Initialization` → `Get Transaction Data` → `Process Transaction` → `End Process`).
- **Dynamic Transaction Retrieval:** Iterates through transaction rows with stable IDs (`TXN-101` to `TXN-104`).
- **Exception Handling:** Catches and logs expected `BusinessRuleException` scenarios (e.g., `TXN-102` – invalid negative amount) without crashing the bot or retrying unnecessarily.
- **Automated Excel Reporting:** Exports processed results, statuses, remarks, and timestamps to `Transaction_Summary_Report.xlsx`.
- **Secure Email Automation:** Uses **Use Outlook 365** (`Use Broker` / OAuth) + **Send Email** to deliver the Excel report with `To`, `Cc`, and attachment—no hardcoded passwords.
- **Config-Driven Design:** Stores runtime settings (`ReportEmailTo`, `ReportEmailSubject`, `ReportPath`) in `Data/Config.json`.

---

## ⚙️ Architecture & Workflow

1. **Initialization (`InitAllSettings.xaml` & `InitAllApplications.xaml`)**
   - Loads runtime parameters from `Data/Config.json` into the `Config` dictionary.
   - Loads transaction data into a `DataTable`.
2. **Get Transaction Data (`GetTransactionData.xaml`)**
   - Dynamically fetches the next transaction row (`in_TransactionNumber`) until all rows are processed.
3. **Process Transaction (`Process.xaml`)**
   - Validates each transaction amount.
   - Adds transaction details and status to `io_dt_OutputReport`.
   - Throws `BusinessRuleException` for invalid negative amounts (`TXN-102`).
4. **Set Transaction Status (`SetTransactionStatus.xaml`)**
   - Logs **Success**, **Business Rule Exception**, or **System Exception** outcomes clearly.
5. **End Process (`Main.xaml`)**
   - Exports the consolidated report to `Transaction_Summary_Report.xlsx`.
   - Sends the summary email with the attached report via **Use Outlook 365** (`Exchange`) to configured recipients (`To` and `Cc`).

---

## 📊 Sample Output (`Transaction_Summary_Report.xlsx`)

| TransactionID | CustomerName | Amount | Status | Remarks |
| :--- | :--- | :---: | :--- | :--- |
| TXN-101 | Ekta | 500 | Success | Processed |
| TXN-102 | Akshita | -100 | BusinessRuleException | Invalid negative amount |
| TXN-103 | Priya | 1200 | Success | Processed |
| TXN-104 | Sneha | 800 | Success | Processed |

---

## 🛠️ Tech Stack & Prerequisites

- **Platform:** UiPath Studio (Windows compatibility)
- **Framework:** UiPath Robotic Enterprise Framework (REFramework)
- **Language:** VB.NET expressions
- **Packages:**
  - `UiPath.System.Activities`
  - `UiPath.Excel.Activities`
  - `UiPath.Mail.Activities` (Microsoft Outlook 365 / Use Broker)
- **Account:** Valid Microsoft 365 account authenticated via OAuth

---

## 🚀 How to Run

1. Clone this repository:
   ```bash
   git clone [https://github.com/EPP123/UiPath-Module7-8-REFramework-Outlook365.git](https://github.com/EPP123/UiPath-Module7-8-REFramework-Outlook365.git)
