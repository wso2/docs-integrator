---
connector: true
connector_name: "interzoid.globalnumberinfo"
title: "Interzoid Global Number Info"
description: "Overview of the ballerinax/interzoid.globalnumberinfo connector for WSO2 Integrator."
---

# Interzoid Global Number Info

The Interzoid Global Number Info connector enables Ballerina applications to retrieve geographic and device information for international telephone numbers using the Interzoid Get Global Phone Number Information API. For any given number with a country code, it returns the associated country, region, and primary city along with the most commonly spoken languages and a mobile device indicator. This connector is ideal for contact data enrichment, fraud screening, and global communication workflows.

## Key Features

- Look up the country, region, and primary city associated with an international telephone number
- Identify the primary language and up to two additional languages spoken in the number's area
- Detect whether a telephone number belongs to a mobile device
- Retrieve a wealth indicator for the country associated with the number
- Monitor remaining API credits returned with every response
- Screen lists of numbers in bulk to identify mobile versus landline devices

## Actions

The `Client` provides a single operation for retrieving demographic and geographic information for a global telephone number.

| Client | Actions |
|--------|---------|
| `Client` | Geographic lookup, language identification, mobile detection |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to register with Interzoid and obtain the license API key required to authenticate requests.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Interzoid Global Number Info** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Interzoid Global Number Info Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-interzoid.globalnumberinfo)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.