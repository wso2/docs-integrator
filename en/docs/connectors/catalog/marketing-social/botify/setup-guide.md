---
connector: true
connector_name: "botify"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/botify connector."
---

# Setup Guide

This guide explains how to obtain the credentials needed to authenticate with the Botify API.

## Prerequisites

- An active [Botify](https://app.botify.com/) account with access to at least one project

## Step 1: Sign in to Botify

Sign in to your [Botify](https://app.botify.com/) account using your credentials.

## Step 2: Generate an API token

Open your account settings and navigate to the **API** section. Generate a new API token and copy it to a safe location.

:::note
Botify expects the `Authorization` header in the form `Token <your-token>`, not `Bearer <your-token>`. When you create the connector client, prefix the token value with `Token ` (including the trailing space) so that the header is sent correctly.
:::

## Step 3: Note your username and project slug

Keep your Botify username and, when working with a specific project, the project slug at hand. Both are required as path parameters for most connector operations.

## Next steps

- [Action Reference](action-reference.md) - Available operations