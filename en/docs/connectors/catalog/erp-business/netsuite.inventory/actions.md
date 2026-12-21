---
connector: true
connector_name: "netsuite.inventory"
title: "Actions"
toc_max_heading_level: 4
---

# Actions

The Oracle NetSuite Inventory connector provides the client. It is built on the Oracle NetSuite connector, whose types it uses for the configuration, the options and the errors.

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Typed operations for the Inventory records of Oracle NetSuite: items, bins, stock adjustments, counts and transfers. |

---

## Client

Typed operations for the Inventory records of Oracle NetSuite: items, bins, stock adjustments, counts and transfers.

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
import ballerinax/netsuite.inventory;

configurable string accountId = ?;
configurable string clientId = ?;
configurable string certificateId = ?;
configurable string privateKeyPath = ?;

inventory:Client inventoryClient = check new ({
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

#### Inventory Item

<details>
<summary>getInventoryItem</summary>

<div>

Gets an inventory item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the inventory item, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `InventoryItem|netsuite:Error`

Sample code:

```ballerina
inventory:InventoryItem inventoryItem = check inventoryClient->getInventoryItem("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listInventoryItems</summary>

<div>

Lists inventory items. Each item carries the `id` and `links` of an inventory item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listInventoryItems('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createInventoryItem</summary>

<div>

Creates an inventory item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>InventoryItem</code> | Yes | Fields of the inventory item. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createInventoryItem({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/inventoryItem/647"}
```

</div>

</details>

<details>
<summary>updateInventoryItem</summary>

<div>

Updates the given fields of an inventory item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the inventory item, or its external ID prefixed with `eid:`. |
| `payload` | <code>InventoryItem</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateInventoryItem("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertInventoryItem</summary>

<div>

Creates the inventory item with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the inventory item, with or without the `eid:` prefix. |
| `payload` | <code>InventoryItem</code> | Yes | Fields of the inventory item. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertInventoryItem("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/inventoryItem/647"}
```

</div>

</details>

<details>
<summary>deleteInventoryItem</summary>

<div>

Deletes an inventory item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the inventory item, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteInventoryItem("647");
```

</div>

</details>

#### Lot Numbered Inventory Item

<details>
<summary>getLotNumberedInventoryItem</summary>

<div>

Gets a lot numbered inventory item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the lot numbered inventory item, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `LotNumberedInventoryItem|netsuite:Error`

Sample code:

```ballerina
inventory:LotNumberedInventoryItem lotNumberedInventoryItem = check inventoryClient->getLotNumberedInventoryItem("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listLotNumberedInventoryItems</summary>

<div>

Lists lot numbered inventory items. Each item carries the `id` and `links` of a lot numbered inventory item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listLotNumberedInventoryItems('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createLotNumberedInventoryItem</summary>

<div>

Creates a lot numbered inventory item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>LotNumberedInventoryItem</code> | Yes | Fields of the lot numbered inventory item. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createLotNumberedInventoryItem({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/lotNumberedInventoryItem/647"}
```

</div>

</details>

<details>
<summary>updateLotNumberedInventoryItem</summary>

<div>

Updates the given fields of a lot numbered inventory item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the lot numbered inventory item, or its external ID prefixed with `eid:`. |
| `payload` | <code>LotNumberedInventoryItem</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateLotNumberedInventoryItem("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertLotNumberedInventoryItem</summary>

<div>

Creates the lot numbered inventory item with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the lot numbered inventory item, with or without the `eid:` prefix. |
| `payload` | <code>LotNumberedInventoryItem</code> | Yes | Fields of the lot numbered inventory item. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertLotNumberedInventoryItem("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/lotNumberedInventoryItem/647"}
```

</div>

</details>

<details>
<summary>deleteLotNumberedInventoryItem</summary>

<div>

Deletes a lot numbered inventory item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the lot numbered inventory item, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteLotNumberedInventoryItem("647");
```

</div>

</details>

#### Serialized Inventory Item

<details>
<summary>getSerializedInventoryItem</summary>

<div>

Gets a serialized inventory item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the serialized inventory item, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `SerializedInventoryItem|netsuite:Error`

Sample code:

```ballerina
inventory:SerializedInventoryItem serializedInventoryItem = check inventoryClient->getSerializedInventoryItem("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listSerializedInventoryItems</summary>

<div>

Lists serialized inventory items. Each item carries the `id` and `links` of a serialized inventory item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listSerializedInventoryItems('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createSerializedInventoryItem</summary>

<div>

Creates a serialized inventory item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SerializedInventoryItem</code> | Yes | Fields of the serialized inventory item. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createSerializedInventoryItem({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/serializedInventoryItem/647"}
```

</div>

</details>

<details>
<summary>updateSerializedInventoryItem</summary>

<div>

Updates the given fields of a serialized inventory item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the serialized inventory item, or its external ID prefixed with `eid:`. |
| `payload` | <code>SerializedInventoryItem</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateSerializedInventoryItem("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertSerializedInventoryItem</summary>

<div>

Creates the serialized inventory item with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the serialized inventory item, with or without the `eid:` prefix. |
| `payload` | <code>SerializedInventoryItem</code> | Yes | Fields of the serialized inventory item. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertSerializedInventoryItem("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/serializedInventoryItem/647"}
```

</div>

</details>

<details>
<summary>deleteSerializedInventoryItem</summary>

<div>

Deletes a serialized inventory item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the serialized inventory item, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteSerializedInventoryItem("647");
```

</div>

</details>

#### Assembly Item

<details>
<summary>getAssemblyItem</summary>

<div>

Gets an assembly item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the assembly item, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `AssemblyItem|netsuite:Error`

Sample code:

```ballerina
inventory:AssemblyItem assemblyItem = check inventoryClient->getAssemblyItem("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listAssemblyItems</summary>

<div>

Lists assembly items. Each item carries the `id` and `links` of an assembly item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listAssemblyItems('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createAssemblyItem</summary>

<div>

Creates an assembly item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AssemblyItem</code> | Yes | Fields of the assembly item. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createAssemblyItem({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/assemblyItem/647"}
```

</div>

</details>

<details>
<summary>updateAssemblyItem</summary>

<div>

Updates the given fields of an assembly item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the assembly item, or its external ID prefixed with `eid:`. |
| `payload` | <code>AssemblyItem</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateAssemblyItem("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertAssemblyItem</summary>

<div>

Creates the assembly item with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the assembly item, with or without the `eid:` prefix. |
| `payload` | <code>AssemblyItem</code> | Yes | Fields of the assembly item. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertAssemblyItem("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/assemblyItem/647"}
```

</div>

</details>

<details>
<summary>deleteAssemblyItem</summary>

<div>

Deletes an assembly item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the assembly item, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteAssemblyItem("647");
```

</div>

</details>

<details>
<summary>transformAssemblyItemToAssemblyBuild</summary>

<div>

Creates an assembly build from an assembly item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the assembly item, or its external ID prefixed with `eid:`. |
| `payload` | <code>AssemblyBuild</code> | No | Fields to set on the new assembly build. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check inventoryClient->transformAssemblyItemToAssemblyBuild("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/assemblyBuild/812"}
```

</div>

</details>

<details>
<summary>transformAssemblyItemToWorkOrder</summary>

<div>

Creates a work order from an assembly item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the assembly item, or its external ID prefixed with `eid:`. |
| `payload` | <code>WorkOrder</code> | No | Fields to set on the new work order. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check inventoryClient->transformAssemblyItemToWorkOrder("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/workOrder/812"}
```

</div>

</details>

#### Lot Numbered Assembly Item

<details>
<summary>getLotNumberedAssemblyItem</summary>

<div>

Gets a lot numbered assembly item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the lot numbered assembly item, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `LotNumberedAssemblyItem|netsuite:Error`

Sample code:

```ballerina
inventory:LotNumberedAssemblyItem lotNumberedAssemblyItem = check inventoryClient->getLotNumberedAssemblyItem("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listLotNumberedAssemblyItems</summary>

<div>

Lists lot numbered assembly items. Each item carries the `id` and `links` of a lot numbered assembly item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listLotNumberedAssemblyItems('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createLotNumberedAssemblyItem</summary>

<div>

Creates a lot numbered assembly item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>LotNumberedAssemblyItem</code> | Yes | Fields of the lot numbered assembly item. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createLotNumberedAssemblyItem({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/lotNumberedAssemblyItem/647"}
```

</div>

</details>

<details>
<summary>updateLotNumberedAssemblyItem</summary>

<div>

Updates the given fields of a lot numbered assembly item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the lot numbered assembly item, or its external ID prefixed with `eid:`. |
| `payload` | <code>LotNumberedAssemblyItem</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateLotNumberedAssemblyItem("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertLotNumberedAssemblyItem</summary>

<div>

Creates the lot numbered assembly item with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the lot numbered assembly item, with or without the `eid:` prefix. |
| `payload` | <code>LotNumberedAssemblyItem</code> | Yes | Fields of the lot numbered assembly item. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertLotNumberedAssemblyItem("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/lotNumberedAssemblyItem/647"}
```

</div>

</details>

<details>
<summary>deleteLotNumberedAssemblyItem</summary>

<div>

Deletes a lot numbered assembly item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the lot numbered assembly item, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteLotNumberedAssemblyItem("647");
```

</div>

</details>

#### Serialized Assembly Item

<details>
<summary>getSerializedAssemblyItem</summary>

<div>

Gets a serialized assembly item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the serialized assembly item, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `SerializedAssemblyItem|netsuite:Error`

Sample code:

```ballerina
inventory:SerializedAssemblyItem serializedAssemblyItem = check inventoryClient->getSerializedAssemblyItem("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listSerializedAssemblyItems</summary>

<div>

Lists serialized assembly items. Each item carries the `id` and `links` of a serialized assembly item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listSerializedAssemblyItems('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createSerializedAssemblyItem</summary>

<div>

Creates a serialized assembly item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SerializedAssemblyItem</code> | Yes | Fields of the serialized assembly item. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createSerializedAssemblyItem({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/serializedAssemblyItem/647"}
```

</div>

</details>

<details>
<summary>updateSerializedAssemblyItem</summary>

<div>

Updates the given fields of a serialized assembly item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the serialized assembly item, or its external ID prefixed with `eid:`. |
| `payload` | <code>SerializedAssemblyItem</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateSerializedAssemblyItem("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertSerializedAssemblyItem</summary>

<div>

Creates the serialized assembly item with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the serialized assembly item, with or without the `eid:` prefix. |
| `payload` | <code>SerializedAssemblyItem</code> | Yes | Fields of the serialized assembly item. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertSerializedAssemblyItem("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/serializedAssemblyItem/647"}
```

</div>

</details>

<details>
<summary>deleteSerializedAssemblyItem</summary>

<div>

Deletes a serialized assembly item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the serialized assembly item, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteSerializedAssemblyItem("647");
```

</div>

</details>

#### Kit Item

<details>
<summary>getKitItem</summary>

<div>

Gets a kit item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the kit item, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `KitItem|netsuite:Error`

Sample code:

```ballerina
inventory:KitItem kitItem = check inventoryClient->getKitItem("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listKitItems</summary>

<div>

Lists kit items. Each item carries the `id` and `links` of a kit item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listKitItems('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createKitItem</summary>

<div>

Creates a kit item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>KitItem</code> | Yes | Fields of the kit item. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createKitItem({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/kitItem/647"}
```

</div>

</details>

<details>
<summary>updateKitItem</summary>

<div>

Updates the given fields of a kit item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the kit item, or its external ID prefixed with `eid:`. |
| `payload` | <code>KitItem</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateKitItem("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertKitItem</summary>

<div>

Creates the kit item with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the kit item, with or without the `eid:` prefix. |
| `payload` | <code>KitItem</code> | Yes | Fields of the kit item. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertKitItem("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/kitItem/647"}
```

</div>

</details>

<details>
<summary>deleteKitItem</summary>

<div>

Deletes a kit item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the kit item, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteKitItem("647");
```

</div>

</details>

#### Item Group

<details>
<summary>getItemGroup</summary>

<div>

Gets an item group.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the item group, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `ItemGroup|netsuite:Error`

Sample code:

```ballerina
inventory:ItemGroup itemGroup = check inventoryClient->getItemGroup("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listItemGroups</summary>

<div>

Lists item groups. Each item carries the `id` and `links` of an item group.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listItemGroups('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createItemGroup</summary>

<div>

Creates an item group.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ItemGroup</code> | Yes | Fields of the item group. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createItemGroup({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/itemGroup/647"}
```

</div>

</details>

<details>
<summary>updateItemGroup</summary>

<div>

Updates the given fields of an item group.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the item group, or its external ID prefixed with `eid:`. |
| `payload` | <code>ItemGroup</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateItemGroup("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertItemGroup</summary>

<div>

Creates the item group with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the item group, with or without the `eid:` prefix. |
| `payload` | <code>ItemGroup</code> | Yes | Fields of the item group. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertItemGroup("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/itemGroup/647"}
```

</div>

</details>

<details>
<summary>deleteItemGroup</summary>

<div>

Deletes an item group.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the item group, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteItemGroup("647");
```

</div>

</details>

#### Non Inventory Purchase Item

<details>
<summary>getNonInventoryPurchaseItem</summary>

<div>

Gets a non inventory purchase item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the non inventory purchase item, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `NonInventoryPurchaseItem|netsuite:Error`

Sample code:

```ballerina
inventory:NonInventoryPurchaseItem nonInventoryPurchaseItem = check inventoryClient->getNonInventoryPurchaseItem("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listNonInventoryPurchaseItems</summary>

<div>

Lists non inventory purchase items. Each item carries the `id` and `links` of a non inventory purchase item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listNonInventoryPurchaseItems('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createNonInventoryPurchaseItem</summary>

<div>

Creates a non inventory purchase item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>NonInventoryPurchaseItem</code> | Yes | Fields of the non inventory purchase item. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createNonInventoryPurchaseItem({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/nonInventoryPurchaseItem/647"}
```

</div>

</details>

<details>
<summary>updateNonInventoryPurchaseItem</summary>

<div>

Updates the given fields of a non inventory purchase item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the non inventory purchase item, or its external ID prefixed with `eid:`. |
| `payload` | <code>NonInventoryPurchaseItem</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateNonInventoryPurchaseItem("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertNonInventoryPurchaseItem</summary>

<div>

Creates the non inventory purchase item with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the non inventory purchase item, with or without the `eid:` prefix. |
| `payload` | <code>NonInventoryPurchaseItem</code> | Yes | Fields of the non inventory purchase item. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertNonInventoryPurchaseItem("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/nonInventoryPurchaseItem/647"}
```

</div>

</details>

<details>
<summary>deleteNonInventoryPurchaseItem</summary>

<div>

Deletes a non inventory purchase item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the non inventory purchase item, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteNonInventoryPurchaseItem("647");
```

</div>

</details>

#### Non Inventory Resale Item

<details>
<summary>getNonInventoryResaleItem</summary>

<div>

Gets a non inventory resale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the non inventory resale item, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `NonInventoryResaleItem|netsuite:Error`

Sample code:

```ballerina
inventory:NonInventoryResaleItem nonInventoryResaleItem = check inventoryClient->getNonInventoryResaleItem("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listNonInventoryResaleItems</summary>

<div>

Lists non inventory resale items. Each item carries the `id` and `links` of a non inventory resale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listNonInventoryResaleItems('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createNonInventoryResaleItem</summary>

<div>

Creates a non inventory resale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>NonInventoryResaleItem</code> | Yes | Fields of the non inventory resale item. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createNonInventoryResaleItem({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/nonInventoryResaleItem/647"}
```

</div>

</details>

<details>
<summary>updateNonInventoryResaleItem</summary>

<div>

Updates the given fields of a non inventory resale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the non inventory resale item, or its external ID prefixed with `eid:`. |
| `payload` | <code>NonInventoryResaleItem</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateNonInventoryResaleItem("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertNonInventoryResaleItem</summary>

<div>

Creates the non inventory resale item with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the non inventory resale item, with or without the `eid:` prefix. |
| `payload` | <code>NonInventoryResaleItem</code> | Yes | Fields of the non inventory resale item. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertNonInventoryResaleItem("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/nonInventoryResaleItem/647"}
```

</div>

</details>

<details>
<summary>deleteNonInventoryResaleItem</summary>

<div>

Deletes a non inventory resale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the non inventory resale item, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteNonInventoryResaleItem("647");
```

</div>

</details>

#### Non Inventory Sale Item

<details>
<summary>getNonInventorySaleItem</summary>

<div>

Gets a non inventory sale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the non inventory sale item, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `NonInventorySaleItem|netsuite:Error`

Sample code:

```ballerina
inventory:NonInventorySaleItem nonInventorySaleItem = check inventoryClient->getNonInventorySaleItem("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listNonInventorySaleItems</summary>

<div>

Lists non inventory sale items. Each item carries the `id` and `links` of a non inventory sale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listNonInventorySaleItems('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createNonInventorySaleItem</summary>

<div>

Creates a non inventory sale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>NonInventorySaleItem</code> | Yes | Fields of the non inventory sale item. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createNonInventorySaleItem({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/nonInventorySaleItem/647"}
```

</div>

</details>

<details>
<summary>updateNonInventorySaleItem</summary>

<div>

Updates the given fields of a non inventory sale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the non inventory sale item, or its external ID prefixed with `eid:`. |
| `payload` | <code>NonInventorySaleItem</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateNonInventorySaleItem("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertNonInventorySaleItem</summary>

<div>

Creates the non inventory sale item with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the non inventory sale item, with or without the `eid:` prefix. |
| `payload` | <code>NonInventorySaleItem</code> | Yes | Fields of the non inventory sale item. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertNonInventorySaleItem("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/nonInventorySaleItem/647"}
```

</div>

</details>

<details>
<summary>deleteNonInventorySaleItem</summary>

<div>

Deletes a non inventory sale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the non inventory sale item, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteNonInventorySaleItem("647");
```

</div>

</details>

#### Service Purchase Item

<details>
<summary>getServicePurchaseItem</summary>

<div>

Gets a service purchase item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the service purchase item, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `ServicePurchaseItem|netsuite:Error`

Sample code:

```ballerina
inventory:ServicePurchaseItem servicePurchaseItem = check inventoryClient->getServicePurchaseItem("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listServicePurchaseItems</summary>

<div>

Lists service purchase items. Each item carries the `id` and `links` of a service purchase item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listServicePurchaseItems('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createServicePurchaseItem</summary>

<div>

Creates a service purchase item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ServicePurchaseItem</code> | Yes | Fields of the service purchase item. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createServicePurchaseItem({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/servicePurchaseItem/647"}
```

</div>

</details>

<details>
<summary>updateServicePurchaseItem</summary>

<div>

Updates the given fields of a service purchase item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the service purchase item, or its external ID prefixed with `eid:`. |
| `payload` | <code>ServicePurchaseItem</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateServicePurchaseItem("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertServicePurchaseItem</summary>

<div>

Creates the service purchase item with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the service purchase item, with or without the `eid:` prefix. |
| `payload` | <code>ServicePurchaseItem</code> | Yes | Fields of the service purchase item. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertServicePurchaseItem("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/servicePurchaseItem/647"}
```

</div>

</details>

<details>
<summary>deleteServicePurchaseItem</summary>

<div>

Deletes a service purchase item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the service purchase item, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteServicePurchaseItem("647");
```

</div>

</details>

#### Service Resale Item

<details>
<summary>getServiceResaleItem</summary>

<div>

Gets a service resale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the service resale item, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `ServiceResaleItem|netsuite:Error`

Sample code:

```ballerina
inventory:ServiceResaleItem serviceResaleItem = check inventoryClient->getServiceResaleItem("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listServiceResaleItems</summary>

<div>

Lists service resale items. Each item carries the `id` and `links` of a service resale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listServiceResaleItems('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createServiceResaleItem</summary>

<div>

Creates a service resale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ServiceResaleItem</code> | Yes | Fields of the service resale item. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createServiceResaleItem({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/serviceResaleItem/647"}
```

</div>

</details>

<details>
<summary>updateServiceResaleItem</summary>

<div>

Updates the given fields of a service resale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the service resale item, or its external ID prefixed with `eid:`. |
| `payload` | <code>ServiceResaleItem</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateServiceResaleItem("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertServiceResaleItem</summary>

<div>

Creates the service resale item with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the service resale item, with or without the `eid:` prefix. |
| `payload` | <code>ServiceResaleItem</code> | Yes | Fields of the service resale item. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertServiceResaleItem("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/serviceResaleItem/647"}
```

</div>

</details>

<details>
<summary>deleteServiceResaleItem</summary>

<div>

Deletes a service resale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the service resale item, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteServiceResaleItem("647");
```

</div>

</details>

#### Service Sale Item

<details>
<summary>getServiceSaleItem</summary>

<div>

Gets a service sale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the service sale item, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `ServiceSaleItem|netsuite:Error`

Sample code:

```ballerina
inventory:ServiceSaleItem serviceSaleItem = check inventoryClient->getServiceSaleItem("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listServiceSaleItems</summary>

<div>

Lists service sale items. Each item carries the `id` and `links` of a service sale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listServiceSaleItems('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createServiceSaleItem</summary>

<div>

Creates a service sale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ServiceSaleItem</code> | Yes | Fields of the service sale item. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createServiceSaleItem({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/serviceSaleItem/647"}
```

</div>

</details>

<details>
<summary>updateServiceSaleItem</summary>

<div>

Updates the given fields of a service sale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the service sale item, or its external ID prefixed with `eid:`. |
| `payload` | <code>ServiceSaleItem</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateServiceSaleItem("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertServiceSaleItem</summary>

<div>

Creates the service sale item with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the service sale item, with or without the `eid:` prefix. |
| `payload` | <code>ServiceSaleItem</code> | Yes | Fields of the service sale item. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertServiceSaleItem("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/serviceSaleItem/647"}
```

</div>

</details>

<details>
<summary>deleteServiceSaleItem</summary>

<div>

Deletes a service sale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the service sale item, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteServiceSaleItem("647");
```

</div>

</details>

#### Other Charge Purchase Item

<details>
<summary>getOtherChargePurchaseItem</summary>

<div>

Gets an other charge purchase item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the other charge purchase item, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `OtherChargePurchaseItem|netsuite:Error`

Sample code:

```ballerina
inventory:OtherChargePurchaseItem otherChargePurchaseItem = check inventoryClient->getOtherChargePurchaseItem("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listOtherChargePurchaseItems</summary>

<div>

Lists other charge purchase items. Each item carries the `id` and `links` of an other charge purchase item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listOtherChargePurchaseItems('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createOtherChargePurchaseItem</summary>

<div>

Creates an other charge purchase item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>OtherChargePurchaseItem</code> | Yes | Fields of the other charge purchase item. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createOtherChargePurchaseItem({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/otherChargePurchaseItem/647"}
```

</div>

</details>

<details>
<summary>updateOtherChargePurchaseItem</summary>

<div>

Updates the given fields of an other charge purchase item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the other charge purchase item, or its external ID prefixed with `eid:`. |
| `payload` | <code>OtherChargePurchaseItem</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateOtherChargePurchaseItem("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertOtherChargePurchaseItem</summary>

<div>

Creates the other charge purchase item with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the other charge purchase item, with or without the `eid:` prefix. |
| `payload` | <code>OtherChargePurchaseItem</code> | Yes | Fields of the other charge purchase item. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertOtherChargePurchaseItem("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/otherChargePurchaseItem/647"}
```

</div>

</details>

<details>
<summary>deleteOtherChargePurchaseItem</summary>

<div>

Deletes an other charge purchase item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the other charge purchase item, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteOtherChargePurchaseItem("647");
```

</div>

</details>

#### Other Charge Resale Item

<details>
<summary>getOtherChargeResaleItem</summary>

<div>

Gets an other charge resale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the other charge resale item, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `OtherChargeResaleItem|netsuite:Error`

Sample code:

```ballerina
inventory:OtherChargeResaleItem otherChargeResaleItem = check inventoryClient->getOtherChargeResaleItem("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listOtherChargeResaleItems</summary>

<div>

Lists other charge resale items. Each item carries the `id` and `links` of an other charge resale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listOtherChargeResaleItems('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createOtherChargeResaleItem</summary>

<div>

Creates an other charge resale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>OtherChargeResaleItem</code> | Yes | Fields of the other charge resale item. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createOtherChargeResaleItem({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/otherChargeResaleItem/647"}
```

</div>

</details>

<details>
<summary>updateOtherChargeResaleItem</summary>

<div>

Updates the given fields of an other charge resale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the other charge resale item, or its external ID prefixed with `eid:`. |
| `payload` | <code>OtherChargeResaleItem</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateOtherChargeResaleItem("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertOtherChargeResaleItem</summary>

<div>

Creates the other charge resale item with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the other charge resale item, with or without the `eid:` prefix. |
| `payload` | <code>OtherChargeResaleItem</code> | Yes | Fields of the other charge resale item. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertOtherChargeResaleItem("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/otherChargeResaleItem/647"}
```

</div>

</details>

<details>
<summary>deleteOtherChargeResaleItem</summary>

<div>

Deletes an other charge resale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the other charge resale item, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteOtherChargeResaleItem("647");
```

</div>

</details>

#### Other Charge Sale Item

<details>
<summary>getOtherChargeSaleItem</summary>

<div>

Gets an other charge sale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the other charge sale item, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `OtherChargeSaleItem|netsuite:Error`

Sample code:

```ballerina
inventory:OtherChargeSaleItem otherChargeSaleItem = check inventoryClient->getOtherChargeSaleItem("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listOtherChargeSaleItems</summary>

<div>

Lists other charge sale items. Each item carries the `id` and `links` of an other charge sale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listOtherChargeSaleItems('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createOtherChargeSaleItem</summary>

<div>

Creates an other charge sale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>OtherChargeSaleItem</code> | Yes | Fields of the other charge sale item. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createOtherChargeSaleItem({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/otherChargeSaleItem/647"}
```

</div>

</details>

<details>
<summary>updateOtherChargeSaleItem</summary>

<div>

Updates the given fields of an other charge sale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the other charge sale item, or its external ID prefixed with `eid:`. |
| `payload` | <code>OtherChargeSaleItem</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateOtherChargeSaleItem("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertOtherChargeSaleItem</summary>

<div>

Creates the other charge sale item with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the other charge sale item, with or without the `eid:` prefix. |
| `payload` | <code>OtherChargeSaleItem</code> | Yes | Fields of the other charge sale item. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertOtherChargeSaleItem("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/otherChargeSaleItem/647"}
```

</div>

</details>

<details>
<summary>deleteOtherChargeSaleItem</summary>

<div>

Deletes an other charge sale item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the other charge sale item, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteOtherChargeSaleItem("647");
```

</div>

</details>

#### Description Item

<details>
<summary>getDescriptionItem</summary>

<div>

Gets a description item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the description item, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `DescriptionItem|netsuite:Error`

Sample code:

```ballerina
inventory:DescriptionItem descriptionItem = check inventoryClient->getDescriptionItem("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listDescriptionItems</summary>

<div>

Lists description items. Each item carries the `id` and `links` of a description item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listDescriptionItems('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createDescriptionItem</summary>

<div>

Creates a description item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>DescriptionItem</code> | Yes | Fields of the description item. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createDescriptionItem({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/descriptionItem/647"}
```

</div>

</details>

<details>
<summary>updateDescriptionItem</summary>

<div>

Updates the given fields of a description item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the description item, or its external ID prefixed with `eid:`. |
| `payload` | <code>DescriptionItem</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateDescriptionItem("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertDescriptionItem</summary>

<div>

Creates the description item with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the description item, with or without the `eid:` prefix. |
| `payload` | <code>DescriptionItem</code> | Yes | Fields of the description item. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertDescriptionItem("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/descriptionItem/647"}
```

</div>

</details>

<details>
<summary>deleteDescriptionItem</summary>

<div>

Deletes a description item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the description item, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteDescriptionItem("647");
```

</div>

</details>

#### Discount Item

<details>
<summary>getDiscountItem</summary>

<div>

Gets a discount item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the discount item, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `DiscountItem|netsuite:Error`

Sample code:

```ballerina
inventory:DiscountItem discountItem = check inventoryClient->getDiscountItem("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listDiscountItems</summary>

<div>

Lists discount items. Each item carries the `id` and `links` of a discount item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listDiscountItems('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createDiscountItem</summary>

<div>

Creates a discount item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>DiscountItem</code> | Yes | Fields of the discount item. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createDiscountItem({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/discountItem/647"}
```

</div>

</details>

<details>
<summary>updateDiscountItem</summary>

<div>

Updates the given fields of a discount item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the discount item, or its external ID prefixed with `eid:`. |
| `payload` | <code>DiscountItem</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateDiscountItem("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertDiscountItem</summary>

<div>

Creates the discount item with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the discount item, with or without the `eid:` prefix. |
| `payload` | <code>DiscountItem</code> | Yes | Fields of the discount item. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertDiscountItem("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/discountItem/647"}
```

</div>

</details>

<details>
<summary>deleteDiscountItem</summary>

<div>

Deletes a discount item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the discount item, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteDiscountItem("647");
```

</div>

</details>

#### Markup Item

<details>
<summary>getMarkupItem</summary>

<div>

Gets a markup item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the markup item, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `MarkupItem|netsuite:Error`

Sample code:

```ballerina
inventory:MarkupItem markupItem = check inventoryClient->getMarkupItem("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listMarkupItems</summary>

<div>

Lists markup items. Each item carries the `id` and `links` of a markup item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listMarkupItems('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createMarkupItem</summary>

<div>

Creates a markup item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>MarkupItem</code> | Yes | Fields of the markup item. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createMarkupItem({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/markupItem/647"}
```

</div>

</details>

<details>
<summary>updateMarkupItem</summary>

<div>

Updates the given fields of a markup item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the markup item, or its external ID prefixed with `eid:`. |
| `payload` | <code>MarkupItem</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateMarkupItem("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertMarkupItem</summary>

<div>

Creates the markup item with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the markup item, with or without the `eid:` prefix. |
| `payload` | <code>MarkupItem</code> | Yes | Fields of the markup item. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertMarkupItem("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/markupItem/647"}
```

</div>

</details>

<details>
<summary>deleteMarkupItem</summary>

<div>

Deletes a markup item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the markup item, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteMarkupItem("647");
```

</div>

</details>

#### Payment Item

<details>
<summary>getPaymentItem</summary>

<div>

Gets a payment item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the payment item, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `PaymentItem|netsuite:Error`

Sample code:

```ballerina
inventory:PaymentItem paymentItem = check inventoryClient->getPaymentItem("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listPaymentItems</summary>

<div>

Lists payment items. Each item carries the `id` and `links` of a payment item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listPaymentItems('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createPaymentItem</summary>

<div>

Creates a payment item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PaymentItem</code> | Yes | Fields of the payment item. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createPaymentItem({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/paymentItem/647"}
```

</div>

</details>

<details>
<summary>updatePaymentItem</summary>

<div>

Updates the given fields of a payment item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the payment item, or its external ID prefixed with `eid:`. |
| `payload` | <code>PaymentItem</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updatePaymentItem("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertPaymentItem</summary>

<div>

Creates the payment item with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the payment item, with or without the `eid:` prefix. |
| `payload` | <code>PaymentItem</code> | Yes | Fields of the payment item. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertPaymentItem("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/paymentItem/647"}
```

</div>

</details>

<details>
<summary>deletePaymentItem</summary>

<div>

Deletes a payment item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the payment item, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deletePaymentItem("647");
```

</div>

</details>

#### Subtotal Item

<details>
<summary>getSubtotalItem</summary>

<div>

Gets a subtotal item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the subtotal item, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `SubtotalItem|netsuite:Error`

Sample code:

```ballerina
inventory:SubtotalItem subtotalItem = check inventoryClient->getSubtotalItem("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listSubtotalItems</summary>

<div>

Lists subtotal items. Each item carries the `id` and `links` of a subtotal item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listSubtotalItems('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createSubtotalItem</summary>

<div>

Creates a subtotal item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SubtotalItem</code> | Yes | Fields of the subtotal item. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createSubtotalItem({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/subtotalItem/647"}
```

</div>

</details>

<details>
<summary>updateSubtotalItem</summary>

<div>

Updates the given fields of a subtotal item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the subtotal item, or its external ID prefixed with `eid:`. |
| `payload` | <code>SubtotalItem</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateSubtotalItem("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertSubtotalItem</summary>

<div>

Creates the subtotal item with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the subtotal item, with or without the `eid:` prefix. |
| `payload` | <code>SubtotalItem</code> | Yes | Fields of the subtotal item. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertSubtotalItem("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/subtotalItem/647"}
```

</div>

</details>

<details>
<summary>deleteSubtotalItem</summary>

<div>

Deletes a subtotal item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the subtotal item, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteSubtotalItem("647");
```

</div>

</details>

#### Download Item

<details>
<summary>getDownloadItem</summary>

<div>

Gets a download item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the download item, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `DownloadItem|netsuite:Error`

Sample code:

```ballerina
inventory:DownloadItem downloadItem = check inventoryClient->getDownloadItem("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listDownloadItems</summary>

<div>

Lists download items. Each item carries the `id` and `links` of a download item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listDownloadItems('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createDownloadItem</summary>

<div>

Creates a download item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>DownloadItem</code> | Yes | Fields of the download item. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createDownloadItem({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/downloadItem/647"}
```

</div>

</details>

<details>
<summary>updateDownloadItem</summary>

<div>

Updates the given fields of a download item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the download item, or its external ID prefixed with `eid:`. |
| `payload` | <code>DownloadItem</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateDownloadItem("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertDownloadItem</summary>

<div>

Creates the download item with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the download item, with or without the `eid:` prefix. |
| `payload` | <code>DownloadItem</code> | Yes | Fields of the download item. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertDownloadItem("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/downloadItem/647"}
```

</div>

</details>

<details>
<summary>deleteDownloadItem</summary>

<div>

Deletes a download item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the download item, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteDownloadItem("647");
```

</div>

</details>

#### Gift Certificate Item

<details>
<summary>getGiftCertificateItem</summary>

<div>

Gets a gift certificate item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the gift certificate item, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `GiftCertificateItem|netsuite:Error`

Sample code:

```ballerina
inventory:GiftCertificateItem giftCertificateItem = check inventoryClient->getGiftCertificateItem("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listGiftCertificateItems</summary>

<div>

Lists gift certificate items. Each item carries the `id` and `links` of a gift certificate item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listGiftCertificateItems('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createGiftCertificateItem</summary>

<div>

Creates a gift certificate item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>GiftCertificateItem</code> | Yes | Fields of the gift certificate item. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createGiftCertificateItem({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/giftCertificateItem/647"}
```

</div>

</details>

<details>
<summary>updateGiftCertificateItem</summary>

<div>

Updates the given fields of a gift certificate item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the gift certificate item, or its external ID prefixed with `eid:`. |
| `payload` | <code>GiftCertificateItem</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateGiftCertificateItem("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertGiftCertificateItem</summary>

<div>

Creates the gift certificate item with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the gift certificate item, with or without the `eid:` prefix. |
| `payload` | <code>GiftCertificateItem</code> | Yes | Fields of the gift certificate item. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertGiftCertificateItem("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/giftCertificateItem/647"}
```

</div>

</details>

<details>
<summary>deleteGiftCertificateItem</summary>

<div>

Deletes a gift certificate item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the gift certificate item, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteGiftCertificateItem("647");
```

</div>

</details>

#### Gift Certificate

<details>
<summary>getGiftCertificate</summary>

<div>

Gets a gift certificate.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the gift certificate, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `GiftCertificate|netsuite:Error`

Sample code:

```ballerina
inventory:GiftCertificate giftCertificate = check inventoryClient->getGiftCertificate("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listGiftCertificates</summary>

<div>

Lists gift certificates. Each item carries the `id` and `links` of a gift certificate.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listGiftCertificates('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>updateGiftCertificate</summary>

<div>

Updates the given fields of a gift certificate.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the gift certificate, or its external ID prefixed with `eid:`. |
| `payload` | <code>GiftCertificate</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateGiftCertificate("647", {});
```

</div>

</details>

<details>
<summary>upsertGiftCertificate</summary>

<div>

Creates the gift certificate with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the gift certificate, with or without the `eid:` prefix. |
| `payload` | <code>GiftCertificate</code> | Yes | Fields of the gift certificate. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertGiftCertificate("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/giftCertificate/647"}
```

</div>

</details>

#### Item Collection

<details>
<summary>getItemCollection</summary>

<div>

Gets an item collection.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the item collection, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `ItemCollection|netsuite:Error`

Sample code:

```ballerina
inventory:ItemCollection itemCollection = check inventoryClient->getItemCollection("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listItemCollections</summary>

<div>

Lists item collections. Each item carries the `id` and `links` of an item collection.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listItemCollections('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createItemCollection</summary>

<div>

Creates an item collection.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ItemCollection</code> | Yes | Fields of the item collection. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createItemCollection({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/itemCollection/647"}
```

</div>

</details>

<details>
<summary>updateItemCollection</summary>

<div>

Updates the given fields of an item collection.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the item collection, or its external ID prefixed with `eid:`. |
| `payload` | <code>ItemCollection</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateItemCollection("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertItemCollection</summary>

<div>

Creates the item collection with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the item collection, with or without the `eid:` prefix. |
| `payload` | <code>ItemCollection</code> | Yes | Fields of the item collection. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertItemCollection("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/itemCollection/647"}
```

</div>

</details>

<details>
<summary>deleteItemCollection</summary>

<div>

Deletes an item collection.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the item collection, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteItemCollection("647");
```

</div>

</details>

#### Item Revision

<details>
<summary>getItemRevision</summary>

<div>

Gets an item revision.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the item revision, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `ItemRevision|netsuite:Error`

Sample code:

```ballerina
inventory:ItemRevision itemRevision = check inventoryClient->getItemRevision("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listItemRevisions</summary>

<div>

Lists item revisions. Each item carries the `id` and `links` of an item revision.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listItemRevisions('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createItemRevision</summary>

<div>

Creates an item revision.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ItemRevision</code> | Yes | Fields of the item revision. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createItemRevision({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/itemRevision/647"}
```

</div>

</details>

<details>
<summary>updateItemRevision</summary>

<div>

Updates the given fields of an item revision.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the item revision, or its external ID prefixed with `eid:`. |
| `payload` | <code>ItemRevision</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateItemRevision("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertItemRevision</summary>

<div>

Creates the item revision with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the item revision, with or without the `eid:` prefix. |
| `payload` | <code>ItemRevision</code> | Yes | Fields of the item revision. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertItemRevision("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/itemRevision/647"}
```

</div>

</details>

<details>
<summary>deleteItemRevision</summary>

<div>

Deletes an item revision.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the item revision, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteItemRevision("647");
```

</div>

</details>

#### Units Type

<details>
<summary>getUnitsType</summary>

<div>

Gets an units type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the units type, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `UnitsType|netsuite:Error`

Sample code:

```ballerina
inventory:UnitsType unitsType = check inventoryClient->getUnitsType("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listUnitsTypes</summary>

<div>

Lists units types. Each item carries the `id` and `links` of an units type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listUnitsTypes('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createUnitsType</summary>

<div>

Creates an units type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UnitsType</code> | Yes | Fields of the units type. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createUnitsType({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/unitsType/647"}
```

</div>

</details>

<details>
<summary>updateUnitsType</summary>

<div>

Updates the given fields of an units type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the units type, or its external ID prefixed with `eid:`. |
| `payload` | <code>UnitsType</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateUnitsType("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertUnitsType</summary>

<div>

Creates the units type with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the units type, with or without the `eid:` prefix. |
| `payload` | <code>UnitsType</code> | Yes | Fields of the units type. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertUnitsType("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/unitsType/647"}
```

</div>

</details>

<details>
<summary>deleteUnitsType</summary>

<div>

Deletes an units type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the units type, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteUnitsType("647");
```

</div>

</details>

#### Price Level

<details>
<summary>getPriceLevel</summary>

<div>

Gets a price level.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the price level, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `PriceLevel|netsuite:Error`

Sample code:

```ballerina
inventory:PriceLevel priceLevel = check inventoryClient->getPriceLevel("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listPriceLevels</summary>

<div>

Lists price levels. Each item carries the `id` and `links` of a price level.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listPriceLevels('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createPriceLevel</summary>

<div>

Creates a price level.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PriceLevel</code> | Yes | Fields of the price level. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createPriceLevel({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/priceLevel/647"}
```

</div>

</details>

<details>
<summary>updatePriceLevel</summary>

<div>

Updates the given fields of a price level.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the price level, or its external ID prefixed with `eid:`. |
| `payload` | <code>PriceLevel</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updatePriceLevel("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertPriceLevel</summary>

<div>

Creates the price level with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the price level, with or without the `eid:` prefix. |
| `payload` | <code>PriceLevel</code> | Yes | Fields of the price level. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertPriceLevel("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/priceLevel/647"}
```

</div>

</details>

<details>
<summary>deletePriceLevel</summary>

<div>

Deletes a price level.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the price level, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deletePriceLevel("647");
```

</div>

</details>

#### Pricing Group

<details>
<summary>getPricingGroup</summary>

<div>

Gets a pricing group.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the pricing group, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `PricingGroup|netsuite:Error`

Sample code:

```ballerina
inventory:PricingGroup pricingGroup = check inventoryClient->getPricingGroup("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listPricingGroups</summary>

<div>

Lists pricing groups. Each item carries the `id` and `links` of a pricing group.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listPricingGroups('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createPricingGroup</summary>

<div>

Creates a pricing group.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PricingGroup</code> | Yes | Fields of the pricing group. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createPricingGroup({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/pricingGroup/647"}
```

</div>

</details>

<details>
<summary>updatePricingGroup</summary>

<div>

Updates the given fields of a pricing group.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the pricing group, or its external ID prefixed with `eid:`. |
| `payload` | <code>PricingGroup</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updatePricingGroup("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertPricingGroup</summary>

<div>

Creates the pricing group with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the pricing group, with or without the `eid:` prefix. |
| `payload` | <code>PricingGroup</code> | Yes | Fields of the pricing group. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertPricingGroup("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/pricingGroup/647"}
```

</div>

</details>

<details>
<summary>deletePricingGroup</summary>

<div>

Deletes a pricing group.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the pricing group, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deletePricingGroup("647");
```

</div>

</details>

#### Cost Category

<details>
<summary>getCostCategory</summary>

<div>

Gets a cost category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the cost category, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CostCategory|netsuite:Error`

Sample code:

```ballerina
inventory:CostCategory costCategory = check inventoryClient->getCostCategory("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCostCategories</summary>

<div>

Lists cost categories. Each item carries the `id` and `links` of a cost category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listCostCategories('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createCostCategory</summary>

<div>

Creates a cost category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CostCategory</code> | Yes | Fields of the cost category. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createCostCategory({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/costCategory/647"}
```

</div>

</details>

<details>
<summary>updateCostCategory</summary>

<div>

Updates the given fields of a cost category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the cost category, or its external ID prefixed with `eid:`. |
| `payload` | <code>CostCategory</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateCostCategory("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertCostCategory</summary>

<div>

Creates the cost category with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the cost category, with or without the `eid:` prefix. |
| `payload` | <code>CostCategory</code> | Yes | Fields of the cost category. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertCostCategory("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/costCategory/647"}
```

</div>

</details>

<details>
<summary>deleteCostCategory</summary>

<div>

Deletes a cost category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the cost category, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteCostCategory("647");
```

</div>

</details>

#### Merchandise Hierarchy Level

<details>
<summary>getMerchandiseHierarchyLevel</summary>

<div>

Gets a merchandise hierarchy level.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the merchandise hierarchy level, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `MerchandiseHierarchyLevel|netsuite:Error`

Sample code:

```ballerina
inventory:MerchandiseHierarchyLevel merchandiseHierarchyLevel = check inventoryClient->getMerchandiseHierarchyLevel("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listMerchandiseHierarchyLevels</summary>

<div>

Lists merchandise hierarchy levels. Each item carries the `id` and `links` of a merchandise hierarchy level.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listMerchandiseHierarchyLevels('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createMerchandiseHierarchyLevel</summary>

<div>

Creates a merchandise hierarchy level.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>MerchandiseHierarchyLevel</code> | Yes | Fields of the merchandise hierarchy level. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createMerchandiseHierarchyLevel({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/merchandiseHierarchyLevel/647"}
```

</div>

</details>

<details>
<summary>updateMerchandiseHierarchyLevel</summary>

<div>

Updates the given fields of a merchandise hierarchy level.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the merchandise hierarchy level, or its external ID prefixed with `eid:`. |
| `payload` | <code>MerchandiseHierarchyLevel</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateMerchandiseHierarchyLevel("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertMerchandiseHierarchyLevel</summary>

<div>

Creates the merchandise hierarchy level with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the merchandise hierarchy level, with or without the `eid:` prefix. |
| `payload` | <code>MerchandiseHierarchyLevel</code> | Yes | Fields of the merchandise hierarchy level. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertMerchandiseHierarchyLevel("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/merchandiseHierarchyLevel/647"}
```

</div>

</details>

<details>
<summary>deleteMerchandiseHierarchyLevel</summary>

<div>

Deletes a merchandise hierarchy level.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the merchandise hierarchy level, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteMerchandiseHierarchyLevel("647");
```

</div>

</details>

#### Merchandise Hierarchy Node

<details>
<summary>getMerchandiseHierarchyNode</summary>

<div>

Gets a merchandise hierarchy node.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the merchandise hierarchy node, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `MerchandiseHierarchyNode|netsuite:Error`

Sample code:

```ballerina
inventory:MerchandiseHierarchyNode merchandiseHierarchyNode = check inventoryClient->getMerchandiseHierarchyNode("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listMerchandiseHierarchyNodes</summary>

<div>

Lists merchandise hierarchy nodes. Each item carries the `id` and `links` of a merchandise hierarchy node.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listMerchandiseHierarchyNodes('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createMerchandiseHierarchyNode</summary>

<div>

Creates a merchandise hierarchy node.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>MerchandiseHierarchyNode</code> | Yes | Fields of the merchandise hierarchy node. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createMerchandiseHierarchyNode({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/merchandiseHierarchyNode/647"}
```

</div>

</details>

<details>
<summary>updateMerchandiseHierarchyNode</summary>

<div>

Updates the given fields of a merchandise hierarchy node.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the merchandise hierarchy node, or its external ID prefixed with `eid:`. |
| `payload` | <code>MerchandiseHierarchyNode</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateMerchandiseHierarchyNode("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertMerchandiseHierarchyNode</summary>

<div>

Creates the merchandise hierarchy node with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the merchandise hierarchy node, with or without the `eid:` prefix. |
| `payload` | <code>MerchandiseHierarchyNode</code> | Yes | Fields of the merchandise hierarchy node. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertMerchandiseHierarchyNode("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/merchandiseHierarchyNode/647"}
```

</div>

</details>

<details>
<summary>deleteMerchandiseHierarchyNode</summary>

<div>

Deletes a merchandise hierarchy node.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the merchandise hierarchy node, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteMerchandiseHierarchyNode("647");
```

</div>

</details>

#### Merchandise Hierarchy Version

<details>
<summary>getMerchandiseHierarchyVersion</summary>

<div>

Gets a merchandise hierarchy version.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the merchandise hierarchy version, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `MerchandiseHierarchyVersion|netsuite:Error`

Sample code:

```ballerina
inventory:MerchandiseHierarchyVersion merchandiseHierarchyVersion = check inventoryClient->getMerchandiseHierarchyVersion("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listMerchandiseHierarchyVersions</summary>

<div>

Lists merchandise hierarchy versions. Each item carries the `id` and `links` of a merchandise hierarchy version.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listMerchandiseHierarchyVersions('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createMerchandiseHierarchyVersion</summary>

<div>

Creates a merchandise hierarchy version.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>MerchandiseHierarchyVersion</code> | Yes | Fields of the merchandise hierarchy version. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createMerchandiseHierarchyVersion({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/merchandiseHierarchyVersion/647"}
```

</div>

</details>

<details>
<summary>updateMerchandiseHierarchyVersion</summary>

<div>

Updates the given fields of a merchandise hierarchy version.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the merchandise hierarchy version, or its external ID prefixed with `eid:`. |
| `payload` | <code>MerchandiseHierarchyVersion</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateMerchandiseHierarchyVersion("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertMerchandiseHierarchyVersion</summary>

<div>

Creates the merchandise hierarchy version with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the merchandise hierarchy version, with or without the `eid:` prefix. |
| `payload` | <code>MerchandiseHierarchyVersion</code> | Yes | Fields of the merchandise hierarchy version. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertMerchandiseHierarchyVersion("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/merchandiseHierarchyVersion/647"}
```

</div>

</details>

<details>
<summary>deleteMerchandiseHierarchyVersion</summary>

<div>

Deletes a merchandise hierarchy version.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the merchandise hierarchy version, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteMerchandiseHierarchyVersion("647");
```

</div>

</details>

#### Commerce Category

<details>
<summary>getCommerceCategory</summary>

<div>

Gets a commerce category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the commerce category, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CommerceCategory|netsuite:Error`

Sample code:

```ballerina
inventory:CommerceCategory commerceCategory = check inventoryClient->getCommerceCategory("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCommerceCategories</summary>

<div>

Lists commerce categories. Each item carries the `id` and `links` of a commerce category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listCommerceCategories('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createCommerceCategory</summary>

<div>

Creates a commerce category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CommerceCategory</code> | Yes | Fields of the commerce category. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createCommerceCategory({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/commerceCategory/647"}
```

</div>

</details>

<details>
<summary>updateCommerceCategory</summary>

<div>

Updates the given fields of a commerce category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the commerce category, or its external ID prefixed with `eid:`. |
| `payload` | <code>CommerceCategory</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateCommerceCategory("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertCommerceCategory</summary>

<div>

Creates the commerce category with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the commerce category, with or without the `eid:` prefix. |
| `payload` | <code>CommerceCategory</code> | Yes | Fields of the commerce category. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertCommerceCategory("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/commerceCategory/647"}
```

</div>

</details>

<details>
<summary>deleteCommerceCategory</summary>

<div>

Deletes a commerce category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the commerce category, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteCommerceCategory("647");
```

</div>

</details>

#### Site Category

<details>
<summary>getSiteCategory</summary>

<div>

Gets a site category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the site category, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `SiteCategory|netsuite:Error`

Sample code:

```ballerina
inventory:SiteCategory siteCategory = check inventoryClient->getSiteCategory("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listSiteCategories</summary>

<div>

Lists site categories. Each item carries the `id` and `links` of a site category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listSiteCategories('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createSiteCategory</summary>

<div>

Creates a site category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SiteCategory</code> | Yes | Fields of the site category. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createSiteCategory({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/siteCategory/647"}
```

</div>

</details>

<details>
<summary>updateSiteCategory</summary>

<div>

Updates the given fields of a site category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the site category, or its external ID prefixed with `eid:`. |
| `payload` | <code>SiteCategory</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateSiteCategory("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertSiteCategory</summary>

<div>

Creates the site category with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the site category, with or without the `eid:` prefix. |
| `payload` | <code>SiteCategory</code> | Yes | Fields of the site category. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertSiteCategory("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/siteCategory/647"}
```

</div>

</details>

<details>
<summary>deleteSiteCategory</summary>

<div>

Deletes a site category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the site category, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteSiteCategory("647");
```

</div>

</details>

#### Ship Item

<details>
<summary>getShipItem</summary>

<div>

Gets a ship item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the ship item, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `ShipItem|netsuite:Error`

Sample code:

```ballerina
inventory:ShipItem shipItem = check inventoryClient->getShipItem("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listShipItems</summary>

<div>

Lists ship items. Each item carries the `id` and `links` of a ship item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listShipItems('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createShipItem</summary>

<div>

Creates a ship item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ShipItem</code> | Yes | Fields of the ship item. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createShipItem({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/shipItem/647"}
```

</div>

</details>

<details>
<summary>updateShipItem</summary>

<div>

Updates the given fields of a ship item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the ship item, or its external ID prefixed with `eid:`. |
| `payload` | <code>ShipItem</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateShipItem("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertShipItem</summary>

<div>

Creates the ship item with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the ship item, with or without the `eid:` prefix. |
| `payload` | <code>ShipItem</code> | Yes | Fields of the ship item. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertShipItem("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/shipItem/647"}
```

</div>

</details>

<details>
<summary>deleteShipItem</summary>

<div>

Deletes a ship item.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the ship item, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteShipItem("647");
```

</div>

</details>

#### Bin

<details>
<summary>getBin</summary>

<div>

Gets a bin.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the bin, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Bin|netsuite:Error`

Sample code:

```ballerina
inventory:Bin bin = check inventoryClient->getBin("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listBins</summary>

<div>

Lists bins. Each item carries the `id` and `links` of a bin.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listBins('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createBin</summary>

<div>

Creates a bin.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Bin</code> | Yes | Fields of the bin. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createBin({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/bin/647"}
```

</div>

</details>

<details>
<summary>updateBin</summary>

<div>

Updates the given fields of a bin.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the bin, or its external ID prefixed with `eid:`. |
| `payload` | <code>Bin</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateBin("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertBin</summary>

<div>

Creates the bin with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the bin, with or without the `eid:` prefix. |
| `payload` | <code>Bin</code> | Yes | Fields of the bin. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertBin("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/bin/647"}
```

</div>

</details>

<details>
<summary>deleteBin</summary>

<div>

Deletes a bin.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the bin, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteBin("647");
```

</div>

</details>

#### Bin Transfer

<details>
<summary>getBinTransfer</summary>

<div>

Gets a bin transfer.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the bin transfer, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `BinTransfer|netsuite:Error`

Sample code:

```ballerina
inventory:BinTransfer binTransfer = check inventoryClient->getBinTransfer("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listBinTransfers</summary>

<div>

Lists bin transfers. Each item carries the `id` and `links` of a bin transfer.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listBinTransfers('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createBinTransfer</summary>

<div>

Creates a bin transfer.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BinTransfer</code> | Yes | Fields of the bin transfer. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createBinTransfer({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/binTransfer/647"}
```

</div>

</details>

<details>
<summary>updateBinTransfer</summary>

<div>

Updates the given fields of a bin transfer.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the bin transfer, or its external ID prefixed with `eid:`. |
| `payload` | <code>BinTransfer</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateBinTransfer("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertBinTransfer</summary>

<div>

Creates the bin transfer with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the bin transfer, with or without the `eid:` prefix. |
| `payload` | <code>BinTransfer</code> | Yes | Fields of the bin transfer. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertBinTransfer("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/binTransfer/647"}
```

</div>

</details>

<details>
<summary>deleteBinTransfer</summary>

<div>

Deletes a bin transfer.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the bin transfer, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteBinTransfer("647");
```

</div>

</details>

#### Bin Worksheet

<details>
<summary>getBinWorksheet</summary>

<div>

Gets a bin worksheet.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the bin worksheet, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `BinWorksheet|netsuite:Error`

Sample code:

```ballerina
inventory:BinWorksheet binWorksheet = check inventoryClient->getBinWorksheet("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listBinWorksheets</summary>

<div>

Lists bin worksheets. Each item carries the `id` and `links` of a bin worksheet.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listBinWorksheets('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createBinWorksheet</summary>

<div>

Creates a bin worksheet.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BinWorksheet</code> | Yes | Fields of the bin worksheet. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createBinWorksheet({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/binWorksheet/647"}
```

</div>

</details>

<details>
<summary>updateBinWorksheet</summary>

<div>

Updates the given fields of a bin worksheet.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the bin worksheet, or its external ID prefixed with `eid:`. |
| `payload` | <code>BinWorksheet</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateBinWorksheet("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertBinWorksheet</summary>

<div>

Creates the bin worksheet with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the bin worksheet, with or without the `eid:` prefix. |
| `payload` | <code>BinWorksheet</code> | Yes | Fields of the bin worksheet. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertBinWorksheet("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/binWorksheet/647"}
```

</div>

</details>

<details>
<summary>deleteBinWorksheet</summary>

<div>

Deletes a bin worksheet.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the bin worksheet, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteBinWorksheet("647");
```

</div>

</details>

#### Inventory Adjustment

<details>
<summary>getInventoryAdjustment</summary>

<div>

Gets an inventory adjustment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the inventory adjustment, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `InventoryAdjustment|netsuite:Error`

Sample code:

```ballerina
inventory:InventoryAdjustment inventoryAdjustment = check inventoryClient->getInventoryAdjustment("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listInventoryAdjustments</summary>

<div>

Lists inventory adjustments. Each item carries the `id` and `links` of an inventory adjustment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listInventoryAdjustments('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createInventoryAdjustment</summary>

<div>

Creates an inventory adjustment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>InventoryAdjustment</code> | Yes | Fields of the inventory adjustment. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createInventoryAdjustment({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/inventoryAdjustment/647"}
```

</div>

</details>

<details>
<summary>updateInventoryAdjustment</summary>

<div>

Updates the given fields of an inventory adjustment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the inventory adjustment, or its external ID prefixed with `eid:`. |
| `payload` | <code>InventoryAdjustment</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateInventoryAdjustment("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertInventoryAdjustment</summary>

<div>

Creates the inventory adjustment with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the inventory adjustment, with or without the `eid:` prefix. |
| `payload` | <code>InventoryAdjustment</code> | Yes | Fields of the inventory adjustment. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertInventoryAdjustment("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/inventoryAdjustment/647"}
```

</div>

</details>

<details>
<summary>deleteInventoryAdjustment</summary>

<div>

Deletes an inventory adjustment.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the inventory adjustment, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteInventoryAdjustment("647");
```

</div>

</details>

#### Inventory Cost Revaluation

<details>
<summary>getInventoryCostRevaluation</summary>

<div>

Gets an inventory cost revaluation.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the inventory cost revaluation, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `InventoryCostRevaluation|netsuite:Error`

Sample code:

```ballerina
inventory:InventoryCostRevaluation inventoryCostRevaluation = check inventoryClient->getInventoryCostRevaluation("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listInventoryCostRevaluations</summary>

<div>

Lists inventory cost revaluations. Each item carries the `id` and `links` of an inventory cost revaluation.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listInventoryCostRevaluations('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createInventoryCostRevaluation</summary>

<div>

Creates an inventory cost revaluation.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>InventoryCostRevaluation</code> | Yes | Fields of the inventory cost revaluation. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createInventoryCostRevaluation({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/inventoryCostRevaluation/647"}
```

</div>

</details>

<details>
<summary>updateInventoryCostRevaluation</summary>

<div>

Updates the given fields of an inventory cost revaluation.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the inventory cost revaluation, or its external ID prefixed with `eid:`. |
| `payload` | <code>InventoryCostRevaluation</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateInventoryCostRevaluation("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertInventoryCostRevaluation</summary>

<div>

Creates the inventory cost revaluation with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the inventory cost revaluation, with or without the `eid:` prefix. |
| `payload` | <code>InventoryCostRevaluation</code> | Yes | Fields of the inventory cost revaluation. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertInventoryCostRevaluation("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/inventoryCostRevaluation/647"}
```

</div>

</details>

<details>
<summary>deleteInventoryCostRevaluation</summary>

<div>

Deletes an inventory cost revaluation.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the inventory cost revaluation, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteInventoryCostRevaluation("647");
```

</div>

</details>

#### Inventory Count

<details>
<summary>getInventoryCount</summary>

<div>

Gets an inventory count.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the inventory count, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `InventoryCount|netsuite:Error`

Sample code:

```ballerina
inventory:InventoryCount inventoryCount = check inventoryClient->getInventoryCount("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listInventoryCounts</summary>

<div>

Lists inventory counts. Each item carries the `id` and `links` of an inventory count.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listInventoryCounts('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createInventoryCount</summary>

<div>

Creates an inventory count.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>InventoryCount</code> | Yes | Fields of the inventory count. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createInventoryCount({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/inventoryCount/647"}
```

</div>

</details>

<details>
<summary>updateInventoryCount</summary>

<div>

Updates the given fields of an inventory count.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the inventory count, or its external ID prefixed with `eid:`. |
| `payload` | <code>InventoryCount</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateInventoryCount("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertInventoryCount</summary>

<div>

Creates the inventory count with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the inventory count, with or without the `eid:` prefix. |
| `payload` | <code>InventoryCount</code> | Yes | Fields of the inventory count. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertInventoryCount("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/inventoryCount/647"}
```

</div>

</details>

<details>
<summary>deleteInventoryCount</summary>

<div>

Deletes an inventory count.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the inventory count, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteInventoryCount("647");
```

</div>

</details>

#### Inventory Number

<details>
<summary>getInventoryNumber</summary>

<div>

Gets an inventory number.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the inventory number, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `InventoryNumber|netsuite:Error`

Sample code:

```ballerina
inventory:InventoryNumber inventoryNumber = check inventoryClient->getInventoryNumber("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listInventoryNumbers</summary>

<div>

Lists inventory numbers. Each item carries the `id` and `links` of an inventory number.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listInventoryNumbers('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>updateInventoryNumber</summary>

<div>

Updates the given fields of an inventory number.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the inventory number, or its external ID prefixed with `eid:`. |
| `payload` | <code>InventoryNumber</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateInventoryNumber("647", {});
```

</div>

</details>

#### Inventory Status

<details>
<summary>getInventoryStatus</summary>

<div>

Gets an inventory status.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the inventory status, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `InventoryStatus|netsuite:Error`

Sample code:

```ballerina
inventory:InventoryStatus inventoryStatus = check inventoryClient->getInventoryStatus("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listInventoryStatuses</summary>

<div>

Lists inventory statuses. Each item carries the `id` and `links` of an inventory status.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listInventoryStatuses('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createInventoryStatus</summary>

<div>

Creates an inventory status.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>InventoryStatus</code> | Yes | Fields of the inventory status. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createInventoryStatus({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/inventoryStatus/647"}
```

</div>

</details>

<details>
<summary>updateInventoryStatus</summary>

<div>

Updates the given fields of an inventory status.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the inventory status, or its external ID prefixed with `eid:`. |
| `payload` | <code>InventoryStatus</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateInventoryStatus("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertInventoryStatus</summary>

<div>

Creates the inventory status with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the inventory status, with or without the `eid:` prefix. |
| `payload` | <code>InventoryStatus</code> | Yes | Fields of the inventory status. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertInventoryStatus("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/inventoryStatus/647"}
```

</div>

</details>

<details>
<summary>deleteInventoryStatus</summary>

<div>

Deletes an inventory status.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the inventory status, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteInventoryStatus("647");
```

</div>

</details>

#### Inventory Transfer

<details>
<summary>getInventoryTransfer</summary>

<div>

Gets an inventory transfer.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the inventory transfer, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `InventoryTransfer|netsuite:Error`

Sample code:

```ballerina
inventory:InventoryTransfer inventoryTransfer = check inventoryClient->getInventoryTransfer("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listInventoryTransfers</summary>

<div>

Lists inventory transfers. Each item carries the `id` and `links` of an inventory transfer.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listInventoryTransfers('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createInventoryTransfer</summary>

<div>

Creates an inventory transfer.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>InventoryTransfer</code> | Yes | Fields of the inventory transfer. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createInventoryTransfer({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/inventoryTransfer/647"}
```

</div>

</details>

<details>
<summary>updateInventoryTransfer</summary>

<div>

Updates the given fields of an inventory transfer.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the inventory transfer, or its external ID prefixed with `eid:`. |
| `payload` | <code>InventoryTransfer</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateInventoryTransfer("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertInventoryTransfer</summary>

<div>

Creates the inventory transfer with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the inventory transfer, with or without the `eid:` prefix. |
| `payload` | <code>InventoryTransfer</code> | Yes | Fields of the inventory transfer. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertInventoryTransfer("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/inventoryTransfer/647"}
```

</div>

</details>

<details>
<summary>deleteInventoryTransfer</summary>

<div>

Deletes an inventory transfer.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the inventory transfer, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteInventoryTransfer("647");
```

</div>

</details>

#### Transfer Order

<details>
<summary>getTransferOrder</summary>

<div>

Gets a transfer order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the transfer order, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `TransferOrder|netsuite:Error`

Sample code:

```ballerina
inventory:TransferOrder transferOrder = check inventoryClient->getTransferOrder("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listTransferOrders</summary>

<div>

Lists transfer orders. Each item carries the `id` and `links` of a transfer order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listTransferOrders('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createTransferOrder</summary>

<div>

Creates a transfer order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>TransferOrder</code> | Yes | Fields of the transfer order. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createTransferOrder({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/transferOrder/647"}
```

</div>

</details>

<details>
<summary>updateTransferOrder</summary>

<div>

Updates the given fields of a transfer order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the transfer order, or its external ID prefixed with `eid:`. |
| `payload` | <code>TransferOrder</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateTransferOrder("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertTransferOrder</summary>

<div>

Creates the transfer order with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the transfer order, with or without the `eid:` prefix. |
| `payload` | <code>TransferOrder</code> | Yes | Fields of the transfer order. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertTransferOrder("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/transferOrder/647"}
```

</div>

</details>

<details>
<summary>deleteTransferOrder</summary>

<div>

Deletes a transfer order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the transfer order, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteTransferOrder("647");
```

</div>

</details>

<details>
<summary>transformTransferOrderToItemFulfillment</summary>

<div>

Creates an item fulfillment from a transfer order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the transfer order, or its external ID prefixed with `eid:`. |
| `payload` | <code>ItemFulfillment</code> | No | Fields to set on the new item fulfillment. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check inventoryClient->transformTransferOrderToItemFulfillment("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/itemFulfillment/812"}
```

</div>

</details>

<details>
<summary>transformTransferOrderToItemReceipt</summary>

<div>

Creates an item receipt from a transfer order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the transfer order, or its external ID prefixed with `eid:`. |
| `payload` | <code>ItemReceipt</code> | No | Fields to set on the new item receipt. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check inventoryClient->transformTransferOrderToItemReceipt("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/itemReceipt/812"}
```

</div>

</details>

#### Intercompany Transfer Order

<details>
<summary>getIntercompanyTransferOrder</summary>

<div>

Gets an intercompany transfer order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the intercompany transfer order, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `IntercompanyTransferOrder|netsuite:Error`

Sample code:

```ballerina
inventory:IntercompanyTransferOrder intercompanyTransferOrder = check inventoryClient->getIntercompanyTransferOrder("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listIntercompanyTransferOrders</summary>

<div>

Lists intercompany transfer orders. Each item carries the `id` and `links` of an intercompany transfer order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check inventoryClient->listIntercompanyTransferOrders('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createIntercompanyTransferOrder</summary>

<div>

Creates an intercompany transfer order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>IntercompanyTransferOrder</code> | Yes | Fields of the intercompany transfer order. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check inventoryClient->createIntercompanyTransferOrder({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/intercompanyTransferOrder/647"}
```

</div>

</details>

<details>
<summary>updateIntercompanyTransferOrder</summary>

<div>

Updates the given fields of an intercompany transfer order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the intercompany transfer order, or its external ID prefixed with `eid:`. |
| `payload` | <code>IntercompanyTransferOrder</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->updateIntercompanyTransferOrder("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertIntercompanyTransferOrder</summary>

<div>

Creates the intercompany transfer order with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the intercompany transfer order, with or without the `eid:` prefix. |
| `payload` | <code>IntercompanyTransferOrder</code> | Yes | Fields of the intercompany transfer order. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check inventoryClient->upsertIntercompanyTransferOrder("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/intercompanyTransferOrder/647"}
```

</div>

</details>

<details>
<summary>deleteIntercompanyTransferOrder</summary>

<div>

Deletes an intercompany transfer order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the intercompany transfer order, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check inventoryClient->deleteIntercompanyTransferOrder("647");
```

</div>

</details>

<details>
<summary>transformIntercompanyTransferOrderToItemFulfillment</summary>

<div>

Creates an item fulfillment from an intercompany transfer order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the intercompany transfer order, or its external ID prefixed with `eid:`. |
| `payload` | <code>ItemFulfillment</code> | No | Fields to set on the new item fulfillment. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check inventoryClient->transformIntercompanyTransferOrderToItemFulfillment("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/itemFulfillment/812"}
```

</div>

</details>

<details>
<summary>transformIntercompanyTransferOrderToItemReceipt</summary>

<div>

Creates an item receipt from an intercompany transfer order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the intercompany transfer order, or its external ID prefixed with `eid:`. |
| `payload` | <code>ItemReceipt</code> | No | Fields to set on the new item receipt. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check inventoryClient->transformIntercompanyTransferOrderToItemReceipt("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/itemReceipt/812"}
```

</div>

</details>

