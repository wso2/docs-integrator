---
connector: true
connector_name: "zuora.revenue"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/zuora.revenue connector."
---

# Setup Guide

To use the Zuora Revenue connector, you need a Zuora Revenue tenant and an API user.

## Prerequisites

- A Zuora Revenue tenant with an API user that has an API role

## Step 1: Create an API user

Ask your Zuora Revenue administrator to create a user that has an API role, for example `API Role`, and note the username, password, role name and client name.

## Step 2: Note the service URL

Note the host of your Zuora Revenue tenant. The connector's service URL is `https://<host>/api/integration`.

## Step 3: Obtain an authentication token

Call the Authentication operation with the username and password as HTTP basic credentials. The connector sends the credentials as basic authentication and the response contains the token that the other operations take in their `token` header.

:::note
A token is valid for 30 minutes by default; call the operation again to get a new one.
:::

## Next steps

- [Action Reference](action-reference.md): Available operations
- [Example](example.md): Build an integration with the connector
