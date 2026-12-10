---
connector: true
connector_name: "avaza"
title: "Avaza"
description: "Overview of the ballerinax/avaza connector for WSO2 Integrator."
---

# Avaza

The Avaza connector integrates with Avaza, a cloud-based work management platform that brings project management, timesheets, expenses, invoicing, and team scheduling together in one workspace. This connector provides comprehensive access to the Avaza REST API (v1), enabling automation across all major Avaza entities from companies and contacts to projects, tasks, timesheets, invoices, and webhook subscriptions. It authenticates using either an OAuth 2.0 access token or an Avaza personal access token.

## Key Features

- Manage customer companies and contacts, including creation, updates, and lookups
- Create and track projects, sections, tasks, and project member assignments with rate and permission controls
- Log, review, approve, reject, and submit timesheet entries, and control running timers
- Capture and manage expenses with categories, file attachments, merchant lookups, and approval workflows
- Create and manage estimates, invoices, credit notes, recurring invoices, and customer payments
- Manage supplier bills and bill payments with allocation support
- Schedule work bookings and leave for team members with date-range and hour controls
- Subscribe to and manage Avaza events through webhook subscriptions

## Actions

The Avaza connector exposes a single client for interacting with all Avaza resources.

| Client | Actions |
|--------|---------|
| `Client` | Companies & contacts, projects & sections, tasks & discussions, timesheets & timers, expenses & approvals, invoices & estimates, payments & credit notes, bills, schedules, users, webhooks, file attachments, account & lookups |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to obtain an Avaza personal access token or register an OAuth 2.0 application to authenticate with the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Avaza** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Avaza Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-avaza)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.