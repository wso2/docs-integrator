---
connector: true
connector_name: "commercetools.customizedata"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/commercetools.customizedata connector."
---

# Setup Guide

To use the commercetools Customize Data connector, you need a commercetools Project and an API client with access to its product types, types, and custom objects.

## Prerequisites

- A commercetools account with an active Project. If you do not have one, sign up for a free trial at [commercetools.com](https://commercetools.com/free-trial).

## Create an API Client

1. Open the [Merchant Center](https://mc.commercetools.com/) and select your Project.

2. Go to **Settings** → **Developer settings** and select **Create new API client**.

3. Give the client a descriptive name and select the scopes for the resources you need:
   - `view_product_types` and `manage_product_types`: for product type operations
   - `view_types` and `manage_types`: for custom type operations
   - `view_key_value_documents` and `manage_key_value_documents`: for custom object operations

4. Click **Create API client** to generate the credentials.

## Note Down the Credentials

After the client is created, copy the following values immediately. The client secret is displayed only once.

- **Project key**
- **Client ID**
- **Client secret**
- **Auth URL** (for example, `https://auth.europe-west1.gcp.commercetools.com`)
- **API URL** (for example, `https://api.europe-west1.gcp.commercetools.com`)

:::note
The token URL is the auth URL with `/oauth/token` appended, for example `https://auth.europe-west1.gcp.commercetools.com/oauth/token`. Use this value as the `tokenUrl` when configuring the connector.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations