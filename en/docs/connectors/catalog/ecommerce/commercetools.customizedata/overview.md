---
connector: true
connector_name: "commercetools.customizedata"
title: "Commercetools Customize Data"
description: "Overview of the ballerinax/commercetools.customizedata connector for WSO2 Integrator."
---

# Commercetools Customize Data

The commercetools Customize Data connector enables applications to manage customization resources in a commercetools Project, including product types, custom types, and custom objects. It integrates with the commercetools HTTP API v1, allowing merchants to model their own product attributes, add custom fields to platform resources, and store arbitrary JSON data as custom objects. Authentication is handled through the OAuth 2.0 client credentials grant using a commercetools API client.

## Key Features

- Create, query, update, and delete product types by ID or by key
- Add numeric, text, and other attribute definitions to product types using versioned update actions
- Create, query, update, and delete custom types that extend commercetools resources with additional fields
- Store, retrieve, and delete custom objects organized by container and key
- Query custom objects and product types with filtering, sorting, and pagination support
- Protect concurrent modifications with version-based optimistic locking
- Authenticate securely via OAuth 2.0 client credentials using a commercetools API client

## Actions

The connector exposes a single client for all customize-data operations across custom objects, product types, and types.

| Client | Actions |
|--------|---------|
| `Client` | Custom object management, product type management, custom type management |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create a commercetools API client and obtain the credentials needed to connect.

* **[Action Reference](action-reference.md)**: Full reference for all clients: operations, parameters, return types, and sample code.

* **[Example](example.md)**: A step-by-step guide to listing the product types of a commercetools project with the connector.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [commercetools Customize Data Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-commercetools.customizedata)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.