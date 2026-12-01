---
connector: true
connector_name: "docusign.dsesign"
title: "Docusign eSignature"
description: "Overview of the ballerinax/docusign.dsesign connector for WSO2 Integrator."
---

# Docusign eSignature

The Docusign eSignature connector integrates with the [DocuSign eSignature REST API v2.1](https://developers.docusign.com/docs/esign-rest-api/reference/), enabling applications to send documents for signature, track envelope status, build and reuse templates, and embed signing sessions in their own user interfaces. It also provides full administrative control over accounts, users, groups, branding, and Connect webhooks. DocuSign is the leading digital transaction management platform for securely signing, sending, and managing documents electronically.

## Key Features

- Send documents for electronic signature and track envelope status, recipients, and audit history
- Create and reuse envelope templates with signing roles, tabs, and routing order
- Embed signing, sending, and correction views directly in your own application
- Manage accounts, users, groups, permission profiles, and signing groups
- Configure branding, custom fields, and Connect webhooks
- Manage user signatures and digital signature images
- Perform bulk sending of envelopes to multiple recipients
- Retrieve billing charges and account information

## Actions

The connector exposes a single client that covers all eSignature REST API operations, organized around envelopes, templates, accounts, users, and administrative resources.

| Client | Actions |
|--------|---------|
| `Client` | Envelope management, template creation, recipient management, account administration, user and group management, signature configuration, branding, Connect webhooks, bulk sending |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create a DocuSign developer account, generate an integration key and secret key, and obtain OAuth 2.0 refresh token credentials.

* **[Action Reference](action-reference.md)**: Full reference for all clients, with operations, parameters, return types, and sample code.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Docusign Dsesign Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-docusign.dsesign)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.
