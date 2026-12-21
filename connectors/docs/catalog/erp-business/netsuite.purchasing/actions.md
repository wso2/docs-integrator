---
title: Actions
---

# Actions

The Oracle NetSuite Purchasing connector provides the client. It is built on the Oracle NetSuite connector, whose types it uses for the configuration, the options and the errors.

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Typed operations for the Purchasing records of Oracle NetSuite: vendors, purchase orders, receipts, vendor bills, payments, credits and returns. |

---

## Client

Typed operations for the Purchasing records of Oracle NetSuite: vendors, purchase orders, receipts, vendor bills, payments, credits and returns.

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
import ballerinax/netsuite.purchasing;

configurable string accountId = ?;
configurable string clientId = ?;
configurable string certificateId = ?;
configurable string privateKeyPath = ?;

purchasing:Client purchasingClient = check new ({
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

#### Vendor

<details>
<summary>getVendor</summary>

Gets a vendor.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Vendor|netsuite:Error`

Sample code:

```ballerina
purchasing:Vendor vendor = check purchasingClient->getVendor("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listVendors</summary>

Lists vendors. Each item carries the `id` and `links` of a vendor.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check purchasingClient->listVendors('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createVendor</summary>

Creates a vendor.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Vendor</code> | Yes | Fields of the vendor. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check purchasingClient->createVendor({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendor/647"}
```

</details>

<details>
<summary>updateVendor</summary>

Updates the given fields of a vendor.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor, or its external ID prefixed with `eid:`. |
| `payload` | <code>Vendor</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->updateVendor("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertVendor</summary>

Creates the vendor with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the vendor, with or without the `eid:` prefix. |
| `payload` | <code>Vendor</code> | Yes | Fields of the vendor. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check purchasingClient->upsertVendor("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendor/647"}
```

</details>

<details>
<summary>deleteVendor</summary>

Deletes a vendor.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->deleteVendor("647");
```

</details>

<details>
<summary>transformVendorToCustomer</summary>

Creates a customer from a vendor.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor, or its external ID prefixed with `eid:`. |
| `payload` | <code>Customer</code> | No | Fields to set on the new customer. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check purchasingClient->transformVendorToCustomer("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/customer/812"}
```

</details>

<details>
<summary>transformVendorToPurchaseOrder</summary>

Creates a purchase order from a vendor.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor, or its external ID prefixed with `eid:`. |
| `payload` | <code>PurchaseOrder</code> | No | Fields to set on the new purchase order. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check purchasingClient->transformVendorToPurchaseOrder("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/purchaseOrder/812"}
```

</details>

<details>
<summary>transformVendorToVendorBill</summary>

Creates a vendor bill from a vendor.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor, or its external ID prefixed with `eid:`. |
| `payload` | <code>VendorBill</code> | No | Fields to set on the new vendor bill. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check purchasingClient->transformVendorToVendorBill("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendorBill/812"}
```

</details>

<details>
<summary>transformVendorToVendorPayment</summary>

Creates a vendor payment from a vendor.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor, or its external ID prefixed with `eid:`. |
| `payload` | <code>VendorPayment</code> | No | Fields to set on the new vendor payment. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check purchasingClient->transformVendorToVendorPayment("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendorPayment/812"}
```

</details>

#### Vendor Category

<details>
<summary>getVendorCategory</summary>

Gets a vendor category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor category, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `VendorCategory|netsuite:Error`

Sample code:

```ballerina
purchasing:VendorCategory vendorCategory = check purchasingClient->getVendorCategory("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listVendorCategories</summary>

Lists vendor categories. Each item carries the `id` and `links` of a vendor category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check purchasingClient->listVendorCategories('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createVendorCategory</summary>

Creates a vendor category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>VendorCategory</code> | Yes | Fields of the vendor category. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check purchasingClient->createVendorCategory({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendorCategory/647"}
```

</details>

<details>
<summary>updateVendorCategory</summary>

Updates the given fields of a vendor category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor category, or its external ID prefixed with `eid:`. |
| `payload` | <code>VendorCategory</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->updateVendorCategory("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertVendorCategory</summary>

Creates the vendor category with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the vendor category, with or without the `eid:` prefix. |
| `payload` | <code>VendorCategory</code> | Yes | Fields of the vendor category. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check purchasingClient->upsertVendorCategory("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendorCategory/647"}
```

</details>

<details>
<summary>deleteVendorCategory</summary>

Deletes a vendor category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor category, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->deleteVendorCategory("647");
```

</details>

#### Vendor Subsidiary Relationship

<details>
<summary>getVendorSubsidiaryRelationship</summary>

Gets a vendor subsidiary relationship.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor subsidiary relationship, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `VendorSubsidiaryRelationship|netsuite:Error`

Sample code:

```ballerina
purchasing:VendorSubsidiaryRelationship vendorSubsidiaryRelationship = check purchasingClient->getVendorSubsidiaryRelationship("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listVendorSubsidiaryRelationships</summary>

Lists vendor subsidiary relationships. Each item carries the `id` and `links` of a vendor subsidiary relationship.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check purchasingClient->listVendorSubsidiaryRelationships('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createVendorSubsidiaryRelationship</summary>

Creates a vendor subsidiary relationship.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>VendorSubsidiaryRelationship</code> | Yes | Fields of the vendor subsidiary relationship. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check purchasingClient->createVendorSubsidiaryRelationship({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendorSubsidiaryRelationship/647"}
```

</details>

<details>
<summary>updateVendorSubsidiaryRelationship</summary>

Updates the given fields of a vendor subsidiary relationship.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor subsidiary relationship, or its external ID prefixed with `eid:`. |
| `payload` | <code>VendorSubsidiaryRelationship</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->updateVendorSubsidiaryRelationship("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertVendorSubsidiaryRelationship</summary>

Creates the vendor subsidiary relationship with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the vendor subsidiary relationship, with or without the `eid:` prefix. |
| `payload` | <code>VendorSubsidiaryRelationship</code> | Yes | Fields of the vendor subsidiary relationship. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check purchasingClient->upsertVendorSubsidiaryRelationship("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendorSubsidiaryRelationship/647"}
```

</details>

<details>
<summary>deleteVendorSubsidiaryRelationship</summary>

Deletes a vendor subsidiary relationship.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor subsidiary relationship, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->deleteVendorSubsidiaryRelationship("647");
```

</details>

#### Purchase Requisition

<details>
<summary>getPurchaseRequisition</summary>

Gets a purchase requisition.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the purchase requisition, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `PurchaseRequisition|netsuite:Error`

Sample code:

```ballerina
purchasing:PurchaseRequisition purchaseRequisition = check purchasingClient->getPurchaseRequisition("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listPurchaseRequisitions</summary>

Lists purchase requisitions. Each item carries the `id` and `links` of a purchase requisition.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check purchasingClient->listPurchaseRequisitions('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createPurchaseRequisition</summary>

Creates a purchase requisition.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PurchaseRequisition</code> | Yes | Fields of the purchase requisition. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check purchasingClient->createPurchaseRequisition({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/purchaseRequisition/647"}
```

</details>

<details>
<summary>updatePurchaseRequisition</summary>

Updates the given fields of a purchase requisition.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the purchase requisition, or its external ID prefixed with `eid:`. |
| `payload` | <code>PurchaseRequisition</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->updatePurchaseRequisition("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertPurchaseRequisition</summary>

Creates the purchase requisition with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the purchase requisition, with or without the `eid:` prefix. |
| `payload` | <code>PurchaseRequisition</code> | Yes | Fields of the purchase requisition. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check purchasingClient->upsertPurchaseRequisition("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/purchaseRequisition/647"}
```

</details>

<details>
<summary>deletePurchaseRequisition</summary>

Deletes a purchase requisition.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the purchase requisition, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->deletePurchaseRequisition("647");
```

</details>

<details>
<summary>transformPurchaseRequisitionToPurchaseOrder</summary>

Creates a purchase order from a purchase requisition.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the purchase requisition, or its external ID prefixed with `eid:`. |
| `payload` | <code>PurchaseOrder</code> | No | Fields to set on the new purchase order. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check purchasingClient->transformPurchaseRequisitionToPurchaseOrder("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/purchaseOrder/812"}
```

</details>

#### Purchase Contract

<details>
<summary>getPurchaseContract</summary>

Gets a purchase contract.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the purchase contract, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `PurchaseContract|netsuite:Error`

Sample code:

```ballerina
purchasing:PurchaseContract purchaseContract = check purchasingClient->getPurchaseContract("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listPurchaseContracts</summary>

Lists purchase contracts. Each item carries the `id` and `links` of a purchase contract.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check purchasingClient->listPurchaseContracts('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createPurchaseContract</summary>

Creates a purchase contract.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PurchaseContract</code> | Yes | Fields of the purchase contract. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check purchasingClient->createPurchaseContract({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/purchaseContract/647"}
```

</details>

<details>
<summary>updatePurchaseContract</summary>

Updates the given fields of a purchase contract.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the purchase contract, or its external ID prefixed with `eid:`. |
| `payload` | <code>PurchaseContract</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->updatePurchaseContract("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertPurchaseContract</summary>

Creates the purchase contract with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the purchase contract, with or without the `eid:` prefix. |
| `payload` | <code>PurchaseContract</code> | Yes | Fields of the purchase contract. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check purchasingClient->upsertPurchaseContract("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/purchaseContract/647"}
```

</details>

<details>
<summary>deletePurchaseContract</summary>

Deletes a purchase contract.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the purchase contract, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->deletePurchaseContract("647");
```

</details>

#### Blanket Purchase Order

<details>
<summary>getBlanketPurchaseOrder</summary>

Gets a blanket purchase order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the blanket purchase order, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `BlanketPurchaseOrder|netsuite:Error`

Sample code:

```ballerina
purchasing:BlanketPurchaseOrder blanketPurchaseOrder = check purchasingClient->getBlanketPurchaseOrder("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listBlanketPurchaseOrders</summary>

Lists blanket purchase orders. Each item carries the `id` and `links` of a blanket purchase order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check purchasingClient->listBlanketPurchaseOrders('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createBlanketPurchaseOrder</summary>

Creates a blanket purchase order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BlanketPurchaseOrder</code> | Yes | Fields of the blanket purchase order. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check purchasingClient->createBlanketPurchaseOrder({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/blanketPurchaseOrder/647"}
```

</details>

<details>
<summary>updateBlanketPurchaseOrder</summary>

Updates the given fields of a blanket purchase order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the blanket purchase order, or its external ID prefixed with `eid:`. |
| `payload` | <code>BlanketPurchaseOrder</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->updateBlanketPurchaseOrder("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertBlanketPurchaseOrder</summary>

Creates the blanket purchase order with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the blanket purchase order, with or without the `eid:` prefix. |
| `payload` | <code>BlanketPurchaseOrder</code> | Yes | Fields of the blanket purchase order. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check purchasingClient->upsertBlanketPurchaseOrder("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/blanketPurchaseOrder/647"}
```

</details>

<details>
<summary>deleteBlanketPurchaseOrder</summary>

Deletes a blanket purchase order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the blanket purchase order, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->deleteBlanketPurchaseOrder("647");
```

</details>

#### Purchase Order

<details>
<summary>getPurchaseOrder</summary>

Gets a purchase order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the purchase order, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `PurchaseOrder|netsuite:Error`

Sample code:

```ballerina
purchasing:PurchaseOrder purchaseOrder = check purchasingClient->getPurchaseOrder("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listPurchaseOrders</summary>

Lists purchase orders. Each item carries the `id` and `links` of a purchase order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check purchasingClient->listPurchaseOrders('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createPurchaseOrder</summary>

Creates a purchase order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PurchaseOrder</code> | Yes | Fields of the purchase order. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check purchasingClient->createPurchaseOrder({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/purchaseOrder/647"}
```

</details>

<details>
<summary>updatePurchaseOrder</summary>

Updates the given fields of a purchase order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the purchase order, or its external ID prefixed with `eid:`. |
| `payload` | <code>PurchaseOrder</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->updatePurchaseOrder("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertPurchaseOrder</summary>

Creates the purchase order with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the purchase order, with or without the `eid:` prefix. |
| `payload` | <code>PurchaseOrder</code> | Yes | Fields of the purchase order. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check purchasingClient->upsertPurchaseOrder("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/purchaseOrder/647"}
```

</details>

<details>
<summary>deletePurchaseOrder</summary>

Deletes a purchase order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the purchase order, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->deletePurchaseOrder("647");
```

</details>

<details>
<summary>transformPurchaseOrderToItemReceipt</summary>

Creates an item receipt from a purchase order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the purchase order, or its external ID prefixed with `eid:`. |
| `payload` | <code>ItemReceipt</code> | No | Fields to set on the new item receipt. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check purchasingClient->transformPurchaseOrderToItemReceipt("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/itemReceipt/812"}
```

</details>

<details>
<summary>transformPurchaseOrderToVendorBill</summary>

Creates a vendor bill from a purchase order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the purchase order, or its external ID prefixed with `eid:`. |
| `payload` | <code>VendorBill</code> | No | Fields to set on the new vendor bill. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check purchasingClient->transformPurchaseOrderToVendorBill("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendorBill/812"}
```

</details>

<details>
<summary>transformPurchaseOrderToVendorReturnAuthorization</summary>

Creates a vendor return authorization from a purchase order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the purchase order, or its external ID prefixed with `eid:`. |
| `payload` | <code>VendorReturnAuthorization</code> | No | Fields to set on the new vendor return authorization. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check purchasingClient->transformPurchaseOrderToVendorReturnAuthorization("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendorReturnAuthorization/812"}
```

</details>

#### Inbound Shipment

<details>
<summary>getInboundShipment</summary>

Gets an inbound shipment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the inbound shipment, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `InboundShipment|netsuite:Error`

Sample code:

```ballerina
purchasing:InboundShipment inboundShipment = check purchasingClient->getInboundShipment("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listInboundShipments</summary>

Lists inbound shipments. Each item carries the `id` and `links` of an inbound shipment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check purchasingClient->listInboundShipments('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createInboundShipment</summary>

Creates an inbound shipment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>InboundShipment</code> | Yes | Fields of the inbound shipment. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check purchasingClient->createInboundShipment({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/inboundShipment/647"}
```

</details>

<details>
<summary>updateInboundShipment</summary>

Updates the given fields of an inbound shipment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the inbound shipment, or its external ID prefixed with `eid:`. |
| `payload` | <code>InboundShipment</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->updateInboundShipment("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertInboundShipment</summary>

Creates the inbound shipment with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the inbound shipment, with or without the `eid:` prefix. |
| `payload` | <code>InboundShipment</code> | Yes | Fields of the inbound shipment. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check purchasingClient->upsertInboundShipment("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/inboundShipment/647"}
```

</details>

<details>
<summary>deleteInboundShipment</summary>

Deletes an inbound shipment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the inbound shipment, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->deleteInboundShipment("647");
```

</details>

#### Item Receipt

<details>
<summary>getItemReceipt</summary>

Gets an item receipt.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the item receipt, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `ItemReceipt|netsuite:Error`

Sample code:

```ballerina
purchasing:ItemReceipt itemReceipt = check purchasingClient->getItemReceipt("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listItemReceipts</summary>

Lists item receipts. Each item carries the `id` and `links` of an item receipt.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check purchasingClient->listItemReceipts('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createItemReceipt</summary>

Creates an item receipt.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ItemReceipt</code> | Yes | Fields of the item receipt. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check purchasingClient->createItemReceipt({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/itemReceipt/647"}
```

</details>

<details>
<summary>updateItemReceipt</summary>

Updates the given fields of an item receipt.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the item receipt, or its external ID prefixed with `eid:`. |
| `payload` | <code>ItemReceipt</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->updateItemReceipt("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertItemReceipt</summary>

Creates the item receipt with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the item receipt, with or without the `eid:` prefix. |
| `payload` | <code>ItemReceipt</code> | Yes | Fields of the item receipt. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check purchasingClient->upsertItemReceipt("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/itemReceipt/647"}
```

</details>

<details>
<summary>deleteItemReceipt</summary>

Deletes an item receipt.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the item receipt, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->deleteItemReceipt("647");
```

</details>

#### Vendor Bill

<details>
<summary>getVendorBill</summary>

Gets a vendor bill.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor bill, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `VendorBill|netsuite:Error`

Sample code:

```ballerina
purchasing:VendorBill vendorBill = check purchasingClient->getVendorBill("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listVendorBills</summary>

Lists vendor bills. Each item carries the `id` and `links` of a vendor bill.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check purchasingClient->listVendorBills('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createVendorBill</summary>

Creates a vendor bill.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>VendorBill</code> | Yes | Fields of the vendor bill. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check purchasingClient->createVendorBill({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendorBill/647"}
```

</details>

<details>
<summary>updateVendorBill</summary>

Updates the given fields of a vendor bill.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor bill, or its external ID prefixed with `eid:`. |
| `payload` | <code>VendorBill</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->updateVendorBill("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertVendorBill</summary>

Creates the vendor bill with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the vendor bill, with or without the `eid:` prefix. |
| `payload` | <code>VendorBill</code> | Yes | Fields of the vendor bill. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check purchasingClient->upsertVendorBill("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendorBill/647"}
```

</details>

<details>
<summary>deleteVendorBill</summary>

Deletes a vendor bill.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor bill, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->deleteVendorBill("647");
```

</details>

<details>
<summary>transformVendorBillToVendorCredit</summary>

Creates a vendor credit from a vendor bill.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor bill, or its external ID prefixed with `eid:`. |
| `payload` | <code>VendorCredit</code> | No | Fields to set on the new vendor credit. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check purchasingClient->transformVendorBillToVendorCredit("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendorCredit/812"}
```

</details>

<details>
<summary>transformVendorBillToVendorPayment</summary>

Creates a vendor payment from a vendor bill.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor bill, or its external ID prefixed with `eid:`. |
| `payload` | <code>VendorPayment</code> | No | Fields to set on the new vendor payment. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check purchasingClient->transformVendorBillToVendorPayment("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendorPayment/812"}
```

</details>

<details>
<summary>transformVendorBillToVendorReturnAuthorization</summary>

Creates a vendor return authorization from a vendor bill.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor bill, or its external ID prefixed with `eid:`. |
| `payload` | <code>VendorReturnAuthorization</code> | No | Fields to set on the new vendor return authorization. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check purchasingClient->transformVendorBillToVendorReturnAuthorization("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendorReturnAuthorization/812"}
```

</details>

#### Vendor Payment

<details>
<summary>getVendorPayment</summary>

Gets a vendor payment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor payment, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `VendorPayment|netsuite:Error`

Sample code:

```ballerina
purchasing:VendorPayment vendorPayment = check purchasingClient->getVendorPayment("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listVendorPayments</summary>

Lists vendor payments. Each item carries the `id` and `links` of a vendor payment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check purchasingClient->listVendorPayments('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createVendorPayment</summary>

Creates a vendor payment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>VendorPayment</code> | Yes | Fields of the vendor payment. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check purchasingClient->createVendorPayment({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendorPayment/647"}
```

</details>

<details>
<summary>updateVendorPayment</summary>

Updates the given fields of a vendor payment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor payment, or its external ID prefixed with `eid:`. |
| `payload` | <code>VendorPayment</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->updateVendorPayment("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertVendorPayment</summary>

Creates the vendor payment with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the vendor payment, with or without the `eid:` prefix. |
| `payload` | <code>VendorPayment</code> | Yes | Fields of the vendor payment. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check purchasingClient->upsertVendorPayment("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendorPayment/647"}
```

</details>

<details>
<summary>deleteVendorPayment</summary>

Deletes a vendor payment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor payment, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->deleteVendorPayment("647");
```

</details>

#### Vendor Prepayment

<details>
<summary>getVendorPrepayment</summary>

Gets a vendor prepayment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor prepayment, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `VendorPrepayment|netsuite:Error`

Sample code:

```ballerina
purchasing:VendorPrepayment vendorPrepayment = check purchasingClient->getVendorPrepayment("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listVendorPrepayments</summary>

Lists vendor prepayments. Each item carries the `id` and `links` of a vendor prepayment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check purchasingClient->listVendorPrepayments('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createVendorPrepayment</summary>

Creates a vendor prepayment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>VendorPrepayment</code> | Yes | Fields of the vendor prepayment. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check purchasingClient->createVendorPrepayment({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendorPrepayment/647"}
```

</details>

<details>
<summary>updateVendorPrepayment</summary>

Updates the given fields of a vendor prepayment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor prepayment, or its external ID prefixed with `eid:`. |
| `payload` | <code>VendorPrepayment</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->updateVendorPrepayment("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertVendorPrepayment</summary>

Creates the vendor prepayment with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the vendor prepayment, with or without the `eid:` prefix. |
| `payload` | <code>VendorPrepayment</code> | Yes | Fields of the vendor prepayment. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check purchasingClient->upsertVendorPrepayment("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendorPrepayment/647"}
```

</details>

<details>
<summary>deleteVendorPrepayment</summary>

Deletes a vendor prepayment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor prepayment, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->deleteVendorPrepayment("647");
```

</details>

<details>
<summary>transformVendorPrepaymentToVendorPrepaymentApplication</summary>

Creates a vendor prepayment application from a vendor prepayment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor prepayment, or its external ID prefixed with `eid:`. |
| `payload` | <code>VendorPrepaymentApplication</code> | No | Fields to set on the new vendor prepayment application. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check purchasingClient->transformVendorPrepaymentToVendorPrepaymentApplication("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendorPrepaymentApplication/812"}
```

</details>

#### Vendor Prepayment Application

<details>
<summary>getVendorPrepaymentApplication</summary>

Gets a vendor prepayment application.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor prepayment application, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `VendorPrepaymentApplication|netsuite:Error`

Sample code:

```ballerina
purchasing:VendorPrepaymentApplication vendorPrepaymentApplication = check purchasingClient->getVendorPrepaymentApplication("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listVendorPrepaymentApplications</summary>

Lists vendor prepayment applications. Each item carries the `id` and `links` of a vendor prepayment application.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check purchasingClient->listVendorPrepaymentApplications('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createVendorPrepaymentApplication</summary>

Creates a vendor prepayment application.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>VendorPrepaymentApplication</code> | Yes | Fields of the vendor prepayment application. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check purchasingClient->createVendorPrepaymentApplication({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendorPrepaymentApplication/647"}
```

</details>

<details>
<summary>updateVendorPrepaymentApplication</summary>

Updates the given fields of a vendor prepayment application.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor prepayment application, or its external ID prefixed with `eid:`. |
| `payload` | <code>VendorPrepaymentApplication</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->updateVendorPrepaymentApplication("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertVendorPrepaymentApplication</summary>

Creates the vendor prepayment application with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the vendor prepayment application, with or without the `eid:` prefix. |
| `payload` | <code>VendorPrepaymentApplication</code> | Yes | Fields of the vendor prepayment application. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check purchasingClient->upsertVendorPrepaymentApplication("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendorPrepaymentApplication/647"}
```

</details>

<details>
<summary>deleteVendorPrepaymentApplication</summary>

Deletes a vendor prepayment application.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor prepayment application, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->deleteVendorPrepaymentApplication("647");
```

</details>

#### Vendor Credit

<details>
<summary>getVendorCredit</summary>

Gets a vendor credit.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor credit, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `VendorCredit|netsuite:Error`

Sample code:

```ballerina
purchasing:VendorCredit vendorCredit = check purchasingClient->getVendorCredit("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listVendorCredits</summary>

Lists vendor credits. Each item carries the `id` and `links` of a vendor credit.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check purchasingClient->listVendorCredits('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createVendorCredit</summary>

Creates a vendor credit.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>VendorCredit</code> | Yes | Fields of the vendor credit. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check purchasingClient->createVendorCredit({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendorCredit/647"}
```

</details>

<details>
<summary>updateVendorCredit</summary>

Updates the given fields of a vendor credit.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor credit, or its external ID prefixed with `eid:`. |
| `payload` | <code>VendorCredit</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->updateVendorCredit("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertVendorCredit</summary>

Creates the vendor credit with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the vendor credit, with or without the `eid:` prefix. |
| `payload` | <code>VendorCredit</code> | Yes | Fields of the vendor credit. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check purchasingClient->upsertVendorCredit("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendorCredit/647"}
```

</details>

<details>
<summary>deleteVendorCredit</summary>

Deletes a vendor credit.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor credit, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->deleteVendorCredit("647");
```

</details>

#### Vendor Return Authorization

<details>
<summary>getVendorReturnAuthorization</summary>

Gets a vendor return authorization.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor return authorization, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `VendorReturnAuthorization|netsuite:Error`

Sample code:

```ballerina
purchasing:VendorReturnAuthorization vendorReturnAuthorization = check purchasingClient->getVendorReturnAuthorization("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listVendorReturnAuthorizations</summary>

Lists vendor return authorizations. Each item carries the `id` and `links` of a vendor return authorization.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check purchasingClient->listVendorReturnAuthorizations('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createVendorReturnAuthorization</summary>

Creates a vendor return authorization.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>VendorReturnAuthorization</code> | Yes | Fields of the vendor return authorization. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check purchasingClient->createVendorReturnAuthorization({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendorReturnAuthorization/647"}
```

</details>

<details>
<summary>updateVendorReturnAuthorization</summary>

Updates the given fields of a vendor return authorization.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor return authorization, or its external ID prefixed with `eid:`. |
| `payload` | <code>VendorReturnAuthorization</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->updateVendorReturnAuthorization("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertVendorReturnAuthorization</summary>

Creates the vendor return authorization with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the vendor return authorization, with or without the `eid:` prefix. |
| `payload` | <code>VendorReturnAuthorization</code> | Yes | Fields of the vendor return authorization. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check purchasingClient->upsertVendorReturnAuthorization("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendorReturnAuthorization/647"}
```

</details>

<details>
<summary>deleteVendorReturnAuthorization</summary>

Deletes a vendor return authorization.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor return authorization, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->deleteVendorReturnAuthorization("647");
```

</details>

<details>
<summary>transformVendorReturnAuthorizationToItemFulfillment</summary>

Creates an item fulfillment from a vendor return authorization.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor return authorization, or its external ID prefixed with `eid:`. |
| `payload` | <code>ItemFulfillment</code> | No | Fields to set on the new item fulfillment. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check purchasingClient->transformVendorReturnAuthorizationToItemFulfillment("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/itemFulfillment/812"}
```

</details>

<details>
<summary>transformVendorReturnAuthorizationToVendorCredit</summary>

Creates a vendor credit from a vendor return authorization.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the vendor return authorization, or its external ID prefixed with `eid:`. |
| `payload` | <code>VendorCredit</code> | No | Fields to set on the new vendor credit. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check purchasingClient->transformVendorReturnAuthorizationToVendorCredit("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/vendorCredit/812"}
```

</details>

#### Payment Run

<details>
<summary>getPaymentRun</summary>

Gets a payment run.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the payment run, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `PaymentRun|netsuite:Error`

Sample code:

```ballerina
purchasing:PaymentRun paymentRun = check purchasingClient->getPaymentRun("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listPaymentRuns</summary>

Lists payment runs. Each item carries the `id` and `links` of a payment run.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check purchasingClient->listPaymentRuns('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createPaymentRun</summary>

Creates a payment run.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PaymentRun</code> | Yes | Fields of the payment run. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check purchasingClient->createPaymentRun({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/paymentRun/647"}
```

</details>

<details>
<summary>updatePaymentRun</summary>

Updates the given fields of a payment run.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the payment run, or its external ID prefixed with `eid:`. |
| `payload` | <code>PaymentRun</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->updatePaymentRun("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertPaymentRun</summary>

Creates the payment run with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the payment run, with or without the `eid:` prefix. |
| `payload` | <code>PaymentRun</code> | Yes | Fields of the payment run. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check purchasingClient->upsertPaymentRun("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/paymentRun/647"}
```

</details>

<details>
<summary>deletePaymentRun</summary>

Deletes a payment run.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the payment run, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check purchasingClient->deletePaymentRun("647");
```

</details>
