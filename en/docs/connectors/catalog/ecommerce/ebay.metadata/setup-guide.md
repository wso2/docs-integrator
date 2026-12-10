---
connector: true
connector_name: "ebay.metadata"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/ebay.metadata connector."
---

# Setup Guide

Configure your eBay developer account and generate the OAuth credentials needed to authenticate the eBay Metadata connector.

## Prerequisites

- An [eBay developer account](https://developer.ebay.com/signin) (free registration)

## Step 1: Create an application keyset

1. Sign in to the [eBay Developer Program](https://developer.ebay.com/my/keys) and open **Application Keys**.

2. Click **Create a Keyset** and select the **Production** environment.

3. Note down the **App ID (Client ID)** and **Cert ID (Client Secret)**, the credentials used to obtain OAuth tokens.

## Step 2: Identify the required OAuth scope

The Metadata API uses the OAuth 2.0 client credentials grant, which issues an application-level token without requiring a user to log in.

The required OAuth scope for all Metadata API operations is:

```
https://api.ebay.com/oauth/api_scope
```

Provide this scope when configuring the connector alongside your Client ID and Client Secret. The connector exchanges these credentials for a bearer token at `https://api.ebay.com/identity/v1/oauth2/token` and automatically renews it when it expires.

:::note
Sales tax jurisdiction data is available only for the US (`US`) and Canada (`CA`) country codes. Ensure your application uses a supported marketplace ID when calling marketplace-scoped endpoints.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations