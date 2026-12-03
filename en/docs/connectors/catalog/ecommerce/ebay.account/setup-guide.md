---
connector: true
connector_name: "ebay.account"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/ebay.account connector."
---

# Setup Guide

This guide walks you through creating an eBay developer application and obtaining the OAuth credentials required to use the eBay Account connector.

## Prerequisites

- An [eBay developer account](https://developer.ebay.com/signin) (free registration)
- An eBay seller account for which you want to manage account settings

## Create an application keyset

1. Sign in to the [eBay Developer Program](https://developer.ebay.com/my/keys) and open **Application Keys**.

2. Create a new keyset for the **Production** environment.

3. Note down the **App ID (Client ID)** and **Cert ID (Client Secret)** — these are used as your OAuth client credentials.

## Configure the OAuth settings

1. In the keyset's **User Tokens** section, create an **eBay Redirect URL (RuName)** for your application and set its accept and decline URLs.

2. Ensure the application is granted the following OAuth scopes:
   - `https://api.ebay.com/oauth/api_scope/sell.account`
   - `https://api.ebay.com/oauth/api_scope/sell.account.readonly`

## Get the user authorization

1. Open the **Get a User Token Here** link for your keyset and sign in as the seller whose account you want to manage. The consent flow redirects to your accept URL with an authorization code.

2. Exchange the authorization code for OAuth tokens:

```bash
curl -X POST https://api.ebay.com/identity/v1/oauth2/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -H "Authorization: Basic $(echo -n 'CLIENT_ID:CLIENT_SECRET' | base64)" \
  -d "grant_type=authorization_code&code=AUTHORIZATION_CODE&redirect_uri=YOUR_RUNAME"
```

Replace:
- `CLIENT_ID` with your App ID
- `CLIENT_SECRET` with your Cert ID
- `AUTHORIZATION_CODE` with the URL-decoded code received on the redirect
- `YOUR_RUNAME` with your eBay Redirect URL name

3. The response contains an `access_token` and a `refresh_token`. Save the **refresh token** — this is what you configure in the connector so it can renew the access token automatically.

:::note
The refresh token is long-lived (typically 18 months). The connector uses it to obtain short-lived access tokens automatically, so you do not need to manage access token renewal manually.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations