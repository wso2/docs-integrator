---
connector: true
connector_name: "karbon"
title: "Karbon"
description: "Overview of the ballerinax/karbon connector for WSO2 Integrator."
---

# Karbon

The Karbon connector integrates Ballerina applications with the [Karbon](https://karbonhq.com/) practice management platform via its v3 API. Accounting and professional services firms use Karbon to manage clients, work, teams, time, and billing, and this connector exposes the full breadth of those capabilities from a single client.

## Key Features

- Manage client records: contacts, organizations, and client groups, including their business cards
- Create, update, and track work items, work schedules, and work templates
- Retrieve teams, users, roles, timesheets, and individual time entries
- Read invoices and payments, and record or reverse manual payments
- Upload, list, and download files, and attach notes and comments to client work
- Subscribe to webhooks and manage custom field definitions and values
- Manage integration task definitions and integration tasks
- Access tenant settings, estimate summaries, and expenses

## Actions

The Karbon connector exposes a single client that covers all practice management resources, from client and work management to billing and file storage.

| Client | Actions |
|--------|---------|
| `Client` | Contacts, Organizations, Client Groups, Business Cards, Work Items, Work Schedules, Work Templates, Teams, Roles, Users, Timesheets, Individual Time Entries, Invoices, Payments, Manual Payments, Notes, Files, Custom Fields, Webhook Subscriptions, Integration Tasks, Estimate Summaries, Expenses, Comments, Tenant Settings |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to register an API application with Karbon and obtain the credentials needed to authenticate the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients — operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Karbon** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Karbon Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-karbon)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.