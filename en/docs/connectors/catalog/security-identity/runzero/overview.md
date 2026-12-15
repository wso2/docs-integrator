---
connector: true
connector_name: "runzero"
title: "Runzero"
description: "Overview of the ballerinax/runzero connector for WSO2 Integrator."
---

# Runzero

The Runzero connector integrates with [runZero](https://www.runzero.com/), a cyber asset attack surface management platform that discovers and inventories assets on a network. Using this connector, Ballerina applications can manage organizations, sites, explorers, and scan tasks, query discovered assets, services and vulnerabilities, export inventory data in multiple formats, and administer account users, groups, credentials, and API keys through the runZero REST API.

## Key Features

- Query and manage discovered assets, services, wireless networks, software, and vulnerabilities
- Create and update sites, then launch scans, traffic sampling, and data imports
- Monitor explorers, hosted zones, and scan tasks across organizations
- Export inventory data in JSON, JSON Lines, CSV, and Nmap-style XML formats
- Administer account organizations, users, groups, SSO mappings, credentials, and API keys
- Manage custom integrations and import assets from third-party sources
- Access ServiceNow and Splunk-compatible export formats for ITSM and SIEM integration
- Retrieve health status and release version information for the runZero platform

## Actions

The Runzero connector exposes a single client for interacting with the full runZero REST API, covering both organization-scoped and account-level operations.

| Client | Actions |
|--------|---------|
| `Client` | Asset management, site management, explorer monitoring, task control, inventory export, organization administration, user and group management, credential management, API key management, custom integrations |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to obtain a runZero API key or OAuth client credentials to authenticate the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Runzero** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Runzero Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-runzero)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.