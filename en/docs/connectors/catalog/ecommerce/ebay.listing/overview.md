---
connector: true
connector_name: "ebay.listing"
title: "eBay Listing"
description: "Overview of the ballerinax/ebay.listing connector for WSO2 Integrator."
---

# eBay Listing

The eBay Listing connector integrates with the eBay Listing API, a limited-release API available only to approved developers, that enables partner sites to automatically create eBay listing drafts from items a seller already has on the partner's site. Using this connector, you can submit product details, pricing, charity information, and listing format so the seller can sign in to eBay and publish the listing without re-entering data. It supports both OAuth 2.0 refresh token and bearer token authentication against the eBay marketplace of your choice.

## Key Features

- Create eBay listing drafts directly from partner-site item details
- Set product title, description, brand, images, and item aspects on a draft
- Specify item condition, category, and listing format (fixed price or auction)
- Configure auction start and reserve pricing with currency support
- Link a listing draft to a registered charity with a configurable donation percentage
- Authenticate using an OAuth 2.0 refresh token or a static bearer token
- Target any supported eBay marketplace via the marketplace ID header

## Actions

The connector exposes a single client for interacting with the eBay Listing API.

| Client | Actions |
|--------|---------|
| `Client` | Create item drafts |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to register an eBay developer application, request Listing API access, and obtain the OAuth credentials required by the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients: operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **eBay Listing** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [eBay Listing Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-ebay.listing)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.