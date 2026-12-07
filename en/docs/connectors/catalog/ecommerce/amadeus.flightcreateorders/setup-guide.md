---
connector: true
connector_name: "amadeus.flightcreateorders"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/amadeus.flightcreateorders connector."
---

# Setup Guide

To use the Amadeus Flight Create Orders connector you need API credentials issued through the Amadeus Enterprise program.

## Prerequisites

- An Amadeus Enterprise account with access to the Flight Create Orders API

:::note
The Amadeus Self-Service portal was decommissioned on 17 July 2026. New registrations and app creation there are no longer available, and Self-Service API keys have been disabled. Credentials can only be obtained through the Amadeus Enterprise program.
:::

## Step 1: Request Enterprise API access

1. Contact your Amadeus account manager to request access to the Flight Create Orders API through Amadeus Enterprise. Your account manager provisions an application and issues credentials for it.

## Step 2: Obtain your API Key and API Secret

1. Obtain the **API Key** and **API Secret** assigned to your Amadeus Enterprise application. These credentials are the client ID and client secret used to request OAuth 2.0 access tokens.
2. Use them as the `clientId` and `clientSecret` when initializing the connector:
   - Production token URL: `https://api.amadeus.com/v1/security/oauth2/token`
   - Test token URL: `https://test.api.amadeus.com/v1/security/oauth2/token`

## Next steps

- [Action Reference](action-reference.md) - Available operations