---
connector: true
connector_name: "ebay.browse"
title: "eBay Browse"
description: "Overview of the ballerinax/ebay.browse connector for WSO2 Integrator."
---

# eBay Browse

The eBay Browse connector integrates with the [eBay Buy Browse API](https://developer.ebay.com/api-docs/buy/browse/overview.html), enabling applications to search eBay listings by keyword, category, GTIN, or image, and retrieve detailed item information from the global eBay marketplace. It supports buyer-facing use cases such as price comparison, product discovery, item group browsing, and compatibility checking for parts and accessories.

## Key Features

- Search eBay listings by keyword, category, GTIN, ePID, charity, or aspects with filtering, sorting, and pagination
- Search for listings that visually match a supplied image
- Retrieve full item details individually or in bulk, including pricing, shipping, seller information, and return terms
- Browse all variations of an item group, such as available colors and sizes
- Convert legacy eBay item IDs to Browse API item IDs
- Check whether a part or accessory is compatible with a specific vehicle or product

## Actions

The eBay Browse connector exposes a single `Client` for interacting with the eBay Buy Browse API.

| Client | Actions |
|--------|---------|
| `Client` | Item search, image search, item retrieval, legacy ID conversion, item group browsing, compatibility checking |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create an eBay developer account and obtain the OAuth 2.0 credentials required by the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, including operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **eBay Browse** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [eBay Browse Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-ebay.browse)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.