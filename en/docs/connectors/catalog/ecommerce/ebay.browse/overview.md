---
connector: true
connector_name: "ebay.browse"
title: "Ebay Browse"
description: "Overview of the ballerinax/ebay.browse connector for WSO2 Integrator."
---

# Ebay Browse

The Ebay Browse connector integrates with the [eBay Buy Browse API](https://developer.ebay.com/api-docs/buy/browse/overview.html), allowing applications to search eBay listings by keyword, category, product identifier, or image and retrieve detailed item information. It enables buyers to discover and evaluate eBay products programmatically, including checking part compatibility and resolving legacy item identifiers.

## Key Features

- Search eBay listings by keyword, category, GTIN, ePID, charity, or item aspects with filtering, sorting, and pagination
- Search for listings by image similarity
- Retrieve full item details individually or in bulk, including pricing, shipping, seller information, and return terms
- Browse all variations of an item group (such as colors and sizes)
- Convert legacy eBay item IDs to Browse API item IDs
- Check whether a part or accessory is compatible with a specific product
- OAuth 2.0 client credentials grant with automatic token management

## Actions

The Ebay Browse connector exposes a single client for interacting with the eBay Buy Browse API.

| Client | Actions |
|--------|---------|
| `Client` | Search items by keyword or image, retrieve single items, retrieve multiple items, retrieve item groups, resolve legacy item IDs, check item compatibility |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create an eBay developer account, generate an application keyset, and obtain the OAuth 2.0 credentials needed to use the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Ebay Browse Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-ebay.browse)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.
