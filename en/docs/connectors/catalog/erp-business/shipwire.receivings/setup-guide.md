---
connector: true
connector_name: "shipwire.receivings"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/shipwire.receivings connector."
---

# Setup Guide

To use the Shipwire Receivings connector you need a Shipwire account with API access and appropriate permissions.

## Prerequisites

- A Shipwire account (create one at [shipwire.com](https://www.shipwire.com/))

## Sign in or create a Shipwire account

If you do not already have a Shipwire account, go to [shipwire.com](https://www.shipwire.com/) and sign up. If you already have an account, sign in with your existing credentials.

## Verify receiving permissions

Ensure the user account you will authenticate with has permission to manage receivings (advance ship notices). You may need to contact your Shipwire account administrator to confirm or grant the required access level.

## Obtain your credentials

The connector authenticates using HTTP basic authentication. Note the **username** (email address) and **password** of the Shipwire user account that has receiving permissions. These credentials are used directly when initialising the connector.

:::note
Keep your Shipwire credentials secure. Avoid committing them to source control; use Ballerina configurable variables or environment-based configuration to inject them at runtime.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations
