---
connector: true
connector_name: "cloudmersive.validate"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/cloudmersive.validate connector."
---

# Setup Guide

To use the Cloudmersive Validate connector you need a Cloudmersive API key, which you can obtain by registering at the Cloudmersive portal.

## Prerequisites

- A Cloudmersive account (free tier available)

## Create a Cloudmersive Account

Go to [https://account.cloudmersive.com/](https://account.cloudmersive.com/) and sign up for a new account, or log in if you already have one.

## Obtain an API Key

1. After logging in, navigate to the **API Keys** page of your account dashboard.
2. Create a new API key, or copy an existing one from the list.

:::note
Keep your API key out of source control. Store it in a `Config.toml` file and read it using a Ballerina `configurable` variable rather than hard-coding it in your program.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations