---
connector: true
connector_name: "graphhopper.directions"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/graphhopper.directions connector."
---

# Setup Guide

To use the GraphHopper Directions connector, you need a GraphHopper account and an API key.

## Prerequisites

- A GraphHopper account (free tier available)

## Step 1: Create a GraphHopper account

[Sign up for GraphHopper](https://graphhopper.com/dashboard/signup) or log in to your existing account.

## Step 2: Obtain an API key

1. Open the [GraphHopper dashboard](https://graphhopper.com/dashboard/).
2. Follow the [API key guide](https://support.graphhopper.com/a/solutions/articles/44001976027) to generate a new API key.
3. Copy the generated key and store it securely; it is sent as the `key` query parameter in every request.

:::note
Keep your API key confidential. If it is compromised, regenerate it from the GraphHopper dashboard immediately.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations