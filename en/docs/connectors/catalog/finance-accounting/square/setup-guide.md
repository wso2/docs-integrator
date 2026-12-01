---
connector: true
connector_name: "square"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/square connector."
---

# Setup Guide

To use the Square connector, you need a Square account and an application registered in the Square Developer Console. If you do not have an account, you can sign up [here](https://squareup.com/signup).

## Prerequisites

- A Square account and an application registered in the Square Developer Console.

## Step 1: Create an application

1. Sign in to the [Square Developer Console](https://developer.squareup.com/apps).
2. Click the **+** button to create a new application and give it a name.

## Step 2: Get your credentials

1. Open the application and choose **Sandbox** or **Production** at the top of the page.
2. Open the **Credentials** page and copy the **Access token** for that environment. Use the Sandbox token while you develop.
3. Open the **Locations** page and note the ID of the location you will work with.

## Step 3: Use OAuth 2.0 (optional)

To act on behalf of other Square sellers, enable OAuth for your application.

1. Copy the **Application ID** and **Application secret** from the **OAuth** page of your application.
2. Direct the seller to `https://connect.squareup.com/oauth2/authorize` to grant the scopes your integration needs.
3. Exchange the returned authorization code at `https://connect.squareup.com/oauth2/token` for an access token and a refresh token.
4. Configure the connector with the refresh-token grant using the refresh token.

## Next steps

- [Action Reference](action-reference.md): Available operations
- [Example](example.md): Build an integration with the connector
