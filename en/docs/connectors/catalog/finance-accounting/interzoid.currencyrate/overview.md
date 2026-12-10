---
connector: true
connector_name: "interzoid.currencyrate"
title: "Interzoid Currency Rate"
description: "Overview of the ballerinax/interzoid.currencyrate connector for WSO2 Integrator."
---

# Interzoid Currency Rate

The Interzoid Currency Rate connector enables Ballerina applications to retrieve live currency exchange rates from the Interzoid Live Currency Exchange Rates API. For any given currency symbol (such as EUR or USD), the connector returns the currency name, associated country or region, current exchange rate, and remaining API credits. It is ideal for financial applications that need up-to-date foreign exchange data.

## Key Features

- Retrieve the live exchange rate for any supported currency symbol
- Get the full currency name and associated country or region
- Monitor remaining Interzoid API license credits returned with every call
- Simple API-key-based authentication via a license query parameter
- Support for HTTP connection tuning including timeouts, retries, and circuit breakers

## Actions

The connector exposes a single client for interacting with the Interzoid Live Currency Exchange Rates API.

| Client | Actions |
|--------|---------|
| `Client` | Retrieve live currency exchange rates by symbol |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to register for an Interzoid account and obtain an API license key.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Interzoid Currency Rate** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Interzoid Currency Rate Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-interzoid.currencyrate)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.
