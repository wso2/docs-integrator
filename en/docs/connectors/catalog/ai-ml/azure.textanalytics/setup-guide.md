---
connector: true
connector_name: "azure.textanalytics"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/azure.textanalytics connector."
---

# Setup Guide

To use the Azure Text Analytics connector, you need an Azure Cognitive Services Language resource with a valid subscription key and endpoint.

## Prerequisites

- An active [Microsoft Azure account](https://portal.azure.com)

## Create a Language Resource

1. Sign in to the [Azure portal](https://portal.azure.com).

2. Search for **Language** in the Azure Marketplace and create a new Language (Text Analytics) resource.

3. Fill in the required fields (subscription, resource group, region, pricing tier) and complete the resource creation.

## Retrieve the Subscription Key and Endpoint

1. Open the Language resource you created.

2. In the left-hand menu, select **Keys and Endpoint**.

3. Copy one of the subscription keys (Key 1 or Key 2) and the displayed endpoint URL.

:::note
The connector sends the subscription key in the `Ocp-Apim-Subscription-Key` request header. The service URL should include the API version path, for example: `https://<your-region>.api.cognitive.microsoft.com/text/analytics/v3.1`.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations