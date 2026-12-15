---
connector: true
connector_name: "interzoid.statedata"
title: "Interzoid Statedata"
description: "Overview of the ballerinax/interzoid.statedata connector for WSO2 Integrator."
---

# Interzoid Statedata

The Interzoid Statedata connector enables Ballerina applications to standardize state and province names from free-form or inconsistent input and retrieve their official two-letter abbreviations. It integrates with the Interzoid State/Province Standardization API, which applies AI-driven algorithms and curated knowledge bases to resolve variations in state and province names across the United States, Canada, and other regions. This connector is well suited for data quality workflows, CRM deduplication, and address validation pipelines.

## Key Features

- Standardize free-form or misspelled state and province names to their official forms
- Retrieve the two-letter abbreviation for any standardized state or province
- Select the AI model and algorithm used for standardization (e.g., `ai-medium`)
- Monitor remaining API license credits returned with each response
- Lightweight single-operation API with simple query-based invocation
- Supports both U.S. states and Canadian provinces

## Actions

The connector exposes a single client for interacting with the Interzoid State/Province Standardization API.

| Client | Actions |
|--------|---------|
| `Client` | State and province name standardization, abbreviation lookup |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to register for an Interzoid account and obtain the API license key required to authenticate the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Interzoid Statedata** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Interzoid Statedata Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-interzoid.statedata)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.