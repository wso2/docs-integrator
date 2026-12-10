---
connector: true
connector_name: "ebay.finances"
title: "eBay Finances"
description: "Overview of the ballerinax/ebay.finances connector for WSO2 Integrator."
---

# eBay Finances

The eBay Finances connector enables Ballerina applications to retrieve seller payouts, monetary transaction details, billing activity, and account funds information from the eBay Finances API (v1.19.1). It is designed for sellers who need to reconcile payouts against the individual sales, refunds, fees, and transfers that make up each payment. The connector supports OAuth 2.0 authentication and covers all major financial reporting capabilities exposed by eBay's seller finances platform.

## Key Features

- Retrieve a list of seller payouts or look up a specific payout by ID
- Get a summary of payout totals for a date range or filter criteria
- List and summarize monetary transactions by date, type, or payout
- Review the funds available, in processing, and on hold in the seller's account
- Access order-level earnings including gross amounts, expenses, and refunds
- List billing activities such as eBay fees charged over a period
- Look up details of an individual fund transfer by transfer ID
- Filter and paginate all collections to handle large data sets

## Actions

The connector exposes a single client for interacting with the eBay Finances API.

| Client | Actions |
|--------|---------|
| `Client` | Payout retrieval and summary, transaction listing and summary, order earnings and summary, seller funds summary, billing activity listing, transfer lookup |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to register an eBay developer application, obtain OAuth credentials, and acquire the user access token required by the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **eBay Finances** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [eBay Finances Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-ebay.finances)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.