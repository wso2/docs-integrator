---
connector: true
connector_name: "reckon.one"
title: "Setup Guide"
description: "Setup guide for the ballerinax/reckon.one connector for WSO2 Integrator."
---

# Setup Guide

To use the Reckon One connector you need an OAuth 2.0 access token and a subscription key for a Reckon One book.

## Prerequisites

- A Reckon One account (sign up at [reckon.com](https://www.reckon.com))
- Access to the Reckon Developer Portal to register your application

## Create a Reckon One account

Sign in to your Reckon One account at [app.reckon.com](https://app.reckon.com), or create a new account if you do not have one.

## Register an application

Register your application with Reckon to receive a client ID and client secret for the Reckon One API v2.

You register applications through the Reckon Developer Portal. After registration, Reckon provides a client ID and client secret that you use in the OAuth 2.0 authorization flow.

## Authorize with OAuth 2.0

Use the OAuth 2.0 authorization code flow to obtain an access token and a refresh token.

1. Direct your users to the Reckon authorization endpoint at `https://identity.reckon.com/connect/authorize`, requesting the `read`, `write` and `offline_access` scopes. The `offline_access` scope causes Reckon to issue a refresh token alongside the access token.
2. After the user grants consent, exchange the returned authorization code for tokens at `https://identity.reckon.com/connect/token`.

Store the access token and refresh token securely. Pass the access token to the connector `auth` configuration. The refresh token lets the connector renew the access token automatically through the `OAuth2RefreshTokenGrantConfig`.

## Retrieve your subscription key

Reckon One API v2 requires a subscription key on every call.

1. Sign in to the Reckon Developer Portal.
2. Open your user profile.
3. Copy the **Primary key**.

Pass this key in the `Ocp-Apim-Subscription-Key` header on every operation call.

## Find your book ID

Each Reckon One book has a unique identifier. Use the connector's `listBooks` operation to retrieve the IDs of all books accessible to your user, then note the ID of the book you want to work with.

## Next steps

- [Actions](action-reference.md): Available operations
