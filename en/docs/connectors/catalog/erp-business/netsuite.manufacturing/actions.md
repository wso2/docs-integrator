---
connector: true
connector_name: "netsuite.manufacturing"
title: "Actions"
toc_max_heading_level: 4
---

# Actions

The Oracle NetSuite Manufacturing connector provides the client. It is built on the Oracle NetSuite connector, whose types it uses for the configuration, the options and the errors.

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Typed operations for the Manufacturing records of Oracle NetSuite: bills of materials, routings, work orders and assembly builds. |

---

## Client

Typed operations for the Manufacturing records of Oracle NetSuite: bills of materials, routings, work orders and assembly builds.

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
import ballerinax/netsuite.manufacturing;

configurable string accountId = ?;
configurable string clientId = ?;
configurable string certificateId = ?;
configurable string privateKeyPath = ?;

manufacturing:Client manufacturingClient = check new ({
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

#### Bom

<details>
<summary>getBom</summary>

<div>

Gets a bill of materials.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the bill of materials, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Bom|netsuite:Error`

Sample code:

```ballerina
manufacturing:Bom bom = check manufacturingClient->getBom("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listBoms</summary>

<div>

Lists bills of materials. Each item carries the `id` and `links` of a bill of materials.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check manufacturingClient->listBoms('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createBom</summary>

<div>

Creates a bill of materials.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Bom</code> | Yes | Fields of the bill of materials. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check manufacturingClient->createBom({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/bom/647"}
```

</div>

</details>

<details>
<summary>updateBom</summary>

<div>

Updates the given fields of a bill of materials.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the bill of materials, or its external ID prefixed with `eid:`. |
| `payload` | <code>Bom</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check manufacturingClient->updateBom("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertBom</summary>

<div>

Creates the bill of materials with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the bill of materials, with or without the `eid:` prefix. |
| `payload` | <code>Bom</code> | Yes | Fields of the bill of materials. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check manufacturingClient->upsertBom("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/bom/647"}
```

</div>

</details>

<details>
<summary>deleteBom</summary>

<div>

Deletes a bill of materials.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the bill of materials, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check manufacturingClient->deleteBom("647");
```

</div>

</details>

#### Bom Revision

<details>
<summary>getBomRevision</summary>

<div>

Gets a bill of materials revision.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the bill of materials revision, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `BomRevision|netsuite:Error`

Sample code:

```ballerina
manufacturing:BomRevision bomRevision = check manufacturingClient->getBomRevision("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listBomRevisions</summary>

<div>

Lists bill of materials revisions. Each item carries the `id` and `links` of a bill of materials revision.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check manufacturingClient->listBomRevisions('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createBomRevision</summary>

<div>

Creates a bill of materials revision.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BomRevision</code> | Yes | Fields of the bill of materials revision. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check manufacturingClient->createBomRevision({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/bomRevision/647"}
```

</div>

</details>

<details>
<summary>updateBomRevision</summary>

<div>

Updates the given fields of a bill of materials revision.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the bill of materials revision, or its external ID prefixed with `eid:`. |
| `payload` | <code>BomRevision</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check manufacturingClient->updateBomRevision("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertBomRevision</summary>

<div>

Creates the bill of materials revision with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the bill of materials revision, with or without the `eid:` prefix. |
| `payload` | <code>BomRevision</code> | Yes | Fields of the bill of materials revision. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check manufacturingClient->upsertBomRevision("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/bomRevision/647"}
```

</div>

</details>

<details>
<summary>deleteBomRevision</summary>

<div>

Deletes a bill of materials revision.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the bill of materials revision, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check manufacturingClient->deleteBomRevision("647");
```

</div>

</details>

#### Manufacturing Cost Template

<details>
<summary>getManufacturingCostTemplate</summary>

<div>

Gets a manufacturing cost template.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the manufacturing cost template, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `ManufacturingCostTemplate|netsuite:Error`

Sample code:

```ballerina
manufacturing:ManufacturingCostTemplate manufacturingCostTemplate = check manufacturingClient->getManufacturingCostTemplate("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listManufacturingCostTemplates</summary>

<div>

Lists manufacturing cost templates. Each item carries the `id` and `links` of a manufacturing cost template.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check manufacturingClient->listManufacturingCostTemplates('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createManufacturingCostTemplate</summary>

<div>

Creates a manufacturing cost template.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ManufacturingCostTemplate</code> | Yes | Fields of the manufacturing cost template. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check manufacturingClient->createManufacturingCostTemplate({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/manufacturingCostTemplate/647"}
```

</div>

</details>

<details>
<summary>updateManufacturingCostTemplate</summary>

<div>

Updates the given fields of a manufacturing cost template.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the manufacturing cost template, or its external ID prefixed with `eid:`. |
| `payload` | <code>ManufacturingCostTemplate</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check manufacturingClient->updateManufacturingCostTemplate("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertManufacturingCostTemplate</summary>

<div>

Creates the manufacturing cost template with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the manufacturing cost template, with or without the `eid:` prefix. |
| `payload` | <code>ManufacturingCostTemplate</code> | Yes | Fields of the manufacturing cost template. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check manufacturingClient->upsertManufacturingCostTemplate("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/manufacturingCostTemplate/647"}
```

</div>

</details>

<details>
<summary>deleteManufacturingCostTemplate</summary>

<div>

Deletes a manufacturing cost template.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the manufacturing cost template, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check manufacturingClient->deleteManufacturingCostTemplate("647");
```

</div>

</details>

#### Manufacturing Routing

<details>
<summary>getManufacturingRouting</summary>

<div>

Gets a manufacturing routing.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the manufacturing routing, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `ManufacturingRouting|netsuite:Error`

Sample code:

```ballerina
manufacturing:ManufacturingRouting manufacturingRouting = check manufacturingClient->getManufacturingRouting("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listManufacturingRoutings</summary>

<div>

Lists manufacturing routings. Each item carries the `id` and `links` of a manufacturing routing.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check manufacturingClient->listManufacturingRoutings('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createManufacturingRouting</summary>

<div>

Creates a manufacturing routing.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ManufacturingRouting</code> | Yes | Fields of the manufacturing routing. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check manufacturingClient->createManufacturingRouting({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/manufacturingRouting/647"}
```

</div>

</details>

<details>
<summary>updateManufacturingRouting</summary>

<div>

Updates the given fields of a manufacturing routing.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the manufacturing routing, or its external ID prefixed with `eid:`. |
| `payload` | <code>ManufacturingRouting</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check manufacturingClient->updateManufacturingRouting("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertManufacturingRouting</summary>

<div>

Creates the manufacturing routing with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the manufacturing routing, with or without the `eid:` prefix. |
| `payload` | <code>ManufacturingRouting</code> | Yes | Fields of the manufacturing routing. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check manufacturingClient->upsertManufacturingRouting("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/manufacturingRouting/647"}
```

</div>

</details>

<details>
<summary>deleteManufacturingRouting</summary>

<div>

Deletes a manufacturing routing.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the manufacturing routing, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check manufacturingClient->deleteManufacturingRouting("647");
```

</div>

</details>

#### Manufacturing Operation Task

<details>
<summary>getManufacturingOperationTask</summary>

<div>

Gets a manufacturing operation task.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the manufacturing operation task, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `ManufacturingOperationTask|netsuite:Error`

Sample code:

```ballerina
manufacturing:ManufacturingOperationTask manufacturingOperationTask = check manufacturingClient->getManufacturingOperationTask("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listManufacturingOperationTasks</summary>

<div>

Lists manufacturing operation tasks. Each item carries the `id` and `links` of a manufacturing operation task.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check manufacturingClient->listManufacturingOperationTasks('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createManufacturingOperationTask</summary>

<div>

Creates a manufacturing operation task.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ManufacturingOperationTask</code> | Yes | Fields of the manufacturing operation task. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check manufacturingClient->createManufacturingOperationTask({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/manufacturingOperationTask/647"}
```

</div>

</details>

<details>
<summary>updateManufacturingOperationTask</summary>

<div>

Updates the given fields of a manufacturing operation task.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the manufacturing operation task, or its external ID prefixed with `eid:`. |
| `payload` | <code>ManufacturingOperationTask</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check manufacturingClient->updateManufacturingOperationTask("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertManufacturingOperationTask</summary>

<div>

Creates the manufacturing operation task with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the manufacturing operation task, with or without the `eid:` prefix. |
| `payload` | <code>ManufacturingOperationTask</code> | Yes | Fields of the manufacturing operation task. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check manufacturingClient->upsertManufacturingOperationTask("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/manufacturingOperationTask/647"}
```

</div>

</details>

<details>
<summary>deleteManufacturingOperationTask</summary>

<div>

Deletes a manufacturing operation task.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the manufacturing operation task, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check manufacturingClient->deleteManufacturingOperationTask("647");
```

</div>

</details>

#### Work Order

<details>
<summary>getWorkOrder</summary>

<div>

Gets a work order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the work order, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `WorkOrder|netsuite:Error`

Sample code:

```ballerina
manufacturing:WorkOrder workOrder = check manufacturingClient->getWorkOrder("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listWorkOrders</summary>

<div>

Lists work orders. Each item carries the `id` and `links` of a work order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check manufacturingClient->listWorkOrders('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createWorkOrder</summary>

<div>

Creates a work order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>WorkOrder</code> | Yes | Fields of the work order. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check manufacturingClient->createWorkOrder({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/workOrder/647"}
```

</div>

</details>

<details>
<summary>updateWorkOrder</summary>

<div>

Updates the given fields of a work order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the work order, or its external ID prefixed with `eid:`. |
| `payload` | <code>WorkOrder</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check manufacturingClient->updateWorkOrder("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertWorkOrder</summary>

<div>

Creates the work order with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the work order, with or without the `eid:` prefix. |
| `payload` | <code>WorkOrder</code> | Yes | Fields of the work order. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check manufacturingClient->upsertWorkOrder("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/workOrder/647"}
```

</div>

</details>

<details>
<summary>deleteWorkOrder</summary>

<div>

Deletes a work order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the work order, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check manufacturingClient->deleteWorkOrder("647");
```

</div>

</details>

<details>
<summary>transformWorkOrderToAssemblyBuild</summary>

<div>

Creates an assembly build from a work order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the work order, or its external ID prefixed with `eid:`. |
| `payload` | <code>AssemblyBuild</code> | No | Fields to set on the new assembly build. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check manufacturingClient->transformWorkOrderToAssemblyBuild("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/assemblyBuild/812"}
```

</div>

</details>

<details>
<summary>transformWorkOrderToWorkOrderClose</summary>

<div>

Creates a work order close from a work order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the work order, or its external ID prefixed with `eid:`. |
| `payload` | <code>WorkOrderClose</code> | No | Fields to set on the new work order close. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check manufacturingClient->transformWorkOrderToWorkOrderClose("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/workOrderClose/812"}
```

</div>

</details>

<details>
<summary>transformWorkOrderToWorkOrderCompletion</summary>

<div>

Creates a work order completion from a work order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the work order, or its external ID prefixed with `eid:`. |
| `payload` | <code>WorkOrderCompletion</code> | No | Fields to set on the new work order completion. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check manufacturingClient->transformWorkOrderToWorkOrderCompletion("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/workOrderCompletion/812"}
```

</div>

</details>

<details>
<summary>transformWorkOrderToWorkOrderIssue</summary>

<div>

Creates a work order issue from a work order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the work order, or its external ID prefixed with `eid:`. |
| `payload` | <code>WorkOrderIssue</code> | No | Fields to set on the new work order issue. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check manufacturingClient->transformWorkOrderToWorkOrderIssue("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/workOrderIssue/812"}
```

</div>

</details>

#### Work Order Issue

<details>
<summary>getWorkOrderIssue</summary>

<div>

Gets a work order issue.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the work order issue, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `WorkOrderIssue|netsuite:Error`

Sample code:

```ballerina
manufacturing:WorkOrderIssue workOrderIssue = check manufacturingClient->getWorkOrderIssue("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listWorkOrderIssues</summary>

<div>

Lists work order issues. Each item carries the `id` and `links` of a work order issue.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check manufacturingClient->listWorkOrderIssues('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createWorkOrderIssue</summary>

<div>

Creates a work order issue.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>WorkOrderIssue</code> | Yes | Fields of the work order issue. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check manufacturingClient->createWorkOrderIssue({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/workOrderIssue/647"}
```

</div>

</details>

<details>
<summary>updateWorkOrderIssue</summary>

<div>

Updates the given fields of a work order issue.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the work order issue, or its external ID prefixed with `eid:`. |
| `payload` | <code>WorkOrderIssue</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check manufacturingClient->updateWorkOrderIssue("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertWorkOrderIssue</summary>

<div>

Creates the work order issue with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the work order issue, with or without the `eid:` prefix. |
| `payload` | <code>WorkOrderIssue</code> | Yes | Fields of the work order issue. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check manufacturingClient->upsertWorkOrderIssue("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/workOrderIssue/647"}
```

</div>

</details>

<details>
<summary>deleteWorkOrderIssue</summary>

<div>

Deletes a work order issue.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the work order issue, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check manufacturingClient->deleteWorkOrderIssue("647");
```

</div>

</details>

#### Work Order Completion

<details>
<summary>getWorkOrderCompletion</summary>

<div>

Gets a work order completion.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the work order completion, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `WorkOrderCompletion|netsuite:Error`

Sample code:

```ballerina
manufacturing:WorkOrderCompletion workOrderCompletion = check manufacturingClient->getWorkOrderCompletion("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listWorkOrderCompletions</summary>

<div>

Lists work order completions. Each item carries the `id` and `links` of a work order completion.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check manufacturingClient->listWorkOrderCompletions('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createWorkOrderCompletion</summary>

<div>

Creates a work order completion.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>WorkOrderCompletion</code> | Yes | Fields of the work order completion. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check manufacturingClient->createWorkOrderCompletion({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/workOrderCompletion/647"}
```

</div>

</details>

<details>
<summary>updateWorkOrderCompletion</summary>

<div>

Updates the given fields of a work order completion.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the work order completion, or its external ID prefixed with `eid:`. |
| `payload` | <code>WorkOrderCompletion</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check manufacturingClient->updateWorkOrderCompletion("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertWorkOrderCompletion</summary>

<div>

Creates the work order completion with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the work order completion, with or without the `eid:` prefix. |
| `payload` | <code>WorkOrderCompletion</code> | Yes | Fields of the work order completion. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check manufacturingClient->upsertWorkOrderCompletion("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/workOrderCompletion/647"}
```

</div>

</details>

<details>
<summary>deleteWorkOrderCompletion</summary>

<div>

Deletes a work order completion.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the work order completion, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check manufacturingClient->deleteWorkOrderCompletion("647");
```

</div>

</details>

#### Work Order Close

<details>
<summary>getWorkOrderClose</summary>

<div>

Gets a work order close.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the work order close, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `WorkOrderClose|netsuite:Error`

Sample code:

```ballerina
manufacturing:WorkOrderClose workOrderClose = check manufacturingClient->getWorkOrderClose("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listWorkOrderCloses</summary>

<div>

Lists work order closes. Each item carries the `id` and `links` of a work order close.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check manufacturingClient->listWorkOrderCloses('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createWorkOrderClose</summary>

<div>

Creates a work order close.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>WorkOrderClose</code> | Yes | Fields of the work order close. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check manufacturingClient->createWorkOrderClose({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/workOrderClose/647"}
```

</div>

</details>

<details>
<summary>updateWorkOrderClose</summary>

<div>

Updates the given fields of a work order close.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the work order close, or its external ID prefixed with `eid:`. |
| `payload` | <code>WorkOrderClose</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check manufacturingClient->updateWorkOrderClose("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertWorkOrderClose</summary>

<div>

Creates the work order close with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the work order close, with or without the `eid:` prefix. |
| `payload` | <code>WorkOrderClose</code> | Yes | Fields of the work order close. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check manufacturingClient->upsertWorkOrderClose("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/workOrderClose/647"}
```

</div>

</details>

<details>
<summary>deleteWorkOrderClose</summary>

<div>

Deletes a work order close.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the work order close, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check manufacturingClient->deleteWorkOrderClose("647");
```

</div>

</details>

#### Assembly Build

<details>
<summary>getAssemblyBuild</summary>

<div>

Gets an assembly build.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the assembly build, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `AssemblyBuild|netsuite:Error`

Sample code:

```ballerina
manufacturing:AssemblyBuild assemblyBuild = check manufacturingClient->getAssemblyBuild("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listAssemblyBuilds</summary>

<div>

Lists assembly builds. Each item carries the `id` and `links` of an assembly build.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check manufacturingClient->listAssemblyBuilds('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createAssemblyBuild</summary>

<div>

Creates an assembly build.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AssemblyBuild</code> | Yes | Fields of the assembly build. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check manufacturingClient->createAssemblyBuild({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/assemblyBuild/647"}
```

</div>

</details>

<details>
<summary>updateAssemblyBuild</summary>

<div>

Updates the given fields of an assembly build.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the assembly build, or its external ID prefixed with `eid:`. |
| `payload` | <code>AssemblyBuild</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check manufacturingClient->updateAssemblyBuild("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertAssemblyBuild</summary>

<div>

Creates the assembly build with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the assembly build, with or without the `eid:` prefix. |
| `payload` | <code>AssemblyBuild</code> | Yes | Fields of the assembly build. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check manufacturingClient->upsertAssemblyBuild("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/assemblyBuild/647"}
```

</div>

</details>

<details>
<summary>deleteAssemblyBuild</summary>

<div>

Deletes an assembly build.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the assembly build, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check manufacturingClient->deleteAssemblyBuild("647");
```

</div>

</details>

<details>
<summary>transformAssemblyBuildToAssemblyUnbuild</summary>

<div>

Creates an assembly unbuild from an assembly build.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the assembly build, or its external ID prefixed with `eid:`. |
| `payload` | <code>AssemblyUnbuild</code> | No | Fields to set on the new assembly unbuild. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check manufacturingClient->transformAssemblyBuildToAssemblyUnbuild("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/assemblyUnbuild/812"}
```

</div>

</details>

#### Assembly Unbuild

<details>
<summary>getAssemblyUnbuild</summary>

<div>

Gets an assembly unbuild.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the assembly unbuild, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `AssemblyUnbuild|netsuite:Error`

Sample code:

```ballerina
manufacturing:AssemblyUnbuild assemblyUnbuild = check manufacturingClient->getAssemblyUnbuild("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listAssemblyUnbuilds</summary>

<div>

Lists assembly unbuilds. Each item carries the `id` and `links` of an assembly unbuild.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check manufacturingClient->listAssemblyUnbuilds('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createAssemblyUnbuild</summary>

<div>

Creates an assembly unbuild.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AssemblyUnbuild</code> | Yes | Fields of the assembly unbuild. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check manufacturingClient->createAssemblyUnbuild({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/assemblyUnbuild/647"}
```

</div>

</details>

<details>
<summary>updateAssemblyUnbuild</summary>

<div>

Updates the given fields of an assembly unbuild.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the assembly unbuild, or its external ID prefixed with `eid:`. |
| `payload` | <code>AssemblyUnbuild</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check manufacturingClient->updateAssemblyUnbuild("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertAssemblyUnbuild</summary>

<div>

Creates the assembly unbuild with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the assembly unbuild, with or without the `eid:` prefix. |
| `payload` | <code>AssemblyUnbuild</code> | Yes | Fields of the assembly unbuild. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check manufacturingClient->upsertAssemblyUnbuild("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/assemblyUnbuild/647"}
```

</div>

</details>

<details>
<summary>deleteAssemblyUnbuild</summary>

<div>

Deletes an assembly unbuild.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the assembly unbuild, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check manufacturingClient->deleteAssemblyUnbuild("647");
```

</div>

</details>

#### Item Supply Plan

<details>
<summary>getItemSupplyPlan</summary>

<div>

Gets an item supply plan.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the item supply plan, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `ItemSupplyPlan|netsuite:Error`

Sample code:

```ballerina
manufacturing:ItemSupplyPlan itemSupplyPlan = check manufacturingClient->getItemSupplyPlan("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listItemSupplyPlans</summary>

<div>

Lists item supply plans. Each item carries the `id` and `links` of an item supply plan.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check manufacturingClient->listItemSupplyPlans('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createItemSupplyPlan</summary>

<div>

Creates an item supply plan.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ItemSupplyPlan</code> | Yes | Fields of the item supply plan. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check manufacturingClient->createItemSupplyPlan({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/itemSupplyPlan/647"}
```

</div>

</details>

<details>
<summary>updateItemSupplyPlan</summary>

<div>

Updates the given fields of an item supply plan.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the item supply plan, or its external ID prefixed with `eid:`. |
| `payload` | <code>ItemSupplyPlan</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check manufacturingClient->updateItemSupplyPlan("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertItemSupplyPlan</summary>

<div>

Creates the item supply plan with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the item supply plan, with or without the `eid:` prefix. |
| `payload` | <code>ItemSupplyPlan</code> | Yes | Fields of the item supply plan. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check manufacturingClient->upsertItemSupplyPlan("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/itemSupplyPlan/647"}
```

</div>

</details>

<details>
<summary>deleteItemSupplyPlan</summary>

<div>

Deletes an item supply plan.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the item supply plan, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check manufacturingClient->deleteItemSupplyPlan("647");
```

</div>

</details>

