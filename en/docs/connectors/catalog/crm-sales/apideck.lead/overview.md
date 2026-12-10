---
connector: true
connector_name: "apideck.lead"
title: "Apideck Lead"
description: "Overview of the ballerinax/apideck.lead connector for WSO2 Integrator."
---

# Apideck Lead

The Apideck Lead connector integrates with the [Apideck](https://www.apideck.com/) unified API platform to provide access to sales lead data across multiple CRM systems through a single consistent interface. Using Apideck Unify, you can create, read, update, delete, and list leads without writing separate integrations for each CRM your customers use. The connector targets version 10.63.0 of the Apideck Lead API and works with any CRM integration your consumers have activated in Apideck Vault.

## Key Features

- Create new leads in the CRM your customers use with full contact and company details
- Read a single lead by ID or list all leads with filtering and sorting options
- Update existing lead records to reflect status changes or new information
- Delete stale or duplicate leads to keep CRM data clean
- Paginate through large lead datasets using cursor-based pagination
- Work across many CRM integrations through one unified lead data model
- Authenticate every request with an API key plus Apideck Unify application and consumer IDs

## Actions

The Apideck Lead connector exposes a single client for interacting with lead records across connected CRM systems.

| Client | Actions |
|--------|---------|
| `Client` | List leads, create leads, retrieve a lead by ID, update lead fields, delete leads |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create an Apideck account, obtain your API key and application ID, and activate a CRM integration for your consumer.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Apideck Lead** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Apideck Lead Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-apideck.lead)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.