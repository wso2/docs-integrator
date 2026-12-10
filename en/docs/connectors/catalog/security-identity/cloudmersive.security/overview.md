---
connector: true
connector_name: "cloudmersive.security"
title: "Cloudmersive Security"
description: "Overview of the ballerinax/cloudmersive.security connector for WSO2 Integrator."
---

# Cloudmersive Security

The Cloudmersive Security connector integrates with the [Cloudmersive](https://cloudmersive.com/) Security API to detect and block security threats in application input and network traffic. It enables Ballerina applications to scan text input for injection attacks, normalize unsafe content, and vet IP addresses and URLs against known threat intelligence. The connector supports version `v1` of the Cloudmersive Security API.

## Key Features

- Automatically detect multiple threat types (SQL injection, XSS, XXE, SSRF, insecure deserialization) in a single call
- Check text input for SQL injection attacks
- Detect and normalize cross-site scripting (XSS) content to remove malicious payloads while preserving safe input
- Detect XML External Entity (XXE) attacks in text input
- Detect Insecure Deserialization JSON (JID) attacks in text input
- Check URLs for Server-Side Request Forgery (SSRF) risks with configurable domain blocking
- Check IP addresses against known threat lists
- Identify bot clients and Tor exit nodes by IP address

## Actions

The Cloudmersive Security connector exposes a single client for all security threat detection and network vetting operations.

| Client | Actions |
|--------|---------|
| `Client` | Threat detection, SQL injection checks, XSS protection, XXE detection, insecure deserialization detection, SSRF URL scanning, IP threat checks, bot detection, Tor node detection |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create a Cloudmersive account and obtain an API key.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Cloudmersive Security** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Cloudmersive Security Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-cloudmersive.security)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.