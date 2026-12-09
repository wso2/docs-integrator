---
connector: true
connector_name: "clever.data"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/clever.data connector."
---

# Setup Guide

To use the Clever Data connector you need a bearer access token issued by Clever for a registered application.

## Prerequisites

- A Clever account with access to the [Clever Dashboard](https://schools.clever.com)
- An application registered with Clever (or permission to register one)

## Step 1: Register or open your application

Sign in to the [Clever Dashboard](https://schools.clever.com) and open the application you have registered with Clever. If you do not have one yet, register a new application from the dashboard.

## Step 2: Copy the client credentials

From the application settings page, copy the **client ID** and **client secret**. You will need these to request an access token.

## Step 3: Obtain an access token

Obtain a district-app access token using one of the following methods:

- Send the client ID and client secret as HTTP Basic credentials in a POST request to the Clever token endpoint at `https://clever.com/oauth/tokens`.
- Alternatively, copy a district token directly from the Clever dashboard.

:::note
Keep the token safe. Treat it like a password; do not commit it to source control. Supply it to the connector through a `Config.toml` file or an environment variable at runtime.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations