---
connector: true
connector_name: "netsuite.projects"
title: "Actions"
toc_max_heading_level: 4
---

# Actions

The Oracle NetSuite Projects connector provides the client. It is built on the Oracle NetSuite connector, whose types it uses for the configuration, the options and the errors.

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Typed operations for the Projects records of Oracle NetSuite: projects, project tasks, resource allocations and construction contracts. |

---

## Client

Typed operations for the Projects records of Oracle NetSuite: projects, project tasks, resource allocations and construction contracts.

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
import ballerinax/netsuite.projects;

configurable string accountId = ?;
configurable string clientId = ?;
configurable string certificateId = ?;
configurable string privateKeyPath = ?;

projects:Client projectsClient = check new ({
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

#### Job

<details>
<summary>getJob</summary>

<div>

Gets a project.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the project, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Job|netsuite:Error`

Sample code:

```ballerina
projects:Job job = check projectsClient->getJob("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listJobs</summary>

<div>

Lists projects. Each item carries the `id` and `links` of a project.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check projectsClient->listJobs('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createJob</summary>

<div>

Creates a project.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Job</code> | Yes | Fields of the project. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check projectsClient->createJob({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/job/647"}
```

</div>

</details>

<details>
<summary>updateJob</summary>

<div>

Updates the given fields of a project.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the project, or its external ID prefixed with `eid:`. |
| `payload` | <code>Job</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check projectsClient->updateJob("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertJob</summary>

<div>

Creates the project with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the project, with or without the `eid:` prefix. |
| `payload` | <code>Job</code> | Yes | Fields of the project. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check projectsClient->upsertJob("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/job/647"}
```

</div>

</details>

<details>
<summary>deleteJob</summary>

<div>

Deletes a project.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the project, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check projectsClient->deleteJob("647");
```

</div>

</details>

<details>
<summary>transformJobToCashSale</summary>

<div>

Creates a cash sale from a project.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the project, or its external ID prefixed with `eid:`. |
| `payload` | <code>CashSale</code> | No | Fields to set on the new cash sale. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check projectsClient->transformJobToCashSale("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/cashSale/812"}
```

</div>

</details>

<details>
<summary>transformJobToEstimate</summary>

<div>

Creates an estimate from a project.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the project, or its external ID prefixed with `eid:`. |
| `payload` | <code>Estimate</code> | No | Fields to set on the new estimate. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check projectsClient->transformJobToEstimate("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/estimate/812"}
```

</div>

</details>

<details>
<summary>transformJobToInvoice</summary>

<div>

Creates an invoice from a project.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the project, or its external ID prefixed with `eid:`. |
| `payload` | <code>Invoice</code> | No | Fields to set on the new invoice. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check projectsClient->transformJobToInvoice("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/invoice/812"}
```

</div>

</details>

<details>
<summary>transformJobToSalesOrder</summary>

<div>

Creates a sales order from a project.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the project, or its external ID prefixed with `eid:`. |
| `payload` | <code>SalesOrder</code> | No | Fields to set on the new sales order. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? created = check projectsClient->transformJobToSalesOrder("647");
```

Sample response:

```ballerina
{"id": "812", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/salesOrder/812"}
```

</div>

</details>

#### Job Status

<details>
<summary>getJobStatus</summary>

<div>

Gets a project status.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the project status, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `JobStatus|netsuite:Error`

Sample code:

```ballerina
projects:JobStatus jobStatus = check projectsClient->getJobStatus("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listJobStatuses</summary>

<div>

Lists project statuses. Each item carries the `id` and `links` of a project status.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check projectsClient->listJobStatuses('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createJobStatus</summary>

<div>

Creates a project status.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>JobStatus</code> | Yes | Fields of the project status. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check projectsClient->createJobStatus({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/jobStatus/647"}
```

</div>

</details>

<details>
<summary>updateJobStatus</summary>

<div>

Updates the given fields of a project status.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the project status, or its external ID prefixed with `eid:`. |
| `payload` | <code>JobStatus</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check projectsClient->updateJobStatus("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertJobStatus</summary>

<div>

Creates the project status with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the project status, with or without the `eid:` prefix. |
| `payload` | <code>JobStatus</code> | Yes | Fields of the project status. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check projectsClient->upsertJobStatus("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/jobStatus/647"}
```

</div>

</details>

<details>
<summary>deleteJobStatus</summary>

<div>

Deletes a project status.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the project status, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check projectsClient->deleteJobStatus("647");
```

</div>

</details>

#### Job Type

<details>
<summary>getJobType</summary>

<div>

Gets a project type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the project type, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `JobType|netsuite:Error`

Sample code:

```ballerina
projects:JobType jobType = check projectsClient->getJobType("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listJobTypes</summary>

<div>

Lists project types. Each item carries the `id` and `links` of a project type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check projectsClient->listJobTypes('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createJobType</summary>

<div>

Creates a project type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>JobType</code> | Yes | Fields of the project type. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check projectsClient->createJobType({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/jobType/647"}
```

</div>

</details>

<details>
<summary>updateJobType</summary>

<div>

Updates the given fields of a project type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the project type, or its external ID prefixed with `eid:`. |
| `payload` | <code>JobType</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check projectsClient->updateJobType("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertJobType</summary>

<div>

Creates the project type with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the project type, with or without the `eid:` prefix. |
| `payload` | <code>JobType</code> | Yes | Fields of the project type. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check projectsClient->upsertJobType("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/jobType/647"}
```

</div>

</details>

<details>
<summary>deleteJobType</summary>

<div>

Deletes a project type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the project type, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check projectsClient->deleteJobType("647");
```

</div>

</details>

#### Project Task

<details>
<summary>getProjectTask</summary>

<div>

Gets a project task.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the project task, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `ProjectTask|netsuite:Error`

Sample code:

```ballerina
projects:ProjectTask projectTask = check projectsClient->getProjectTask("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listProjectTasks</summary>

<div>

Lists project tasks. Each item carries the `id` and `links` of a project task.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check projectsClient->listProjectTasks('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createProjectTask</summary>

<div>

Creates a project task.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ProjectTask</code> | Yes | Fields of the project task. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check projectsClient->createProjectTask({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/projectTask/647"}
```

</div>

</details>

<details>
<summary>updateProjectTask</summary>

<div>

Updates the given fields of a project task.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the project task, or its external ID prefixed with `eid:`. |
| `payload` | <code>ProjectTask</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check projectsClient->updateProjectTask("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertProjectTask</summary>

<div>

Creates the project task with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the project task, with or without the `eid:` prefix. |
| `payload` | <code>ProjectTask</code> | Yes | Fields of the project task. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check projectsClient->upsertProjectTask("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/projectTask/647"}
```

</div>

</details>

<details>
<summary>deleteProjectTask</summary>

<div>

Deletes a project task.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the project task, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check projectsClient->deleteProjectTask("647");
```

</div>

</details>

#### Resource Allocation

<details>
<summary>getResourceAllocation</summary>

<div>

Gets a resource allocation.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the resource allocation, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `ResourceAllocation|netsuite:Error`

Sample code:

```ballerina
projects:ResourceAllocation resourceAllocation = check projectsClient->getResourceAllocation("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listResourceAllocations</summary>

<div>

Lists resource allocations. Each item carries the `id` and `links` of a resource allocation.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check projectsClient->listResourceAllocations('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createResourceAllocation</summary>

<div>

Creates a resource allocation.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ResourceAllocation</code> | Yes | Fields of the resource allocation. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check projectsClient->createResourceAllocation({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/resourceAllocation/647"}
```

</div>

</details>

<details>
<summary>updateResourceAllocation</summary>

<div>

Updates the given fields of a resource allocation.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the resource allocation, or its external ID prefixed with `eid:`. |
| `payload` | <code>ResourceAllocation</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check projectsClient->updateResourceAllocation("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertResourceAllocation</summary>

<div>

Creates the resource allocation with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the resource allocation, with or without the `eid:` prefix. |
| `payload` | <code>ResourceAllocation</code> | Yes | Fields of the resource allocation. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check projectsClient->upsertResourceAllocation("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/resourceAllocation/647"}
```

</div>

</details>

<details>
<summary>deleteResourceAllocation</summary>

<div>

Deletes a resource allocation.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the resource allocation, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check projectsClient->deleteResourceAllocation("647");
```

</div>

</details>

#### Resource Group

<details>
<summary>getResourceGroup</summary>

<div>

Gets a resource group.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the resource group, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `ResourceGroup|netsuite:Error`

Sample code:

```ballerina
projects:ResourceGroup resourceGroup = check projectsClient->getResourceGroup("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listResourceGroups</summary>

<div>

Lists resource groups. Each item carries the `id` and `links` of a resource group.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check projectsClient->listResourceGroups('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createResourceGroup</summary>

<div>

Creates a resource group.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ResourceGroup</code> | Yes | Fields of the resource group. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check projectsClient->createResourceGroup({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/resourceGroup/647"}
```

</div>

</details>

<details>
<summary>updateResourceGroup</summary>

<div>

Updates the given fields of a resource group.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the resource group, or its external ID prefixed with `eid:`. |
| `payload` | <code>ResourceGroup</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check projectsClient->updateResourceGroup("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertResourceGroup</summary>

<div>

Creates the resource group with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the resource group, with or without the `eid:` prefix. |
| `payload` | <code>ResourceGroup</code> | Yes | Fields of the resource group. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check projectsClient->upsertResourceGroup("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/resourceGroup/647"}
```

</div>

</details>

<details>
<summary>deleteResourceGroup</summary>

<div>

Deletes a resource group.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the resource group, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check projectsClient->deleteResourceGroup("647");
```

</div>

</details>

#### Construction Contract

<details>
<summary>getConstructionContract</summary>

<div>

Gets a construction contract.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the construction contract, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `ConstructionContract|netsuite:Error`

Sample code:

```ballerina
projects:ConstructionContract constructionContract = check projectsClient->getConstructionContract("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listConstructionContracts</summary>

<div>

Lists construction contracts. Each item carries the `id` and `links` of a construction contract.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check projectsClient->listConstructionContracts('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createConstructionContract</summary>

<div>

Creates a construction contract.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ConstructionContract</code> | Yes | Fields of the construction contract. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check projectsClient->createConstructionContract({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/constructionContract/647"}
```

</div>

</details>

<details>
<summary>updateConstructionContract</summary>

<div>

Updates the given fields of a construction contract.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the construction contract, or its external ID prefixed with `eid:`. |
| `payload` | <code>ConstructionContract</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check projectsClient->updateConstructionContract("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertConstructionContract</summary>

<div>

Creates the construction contract with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the construction contract, with or without the `eid:` prefix. |
| `payload` | <code>ConstructionContract</code> | Yes | Fields of the construction contract. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check projectsClient->upsertConstructionContract("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/constructionContract/647"}
```

</div>

</details>

<details>
<summary>deleteConstructionContract</summary>

<div>

Deletes a construction contract.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the construction contract, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check projectsClient->deleteConstructionContract("647");
```

</div>

</details>

#### Construction Estimate

<details>
<summary>getConstructionEstimate</summary>

<div>

Gets a construction estimate.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the construction estimate, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `ConstructionEstimate|netsuite:Error`

Sample code:

```ballerina
projects:ConstructionEstimate constructionEstimate = check projectsClient->getConstructionEstimate("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listConstructionEstimates</summary>

<div>

Lists construction estimates. Each item carries the `id` and `links` of a construction estimate.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check projectsClient->listConstructionEstimates('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createConstructionEstimate</summary>

<div>

Creates a construction estimate.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ConstructionEstimate</code> | Yes | Fields of the construction estimate. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check projectsClient->createConstructionEstimate({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/constructionEstimate/647"}
```

</div>

</details>

<details>
<summary>updateConstructionEstimate</summary>

<div>

Updates the given fields of a construction estimate.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the construction estimate, or its external ID prefixed with `eid:`. |
| `payload` | <code>ConstructionEstimate</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check projectsClient->updateConstructionEstimate("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertConstructionEstimate</summary>

<div>

Creates the construction estimate with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the construction estimate, with or without the `eid:` prefix. |
| `payload` | <code>ConstructionEstimate</code> | Yes | Fields of the construction estimate. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check projectsClient->upsertConstructionEstimate("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/constructionEstimate/647"}
```

</div>

</details>

<details>
<summary>deleteConstructionEstimate</summary>

<div>

Deletes a construction estimate.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the construction estimate, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check projectsClient->deleteConstructionEstimate("647");
```

</div>

</details>

