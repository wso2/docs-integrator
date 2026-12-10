---
connector: true
connector_name: "cloudmersive.security"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/cloudmersive.security connector."
---

# Setup Guide

To use the Cloudmersive Security connector, you need a Cloudmersive account and an API key.

## Prerequisites

- A [Cloudmersive](https://cloudmersive.com/) account

## Create a Cloudmersive account

If you do not already have an account, go to the [Cloudmersive sign-up page](https://account.cloudmersive.com/signup) and register.

## Obtain an API key

1. Log in to your Cloudmersive account dashboard.

2. Open the **API Keys** section of the dashboard.

3. Copy an existing API key or create a new one and copy it.

:::note
Keep your API key secure. Treat it like a password and do not commit it to source control. Use a `Config.toml` file or environment variable to supply it at runtime.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations