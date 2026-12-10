---
connector: true
connector_name: "cloudmersive.virusscan"
title: "Cloudmersive Virus Scan"
description: "Overview of the ballerinax/cloudmersive.virusscan connector for WSO2 Integrator."
---

# Cloudmersive Virus Scan

The Cloudmersive Virus Scan connector enables applications to scan files, websites, and cloud storage objects for viruses, malware, and other content threats using the Cloudmersive Virus Scan API. It supports signature-based virus detection combined with configurable content policies that can block executables, scripts, macros, and other high-risk content. The connector also supports scanning objects stored in Azure Blob Storage, AWS S3, Google Cloud Storage, and SharePoint Online without requiring them to be downloaded first.

## Key Features

- Scan uploaded files for viruses and malware using signature-based detection
- Apply advanced threat rules to block executables, scripts, macros, HTML, and unsafe archives
- Enforce file type restrictions to allow only approved formats
- Scan websites for malware, phishing, and forced-download threats
- Scan files in Azure Blob Storage, AWS S3, Google Cloud Storage, and SharePoint Online in-place
- Run cloud storage scans as asynchronous batch jobs and poll for results
- Retrieve detailed content analysis including file format verification and embedded-threat flags
- Identify specific threat categories such as OLE embedded objects, insecure deserialization, and XML external entities

## Actions

The connector exposes a single client for all virus scan operations.

| Client | Actions |
|--------|---------|
| `Client` | File scanning, advanced file scanning, website scanning, Azure Blob scanning, AWS S3 scanning, GCP Storage scanning, SharePoint Online scanning, batch job management |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create a Cloudmersive account and obtain an API key.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Virus Scan** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Virus Scan Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-cloudmersive.virusscan)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.
