---
connector: true
connector_name: "interzoid.currencyrate"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/interzoid.currencyrate connector."
---

# Setup Guide

To use the Interzoid Currency Rate connector, you need an active Interzoid account and an API license key.

## Prerequisites

- An Interzoid account (free registration available)

## Step 1: Register for an Interzoid account

Navigate to the [Interzoid registration page](https://www.interzoid.com/register-api-account) and create a new account. Fill in the required details and complete the registration process.

## Step 2: Obtain your API license key

After registering, Interzoid issues an API license key for your account. Copy this key; you will supply it as the `license` parameter when initializing the connector.

:::note
Every API response includes a `Credits` field showing how many calls remain on your license. The connector surfaces this as `CurrencyRate.credits` so your application can monitor usage and stop early if credits run low.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations
