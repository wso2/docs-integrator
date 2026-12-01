---
connector: true
connector_name: "azure.textanalytics"
title: "Azure Text Analytics"
description: "Overview of the ballerinax/azure.textanalytics connector for WSO2 Integrator."
---

# Azure Text Analytics

The Azure Text Analytics connector lets applications call the Azure Text Analytics REST API (version 3.1), a suite of natural language processing (NLP) services built on Microsoft machine learning algorithms. It supports a wide range of text analysis tasks including sentiment analysis, key phrase extraction, language detection, named entity recognition, and healthcare-specific text analysis. The connector provides both synchronous and long-running asynchronous job capabilities for large-scale document processing.

## Key Features

- Detect the language of text documents with confidence scoring
- Analyze sentiment at the document and sentence level, including opinion mining
- Extract key phrases from unstructured text to identify main topics
- Recognize named entities and link them to well-known knowledge bases
- Identify and redact personal information (PII) entities from text
- Submit and track long-running analysis jobs for large document batches
- Run healthcare-specific NLP jobs for medical entity recognition and assertion detection
- Cancel in-progress healthcare analysis jobs

## Actions

The connector exposes a single client for interacting with the Azure Text Analytics REST API. It covers language detection, sentiment analysis, entity recognition, key phrase extraction, and asynchronous batch analysis.

| Client | Actions |
|--------|---------|
| `Client` | Language detection, Sentiment analysis, Key phrase extraction, Named entity recognition, PII entity recognition, Entity linking, Asynchronous analysis jobs, Healthcare NLP jobs |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create an Azure Language resource and obtain the subscription key and endpoint required to authenticate the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Azure Text Analytics** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Azure Text Analytics Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-azure.textanalytics)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.
