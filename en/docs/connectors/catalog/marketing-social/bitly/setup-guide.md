---
connector: true
connector_name: "bitly"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/bitly connector."
---

# Setup Guide

To use the Bitly connector you need a Bitly account and a personal access token.

## Prerequisites

- A Bitly account (free or paid tier at [bitly.com](https://bitly.com/))

## Create or Log In to Your Bitly Account

Sign up for a new account or log in to your existing account at [bitly.com](https://bitly.com/).

## Generate a Personal Access Token

1. Open your account settings.
2. Navigate to the **API** page under the developer settings section.
3. Enter your account password when prompted.
4. Click **Generate Token** to create a generic access token.
5. Copy the token immediately — it is only shown once.

:::note
Keep the access token out of client-side code and version control. Store it in a secrets manager or environment-specific configuration file.
:::

## Obtain Your Group GUID

Most write operations require a group GUID that identifies which workspace to place links in.

You can read your group GUID from the `getGroups` API operation after the connector is configured, or find it on the group settings page in your Bitly account.

## Next steps

- [Action Reference](action-reference.md) - Available operations