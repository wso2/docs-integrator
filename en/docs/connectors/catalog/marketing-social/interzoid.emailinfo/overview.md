---
connector: true
connector_name: "interzoid.emailinfo"
title: "Interzoid Email Info"
description: "Overview of the ballerinax/interzoid.emailinfo connector for WSO2 Integrator."
---

# Interzoid Email Info

The Interzoid Email Info connector integrates with the Interzoid Email Address Validation Demographics API to validate email addresses and return rich domain intelligence. Given any email address, it checks deliverability, detects problematic address types, and surfaces organizational data such as company name, headcount, revenue, and headquarters location. Use it to clean contact lists, guard sign-up flows, and enrich sales leads in real time.

## Key Features

- Validate email addresses and check mail-server reachability
- Detect disposable, generic, vulgar, governmental, and educational addresses
- Retrieve the domain owner, organization name, and description
- Look up annual revenue and employee headcount for the sending domain
- Identify headquarters city and country for the organization
- Obtain the geolocation of the domain owner
- Access the organization's social media handle (X/Twitter)
- Track remaining API credits per response

## Actions

The `Client` provides a single operation for retrieving full email address information and validation results.

| Client | Actions |
|--------|---------|
| `Client` | Email validation, domain intelligence, organization enrichment |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to register for an Interzoid account and obtain the API license key required to authenticate requests.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Interzoid Email Info** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Interzoid Email Info Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-interzoid.emailinfo)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.