---
connector: true
connector_name: "ebay.logistics"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/ebay.logistics connector."
---

# Setup Guide

To use the eBay Logistics connector, you need an eBay developer account with access to the Logistics API and a user access token with the required OAuth scope.

## Prerequisites

- An [eBay developer account](https://developer.ebay.com/) approved for the Logistics API
- An eBay seller account with a payment method configured (required to create shipments)

## Create an eBay developer account

1. Sign up at the [eBay Developers Program](https://developer.ebay.com/) and sign in.
2. Request access to the Logistics API, this is a limited-release API and access must be approved by eBay before use.

## Create an application keyset

1. Open the **Application Keysets** page in your eBay developer account.
2. Create a keyset for the **Production** environment.
3. Note the **App ID (Client ID)** and **Cert ID (Client Secret)**, you will need these to exchange authorization codes for access tokens.
4. Configure an OAuth redirect URL (RuName) for the keyset to support the authorization code flow.

## Obtain an access token

1. Direct the seller to the eBay consent page at `https://auth.ebay.com/oauth2/authorize`, passing the `https://api.ebay.com/oauth/api_scope/sell.logistics` scope to request authorization.
2. After the seller grants consent, exchange the returned authorization code for a user access token and a refresh token by calling `https://api.ebay.com/identity/v1/oauth2/token` with the client ID and client secret.
3. Use the access token to authenticate API calls, or store the refresh token alongside the client ID and client secret so that the connector can automatically renew the access token when it expires.

:::note
The Logistics API scope (`https://api.ebay.com/oauth/api_scope/sell.logistics`) must be explicitly requested during the OAuth authorization flow. Without it, the access token will not permit logistics operations.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations