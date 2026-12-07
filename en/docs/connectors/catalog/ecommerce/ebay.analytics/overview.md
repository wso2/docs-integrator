---
connector: true
connector_name: "ebay.analytics"
title: "eBay Analytics"
description: "Overview of the ballerinax/ebay.analytics connector for WSO2 Integrator."
---

# eBay Analytics

The eBay Analytics connector integrates with eBay's Analytics API to provide data and insights about a seller and their eBay business. It lets you retrieve listing traffic reports, review seller standards profiles across eBay programs, and check customer service metrics alongside peer benchmarks, all without handling the underlying REST details directly. Use it to identify where improvements can increase sales and strengthen a seller's standing on eBay.

## Key Features

- Retrieve daily or per-listing traffic reports with configurable dimensions, metrics, filters, and sort order
- Review seller standards profiles for every program the seller participates in
- Fetch a single seller standards profile by program and cycle (current or projected)
- Check customer service metrics (item-not-as-described, item-not-received) with peer-group benchmark comparisons
- Authenticate with either an OAuth 2.0 refresh token grant or a bearer token
- Filter traffic reports by marketplace, date range, and specific listing IDs
- Sort traffic reports by any supported metric for targeted performance analysis

## Actions

The eBay Analytics connector exposes a single client for accessing all seller analytics resources.

| Client | Actions |
|--------|---------|
| `Client` | Traffic report retrieval, seller standards profile listing, seller standards profile lookup, customer service metric retrieval |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to register for the eBay Developers Program, create an application keyset, and obtain the OAuth credentials required by the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **eBay Analytics** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [eBay Analytics Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-ebay.analytics)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.