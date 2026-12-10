---
connector: true
connector_name: "webscraping.ai"
title: "WebScraping AI"
description: "Overview of the ballerinax/webscraping.ai connector for WSO2 Integrator."
---

# WebScraping AI

The WebScraping AI connector integrates with [WebScraping.AI](https://webscraping.ai), a web scraping API that combines LLM-powered intelligence with Chromium JavaScript rendering, rotating proxies, and built-in HTML parsing. Using this connector, Ballerina applications can retrieve page HTML and clean Markdown text, select page areas with CSS selectors, ask natural language questions about web pages, extract structured fields, run search engine queries, and read structured data from supported sites.

## Key Features

- Retrieve full page HTML with optional JavaScript rendering and proxy selection
- Convert web pages to clean Markdown text for further processing
- Select one or more page areas by CSS selector
- Ask LLM-powered questions about any web page and receive natural language answers
- Extract named structured fields from a page using descriptions
- Retrieve search engine results pages (SERP) with organic results and related searches
- Read structured data from supported sites (YouTube, TikTok, Twitter, LinkedIn, and more)
- Check your account's remaining API credits and concurrency limits

## Actions

The WebScraping AI connector exposes a single client for all web scraping and AI operations.

| Client | Actions |
|--------|---------|
| `Client` | HTML retrieval, text/Markdown conversion, CSS area selection, LLM Q&A, structured field extraction, SERP queries, structured data extraction, account management |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create a WebScraping.AI account and obtain your API key.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **WebScraping AI** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [WebScraping AI Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-webscraping.ai)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.