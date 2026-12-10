---
connector: true
connector_name: "sakari.sms"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/sakari.sms connector."
---

# Setup Guide

To use the Sakari Sms connector, you need a Sakari account and a set of OAuth 2.0 API credentials.

## Prerequisites

- A [Sakari](https://sakari.io) account with at least one messaging account configured

## Step 1: Sign in to your Sakari account

1. Sign in to your [Sakari](https://sakari.io) account.

## Step 2: Create API credentials

1. Open the API settings of your Sakari account.
2. Create a new set of API credentials.
3. Note the client ID and the client secret that are generated. These values are used to obtain access tokens via the OAuth 2.0 client-credentials grant.

:::note
Keep the client ID and client secret out of the source code, for example in a `Config.toml` file.
:::

## Step 3: Retrieve your account ID

1. Note the ID of the account the connector works with, from the Sakari dashboard or API settings. Every operation takes it as the `accountId` argument.

## Next steps

- [Action Reference](action-reference.md) - Available operations
