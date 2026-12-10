---
connector: true
connector_name: "cloudmersive.barcode"
title: "Cloudmersive Barcode"
description: "Overview of the ballerinax/cloudmersive.barcode connector for WSO2 Integrator."
---

# Cloudmersive Barcode

The Cloudmersive Barcode connector integrates with the Cloudmersive Barcode API to enable barcode generation and recognition within Ballerina applications. It supports generating barcode images in multiple formats (QR, UPC-A, UPC-E, EAN-8, EAN-13, and Code 128) and recognizing barcode values from images using standard and advanced AI-powered scanning. The connector also allows product data lookup by EAN code and supports asynchronous batch processing for QR code recognition jobs.

## Key Features

- Recognize the value and type of a barcode from an image, supporting over 20 barcode formats
- Perform advanced AI-powered recognition of multiple barcodes or QR codes in a single image
- Look up product details for a recognized EAN barcode value
- Generate QR, UPC-A, UPC-E, EAN-8, EAN-13, and Code 128 barcode images as PNG files
- Submit QR code recognition as an asynchronous batch job and poll for results
- Configure generated barcode image dimensions and label display options
- Authenticate securely with a single Cloudmersive API key

## Actions

The `Client` provides access to all barcode scanning, lookup, and generation operations offered by the Cloudmersive Barcode API.

| Client | Actions |
|--------|---------|
| `Client` | Barcode scanning, advanced AI recognition, EAN product lookup, barcode image generation, batch job management |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create a Cloudmersive account and obtain an API key to authenticate the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Cloudmersive Barcode** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Cloudmersive Barcode Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-cloudmersive.barcode)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.