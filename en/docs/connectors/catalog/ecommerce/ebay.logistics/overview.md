---
connector: true
connector_name: "ebay.logistics"
title: "eBay Logistics"
description: "Overview of the ballerinax/ebay.logistics connector for WSO2 Integrator."
---

# eBay Logistics

The eBay Logistics connector enables approved sellers to integrate eBay's shipping and logistics capabilities directly into their applications. Using the eBay Logistics API, sellers can request live shipping rates, purchase shipping labels, manage shipments, and handle cancellations, all programmatically via the eBay seller platform. Access to this API is restricted to developers approved by eBay.

## Key Features

- Request live shipping rates for one or more orders from multiple carriers
- Create shipments by selecting and purchasing a specific shipping rate from a quote
- Retrieve shipment details and track shipment status
- Download shipping label files for purchased shipments
- Cancel shipments and monitor the cancellation status
- Retrieve full shipping quote details including all available rates

## Actions

The connector exposes a single client for interacting with the eBay Logistics API endpoints covering shipping quotes and shipment management.

| Client | Actions |
|--------|---------|
| `Client` | Shipping quote creation, shipping quote retrieval, shipment creation, shipment retrieval, label download, shipment cancellation |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create an eBay developer account, generate application credentials, and obtain an OAuth 2.0 access token with the required logistics scope.

* **[Action Reference](action-reference.md)**: Full reference for all clients, operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **eBay Logistics** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [eBay Logistics Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-ebay.logistics)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.