---
connector: true
connector_name: "cloudmersive.currency"
title: "Cloudmersive Currency"
description: "Overview of the ballerinax/cloudmersive.currency connector for WSO2 Integrator."
---

# Cloudmersive Currency

The Cloudmersive Currency connector provides programmatic access to the Cloudmersive Currency API, enabling applications to retrieve live exchange rates and convert prices between currencies. It supports looking up all currencies and countries supported by the API, fetching the current rate between any two ISO 4217 currency codes, and converting a price from a source currency to a destination currency in a single call.

## Key Features

- List all currencies and their associated countries supported by the Cloudmersive Currency API
- Retrieve the live exchange rate between any two supported ISO 4217 currency codes
- Convert a price from a source currency into a destination currency and receive a formatted result
- Authenticate with a single Cloudmersive API key passed as a request header

## Actions

The connector exposes a single client for all currency operations.

| Client | Actions |
|--------|---------|
| `Client` | Currency listing, exchange rate lookup, currency price conversion |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create a Cloudmersive account and obtain an API key to authenticate the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Cloudmersive Currency** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Cloudmersive Currency Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-cloudmersive.currency)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.