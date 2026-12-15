---
connector: true
connector_name: "bintable"
title: "Bintable"
description: "Overview of the ballerinax/bintable connector for WSO2 Integrator."
---

# Bintable

Bintable is a Bank Identification Number (BIN) lookup service that returns card metadata, including the card brand, type, issuer, and country, from the leading digits of a payment card number. The Bintable connector lets Ballerina applications call the Bintable API to perform BIN lookups and check the remaining balance and expiry of an API key account.

## Key Features

- Look up card brand, type, issuer, and country details from a BIN
- Check the remaining account balance and package expiry
- Authenticate with a single API key
- Lightweight integration requiring only an API key, no OAuth flow needed
- Access the Bintable v1 REST API from any Ballerina service or integration

## Actions

The connector exposes a single client for all Bintable API operations.

| Client | Actions |
|--------|---------|
| `Client` | BIN lookup, account balance check |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create a Bintable account and obtain the API key needed to authenticate connector requests.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Bintable** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Bintable Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-bintable)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.