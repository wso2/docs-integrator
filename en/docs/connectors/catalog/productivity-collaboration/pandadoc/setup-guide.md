---
connector: true
connector_name: "pandadoc"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/pandadoc connector."
---

# Setup Guide

To use the PandaDoc connector you need a PandaDoc account with API access.

## Prerequisites

- A PandaDoc account with API access

## Step 1: Create a PandaDoc account

If you do not have an account, sign up at [PandaDoc](https://app.pandadoc.com/a/#/signup).

## Step 2: Generate an API key

1. Sign in to PandaDoc and open the **Developer Dashboard** from the account menu.
2. Open the **API Keys** page and generate a key for the Production (or Sandbox) environment.
3. Copy the key. Requests authenticate with the header value `API-Key <your-key>`.

## Step 3: Register an OAuth 2.0 application (optional)

Skip this step if you use an API key.

1. In the **Developer Dashboard**, register an application and note its client ID and client secret.
2. Add your redirect URI to the application settings.
3. Send the user to `https://app.pandadoc.com/oauth2/authorize?client_id=<client-id>&redirect_uri=<redirect-uri>&scope=read%20write&response_type=code`.
4. Exchange the returned authorization code at `https://api.pandadoc.com/oauth2/access_token` to obtain an access token and a refresh token.

## Next steps

- [Action Reference](action-reference.md): Available operations
- [Example](example.md): Build an integration with the connector
