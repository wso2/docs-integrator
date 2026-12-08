---
connector: true
connector_name: "cloudmersive.validate"
title: "Cloudmersive Validate"
description: "Overview of the ballerinax/cloudmersive.validate connector for WSO2 Integrator."
---

# Cloudmersive Validate

The Cloudmersive Validate connector provides programmatic access to the Cloudmersive Validation API, enabling applications to validate and enrich a wide range of data types including email addresses, phone numbers, postal addresses, URLs, domains, IP addresses, VAT numbers, and names. The connector also offers built-in security operations to detect SQL injection, XSS, XXE, and SSRF attacks embedded in user-supplied input.

## Key Features

- Validate and normalize postal addresses, cities, states, postal codes, and countries with geocoding support
- Fully validate email addresses through syntax checking, mail server lookup, and deliverability verification
- Validate domains and URLs with quality scoring, WHOIS lookup, and phishing/safety threat checks
- Geolocate IP addresses and analyze them for threat intelligence, Tor node detection, and bot classification
- Detect and neutralize SQL injection, XSS, XXE, and SSRF attacks in text and HTML input
- Parse and validate full names, first names, last names, and code identifiers
- Validate phone numbers and VAT numbers with international formatting support
- Enrich sales leads and retrieve company information from email addresses

## Actions

The Cloudmersive Validate connector exposes a single client that covers all validation and security operations available in the Cloudmersive Validation API.

| Client | Actions |
|--------|---------|
| `Client` | Address validation and geocoding, domain and URL validation, email validation, IP intelligence and geolocation, security threat detection (SQLi, XSS, XXE, SSRF), name and phone validation, VAT lookup, lead enrichment, date/time parsing |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: Step-by-step instructions for creating a Cloudmersive account and generating an API key to authenticate the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Cloudmersive Validate** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Cloudmersive Validate Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-cloudmersive.validate)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.