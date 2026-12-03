---
connector: true
connector_name: "amadeus.flightofferssearch"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/amadeus.flightofferssearch connector."
---

# Setup Guide

To use the Amadeus Flight Offers Search connector you need an API key and API secret from an Amadeus Enterprise agreement.

## Prerequisites

- An active Amadeus Enterprise customer agreement

## Step 1: Obtain Amadeus Enterprise API access

The Amadeus Flight Offers Search API is available exclusively to Amadeus Enterprise customers.

1. Contact Amadeus to establish an Enterprise agreement and gain access to the Flight Offers Search API through the [Amadeus for Developers](https://developers.amadeus.com/) portal.

2. Once access is granted, retrieve the **API key** and **API secret** issued for your application from the portal.

3. Note the **API base URL** and **token URL** for your environment, as these differ between environments and must be supplied when initialising the connector.

:::note
Amadeus decommissioned its Self-Service APIs portal on 17 July 2026 and disabled all API keys issued through it, including those for the `https://test.api.amadeus.com` test environment. New credentials are available only to Amadeus Enterprise customers.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations