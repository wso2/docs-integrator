---
connector: true
connector_name: "netsuite"
title: "Actions"
toc_max_heading_level: 4
---

# Actions

The Oracle NetSuite connector provides the client. Its operations take the record type as a parameter, so they work with every standard and custom record type of the account.

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Reads and writes NetSuite records, runs batch jobs, transformations and SuiteQL queries, reads metadata and calls RESTlets through SuiteTalk REST web services. |

---

## Client

Reads and writes NetSuite records, runs batch jobs, transformations and SuiteQL queries, reads metadata and calls RESTlets through SuiteTalk REST web services.

### Configuration

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `accountId` | <code>string</code> | Required | NetSuite account ID, for example `1234567`, or `1234567_SB1` for a sandbox account. |
| `auth` | <code>OAuth2ClientCredentialsConfig&#124;TokenBasedAuthConfig</code> | Required | Authentication configuration: OAuth 2.0 client credentials (recommended) or token-based authentication. |
| `serviceUrl` | <code>string</code> | `()` | Base URL of SuiteTalk REST web services. Defaults to `https://&lt;accountId&gt;.suitetalk.api.netsuite.com`. |
| `restletUrl` | <code>string</code> | `()` | Base URL of RESTlets. Defaults to `https://&lt;accountId&gt;.restlets.api.netsuite.com`. |
| `httpVersion` | <code>http:HttpVersion</code> | `http:HTTP_1_1` | The HTTP version understood by the client. |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | `{}` | Configurations related to HTTP/1.x protocol. |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | `{}` | Configurations related to HTTP/2 protocol. |
| `timeout` | <code>decimal</code> | `60` | The maximum time to wait (in seconds) for a response before closing the connection. |
| `forwarded` | <code>string</code> | `"disable"` | The choice of setting `forwarded`/`x-forwarded` header. |
| `poolConfig` | <code>http:PoolConfiguration</code> | `()` | Configurations associated with request pooling. |
| `compression` | <code>http:Compression</code> | `http:COMPRESSION_AUTO` | Specifies the way of handling compression (`accept-encoding`) header. |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | `()` | Configurations associated with the behaviour of the Circuit Breaker. |
| `retryConfig` | <code>http:RetryConfig</code> | `()` | Configurations associated with retrying. Not supported with token-based authentication, where every attempt needs a new signature. A retried `POST` can create a record twice, so retry only the status codes that are safe for your requests. |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | `{}` | Configurations associated with inbound response size limits. |
| `secureSocket` | <code>http:ClientSecureSocket</code> | `()` | SSL/TLS-related options. |
| `proxy` | <code>http:ProxyConfig</code> | `()` | Proxy server related options. |
| `socketConfig` | <code>http:ClientSocketConfig</code> | `{}` | Provides settings related to client socket configuration. |

The signature of a request is always made for the URLs of the account. Set `serviceUrl` and `restletUrl` only to send the requests through a proxy or a gateway.

#### OAuth2ClientCredentialsConfig

OAuth 2.0 client credentials (M2M) authentication. The connector signs a short-lived JWT with the private key and exchanges it for an access token, which it renews before it expires.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `clientId` | <code>string</code> | Required | Client ID (consumer key) of the NetSuite integration record. |
| `certificateId` | <code>string</code> | Required | Certificate ID that NetSuite generated for the uploaded certificate. |
| `privateKey` | <code>PrivateKeyFile&#124;PrivateKeyContent</code> | Required | RSA private key that matches the uploaded certificate. The JWT is signed with RSASSA-PSS (PS256). |
| `scopes` | <code>Scope[]</code> | `[REST_WEBSERVICES]` | Scopes to request. Each scope must be enabled on the integration record. |

`privateKey` is a `PrivateKeyFile` (`path`, and `password` if the key is encrypted) or a `PrivateKeyContent` (`content` in PEM format, and `password`). The scopes are `netsuite:REST_WEBSERVICES`, `netsuite:RESTLETS` and `netsuite:SUITE_ANALYTICS`.

#### TokenBasedAuthConfig

Token-based authentication (TBA). The connector signs every request with HMAC-SHA256.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `consumerKey` | <code>string</code> | Required | Consumer key of the NetSuite integration record. |
| `consumerSecret` | <code>string</code> | Required | Consumer secret of the NetSuite integration record. |
| `tokenId` | <code>string</code> | Required | Token ID of the access token. |
| `tokenSecret` | <code>string</code> | Required | Token secret of the access token. |

### Initializing the client

```ballerina
import ballerinax/netsuite;

configurable string accountId = ?;
configurable string clientId = ?;
configurable string certificateId = ?;
configurable string privateKeyPath = ?;

netsuite:Client netsuiteClient = check new ({
    accountId,
    auth: {
        clientId,
        certificateId,
        privateKey: {path: privateKeyPath}
    }
});
```

To use token-based authentication, pass the consumer key and secret of the integration record and the ID and secret of an access token:

```ballerina
configurable string accountId = ?;
configurable string consumerKey = ?;
configurable string consumerSecret = ?;
configurable string tokenId = ?;
configurable string tokenSecret = ?;

netsuite:Client netsuiteClient = check new ({
    accountId,
    auth: {consumerKey, consumerSecret, tokenId, tokenSecret}
});
```

### Operations

A record is identified by its internal ID, or by its external ID with the `eid:` prefix, for example `eid:CUST-1001`.

#### Records

<details>
<summary>getRecord</summary>

<div>

Gets a record.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `recordType` | <code>string</code> | Yes | Record type, for example `customer` or `salesOrder`. |
| `id` | <code>string</code> | Yes | Internal ID of the record, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetRecordQueries</code> | No | Query options. |

Returns: `map<json>|Error`

Sample code:

```ballerina
map<json> customer = check netsuiteClient->getRecord("customer", "107",
    fields = ["companyName", "email"]);
```

Sample response:

```ballerina
{"id": "107", "companyName": "Glow Appliances", "email": "accounts@glow.example", "links": [...]}
```

</div>

</details>

<details>
<summary>listRecords</summary>

<div>

Lists the records of a record type. Each item carries the `id` and `links` of a record.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `recordType` | <code>string</code> | Yes | Record type, for example `customer`. |
| `queries` | <code>ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `RecordCollection|Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check netsuiteClient->listRecords("customer",
    q = "email START_WITH \"info\"", 'limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}, {"id": "112", "links": [...]}], "count": 2, "hasMore": false, "offset": 0, "totalResults": 2}
```

</div>

</details>

<details>
<summary>createRecord</summary>

<div>

Creates a record.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `recordType` | <code>string</code> | Yes | Record type, for example `customer`. |
| `payload` | <code>record {}</code> | Yes | Fields of the record. |
| `options` | <code>CreateOptions</code> | No | Options of the request. |

Returns: `RecordLocation|Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check netsuiteClient->createRecord("customer", {
    "companyName": "Glow Appliances",
    "subsidiary": {"id": "1"},
    "externalId": "CUST-1001"
});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/customer/647"}
```

</div>

</details>

<details>
<summary>updateRecord</summary>

<div>

Updates the given fields of a record.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `recordType` | <code>string</code> | Yes | Record type, for example `customer`. |
| `id` | <code>string</code> | Yes | Internal ID of the record, or its external ID prefixed with `eid:`. |
| `payload` | <code>record {}</code> | Yes | Fields to change. |
| `options` | <code>UpdateOptions</code> | No | Options of the request. |

Returns: `Error?`

Sample code:

```ballerina
check netsuiteClient->updateRecord("customer", "647", {"email": "billing@glow.example"});
```

</div>

</details>

<details>
<summary>upsertRecord</summary>

<div>

Creates the record with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `recordType` | <code>string</code> | Yes | Record type, for example `customer`. |
| `externalId` | <code>string</code> | Yes | External ID of the record, with or without the `eid:` prefix. |
| `payload` | <code>record {}</code> | Yes | Fields of the record. |
| `options` | <code>UpdateOptions</code> | No | Options of the request. |

Returns: `RecordLocation|Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check netsuiteClient->upsertRecord("customer", "CUST-1001", {
    "companyName": "Glow Appliances",
    "subsidiary": {"id": "1"}
});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/customer/647"}
```

</div>

</details>

<details>
<summary>deleteRecord</summary>

<div>

Deletes a record.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `recordType` | <code>string</code> | Yes | Record type, for example `customer`. |
| `id` | <code>string</code> | Yes | Internal ID of the record, or its external ID prefixed with `eid:`. |

Returns: `Error?`

Sample code:

```ballerina
check netsuiteClient->deleteRecord("customer", "647");
```

</div>

</details>

#### Batch operations

<details>
<summary>createRecords</summary>

<div>

Creates up to 100 records in one asynchronous batch job.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `recordType` | <code>string</code> | Yes | Record type, for example `customer`. |
| `records` | <code>record {}[]</code> | Yes | Records to create. |
| `options` | <code>BatchOptions</code> | No | Options of the batch. |

Returns: `AsyncJobReference|Error`

Sample code:

```ballerina
netsuite:AsyncJobReference job = check netsuiteClient->createRecords("customer", [
    {"companyName": "Glow Appliances", "subsidiary": {"id": "1"}},
    {"companyName": "Hillside Traders", "subsidiary": {"id": "1"}}
]);
```

Sample response:

```ballerina
{"jobId": "81", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/async/v1/job/81"}
```

</div>

</details>

<details>
<summary>updateRecords</summary>

<div>

Updates up to 100 records in one asynchronous batch job. Each record needs its `id` or `externalId`.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `recordType` | <code>string</code> | Yes | Record type, for example `customer`. |
| `records` | <code>record {}[]</code> | Yes | Records to update, each with the fields to change. |
| `options` | <code>BatchOptions</code> | No | Options of the batch. |

Returns: `AsyncJobReference|Error`

Sample code:

```ballerina
netsuite:AsyncJobReference job = check netsuiteClient->updateRecords("customer", [
    {"id": "647", "comments": "Key account"},
    {"id": "648", "comments": "Key account"}
]);
```

Sample response:

```ballerina
{"jobId": "82", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/async/v1/job/82"}
```

</div>

</details>

<details>
<summary>upsertRecords</summary>

<div>

Creates or updates up to 100 records in one asynchronous batch job. Each record needs its `externalId`.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `recordType` | <code>string</code> | Yes | Record type, for example `customer`. |
| `records` | <code>record {}[]</code> | Yes | Records to create or update. |
| `options` | <code>BatchOptions</code> | No | Options of the batch. |

Returns: `AsyncJobReference|Error`

Sample code:

```ballerina
netsuite:AsyncJobReference job = check netsuiteClient->upsertRecords("customer", [
    {"externalId": "CUST-1001", "companyName": "Glow Appliances", "subsidiary": {"id": "1"}}
], idempotencyKey = "5b7f8a52-6f0c-4f3a-9a65-0f3a1f2b7c11");
```

Sample response:

```ballerina
{"jobId": "83", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/async/v1/job/83"}
```

</div>

</details>

<details>
<summary>getRecords</summary>

<div>

Gets up to 100 records in one asynchronous batch job.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `recordType` | <code>string</code> | Yes | Record type, for example `customer`. |
| `ids` | <code>string[]</code> | Yes | Internal IDs of the records, or external IDs prefixed with `eid:`. |
| `options` | <code>BatchOptions</code> | No | Options of the batch. |

Returns: `AsyncJobReference|Error`

Sample code:

```ballerina
netsuite:AsyncJobReference job = check netsuiteClient->getRecords("customer", ["647", "eid:CUST-1002"]);
```

Sample response:

```ballerina
{"jobId": "84", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/async/v1/job/84"}
```

</div>

</details>

<details>
<summary>deleteRecords</summary>

<div>

Deletes up to 100 records in one asynchronous batch job.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `recordType` | <code>string</code> | Yes | Record type, for example `customer`. |
| `ids` | <code>string[]</code> | Yes | Internal IDs of the records, or external IDs prefixed with `eid:`. |
| `options` | <code>BatchOptions</code> | No | Options of the batch. |

Returns: `AsyncJobReference|Error`

Sample code:

```ballerina
netsuite:AsyncJobReference job = check netsuiteClient->deleteRecords("customer", ["647", "648"]);
```

Sample response:

```ballerina
{"jobId": "85", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/async/v1/job/85"}
```

</div>

</details>

#### Asynchronous jobs

<details>
<summary>getAsyncJob</summary>

<div>

Gets the status of an asynchronous job.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `jobId` | <code>string</code> | Yes | ID of the job. |

Returns: `AsyncJob|Error`

Sample code:

```ballerina
netsuite:AsyncJob job = check netsuiteClient->getAsyncJob("81");
```

Sample response:

```ballerina
{"id": "81", "completed": true, "progress": "succeeded"}
```

</div>

</details>

<details>
<summary>listAsyncJobTasks</summary>

<div>

Lists the tasks of an asynchronous job. A batch job has one task per record.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `jobId` | <code>string</code> | Yes | ID of the job. |

Returns: `AsyncJobTaskCollection|Error`

Sample code:

```ballerina
netsuite:AsyncJobTaskCollection tasks = check netsuiteClient->listAsyncJobTasks("81");
```

Sample response:

```ballerina
{"items": [{"id": "1", "links": [...]}, {"id": "2", "links": [...]}], "count": 2, "hasMore": false, "offset": 0, "totalResults": 2}
```

</div>

</details>

<details>
<summary>getAsyncJobTask</summary>

<div>

Gets the status of a task of an asynchronous job.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `jobId` | <code>string</code> | Yes | ID of the job. |
| `taskId` | <code>string</code> | Yes | ID of the task. |

Returns: `AsyncJobTask|Error`

Sample code:

```ballerina
netsuite:AsyncJobTask task = check netsuiteClient->getAsyncJobTask("81", "1");
```

Sample response:

```ballerina
{"id": "1", "completed": true, "progress": "succeeded", "startTime": "2026-03-26T16:21:00.000Z", "endTime": "2026-03-26T16:21:01.000Z"}
```

</div>

</details>

<details>
<summary>getAsyncJobTaskResult</summary>

<div>

Gets the result of a task of an asynchronous job: the response that the same request would have returned if it had run synchronously.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `jobId` | <code>string</code> | Yes | ID of the job. |
| `taskId` | <code>string</code> | Yes | ID of the task. |

Returns: `json|Error`

Sample code:

```ballerina
json result = check netsuiteClient->getAsyncJobTaskResult("81", "1");
```

</div>

</details>

#### Transformations and forms

<details>
<summary>transformRecord</summary>

<div>

Creates a record from another record, for example an invoice from a sales order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sourceType` | <code>string</code> | Yes | Record type of the source record, for example `salesOrder`. |
| `id` | <code>string</code> | Yes | Internal ID of the source record, or its external ID prefixed with `eid:`. |
| `targetType` | <code>string</code> | Yes | Record type to create, for example `invoice`. |
| `payload` | <code>record {}</code> | No | Fields to set on the new record. |
| `options` | <code>CreateOptions</code> | No | Options of the request. |

Returns: `RecordLocation|Error?`

Sample code:

```ballerina
netsuite:RecordLocation? invoice = check netsuiteClient->transformRecord("salesOrder", "5012", "invoice",
    {"memo": "Invoice of sales order 5012"});
