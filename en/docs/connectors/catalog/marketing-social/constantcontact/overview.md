---
connector: true
connector_name: "constantcontact"
title: "Constant Contact"
description: "Overview of the ballerinax/constantcontact connector for WSO2 Integrator."
---

# Constant Contact

Constant Contact is a leading email marketing platform for small businesses, providing tools for contact management, email campaigns, automation workflows, event management, social posting, and performance reporting. The Constant Contact connector integrates with version 3 of the Constant Contact API and lets applications manage contacts, run email campaigns, track engagement, and handle partner account operations programmatically.

## Key Features

- Create, update, import, and delete contacts, contact lists, tags, and custom fields
- Draft, schedule, and send email campaigns with support for A/B testing on campaign activities
- Track campaign performance with email, SMS, and landing page reports
- Manage events, registrations, and attendee check-ins
- Publish social posts and browse connected social profiles and hashtag groups
- Build and manage audience segments with custom criteria
- Run bulk activities for contact exports, imports, and list membership changes
- Provision and manage partner client accounts and webhook subscriptions

## Actions

The Constant Contact connector exposes a single `Client` that covers the full breadth of the Constant Contact V3 API, from account settings and contact management to email campaigns, events, and social publishing.

| Client | Actions |
|--------|---------|
| `Client` | Account management, Contacts, Contact lists, Tags, Custom fields, Segments, Bulk activities, Email campaigns, Events, Social posts, Partner management |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to register a Constant Contact developer application and obtain OAuth 2.0 credentials to authenticate the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Constant Contact** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Constant Contact Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-constantcontact)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.
