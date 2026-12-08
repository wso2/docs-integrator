---
connector: true
connector_name: "xero.assets"
title: "Xero Assets"
description: "Overview of the ballerinax/xero.assets connector for WSO2 Integrator."
---

# Xero Assets

The Xero Assets connector integrates with the [Xero Assets API](https://developer.xero.com/documentation/api/assets/overview), which exposes the fixed asset features of the Xero cloud-based accounting platform. It enables applications to register and retrieve fixed assets, manage asset types with their depreciation settings, and read organisation-level fixed asset configuration. The connector supports version 1.0 of the Xero Assets API.

## Key Features

- Search fixed assets by status with paging, ordering, and text filtering
- Register new fixed assets against your Xero organisation
- Retrieve a single fixed asset with its full depreciation details
- Create and list asset types along with their depreciation settings
- Read organisation-level fixed asset settings such as the asset number prefix and last depreciation date
- Idempotent asset and asset-type creation using the Xero Idempotency-Key header

## Actions

The `Client` provides all operations for working with fixed assets, asset types, and settings in a Xero organisation.

| Client | Actions |
|--------|---------|
| `Client` | Fixed asset search and registration, asset retrieval, asset type management, settings retrieval |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create a Xero app and obtain the OAuth 2.0 credentials needed to authenticate the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients: operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Xero Assets** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Xero Assets Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-xero.assets)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.