---
connector: true
connector_name: "karbon"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/karbon connector."
---

# Setup Guide

To use the Karbon connector, you need a Karbon account with API access enabled and two credentials: an Application ID and an Access Key.

## Prerequisites

- A Karbon account with API access enabled
- Permission to register an API application and to view the Connected Apps settings page

## Register your API application

Contact Karbon to register your API application. Karbon sends you the **Application ID** for the application by secure message when the registration is complete.

:::note
The Application ID is used as a Bearer token value. Configure it in the connector without the `Bearer ` prefix — the connector adds the prefix automatically when it sends the `Authorization` header.
:::

## Obtain your Access Key

1. Sign in to your Karbon account.
2. Open **Settings > Connected Apps**.
3. Copy the **Access Key** for your Karbon tenant.

:::note
Both the Application ID and the Access Key must be provided when initialising the connector. The connector sends the Application ID in the `Authorization` header and the Access Key in the `AccessKey` header on every request.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations