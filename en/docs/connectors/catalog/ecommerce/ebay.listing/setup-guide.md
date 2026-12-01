---
connector: true
connector_name: "ebay.listing"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/ebay.listing connector."
---

# Setup Guide

To use the connector you need an eBay developer account with access approved for the Listing API.

## Prerequisites

- An eBay developer account with access approved for the Listing API

## Step 1: Sign up for the eBay Developers Program

1. Open the [eBay Developers Program](https://developer.ebay.com/).
2. Sign up for an account, or log in if you already have one.

## Step 2: Create an application keyset

1. Create an application keyset for your eBay developer account.
2. Request access to the Listing API from your eBay business contact, since it is available only to approved developers.

## Step 3: Configure the OAuth redirect and scope

1. Under your application's user tokens, configure the OAuth redirect (RuName).
2. Grant the `https://api.ebay.com/oauth/api_scope/sell.item.draft` scope.

## Step 4: Obtain the credentials

1. Complete the authorization code flow for the seller account.
2. Note the client ID, client secret and refresh token. The token endpoint is `https://api.ebay.com/identity/v1/oauth2/token`.

:::note
Keep the client secret and refresh token out of client-side code and version control.
:::

## Next steps

- [Action Reference](action-reference.md): Available operations
- [Example](example.md): Build an integration with the connector
