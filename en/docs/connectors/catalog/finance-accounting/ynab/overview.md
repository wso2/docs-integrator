---
connector: true
connector_name: "ynab"
title: "Ynab"
description: "Overview of the ballerinax/ynab connector for WSO2 Integrator."
---

# Ynab

The Ynab connector integrates with [YNAB (You Need A Budget)](https://www.ynab.com/), a personal budgeting platform built around assigning every dollar a purpose. It wraps version 1.87.0 of the YNAB REST API, enabling Ballerina applications to read and manage budget plans, accounts, categories, payees, transactions, and scheduled transactions. With this connector you can automate personal finance workflows, extract spending insights, and synchronise financial records directly from your Ballerina integration.

## Key Features

- Read budget plans and plan settings, with delta requests based on server knowledge
- Manage accounts and retrieve account balances across all tracked financial accounts
- Create, update, and delete categories and category groups, including per-month budget assignments
- Browse, create, update, and manage payees and their associated locations
- Review monthly budget summaries and money movements, including per-month breakdowns
- Create, read, update, delete, and import transactions against any plan
- Manage scheduled (recurring) transactions, including creating, updating, and deleting future-dated entries
- Retrieve transactions filtered by account, category, payee, or month

## Actions

The Ynab connector exposes a single client for interacting with the YNAB REST API.

| Client | Actions |
|--------|---------|
| `Client` | User info, budget plans, accounts, categories, category groups, payees, payee locations, plan months, money movements, transactions, scheduled transactions |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create a YNAB personal access token for authenticating the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Ynab** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Ynab Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-ynab)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.