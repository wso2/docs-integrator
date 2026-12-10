---
connector: true
connector_name: "botify"
title: "Botify"
description: "Overview of the ballerinax/botify connector for WSO2 Integrator."
---

# Botify

The Botify connector provides programmatic access to the Botify SaaS platform, an enterprise SEO analytics suite that crawls websites and aggregates crawl, log, and search data. It lets you read projects and analyses, retrieve detailed crawl statistics and sitemap coverage, query URL datasets, run aggregation queries, and manage asynchronous export jobs.

## Key Features

- Browse and manage Botify projects, analyses, and saved filters for an account
- Retrieve crawl statistics, sitemap reports, link metrics, PageRank data, and scoring summaries for an analysis
- Query URL datasets with filters and sorting, and retrieve individual URL details and HTML snapshots
- Run aggregation queries against an analysis or across a whole project
- Create and track CSV URL exports and monitor asynchronous job execution
- Access AI-generated SEO suggestions for individual URLs
- List top linking domains and subdomains and inspect inbound link percentiles
- Retrieve and inspect robots.txt files captured during a crawl

## Actions

The connector exposes a single client for all Botify REST API operations.

| Client | Actions |
|--------|---------|
| `Client` | Project management, analysis lifecycle, crawl statistics, sitemap reports, URL querying and exports, link metrics, jobs, robots.txt |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to generate a Botify API token and configure credentials.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Botify** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Botify Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-botify)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.