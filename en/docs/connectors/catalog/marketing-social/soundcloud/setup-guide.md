---
connector: true
connector_name: "soundcloud"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/soundcloud connector."
---

# Setup Guide

To use the SoundCloud connector, you need an access token for the SoundCloud API.

## Step 1: Register a SoundCloud application

1. Sign in to SoundCloud and register an application on the [SoundCloud for Developers](https://soundcloud.com/you/apps) page.
2. Copy the **Client ID** and **Client Secret** of the application.
3. Set the redirect URL of the application if you plan to use the authorization code flow.
4. Keep the credentials safe and supply them to the connector through your `Config.toml` file. The connector requests tokens from `https://secure.soundcloud.com/oauth/token` by default.

## Next steps

- [Action Reference](action-reference.md): Available operations
