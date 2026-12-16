---
connector: true
connector_name: "apideck.lead"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/apideck.lead connector."
---

# Setup Guide

To use the Apideck Lead connector, you need an Apideck account with a Unify application and a consumer that has an active CRM integration.

## Prerequisites

- An [Apideck](https://www.apideck.com/) account
- A CRM system that your consumer can connect through Apideck Vault

## Step 1: Sign up or log in to Apideck

1. Go to the [Apideck dashboard](https://app.apideck.com/).
2. Sign up for a new account, or log in to your existing account.

## Step 2: Create a Unify application

1. From the Apideck dashboard, create a new Unify application, or open an existing one.
2. Note that the application groups all API keys and consumer connections together.

## Step 3: Obtain your API key and application ID

1. Open the application's API keys page at [app.apideck.com/unify/api-keys](https://app.apideck.com/unify/api-keys).
2. Copy your secret API key and your application ID.
3. Use the API key to authenticate the connection, and pass the application ID as a request header when calling the Lead API.

:::note
Keep the secret API key out of client-side code and version control. Store it in a secure configuration file or secrets manager.
:::

## Step 4: Activate a CRM integration for a consumer

1. Choose a consumer ID that identifies the user or account whose CRM data you want to access.
2. Open Apideck Vault and activate a supported CRM integration for that consumer.
3. Confirm the integration is active. The Apideck Lead API then routes requests for that consumer to the connected CRM.

## Next steps

- [Action Reference](action-reference.md) - Available operations