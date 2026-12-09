---
connector: true
connector_name: "apideck.accounting"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/apideck.accounting connector."
---

# Setup Guide

To use the Apideck Accounting connector you need an Apideck account, a Unify application and a consumer that has activated an accounting integration.

## Prerequisites

- An [Apideck](https://www.apideck.com/) account
- Access to the [Apideck dashboard](https://app.apideck.com/)

## Step 1: Sign up or log in

1. Sign up or log in at the [Apideck dashboard](https://app.apideck.com/).

## Step 2: Create a Unify application

1. Create a Unify application, or open an existing one. Each application represents a product that your end users connect their accounting systems to.

## Step 3: Get your API key and application ID

1. Open the [API keys page](https://app.apideck.com/unify/api-keys) of your application.
2. Copy your secret API key.
3. Copy your application ID.

:::note
Keep the secret API key out of client-side code and version control.
:::

## Step 4: Set up a consumer

1. Choose a consumer ID for the user or account whose accounting data you want to reach.
2. In Apideck Vault, activate an accounting integration (for example, QuickBooks, Xero, or Sage) for that consumer.

## Next steps

- [Action Reference](action-reference.md) - Available operations
