---
connector: true
connector_name: "docusign.dsesign"
title: "Docusign Dsesign"
description: "Overview of the ballerinax/docusign.dsesign connector for WSO2 Integrator."
---

# Docusign eSignature

The Docusign eSignature connector integrates with the [DocuSign eSignature REST API v2.1](https://developers.docusign.com/docs/esign-rest-api/reference/), enabling Ballerina applications to send documents for electronic signature, track envelope status and audit history, and administer accounts, users, and branding. DocuSign is a leading digital transaction management platform that lets organizations securely sign, send, and manage documents electronically.

## Key Features

- Send documents for electronic signature and track envelope status, recipients, and audit history
- Create and reuse envelope templates with signing roles, tabs, and routing order
- Embed signing, sending, and correction views within your own application
- Manage accounts, users, groups, permission profiles, and signing groups
- Configure branding, custom fields, and Connect webhooks
- Perform bulk sending operations with recipient lists
- Manage account billing, invoices, and billing plan upgrades/downgrades
- Upload and manage user signature images

## Actions

The Docusign eSignature connector exposes a single `Client` with operations spanning envelope management, account administration, templates, contacts, branding, and Connect webhook configuration.

| Client | Actions |
|--------|---------|
| `Client` | Envelopes, Templates, Accounts, Users, Groups, Branding, Contacts, Bulk Sending, Connect Webhooks, Billing, Signatures |

See the **[Action Reference](action-reference.md)** for the full list of operations, parameters, and sample code for each client.

## Documentation

* **[Setup Guide](setup-guide.md)**: How to create a DocuSign account, generate an integration key and secret key, and obtain OAuth 2.0 credentials for the connector.

* **[Action Reference](action-reference.md)**: Full reference for all clients: operations, parameters, return types, and sample code.

* **[Example](example.md)**: Learn how to build and configure an integration using the **Docusign Dsesign** connector, including connection setup, operation configuration, and execution flow.

## How to contribute

As an open source project, WSO2 welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Docusign Dsesign Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-docusign.dsesign)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.