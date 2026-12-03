---
connector: true
connector_name: "amadeus.flightoffersprice"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/amadeus.flightoffersprice connector."
---

# Setup Guide

To use the Amadeus Flight Offers Price connector you need an API key and an API secret issued through an Amadeus Enterprise agreement.

## Prerequisites

- An Amadeus Enterprise customer account
- Access to the [Amadeus for Developers](https://developers.amadeus.com/) portal

## Step 1: Obtain API credentials

The Amadeus Flight Offers Price API is available exclusively to Amadeus Enterprise customers. To obtain credentials:

1. Contact Amadeus to establish an Enterprise agreement and gain access to the Flight Offers Price API through the [Amadeus for Developers](https://developers.amadeus.com/) portal.

2. Once access is granted, retrieve the **API key** and **API secret** issued for your registered application, along with the API base URL and the OAuth 2.0 token URL for your environment.

:::note
Amadeus decommissioned its Self-Service APIs portal on 17 July 2026 and disabled all API keys issued through it, including keys for the default test environment (`https://test.api.amadeus.com`). New credentials are available only to Amadeus Enterprise customers through the Amadeus for Developers portal.
:::

## Step 2: Configure the connector

The connector uses the API key as the OAuth 2.0 **client ID** and the API secret as the **client secret** under the client credentials grant. When initializing the client:

1. Pass your environment's API base URL as the `serviceUrl` parameter.
2. Pass your environment's token URL as `auth.tokenUrl` inside the `ConnectionConfig`.

The connector fetches and refreshes access tokens automatically, so no manual token management is required.

## Next steps

- [Action Reference](action-reference.md) - Available operations