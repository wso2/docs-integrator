---
connector: true
connector_name: "pipedrive"
title: "Pipedrive"
description: "Overview of the ballerinax/pipedrive connector for WSO2 Integrator."
---

# Pipedrive

Pipedrive is a sales CRM and pipeline management platform that helps sales teams track leads, deals, contacts, activities, and products through customizable sales pipelines. The Pipedrive connector integrates with the [Pipedrive API v2](https://pipedrive.readme.io/docs/pipedrive-api-v2), enabling you to manage the full sales lifecycle, from initial lead capture through deal closure and project delivery, directly from your integrations.

## Key Features

- Manage deals through customizable sales pipelines, including archived deals, followers, and deal-to-lead conversion
- Track and schedule activities linked to deals, contacts, and organizations
- Manage persons and organizations with custom fields and follower relationships
- Manage products, product variations, images, discounts, and installments attached to deals
- Configure and monitor sales pipelines and pipeline stages
- Manage projects, project boards, tasks, and project templates
- Search across deals, persons, organizations, leads, products, and projects
- Extend data models with custom fields for deals, persons, organizations, products, and projects

## Actions

The connector exposes a single client that covers all Pipedrive API v2 resources.

| Client | Actions |
|--------|---------|
| `Client` | Activities, Deals, Persons, Organizations, Products, Leads, Pipelines, Stages, Projects, Tasks, Search |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to obtain your Pipedrive API token or configure OAuth 2.0 credentials to authenticate the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Pipedrive** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Pipedrive Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-pipedrive)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.
