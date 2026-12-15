---
connector: true
connector_name: "huggingface.tgi"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/huggingface.tgi connector."
---

# Setup Guide

Configure a running Hugging Face Text Generation Inference (TGI) server and obtain the connection details before using this connector.

## Prerequisites

- [Docker](https://www.docker.com/get-started) installed on the host machine
- A [Hugging Face access token](https://huggingface.co/settings/tokens) if you plan to serve a gated model or use a Hugging Face Inference Endpoint that requires authentication

## Start a TGI server

Launch the TGI container with the model you want to serve. Replace `<your-hugging-face-token>` with your Hugging Face access token and `<model-id>` with the model identifier (for example, `meta-llama/Llama-3.1-8B-Instruct`):

```bash
docker run --gpus all --shm-size 1g -p 8080:80 -v $PWD/data:/data \
  -e HF_TOKEN=<your-hugging-face-token> \
  ghcr.io/huggingface/text-generation-inference:latest \
  --model-id <model-id>
```

Wait until the server finishes downloading and loading the model before proceeding.

:::note
If the model you are serving is not gated, the `HF_TOKEN` environment variable is optional. For gated models such as Llama, you must accept the model's license on Hugging Face and supply a valid token.
:::

## Note the server URL and token

The server URL is the address you published when starting the container. For a local deployment this is `http://localhost:8080`. For a Hugging Face Inference Endpoint, use the endpoint URL provided in the Hugging Face dashboard.

If the server is behind a gateway or is an Inference Endpoint that requires authentication, create a Hugging Face access token at [huggingface.co/settings/tokens](https://huggingface.co/settings/tokens) and keep it available for the connector configuration.

:::note
If your server does not require authentication, any non-empty placeholder string is accepted as the token value.
:::

## Verify your setup

Confirm the server is running and reporting model information:

```bash
curl http://localhost:8080/info
```

A successful response returns a JSON object describing the model that the server is serving.

## Next steps

- [Action Reference](action-reference.md) - Available operations