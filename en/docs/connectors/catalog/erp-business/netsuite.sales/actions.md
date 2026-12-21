---
connector: true
connector_name: "netsuite.sales"
title: "Actions"
toc_max_heading_level: 4
---

# Actions

The Oracle NetSuite Sales connector provides the client. It is built on the Oracle NetSuite connector, whose types it uses for the configuration, the options and the errors.

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Typed operations for the Sales records of Oracle NetSuite: customers, contacts, opportunities, estimates, sales orders, fulfillments, invoices, payments, refunds and returns. |

---

## Client

Typed operations for the Sales records of Oracle NetSuite: customers, contacts, opportunities, estimates, sales orders, fulfillments, invoices, payments, refunds and returns.

### Configuration

The client takes the `netsuite:ConnectionConfig` of the Oracle NetSuite connector. See its [configuration](../netsuite/actions.md#configuration) for all fields.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `accountId` | <code>string</code> | Required | NetSuite account ID, for example `1234567`, or `1234567_SB1` for a sandbox account. |
| `auth` | <code>netsuite:OAuth2ClientCredentialsConfig&#124;netsuite:TokenBasedAuthConfig</code> | Required | Authentication configuration: OAuth 2.0 client credentials (recommended) or token-based authentication. |
| `timeout` | <code>decimal</code> | `60` | The maximum time to wait (in seconds) for a response before closing the connection. |

### Initializing the client

```ballerina
import ballerinax/netsuite;
import ballerinax/netsuite.sales;

configurable string accountId = ?;
configurable string clientId = ?;
configurable string certificateId = ?;
configurable string privateKeyPath = ?;

sales:Client salesClient = check new ({
    accountId,
    auth: {
        clientId,
        certificateId,
        privateKey: {path: privateKeyPath}
    }
});
```

### Operations

A record is identified by its internal ID, or by its external ID with the `eid:` prefix, for example `eid:EXT-1001`.

The records are open: a custom field is set and read as a rest field, for example `{"custbody_channel": "web"}`. The `get` operations return a reference as a `RecordRef` and an enumeration value as an `EnumValue`, both with an `id` and a `refName`.

Every operation returns a `netsuite:Error` when it fails. See [error handling](../netsuite/actions.md#error-handling).

The operations take these options as named arguments, for example `'limit = 10` or `expandSubResources = true`:

| Options | Used by | Fields |
|---------|---------|--------|
| <code>GetQueries</code> | `get` | `expandSubResources`: whether to expand all sublists, sublist lines and subrecords. `fields`: names of the fields and sublists to return. |
| <code>netsuite:ListRecordsQueries</code> | `list` | `q`: filter condition, for example `email START_WITH "info"`. `limit`: maximum number of results in a page (1000 at most). `offset`: index of the first result of the page. |
| <code>netsuite:CreateOptions</code> | `create`, `transform` | `replace`: names of the sublists whose lines the request replaces. `propertyNameValidation` and `propertyValueValidation`: how NetSuite treats unknown property names and invalid values (`netsuite:ERROR`, `netsuite:WARNING` or `netsuite:IGNORE`). |
| <code>netsuite:UpdateOptions</code> | `update`, `upsert` | The fields of `netsuite:CreateOptions`, and `replaceSelectedFields`: whether the fields to delete are named in `replace`. |

#### Customer

<details>
<summary>getCustomer</summary>

<div>

Gets a customer.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Customer|netsuite:Error`

Sample code:

```ballerina
sales:Customer customer = check salesClient->getCustomer("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCustomers</summary>

<div>

Lists customers. Each item carries the `id` and `links` of a customer.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listCustomers('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createCustomer</summary>

<div>

Creates a customer.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Customer</code> | Yes | Fields of the customer. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createCustomer({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/customer/647"}
```

</div>

</details>

<details>
<summary>updateCustomer</summary>

<div>

Updates the given fields of a customer.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer, or its external ID prefixed with `eid:`. |
| `payload` | <code>Customer</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateCustomer("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertCustomer</summary>

<div>

Creates the customer with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the customer, with or without the `eid:` prefix. |
| `payload` | <code>Customer</code> | Yes | Fields of the customer. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertCustomer("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/customer/647"}
```

</div>

</details>

<details>
<summary>deleteCustomer</summary>

<div>

Deletes a customer.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteCustomer("647");
```

</div>

</details>

<details>
<summary>transformCustomerToCashSale</summary>

<div>

Creates a cash sale from a customer.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer, or its external ID prefixed with `eid:`. |
| `payload` | <code>CashSale</code> | No | Fields to set on the new cash sale. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformCustomerToCashSale("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/cashSale/812"}
```

</div>

</details>

<details>
<summary>transformCustomerToCustomerPayment</summary>

<div>

Creates a customer payment from a customer.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer, or its external ID prefixed with `eid:`. |
| `payload` | <code>CustomerPayment</code> | No | Fields to set on the new customer payment. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformCustomerToCustomerPayment("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/customerPayment/812"}
```

</div>

</details>

<details>
<summary>transformCustomerToEstimate</summary>

<div>

Creates an estimate from a customer.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer, or its external ID prefixed with `eid:`. |
| `payload` | <code>Estimate</code> | No | Fields to set on the new estimate. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformCustomerToEstimate("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/estimate/812"}
```

</div>

</details>

<details>
<summary>transformCustomerToInvoice</summary>

<div>

Creates an invoice from a customer.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer, or its external ID prefixed with `eid:`. |
| `payload` | <code>Invoice</code> | No | Fields to set on the new invoice. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformCustomerToInvoice("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/invoice/812"}
```

</div>

</details>

<details>
<summary>transformCustomerToOpportunity</summary>

<div>

Creates an opportunity from a customer.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer, or its external ID prefixed with `eid:`. |
| `payload` | <code>Opportunity</code> | No | Fields to set on the new opportunity. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformCustomerToOpportunity("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/opportunity/812"}
```

</div>

</details>

<details>
<summary>transformCustomerToSalesOrder</summary>

<div>

Creates a sales order from a customer.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer, or its external ID prefixed with `eid:`. |
| `payload` | <code>SalesOrder</code> | No | Fields to set on the new sales order. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformCustomerToSalesOrder("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/salesOrder/812"}
```

</div>

</details>

<details>
<summary>transformCustomerToVendor</summary>

<div>

Creates a vendor from a customer.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer, or its external ID prefixed with `eid:`. |
| `payload` | <code>Vendor</code> | No | Fields to set on the new vendor. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformCustomerToVendor("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendor/812"}
```

</div>

</details>

#### Contact

<details>
<summary>getContact</summary>

<div>

Gets a contact.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the contact, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Contact|netsuite:Error`

Sample code:

```ballerina
sales:Contact contact = check salesClient->getContact("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listContacts</summary>

<div>

Lists contacts. Each item carries the `id` and `links` of a contact.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listContacts('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createContact</summary>

<div>

Creates a contact.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Contact</code> | Yes | Fields of the contact. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createContact({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/contact/647"}
```

</div>

</details>

<details>
<summary>updateContact</summary>

<div>

Updates the given fields of a contact.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the contact, or its external ID prefixed with `eid:`. |
| `payload` | <code>Contact</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateContact("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertContact</summary>

<div>

Creates the contact with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the contact, with or without the `eid:` prefix. |
| `payload` | <code>Contact</code> | Yes | Fields of the contact. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertContact("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/contact/647"}
```

</div>

</details>

<details>
<summary>deleteContact</summary>

<div>

Deletes a contact.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the contact, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteContact("647");
```

</div>

</details>

#### Opportunity

<details>
<summary>getOpportunity</summary>

<div>

Gets an opportunity.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the opportunity, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Opportunity|netsuite:Error`

Sample code:

```ballerina
sales:Opportunity opportunity = check salesClient->getOpportunity("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listOpportunities</summary>

<div>

Lists opportunities. Each item carries the `id` and `links` of an opportunity.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listOpportunities('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createOpportunity</summary>

<div>

Creates an opportunity.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Opportunity</code> | Yes | Fields of the opportunity. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createOpportunity({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/opportunity/647"}
```

</div>

</details>

<details>
<summary>updateOpportunity</summary>

<div>

Updates the given fields of an opportunity.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the opportunity, or its external ID prefixed with `eid:`. |
| `payload` | <code>Opportunity</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateOpportunity("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertOpportunity</summary>

<div>

Creates the opportunity with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the opportunity, with or without the `eid:` prefix. |
| `payload` | <code>Opportunity</code> | Yes | Fields of the opportunity. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertOpportunity("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/opportunity/647"}
```

</div>

</details>

<details>
<summary>deleteOpportunity</summary>

<div>

Deletes an opportunity.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the opportunity, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteOpportunity("647");
```

</div>

</details>

<details>
<summary>transformOpportunityToCashSale</summary>

<div>

Creates a cash sale from an opportunity.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the opportunity, or its external ID prefixed with `eid:`. |
| `payload` | <code>CashSale</code> | No | Fields to set on the new cash sale. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformOpportunityToCashSale("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/cashSale/812"}
```

</div>

</details>

<details>
<summary>transformOpportunityToEstimate</summary>

<div>

Creates an estimate from an opportunity.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the opportunity, or its external ID prefixed with `eid:`. |
| `payload` | <code>Estimate</code> | No | Fields to set on the new estimate. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformOpportunityToEstimate("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/estimate/812"}
```

</div>

</details>

<details>
<summary>transformOpportunityToInvoice</summary>

<div>

Creates an invoice from an opportunity.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the opportunity, or its external ID prefixed with `eid:`. |
| `payload` | <code>Invoice</code> | No | Fields to set on the new invoice. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformOpportunityToInvoice("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/invoice/812"}
```

</div>

</details>

<details>
<summary>transformOpportunityToSalesOrder</summary>

<div>

Creates a sales order from an opportunity.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the opportunity, or its external ID prefixed with `eid:`. |
| `payload` | <code>SalesOrder</code> | No | Fields to set on the new sales order. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformOpportunityToSalesOrder("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/salesOrder/812"}
```

</div>

</details>

#### Estimate

<details>
<summary>getEstimate</summary>

<div>

Gets an estimate.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the estimate, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Estimate|netsuite:Error`

Sample code:

```ballerina
sales:Estimate estimate = check salesClient->getEstimate("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listEstimates</summary>

<div>

Lists estimates. Each item carries the `id` and `links` of an estimate.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listEstimates('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createEstimate</summary>

<div>

Creates an estimate.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Estimate</code> | Yes | Fields of the estimate. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createEstimate({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/estimate/647"}
```

</div>

</details>

<details>
<summary>updateEstimate</summary>

<div>

Updates the given fields of an estimate.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the estimate, or its external ID prefixed with `eid:`. |
| `payload` | <code>Estimate</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateEstimate("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertEstimate</summary>

<div>

Creates the estimate with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the estimate, with or without the `eid:` prefix. |
| `payload` | <code>Estimate</code> | Yes | Fields of the estimate. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertEstimate("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/estimate/647"}
```

</div>

</details>

<details>
<summary>deleteEstimate</summary>

<div>

Deletes an estimate.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the estimate, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteEstimate("647");
```

</div>

</details>

<details>
<summary>transformEstimateToCashSale</summary>

<div>

Creates a cash sale from an estimate.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the estimate, or its external ID prefixed with `eid:`. |
| `payload` | <code>CashSale</code> | No | Fields to set on the new cash sale. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformEstimateToCashSale("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/cashSale/812"}
```

</div>

</details>

<details>
<summary>transformEstimateToInvoice</summary>

<div>

Creates an invoice from an estimate.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the estimate, or its external ID prefixed with `eid:`. |
| `payload` | <code>Invoice</code> | No | Fields to set on the new invoice. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformEstimateToInvoice("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/invoice/812"}
```

</div>

</details>

<details>
<summary>transformEstimateToSalesOrder</summary>

<div>

Creates a sales order from an estimate.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the estimate, or its external ID prefixed with `eid:`. |
| `payload` | <code>SalesOrder</code> | No | Fields to set on the new sales order. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformEstimateToSalesOrder("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/salesOrder/812"}
```

</div>

</details>

#### Sales Order

<details>
<summary>getSalesOrder</summary>

<div>

Gets a sales order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the sales order, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `SalesOrder|netsuite:Error`

Sample code:

```ballerina
sales:SalesOrder salesOrder = check salesClient->getSalesOrder("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listSalesOrders</summary>

<div>

Lists sales orders. Each item carries the `id` and `links` of a sales order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listSalesOrders('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createSalesOrder</summary>

<div>

Creates a sales order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SalesOrder</code> | Yes | Fields of the sales order. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createSalesOrder({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/salesOrder/647"}
```

</div>

</details>

<details>
<summary>updateSalesOrder</summary>

<div>

Updates the given fields of a sales order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the sales order, or its external ID prefixed with `eid:`. |
| `payload` | <code>SalesOrder</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateSalesOrder("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertSalesOrder</summary>

<div>

Creates the sales order with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the sales order, with or without the `eid:` prefix. |
| `payload` | <code>SalesOrder</code> | Yes | Fields of the sales order. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertSalesOrder("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/salesOrder/647"}
```

</div>

</details>

<details>
<summary>deleteSalesOrder</summary>

<div>

Deletes a sales order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the sales order, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteSalesOrder("647");
```

</div>

</details>

<details>
<summary>transformSalesOrderToCashSale</summary>

<div>

Creates a cash sale from a sales order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the sales order, or its external ID prefixed with `eid:`. |
| `payload` | <code>CashSale</code> | No | Fields to set on the new cash sale. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformSalesOrderToCashSale("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/cashSale/812"}
```

</div>

</details>

<details>
<summary>transformSalesOrderToFulfillmentRequest</summary>

<div>

Creates a fulfillment request from a sales order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the sales order, or its external ID prefixed with `eid:`. |
| `payload` | <code>FulfillmentRequest</code> | No | Fields to set on the new fulfillment request. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformSalesOrderToFulfillmentRequest("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/fulfillmentRequest/812"}
```

</div>

</details>

<details>
<summary>transformSalesOrderToInvoice</summary>

<div>

Creates an invoice from a sales order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the sales order, or its external ID prefixed with `eid:`. |
| `payload` | <code>Invoice</code> | No | Fields to set on the new invoice. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformSalesOrderToInvoice("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/invoice/812"}
```

</div>

</details>

<details>
<summary>transformSalesOrderToItemFulfillment</summary>

<div>

Creates an item fulfillment from a sales order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the sales order, or its external ID prefixed with `eid:`. |
| `payload` | <code>ItemFulfillment</code> | No | Fields to set on the new item fulfillment. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformSalesOrderToItemFulfillment("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/itemFulfillment/812"}
```

</div>

</details>

<details>
<summary>transformSalesOrderToReturnAuthorization</summary>

<div>

Creates a return authorization from a sales order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the sales order, or its external ID prefixed with `eid:`. |
| `payload` | <code>ReturnAuthorization</code> | No | Fields to set on the new return authorization. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformSalesOrderToReturnAuthorization("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/returnAuthorization/812"}
```

</div>

</details>

#### Item Fulfillment

<details>
<summary>getItemFulfillment</summary>

<div>

Gets an item fulfillment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the item fulfillment, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `ItemFulfillment|netsuite:Error`

Sample code:

```ballerina
sales:ItemFulfillment itemFulfillment = check salesClient->getItemFulfillment("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listItemFulfillments</summary>

<div>

Lists item fulfillments. Each item carries the `id` and `links` of an item fulfillment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listItemFulfillments('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createItemFulfillment</summary>

<div>

Creates an item fulfillment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ItemFulfillment</code> | Yes | Fields of the item fulfillment. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createItemFulfillment({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/itemFulfillment/647"}
```

</div>

</details>

<details>
<summary>updateItemFulfillment</summary>

<div>

Updates the given fields of an item fulfillment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the item fulfillment, or its external ID prefixed with `eid:`. |
| `payload` | <code>ItemFulfillment</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateItemFulfillment("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertItemFulfillment</summary>

<div>

Creates the item fulfillment with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the item fulfillment, with or without the `eid:` prefix. |
| `payload` | <code>ItemFulfillment</code> | Yes | Fields of the item fulfillment. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertItemFulfillment("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/itemFulfillment/647"}
```

</div>

</details>

<details>
<summary>deleteItemFulfillment</summary>

<div>

Deletes an item fulfillment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the item fulfillment, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteItemFulfillment("647");
```

</div>

</details>

#### Fulfillment Request

<details>
<summary>getFulfillmentRequest</summary>

<div>

Gets a fulfillment request.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the fulfillment request, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `FulfillmentRequest|netsuite:Error`

Sample code:

```ballerina
sales:FulfillmentRequest fulfillmentRequest = check salesClient->getFulfillmentRequest("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listFulfillmentRequests</summary>

<div>

Lists fulfillment requests. Each item carries the `id` and `links` of a fulfillment request.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listFulfillmentRequests('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createFulfillmentRequest</summary>

<div>

Creates a fulfillment request.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>FulfillmentRequest</code> | Yes | Fields of the fulfillment request. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createFulfillmentRequest({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/fulfillmentRequest/647"}
```

</div>

</details>

<details>
<summary>updateFulfillmentRequest</summary>

<div>

Updates the given fields of a fulfillment request.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the fulfillment request, or its external ID prefixed with `eid:`. |
| `payload` | <code>FulfillmentRequest</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateFulfillmentRequest("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertFulfillmentRequest</summary>

<div>

Creates the fulfillment request with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the fulfillment request, with or without the `eid:` prefix. |
| `payload` | <code>FulfillmentRequest</code> | Yes | Fields of the fulfillment request. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertFulfillmentRequest("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/fulfillmentRequest/647"}
```

</div>

</details>

<details>
<summary>deleteFulfillmentRequest</summary>

<div>

Deletes a fulfillment request.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the fulfillment request, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteFulfillmentRequest("647");
```

</div>

</details>

#### Invoice

<details>
<summary>getInvoice</summary>

<div>

Gets an invoice.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the invoice, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Invoice|netsuite:Error`

Sample code:

```ballerina
sales:Invoice invoice = check salesClient->getInvoice("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listInvoices</summary>

<div>

Lists invoices. Each item carries the `id` and `links` of an invoice.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listInvoices('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createInvoice</summary>

<div>

Creates an invoice.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Invoice</code> | Yes | Fields of the invoice. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createInvoice({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/invoice/647"}
```

</div>

</details>

<details>
<summary>updateInvoice</summary>

<div>

Updates the given fields of an invoice.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the invoice, or its external ID prefixed with `eid:`. |
| `payload` | <code>Invoice</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateInvoice("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertInvoice</summary>

<div>

Creates the invoice with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the invoice, with or without the `eid:` prefix. |
| `payload` | <code>Invoice</code> | Yes | Fields of the invoice. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertInvoice("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/invoice/647"}
```

</div>

</details>

<details>
<summary>deleteInvoice</summary>

<div>

Deletes an invoice.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the invoice, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteInvoice("647");
```

</div>

</details>

<details>
<summary>transformInvoiceToCreditMemo</summary>

<div>

Creates a credit memo from an invoice.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the invoice, or its external ID prefixed with `eid:`. |
| `payload` | <code>CreditMemo</code> | No | Fields to set on the new credit memo. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformInvoiceToCreditMemo("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/creditMemo/812"}
```

</div>

</details>

<details>
<summary>transformInvoiceToCustomerPayment</summary>

<div>

Creates a customer payment from an invoice.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the invoice, or its external ID prefixed with `eid:`. |
| `payload` | <code>CustomerPayment</code> | No | Fields to set on the new customer payment. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformInvoiceToCustomerPayment("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/customerPayment/812"}
```

</div>

</details>

<details>
<summary>transformInvoiceToReturnAuthorization</summary>

<div>

Creates a return authorization from an invoice.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the invoice, or its external ID prefixed with `eid:`. |
| `payload` | <code>ReturnAuthorization</code> | No | Fields to set on the new return authorization. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformInvoiceToReturnAuthorization("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/returnAuthorization/812"}
```

</div>

</details>

#### Cash Sale

<details>
<summary>getCashSale</summary>

<div>

Gets a cash sale.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the cash sale, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CashSale|netsuite:Error`

Sample code:

```ballerina
sales:CashSale cashSale = check salesClient->getCashSale("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCashSales</summary>

<div>

Lists cash sales. Each item carries the `id` and `links` of a cash sale.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listCashSales('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createCashSale</summary>

<div>

Creates a cash sale.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CashSale</code> | Yes | Fields of the cash sale. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createCashSale({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/cashSale/647"}
```

</div>

</details>

<details>
<summary>updateCashSale</summary>

<div>

Updates the given fields of a cash sale.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the cash sale, or its external ID prefixed with `eid:`. |
| `payload` | <code>CashSale</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateCashSale("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertCashSale</summary>

<div>

Creates the cash sale with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the cash sale, with or without the `eid:` prefix. |
| `payload` | <code>CashSale</code> | Yes | Fields of the cash sale. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertCashSale("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/cashSale/647"}
```

</div>

</details>

<details>
<summary>deleteCashSale</summary>

<div>

Deletes a cash sale.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the cash sale, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteCashSale("647");
```

</div>

</details>

<details>
<summary>transformCashSaleToCashRefund</summary>

<div>

Creates a cash refund from a cash sale.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the cash sale, or its external ID prefixed with `eid:`. |
| `payload` | <code>CashRefund</code> | No | Fields to set on the new cash refund. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformCashSaleToCashRefund("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/cashRefund/812"}
```

</div>

</details>

<details>
<summary>transformCashSaleToReturnAuthorization</summary>

<div>

Creates a return authorization from a cash sale.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the cash sale, or its external ID prefixed with `eid:`. |
| `payload` | <code>ReturnAuthorization</code> | No | Fields to set on the new return authorization. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformCashSaleToReturnAuthorization("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/returnAuthorization/812"}
```

</div>

</details>

#### Cash Refund

<details>
<summary>getCashRefund</summary>

<div>

Gets a cash refund.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the cash refund, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CashRefund|netsuite:Error`

Sample code:

```ballerina
sales:CashRefund cashRefund = check salesClient->getCashRefund("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCashRefunds</summary>

<div>

Lists cash refunds. Each item carries the `id` and `links` of a cash refund.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listCashRefunds('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createCashRefund</summary>

<div>

Creates a cash refund.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CashRefund</code> | Yes | Fields of the cash refund. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createCashRefund({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/cashRefund/647"}
```

</div>

</details>

<details>
<summary>updateCashRefund</summary>

<div>

Updates the given fields of a cash refund.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the cash refund, or its external ID prefixed with `eid:`. |
| `payload` | <code>CashRefund</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateCashRefund("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertCashRefund</summary>

<div>

Creates the cash refund with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the cash refund, with or without the `eid:` prefix. |
| `payload` | <code>CashRefund</code> | Yes | Fields of the cash refund. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertCashRefund("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/cashRefund/647"}
```

</div>

</details>

<details>
<summary>deleteCashRefund</summary>

<div>

Deletes a cash refund.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the cash refund, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteCashRefund("647");
```

</div>

</details>

<details>
<summary>transformCashRefundToCreditMemo</summary>

<div>

Creates a credit memo from a cash refund.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the cash refund, or its external ID prefixed with `eid:`. |
| `payload` | <code>CreditMemo</code> | No | Fields to set on the new credit memo. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformCashRefundToCreditMemo("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/creditMemo/812"}
```

</div>

</details>

#### Customer Payment

<details>
<summary>getCustomerPayment</summary>

<div>

Gets a customer payment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer payment, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CustomerPayment|netsuite:Error`

Sample code:

```ballerina
sales:CustomerPayment customerPayment = check salesClient->getCustomerPayment("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCustomerPayments</summary>

<div>

Lists customer payments. Each item carries the `id` and `links` of a customer payment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listCustomerPayments('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createCustomerPayment</summary>

<div>

Creates a customer payment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CustomerPayment</code> | Yes | Fields of the customer payment. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createCustomerPayment({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/customerPayment/647"}
```

</div>

</details>

<details>
<summary>updateCustomerPayment</summary>

<div>

Updates the given fields of a customer payment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer payment, or its external ID prefixed with `eid:`. |
| `payload` | <code>CustomerPayment</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateCustomerPayment("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertCustomerPayment</summary>

<div>

Creates the customer payment with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the customer payment, with or without the `eid:` prefix. |
| `payload` | <code>CustomerPayment</code> | Yes | Fields of the customer payment. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertCustomerPayment("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/customerPayment/647"}
```

</div>

</details>

<details>
<summary>deleteCustomerPayment</summary>

<div>

Deletes a customer payment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer payment, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteCustomerPayment("647");
```

</div>

</details>

<details>
<summary>transformCustomerPaymentToCustomerRefund</summary>

<div>

Creates a customer refund from a customer payment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer payment, or its external ID prefixed with `eid:`. |
| `payload` | <code>CustomerRefund</code> | No | Fields to set on the new customer refund. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformCustomerPaymentToCustomerRefund("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/customerRefund/812"}
```

</div>

</details>

#### Customer Deposit

<details>
<summary>getCustomerDeposit</summary>

<div>

Gets a customer deposit.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer deposit, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CustomerDeposit|netsuite:Error`

Sample code:

```ballerina
sales:CustomerDeposit customerDeposit = check salesClient->getCustomerDeposit("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCustomerDeposits</summary>

<div>

Lists customer deposits. Each item carries the `id` and `links` of a customer deposit.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listCustomerDeposits('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createCustomerDeposit</summary>

<div>

Creates a customer deposit.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CustomerDeposit</code> | Yes | Fields of the customer deposit. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createCustomerDeposit({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/customerDeposit/647"}
```

</div>

</details>

<details>
<summary>updateCustomerDeposit</summary>

<div>

Updates the given fields of a customer deposit.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer deposit, or its external ID prefixed with `eid:`. |
| `payload` | <code>CustomerDeposit</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateCustomerDeposit("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertCustomerDeposit</summary>

<div>

Creates the customer deposit with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the customer deposit, with or without the `eid:` prefix. |
| `payload` | <code>CustomerDeposit</code> | Yes | Fields of the customer deposit. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertCustomerDeposit("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/customerDeposit/647"}
```

</div>

</details>

<details>
<summary>deleteCustomerDeposit</summary>

<div>

Deletes a customer deposit.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer deposit, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteCustomerDeposit("647");
```

</div>

</details>

<details>
<summary>transformCustomerDepositToCustomerRefund</summary>

<div>

Creates a customer refund from a customer deposit.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer deposit, or its external ID prefixed with `eid:`. |
| `payload` | <code>CustomerRefund</code> | No | Fields to set on the new customer refund. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformCustomerDepositToCustomerRefund("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/customerRefund/812"}
```

</div>

</details>

<details>
<summary>transformCustomerDepositToDepositApplication</summary>

<div>

Creates a deposit application from a customer deposit.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer deposit, or its external ID prefixed with `eid:`. |
| `payload` | <code>DepositApplication</code> | No | Fields to set on the new deposit application. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformCustomerDepositToDepositApplication("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/depositApplication/812"}
```

</div>

</details>

#### Deposit Application

<details>
<summary>getDepositApplication</summary>

<div>

Gets a deposit application.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the deposit application, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `DepositApplication|netsuite:Error`

Sample code:

```ballerina
sales:DepositApplication depositApplication = check salesClient->getDepositApplication("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listDepositApplications</summary>

<div>

Lists deposit applications. Each item carries the `id` and `links` of a deposit application.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listDepositApplications('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>updateDepositApplication</summary>

<div>

Updates the given fields of a deposit application.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the deposit application, or its external ID prefixed with `eid:`. |
| `payload` | <code>DepositApplication</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateDepositApplication("647", {});
```

</div>

</details>

<details>
<summary>deleteDepositApplication</summary>

<div>

Deletes a deposit application.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the deposit application, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteDepositApplication("647");
```

</div>

</details>

#### Customer Refund

<details>
<summary>getCustomerRefund</summary>

<div>

Gets a customer refund.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer refund, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CustomerRefund|netsuite:Error`

Sample code:

```ballerina
sales:CustomerRefund customerRefund = check salesClient->getCustomerRefund("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCustomerRefunds</summary>

<div>

Lists customer refunds. Each item carries the `id` and `links` of a customer refund.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listCustomerRefunds('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createCustomerRefund</summary>

<div>

Creates a customer refund.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CustomerRefund</code> | Yes | Fields of the customer refund. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createCustomerRefund({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/customerRefund/647"}
```

</div>

</details>

<details>
<summary>updateCustomerRefund</summary>

<div>

Updates the given fields of a customer refund.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer refund, or its external ID prefixed with `eid:`. |
| `payload` | <code>CustomerRefund</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateCustomerRefund("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertCustomerRefund</summary>

<div>

Creates the customer refund with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the customer refund, with or without the `eid:` prefix. |
| `payload` | <code>CustomerRefund</code> | Yes | Fields of the customer refund. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertCustomerRefund("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/customerRefund/647"}
```

</div>

</details>

<details>
<summary>deleteCustomerRefund</summary>

<div>

Deletes a customer refund.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer refund, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteCustomerRefund("647");
```

</div>

</details>

#### Credit Memo

<details>
<summary>getCreditMemo</summary>

<div>

Gets a credit memo.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the credit memo, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CreditMemo|netsuite:Error`

Sample code:

```ballerina
sales:CreditMemo creditMemo = check salesClient->getCreditMemo("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCreditMemos</summary>

<div>

Lists credit memos. Each item carries the `id` and `links` of a credit memo.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listCreditMemos('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createCreditMemo</summary>

<div>

Creates a credit memo.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreditMemo</code> | Yes | Fields of the credit memo. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createCreditMemo({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/creditMemo/647"}
```

</div>

</details>

<details>
<summary>updateCreditMemo</summary>

<div>

Updates the given fields of a credit memo.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the credit memo, or its external ID prefixed with `eid:`. |
| `payload` | <code>CreditMemo</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateCreditMemo("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertCreditMemo</summary>

<div>

Creates the credit memo with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the credit memo, with or without the `eid:` prefix. |
| `payload` | <code>CreditMemo</code> | Yes | Fields of the credit memo. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertCreditMemo("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/creditMemo/647"}
```

</div>

</details>

<details>
<summary>deleteCreditMemo</summary>

<div>

Deletes a credit memo.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the credit memo, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteCreditMemo("647");
```

</div>

</details>

<details>
<summary>transformCreditMemoToCustomerRefund</summary>

<div>

Creates a customer refund from a credit memo.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the credit memo, or its external ID prefixed with `eid:`. |
| `payload` | <code>CustomerRefund</code> | No | Fields to set on the new customer refund. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformCreditMemoToCustomerRefund("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/customerRefund/812"}
```

</div>

</details>

#### Return Authorization

<details>
<summary>getReturnAuthorization</summary>

<div>

Gets a return authorization.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the return authorization, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `ReturnAuthorization|netsuite:Error`

Sample code:

```ballerina
sales:ReturnAuthorization returnAuthorization = check salesClient->getReturnAuthorization("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listReturnAuthorizations</summary>

<div>

Lists return authorizations. Each item carries the `id` and `links` of a return authorization.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listReturnAuthorizations('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createReturnAuthorization</summary>

<div>

Creates a return authorization.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ReturnAuthorization</code> | Yes | Fields of the return authorization. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createReturnAuthorization({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/returnAuthorization/647"}
```

</div>

</details>

<details>
<summary>updateReturnAuthorization</summary>

<div>

Updates the given fields of a return authorization.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the return authorization, or its external ID prefixed with `eid:`. |
| `payload` | <code>ReturnAuthorization</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateReturnAuthorization("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertReturnAuthorization</summary>

<div>

Creates the return authorization with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the return authorization, with or without the `eid:` prefix. |
| `payload` | <code>ReturnAuthorization</code> | Yes | Fields of the return authorization. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertReturnAuthorization("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/returnAuthorization/647"}
```

</div>

</details>

<details>
<summary>deleteReturnAuthorization</summary>

<div>

Deletes a return authorization.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the return authorization, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteReturnAuthorization("647");
```

</div>

</details>

<details>
<summary>transformReturnAuthorizationToCashRefund</summary>

<div>

Creates a cash refund from a return authorization.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the return authorization, or its external ID prefixed with `eid:`. |
| `payload` | <code>CashRefund</code> | No | Fields to set on the new cash refund. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformReturnAuthorizationToCashRefund("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/cashRefund/812"}
```

</div>

</details>

<details>
<summary>transformReturnAuthorizationToCreditMemo</summary>

<div>

Creates a credit memo from a return authorization.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the return authorization, or its external ID prefixed with `eid:`. |
| `payload` | <code>CreditMemo</code> | No | Fields to set on the new credit memo. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformReturnAuthorizationToCreditMemo("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/creditMemo/812"}
```

</div>

</details>

<details>
<summary>transformReturnAuthorizationToItemReceipt</summary>

<div>

Creates an item receipt from a return authorization.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the return authorization, or its external ID prefixed with `eid:`. |
| `payload` | <code>ItemReceipt</code> | No | Fields to set on the new item receipt. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check salesClient->transformReturnAuthorizationToItemReceipt("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/itemReceipt/812"}
```

</div>

</details>

#### Customer Category

<details>
<summary>getCustomerCategory</summary>

<div>

Gets a customer category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer category, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CustomerCategory|netsuite:Error`

Sample code:

```ballerina
sales:CustomerCategory customerCategory = check salesClient->getCustomerCategory("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCustomerCategories</summary>

<div>

Lists customer categories. Each item carries the `id` and `links` of a customer category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listCustomerCategories('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createCustomerCategory</summary>

<div>

Creates a customer category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CustomerCategory</code> | Yes | Fields of the customer category. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createCustomerCategory({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/customerCategory/647"}
```

</div>

</details>

<details>
<summary>updateCustomerCategory</summary>

<div>

Updates the given fields of a customer category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer category, or its external ID prefixed with `eid:`. |
| `payload` | <code>CustomerCategory</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateCustomerCategory("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertCustomerCategory</summary>

<div>

Creates the customer category with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the customer category, with or without the `eid:` prefix. |
| `payload` | <code>CustomerCategory</code> | Yes | Fields of the customer category. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertCustomerCategory("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/customerCategory/647"}
```

</div>

</details>

<details>
<summary>deleteCustomerCategory</summary>

<div>

Deletes a customer category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer category, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteCustomerCategory("647");
```

</div>

</details>

#### Customer Status

<details>
<summary>getCustomerStatus</summary>

<div>

Gets a customer status.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer status, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CustomerStatus|netsuite:Error`

Sample code:

```ballerina
sales:CustomerStatus customerStatus = check salesClient->getCustomerStatus("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCustomerStatuses</summary>

<div>

Lists customer statuses. Each item carries the `id` and `links` of a customer status.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listCustomerStatuses('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createCustomerStatus</summary>

<div>

Creates a customer status.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CustomerStatus</code> | Yes | Fields of the customer status. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createCustomerStatus({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/customerStatus/647"}
```

</div>

</details>

<details>
<summary>updateCustomerStatus</summary>

<div>

Updates the given fields of a customer status.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer status, or its external ID prefixed with `eid:`. |
| `payload` | <code>CustomerStatus</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateCustomerStatus("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertCustomerStatus</summary>

<div>

Creates the customer status with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the customer status, with or without the `eid:` prefix. |
| `payload` | <code>CustomerStatus</code> | Yes | Fields of the customer status. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertCustomerStatus("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/customerStatus/647"}
```

</div>

</details>

<details>
<summary>deleteCustomerStatus</summary>

<div>

Deletes a customer status.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer status, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteCustomerStatus("647");
```

</div>

</details>

#### Customer Message

<details>
<summary>getCustomerMessage</summary>

<div>

Gets a customer message.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer message, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CustomerMessage|netsuite:Error`

Sample code:

```ballerina
sales:CustomerMessage customerMessage = check salesClient->getCustomerMessage("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCustomerMessages</summary>

<div>

Lists customer messages. Each item carries the `id` and `links` of a customer message.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listCustomerMessages('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createCustomerMessage</summary>

<div>

Creates a customer message.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CustomerMessage</code> | Yes | Fields of the customer message. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createCustomerMessage({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/customerMessage/647"}
```

</div>

</details>

<details>
<summary>updateCustomerMessage</summary>

<div>

Updates the given fields of a customer message.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer message, or its external ID prefixed with `eid:`. |
| `payload` | <code>CustomerMessage</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateCustomerMessage("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertCustomerMessage</summary>

<div>

Creates the customer message with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the customer message, with or without the `eid:` prefix. |
| `payload` | <code>CustomerMessage</code> | Yes | Fields of the customer message. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertCustomerMessage("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/customerMessage/647"}
```

</div>

</details>

<details>
<summary>deleteCustomerMessage</summary>

<div>

Deletes a customer message.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer message, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteCustomerMessage("647");
```

</div>

</details>

#### Customer Subsidiary Relationship

<details>
<summary>getCustomerSubsidiaryRelationship</summary>

<div>

Gets a customer subsidiary relationship.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer subsidiary relationship, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CustomerSubsidiaryRelationship|netsuite:Error`

Sample code:

```ballerina
sales:CustomerSubsidiaryRelationship customerSubsidiaryRelationship = check salesClient->getCustomerSubsidiaryRelationship("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCustomerSubsidiaryRelationships</summary>

<div>

Lists customer subsidiary relationships. Each item carries the `id` and `links` of a customer subsidiary relationship.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listCustomerSubsidiaryRelationships('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createCustomerSubsidiaryRelationship</summary>

<div>

Creates a customer subsidiary relationship.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CustomerSubsidiaryRelationship</code> | Yes | Fields of the customer subsidiary relationship. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createCustomerSubsidiaryRelationship({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/customerSubsidiaryRelationship/647"}
```

</div>

</details>

<details>
<summary>updateCustomerSubsidiaryRelationship</summary>

<div>

Updates the given fields of a customer subsidiary relationship.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer subsidiary relationship, or its external ID prefixed with `eid:`. |
| `payload` | <code>CustomerSubsidiaryRelationship</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateCustomerSubsidiaryRelationship("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertCustomerSubsidiaryRelationship</summary>

<div>

Creates the customer subsidiary relationship with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the customer subsidiary relationship, with or without the `eid:` prefix. |
| `payload` | <code>CustomerSubsidiaryRelationship</code> | Yes | Fields of the customer subsidiary relationship. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertCustomerSubsidiaryRelationship("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/customerSubsidiaryRelationship/647"}
```

</div>

</details>

<details>
<summary>deleteCustomerSubsidiaryRelationship</summary>

<div>

Deletes a customer subsidiary relationship.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer subsidiary relationship, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteCustomerSubsidiaryRelationship("647");
```

</div>

</details>

#### Customer Health Overview

<details>
<summary>getCustomerHealthOverview</summary>

<div>

Gets a customer health overview.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer health overview, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CustomerHealthOverview|netsuite:Error`

Sample code:

```ballerina
sales:CustomerHealthOverview customerHealthOverview = check salesClient->getCustomerHealthOverview("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCustomerHealthOverviews</summary>

<div>

Lists customer health overviews. Each item carries the `id` and `links` of a customer health overview.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listCustomerHealthOverviews('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>updateCustomerHealthOverview</summary>

<div>

Updates the given fields of a customer health overview.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer health overview, or its external ID prefixed with `eid:`. |
| `payload` | <code>CustomerHealthOverview</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateCustomerHealthOverview("647", {});
```

</div>

</details>

<details>
<summary>upsertCustomerHealthOverview</summary>

<div>

Creates the customer health overview with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the customer health overview, with or without the `eid:` prefix. |
| `payload` | <code>CustomerHealthOverview</code> | Yes | Fields of the customer health overview. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertCustomerHealthOverview("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/customerHealthOverview/647"}
```

</div>

</details>

#### Customer Health Score

<details>
<summary>getCustomerHealthScore</summary>

<div>

Gets a customer health score.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer health score, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CustomerHealthScore|netsuite:Error`

Sample code:

```ballerina
sales:CustomerHealthScore customerHealthScore = check salesClient->getCustomerHealthScore("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCustomerHealthScores</summary>

<div>

Lists customer health scores. Each item carries the `id` and `links` of a customer health score.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listCustomerHealthScores('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>updateCustomerHealthScore</summary>

<div>

Updates the given fields of a customer health score.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the customer health score, or its external ID prefixed with `eid:`. |
| `payload` | <code>CustomerHealthScore</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateCustomerHealthScore("647", {});
```

</div>

</details>

<details>
<summary>upsertCustomerHealthScore</summary>

<div>

Creates the customer health score with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the customer health score, with or without the `eid:` prefix. |
| `payload` | <code>CustomerHealthScore</code> | Yes | Fields of the customer health score. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertCustomerHealthScore("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/customerHealthScore/647"}
```

</div>

</details>

#### Contact Category

<details>
<summary>getContactCategory</summary>

<div>

Gets a contact category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the contact category, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `ContactCategory|netsuite:Error`

Sample code:

```ballerina
sales:ContactCategory contactCategory = check salesClient->getContactCategory("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listContactCategories</summary>

<div>

Lists contact categories. Each item carries the `id` and `links` of a contact category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listContactCategories('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createContactCategory</summary>

<div>

Creates a contact category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ContactCategory</code> | Yes | Fields of the contact category. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createContactCategory({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/contactCategory/647"}
```

</div>

</details>

<details>
<summary>updateContactCategory</summary>

<div>

Updates the given fields of a contact category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the contact category, or its external ID prefixed with `eid:`. |
| `payload` | <code>ContactCategory</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateContactCategory("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertContactCategory</summary>

<div>

Creates the contact category with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the contact category, with or without the `eid:` prefix. |
| `payload` | <code>ContactCategory</code> | Yes | Fields of the contact category. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertContactCategory("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/contactCategory/647"}
```

</div>

</details>

<details>
<summary>deleteContactCategory</summary>

<div>

Deletes a contact category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the contact category, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteContactCategory("647");
```

</div>

</details>

#### Contact Role

<details>
<summary>getContactRole</summary>

<div>

Gets a contact role.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the contact role, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `ContactRole|netsuite:Error`

Sample code:

```ballerina
sales:ContactRole contactRole = check salesClient->getContactRole("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listContactRoles</summary>

<div>

Lists contact roles. Each item carries the `id` and `links` of a contact role.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listContactRoles('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createContactRole</summary>

<div>

Creates a contact role.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ContactRole</code> | Yes | Fields of the contact role. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createContactRole({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/contactRole/647"}
```

</div>

</details>

<details>
<summary>updateContactRole</summary>

<div>

Updates the given fields of a contact role.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the contact role, or its external ID prefixed with `eid:`. |
| `payload` | <code>ContactRole</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateContactRole("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertContactRole</summary>

<div>

Creates the contact role with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the contact role, with or without the `eid:` prefix. |
| `payload` | <code>ContactRole</code> | Yes | Fields of the contact role. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertContactRole("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/contactRole/647"}
```

</div>

</details>

<details>
<summary>deleteContactRole</summary>

<div>

Deletes a contact role.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the contact role, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteContactRole("647");
```

</div>

</details>

#### Partner

<details>
<summary>getPartner</summary>

<div>

Gets a partner.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the partner, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Partner|netsuite:Error`

Sample code:

```ballerina
sales:Partner partner = check salesClient->getPartner("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listPartners</summary>

<div>

Lists partners. Each item carries the `id` and `links` of a partner.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listPartners('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createPartner</summary>

<div>

Creates a partner.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Partner</code> | Yes | Fields of the partner. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createPartner({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/partner/647"}
```

</div>

</details>

<details>
<summary>updatePartner</summary>

<div>

Updates the given fields of a partner.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the partner, or its external ID prefixed with `eid:`. |
| `payload` | <code>Partner</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updatePartner("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertPartner</summary>

<div>

Creates the partner with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the partner, with or without the `eid:` prefix. |
| `payload` | <code>Partner</code> | Yes | Fields of the partner. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertPartner("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/partner/647"}
```

</div>

</details>

<details>
<summary>deletePartner</summary>

<div>

Deletes a partner.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the partner, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deletePartner("647");
```

</div>

</details>

#### Partner Category

<details>
<summary>getPartnerCategory</summary>

<div>

Gets a partner category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the partner category, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `PartnerCategory|netsuite:Error`

Sample code:

```ballerina
sales:PartnerCategory partnerCategory = check salesClient->getPartnerCategory("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listPartnerCategories</summary>

<div>

Lists partner categories. Each item carries the `id` and `links` of a partner category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listPartnerCategories('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createPartnerCategory</summary>

<div>

Creates a partner category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PartnerCategory</code> | Yes | Fields of the partner category. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createPartnerCategory({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/partnerCategory/647"}
```

</div>

</details>

<details>
<summary>updatePartnerCategory</summary>

<div>

Updates the given fields of a partner category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the partner category, or its external ID prefixed with `eid:`. |
| `payload` | <code>PartnerCategory</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updatePartnerCategory("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertPartnerCategory</summary>

<div>

Creates the partner category with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the partner category, with or without the `eid:` prefix. |
| `payload` | <code>PartnerCategory</code> | Yes | Fields of the partner category. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertPartnerCategory("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/partnerCategory/647"}
```

</div>

</details>

<details>
<summary>deletePartnerCategory</summary>

<div>

Deletes a partner category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the partner category, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deletePartnerCategory("647");
```

</div>

</details>

#### Competitor

<details>
<summary>getCompetitor</summary>

<div>

Gets a competitor.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the competitor, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Competitor|netsuite:Error`

Sample code:

```ballerina
sales:Competitor competitor = check salesClient->getCompetitor("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCompetitors</summary>

<div>

Lists competitors. Each item carries the `id` and `links` of a competitor.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listCompetitors('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createCompetitor</summary>

<div>

Creates a competitor.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Competitor</code> | Yes | Fields of the competitor. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createCompetitor({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/competitor/647"}
```

</div>

</details>

<details>
<summary>updateCompetitor</summary>

<div>

Updates the given fields of a competitor.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the competitor, or its external ID prefixed with `eid:`. |
| `payload` | <code>Competitor</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateCompetitor("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertCompetitor</summary>

<div>

Creates the competitor with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the competitor, with or without the `eid:` prefix. |
| `payload` | <code>Competitor</code> | Yes | Fields of the competitor. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertCompetitor("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/competitor/647"}
```

</div>

</details>

<details>
<summary>deleteCompetitor</summary>

<div>

Deletes a competitor.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the competitor, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteCompetitor("647");
```

</div>

</details>

#### Lead Source

<details>
<summary>getLeadSource</summary>

<div>

Gets a lead source.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the lead source, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `LeadSource|netsuite:Error`

Sample code:

```ballerina
sales:LeadSource leadSource = check salesClient->getLeadSource("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listLeadSources</summary>

<div>

Lists lead sources. Each item carries the `id` and `links` of a lead source.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listLeadSources('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createLeadSource</summary>

<div>

Creates a lead source.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>LeadSource</code> | Yes | Fields of the lead source. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createLeadSource({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/leadSource/647"}
```

</div>

</details>

<details>
<summary>updateLeadSource</summary>

<div>

Updates the given fields of a lead source.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the lead source, or its external ID prefixed with `eid:`. |
| `payload` | <code>LeadSource</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateLeadSource("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertLeadSource</summary>

<div>

Creates the lead source with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the lead source, with or without the `eid:` prefix. |
| `payload` | <code>LeadSource</code> | Yes | Fields of the lead source. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertLeadSource("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/leadSource/647"}
```

</div>

</details>

<details>
<summary>deleteLeadSource</summary>

<div>

Deletes a lead source.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the lead source, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteLeadSource("647");
```

</div>

</details>

#### Sales Role

<details>
<summary>getSalesRole</summary>

<div>

Gets a sales role.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the sales role, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `SalesRole|netsuite:Error`

Sample code:

```ballerina
sales:SalesRole salesRole = check salesClient->getSalesRole("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listSalesRoles</summary>

<div>

Lists sales roles. Each item carries the `id` and `links` of a sales role.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listSalesRoles('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createSalesRole</summary>

<div>

Creates a sales role.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SalesRole</code> | Yes | Fields of the sales role. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createSalesRole({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/salesRole/647"}
```

</div>

</details>

<details>
<summary>updateSalesRole</summary>

<div>

Updates the given fields of a sales role.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the sales role, or its external ID prefixed with `eid:`. |
| `payload` | <code>SalesRole</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateSalesRole("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertSalesRole</summary>

<div>

Creates the sales role with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the sales role, with or without the `eid:` prefix. |
| `payload` | <code>SalesRole</code> | Yes | Fields of the sales role. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertSalesRole("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/salesRole/647"}
```

</div>

</details>

<details>
<summary>deleteSalesRole</summary>

<div>

Deletes a sales role.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the sales role, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteSalesRole("647");
```

</div>

</details>

#### Win Loss Reason

<details>
<summary>getWinLossReason</summary>

<div>

Gets a win loss reason.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the win loss reason, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `WinLossReason|netsuite:Error`

Sample code:

```ballerina
sales:WinLossReason winLossReason = check salesClient->getWinLossReason("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listWinLossReasons</summary>

<div>

Lists win loss reasons. Each item carries the `id` and `links` of a win loss reason.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listWinLossReasons('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createWinLossReason</summary>

<div>

Creates a win loss reason.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>WinLossReason</code> | Yes | Fields of the win loss reason. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createWinLossReason({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/winLossReason/647"}
```

</div>

</details>

<details>
<summary>updateWinLossReason</summary>

<div>

Updates the given fields of a win loss reason.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the win loss reason, or its external ID prefixed with `eid:`. |
| `payload` | <code>WinLossReason</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateWinLossReason("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertWinLossReason</summary>

<div>

Creates the win loss reason with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the win loss reason, with or without the `eid:` prefix. |
| `payload` | <code>WinLossReason</code> | Yes | Fields of the win loss reason. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertWinLossReason("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/winLossReason/647"}
```

</div>

</details>

<details>
<summary>deleteWinLossReason</summary>

<div>

Deletes a win loss reason.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the win loss reason, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteWinLossReason("647");
```

</div>

</details>

#### Promotion Code

<details>
<summary>getPromotionCode</summary>

<div>

Gets a promotion code.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the promotion code, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `PromotionCode|netsuite:Error`

Sample code:

```ballerina
sales:PromotionCode promotionCode = check salesClient->getPromotionCode("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listPromotionCodes</summary>

<div>

Lists promotion codes. Each item carries the `id` and `links` of a promotion code.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listPromotionCodes('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createPromotionCode</summary>

<div>

Creates a promotion code.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PromotionCode</code> | Yes | Fields of the promotion code. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createPromotionCode({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/promotionCode/647"}
```

</div>

</details>

<details>
<summary>updatePromotionCode</summary>

<div>

Updates the given fields of a promotion code.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the promotion code, or its external ID prefixed with `eid:`. |
| `payload` | <code>PromotionCode</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updatePromotionCode("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertPromotionCode</summary>

<div>

Creates the promotion code with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the promotion code, with or without the `eid:` prefix. |
| `payload` | <code>PromotionCode</code> | Yes | Fields of the promotion code. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertPromotionCode("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/promotionCode/647"}
```

</div>

</details>

<details>
<summary>deletePromotionCode</summary>

<div>

Deletes a promotion code.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the promotion code, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deletePromotionCode("647");
```

</div>

</details>

#### Coupon Code

<details>
<summary>getCouponCode</summary>

<div>

Gets a coupon code.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the coupon code, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CouponCode|netsuite:Error`

Sample code:

```ballerina
sales:CouponCode couponCode = check salesClient->getCouponCode("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCouponCodes</summary>

<div>

Lists coupon codes. Each item carries the `id` and `links` of a coupon code.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listCouponCodes('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createCouponCode</summary>

<div>

Creates a coupon code.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CouponCode</code> | Yes | Fields of the coupon code. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createCouponCode({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/couponCode/647"}
```

</div>

</details>

<details>
<summary>updateCouponCode</summary>

<div>

Updates the given fields of a coupon code.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the coupon code, or its external ID prefixed with `eid:`. |
| `payload` | <code>CouponCode</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateCouponCode("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertCouponCode</summary>

<div>

Creates the coupon code with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the coupon code, with or without the `eid:` prefix. |
| `payload` | <code>CouponCode</code> | Yes | Fields of the coupon code. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertCouponCode("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/couponCode/647"}
```

</div>

</details>

<details>
<summary>deleteCouponCode</summary>

<div>

Deletes a coupon code.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the coupon code, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteCouponCode("647");
```

</div>

</details>

#### Sales Price Rule

<details>
<summary>getSalesPriceRule</summary>

<div>

Gets a sales price rule.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the sales price rule, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `SalesPriceRule|netsuite:Error`

Sample code:

```ballerina
sales:SalesPriceRule salesPriceRule = check salesClient->getSalesPriceRule("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listSalesPriceRules</summary>

<div>

Lists sales price rules. Each item carries the `id` and `links` of a sales price rule.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listSalesPriceRules('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createSalesPriceRule</summary>

<div>

Creates a sales price rule.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SalesPriceRule</code> | Yes | Fields of the sales price rule. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createSalesPriceRule({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/salesPriceRule/647"}
```

</div>

</details>

<details>
<summary>updateSalesPriceRule</summary>

<div>

Updates the given fields of a sales price rule.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the sales price rule, or its external ID prefixed with `eid:`. |
| `payload` | <code>SalesPriceRule</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateSalesPriceRule("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertSalesPriceRule</summary>

<div>

Creates the sales price rule with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the sales price rule, with or without the `eid:` prefix. |
| `payload` | <code>SalesPriceRule</code> | Yes | Fields of the sales price rule. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertSalesPriceRule("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/salesPriceRule/647"}
```

</div>

</details>

<details>
<summary>deleteSalesPriceRule</summary>

<div>

Deletes a sales price rule.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the sales price rule, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteSalesPriceRule("647");
```

</div>

</details>

#### Sales Price Rule Entry

<details>
<summary>getSalesPriceRuleEntry</summary>

<div>

Gets a sales price rule entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the sales price rule entry, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `SalesPriceRuleEntry|netsuite:Error`

Sample code:

```ballerina
sales:SalesPriceRuleEntry salesPriceRuleEntry = check salesClient->getSalesPriceRuleEntry("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listSalesPriceRuleEntries</summary>

<div>

Lists sales price rule entries. Each item carries the `id` and `links` of a sales price rule entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check salesClient->listSalesPriceRuleEntries('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createSalesPriceRuleEntry</summary>

<div>

Creates a sales price rule entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SalesPriceRuleEntry</code> | Yes | Fields of the sales price rule entry. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check salesClient->createSalesPriceRuleEntry({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/salesPriceRuleEntry/647"}
```

</div>

</details>

<details>
<summary>updateSalesPriceRuleEntry</summary>

<div>

Updates the given fields of a sales price rule entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the sales price rule entry, or its external ID prefixed with `eid:`. |
| `payload` | <code>SalesPriceRuleEntry</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->updateSalesPriceRuleEntry("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertSalesPriceRuleEntry</summary>

<div>

Creates the sales price rule entry with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the sales price rule entry, with or without the `eid:` prefix. |
| `payload` | <code>SalesPriceRuleEntry</code> | Yes | Fields of the sales price rule entry. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check salesClient->upsertSalesPriceRuleEntry("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/salesPriceRuleEntry/647"}
```

</div>

</details>

<details>
<summary>deleteSalesPriceRuleEntry</summary>

<div>

Deletes a sales price rule entry.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the sales price rule entry, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check salesClient->deleteSalesPriceRuleEntry("647");
```

</div>

</details>

