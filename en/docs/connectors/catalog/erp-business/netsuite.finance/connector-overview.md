---
connector: true
connector_name: "netsuite.finance"
title: "Oracle NetSuite Finance"
description: "Overview of the Oracle NetSuite Finance connector for Choreo Integrator."
---

# Overview

Oracle NetSuite is a cloud business management suite for ERP, financials, CRM, inventory and commerce. The Oracle NetSuite Finance connector (v4.0.0) provides typed operations for the Finance records of NetSuite through SuiteTalk REST web services: accounts, journals, banking, budgets, currencies, taxes, payment instruments and revenue recognition. It enables you to work with these records from your Choreo Integrator integrations.

## Key features

- 284 typed operations for 52 record types: accounts, journals, banking, budgets, currencies, taxes, payment instruments and revenue recognition
- Get, list, create, update, upsert and delete operations, as NetSuite offers them for each record type
- Typed records with the standard fields of each record type, which also accept custom fields
- Filtering and paging of lists, field selection, and expansion of sublists and subrecords
- OAuth 2.0 client credentials (M2M) and token-based authentication, with the configuration of the Oracle NetSuite connector

## Actions

Actions are operations you invoke on NetSuite from your integration. The Oracle NetSuite Finance connector exposes actions through a single client:

| Client | Actions |
|--------|---------|
| `Client` | 284 operations for 52 record types |

The client has operations for these record types:

| Record | Type | Operations |
|--------|------|------------|
| Account | `Account` | Get, List, Create, Update, Upsert, Delete |
| Accounting Book | `AccountingBook` | Get, List, Create, Update, Upsert, Delete |
| Accounting Period | `AccountingPeriod` | Get, List, Create, Update, Upsert, Delete |
| Journal Entry | `JournalEntry` | Get, List, Create, Update, Upsert, Delete |
| Adv Intercompany Journal Entry | `AdvIntercompanyJournalEntry` | Get, List, Create, Update, Upsert, Delete |
| Intercompany Journal Entry | `IntercompanyJournalEntry` | Get, List, Create, Update, Upsert, Delete |
| Statistical Journal Entry | `StatisticalJournalEntry` | Get, List, Create, Update, Upsert, Delete |
| Period End Journal | `PeriodEndJournal` | Get, List, Update, Upsert |
| Tax Adjustment Journal Entry | `TaxAdjustmentJournalEntry` | Get, List |
| Analytical Impact | `AnalyticalImpact` | Get, List, Create, Update, Upsert, Delete |
| Impact Subcategory | `ImpactSubcategory` | Get, List, Create, Update, Upsert, Delete |
| Banking Statement | `BankingStatement` | Get, List |
| Banking Transaction | `BankingTransaction` | Get, List |
| Bank Rec Suggestion | `BankRecSuggestion` | Get, List |
| Transaction Match | `TransactionMatch` | Get, List, Create, Upsert |
| Budget Category | `BudgetCategory` | Get, List, Create, Update, Upsert, Delete |
| Budget Exchange Rate | `BudgetExchangeRate` | Get, List, Update, Upsert |
| Budgetimport | `Budgetimport` | Get, List, Create, Update, Upsert, Delete |
| Consolidated Exchange Rate | `ConsolidatedExchangeRate` | Get, List, Update, Upsert |
| Currency | `Currency` | Get, List, Create, Update, Upsert, Delete |
| Currency Rate | `CurrencyRate` | Get, List, Create, Upsert |
| Check | `Check` | Get, List, Create, Update, Upsert, Delete |
| Credit Card Charge | `CreditCardCharge` | Get, List, Create, Update, Upsert, Delete |
| Credit Card Refund | `CreditCardRefund` | Get, List, Create, Update, Upsert, Delete |
| Deposit | `Deposit` | Get, List, Create, Update, Upsert, Delete |
| Expense Category | `ExpenseCategory` | Get, List, Create, Update, Upsert, Delete |
| Fair Value Formula | `FairValueFormula` | Get, List, Create, Update, Upsert, Delete |
| Fair Value Price | `FairValuePrice` | Get, List, Create, Update, Upsert, Delete |
| GLNumbering Sequence | `GLNumberingSequence` | Get, List, Create, Update, Upsert |
| Global Account Mapping | `GlobalAccountMapping` | Get, List, Create, Update, Upsert, Delete |
| Item Account Mapping | `ItemAccountMapping` | Get, List, Create, Update, Upsert, Delete |
| Nexus | `Nexus` | Get, List, Create, Update, Upsert, Delete |
| Sales Tax Item | `SalesTaxItem` | Get, List, Create, Update, Upsert, Delete |
| Tax Acct | `TaxAcct` | Get, List, Create, Update, Upsert, Delete |
| Tax Group | `TaxGroup` | Get, List, Create, Update, Upsert, Delete |
| Tax Liability Payment | `TaxLiabilityPayment` | Get, List, Create, Update, Upsert, Delete |
| Tax Schedule | `TaxSchedule` | Get, List, Create, Update, Upsert, Delete |
| Tax Type | `TaxType` | Get, List, Create, Update, Upsert, Delete |
| Term | `Term` | Get, List, Create, Update, Upsert, Delete |
| Payment Method | `PaymentMethod` | Get, List, Create, Update, Upsert, Delete |
| Payment Adjustment | `PaymentAdjustment` | Get, List, Create, Update, Upsert, Delete |
| Payment Card | `PaymentCard` | Get, List, Create, Update, Upsert, Delete |
| Payment Card Token | `PaymentCardToken` | Get, List, Create, Update, Upsert, Delete |
| Payment Token Type | `PaymentTokenType` | Get, List, Create, Update, Upsert, Delete |
| General Token | `GeneralToken` | Get, List, Create, Update, Upsert, Delete |
| Automated Clearing House | `AutomatedClearingHouse` | Get, List, Create, Update, Upsert, Delete |
| Digital Wallet Configuration | `DigitalWalletConfiguration` | Get, List, Create, Update, Upsert, Delete |
| Rev Rec Field Mapping | `RevRecFieldMapping` | Get, List, Create, Update, Upsert, Delete |
| Rev Rec Schedule | `RevRecSchedule` | Get, List, Create, Update, Upsert |
| Rev Rec Template | `RevRecTemplate` | Get, List, Create, Update, Upsert, Delete |
| Other Name | `OtherName` | Get, List, Create, Update, Upsert, Delete |
| Other Name Category | `OtherNameCategory` | Get, List, Create, Update, Upsert, Delete |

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
