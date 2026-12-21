---
connector: true
connector_name: "netsuite.crm"
title: "Oracle NetSuite CRM"
description: "Overview of the Oracle NetSuite CRM connector for Choreo Integrator."
---

# Overview

Oracle NetSuite is a cloud business management suite for ERP, financials, CRM, inventory and commerce. The Oracle NetSuite CRM connector (v4.0.0) provides typed operations for the CRM records of NetSuite through SuiteTalk REST web services: campaigns, support cases, activities and messages. It enables you to work with these records from your Choreo Integrator integrations.

## Key features

- 167 typed operations for 28 record types: campaigns, support cases, activities and messages
- Get, list, create, update, upsert and delete operations, as NetSuite offers them for each record type
- Typed records with the standard fields of each record type, which also accept custom fields
- Filtering and paging of lists, field selection, and expansion of sublists and subrecords
- OAuth 2.0 client credentials (M2M) and token-based authentication, with the configuration of the Oracle NetSuite connector

## Actions

Actions are operations you invoke on NetSuite from your integration. The Oracle NetSuite CRM connector exposes actions through a single client:

| Client | Actions |
|--------|---------|
| `Client` | 167 operations for 28 record types |

The client has operations for these record types:

| Record | Type | Operations |
|--------|------|------------|
| Campaign | `Campaign` | Get, List, Create, Update, Upsert, Delete |
| Campaign Audience | `CampaignAudience` | Get, List, Create, Update, Upsert, Delete |
| Campaign Category | `CampaignCategory` | Get, List, Create, Update, Upsert, Delete |
| Campaign Channel | `CampaignChannel` | Get, List, Create, Update, Upsert, Delete |
| Campaign Family | `CampaignFamily` | Get, List, Create, Update, Upsert, Delete |
| Campaign Offer | `CampaignOffer` | Get, List, Create, Update, Upsert, Delete |
| Campaign Response | `CampaignResponse` | Get, List, Create, Update, Upsert, Delete |
| Campaign Search Engine | `CampaignSearchEngine` | Get, List, Create, Update, Upsert, Delete |
| Campaign Subscription | `CampaignSubscription` | Get, List, Create, Update, Upsert, Delete |
| Campaign Template | `CampaignTemplate` | Get, List, Create, Update, Upsert, Delete |
| Campaign Vertical | `CampaignVertical` | Get, List, Create, Update, Upsert, Delete |
| Sales Campaign | `SalesCampaign` | Get, Create, Update, Upsert, Delete |
| Support Case | `SupportCase` | Get, List, Create, Update, Upsert, Delete |
| Support Case Origin | `SupportCaseOrigin` | Get, List, Create, Update, Upsert, Delete |
| Support Case Priority | `SupportCasePriority` | Get, List, Create, Update, Upsert, Delete |
| Support Case Status | `SupportCaseStatus` | Get, List, Create, Update, Upsert, Delete |
| Support Case Type | `SupportCaseType` | Get, List, Create, Update, Upsert, Delete |
| Issue | `Issue` | Get, List, Create, Update, Upsert, Delete |
| Topic | `Topic` | Get, List, Create, Update, Upsert, Delete |
| Transcript | `Transcript` | Get, List, Create, Update, Upsert, Delete |
| Calendar Event | `CalendarEvent` | Get, List, Create, Update, Upsert, Delete |
| Phone Call | `PhoneCall` | Get, List, Create, Update, Upsert, Delete |
| Task | `Task` | Get, List, Create, Update, Upsert, Delete |
| Message | `Message` | Get, List, Create, Update, Upsert, Delete |
| Goal | `Goal` | Get, List, Create, Update, Upsert, Delete |
| Note Type | `NoteType` | Get, List, Create, Update, Upsert, Delete |
| Email Template | `EmailTemplate` | Get, List, Create, Update, Upsert, Delete |
| Entity Group | `EntityGroup` | Get, List, Create, Update, Upsert, Delete |

See the **[Action Reference](actions.md)** for the full list of operations, parameters, and sample code for the client.

For custom record types, batch operations, SuiteQL queries and RESTlets, use the [Oracle NetSuite](../netsuite/connector-overview.md) connector, which this connector is built on.

## Documentation

* **[Setup Guide](setup-guide.md)**: Set up NetSuite for the connector: the features, the role and the credentials.

* **[Action Reference](actions.md)**: Full reference for the client: configuration, operations, parameters, return types, and sample code.

* **[Example](example.md)**: Build an integration that gets a record from NetSuite with the connector in the low-code editor.

## How to contribute

As an open source project, Choreo Lab welcomes contributions from the community.

To contribute to the code for this connector, please create a pull request in the following repository.

* [Oracle NetSuite Connector GitHub repository](https://github.com/ballerina-platform/module-ballerinax-netsuite)

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.
