---
connector: true
connector_name: "interzoid.weatherzip"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/interzoid.weatherzip connector."
---

# Setup Guide

To use the Interzoid Weatherzip connector, you need an active Interzoid account with an API license key.

## Prerequisites

- An Interzoid account (free registration available at [interzoid.com](https://www.interzoid.com/register-api-account))

## Step 1: Create an Interzoid account

1. Navigate to the [Interzoid API account registration page](https://www.interzoid.com/register-api-account).
2. Complete the registration form with your name and email address. Interzoid will issue you an API license key upon successful registration.

## Step 2: Obtain your API license key

1. Log in to your Interzoid account.
2. Copy the API license key displayed on your account dashboard. This key is sent as the `license` query parameter with every request to the Interzoid Current Weather Zip Code API.

:::note
Each API call deducts one credit from your Interzoid license quota. The `Credits` field in every `WeatherResponse` shows your remaining balance so you can monitor usage.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations