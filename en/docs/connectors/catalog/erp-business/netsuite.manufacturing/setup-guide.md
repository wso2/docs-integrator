---
connector: true
connector_name: "netsuite.manufacturing"
title: "Setup Guide"
description: "How to set up and configure the Oracle NetSuite Manufacturing connector."
---

# Setup Guide

The Oracle NetSuite Manufacturing connector uses the same NetSuite account, role, integration record and credentials as the Oracle NetSuite connector.

## Prerequisites

- An Oracle NetSuite account. A sandbox account is recommended for development.
- A user with the **Administrator** role, or a role that can enable features and create roles and integration records.

## Set up REST web services and the credentials

Follow the [setup guide of the Oracle NetSuite connector](../netsuite/setup-guide.md) to:

1. Enable **REST Web Services** and the authentication feature that you use.
2. Create a role for the integration.
3. Create an integration record.
4. Get the credentials: a certificate mapping for OAuth 2.0 client credentials, or an access token for token-based authentication.

## Give the role access to the Manufacturing records

In step 2, add a permission to the role for each record type that your integration uses, on the **Transactions** or **Lists** subtab of **Permissions**. Set the level to **View** to read records, and to **Create**, **Edit** or **Full** to write them.

NetSuite answers a request for a record type that the role has no permission for with an error.

## Enable the features of the records

NetSuite offers a record type only when its feature is enabled in the account. Go to **Setup** > **Company** > **Enable Features** and enable the features of the records that your integration uses, for example **Project Management** for projects, **Marketing Automation** for campaigns and **Bin Management** for bins.

NetSuite answers a request for a record type whose feature is off with an error.

## Note your connection details

Record the following information. You will need it to configure the client:

- **Account ID**: At **Setup** > **Company** > **Company Information**, for example `1234567`, or `1234567_SB1` for a sandbox.
- For OAuth 2.0 client credentials: the **client ID** of the integration record, the **certificate ID** of the mapping, and the private key file.
- For token-based authentication: the **consumer key** and **consumer secret** of the integration record, and the **token ID** and **token secret** of the access token.
