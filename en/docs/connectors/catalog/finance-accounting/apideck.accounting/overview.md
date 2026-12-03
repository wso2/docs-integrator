---
connector: true
connector_name: "apideck.accounting"
title: "Apideck Accounting"
description: "Overview of the ballerinax/apideck.accounting connector for WSO2 Integrator."
---

# Apideck Accounting

The Apideck Accounting connector integrates with [Apideck](https://www.apideck.com/), a unified API platform that provides a consistent data model for interacting with multiple third-party accounting systems simultaneously. Using this connector, applications can create, read, update, and delete accounting records, such as invoices, bills, payments, customers, and financial reports, across platforms like QuickBooks, Xero, NetSuite, and Sage through a single integration point.

## Key Features

- Manage invoices, bills, credit notes, and sales receipts across connected accounting systems
- Manage customers, suppliers, and employees with full CRUD support and batch operations
- Record and query payments, refunds, and payment methods
- Access ledger accounts, journal entries, and general ledger transactions
- Retrieve financial reports including balance sheets and profit & loss statements
- Manage tax rates, expense categories, and expense reports
- Use cursor-based pagination and rich filtering and sorting on list operations
- Authenticate every request with an API key alongside your Apideck Unify application and consumer IDs

## Actions

The connector exposes a single `Client` that covers all Apideck Accounting resource types. Operations are grouped by domain area:

| Client | Actions |
|--------|---------|
| `Client` | Invoices, Bills, Credit Notes, Bill Credit Notes, Payments, Refunds, Customers, Suppliers, Employees, Ledger Accounts, Journal Entries, General Ledger Transactions, Tax Rates, Sales Receipts, Quotes, Projects, Bank Feed Accounts, Bank Feed Statements, Expense Categories, Expense Reports, Payment Methods, Financial Reports, Company Info |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create an Apideck account, configure a Unify application, and obtain the credentials needed to connect.

* **[Action Reference](action-reference.md)**: Full reference for all clients: operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Apideck Accounting** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Apideck Accounting Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-apideck.accounting)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.