---
title: Actions
---

# Actions

The Oracle NetSuite Company connector provides the client. It is built on the Oracle NetSuite connector, whose types it uses for the configuration, the options and the errors.

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Typed operations for the Company records of Oracle NetSuite: subsidiaries, departments, classes, locations and websites. |

---

## Client

Typed operations for the Company records of Oracle NetSuite: subsidiaries, departments, classes, locations and websites.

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
import ballerinax/netsuite.company;

configurable string accountId = ?;
configurable string clientId = ?;
configurable string certificateId = ?;
configurable string privateKeyPath = ?;

company:Client companyClient = check new ({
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

#### Subsidiary

<details>
<summary>getSubsidiary</summary>

Gets a subsidiary.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the subsidiary, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Subsidiary|netsuite:Error`

Sample code:

```ballerina
company:Subsidiary subsidiary = check companyClient->getSubsidiary("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listSubsidiaries</summary>

Lists subsidiaries. Each item carries the `id` and `links` of a subsidiary.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check companyClient->listSubsidiaries('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

#### Department

<details>
<summary>getDepartment</summary>

Gets a department.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the department, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Department|netsuite:Error`

Sample code:

```ballerina
company:Department department = check companyClient->getDepartment("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listDepartments</summary>

Lists departments. Each item carries the `id` and `links` of a department.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check companyClient->listDepartments('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createDepartment</summary>

Creates a department.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Department</code> | Yes | Fields of the department. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check companyClient->createDepartment({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/department/647"}
```

</details>

<details>
<summary>updateDepartment</summary>

Updates the given fields of a department.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the department, or its external ID prefixed with `eid:`. |
| `payload` | <code>Department</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check companyClient->updateDepartment("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertDepartment</summary>

Creates the department with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the department, with or without the `eid:` prefix. |
| `payload` | <code>Department</code> | Yes | Fields of the department. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check companyClient->upsertDepartment("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/department/647"}
```

</details>

<details>
<summary>deleteDepartment</summary>

Deletes a department.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the department, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check companyClient->deleteDepartment("647");
```

</details>

#### Classification

<details>
<summary>getClassification</summary>

Gets a class.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the class, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Classification|netsuite:Error`

Sample code:

```ballerina
company:Classification classification = check companyClient->getClassification("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listClassifications</summary>

Lists classes. Each item carries the `id` and `links` of a class.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check companyClient->listClassifications('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createClassification</summary>

Creates a class.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Classification</code> | Yes | Fields of the class. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check companyClient->createClassification({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/classification/647"}
```

</details>

<details>
<summary>updateClassification</summary>

Updates the given fields of a class.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the class, or its external ID prefixed with `eid:`. |
| `payload` | <code>Classification</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check companyClient->updateClassification("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertClassification</summary>

Creates the class with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the class, with or without the `eid:` prefix. |
| `payload` | <code>Classification</code> | Yes | Fields of the class. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check companyClient->upsertClassification("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/classification/647"}
```

</details>

<details>
<summary>deleteClassification</summary>

Deletes a class.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the class, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check companyClient->deleteClassification("647");
```

</details>

#### Location

<details>
<summary>getLocation</summary>

Gets a location.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the location, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Location|netsuite:Error`

Sample code:

```ballerina
company:Location location = check companyClient->getLocation("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listLocations</summary>

Lists locations. Each item carries the `id` and `links` of a location.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check companyClient->listLocations('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createLocation</summary>

Creates a location.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Location</code> | Yes | Fields of the location. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check companyClient->createLocation({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/location/647"}
```

</details>

<details>
<summary>updateLocation</summary>

Updates the given fields of a location.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the location, or its external ID prefixed with `eid:`. |
| `payload` | <code>Location</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check companyClient->updateLocation("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertLocation</summary>

Creates the location with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the location, with or without the `eid:` prefix. |
| `payload` | <code>Location</code> | Yes | Fields of the location. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check companyClient->upsertLocation("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/location/647"}
```

</details>

<details>
<summary>deleteLocation</summary>

Deletes a location.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the location, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check companyClient->deleteLocation("647");
```

</details>

#### Web Site

<details>
<summary>getWebSite</summary>

Gets a website.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the website. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `WebSite|netsuite:Error`

Sample code:

```ballerina
company:WebSite webSite = check companyClient->getWebSite("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listWebSites</summary>

Lists websites. Each item carries the `id` and `links` of a website.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check companyClient->listWebSites('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createWebSite</summary>

Creates a website.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>WebSite</code> | Yes | Fields of the website. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check companyClient->createWebSite({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/webSite/647"}
```

</details>

<details>
<summary>updateWebSite</summary>

Updates the given fields of a website.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the website. |
| `payload` | <code>WebSite</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check companyClient->updateWebSite("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>deleteWebSite</summary>

Deletes a website.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the website. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check companyClient->deleteWebSite("647");
```

</details>
