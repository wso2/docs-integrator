---
connector: true
connector_name: "onepassword"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/onepassword connector."
---

# Setup Guide

To use the 1Password connector, you need a 1Password account and a running 1Password Connect server.

## Prerequisites

- A [1Password](https://1password.com/) account
- Ability to deploy a Docker container or Kubernetes pod to host the Connect server

## Step 1: Create a Connect server

1. Sign in to your account on [1Password.com](https://1password.com/) and open **Developer** → **Infrastructure Secrets** → **Other** (the Connect server option).
2. Select **Create a Connect server**, name the server, and choose the vaults it may access.
3. Download the generated `1password-credentials.json` file and keep it safe.

## Step 2: Deploy the Connect server

Deploy the server with the credentials file as described in the [Connect server deployment guide](https://developer.1password.com/docs/connect/get-started/#step-2-deploy-1password-connect-server). By default, the server listens on port `8080` and serves the API under `/v1`.

:::note
The Connect server must be network-accessible from the integration. The base URL you will use for the connector is typically `http://<host>:8080/v1`.
:::

## Step 3: Create an access token

1. In the same Connect server settings, select **Create access token**.
2. Name the token, choose the vaults it can read or write, and copy the token value. It is shown only once.

You will use the Connect server's address and this token to configure the connector.

## Next steps

- [Action Reference](action-reference.md) - Available operations
