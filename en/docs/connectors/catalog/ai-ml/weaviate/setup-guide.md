---
connector: true
connector_name: "weaviate"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/weaviate connector."
---

# Setup Guide

To use the Weaviate connector you need a running Weaviate instance and an API key that is permitted to access it.

## Prerequisites

- A Weaviate Cloud account, or a self-hosted Weaviate deployment (Docker, Kubernetes, or bare-metal)

## Get a Weaviate instance

1. Create a free sandbox cluster in [Weaviate Cloud](https://console.weaviate.cloud/), or run Weaviate yourself by following the [installation guide](https://docs.weaviate.io/deploy).

2. Note the REST endpoint of the instance. For a Weaviate Cloud cluster it follows the pattern `https://<cluster-id>.weaviate.cloud/v1`; for a local Docker deployment it is `http://localhost:8080/v1`.

## Get an API key

1. For a Weaviate Cloud cluster, open the cluster details page and copy an API key from the **API keys** section.

2. For a self-hosted instance, enable API key authentication as described in the [authentication guide](https://docs.weaviate.io/weaviate/configuration/authentication) and use one of the configured keys.

:::note
Keep the API key secure. It grants access to all data and administrative operations that the key's permissions allow.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations