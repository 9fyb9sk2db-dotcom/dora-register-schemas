# DORA ITS 2024/2956 Register of Information Schemas

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Standard: DORA ITS 2024/2956](https://img.shields.io/badge/Standard-DORA%20ITS%202024%2F2956-green.svg)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=OJ:L_202402956)
[![Validation: Zero-Upload Online Validator](https://img.shields.io/badge/Validator-Live%20In--Browser%20Tester-blueviolet.svg)](https://doraworkbench.com/try)

Open-source **JSON Schemas (Draft-07)**, **CSV header templates**, and validation definitions implementing the European Supervisory Authorities' (EBA, EIOPA, ESMA) **Implementing Technical Standards (ITS) 2024/2956** under the EU Digital Operational Resilience Act (Regulation EU 2022/2554).

Maintained by [DORA Workbench](https://doraworkbench.com).

---

## ⚡ Instant In-Browser Validation (Zero Upload)

If you have an existing Excel workbook or CSV register and need an immediate, privacy-safe validation check without writing code:

👉 **[Validate Your DORA Register Online at DORA Workbench](https://doraworkbench.com/try)**

- **Zero upload:** Your files are parsed 100% locally in your browser memory. No spreadsheet bytes, vendor names, or contract values are ever uploaded to any cloud.
- **GLEIF LEI verification:** Verifies ISO 17442 MOD 97-10 check digits and live status on the Global Legal Entity Identifier Foundation.
- **Excel Add-in:** Sideload the validator directly into Microsoft Excel: **[DORA Excel Add-in](https://doraworkbench.com/excel)**.
- **Free 5-Sheet Excel Workbook:** Download our pre-formatted template: **[ITS 2024/2956 Spreadsheet Template](https://doraworkbench.com/templates/dora-register-spreadsheet)**.

---

## 📁 Repository Structure

```text
├── LICENSE                      # MIT License
├── package.json                 # Metadata and keywords
├── schemas/
│   ├── dora-register.json       # Combined multi-table register container schema
│   ├── rt-01-01.json            # RT.01.01 — Financial Entity Information
│   ├── rt-02-01.json            # RT.02.01 — Contractual Arrangements
│   └── rt-02-02.json            # RT.02.02 — ICT Third-Party Service Providers
├── csv-templates/
│   ├── RT_01_01_entity_information.csv   # UTF-8 CSV with compliant column headers
│   ├── RT_02_01_contracts.csv            # UTF-8 CSV with compliant column headers
│   └── RT_02_02_ict_providers.csv        # UTF-8 CSV with compliant column headers
└── examples/
    └── valid-register.json      # Sample valid JSON register dataset
```

---

## 📋 ITS Templates Covered

| Table ID | Table Name | Purpose | Key Constraints |
| :--- | :--- | :--- | :--- |
| **RT.01.01** | Financial Entity Information | Financial entities in scope, LEI, and hierarchy | Valid 20-char LEI (`^[A-Z0-9]{18}[0-9]{2}$`), ISO 3166-1 country code |
| **RT.02.01** | Contractual Arrangements | ICT service agreements, critical function flags, dates | Valid date (`YYYY-MM-DD`), S01–S10 service types, critical function Yes/No |
| **RT.02.02** | ICT Service Providers | Direct ICT vendors and parent group LEIs | Valid 20-char LEI, ISO 3166-1 country code |

---

## 💻 How to Use

### 1. Python (`jsonschema`)

```python
import json
from jsonschema import validate, Draft7Validator

with open("schemas/rt-02-01.json") as f:
    schema = json.load(f)

contract = {
    "contractReference": "CTR-AWS-2024",
    "providerLei": "5493000IBP32UQZ0KL24",
    "providerName": "Amazon Web Services EMEA SARL",
    "serviceType": "S01 Cloud - IaaS",
    "criticalFunction": "Yes",
    "startDate": "2024-01-15"
}

# Raises jsonschema.exceptions.ValidationError if invalid
validate(instance=contract, schema=schema, cls=Draft7Validator)
print("Contract matches DORA ITS 2024/2956 RT.02.01 schema!")
```

### 2. Node.js (`ajv`)

```javascript
import Ajv from "ajv";
import schema from "./schemas/rt-02-01.json" assert { type: "json" };

const ajv = new Ajv({ allErrors: true });
const validate = ajv.compile(schema);

const valid = validate({
  contractReference: "CTR-AWS-2024",
  providerLei: "5493000IBP32UQZ0KL24",
  serviceType: "S01 Cloud - IaaS",
  criticalFunction: "Yes",
  startDate: "2024-01-15"
});

if (!valid) console.error(validate.errors);
else console.log("Valid DORA contract record!");
```

### 3. CLI Validation (`check-jsonschema`)

```bash
pip install check-jsonschema
check-jsonschema --schemafile schemas/dora-register.json examples/valid-register.json
```

---

## 🛠️ Free Companion Tools for DORA Compliance

- **[In-Browser Register Validator](https://doraworkbench.com/try)** — Verify full Excel/CSV registers without uploading data.
- **[Free LEI & GLEIF Checker](https://doraworkbench.com/tools/lei-validator)** — Real-time ISO 17442 checksum & GLEIF registry lookup.
- **[Incident Reporting Deadline Calculator](https://doraworkbench.com/tools/incident-deadline-calculator)** — Calculate 4h, 72h, and 1-month RTS deadlines with local EU bank-holiday rollover.
- **[Article 30 Contract Clause Checker](https://doraworkbench.com/tools/article-30-contract-checker)** — Audit vendor contracts against mandatory Article 30(2) & 30(3) requirements.
- **[DORA Scope & Applicability Classifier](https://doraworkbench.com/scope)** — Free interactive triage across all 21 financial entity categories.
- **[Directory of EU Regulators](https://doraworkbench.com/hub/regulators)** — Official supervisory authority portal links for all 27 EU member states.

---

## 📜 Regulatory Background & Disclaimer

The templates in this repository reflect the standard technical specifications set out by the Joint Committee of the ESAs under **Implementing Regulation (EU) 2024/2956**. 

*Disclaimer:* This repository and the companion tools on DORA Workbench are compliance preparation and data validation utilities. They do not constitute formal legal or regulatory advice. Official filings must be submitted according to the specific technical guidance of your National Competent Authority (NCA) or the European Supervisory Authorities (ESAs).

---

## 📄 License

This repository is distributed under the [MIT License](LICENSE). You are free to fork, adapt, and integrate these schemas into your own data pipelines, GRC tools, and internal scripts.
