---
connector: true
connector_name: "apideck.proxy"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/apideck.proxy connector."
---

# Setup Guide

To use the Apideck Proxy connector, you need an Apideck account with a Unify application and at least one consumer connected to a downstream service in Vault.

## Prerequisites

- An [Apideck](https://app.apideck.com/) account
- Access to Apideck Unify and Vault

## Create an Apideck account and application

1. Sign up or log in at [Apideck](https://app.apideck.com/).
2. Open **Unify** and create a new application, or select an existing one.

## Obtain the API key and application ID

1. In your application's **Configuration** settings, copy the **API key**. Keep it secret and never expose it in client-side code.
2. On the same page, copy the **Application ID**.

:::note
Both the API key and the application ID are required to authenticate every request through the proxy.
:::

## Connect a consumer to a downstream service

1. Open **Vault** and create a consumer, noting its **consumer ID**.
2. Activate the downstream service you want to call (for example, Pipedrive or HubSpot) for that consumer and complete its authorization flow.
3. Note the **service ID** of the connection. The service ID is only required when the consumer has more than one integration active.

:::note
At proxy call time, you supply the consumer ID, service ID, and downstream URL as request headers (`x-apideck-consumer-id`, `x-apideck-service-id`, and `x-apideck-downstream-url`). Apideck Vault injects the downstream credentials automatically.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations