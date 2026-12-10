---
connector: true
connector_name: "storecove"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/storecove connector."
---

# Setup Guide

To use the Storecove connector, you need a Storecove account and an API key.

## Prerequisites

- A Storecove account (request access from Storecove if you do not have one)

## Step 1: Sign in to your Storecove account

1. Go to [app.storecove.com](https://app.storecove.com).
2. Sign in, or contact Storecove to request access if you do not yet have an account.

## Step 2: Create an API key

1. Open the API settings of your account.
2. Create a new API key.
3. Copy the key and store it securely. The connector sends it as a bearer token in the `Authorization` header of every request (`Authorization: Bearer <API_KEY>`).

:::note
The API key grants full access to your Storecove account. Treat it as a secret and avoid committing it to source control.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations