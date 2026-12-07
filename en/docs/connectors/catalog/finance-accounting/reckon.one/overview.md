---
connector: true
connector_name: "reckon.one"
title: "Reckon One"
description: "Overview of the ballerinax/reckon.one connector for WSO2 Integrator."
---

Reckon One is a cloud accounting platform for small businesses and their accountants. The connector gives you access to version 2 of the Reckon One API, so you can read and manage accounting data in a Reckon One book from your integrations. With it you can automate financial workflows such as customer billing, supplier payment tracking, payroll processing and reporting.

## Key Features

- Manage customers, suppliers and contacts, including their addresses and phone numbers
- Create, update and retrieve sales invoices, bills, payments and other transactions
- Work with ledger accounts, items, tax rates and other chart-of-accounts reference data
- Run payroll, superannuation and financial reports
- Read and update book-level settings and templates

## Actions

The connector exposes a single client, `Client`, for all Reckon One API v2 operations. Every operation targets a book identified by its `bookId`.

| Client | Actions |
|--------|---------|
| `Client` | Contacts & Customers, Suppliers, Invoices & Credit Notes, Bills, Banking, Ledger Accounts & Items, Tax Rates, Payroll & Timesheets, Reports, Book Management |

See the [Actions](action-reference.md) page for the full list of operations, with their parameters and return types.

## Documentation

- [Setup Guide](setup-guide.md): How to register an application with Reckon, obtain OAuth 2.0 credentials, and retrieve your subscription key and book ID.
- [Actions](action-reference.md): Full reference for the client's operations, parameters and return types.
- [Example](example.md): Retrieve a book from Reckon One by its ID and log the book details.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

- [Reckon One Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-reckon.one)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.