```

Sample response:

```ballerina
{"id": "5020", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/invoice/5020"}
```

</div>

</details>

<details>
<summary>getTransformForm</summary>

<div>

Gets the record that a transformation would create, with its fields filled in, without saving it.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sourceType` | <code>string</code> | Yes | Record type of the source record, for example `salesOrder`. |
| `id` | <code>string</code> | Yes | Internal ID of the source record, or its external ID prefixed with `eid:`. |
| `targetType` | <code>string</code> | Yes | Record type to create, for example `invoice`. |
| `payload` | <code>record {}</code> | No | Fields to set on the new record. |
| `queries` | <code>FormQueries</code> | No | Query options. |

Returns: `map<json>|Error`

Sample code:

```ballerina
map<json> invoice = check netsuiteClient->getTransformForm("salesOrder", "5012", "invoice");
```

</div>

</details>

<details>
<summary>getCreateForm</summary>

<div>

Gets a new record of a record type with its default values filled in, without saving it.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `recordType` | <code>string</code> | Yes | Record type, for example `salesOrder`. |
| `payload` | <code>record {}</code> | No | Fields to set before NetSuite fills in the defaults. |
| `queries` | <code>FormQueries</code> | No | Query options. |

Returns: `map<json>|Error`

Sample code:

```ballerina
map<json> salesOrder = check netsuiteClient->getCreateForm("salesOrder", {"entity": {"id": "107"}});
```

</div>

</details>

<details>
<summary>getEditForm</summary>

<div>

Gets an existing record as it would be after the given changes, without saving it.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `recordType` | <code>string</code> | Yes | Record type, for example `salesOrder`. |
| `id` | <code>string</code> | Yes | Internal ID of the record, or its external ID prefixed with `eid:`. |
| `payload` | <code>record {}</code> | No | Changes to apply. |
| `queries` | <code>FormQueries</code> | No | Query options. |

Returns: `map<json>|Error`

Sample code:

```ballerina
map<json> salesOrder = check netsuiteClient->getEditForm("salesOrder", "5012", {"memo": "Rush order"});
```

</div>

</details>

<details>
<summary>getSelectOptions</summary>

<div>

Gets the values that the given select fields of a record type accept.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `recordType` | <code>string</code> | Yes | Record type, for example `customer`. |
| `fields` | <code>string[]</code> | Yes | Names of the select fields, for example `entityStatus`. |
| `id` | <code>string?</code> | No | ID of an existing record to get the options for. Omit it to get the options of a new record. |
| `payload` | <code>record {}</code> | No | Field values that the options depend on. |
| `queries` | <code>ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `map<json>|Error`

Sample code:

```ballerina
map<json> options = check netsuiteClient->getSelectOptions("customer", ["entityStatus"]);
```

</div>

</details>

#### Attachments

<details>
<summary>attachRecord</summary>

<div>

Attaches a contact or a file to a record.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `recordType` | <code>string</code> | Yes | Record type to attach to, for example `customer`. |
| `id` | <code>string</code> | Yes | Internal ID of the record to attach to, or its external ID prefixed with `eid:`. |
| `attachmentType` | <code>AttachmentType</code> | Yes | Type of the record to attach. |
| `attachmentId` | <code>string</code> | Yes | Internal ID of the record to attach, or its external ID prefixed with `eid:`. |
| `payload` | <code>record {}</code> | No | Details of the attachment, for example `{role: {id: "-10"}}` for the role of a contact. |

Returns: `Error?`

Sample code:

```ballerina
check netsuiteClient->attachRecord("customer", "107", netsuite:CONTACT, "212", {"role": {"id": "-10"}});
```

</div>

</details>

<details>
<summary>detachRecord</summary>

<div>

Detaches a contact or a file from a record.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `recordType` | <code>string</code> | Yes | Record type to detach from, for example `customer`. |
| `id` | <code>string</code> | Yes | Internal ID of the record to detach from, or its external ID prefixed with `eid:`. |
| `attachmentType` | <code>AttachmentType</code> | Yes | Type of the attached record. |
| `attachmentId` | <code>string</code> | Yes | Internal ID of the attached record, or its external ID prefixed with `eid:`. |

Returns: `Error?`

Sample code:

```ballerina
check netsuiteClient->detachRecord("customer", "107", netsuite:CONTACT, "212");
```

</div>

</details>

#### SuiteQL

<details>
<summary>executeSuiteQL</summary>

<div>

Runs a SuiteQL query and returns the rows as a stream, which fetches the next page when it needs it. NetSuite returns at most 100,000 rows for a query.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `query` | <code>string</code> | Yes | SuiteQL query, for example `SELECT id, companyname FROM customer WHERE isinactive = 'F'`. |
| `pageSize` | <code>int</code> | No | Number of rows to fetch in a request (1 to 1000). |

Returns: `stream<map<json>, Error?>|Error`

Sample code:

```ballerina
stream<map<json>, netsuite:Error?> rows = check netsuiteClient->executeSuiteQL(
    "SELECT id, companyname FROM customer WHERE isinactive = 'F'");
check from map<json> row in rows
    do {
        // Use the row
    };
```

Sample response:

```ballerina
{"id": "107", "companyname": "Glow Appliances", "links": []}
```

</div>

</details>

#### Metadata and system

<details>
<summary>getRecordTypes</summary>

<div>

Lists the record types of the account, custom record types included.

Returns: `RecordType[]|Error`

Sample code:

```ballerina
netsuite:RecordType[] recordTypes = check netsuiteClient->getRecordTypes();
```

Sample response:

```ballerina
[{"name": "customer", "links": [...]}, {"name": "customrecord_warranty", "links": [...]}]
```

</div>

</details>

<details>
<summary>getRecordMetadata</summary>

<div>

Gets the metadata of a record type: its fields, sublists and subrecords, custom fields included.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `recordType` | <code>string</code> | Yes | Record type, for example `customer`. |
| `format` | <code>MetadataFormat</code> | No | Format of the metadata. |

Returns: `map<json>|Error`

Sample code:

```ballerina
map<json> metadata = check netsuiteClient->getRecordMetadata("customer", netsuite:JSON_SCHEMA);
```

</div>

</details>

<details>
<summary>getServerTime</summary>

<div>

Gets the current time of the NetSuite server in UTC.

Returns: `string|Error`

Sample code:

```ballerina
string serverTime = check netsuiteClient->getServerTime();
```

Sample response:

```ballerina
"2026-03-26T16:21:00.000Z"
```

</div>

</details>

<details>
<summary>getGovernanceLimits</summary>

<div>

Gets the concurrency limits of the account and of the integration. NetSuite returns them to administrators.

Returns: `GovernanceLimits|Error`

Sample code:

```ballerina
netsuite:GovernanceLimits limits = check netsuiteClient->getGovernanceLimits();
```

Sample response:

```ballerina
{"accountConcurrencyLimit": 5, "accountUnallocatedConcurrencyLimit": 5}
```

</div>

</details>

#### RESTlets

<details>
<summary>callRestlet</summary>

<div>

Calls a RESTlet: a SuiteScript that is deployed in the account. With OAuth 2.0, the `restlets` scope is required.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `scriptId` | <code>string</code> | Yes | ID of the script, for example `customscript_orders` or `142`. |
| `deploymentId` | <code>string</code> | Yes | ID of the script deployment, for example `customdeploy_orders` or `1`. |
| `method` | <code>RestletMethod</code> | No | HTTP method that the RESTlet implements. |
| `payload` | <code>json</code> | No | Request body for `POST` and `PUT`. |
| `params` | <code>map&lt;string&gt;</code> | No | Additional query parameters that the RESTlet reads. |

Returns: `json|Error`

Sample code:

```ballerina
json result = check netsuiteClient->callRestlet("customscript_orders", "customdeploy_orders", netsuite:POST,
    {"order": "SO-100"});
```

</div>

</details>

### Error handling

Every operation returns a `netsuite:Error` when it fails. When NetSuite answers with an error, the error is a `netsuite:ApiError`, whose detail has the status code and the problems that NetSuite reported:

```ballerina
map<json>|netsuite:Error customer = netsuiteClient->getRecord("customer", "999999");
if customer is netsuite:ApiError {
    netsuite:ApiErrorDetails details = customer.detail();
    // details.statusCode is 404, and details.errorDetails[0]?.errorCode is "NONEXISTENT_ID"
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `statusCode` | <code>int</code> | Required | HTTP status code of the response. |
| `title` | <code>string</code> | `()` | Title of the problem, for example `Bad Request`. |
| `errorDetails` | <code>ErrorDetail[]</code> | Required | Problems that NetSuite reported. |
| `body` | <code>json</code> | `()` | Response body. |
| `location` | <code>string</code> | `()` | Value of the `Location` header of the response, when NetSuite returned one. |
