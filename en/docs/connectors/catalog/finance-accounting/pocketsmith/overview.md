---
connector: true
connector_name: "pocketsmith"
title: "Pocketsmith"
description: "Overview of the ballerinax/pocketsmith connector for WSO2 Integrator."
---

# Pocketsmith

The Pocketsmith connector integrates with [PocketSmith](https://www.pocketsmith.com/), a personal finance and budgeting platform that consolidates bank accounts, transactions, categories, budgets, and cash-flow forecasts in one place. Using this connector, Ballerina applications can programmatically read and manage financial data via version 2.0 of the PocketSmith API. It supports authentication through a developer key or OAuth 2.0, giving teams flexibility for both personal tools and multi-user integrations.

## Key Features

- Manage users, institutions, and accounts including balances and display ordering
- Create, read, update, and delete transaction accounts and individual transactions with filtering by date, type, and review status
- Organise spending with categories, subcategories, and category rules for automatic transaction assignment
- Analyse budgets, track spending trends, and retrieve forecast events per user or scenario
- Manage attachments and link them to specific transactions
- Retrieve and assign saved searches and user-defined labels
- Look up supported currencies and time zones for internationalisation

## Actions

The Pocketsmith connector exposes a single client that covers all PocketSmith API resources, from user and account management through to budget analysis and event forecasting.

| Client | Actions |
|--------|---------|
| `Client` | Users, Institutions, Accounts, Transaction Accounts, Transactions, Categories, Category Rules, Budget Analysis, Events, Attachments, Labels, Saved Searches, Currencies, Time Zones |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to obtain a PocketSmith developer key or configure OAuth 2.0 credentials for use with the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Pocketsmith** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Pocketsmith Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-pocketsmith)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.