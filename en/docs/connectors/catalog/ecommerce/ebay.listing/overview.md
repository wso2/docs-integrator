---
connector: true
connector_name: "ebay.listing"
title: "Ebay Listing"
description: "Overview of the ballerinax/ebay.listing connector for WSO2 Integrator."
---

# Ebay Listing

The Ebay Listing connector integrates with the eBay Listing API, a limited release API available to approved partner developers, enabling a partner site to automatically create eBay listing drafts from items a seller already has on the partner's platform. Once a draft is created, the seller signs into eBay to review and publish the listing. This connector provides typed access to version v1_beta.3.1 of the eBay Listing API.

## Key Features

- Create eBay listing drafts directly from items on a partner site
- Set product details including title, description, brand, images, and item aspects
- Configure item condition (new, used, certified refurbished, and more)
- Support fixed price and auction listing formats
- Configure auction-specific pricing including start price and reserve price
- Link listings to charitable organizations with a configurable donation percentage
- Authenticate using an OAuth 2.0 refresh token or a bearer token
- Target specific eBay marketplaces via the marketplace ID header

## Actions

The Ebay Listing connector exposes a single client for interacting with the eBay Listing API.

| Client | Actions |
|--------|---------|
| `Client` | Create item listing drafts |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: Steps to create an eBay developer account, register an application, and obtain the OAuth 2.0 credentials needed to authenticate the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Ebay Listing Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-ebay.listing)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.
