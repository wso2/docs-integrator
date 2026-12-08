---
connector: true
connector_name: "ebay.listing"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/ebay.listing connector."
---

# Setup Guide

To use the eBay Listing connector you need an eBay developer account that has been approved for access to the Listing API.

## Prerequisites

- An [eBay Developers Program](https://developer.ebay.com/) account
- Approval from your eBay business contact to access the Listing API (this is a limited-release API)

## Create an application keyset

Sign up or log in at the [eBay Developers Program](https://developer.ebay.com/), then create a new application keyset from your developer dashboard. Once your keyset is created, contact your eBay business representative to request access to the Listing API for that application.

## Configure OAuth and obtain credentials

Under your application's user tokens section, configure a redirect URL name (RuName) for the OAuth authorization code flow and grant the `https://api.ebay.com/oauth/api_scope/sell.item.draft` scope.

Complete the OAuth authorization code flow for the seller account you want to act on behalf of. The token endpoint is:

```
https://api.ebay.com/identity/v1/oauth2/token
```

After completing the flow, record the following values:

- **Client ID**: the application's client identifier
- **Client Secret**: the application's client secret
- **Refresh Token**: the long-lived token obtained for the seller's account

:::note
Keep the client secret and refresh token out of client-side code and version control. Store them as environment variables or in a secrets manager.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations