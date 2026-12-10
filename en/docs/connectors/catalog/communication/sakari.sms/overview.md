---
connector: true
connector_name: "sakari.sms"
title: "Sakari Sms"
description: "Overview of the ballerinax/sakari.sms connector for WSO2 Integrator."
---

# Sakari Sms

The Sakari SMS connector integrates with the Sakari business messaging platform, enabling you to send and track SMS and MMS messages at scale. It provides full access to contacts, messages, conversations, templates, campaigns, drip campaigns, autoresponders, tracked links, and webhooks within a Sakari account. Authentication uses the OAuth 2.0 client-credentials grant against version 1 of the Sakari REST API.

## Key Features

- Create, update, and delete contacts, or upload a CSV of contacts in bulk
- Send SMS and MMS messages to one or more recipients and track delivery status
- Read conversations and retrieve individual messages within them
- Manage message templates for reusable content
- Create, execute, and manage broadcast campaigns and quick campaigns
- Build and control drip campaigns with timed message sequences
- Configure autoresponders to reply automatically to incoming messages
- Subscribe to and manage webhooks for message and contact events
- Track short links and analyse their click statistics by source

## Actions

The Sakari SMS connector exposes a single client for all platform operations.

| Client | Actions |
|--------|---------|
| `Client` | Contacts, Messages, Conversations, Templates, Campaigns, Drip Campaigns, Autoresponders, Tracked Links, Webhooks, Account |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create a Sakari account, generate API credentials, and retrieve your account ID.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Sakari Sms** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Sakari Sms Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-sakari.sms)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.