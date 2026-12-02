---
connector: true
connector_name: "recurly"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/recurly connector."
---

# Setup Guide

To use the Recurly connector, you need a Recurly site and a private API key.

## Prerequisites

- A [Recurly](https://recurly.com/) account with at least one site configured

## Sign in to Recurly

1. Sign in to your [Recurly](https://app.recurly.com/login) account. If you do not have an account, sign up for one.

2. Select the site you want to connect to.

## Create an API key

1. Open the [API Credentials](https://app.recurly.com/go/developer/api_keys) page of your site.

2. Create a new private API key and copy its value. This key is used as the `username` when configuring the connector.

:::note
Recurly uses HTTP Basic Auth for API authentication. Pass the private API key as the username with a single space as the password (the HTTP client does not accept an empty password).
:::

## Choose the API region

Recurly hosts sites in two regions:

- **US (default):** `https://v3.recurly.com`
- **EU:** `https://v3.eu.recurly.com`

If your site is hosted in the EU region, pass `https://v3.eu.recurly.com` as the `serviceUrl` when creating the client. US-hosted sites use the default URL and no extra configuration is required.

## Next steps

- [Action Reference](action-reference.md) - Available operations