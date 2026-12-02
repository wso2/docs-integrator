---
connector: true
connector_name: "xero.projects"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/xero.projects connector."
---

# Setup Guide

To use the Xero Projects connector, you need a Xero app that can call the Projects API for your organisation.

## Prerequisites

- A Xero account with access to at least one organisation, and a Xero app that can call the Projects API.

## Step 1: Create a Xero app

1. Sign in to the [Xero developer portal](https://developer.xero.com/app/manage) and select **New app**.

2. Enter an app name and company or application URL, choose the **Web app** integration type, and add a redirect URI for your application.

## Step 2: Copy the client credentials

1. Open the **Configuration** page of the app and copy the **Client id**.

2. Generate a **Client secret** and copy it.

## Step 3: Obtain the access and refresh tokens

1. Run the OAuth 2.0 authorization code flow against `https://login.xero.com/identity/connect/authorize` requesting the `projects`, `projects.read` and `offline_access` scopes.

2. Exchange the returned code at `https://identity.xero.com/connect/token` for an access token and a refresh token.

## Step 4: Find the tenant ID

1. Call `GET https://api.xero.com/connections` with the access token.

2. Copy the `tenantId` of the organisation you want to work with. Every operation of the connector takes it as the `xeroTenantId` header.

## Next steps

- [Action Reference](action-reference.md): Available operations
- [Example](example.md): Build an integration with the connector
