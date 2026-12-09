---
connector: true
connector_name: "pandadoc"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/pandadoc connector."
---

# Setup Guide

To use the PandaDoc connector you need a PandaDoc account with API access and either an API key or OAuth 2.0 credentials.

## Prerequisites

- A PandaDoc account (sign up at [app.pandadoc.com](https://app.pandadoc.com/a/#/signup) if you do not have one)
- Access to the PandaDoc **Developer Dashboard** from your account menu

## Option 1: API Key

1. Sign in to PandaDoc and open the **Developer Dashboard** from the account menu.
2. Navigate to the **API Keys** page.
3. Generate a new key for the **Production** or **Sandbox** environment.
4. Copy the generated key. You need it when initializing the connector. Requests authenticate using the header value `API-Key <your-key>`.

:::note
The API key grants access scoped to the workspace of the account that generated it. Keep the key secure and rotate it from the Developer Dashboard if it is ever exposed.
:::

## Option 2: OAuth 2.0

1. In the **Developer Dashboard**, select **Applications** and register a new application.
2. Note the **Client ID** and **Client Secret** assigned to the application.
3. Add your application's **Redirect URI** to the application settings.
4. Direct users to the authorization endpoint to obtain an authorization code:

   ```
   https://app.pandadoc.com/oauth2/authorize?client_id=<client-id>&redirect_uri=<redirect-uri>&scope=read%20write&response_type=code
   ```

5. Exchange the returned authorization code at `https://api.pandadoc.com/oauth2/access_token` to receive an **access token** and a **refresh token**.

:::note
Use the scope `read write` to allow both viewing and creating/sending documents. The `read+write` form is deprecated.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations