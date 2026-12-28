# Manual Testing — OpenCart Web Application

<div align="center">

**A complete manual QA documentation set for the OpenCart frontend**

[![OpenCart](https://img.shields.io/badge/Application-OpenCart-2B78E4?style=for-the-badge&logo=opencart&logoColor=white)](https://www.opencart.com/)
[![Testing](https://img.shields.io/badge/Type-Manual_QA-16A34A?style=for-the-badge)](#test-coverage)
[![Excel](https://img.shields.io/badge/Artifacts-Excel_%26_PDF-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)](#repository-contents)

</div>

## 🎯 Project Overview

This repository documents the manual testing effort for the **OpenCart web application frontend**. It brings requirements, test scenarios, test cases, execution evidence, traceability, and defects into one organized QA package.

The project covers account management and the core shopping journey, including registration, login, search, product comparison, cart and checkout, account maintenance, and support features.

## 📊 Test Coverage

| Area | Details |
| :--- | :--- |
| Test scenarios | **31 scenario groups** |
| Executed test records | **256** |
| Execution status | **194 Passed · 20 Failed · 42 Blocked** |
| Documented defects | **20 bug records** |
| Testing type | Functional, UI, validation, negative and end-to-end testing |

> Coverage results are captured in the workbook artifacts and may change as the application or test data is updated.

### Functional areas

- Registration and login
- Logout and password recovery
- Search and product comparison
- Product display and add-to-cart
- Wishlist and shopping cart
- Home page and checkout
- Account, address book and order history
- Password, newsletter and contact forms
- Currencies and other storefront features

## 🗂️ Repository Contents

| Document | Purpose |
| :--- | :--- |
| [`FRS(OpenCart).pdf`](FRS(OpenCart).pdf) | Functional requirements specification |
| [`Test Plan (OpenCart).pdf`](Test%20Plan%20(OpenCart).pdf) | Testing scope, strategy, approach and objectives |
| [`OpenCart-Test Scenarios.xlsx`](OpenCart-Test%20Scenarios.xlsx) | High-level test scenario inventory |
| [`Test cases (Open Cart ).xlsx`](Test%20cases%20(Open%20Cart%20).xlsx) | Detailed test cases, steps, test data and expected results |
| [`Test Execution (Open Cart ).xlsx`](Test%20Execution%20(Open%20Cart%20).xlsx) | Executed results, actual results and execution status |
| [`RTM (Opencart).xlsx`](RTM%20(Opencart).xlsx) | Requirement Traceability Matrix and summary report |
| [`Bug Report(OpenCart).xlsx`](Bug%20Report(OpenCart).xlsx) | Defects, reproduction steps, severity and priority |

## 🚀 How to Use

1. Start with the **FRS** to understand the expected functionality.
2. Review the **Test Plan** for scope and testing approach.
3. Open `OpenCart-Test Scenarios.xlsx` to identify modules and scenario coverage.
4. Use `Test cases (Open Cart ).xlsx` for detailed execution steps.
5. Record or review outcomes in `Test Execution (Open Cart ).xlsx`.
6. Cross-check requirement coverage through `RTM (Opencart).xlsx`.
7. Refer to `Bug Report(OpenCart).xlsx` for known issues and defect evidence.

## 📁 Testing Workflow

```text
Requirements (FRS)
        │
        ▼
Test Scenarios
        │
        ▼
Detailed Test Cases
        │
        ▼
Test Execution
        ├── Pass
        ├── Fail ──> Defect Report
        └── Blocked
        │
        ▼
Requirement Traceability Matrix
```

## 🧪 Execution Summary

- **Passed:** Core account, checkout and storefront workflows are the strongest areas.
- **Failed:** Defects require investigation and retesting after fixes.
- **Blocked:** Some scenarios could not be completed because of environment, dependency or feature limitations.

## 🤝 Contributing

Contributions are welcome.

- Add missing or edge-case test scenarios.
- Update test steps and test data when behavior changes.
- Log defects with clear reproduction steps and evidence.
- Keep RTM mappings synchronized with test updates.

For new defects, include:

- Defect ID and concise summary
- Preconditions and environment details
- Step-by-step reproduction
- Expected and actual results
- Severity and priority
- Screenshots or supporting evidence

## 👤 Author

Created and maintained by **[SPRANAV0](https://github.com/SPRANAV0)**.

<div align="center">

**If this repository helped with your QA preparation or learning, consider giving it a ⭐**

</div>
