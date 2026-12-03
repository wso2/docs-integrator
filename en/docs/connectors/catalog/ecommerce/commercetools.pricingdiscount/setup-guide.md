---
connector: true
connector_name: "commercetools.pricingdiscount"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/commercetools.pricingdiscount connector."
---

# Setup Guide

To use the commercetools Pricing Discount connector, you need a commercetools Project and an API client with access to its discounts and tax categories.

## Prerequisites

- A commercetools account. If you do not have one, sign up for a [free trial](https://commercetools.com/free-trial).
- Access to a commercetools Project in the Merchant Center.

## Create an API client

1. Open the [Merchant Center](https://mc.commercetools.com/) and select your Project.

2. Go to **Settings** → **Developer settings** and select **Create new API client**.

3. Give the client a name and select the scopes that match the resources you will use:
   - `view_cart_discounts` and `manage_cart_discounts`
   - `view_discount_codes` and `manage_discount_codes`
   - `view_product_discounts` and `manage_product_discounts`
   - `view_tax_categories` and `manage_tax_categories`

## Note down the credentials

After the client is created, copy the following values. The client secret is shown only once.

- **Project key**
- **Client ID**
- **Client secret**
- **Auth URL** — for example, `https://auth.europe-west1.gcp.commercetools.com`
- **API URL** — for example, `https://api.europe-west1.gcp.commercetools.com`

:::note
The token URL is the Auth URL followed by `/oauth/token`. For example: `https://auth.europe-west1.gcp.commercetools.com/oauth/token`.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations