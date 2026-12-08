---
connector: true
connector_name: "ebay.inventory"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/ebay.inventory connector."
---

# Setup Guide

Configure your eBay developer application and obtain an OAuth access token before using the eBay Inventory connector.

## Prerequisites

- An [eBay Developers Program](https://developer.ebay.com/) account
- An active eBay seller account to authorize during the OAuth flow

## Create an application keyset

Sign in to the [eBay Developers Program](https://developer.ebay.com/) portal and open the **Application Keys** page. Create a new application to receive a **Client ID** (App ID) and **Client Secret** (Cert ID) for your integration. Keep both values on hand. You will need them when configuring automatic token refresh.

## Configure the OAuth redirect URL and scopes

In the application settings, locate the **OAuth Redirect URL** (RuName) section and configure the redirect URI for your integration. Grant the application the following OAuth scope:

- `https://api.ebay.com/oauth/api_scope/sell.inventory`: full read/write access to inventory

For integrations that only need to read data, use `https://api.ebay.com/oauth/api_scope/sell.inventory.readonly` instead.

## Obtain a user access token

Complete the **Authorization Code Grant** flow with the seller's eBay account:

1. Direct the seller to the eBay authorization URL constructed with your Client ID and the scopes above.
2. After the seller grants consent, eBay redirects to your RuName with an authorization code.
3. Exchange the authorization code for a **user access token** and a **refresh token** using your Client ID and Client Secret.

Store the access token to use as a bearer token with the connector. If you also store the refresh token together with the Client ID and Client Secret, the connector can renew the access token automatically when it expires.

## Next steps

- [Action Reference](action-reference.md) - Available operations