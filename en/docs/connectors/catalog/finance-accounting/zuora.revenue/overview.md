---
connector: true
connector_name: "zuora.revenue"
title: "Zuora Revenue"
description: "Overview of the ballerinax/zuora.revenue connector for WSO2 Integrator."
---

# Zuora Revenue

The Zuora Revenue connector lets applications work with [Zuora Revenue](https://www.zuora.com/products/revenue-recognition/), a revenue recognition and accounting automation platform. It enables applications to upload transaction and event data, track uploads and staging errors, transfer accounting batches, query BI views, download reports, and submit and monitor revenue programs and data collection jobs. The connector supports version `2025-08-06` of the Zuora Revenue REST API.

## Key Features

- Authenticate against Zuora Revenue and obtain the token required by all subsequent operations
- Upload transaction, event, and bundle configuration data as CSV files and track upload status
- Retrieve staging errors for uploaded transaction and event data
- List, retrieve, download, and update the status of accounting transfer batches
- Query and download BI view data with field filtering, row count checks, and task management
- List reports, download report files, and generate signed download URLs
- Submit revenue programs with custom parameters and poll the resulting job status
- Submit and monitor data collection jobs based on revenue collection templates

## Actions

The connector exposes a single client for all Zuora Revenue REST API operations.

| Client | Actions |
|--------|---------|
| `Client` | Authentication, file and CSV uploads, upload status, staging errors, field mappings, transfer batches, BI views, BI view tasks, reports, revenue programs, data collection jobs |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to obtain a Zuora Revenue tenant, create an API user, and authenticate to retrieve the token used by all operations.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Zuora Revenue** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Zuora Revenue Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-zuora.revenue)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.
