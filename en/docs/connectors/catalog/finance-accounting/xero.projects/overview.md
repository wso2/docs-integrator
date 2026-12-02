---
connector: true
connector_name: "xero.projects"
title: "Xero Projects"
description: "Overview of the ballerinax/xero.projects connector for WSO2 Integrator."
---

# Xero Projects

The Xero Projects connector integrates with the [Xero](https://www.xero.com/) cloud-based accounting platform, specifically its Projects API (version 2.0). It enables you to track time and costs against client work by managing projects, tasks, time entries, and the users who can be assigned work within your Xero organisation.

## Key Features

- Create, retrieve, update, and close projects for your contacts
- Manage project tasks with time-based, fixed, or non-chargeable charge rates
- Log, update, and delete time entries against project tasks
- Filter time entries by user, task, date range, or invoice status
- List project users and page through large result sets efficiently
- Retrieve and patch individual project statuses independently of full project updates
- Support for paginated listing of projects, tasks, time entries, and users

## Actions

The connector exposes a single client for all Projects API operations, covering project management, task management, time entry management, and user listing.

| Client | Actions |
|--------|---------|
| `Client` | Project management, Task management, Time entry management, Project user listing |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to register a Xero app, obtain OAuth 2.0 credentials, and retrieve your organisation's tenant ID.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Xero Projects** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Xero Projects Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-xero.projects)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.
