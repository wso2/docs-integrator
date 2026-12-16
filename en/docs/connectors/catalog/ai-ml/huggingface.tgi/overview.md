---
connector: true
connector_name: "huggingface.tgi"
title: "Hugging Face TGI"
description: "Overview of the ballerinax/huggingface.tgi connector for WSO2 Integrator."
---

# Hugging Face TGI

The Hugging Face TGI connector integrates Ballerina applications with a Hugging Face Text Generation Inference (TGI) server — a high-performance serving runtime for large language models. It supports generating text, streaming tokens as server-sent events, OpenAI-compatible chat and text completions, tokenization, and server inspection through a single client interface targeting TGI API version 3.3.6.

## Key Features

- Generate text from a prompt and receive the full completion in one call
- Stream generated tokens in real time using server-sent events
- Create OpenAI-compatible chat completions from a list of messages
- Create OpenAI-compatible text completions from a plain prompt
- Tokenize plain text or templated chat conversations to count prompt tokens before inference
- Inspect server health, served model information, and Prometheus metrics
- Invoke models through the Amazon SageMaker-compatible endpoint
- Support for Bearer token authentication for secured TGI deployments and Hugging Face Inference Endpoints

## Actions

The connector exposes a single client that covers all TGI server operations.

| Client | Actions |
|--------|---------|
| `Client` | Text generation, streaming, chat completions, text completions, tokenization, health check, model info, metrics, SageMaker inference |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to start a TGI server with Docker and obtain the server URL and access token needed to configure the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Hugging Face TGI** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Hugging Face TGI Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-huggingface.tgi)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.