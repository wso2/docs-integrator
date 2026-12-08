---
connector: true
connector_name: "commercetools.auditlog"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/commercetools.auditlog connector."
---

# Setup Guide

To use the commercetools Audit Log connector you need a commercetools Project and an API client that has permission to read its change history.

## Prerequisites

- A [commercetools account](https://commercetools.com/free-trial) with an existing Project
- Access to the [Merchant Center](https://mc.commercetools.com/) for your Project

## Create an API client

1. Open the [Merchant Center](https://mc.commercetools.com/) and select your Project.

2. Go to **Settings** → **Developer settings** and select **Create new API client**.

3. Give the client a name and select the scope **View audit log** (`view_audit_log`).

:::note
To read the change history of a specific resource type, also grant the corresponding view scope. For example, add `view_products` to include product changes.
:::

## Note down the credentials

After the API client is created, copy the following values immediately — the client secret is shown only once.

| Credential | Example |
|------------|---------|
| Project key | `my-project` |
| Client ID | `abc123...` |
| Client secret | `XyZ...` |
| Auth URL | `https://auth.us-central1.gcp.commercetools.com` |
| Change History API URL | `https://history.us-central1.gcp.commercetools.com` |

:::note
The token URL used for OAuth 2.0 is the Auth URL with `/oauth/token` appended, for example `https://auth.us-central1.gcp.commercetools.com/oauth/token`.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations