---
connector: true
connector_name: "bitly"
title: "Bitly"
description: "Overview of the ballerinax/bitly connector for WSO2 Integrator."
---

# Bitly

Bitly is a link management platform that shortens URLs, manages branded links and QR codes, and reports on how people engage with them. The Bitly connector gives Ballerina programs typed access to version 4 of the Bitly API, enabling you to create and manage Bitlinks, custom Bitlinks, groups, campaigns, channels, webhooks, QR codes, and Bitly Pages, as well as read click, scan, and engagement analytics.

## Key Features

- Shorten long URLs into Bitlinks and expand them back to their original destinations
- Create full Bitlinks with custom back-halves, titles, tags, and deep links
- Read click and engagement metrics broken down by country, city, device type, and referrer
- Organise links with groups, campaigns, channels, and tags
- Create and manage dynamic QR codes with customisable appearance
- Build and publish Bitly Pages (link-in-bio landing pages) with content blocks and analytics
- Register and manage webhooks to receive real-time link events
- Manage organisations, custom domains, and branded short domains

## Actions

The Bitly connector exposes a single client that covers all areas of the Bitly v4 API.

| Client | Actions |
|--------|---------|
| `Client` | Bitlinks (shorten, create, retrieve, update, delete, expand), Click & engagement analytics (by country, city, device, referrer), Custom Bitlinks, Groups, Organisations, Campaigns, Channels, Webhooks, QR Codes, Bitly Pages (Sites), User, Custom Domains |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create a Bitly account and generate a personal access token for authenticating the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Bitly** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Bitly Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-bitly)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.