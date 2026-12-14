# SentinelOps
### Cyber Asset Inventory and Explainable Risk Analysis

SentinelOps is a web-based cybersecurity application designed to help analysts manage digital asset inventories, identify data-quality problems, and understand potential security risks. It accepts asset information in **CSV and JSON formats**, validates the uploaded records, highlights assets that need attention, and presents risk analysis through an interactive dashboard.

## Project Overview

Organizations often maintain information about computers, servers, networks, and other digital assets in spreadsheets. These records can contain missing values, duplicate entries, invalid IP addresses, or assets without an assigned owner. Finding these problems manually can be difficult and can make it harder to identify assets that may need security review.

SentinelOps aims to simplify this process by automating asset-data validation and applying predefined rules to identify and prioritize potential risks. The system reports detected issues while preserving the original uploaded file. Users can correct their source data and upload it again.

## Key Features

- **CSV and JSON upload:** Accept asset inventory files for processing.
- **Data validation:** Detect missing fields, duplicate records, invalid IP addresses, and format issues.
- **Ownership checks:** Identify assets that do not have an assigned owner.
- **Vulnerability review:** Highlight assets associated with high-severity vulnerability findings.
- **Rule-based risk scoring:** Calculate risk scores using factors such as vulnerability severity, asset criticality, and missing ownership.
- **Risk ranking:** Arrange assets according to their calculated risk scores.
- **Interactive dashboard:** Present asset records, validation issues, vulnerability findings, and risk rankings.
- **Source-data integrity:** Report issues without automatically modifying the uploaded source file.

## How It Works

1. An analyst uploads an asset inventory in CSV or JSON format.
2. The backend parses the uploaded file and extracts the asset records.
3. The validation process checks required fields, duplicates, IP addresses, and data formats.
4. The analysis process identifies ownerless assets and assets with high-severity findings.
5. The rule-based scoring process calculates risk scores and provides a factor breakdown.
6. Assets, validation issues, and risk scores are stored in PostgreSQL.
7. The dashboard displays the processed records, reported issues, and risk rankings.
8. The analyst corrects the original file when needed and uploads the corrected version.

## Technology Stack

| Component | Technology | Purpose |
|---|---|---|
| Backend | Python, FastAPI | File upload, processing APIs, and results |
| Data processing | Pandas | Parsing and validating CSV/JSON data |
| Frontend | React | Interactive dashboard and result views |
| Database | PostgreSQL | Storing assets, validation issues, and risk scores |
| Development tools | VS Code, Git | Development and version control |

## Risk Analysis

SentinelOps uses predefined, rule-based factors to assess and rank assets. The factors described in the project include:

- Vulnerability severity
- Asset criticality
- Missing asset ownership

The system is intended to show both the calculated score and the factors contributing to it, making the assessment easier to understand.

## Dashboard Views

The planned dashboard includes:

- Asset inventory table
- Data-quality issue report
- Ownerless asset list
- High-severity vulnerability findings
- Asset risk ranking and score breakdown

## Project Scope

SentinelOps focuses on inventory-data validation and explainable risk analysis using uploaded CSV and JSON files.

**The project does not currently claim to:**

- Perform live network vulnerability scanning
- Automatically modify uploaded source files
- Perform automated security remediation

The project presentation describes some features and tests as planned. Chart values shown in the presentation are illustrative sample data, not verified live results from the application.

## Project Team

| Name | USN |
|---|---|
| Vinay B U | 1TD24CS340 |
| Harish Bhoopali | 1TD24CS088 |
| Yuvaraj Naik S | 1BY24CS347 |
| Preetham M | 1BY25CS455 |

**Department:** Computer Science and Engineering  
**Institution:** BMS Institute of Technology and Management  
**Project Guide:** Prof. Ashwini A N  
**Academic Year:** 2026–27  
**Course:** B.E. V Semester — BCS506 Mini Project

## Future Enhancements

- Add more asset-data validation rules.
- Improve the dashboard with interactive charts and visual analytics.
- Explore AI-based analysis to identify potential security threats and provide security recommendations.
- Explore optional integrations with other tools or services.

## References

1. N. Halawi Ghoson and K. Benfriha, “A novel dynamic risk assessment tool for evaluating cybersecurity risks in the digital industry,” *Scientific Reports*, Jul. 2026.
2. CISA et al., “Foundations for OT Cybersecurity: Asset Inventory Guidance for Owners and Operators,” Aug. 2025.
3. C. Pascoe, S. Quinn, and K. Scarfone, “The NIST Cybersecurity Framework (CSF) 2.0,” NIST Cybersecurity White Paper NIST CSWP 29, Feb. 2024.
4. FIRST.Org, Inc., “Common Vulnerability Scoring System Version 4.0: Specification Document,” Nov. 2023.
5. J. Jacobs, S. Romanosky, O. Suciu, B. Edwards, and A. Sarabi, “Enhancing Vulnerability Prioritization: Data-Driven Exploit Predictions with Community-Driven Insights,” arXiv:2302.14172, 2023.
6. Center for Internet Security, “CIS Critical Security Control 1: Inventory and Control of Enterprise Assets.”
