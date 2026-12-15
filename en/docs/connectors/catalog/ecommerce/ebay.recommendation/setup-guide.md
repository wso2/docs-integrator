---
connector: true
connector_name: "ebay.recommendation"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/ebay.recommendation connector."
---

# Setup Guide

To use the Ebay Recommendation connector, you need an eBay developer account and an OAuth access to the seller's inventory scope.

## Step 1: Create an eBay developer application and obtain OAuth credentials

1. Create an eBay developer account and a keyset (application) in the [eBay Developer Program](https://developer.ebay.com/).
2. Obtain a user access token or refresh token through the OAuth 2.0 authorization code grant, with the `https://api.ebay.com/oauth/api_scope/sell.inventory` scope.
3. Note the client ID, client secret and refresh token, or the access token, to use when initializing the client.

## Next steps

- [Action Reference](action-reference.md): Available operations
