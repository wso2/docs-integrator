---
connector: true
connector_name: "apple.appstore"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/apple.appstore connector."
---

# Setup Guide

Configure your Apple Developer account and generate the credentials required to authenticate with the App Store Connect API.

## Prerequisites

- An Apple Developer account with access to App Store Connect
- Account Holder or Admin role in your App Store Connect team

## Enable App Store Connect API access

Sign in to [App Store Connect](https://appstoreconnect.apple.com/) and open **Users and Access**, then select the **Integrations** tab.

Under **App Store Connect API**, if API access has not yet been enabled for your team, the Account Holder must first request access from Apple. Once access is granted, you can proceed to generate a key.

## Generate an API key

On the **App Store Connect API** page, click the **+** button to generate a new team API key. Choose the access level (role) that your integration needs, then click **Generate**.

Download the private key file (`.p8`). This file can only be downloaded once, so store it securely because it cannot be retrieved again after you leave the page.

:::note
Make a note of the **Issuer ID** shown at the top of the **App Store Connect API** page and the **Key ID** listed next to your new key. Both are required when constructing the JWT.
:::

## Create a JSON Web Token (JWT)

The connector authenticates using a bearer JWT that you sign with the downloaded private key. Construct the token as follows:

- **Algorithm:** `ES256`
- **Header:** set `kid` to the **Key ID**
- **Payload claims:**
  - `iss`: your **Issuer ID**
  - `aud`: the string `appstoreconnect-v1`
  - `iat`: issue time as a Unix timestamp (seconds)
  - `exp`: expiry time, at most 20 minutes after `iat`, as a Unix timestamp (seconds)

Sign the token with the `.p8` private key and use the resulting JWT as the `token` value when initializing the connector.

:::note
App Store Connect API tokens expire after at most 20 minutes. Generate a fresh token before each session or implement token-refresh logic in your integration.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations