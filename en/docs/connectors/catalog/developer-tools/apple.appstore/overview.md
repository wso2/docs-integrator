---
connector: true
connector_name: "apple.appstore"
title: "Apple App Store"
description: "Overview of the ballerinax/apple.appstore connector for WSO2 Integrator."
---

# Apple App Store

The Apple App Store connector integrates with the [Apple App Store Connect API](https://appstoreconnect.apple.com/) (v4.5.1) to let you automate the tasks you perform on the App Store Connect website. Use it to manage apps, builds, TestFlight beta testing, app metadata, pricing and availability, users and access, and customer reviews, all without handling the underlying REST details directly.

## Key Features

- Manage apps, builds, bundle IDs, certificates, devices, and provisioning profiles
- Run TestFlight beta testing by creating and managing beta groups and testers
- Read customer reviews and manage App Store version metadata
- Manage team members, user invitations, and API access roles
- Control pricing, availability, and in-app purchase configurations
- Authenticate using an App Store Connect API JSON Web Token (JWT)

## Actions

The connector exposes a single client that covers the full breadth of the App Store Connect API.

| Client | Actions |
|--------|---------|
| `Client` | App management, build management, TestFlight beta testing, customer reviews, App Store version metadata, users and access, pricing and availability |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create an App Store Connect API key and generate the JWT token required to authenticate the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Apple App Store** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Apple App Store Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-apple.appstore)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.