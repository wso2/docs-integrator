---
connector: true
connector_name: "flatapi"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/flatapi connector."
---

# Setup Guide

To use the Flat connector you need an access token for the Flat API.

## Step 1: Obtain a Flat access token

Sign in to [Flat](https://flat.io) and open the [developer settings](https://flat.io/developers/apps). Then choose one of the following methods.

- **Personal access token**:
  1. Create a new app, or open an existing one, and generate a personal access token from the same page. This is the quickest way to try the connector.
- **OAuth 2.0 authorization code flow**:
  1. Create a new app, or open an existing one, to obtain a client ID and client secret.
  2. Request only the scopes your integration needs, for example `scores.readonly` to read scores, `scores.social` to post comments, `edu.classes.readonly` to read classes or `edu.classes` to manage them.
  3. Complete the OAuth 2.0 authorization code flow against `https://flat.io/auth/oauth` and `https://api.flat.io/oauth/access_token` to obtain an access token and a refresh token.

Store the token in a `Config.toml` file next to your Ballerina program:

```toml
flatAccessToken = "<your-access-token>"
```

## Next steps

- [Action Reference](action-reference.md): Available operations
