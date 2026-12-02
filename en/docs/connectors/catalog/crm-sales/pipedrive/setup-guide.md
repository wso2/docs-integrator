---
connector: true
connector_name: "pipedrive"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/pipedrive connector."
---

# Setup Guide

To use the Pipedrive connector, you need a Pipedrive account and an API token.

## Prerequisites

- A Pipedrive account and a personal API token.

## Step 1: Create a Pipedrive account

1. If you do not have a Pipedrive account, sign up at [pipedrive.com](https://www.pipedrive.com/).

## Step 2: Copy your API token

1. Log in to your Pipedrive account and open your personal preferences from the account menu in the top right corner.
2. Open the **API** tab and copy your personal API token.

:::note
Applications that act on behalf of other Pipedrive users can authenticate with OAuth 2.0 instead. Register an app in the [Pipedrive Developer Hub](https://developers.pipedrive.com/) and use the refresh token grant configuration of the connector.
:::

## Next steps

- [Action Reference](action-reference.md): Available operations
- [Example](example.md): Build an integration with the connector
