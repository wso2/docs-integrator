---
connector: true
connector_name: "ebay.negotiation"
title: "eBay Negotiation"
description: "Overview of the ballerinax/ebay.negotiation connector for WSO2 Integrator."
---

# eBay Negotiation

The eBay Negotiation connector integrates with the eBay Negotiation API, enabling sellers to proactively send discount offers to buyers who have shown interest in their listings — such as adding items to a watchlist or abandoning a shopping cart. Using this connector, sellers can find eligible listings, craft personalized discount offers, and increase sales velocity by reaching out to already-interested buyers. It supports authentication via eBay OAuth 2.0 user tokens scoped to the seller's inventory.

## Key Features

- Find eBay listings that are eligible for seller-initiated discount offers, with pagination support
- Send percentage or fixed-price discount offers to interested buyers
- Customize offer messages to increase buyer conversion rates
- Control offer duration and configure whether buyers may submit counter-offers
- Page through large sets of eligible listings with configurable limit and offset parameters
- Authenticate using an eBay OAuth 2.0 bearer token or refresh token grant

## Actions

The connector exposes a single client for interacting with the eBay Negotiation API. Use it to discover eligible listings and dispatch offers to interested buyers.

| Client | Actions |
|--------|---------|
| `Client` | Find eligible items, Send offers to interested buyers |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to register an eBay developer application and obtain the OAuth 2.0 credentials required by the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **eBay Negotiation** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [eBay Negotiation Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-ebay.negotiation)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.