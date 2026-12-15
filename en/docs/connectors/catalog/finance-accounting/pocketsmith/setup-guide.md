---
connector: true
connector_name: "pocketsmith"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/pocketsmith connector."
---

# Setup Guide

To use the connector you need a PocketSmith account and either a developer key or an OAuth 2.0 access token.

## Step 1: Obtain PocketSmith credentials

Choose one of the following authentication methods.

- **Developer key**:
  1. Sign in to [PocketSmith](https://my.pocketsmith.com/).
  2. Open **Settings** and go to **Security & Integrations**, then select **Manage developer keys**.
  3. Choose **Create developer key**, give the key a name and copy the generated value. It is shown only once.
- **OAuth 2.0**:
  1. Register an application in the PocketSmith developer area to obtain a client ID and client secret.
  2. Complete the OAuth 2.0 authorization code flow against the PocketSmith authorization and token endpoints to obtain a refresh token.
  3. Keep the client ID, client secret and refresh token for the connector configuration.

## Next steps

- [Action Reference](action-reference.md): Available operations
