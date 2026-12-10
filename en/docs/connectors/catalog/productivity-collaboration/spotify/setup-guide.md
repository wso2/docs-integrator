---
connector: true
connector_name: "spotify"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/spotify connector."
---

# Setup Guide

To use the Spotify connector, you need a Spotify account and an app registered in the Spotify Developer Dashboard.

## Prerequisites

- A Spotify account (free or premium)
- Access to the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard)

## Step 1: Create a Spotify app

1. Sign in to the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) and select **Create app**.
2. Enter an app name and description, add a redirect URI such as `http://127.0.0.1:8080/callback`, select the **Web API** option, accept the terms of service, and save the app.
3. Open the app's **Settings** page and note the **Client ID** and **Client secret** — you will need both to configure the connector.

## Step 2: Obtain a refresh token

1. Open the authorization URL in a browser, replacing the placeholders with your app's client ID, redirect URI, and the scopes your integration requires (for example, `user-read-private playlist-modify-private user-top-read user-library-read`).

   ```
   https://accounts.spotify.com/authorize?client_id=<client-id>&response_type=code&redirect_uri=<redirect-uri>&scope=<space-separated-scopes>
   ```

2. Approve the authorization request. Spotify redirects to your redirect URI with a `code` query parameter in the URL.
3. Exchange the authorization code for tokens by sending a POST request to the Spotify token endpoint.

   ```bash
   curl -X POST "https://accounts.spotify.com/api/token" \
     -H "Authorization: Basic <base64 of client-id:client-secret>" \
     -H "Content-Type: application/x-www-form-urlencoded" \
     -d "grant_type=authorization_code&code=<code>&redirect_uri=<redirect-uri>"
   ```

4. Copy the `refresh_token` from the response. The connector uses it to obtain new access tokens automatically.

:::note
Refresh tokens for apps created in the Spotify Developer Dashboard expire six months after the user authorizes the app. Once the refresh token expires, token requests fail with an `invalid_grant` error, and the user must repeat the authorization flow to obtain a new refresh token.
:::

:::note
Endpoints that read or modify user data require a token granted by that user through the authorization flow above. Alternatively, a short-lived access token can be passed directly with the `token` field of the connector's bearer-token configuration.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations