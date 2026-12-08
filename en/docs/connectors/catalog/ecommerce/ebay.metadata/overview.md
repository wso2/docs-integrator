---
connector: true
connector_name: "ebay.metadata"
title: "eBay Metadata"
description: "Overview of the ballerinax/ebay.metadata connector for WSO2 Integrator."
---

# eBay Metadata

The eBay Metadata connector enables Ballerina applications to access the eBay Metadata API, which provides marketplace-specific configuration data essential for creating and managing eBay listings. It delivers category listing policies, shipping carrier and service details, parts compatibility information, sales tax jurisdictions, and hazardous material and product safety label data for regulatory compliance.

## Key Features

- Retrieve category listing policies including item conditions, listing structure, return policies, and regulatory requirements
- Access marketplace currencies, minimum listing prices, and sales tax jurisdictions for supported countries
- Query shipping carriers, shipping services, handling times, shipping locations, and excluded shipping locations
- Look up automotive and other parts compatibility data by specification, property names, and property values
- Retrieve hazardous materials labels and product safety label information for compliance in listing flows
- Obtain policies for classified ads, eBay Motors listings, negotiated pricing, and site visibility
- Support for extended producer responsibility policies across multiple eBay marketplaces
- Access multi-marketplace policy data via a single consistent API surface

## Actions

The connector exposes a single `Client` that covers all Metadata API resource groups, including marketplace policies, shipping configuration, parts compatibility lookups, and compliance label retrieval.

| Client | Actions |
|--------|---------|
| `Client` | Category Policies, Shipping Options, Parts Compatibility, Marketplace Info, Compliance Labels |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create an eBay developer account, generate application credentials, and obtain the OAuth scope required to authenticate the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **eBay Metadata** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [eBay Metadata Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-ebay.metadata)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.