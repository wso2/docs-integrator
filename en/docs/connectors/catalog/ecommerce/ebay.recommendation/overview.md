---
connector: true
connector_name: "ebay.recommendation"
title: "Ebay Recommendation"
description: "Overview of the ballerinax/ebay.recommendation connector for WSO2 Integrator."
---

# Ebay Recommendation

The Ebay Recommendation connector enables Ballerina applications to integrate with the eBay Recommendation API, providing sellers with data-driven insights to optimize their listings. It supports the find listing recommendations operation, which returns Promoted Listings ad recommendations and trending bid percentages for a seller's active listings. Using OAuth 2.0, the connector authenticates securely against eBay's seller inventory scope.

## Key Features

- Find Promoted Listings ad recommendations for all active listings or a specific set of listing IDs
- Retrieve trending ad rates (bid percentages) to benchmark Promoted Listings campaign performance
- Filter recommendations by type, such as AD recommendations, to focus on the most relevant results
- Page through large result sets using limit and offset query parameters
- Authenticate using OAuth 2.0 refresh token grant or a bearer token
- Support for multiple eBay marketplaces via the marketplace ID header

## Actions

The Ebay Recommendation connector exposes a single client for interacting with the eBay Recommendation API.

| Client | Actions |
|--------|---------|
| `Client` | Find listing recommendations, retrieve trending ad rates, paginate results |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create an eBay developer account, generate a keyset, and obtain OAuth 2.0 credentials required to authenticate the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Ebay Recommendation** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Ebay Recommendation Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-ebay.recommendation)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.