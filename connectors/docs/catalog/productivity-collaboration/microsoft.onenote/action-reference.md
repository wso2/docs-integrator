---
title: Actions
---

# Actions

The Microsoft OneNote connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Manage notebooks, section groups, sections, and pages for the signed-in user and per-user, including reading and updating page content, copying items, and tracking long-running operations |

---

## Client

Provides operations for managing OneNote notebooks, sections, section groups, pages, resources, and long-running operations for the signed-in user and per-user via the Microsoft Graph v1.0 API.

### Configuration

`ConnectionConfig`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:BearerTokenConfig&#124;OAuth2RefreshTokenGrantConfig</code> | Required | Authentication configuration. `OAuth2RefreshTokenGrantConfig` takes the client ID, client secret, and refresh token. Its `refreshUrl` defaults to `https://login.microsoftonline.com/common/oauth2/v2.0/token` |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | HTTP version used by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | HTTP/1.1 connection settings |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | HTTP/2 connection settings |
| `timeout` | <code>decimal</code> | <code>30</code> | Request timeout in seconds |
| `forwarded` | <code>string</code> | <code>"disable"</code> | Forwarded header configuration |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Redirect-following configuration |
| `poolConfig` | <code>http:PoolConfiguration</code> | Optional | Connection pool configuration |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching configuration |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Response compression handling |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | Optional | Circuit breaker configuration |
| `retryConfig` | <code>http:RetryConfig</code> | Optional | Retry policy configuration |
| `cookieConfig` | <code>http:CookieConfig</code> | Optional | Cookie handling configuration |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | <code>&#123;&#125;</code> | Response size limit configuration |
| `secureSocket` | <code>http:ClientSecureSocket</code> | Optional | SSL/TLS configuration |
| `proxy` | <code>http:ProxyConfig</code> | Optional | Proxy configuration |
| `socketConfig` | <code>http:ClientSocketConfig</code> | <code>&#123;&#125;</code> | Socket configuration |
| `validation` | <code>boolean</code> | <code>true</code> | Enable response payload validation |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enable lax data binding |

The client's `serviceUrl` argument defaults to `https://graph.microsoft.com/v1.0`.

### Initializing the client

```ballerina
import ballerinax/microsoft.onenote;

configurable string clientId = ?;
configurable string clientSecret = ?;
configurable string refreshToken = ?;

onenote:ConnectionConfig config = {
    auth: {
        clientId,
        clientSecret,
        refreshToken
    }
};
onenote:Client onenoteClient = check new (config);
```

### Operations

#### OneNote root

<details>
<summary>getOnenote</summary>

Get the OneNote root resource for the signed-in user.

**Parameters:**

This operation accepts no parameters.

**Returns:** `Onenote|error`

**Sample code:**

```ballerina
onenote:Onenote result = check onenoteClient->getOnenote();
```

**Sample response:**

```json
{"id": "onenote-root"}
```

</details>

<details>
<summary>deleteOnenote</summary>

Delete the OneNote root resource for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteOnenote();
```

</details>

<details>
<summary>updateOnenote</summary>

Update the OneNote root resource for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Onenote</code> | Yes | Updated OneNote resource properties |

**Returns:** `Onenote|error`

**Sample code:**

```ballerina
onenote:Onenote result = check onenoteClient->updateOnenote({});
```

**Sample response:**

```json
{"id": "onenote-root"}
```

</details>

#### Notebooks

<details>
<summary>listNotebooks</summary>

List all OneNote notebooks owned by or shared with the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `NotebookCollectionResponse|error`

**Sample code:**

```ballerina
onenote:NotebookCollectionResponse result = check onenoteClient->listNotebooks(filter = "isDefault eq true");
```

**Sample response:**

```json
{
  "@odata.count": 1,
  "value": [
    {
      "id": "1-abc123",
      "displayName": "My Notebook",
      "createdDateTime": "2024-01-15T10:00:00Z",
      "lastModifiedDateTime": "2024-06-20T15:30:00Z",
      "isDefault": true,
      "userRole": "Owner"
    }
  ]
}
```

</details>

<details>
<summary>createNotebook</summary>

Create a new OneNote notebook for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Notebook</code> | Yes | Notebook properties; `displayName` is required |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->createNotebook({displayName: "Project Notes"});
```

**Sample response:**

```json
{
  "id": "1-abc123",
  "displayName": "Project Notes",
  "createdDateTime": "2024-07-20T10:00:00Z",
  "lastModifiedDateTime": "2024-07-20T10:00:00Z",
  "isDefault": false,
  "userRole": "Owner"
}
```

</details>

<details>
<summary>getNotebook</summary>

Get a specific OneNote notebook for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getNotebook("1-abc123");
```

**Sample response:**

```json
{
  "id": "1-abc123",
  "displayName": "My Notebook",
  "createdDateTime": "2024-01-15T10:00:00Z",
  "lastModifiedDateTime": "2024-06-20T15:30:00Z",
  "isDefault": true,
  "userRole": "Owner",
  "sectionsUrl": "https://graph.microsoft.com/v1.0/me/onenote/notebooks/1-abc123/sections"
}
```

</details>

<details>
<summary>deleteNotebook</summary>

Delete a specific OneNote notebook for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteNotebook("1-abc123");
```

</details>

<details>
<summary>updateNotebook</summary>

Update properties of a specific OneNote notebook for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `payload` | <code>Notebook</code> | Yes | Updated notebook properties |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->updateNotebook("1-abc123", {displayName: "Renamed Notebook"});
```

**Sample response:**

```json
{"id": "1-abc123", "displayName": "Renamed Notebook"}
```

</details>

<details>
<summary>copyNotebook</summary>

Copy a notebook to a destination. Returns a long-running operation that can be tracked via `getOperation`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID to copy |
| `payload` | <code>CopyNotebookRequest</code> | Yes | Copy destination configuration |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation operation = check onenoteClient->copyNotebook("1-abc123", {groupId: "group-id"});
```

**Sample response:**

```json
{
  "id": "1-op123",
  "status": "Running",
  "createdDateTime": "2024-07-20T10:00:00Z",
  "lastActionDateTime": "2024-07-20T10:00:05Z",
  "percentComplete": "0"
}
```

</details>

<details>
<summary>countNotebooks</summary>

Get the count of notebooks for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countNotebooks();
```

**Sample response:**

```json
"3"
```

</details>

<details>
<summary>getNotebookFromWebUrl</summary>

Find a notebook by its web URL and return its metadata.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>GetNotebookFromWebUrlRequest</code> | Yes | Request body containing the `webUrl` |

**Returns:** `CopyNotebookModel|error`

**Sample code:**

```ballerina
onenote:CopyNotebookModel result = check onenoteClient->getNotebookFromWebUrl({webUrl: "https://..."});
```

**Sample response:**

```json
{
  "id": "1-abc123",
  "name": "My Notebook",
  "isDefault": false,
  "userRole": "Owner",
  "self": "https://www.onenote.com/api/v1.0/me/notes/notebooks/1-abc123"
}
```

</details>

<details>
<summary>getRecentNotebooks</summary>

Get a list of recently accessed OneNote notebooks for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `includePersonalNotebooks` | <code>boolean</code> | Yes | Whether to include personal notebooks |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `count` | <code>boolean</code> | No | Include total item count |

**Returns:** `RecentNotebookCollectionResponse|error`

**Sample code:**

```ballerina
onenote:RecentNotebookCollectionResponse result = check onenoteClient->getRecentNotebooks(true);
```

**Sample response:**

```json
{
  "value": [
    {
      "displayName": "My Notebook",
      "lastAccessedTime": "2024-07-19T18:30:00Z",
      "sourceService": "OneDrive"
    }
  ]
}
```

</details>

#### Notebook section groups

<details>
<summary>listNotebookSectionGroups</summary>

List section groups within a notebook for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `SectionGroupCollectionResponse|error`

**Sample code:**

```ballerina
onenote:SectionGroupCollectionResponse result = check onenoteClient->listNotebookSectionGroups("1-nb123");
```

**Sample response:**

```json
{"value": [{"id": "1-grp123", "displayName": "Project Groups", "createdDateTime": "2024-03-05T11:00:00Z"}]}
```

</details>

<details>
<summary>createNotebookSectionGroup</summary>

Create a new section group in a notebook for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `payload` | <code>SectionGroup</code> | Yes | Section group properties; `displayName` is required |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->createNotebookSectionGroup("1-nb123", {displayName: "Project Groups"});
```

**Sample response:**

```json
{"id": "1-grp123", "displayName": "Project Groups", "createdDateTime": "2024-07-20T10:00:00Z"}
```

</details>

<details>
<summary>getNotebookSectionGroup</summary>

Get a specific section group within a notebook for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getNotebookSectionGroup("1-nb123", "1-grp123");
```

**Sample response:**

```json
{"id": "1-grp123", "displayName": "Project Groups", "createdDateTime": "2024-03-05T11:00:00Z", "lastModifiedDateTime": "2024-07-10T16:00:00Z"}
```

</details>

<details>
<summary>deleteNotebookSectionGroup</summary>

Delete a section group from a notebook for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteNotebookSectionGroup("1-nb123", "1-grp123");
```

</details>

<details>
<summary>updateNotebookSectionGroup</summary>

Update properties of a section group in a notebook for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `payload` | <code>SectionGroup</code> | Yes | Updated section group properties |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->updateNotebookSectionGroup("1-nb123", "1-grp123", {displayName: "Updated Group"});
```

**Sample response:**

```json
{"id": "1-grp123", "displayName": "Updated Group"}
```

</details>

<details>
<summary>countNotebookSectionGroups</summary>

Get the count of section groups in a notebook for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countNotebookSectionGroups("1-nb123");
```

**Sample response:**

```json
"2"
```

</details>

<details>
<summary>getNbGroupParentNotebook</summary>

Get the parent notebook of a section group within a notebook for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getNbGroupParentNotebook("1-nb123", "1-grp123");
```

**Sample response:**

```json
{"id": "1-nb123", "displayName": "My Notebook", "userRole": "Owner"}
```

</details>

<details>
<summary>getNbGroupParentGroup</summary>

Get the parent section group of a section group within a notebook for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getNbGroupParentGroup("1-nb123", "1-grp123");
```

**Sample response:**

```json
{"id": "1-parent-grp", "displayName": "Parent Group"}
```

</details>

<details>
<summary>listNbGroupSectionGroups</summary>

List nested section groups within a notebook section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `SectionGroupCollectionResponse|error`

**Sample code:**

```ballerina
onenote:SectionGroupCollectionResponse result = check onenoteClient->listNbGroupSectionGroups("1-nb123", "1-grp123");
```

**Sample response:**

```json
{"value": [{"id": "1-nested-grp", "displayName": "Nested Group"}]}
```

</details>

<details>
<summary>getNbGroupSectionGroup</summary>

Get a specific nested section group within a notebook section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The parent section group ID |
| `sectionGroupId1` | <code>string</code> | Yes | The nested section group ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getNbGroupSectionGroup("1-nb123", "1-grp123", "1-nested-grp");
```

**Sample response:**

```json
{"id": "1-nested-grp", "displayName": "Nested Group", "createdDateTime": "2024-04-01T09:00:00Z"}
```

</details>

<details>
<summary>countNbGroupSectionGroups</summary>

Get the count of nested section groups within a notebook section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countNbGroupSectionGroups("1-nb123", "1-grp123");
```

**Sample response:**

```json
"1"
```

</details>

#### Notebook section group: sections

<details>
<summary>listNbGroupSections</summary>

List sections within a notebook section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `OnenoteSectionCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenoteSectionCollectionResponse result = check onenoteClient->listNbGroupSections("1-nb123", "1-grp123");
```

**Sample response:**

```json
{"value": [{"id": "1-sec123", "displayName": "Meeting Notes", "createdDateTime": "2024-02-10T09:00:00Z"}]}
```

</details>

<details>
<summary>createNbGroupSection</summary>

Create a section within a notebook section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `payload` | <code>OnenoteSection</code> | Yes | Section properties; `displayName` is required |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->createNbGroupSection("1-nb123", "1-grp123", {displayName: "Sprint Notes"});
```

**Sample response:**

```json
{"id": "1-sec123", "displayName": "Sprint Notes", "createdDateTime": "2024-07-20T10:00:00Z"}
```

</details>

<details>
<summary>getNbGroupSection</summary>

Get a specific section within a notebook section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getNbGroupSection("1-nb123", "1-grp123", "1-sec123");
```

**Sample response:**

```json
{"id": "1-sec123", "displayName": "Sprint Notes", "pagesUrl": "https://graph.microsoft.com/v1.0/me/onenote/sections/1-sec123/pages"}
```

</details>

<details>
<summary>deleteNbGroupSection</summary>

Delete a section from a notebook section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteNbGroupSection("1-nb123", "1-grp123", "1-sec123");
```

</details>

<details>
<summary>updateNbGroupSection</summary>

Update properties of a section within a notebook section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `payload` | <code>OnenoteSection</code> | Yes | Updated section properties |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->updateNbGroupSection("1-nb123", "1-grp123", "1-sec123", {displayName: "Updated Section"});
```

**Sample response:**

```json
{"id": "1-sec123", "displayName": "Updated Section"}
```

</details>

<details>
<summary>countNbGroupSections</summary>

Get the count of sections within a notebook section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countNbGroupSections("1-nb123", "1-grp123");
```

**Sample response:**

```json
"4"
```

</details>

<details>
<summary>copyNbGroupSectionToNotebook</summary>

Copy a section from a notebook section group to a target notebook. Returns a long-running operation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The source notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The source section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID to copy |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Copy destination configuration |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation operation = check onenoteClient->copyNbGroupSectionToNotebook("1-nb123", "1-grp123", "1-sec123", {id: "target-nb-id"});
```

**Sample response:**

```json
{"id": "1-op123", "status": "Running", "createdDateTime": "2024-07-20T10:00:00Z", "percentComplete": "0"}
```

</details>

<details>
<summary>copyNbGroupSectionToSectionGroup</summary>

Copy a section from a notebook section group to a target section group. Returns a long-running operation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The source notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The source section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID to copy |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Copy destination configuration |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation operation = check onenoteClient->copyNbGroupSectionToSectionGroup("1-nb123", "1-grp123", "1-sec123", {id: "target-grp-id"});
```

**Sample response:**

```json
{"id": "1-op124", "status": "Running", "createdDateTime": "2024-07-20T10:00:00Z", "percentComplete": "0"}
```

</details>

<details>
<summary>getNbGroupSectionParentNotebook</summary>

Get the parent notebook of a section within a notebook section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getNbGroupSectionParentNotebook("1-nb123", "1-grp123", "1-sec123");
```

**Sample response:**

```json
{"id": "1-nb123", "displayName": "My Notebook", "userRole": "Owner"}
```

</details>

<details>
<summary>getNbGroupSectionParentGroup</summary>

Get the parent section group of a section within a notebook section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getNbGroupSectionParentGroup("1-nb123", "1-grp123", "1-sec123");
```

**Sample response:**

```json
{"id": "1-grp123", "displayName": "Project Groups"}
```

</details>

#### Notebook section group: section pages

<details>
<summary>listNbGroupSectionPages</summary>

List pages within a section in a notebook section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `OnenotePageCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenotePageCollectionResponse result = check onenoteClient->listNbGroupSectionPages("1-nb123", "1-grp123", "1-sec123");
```

**Sample response:**

```json
{"value": [{"id": "1-pg123", "title": "Meeting Agenda", "createdDateTime": "2024-04-20T10:00:00Z"}]}
```

</details>

<details>
<summary>createNbGroupSectionPage</summary>

Create a page within a section in a notebook section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `payload` | <code>OnenotePage</code> | Yes | Page properties |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->createNbGroupSectionPage("1-nb123", "1-grp123", "1-sec123", {title: "New Page"});
```

**Sample response:**

```json
{"id": "1-pg123", "title": "New Page", "createdDateTime": "2024-07-20T10:00:00Z"}
```

</details>

<details>
<summary>getNbGroupSectionPage</summary>

Get a specific page within a section in a notebook section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->getNbGroupSectionPage("1-nb123", "1-grp123", "1-sec123", "1-pg123");
```

**Sample response:**

```json
{"id": "1-pg123", "title": "Meeting Agenda", "contentUrl": "https://graph.microsoft.com/v1.0/me/onenote/pages/1-pg123/content"}
```

</details>

<details>
<summary>deleteNbGroupSectionPage</summary>

Delete a page from a section in a notebook section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteNbGroupSectionPage("1-nb123", "1-grp123", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>updateNbGroupSectionPage</summary>

Update properties of a page within a section in a notebook section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `payload` | <code>OnenotePage</code> | Yes | Updated page properties |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->updateNbGroupSectionPage("1-nb123", "1-grp123", "1-sec123", "1-pg123", {title: "Updated Title"});
```

**Sample response:**

```json
{"id": "1-pg123", "title": "Updated Title"}
```

</details>

<details>
<summary>countNbGroupSectionPages</summary>

Get the count of pages within a section in a notebook section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countNbGroupSectionPages("1-nb123", "1-grp123", "1-sec123");
```

**Sample response:**

```json
"5"
```

</details>

<details>
<summary>getNbGroupSectionPageContent</summary>

Get the HTML content of a page within a section in a notebook section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] content = check onenoteClient->getNbGroupSectionPageContent("1-nb123", "1-grp123", "1-sec123", "1-pg123");
string html = check string:fromBytes(content);
```

**Sample response:**

The response is the raw HTML content of the page as a byte array.

</details>

<details>
<summary>updateNbGroupSectionPageContent</summary>

Replace the HTML content of a page within a section in a notebook section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `payload` | <code>byte[]</code> | Yes | The new page HTML content as bytes |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
byte[] html = "<!DOCTYPE html><html><body>Updated content</body></html>".toBytes();
onenote:OnenotePage result = check onenoteClient->updateNbGroupSectionPageContent("1-nb123", "1-grp123", "1-sec123", "1-pg123", html);
```

**Sample response:**

```json
{"id": "1-pg123", "title": "Meeting Agenda", "lastModifiedDateTime": "2024-07-20T10:05:00Z"}
```

</details>

<details>
<summary>deleteNbGroupSectionPageContent</summary>

Delete the content of a page within a section in a notebook section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteNbGroupSectionPageContent("1-nb123", "1-grp123", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>copyNbGroupSectionPageToSection</summary>

Copy a page from a notebook section group section to a target section. Returns a long-running operation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID to copy |
| `payload` | <code>CopyPageToSectionRequest</code> | Yes | Copy destination; `id` is the target section ID |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation operation = check onenoteClient->copyNbGroupSectionPageToSection("1-nb123", "1-grp123", "1-sec123", "1-pg123", {id: "target-sec-id"});
```

**Sample response:**

```json
{"id": "1-op125", "status": "Running", "createdDateTime": "2024-07-20T10:00:00Z", "percentComplete": "0"}
```

</details>

<details>
<summary>patchNbGroupSectionPageContent</summary>

Apply incremental updates to a page within a notebook section group section using PATCH commands.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `payload` | <code>PatchPageContentRequest</code> | Yes | List of patch commands |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->patchNbGroupSectionPageContent("1-nb123", "1-grp123", "1-sec123", "1-pg123", {commands: [{action: "append", target: "body", content: "<p>New paragraph</p>"}]});
```

</details>

<details>
<summary>previewNbGroupSectionPage</summary>

Get a preview of a page within a notebook section group section for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |

**Returns:** `OnenotePagePreview|error`

**Sample code:**

```ballerina
onenote:OnenotePagePreview result = check onenoteClient->previewNbGroupSectionPage("1-nb123", "1-grp123", "1-sec123", "1-pg123");
```

**Sample response:**

```json
{"previewText": "Meeting started at 10 AM. Agenda items: ...", "links": {"previewImageUrl": {"href": ""}}}
```

</details>

<details>
<summary>getNbGroupSectionPageNotebook</summary>

Get the parent notebook of a page within a notebook section group section for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getNbGroupSectionPageNotebook("1-nb123", "1-grp123", "1-sec123", "1-pg123");
```

**Sample response:**

```json
{"id": "1-nb123", "displayName": "My Notebook", "userRole": "Owner"}
```

</details>

<details>
<summary>getNbGroupSectionPageSection</summary>

Get the parent section of a page within a notebook section group section for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getNbGroupSectionPageSection("1-nb123", "1-grp123", "1-sec123", "1-pg123");
```

**Sample response:**

```json
{"id": "1-sec123", "displayName": "Sprint Notes"}
```

</details>

#### Notebook sections

<details>
<summary>listNotebookSections</summary>

List sections within a notebook for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `OnenoteSectionCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenoteSectionCollectionResponse result = check onenoteClient->listNotebookSections("1-nb123");
```

**Sample response:**

```json
{"value": [{"id": "1-sec123", "displayName": "Meeting Notes", "createdDateTime": "2024-02-10T09:00:00Z"}]}
```

</details>

<details>
<summary>createNotebookSection</summary>

Create a section within a notebook for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `payload` | <code>OnenoteSection</code> | Yes | Section properties; `displayName` is required |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->createNotebookSection("1-nb123", {displayName: "Q3 Notes"});
```

**Sample response:**

```json
{"id": "1-sec123", "displayName": "Q3 Notes", "createdDateTime": "2024-07-20T10:00:00Z"}
```

</details>

<details>
<summary>getNotebookSection</summary>

Get a specific section within a notebook for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getNotebookSection("1-nb123", "1-sec123");
```

**Sample response:**

```json
{"id": "1-sec123", "displayName": "Q3 Notes", "pagesUrl": "https://graph.microsoft.com/v1.0/me/onenote/sections/1-sec123/pages"}
```

</details>

<details>
<summary>deleteNotebookSection</summary>

Delete a section from a notebook for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteNotebookSection("1-nb123", "1-sec123");
```

</details>

<details>
<summary>updateNotebookSection</summary>

Update properties of a section within a notebook for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `payload` | <code>OnenoteSection</code> | Yes | Updated section properties |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->updateNotebookSection("1-nb123", "1-sec123", {displayName: "Updated Section"});
```

**Sample response:**

```json
{"id": "1-sec123", "displayName": "Updated Section"}
```

</details>

<details>
<summary>countNotebookSections</summary>

Get the count of sections within a notebook for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countNotebookSections("1-nb123");
```

**Sample response:**

```json
"5"
```

</details>

<details>
<summary>copyNbSectionToNotebook</summary>

Copy a notebook section to a target notebook. Returns a long-running operation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The source notebook ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID to copy |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Copy destination configuration |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation operation = check onenoteClient->copyNbSectionToNotebook("1-nb123", "1-sec123", {id: "target-nb-id"});
```

**Sample response:**

```json
{"id": "1-op126", "status": "Running", "createdDateTime": "2024-07-20T10:00:00Z", "percentComplete": "0"}
```

</details>

<details>
<summary>copyNbSectionToSectionGroup</summary>

Copy a notebook section to a target section group. Returns a long-running operation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The source notebook ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID to copy |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Copy destination configuration |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation operation = check onenoteClient->copyNbSectionToSectionGroup("1-nb123", "1-sec123", {id: "target-grp-id"});
```

**Sample response:**

```json
{"id": "1-op127", "status": "Running", "createdDateTime": "2024-07-20T10:00:00Z", "percentComplete": "0"}
```

</details>

<details>
<summary>getNbSectionParentNotebook</summary>

Get the parent notebook of a section within a notebook for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getNbSectionParentNotebook("1-nb123", "1-sec123");
```

**Sample response:**

```json
{"id": "1-nb123", "displayName": "My Notebook", "userRole": "Owner"}
```

</details>

<details>
<summary>getNbSectionParentGroup</summary>

Get the parent section group of a section within a notebook for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getNbSectionParentGroup("1-nb123", "1-sec123");
```

**Sample response:**

```json
{"id": "1-grp123", "displayName": "Project Groups"}
```

</details>

#### Notebook section pages

<details>
<summary>listNbSectionPages</summary>

List pages within a notebook section for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `OnenotePageCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenotePageCollectionResponse result = check onenoteClient->listNbSectionPages("1-nb123", "1-sec123", top = 20, skip = 0);
```

**Sample response:**

```json
{"value": [{"id": "1-pg123", "title": "Meeting Agenda", "createdDateTime": "2024-04-20T10:00:00Z"}]}
```

</details>

<details>
<summary>createNbSectionPage</summary>

Create a page within a notebook section for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `payload` | <code>OnenotePage</code> | Yes | Page properties |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->createNbSectionPage("1-nb123", "1-sec123", {title: "New Page"});
```

**Sample response:**

```json
{"id": "1-pg123", "title": "New Page", "createdDateTime": "2024-07-20T10:00:00Z"}
```

</details>

<details>
<summary>getNbSectionPage</summary>

Get a specific page within a notebook section for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->getNbSectionPage("1-nb123", "1-sec123", "1-pg123");
```

**Sample response:**

```json
{"id": "1-pg123", "title": "Meeting Agenda", "contentUrl": "https://graph.microsoft.com/v1.0/me/onenote/pages/1-pg123/content"}
```

</details>

<details>
<summary>deleteNbSectionPage</summary>

Delete a page from a notebook section for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteNbSectionPage("1-nb123", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>updateNbSectionPage</summary>

Update properties of a page within a notebook section for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `payload` | <code>OnenotePage</code> | Yes | Updated page properties |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->updateNbSectionPage("1-nb123", "1-sec123", "1-pg123", {title: "Updated Title"});
```

**Sample response:**

```json
{"id": "1-pg123", "title": "Updated Title"}
```

</details>

<details>
<summary>countNbSectionPages</summary>

Get the count of pages within a notebook section for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countNbSectionPages("1-nb123", "1-sec123");
```

**Sample response:**

```json
"8"
```

</details>

<details>
<summary>getNbSectionPageContent</summary>

Get the HTML content of a page within a notebook section for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] content = check onenoteClient->getNbSectionPageContent("1-nb123", "1-sec123", "1-pg123");
string html = check string:fromBytes(content);
```

**Sample response:**

The response is the raw HTML content of the page as a byte array.

</details>

<details>
<summary>updateNbSectionPageContent</summary>

Replace the HTML content of a page within a notebook section for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `payload` | <code>byte[]</code> | Yes | The new page HTML content as bytes |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
byte[] html = "<!DOCTYPE html><html><body>Updated content</body></html>".toBytes();
onenote:OnenotePage result = check onenoteClient->updateNbSectionPageContent("1-nb123", "1-sec123", "1-pg123", html);
```

**Sample response:**

```json
{"id": "1-pg123", "title": "Meeting Agenda", "lastModifiedDateTime": "2024-07-20T10:05:00Z"}
```

</details>

<details>
<summary>deleteNbSectionPageContent</summary>

Delete the content of a page within a notebook section for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteNbSectionPageContent("1-nb123", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>copyNbSectionPageToSection</summary>

Copy a page from a notebook section to a target section. Returns a long-running operation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `onenoteSectionId` | <code>string</code> | Yes | The source section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID to copy |
| `payload` | <code>CopyPageToSectionRequest</code> | Yes | Copy destination; `id` is the target section ID |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation operation = check onenoteClient->copyNbSectionPageToSection("1-nb123", "1-sec123", "1-pg123", {id: "target-sec-id"});
```

**Sample response:**

```json
{"id": "1-op128", "status": "Running", "createdDateTime": "2024-07-20T10:00:00Z", "percentComplete": "0"}
```

</details>

<details>
<summary>patchNbSectionPageContent</summary>

Apply incremental updates to a page within a notebook section using PATCH commands.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `payload` | <code>PatchPageContentRequest</code> | Yes | List of patch commands |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->patchNbSectionPageContent("1-nb123", "1-sec123", "1-pg123", {commands: [{action: "append", target: "body", content: "<p>Appended</p>"}]});
```

</details>

<details>
<summary>previewNbSectionPage</summary>

Get a preview of a page within a notebook section for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |

**Returns:** `OnenotePagePreview|error`

**Sample code:**

```ballerina
onenote:OnenotePagePreview result = check onenoteClient->previewNbSectionPage("1-nb123", "1-sec123", "1-pg123");
```

**Sample response:**

```json
{"previewText": "Meeting started at 10 AM. Agenda: ...", "links": {"previewImageUrl": {"href": ""}}}
```

</details>

<details>
<summary>getNbSectionPageParentNotebook</summary>

Get the parent notebook of a page within a notebook section for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getNbSectionPageParentNotebook("1-nb123", "1-sec123", "1-pg123");
```

**Sample response:**

```json
{"id": "1-nb123", "displayName": "My Notebook", "userRole": "Owner"}
```

</details>

<details>
<summary>getNbSectionPageParentSection</summary>

Get the parent section of a page within a notebook section for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The notebook ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getNbSectionPageParentSection("1-nb123", "1-sec123", "1-pg123");
```

**Sample response:**

```json
{"id": "1-sec123", "displayName": "Q3 Notes"}
```

</details>

#### Operations

<details>
<summary>listOperations</summary>

List long-running OneNote operations for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `OnenoteOperationCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenoteOperationCollectionResponse result = check onenoteClient->listOperations();
```

**Sample response:**

```json
{"value": [{"id": "1-op123", "status": "Completed", "createdDateTime": "2024-07-20T10:00:00Z", "percentComplete": "100"}]}
```

</details>

<details>
<summary>createOperation</summary>

Create a long-running OneNote operation record for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>OnenoteOperation</code> | Yes | Operation properties |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->createOperation({});
```

**Sample response:**

```json
{"id": "1-op123", "status": "NotStarted", "createdDateTime": "2024-07-20T10:00:00Z"}
```

</details>

<details>
<summary>getOperation</summary>

Get a specific long-running OneNote operation for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteOperationId` | <code>string</code> | Yes | The operation ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->getOperation("1-op123");
```

**Sample response:**

```json
{
  "id": "1-op123",
  "status": "Succeeded",
  "createdDateTime": "2024-07-20T10:00:00Z",
  "lastActionDateTime": "2024-07-20T10:05:00Z",
  "percentComplete": "100",
  "resourceLocation": "https://graph.microsoft.com/v1.0/me/onenote/notebooks/1-abc456"
}
```

</details>

<details>
<summary>deleteOperation</summary>

Delete a long-running OneNote operation record for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteOperationId` | <code>string</code> | Yes | The operation ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteOperation("1-op123");
```

</details>

<details>
<summary>updateOperation</summary>

Update properties of a long-running OneNote operation for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteOperationId` | <code>string</code> | Yes | The operation ID |
| `payload` | <code>OnenoteOperation</code> | Yes | Updated operation properties |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->updateOperation("1-op123", {status: "Succeeded"});
```

**Sample response:**

```json
{"id": "1-op123", "status": "Succeeded"}
```

</details>

<details>
<summary>countOperations</summary>

Get the count of long-running OneNote operations for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countOperations();
```

**Sample response:**

```json
"2"
```

</details>

#### Pages

<details>
<summary>listPages</summary>

List all OneNote pages across all sections for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `OnenotePageCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenotePageCollectionResponse result = check onenoteClient->listPages(top = 10);
```

**Sample response:**

```json
{"value": [{"id": "1-pg123", "title": "Meeting Agenda", "createdDateTime": "2024-04-20T10:00:00Z"}]}
```

</details>

<details>
<summary>createPage</summary>

Create a OneNote page in the default section of the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>OnenotePage</code> | Yes | Page properties |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->createPage({title: "New Page"});
```

**Sample response:**

```json
{"id": "1-pg123", "title": "New Page", "createdDateTime": "2024-07-20T10:00:00Z"}
```

</details>

<details>
<summary>getPage</summary>

Get a specific OneNote page for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->getPage("1-pg123");
```

**Sample response:**

```json
{
  "id": "1-pg123",
  "title": "Meeting Agenda",
  "createdDateTime": "2024-04-20T10:00:00Z",
  "lastModifiedDateTime": "2024-07-15T12:00:00Z",
  "contentUrl": "https://graph.microsoft.com/v1.0/me/onenote/pages/1-pg123/content",
  "level": 0,
  "order": 0
}
```

</details>

<details>
<summary>deletePage</summary>

Delete a specific OneNote page for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deletePage("1-pg123");
```

</details>

<details>
<summary>updatePage</summary>

Update properties of a specific OneNote page for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `payload` | <code>OnenotePage</code> | Yes | Updated page properties |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->updatePage("1-pg123", {title: "Updated Title"});
```

**Sample response:**

```json
{"id": "1-pg123", "title": "Updated Title"}
```

</details>

<details>
<summary>countPages</summary>

Get the count of OneNote pages for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countPages();
```

**Sample response:**

```json
"42"
```

</details>

<details>
<summary>getPageContent</summary>

Get the HTML content of a OneNote page for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenotePageId` | <code>string</code> | Yes | The page ID |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] content = check onenoteClient->getPageContent("1-pg123");
string html = check string:fromBytes(content);
```

**Sample response:**

The response is the raw HTML content of the page as a byte array.

</details>

<details>
<summary>updatePageContent</summary>

Replace the HTML content of a OneNote page for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `payload` | <code>byte[]</code> | Yes | The new page HTML content as bytes |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
byte[] html = "<!DOCTYPE html><html><body>New content</body></html>".toBytes();
onenote:OnenotePage result = check onenoteClient->updatePageContent("1-pg123", html);
```

**Sample response:**

```json
{"id": "1-pg123", "title": "Meeting Agenda", "lastModifiedDateTime": "2024-07-20T10:05:00Z"}
```

</details>

<details>
<summary>deletePageContent</summary>

Delete the content of a OneNote page for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deletePageContent("1-pg123");
```

</details>

<details>
<summary>copyPageToSection</summary>

Copy a OneNote page to a target section. Returns a long-running operation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenotePageId` | <code>string</code> | Yes | The page ID to copy |
| `payload` | <code>CopyPageToSectionRequest</code> | Yes | Copy destination; `id` is the target section ID |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation operation = check onenoteClient->copyPageToSection("1-pg123", {id: "target-sec-id"});
```

**Sample response:**

```json
{"id": "1-op129", "status": "Running", "createdDateTime": "2024-07-20T10:00:00Z", "percentComplete": "0"}
```

</details>

<details>
<summary>patchPageContent</summary>

Apply incremental updates to a OneNote page using PATCH commands.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `payload` | <code>PatchPageContentRequest</code> | Yes | List of patch commands |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->patchPageContent("1-pg123", {commands: [{action: "append", target: "body", content: "<p>Appended paragraph</p>"}]});
```

</details>

<details>
<summary>previewPage</summary>

Get a text preview and optional image URL for a OneNote page for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenotePageId` | <code>string</code> | Yes | The page ID |

**Returns:** `OnenotePagePreview|error`

**Sample code:**

```ballerina
onenote:OnenotePagePreview result = check onenoteClient->previewPage("1-pg123");
```

**Sample response:**

```json
{"previewText": "Meeting started at 10 AM. Agenda items: ...", "links": {"previewImageUrl": {"href": ""}}}
```

</details>

<details>
<summary>getPageParentNotebook</summary>

Get the parent notebook of a OneNote page for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getPageParentNotebook("1-pg123");
```

**Sample response:**

```json
{"id": "1-nb123", "displayName": "My Notebook", "userRole": "Owner"}
```

</details>

<details>
<summary>getPageParentSection</summary>

Get the parent section of a OneNote page for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getPageParentSection("1-pg123");
```

**Sample response:**

```json
{"id": "1-sec123", "displayName": "Meeting Notes"}
```

</details>

#### Resources

<details>
<summary>listResources</summary>

List OneNote resources for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `OnenoteResourceCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenoteResourceCollectionResponse result = check onenoteClient->listResources();
```

**Sample response:**

```json
{"value": [{"id": "1-res123", "contentUrl": "https://graph.microsoft.com/v1.0/me/onenote/resources/1-res123/content"}]}
```

</details>

<details>
<summary>createResource</summary>

Create a OneNote resource for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>OnenoteResource</code> | Yes | Resource properties |

**Returns:** `OnenoteResource|error`

**Sample code:**

```ballerina
onenote:OnenoteResource result = check onenoteClient->createResource({});
```

**Sample response:**

```json
{"id": "1-res123", "contentUrl": "https://graph.microsoft.com/v1.0/me/onenote/resources/1-res123/content"}
```

</details>

<details>
<summary>getResource</summary>

Get a specific OneNote resource for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteResourceId` | <code>string</code> | Yes | The resource ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `OnenoteResource|error`

**Sample code:**

```ballerina
onenote:OnenoteResource result = check onenoteClient->getResource("1-res123");
```

**Sample response:**

```json
{"id": "1-res123", "contentUrl": "https://graph.microsoft.com/v1.0/me/onenote/resources/1-res123/content"}
```

</details>

<details>
<summary>deleteResource</summary>

Delete a specific OneNote resource for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteResourceId` | <code>string</code> | Yes | The resource ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteResource("1-res123");
```

</details>

<details>
<summary>updateResource</summary>

Update properties of a specific OneNote resource for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteResourceId` | <code>string</code> | Yes | The resource ID |
| `payload` | <code>OnenoteResource</code> | Yes | Updated resource properties |

**Returns:** `OnenoteResource|error`

**Sample code:**

```ballerina
onenote:OnenoteResource result = check onenoteClient->updateResource("1-res123", {});
```

**Sample response:**

```json
{"id": "1-res123"}
```

</details>

<details>
<summary>countResources</summary>

Get the count of OneNote resources for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countResources();
```

**Sample response:**

```json
"7"
```

</details>

<details>
<summary>getResourceContent</summary>

Get the binary content of a OneNote resource (image or file) for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteResourceId` | <code>string</code> | Yes | The resource ID |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] content = check onenoteClient->getResourceContent("1-res123");
```

**Sample response:**

The response is the raw binary content of the resource as a byte array.

</details>

<details>
<summary>updateResourceContent</summary>

Replace the binary content of a OneNote resource for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteResourceId` | <code>string</code> | Yes | The resource ID |
| `payload` | <code>byte[]</code> | Yes | The new resource binary content as bytes |

**Returns:** `OnenoteResource|error`

**Sample code:**

```ballerina
byte[] imageBytes = check io:fileReadBytes("image.png");
onenote:OnenoteResource result = check onenoteClient->updateResourceContent("1-res123", imageBytes);
```

**Sample response:**

```json
{"id": "1-res123", "contentUrl": "https://graph.microsoft.com/v1.0/me/onenote/resources/1-res123/content"}
```

</details>

<details>
<summary>deleteResourceContent</summary>

Delete the content of a OneNote resource for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteResourceId` | <code>string</code> | Yes | The resource ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteResourceContent("1-res123");
```

</details>

#### Section groups

<details>
<summary>listSectionGroups</summary>

List all top-level section groups for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `SectionGroupCollectionResponse|error`

**Sample code:**

```ballerina
onenote:SectionGroupCollectionResponse result = check onenoteClient->listSectionGroups();
```

**Sample response:**

```json
{"value": [{"id": "1-grp123", "displayName": "Project Groups", "createdDateTime": "2024-03-05T11:00:00Z"}]}
```

</details>

<details>
<summary>createSectionGroup</summary>

Create a top-level section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SectionGroup</code> | Yes | Section group properties; `displayName` is required |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->createSectionGroup({displayName: "Engineering"});
```

**Sample response:**

```json
{"id": "1-grp123", "displayName": "Engineering", "createdDateTime": "2024-07-20T10:00:00Z"}
```

</details>

<details>
<summary>getSectionGroup</summary>

Get a specific top-level section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getSectionGroup("1-grp123");
```

**Sample response:**

```json
{"id": "1-grp123", "displayName": "Engineering", "sectionsUrl": "https://graph.microsoft.com/v1.0/me/onenote/sectionGroups/1-grp123/sections"}
```

</details>

<details>
<summary>deleteSectionGroup</summary>

Delete a top-level section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteSectionGroup("1-grp123");
```

</details>

<details>
<summary>updateSectionGroup</summary>

Update properties of a top-level section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `payload` | <code>SectionGroup</code> | Yes | Updated section group properties |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->updateSectionGroup("1-grp123", {displayName: "Renamed Group"});
```

**Sample response:**

```json
{"id": "1-grp123", "displayName": "Renamed Group"}
```

</details>

<details>
<summary>countSectionGroups</summary>

Get the count of top-level section groups for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countSectionGroups();
```

**Sample response:**

```json
"3"
```

</details>

<details>
<summary>getGroupParentNotebook</summary>

Get the parent notebook of a top-level section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getGroupParentNotebook("1-grp123");
```

**Sample response:**

```json
{"id": "1-nb123", "displayName": "My Notebook", "userRole": "Owner"}
```

</details>

<details>
<summary>getGroupParentGroup</summary>

Get the parent section group of a top-level section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getGroupParentGroup("1-grp123");
```

**Sample response:**

```json
{"id": "1-parent-grp", "displayName": "Parent Group"}
```

</details>

<details>
<summary>listGroupSectionGroups</summary>

List nested section groups within a top-level section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `SectionGroupCollectionResponse|error`

**Sample code:**

```ballerina
onenote:SectionGroupCollectionResponse result = check onenoteClient->listGroupSectionGroups("1-grp123");
```

**Sample response:**

```json
{"value": [{"id": "1-nested-grp", "displayName": "Sub-Group"}]}
```

</details>

<details>
<summary>getGroupSectionGroup</summary>

Get a specific nested section group within a top-level section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The parent section group ID |
| `sectionGroupId1` | <code>string</code> | Yes | The nested section group ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getGroupSectionGroup("1-grp123", "1-nested-grp");
```

**Sample response:**

```json
{"id": "1-nested-grp", "displayName": "Sub-Group"}
```

</details>

<details>
<summary>countGroupSectionGroups</summary>

Get the count of nested section groups within a top-level section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countGroupSectionGroups("1-grp123");
```

**Sample response:**

```json
"2"
```

</details>

#### Section group: sections

<details>
<summary>listGroupSections</summary>

List sections within a top-level section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `OnenoteSectionCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenoteSectionCollectionResponse result = check onenoteClient->listGroupSections("1-grp123");
```

**Sample response:**

```json
{"value": [{"id": "1-sec123", "displayName": "Sprint Notes", "createdDateTime": "2024-02-10T09:00:00Z"}]}
```

</details>

<details>
<summary>createGroupSection</summary>

Create a section within a top-level section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `payload` | <code>OnenoteSection</code> | Yes | Section properties; `displayName` is required |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->createGroupSection("1-grp123", {displayName: "Sprint Notes"});
```

**Sample response:**

```json
{"id": "1-sec123", "displayName": "Sprint Notes", "createdDateTime": "2024-07-20T10:00:00Z"}
```

</details>

<details>
<summary>getGroupSection</summary>

Get a specific section within a top-level section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getGroupSection("1-grp123", "1-sec123");
```

**Sample response:**

```json
{"id": "1-sec123", "displayName": "Sprint Notes", "pagesUrl": "https://graph.microsoft.com/v1.0/me/onenote/sections/1-sec123/pages"}
```

</details>

<details>
<summary>deleteGroupSection</summary>

Delete a section from a top-level section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteGroupSection("1-grp123", "1-sec123");
```

</details>

<details>
<summary>updateGroupSection</summary>

Update properties of a section within a top-level section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `payload` | <code>OnenoteSection</code> | Yes | Updated section properties |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->updateGroupSection("1-grp123", "1-sec123", {displayName: "Updated Section"});
```

**Sample response:**

```json
{"id": "1-sec123", "displayName": "Updated Section"}
```

</details>

<details>
<summary>countGroupSections</summary>

Get the count of sections within a top-level section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countGroupSections("1-grp123");
```

**Sample response:**

```json
"4"
```

</details>

<details>
<summary>copyGroupSectionToNotebook</summary>

Copy a section from a top-level section group to a target notebook. Returns a long-running operation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID to copy |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Copy destination configuration |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation operation = check onenoteClient->copyGroupSectionToNotebook("1-grp123", "1-sec123", {id: "target-nb-id"});
```

**Sample response:**

```json
{"id": "1-op130", "status": "Running", "createdDateTime": "2024-07-20T10:00:00Z", "percentComplete": "0"}
```

</details>

<details>
<summary>copyGroupSectionToSectionGroup</summary>

Copy a section from a top-level section group to a target section group. Returns a long-running operation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID to copy |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Copy destination configuration |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation operation = check onenoteClient->copyGroupSectionToSectionGroup("1-grp123", "1-sec123", {id: "target-grp-id"});
```

**Sample response:**

```json
{"id": "1-op131", "status": "Running", "createdDateTime": "2024-07-20T10:00:00Z", "percentComplete": "0"}
```

</details>

<details>
<summary>getGroupSectionParentNotebook</summary>

Get the parent notebook of a section within a top-level section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getGroupSectionParentNotebook("1-grp123", "1-sec123");
```

**Sample response:**

```json
{"id": "1-nb123", "displayName": "My Notebook", "userRole": "Owner"}
```

</details>

<details>
<summary>getGroupSectionParentGroup</summary>

Get the parent section group of a section within a top-level section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getGroupSectionParentGroup("1-grp123", "1-sec123");
```

**Sample response:**

```json
{"id": "1-grp123", "displayName": "Engineering"}
```

</details>

#### Section group: section pages

<details>
<summary>listGroupSectionPages</summary>

List pages within a section in a top-level section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `OnenotePageCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenotePageCollectionResponse result = check onenoteClient->listGroupSectionPages("1-grp123", "1-sec123");
```

**Sample response:**

```json
{"value": [{"id": "1-pg123", "title": "Sprint Review", "createdDateTime": "2024-04-20T10:00:00Z"}]}
```

</details>

<details>
<summary>createGroupSectionPage</summary>

Create a page within a section in a top-level section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `payload` | <code>OnenotePage</code> | Yes | Page properties |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->createGroupSectionPage("1-grp123", "1-sec123", {title: "Sprint Review"});
```

**Sample response:**

```json
{"id": "1-pg123", "title": "Sprint Review", "createdDateTime": "2024-07-20T10:00:00Z"}
```

</details>

<details>
<summary>getGroupSectionPage</summary>

Get a specific page within a section in a top-level section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->getGroupSectionPage("1-grp123", "1-sec123", "1-pg123");
```

**Sample response:**

```json
{"id": "1-pg123", "title": "Sprint Review", "contentUrl": "https://graph.microsoft.com/v1.0/me/onenote/pages/1-pg123/content"}
```

</details>

<details>
<summary>deleteGroupSectionPage</summary>

Delete a page from a section in a top-level section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteGroupSectionPage("1-grp123", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>updateGroupSectionPage</summary>

Update properties of a page within a section in a top-level section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `payload` | <code>OnenotePage</code> | Yes | Updated page properties |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->updateGroupSectionPage("1-grp123", "1-sec123", "1-pg123", {title: "Updated Title"});
```

**Sample response:**

```json
{"id": "1-pg123", "title": "Updated Title"}
```

</details>

<details>
<summary>countGroupSectionPages</summary>

Get the count of pages within a section in a top-level section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countGroupSectionPages("1-grp123", "1-sec123");
```

**Sample response:**

```json
"6"
```

</details>

<details>
<summary>getGroupSectionPageContent</summary>

Get the HTML content of a page within a section in a top-level section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] content = check onenoteClient->getGroupSectionPageContent("1-grp123", "1-sec123", "1-pg123");
string html = check string:fromBytes(content);
```

**Sample response:**

The response is the raw HTML content of the page as a byte array.

</details>

<details>
<summary>updateGroupSectionPageContent</summary>

Replace the HTML content of a page within a section in a top-level section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `payload` | <code>byte[]</code> | Yes | The new page HTML content as bytes |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
byte[] html = "<!DOCTYPE html><html><body>Updated</body></html>".toBytes();
onenote:OnenotePage result = check onenoteClient->updateGroupSectionPageContent("1-grp123", "1-sec123", "1-pg123", html);
```

**Sample response:**

```json
{"id": "1-pg123", "title": "Sprint Review", "lastModifiedDateTime": "2024-07-20T10:05:00Z"}
```

</details>

<details>
<summary>deleteGroupSectionPageContent</summary>

Delete the content of a page within a section in a top-level section group for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteGroupSectionPageContent("1-grp123", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>copyGroupSectionPageToSection</summary>

Copy a page from a section group section to a target section. Returns a long-running operation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The source section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID to copy |
| `payload` | <code>CopyPageToSectionRequest</code> | Yes | Copy destination; `id` is the target section ID |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation operation = check onenoteClient->copyGroupSectionPageToSection("1-grp123", "1-sec123", "1-pg123", {id: "target-sec-id"});
```

**Sample response:**

```json
{"id": "1-op132", "status": "Running", "createdDateTime": "2024-07-20T10:00:00Z", "percentComplete": "0"}
```

</details>

<details>
<summary>patchGroupSectionPageContent</summary>

Apply incremental updates to a page within a section group section using PATCH commands.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `payload` | <code>PatchPageContentRequest</code> | Yes | List of patch commands |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->patchGroupSectionPageContent("1-grp123", "1-sec123", "1-pg123", {commands: [{action: "append", target: "body", content: "<p>Appended</p>"}]});
```

</details>

<details>
<summary>previewGroupSectionPage</summary>

Get a preview of a page within a section group section for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |

**Returns:** `OnenotePagePreview|error`

**Sample code:**

```ballerina
onenote:OnenotePagePreview result = check onenoteClient->previewGroupSectionPage("1-grp123", "1-sec123", "1-pg123");
```

**Sample response:**

```json
{"previewText": "Sprint review notes: ...", "links": {"previewImageUrl": {"href": ""}}}
```

</details>

<details>
<summary>getGroupSectionPageParentNotebook</summary>

Get the parent notebook of a page within a section group section for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getGroupSectionPageParentNotebook("1-grp123", "1-sec123", "1-pg123");
```

**Sample response:**

```json
{"id": "1-nb123", "displayName": "My Notebook", "userRole": "Owner"}
```

</details>

<details>
<summary>getGroupSectionPageParentSection</summary>

Get the parent section of a page within a section group section for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The section group ID |
| `onenoteSectionId` | <code>string</code> | Yes | The section ID |
| `onenotePageId` | <code>string</code> | Yes | The page ID |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `select` | <code>string[]</code> | No | Fields to include in response |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getGroupSectionPageParentSection("1-grp123", "1-sec123", "1-pg123");
```

**Sample response:**

```json
{"id": "1-sec123", "displayName": "Sprint Notes"}
```

</details>

<details>
<summary>listSections</summary>

List all OneNote sections owned by the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteSectionCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenoteSectionCollectionResponse result = check onenoteClient->listSections(top = 10);
```

</details>

<details>
<summary>createSection</summary>

Create a section in the default notebook of the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>OnenoteSection</code> | Yes | The section to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->createSection({displayName: "Sprint Notes"});
```

</details>

<details>
<summary>getSection</summary>

Get a section by its ID for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getSection("1-sec123");
```

**Sample response:**

```json
{"id": "1-sec123", "displayName": "Sprint Notes"}
```

</details>

<details>
<summary>deleteSection</summary>

Delete a section for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `ifMatch` | <code>string</code> | No | ETag of the section, for conditional deletion |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteSection("1-sec123");
```

</details>

<details>
<summary>updateSection</summary>

Update a section for the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `payload` | <code>OnenoteSection</code> | Yes | Updated section properties |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->updateSection("1-sec123", {displayName: "Renamed Notes"});
```

</details>

<details>
<summary>copySectionToNotebook</summary>

Copy a section of the signed-in user to another notebook.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section to copy |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Copy request describing the destination notebook |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copySectionToNotebook("1-sec123", {});
```

</details>

<details>
<summary>copySectionToSectionGroup</summary>

Copy a section of the signed-in user to a section group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section to copy |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Copy request describing the destination section group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copySectionToSectionGroup("1-sec123", {});
```

</details>

<details>
<summary>listSectionPages</summary>

List the pages in a section of the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePageCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenotePageCollectionResponse result = check onenoteClient->listSectionPages("1-sec123", top = 5);
```

</details>

<details>
<summary>createSectionPage</summary>

Create a page in a section of the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `payload` | <code>OnenotePage</code> | Yes | The page to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->createSectionPage("1-sec123", {title: "Meeting notes"});
```

</details>

<details>
<summary>getSectionPage</summary>

Get a page in a section of the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->getSectionPage("1-sec123", "1-pg123");
```

</details>

<details>
<summary>deleteSectionPage</summary>

Delete a page in a section of the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `ifMatch` | <code>string</code> | No | ETag of the page, for conditional deletion |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteSectionPage("1-sec123", "1-pg123");
```

</details>

<details>
<summary>updateSectionPage</summary>

Update the properties of a page in a section of the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `payload` | <code>OnenotePage</code> | Yes | Updated page properties |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->updateSectionPage("1-sec123", "1-pg123", {title: "Revised notes"});
```

</details>

<details>
<summary>getSectionPageContent</summary>

Get the HTML content of a page in a section of the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] content = check onenoteClient->getSectionPageContent("1-sec123", "1-pg123");
```

</details>

<details>
<summary>updateSectionPageContent</summary>

Replace the HTML content of a page in a section of the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `payload` | <code>byte[]</code> | Yes | HTML content of the page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->updateSectionPageContent("1-sec123", "1-pg123", "<html><body>Hello</body></html>".toBytes());
```

</details>

<details>
<summary>deleteSectionPageContent</summary>

Delete the content of a page in a section of the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteSectionPageContent("1-sec123", "1-pg123");
```

</details>

<details>
<summary>copySectionPageToSection</summary>

Copy a page in a section of the signed-in user to another section.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section that contains the page |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page to copy |
| `payload` | <code>CopyPageToSectionRequest</code> | Yes | Copy request describing the destination section |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copySectionPageToSection("1-sec123", "1-pg123", {});
```

</details>

<details>
<summary>patchSectionPageContent</summary>

Apply partial content updates to a page in a section of the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `payload` | <code>PatchPageContentRequest</code> | Yes | Patch commands to apply to the page content |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->patchSectionPageContent("1-sec123", "1-pg123", {});
```

</details>

<details>
<summary>previewSectionPage</summary>

Get a text preview of a page in a section of the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePagePreview|error`

**Sample code:**

```ballerina
onenote:OnenotePagePreview result = check onenoteClient->previewSectionPage("1-sec123", "1-pg123");
```

</details>

<details>
<summary>getSectionPageParentNotebook</summary>

Get the notebook that contains a page in a section of the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getSectionPageParentNotebook("1-sec123", "1-pg123");
```

</details>

<details>
<summary>getSectionPageParentSection</summary>

Get the section that contains a page in a section of the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getSectionPageParentSection("1-sec123", "1-pg123");
```

</details>

<details>
<summary>countSectionPages</summary>

Count the pages in a section of the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `string|error`

**Sample code:**

```ballerina
string count = check onenoteClient->countSectionPages("1-sec123");
```

</details>

<details>
<summary>getSectionParentNotebook</summary>

Get the notebook that contains a section of the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getSectionParentNotebook("1-sec123");
```

</details>

<details>
<summary>getSectionParentGroup</summary>

Get the section group that contains a section of the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getSectionParentGroup("1-sec123");
```

</details>

<details>
<summary>countSections</summary>

Count the OneNote sections owned by the signed-in user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `string|error`

**Sample code:**

```ballerina
string count = check onenoteClient->countSections();
```

</details>

<details>
<summary>getUserOnenote</summary>

Get the OneNote root resource for the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Onenote|error`

**Sample code:**

```ballerina
onenote:Onenote result = check onenoteClient->getUserOnenote("user-id");
```

**Sample response:**

```json
{"id": "onenote-root"}
```

</details>

<details>
<summary>deleteUserOnenote</summary>

Delete the OneNote root resource for the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `ifMatch` | <code>string</code> | No | ETag of the resource, for conditional deletion |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserOnenote("user-id");
```

</details>

<details>
<summary>updateUserOnenote</summary>

Update the OneNote root resource for the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `payload` | <code>Onenote</code> | Yes | Updated OneNote resource properties |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Onenote|error`

**Sample code:**

```ballerina
onenote:Onenote result = check onenoteClient->updateUserOnenote("user-id", {});
```

</details>

<details>
<summary>listUserNotebooks</summary>

List the OneNote notebooks of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `NotebookCollectionResponse|error`

**Sample code:**

```ballerina
onenote:NotebookCollectionResponse result = check onenoteClient->listUserNotebooks("user-id", top = 10);
```

</details>

<details>
<summary>createUserNotebook</summary>

Create a notebook for the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `payload` | <code>Notebook</code> | Yes | The notebook to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->createUserNotebook("user-id", {displayName: "Project Notes"});
```

</details>

<details>
<summary>getUserNotebook</summary>

Get a notebook of the specified user by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getUserNotebook("user-id", "1-nb123");
```

</details>

<details>
<summary>deleteUserNotebook</summary>

Delete a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `ifMatch` | <code>string</code> | No | ETag of the notebook, for conditional deletion |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserNotebook("user-id", "1-nb123");
```

</details>

<details>
<summary>updateUserNotebook</summary>

Update a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `payload` | <code>Notebook</code> | Yes | Updated notebook properties |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->updateUserNotebook("user-id", "1-nb123", {displayName: "Renamed Notebook"});
```

</details>

<details>
<summary>copyUserNotebook</summary>

Copy a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook to copy |
| `payload` | <code>CopyNotebookRequest</code> | Yes | Copy request describing the destination |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserNotebook("user-id", "1-nb123", {});
```

</details>

<details>
<summary>listUserNotebookSectionGroups</summary>

List the section groups of a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `SectionGroupCollectionResponse|error`

**Sample code:**

```ballerina
onenote:SectionGroupCollectionResponse result = check onenoteClient->listUserNotebookSectionGroups("user-id", "1-nb123");
```

</details>

<details>
<summary>createUserNotebookSectionGroup</summary>

Create a section group in a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `payload` | <code>SectionGroup</code> | Yes | The section group to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->createUserNotebookSectionGroup("user-id", "1-nb123", {displayName: "Archive"});
```

</details>

<details>
<summary>getUserNotebookSectionGroup</summary>

Get a section group of a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getUserNotebookSectionGroup("user-id", "1-nb123", "1-sg123");
```

</details>

<details>
<summary>deleteUserNotebookSectionGroup</summary>

Delete a section group of a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `ifMatch` | <code>string</code> | No | ETag of the section group, for conditional deletion |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserNotebookSectionGroup("user-id", "1-nb123", "1-sg123");
```

</details>

<details>
<summary>updateUserNotebookSectionGroup</summary>

Update a section group of a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `payload` | <code>SectionGroup</code> | Yes | Updated section group properties |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->updateUserNotebookSectionGroup("user-id", "1-nb123", "1-sg123", {displayName: "Archive 2026"});
```

</details>

<details>
<summary>getUserNbGroupParentNotebook</summary>

Get the notebook that contains a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getUserNbGroupParentNotebook("user-id", "1-nb123", "1-sg123");
```

</details>

<details>
<summary>getUserNbGroupParentGroup</summary>

Get the section group that contains a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getUserNbGroupParentGroup("user-id", "1-nb123", "1-sg123");
```

</details>

<details>
<summary>listUserNbGroupSectionGroups</summary>

List the nested section groups of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the parent section group |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `SectionGroupCollectionResponse|error`

**Sample code:**

```ballerina
onenote:SectionGroupCollectionResponse result = check onenoteClient->listUserNbGroupSectionGroups("user-id", "1-nb123", "1-sg123");
```

</details>

<details>
<summary>getUserNbGroupSectionGroup</summary>

Get a nested section group of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the parent section group |
| `sectionGroupId1` | <code>string</code> | Yes | The unique identifier of the nested section group |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getUserNbGroupSectionGroup("user-id", "1-nb123", "1-sg123", "1-sg456");
```

</details>

<details>
<summary>countUserNbGroupSectionGroups</summary>

Count the nested section groups of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the parent section group |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `string|error`

**Sample code:**

```ballerina
string count = check onenoteClient->countUserNbGroupSectionGroups("user-id", "1-nb123", "1-sg123");
```

</details>

<details>
<summary>listUserNbGroupSections</summary>

List the sections of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteSectionCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenoteSectionCollectionResponse result = check onenoteClient->listUserNbGroupSections("user-id", "1-nb123", "1-sg123");
```

</details>

<details>
<summary>createUserNbGroupSection</summary>

Create a section in a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `payload` | <code>OnenoteSection</code> | Yes | The section to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->createUserNbGroupSection("user-id", "1-nb123", "1-sg123", {displayName: "Q1 Notes"});
```

</details>

<details>
<summary>getUserNbGroupSection</summary>

Get a section in a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getUserNbGroupSection("user-id", "1-nb123", "1-sg123", "1-sec123");
```

</details>

<details>
<summary>deleteUserNbGroupSection</summary>

Delete a section in a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `ifMatch` | <code>string</code> | No | ETag of the section, for conditional deletion |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserNbGroupSection("user-id", "1-nb123", "1-sg123", "1-sec123");
```

</details>

<details>
<summary>updateUserNbGroupSection</summary>

Update a section in a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `payload` | <code>OnenoteSection</code> | Yes | Updated section properties |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->updateUserNbGroupSection("user-id", "1-nb123", "1-sg123", "1-sec123", {displayName: "Renamed Section"});
```

</details>

<details>
<summary>copyUserNbGroupSectionToNotebook</summary>

Copy a section in a section group of the specified user to a notebook.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section to copy |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Copy request describing the destination notebook |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserNbGroupSectionToNotebook("user-id", "1-nb123", "1-sg123", "1-sec123", {});
```

</details>

<details>
<summary>copyUserNbGroupSectionToSectionGroup</summary>

Copy a section in a section group of the specified user to another section group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section to copy |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Copy request describing the destination section group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserNbGroupSectionToSectionGroup("user-id", "1-nb123", "1-sg123", "1-sec123", {});
```

</details>

<details>
<summary>listUserNbGroupSectionPages</summary>

List the pages of a section in a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePageCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenotePageCollectionResponse result = check onenoteClient->listUserNbGroupSectionPages("user-id", "1-nb123", "1-sg123", "1-sec123", top = 5);
```

</details>

<details>
<summary>createUserNbGroupSectionPage</summary>

Create a page in a section of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `payload` | <code>OnenotePage</code> | Yes | The page to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->createUserNbGroupSectionPage("user-id", "1-nb123", "1-sg123", "1-sec123", {title: "Meeting notes"});
```

</details>

<details>
<summary>getUserNbGroupSectionPage</summary>

Get a page in a section of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->getUserNbGroupSectionPage("user-id", "1-nb123", "1-sg123", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>deleteUserNbGroupSectionPage</summary>

Delete a page in a section of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `ifMatch` | <code>string</code> | No | ETag of the page, for conditional deletion |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserNbGroupSectionPage("user-id", "1-nb123", "1-sg123", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>updateUserNbGroupSectionPage</summary>

Update the properties of a page in a section of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `payload` | <code>OnenotePage</code> | Yes | Updated page properties |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->updateUserNbGroupSectionPage("user-id", "1-nb123", "1-sg123", "1-sec123", "1-pg123", {title: "Revised notes"});
```

</details>

<details>
<summary>getUserNbGroupSectionPageContent</summary>

Get the HTML content of a page in a section of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] content = check onenoteClient->getUserNbGroupSectionPageContent("user-id", "1-nb123", "1-sg123", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>updateUserNbGroupSectionPageContent</summary>

Replace the HTML content of a page in a section of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `payload` | <code>byte[]</code> | Yes | HTML content of the page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->updateUserNbGroupSectionPageContent("user-id", "1-nb123", "1-sg123", "1-sec123", "1-pg123", "<html><body>Hello</body></html>".toBytes());
```

</details>

<details>
<summary>deleteUserNbGroupSectionPageContent</summary>

Delete the content of a page in a section of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserNbGroupSectionPageContent("user-id", "1-nb123", "1-sg123", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>copyUserNbGroupSectionPageToSection</summary>

Copy a page in a section of a section group of the specified user to another section.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section that contains the page |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page to copy |
| `payload` | <code>CopyPageToSectionRequest</code> | Yes | Copy request describing the destination section |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserNbGroupSectionPageToSection("user-id", "1-nb123", "1-sg123", "1-sec123", "1-pg123", {});
```

</details>

<details>
<summary>patchUserNbGroupSectionPageContent</summary>

Apply partial content updates to a page in a section of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `payload` | <code>PatchPageContentRequest</code> | Yes | Patch commands to apply to the page content |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->patchUserNbGroupSectionPageContent("user-id", "1-nb123", "1-sg123", "1-sec123", "1-pg123", {});
```

</details>

<details>
<summary>previewUserNbGroupSectionPage</summary>

Get a text preview of a page in a section of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePagePreview|error`

**Sample code:**

```ballerina
onenote:OnenotePagePreview result = check onenoteClient->previewUserNbGroupSectionPage("user-id", "1-nb123", "1-sg123", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>getUserNbGroupSectionPageNotebook</summary>

Get the notebook that contains a page in a section of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getUserNbGroupSectionPageNotebook("user-id", "1-nb123", "1-sg123", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>getUserNbGroupSectionPageSection</summary>

Get the section that contains a page in a section of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getUserNbGroupSectionPageSection("user-id", "1-nb123", "1-sg123", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>countUserNbGroupSectionPages</summary>

Count the pages in a section of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `string|error`

**Sample code:**

```ballerina
string count = check onenoteClient->countUserNbGroupSectionPages("user-id", "1-nb123", "1-sg123", "1-sec123");
```

</details>

<details>
<summary>getUserNbGroupSectionParentNotebook</summary>

Get the notebook that contains a section in a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getUserNbGroupSectionParentNotebook("user-id", "1-nb123", "1-sg123", "1-sec123");
```

</details>

<details>
<summary>getUserNbGroupSectionParentGroup</summary>

Get the section group that contains a section in a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getUserNbGroupSectionParentGroup("user-id", "1-nb123", "1-sg123", "1-sec123");
```

</details>

<details>
<summary>countUserNbGroupSections</summary>

Count the sections of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `string|error`

**Sample code:**

```ballerina
string count = check onenoteClient->countUserNbGroupSections("user-id", "1-nb123", "1-sg123");
```

</details>

<details>
<summary>countUserNotebookSectionGroups</summary>

Count the section groups of a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `string|error`

**Sample code:**

```ballerina
string count = check onenoteClient->countUserNotebookSectionGroups("user-id", "1-nb123");
```

</details>

<details>
<summary>listUserNotebookSections</summary>

List the sections of a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteSectionCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenoteSectionCollectionResponse result = check onenoteClient->listUserNotebookSections("user-id", "1-nb123", top = 10);
```

</details>

<details>
<summary>createUserNotebookSection</summary>

Create a section in a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `payload` | <code>OnenoteSection</code> | Yes | The section to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->createUserNotebookSection("user-id", "1-nb123", {displayName: "Sprint Notes"});
```

</details>

<details>
<summary>getUserNotebookSection</summary>

Get a section of a notebook of the specified user by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getUserNotebookSection("user-id", "1-nb123", "1-sec123");
```

</details>

<details>
<summary>deleteUserNotebookSection</summary>

Delete a section of a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `ifMatch` | <code>string</code> | No | ETag of the section, for conditional deletion |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserNotebookSection("user-id", "1-nb123", "1-sec123");
```

</details>

<details>
<summary>updateUserNotebookSection</summary>

Update a section of a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `payload` | <code>OnenoteSection</code> | Yes | Updated section properties |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->updateUserNotebookSection("user-id", "1-nb123", "1-sec123", {displayName: "Renamed Section"});
```

</details>

<details>
<summary>copyUserNbSectionToNotebook</summary>

Copy a section of a notebook of the specified user to another notebook.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section to copy |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Copy request describing the destination notebook |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserNbSectionToNotebook("user-id", "1-nb123", "1-sec123", {});
```

</details>

<details>
<summary>copyUserNbSectionToSectionGroup</summary>

Copy a section of a notebook of the specified user to a section group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section to copy |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Copy request describing the destination section group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserNbSectionToSectionGroup("user-id", "1-nb123", "1-sec123", {});
```

</details>

<details>
<summary>listUserNbSectionPages</summary>

List the pages of a section of a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePageCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenotePageCollectionResponse result = check onenoteClient->listUserNbSectionPages("user-id", "1-nb123", "1-sec123", top = 5);
```

</details>

<details>
<summary>createUserNbSectionPage</summary>

Create a page in a section of a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `payload` | <code>OnenotePage</code> | Yes | The page to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->createUserNbSectionPage("user-id", "1-nb123", "1-sec123", {title: "Meeting notes"});
```

</details>

<details>
<summary>getUserNbSectionPage</summary>

Get a page in a section of a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->getUserNbSectionPage("user-id", "1-nb123", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>deleteUserNbSectionPage</summary>

Delete a page in a section of a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `ifMatch` | <code>string</code> | No | ETag of the page, for conditional deletion |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserNbSectionPage("user-id", "1-nb123", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>updateUserNbSectionPage</summary>

Update the properties of a page in a section of a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `payload` | <code>OnenotePage</code> | Yes | Updated page properties |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->updateUserNbSectionPage("user-id", "1-nb123", "1-sec123", "1-pg123", {title: "Revised notes"});
```

</details>

<details>
<summary>getUserNbSectionPageContent</summary>

Get the HTML content of a page in a section of a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] content = check onenoteClient->getUserNbSectionPageContent("user-id", "1-nb123", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>updateUserNbSectionPageContent</summary>

Replace the HTML content of a page in a section of a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `payload` | <code>byte[]</code> | Yes | HTML content of the page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->updateUserNbSectionPageContent("user-id", "1-nb123", "1-sec123", "1-pg123", "<html><body>Hello</body></html>".toBytes());
```

</details>

<details>
<summary>deleteUserNbSectionPageContent</summary>

Delete the content of a page in a section of a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserNbSectionPageContent("user-id", "1-nb123", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>copyUserNbSectionPageToSection</summary>

Copy a page in a section of a notebook of the specified user to another section.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section that contains the page |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page to copy |
| `payload` | <code>CopyPageToSectionRequest</code> | Yes | Copy request describing the destination section |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserNbSectionPageToSection("user-id", "1-nb123", "1-sec123", "1-pg123", {});
```

</details>

<details>
<summary>patchUserNbSectionPageContent</summary>

Apply partial content updates to a page in a section of a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `payload` | <code>PatchPageContentRequest</code> | Yes | Patch commands to apply to the page content |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->patchUserNbSectionPageContent("user-id", "1-nb123", "1-sec123", "1-pg123", {});
```

</details>

<details>
<summary>previewUserNbSectionPage</summary>

Get a text preview of a page in a section of a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePagePreview|error`

**Sample code:**

```ballerina
onenote:OnenotePagePreview result = check onenoteClient->previewUserNbSectionPage("user-id", "1-nb123", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>getUserNbSectionPageParentNotebook</summary>

Get the notebook that contains a page in a section of a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getUserNbSectionPageParentNotebook("user-id", "1-nb123", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>getUserNbSectionPageParentSection</summary>

Get the section that contains a page in a section of a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getUserNbSectionPageParentSection("user-id", "1-nb123", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>countUserNbSectionPages</summary>

Count the pages in a section of a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `string|error`

**Sample code:**

```ballerina
string count = check onenoteClient->countUserNbSectionPages("user-id", "1-nb123", "1-sec123");
```

</details>

<details>
<summary>getUserNbSectionParentNotebook</summary>

Get the notebook that contains a section of a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getUserNbSectionParentNotebook("user-id", "1-nb123", "1-sec123");
```

</details>

<details>
<summary>getUserNbSectionParentGroup</summary>

Get the section group that contains a section of a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getUserNbSectionParentGroup("user-id", "1-nb123", "1-sec123");
```

</details>

<details>
<summary>countUserNotebookSections</summary>

Count the sections of a notebook of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `notebookId` | <code>string</code> | Yes | The unique identifier of the notebook |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `string|error`

**Sample code:**

```ballerina
string count = check onenoteClient->countUserNotebookSections("user-id", "1-nb123");
```

</details>

<details>
<summary>countUserNotebooks</summary>

Count the notebooks of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `string|error`

**Sample code:**

```ballerina
string count = check onenoteClient->countUserNotebooks("user-id");
```

</details>

<details>
<summary>getUserNotebookFromWebUrl</summary>

Get the notebook that corresponds to a web URL for the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `payload` | <code>GetNotebookFromWebUrlRequest</code> | Yes | Request containing the web URL of the notebook |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `CopyNotebookModel|error`

**Sample code:**

```ballerina
onenote:CopyNotebookModel result = check onenoteClient->getUserNotebookFromWebUrl("user-id", {});
```

</details>

<details>
<summary>getUserRecentNotebooks</summary>

List the recent notebooks of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `includePersonalNotebooks` | <code>boolean</code> | Yes | Whether to include personal notebooks in the results |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `count` | <code>boolean</code> | No | Include total item count |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `RecentNotebookCollectionResponse|error`

**Sample code:**

```ballerina
onenote:RecentNotebookCollectionResponse result = check onenoteClient->getUserRecentNotebooks("user-id", true, top = 5);
```

</details>

<details>
<summary>listUserOperations</summary>

List the OneNote long-running operations of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteOperationCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenoteOperationCollectionResponse result = check onenoteClient->listUserOperations("user-id", top = 10);
```

</details>

<details>
<summary>createUserOperation</summary>

Create a long-running OneNote operation for the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `payload` | <code>OnenoteOperation</code> | Yes | The operation to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->createUserOperation("user-id", {});
```

</details>

<details>
<summary>getUserOperation</summary>

Get a long-running OneNote operation of the specified user by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteOperationId` | <code>string</code> | Yes | The unique identifier of the operation |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->getUserOperation("user-id", "1-op123");
```

</details>

<details>
<summary>deleteUserOperation</summary>

Delete a long-running OneNote operation of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteOperationId` | <code>string</code> | Yes | The unique identifier of the operation |
| `ifMatch` | <code>string</code> | No | ETag of the operation, for conditional deletion |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserOperation("user-id", "1-op123");
```

</details>

<details>
<summary>updateUserOperation</summary>

Update a long-running OneNote operation of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteOperationId` | <code>string</code> | Yes | The unique identifier of the operation |
| `payload` | <code>OnenoteOperation</code> | Yes | Updated operation properties |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->updateUserOperation("user-id", "1-op123", {});
```

</details>

<details>
<summary>countUserOperations</summary>

Count the long-running OneNote operations of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `string|error`

**Sample code:**

```ballerina
string count = check onenoteClient->countUserOperations("user-id");
```

</details>

<details>
<summary>listUserPages</summary>

List the OneNote pages of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePageCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenotePageCollectionResponse result = check onenoteClient->listUserPages("user-id", top = 10);
```

</details>

<details>
<summary>createUserPage</summary>

Create a page for the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `payload` | <code>OnenotePage</code> | Yes | The page to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->createUserPage("user-id", {title: "Meeting notes"});
```

</details>

<details>
<summary>getUserPage</summary>

Get a page of the specified user by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->getUserPage("user-id", "1-pg123");
```

</details>

<details>
<summary>deleteUserPage</summary>

Delete a page of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `ifMatch` | <code>string</code> | No | ETag of the page, for conditional deletion |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserPage("user-id", "1-pg123");
```

</details>

<details>
<summary>updateUserPage</summary>

Update the properties of a page of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `payload` | <code>OnenotePage</code> | Yes | Updated page properties |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->updateUserPage("user-id", "1-pg123", {title: "Revised notes"});
```

</details>

<details>
<summary>getUserPageContent</summary>

Get the HTML content of a page of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] content = check onenoteClient->getUserPageContent("user-id", "1-pg123");
```

</details>

<details>
<summary>updateUserPageContent</summary>

Replace the HTML content of a page of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `payload` | <code>byte[]</code> | Yes | HTML content of the page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->updateUserPageContent("user-id", "1-pg123", "<html><body>Hello</body></html>".toBytes());
```

</details>

<details>
<summary>deleteUserPageContent</summary>

Delete the content of a page of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserPageContent("user-id", "1-pg123");
```

</details>

<details>
<summary>copyUserPageToSection</summary>

Copy a page of the specified user to a section.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page to copy |
| `payload` | <code>CopyPageToSectionRequest</code> | Yes | Copy request describing the destination section |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserPageToSection("user-id", "1-pg123", {});
```

</details>

<details>
<summary>patchUserPageContent</summary>

Apply partial content updates to a page of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `payload` | <code>PatchPageContentRequest</code> | Yes | Patch commands to apply to the page content |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->patchUserPageContent("user-id", "1-pg123", {});
```

</details>

<details>
<summary>previewUserPage</summary>

Get a text preview of a page of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePagePreview|error`

**Sample code:**

```ballerina
onenote:OnenotePagePreview result = check onenoteClient->previewUserPage("user-id", "1-pg123");
```

</details>

<details>
<summary>getUserPageParentNotebook</summary>

Get the notebook that contains a page of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getUserPageParentNotebook("user-id", "1-pg123");
```

</details>

<details>
<summary>getUserPageParentSection</summary>

Get the section that contains a page of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getUserPageParentSection("user-id", "1-pg123");
```

</details>

<details>
<summary>countUserPages</summary>

Count the OneNote pages of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `string|error`

**Sample code:**

```ballerina
string count = check onenoteClient->countUserPages("user-id");
```

</details>

<details>
<summary>listUserResources</summary>

List the OneNote resources of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteResourceCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenoteResourceCollectionResponse result = check onenoteClient->listUserResources("user-id", top = 10);
```

</details>

<details>
<summary>createUserResource</summary>

Create a resource for the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `payload` | <code>OnenoteResource</code> | Yes | The resource to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteResource|error`

**Sample code:**

```ballerina
onenote:OnenoteResource result = check onenoteClient->createUserResource("user-id", {});
```

</details>

<details>
<summary>getUserResource</summary>

Get a resource of the specified user by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteResourceId` | <code>string</code> | Yes | The unique identifier of the resource |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteResource|error`

**Sample code:**

```ballerina
onenote:OnenoteResource result = check onenoteClient->getUserResource("user-id", "1-res123");
```

</details>

<details>
<summary>deleteUserResource</summary>

Delete a resource of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteResourceId` | <code>string</code> | Yes | The unique identifier of the resource |
| `ifMatch` | <code>string</code> | No | ETag of the resource, for conditional deletion |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserResource("user-id", "1-res123");
```

</details>

<details>
<summary>updateUserResource</summary>

Update a resource of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteResourceId` | <code>string</code> | Yes | The unique identifier of the resource |
| `payload` | <code>OnenoteResource</code> | Yes | Updated resource properties |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteResource|error`

**Sample code:**

```ballerina
onenote:OnenoteResource result = check onenoteClient->updateUserResource("user-id", "1-res123", {});
```

</details>

<details>
<summary>getUserResourceContent</summary>

Get the binary content of a resource of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteResourceId` | <code>string</code> | Yes | The unique identifier of the resource |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] content = check onenoteClient->getUserResourceContent("user-id", "1-res123");
```

</details>

<details>
<summary>updateUserResourceContent</summary>

Replace the binary content of a resource of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteResourceId` | <code>string</code> | Yes | The unique identifier of the resource |
| `payload` | <code>byte[]</code> | Yes | Binary content of the resource |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteResource|error`

**Sample code:**

```ballerina
onenote:OnenoteResource result = check onenoteClient->updateUserResourceContent("user-id", "1-res123", [0x89, 0x50]);
```

</details>

<details>
<summary>deleteUserResourceContent</summary>

Delete the binary content of a resource of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteResourceId` | <code>string</code> | Yes | The unique identifier of the resource |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserResourceContent("user-id", "1-res123");
```

</details>

<details>
<summary>countUserResources</summary>

Count the OneNote resources of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `string|error`

**Sample code:**

```ballerina
string count = check onenoteClient->countUserResources("user-id");
```

</details>

<details>
<summary>listUserSectionGroups</summary>

List the section groups of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `SectionGroupCollectionResponse|error`

**Sample code:**

```ballerina
onenote:SectionGroupCollectionResponse result = check onenoteClient->listUserSectionGroups("user-id", top = 10);
```

</details>

<details>
<summary>createUserSectionGroup</summary>

Create a section group for the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `payload` | <code>SectionGroup</code> | Yes | The section group to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->createUserSectionGroup("user-id", {displayName: "Archive"});
```

</details>

<details>
<summary>getUserSectionGroup</summary>

Get a section group of the specified user by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getUserSectionGroup("user-id", "1-sg123");
```

</details>

<details>
<summary>deleteUserSectionGroup</summary>

Delete a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `ifMatch` | <code>string</code> | No | ETag of the section group, for conditional deletion |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserSectionGroup("user-id", "1-sg123");
```

</details>

<details>
<summary>updateUserSectionGroup</summary>

Update a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `payload` | <code>SectionGroup</code> | Yes | Updated section group properties |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->updateUserSectionGroup("user-id", "1-sg123", {displayName: "Archive 2026"});
```

</details>

<details>
<summary>getUserGroupParentNotebook</summary>

Get the notebook that contains a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getUserGroupParentNotebook("user-id", "1-sg123");
```

</details>

<details>
<summary>getUserGroupParentGroup</summary>

Get the section group that contains a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getUserGroupParentGroup("user-id", "1-sg123");
```

</details>

<details>
<summary>listUserGroupSectionGroups</summary>

List the nested section groups of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the parent section group |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `SectionGroupCollectionResponse|error`

**Sample code:**

```ballerina
onenote:SectionGroupCollectionResponse result = check onenoteClient->listUserGroupSectionGroups("user-id", "1-sg123");
```

</details>

<details>
<summary>getUserGroupSectionGroup</summary>

Get a nested section group of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the parent section group |
| `sectionGroupId1` | <code>string</code> | Yes | The unique identifier of the nested section group |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getUserGroupSectionGroup("user-id", "1-sg123", "1-sg456");
```

</details>

<details>
<summary>countUserGroupSectionGroups</summary>

Count the nested section groups of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the parent section group |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `string|error`

**Sample code:**

```ballerina
string count = check onenoteClient->countUserGroupSectionGroups("user-id", "1-sg123");
```

</details>

<details>
<summary>listUserGroupSections</summary>

List the sections of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteSectionCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenoteSectionCollectionResponse result = check onenoteClient->listUserGroupSections("user-id", "1-sg123", top = 10);
```

</details>

<details>
<summary>createUserGroupSection</summary>

Create a section in a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `payload` | <code>OnenoteSection</code> | Yes | The section to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->createUserGroupSection("user-id", "1-sg123", {displayName: "Q1 Notes"});
```

</details>

<details>
<summary>getUserGroupSection</summary>

Get a section in a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getUserGroupSection("user-id", "1-sg123", "1-sec123");
```

</details>

<details>
<summary>deleteUserGroupSection</summary>

Delete a section in a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `ifMatch` | <code>string</code> | No | ETag of the section, for conditional deletion |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserGroupSection("user-id", "1-sg123", "1-sec123");
```

</details>

<details>
<summary>updateUserGroupSection</summary>

Update a section in a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `payload` | <code>OnenoteSection</code> | Yes | Updated section properties |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->updateUserGroupSection("user-id", "1-sg123", "1-sec123", {displayName: "Renamed Section"});
```

</details>

<details>
<summary>copyUserGroupSectionToNotebook</summary>

Copy a section in a section group of the specified user to a notebook.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section to copy |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Copy request describing the destination notebook |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserGroupSectionToNotebook("user-id", "1-sg123", "1-sec123", {});
```

</details>

<details>
<summary>copyUserGroupSectionToSectionGroup</summary>

Copy a section in a section group of the specified user to another section group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section to copy |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Copy request describing the destination section group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserGroupSectionToSectionGroup("user-id", "1-sg123", "1-sec123", {});
```

</details>

<details>
<summary>listUserGroupSectionPages</summary>

List the pages of a section in a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePageCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenotePageCollectionResponse result = check onenoteClient->listUserGroupSectionPages("user-id", "1-sg123", "1-sec123", top = 5);
```

</details>

<details>
<summary>createUserGroupSectionPage</summary>

Create a page in a section of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `payload` | <code>OnenotePage</code> | Yes | The page to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->createUserGroupSectionPage("user-id", "1-sg123", "1-sec123", {title: "Meeting notes"});
```

</details>

<details>
<summary>getUserGroupSectionPage</summary>

Get a page in a section of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->getUserGroupSectionPage("user-id", "1-sg123", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>deleteUserGroupSectionPage</summary>

Delete a page in a section of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `ifMatch` | <code>string</code> | No | ETag of the page, for conditional deletion |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserGroupSectionPage("user-id", "1-sg123", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>updateUserGroupSectionPage</summary>

Update the properties of a page in a section of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `payload` | <code>OnenotePage</code> | Yes | Updated page properties |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->updateUserGroupSectionPage("user-id", "1-sg123", "1-sec123", "1-pg123", {title: "Revised notes"});
```

</details>

<details>
<summary>getUserGroupSectionPageContent</summary>

Get the HTML content of a page in a section of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] content = check onenoteClient->getUserGroupSectionPageContent("user-id", "1-sg123", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>updateUserGroupSectionPageContent</summary>

Replace the HTML content of a page in a section of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `payload` | <code>byte[]</code> | Yes | HTML content of the page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->updateUserGroupSectionPageContent("user-id", "1-sg123", "1-sec123", "1-pg123", "<html><body>Hello</body></html>".toBytes());
```

</details>

<details>
<summary>deleteUserGroupSectionPageContent</summary>

Delete the content of a page in a section of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserGroupSectionPageContent("user-id", "1-sg123", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>copyUserGroupSectionPageToSection</summary>

Copy a page in a section of a section group of the specified user to another section.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section that contains the page |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page to copy |
| `payload` | <code>CopyPageToSectionRequest</code> | Yes | Copy request describing the destination section |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserGroupSectionPageToSection("user-id", "1-sg123", "1-sec123", "1-pg123", {});
```

</details>

<details>
<summary>patchUserGroupSectionPageContent</summary>

Apply partial content updates to a page in a section of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `payload` | <code>PatchPageContentRequest</code> | Yes | Patch commands to apply to the page content |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->patchUserGroupSectionPageContent("user-id", "1-sg123", "1-sec123", "1-pg123", {});
```

</details>

<details>
<summary>previewUserGroupSectionPage</summary>

Get a text preview of a page in a section of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePagePreview|error`

**Sample code:**

```ballerina
onenote:OnenotePagePreview result = check onenoteClient->previewUserGroupSectionPage("user-id", "1-sg123", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>getUserGroupSectionPageParentNotebook</summary>

Get the notebook that contains a page in a section of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getUserGroupSectionPageParentNotebook("user-id", "1-sg123", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>getUserGroupSectionPageParentSection</summary>

Get the section that contains a page in a section of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getUserGroupSectionPageParentSection("user-id", "1-sg123", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>countUserGroupSectionPages</summary>

Count the pages in a section of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `string|error`

**Sample code:**

```ballerina
string count = check onenoteClient->countUserGroupSectionPages("user-id", "1-sg123", "1-sec123");
```

</details>

<details>
<summary>getUserGroupSectionParentNotebook</summary>

Get the notebook that contains a section in a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getUserGroupSectionParentNotebook("user-id", "1-sg123", "1-sec123");
```

</details>

<details>
<summary>getUserGroupSectionParentGroup</summary>

Get the section group that contains a section in a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getUserGroupSectionParentGroup("user-id", "1-sg123", "1-sec123");
```

</details>

<details>
<summary>countUserGroupSections</summary>

Count the sections of a section group of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of the section group |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `string|error`

**Sample code:**

```ballerina
string count = check onenoteClient->countUserGroupSections("user-id", "1-sg123");
```

</details>

<details>
<summary>countUserSectionGroups</summary>

Count the section groups of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `string|error`

**Sample code:**

```ballerina
string count = check onenoteClient->countUserSectionGroups("user-id");
```

</details>

<details>
<summary>listUserSections</summary>

List the OneNote sections of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteSectionCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenoteSectionCollectionResponse result = check onenoteClient->listUserSections("user-id", top = 10);
```

</details>

<details>
<summary>createUserSection</summary>

Create a section for the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `payload` | <code>OnenoteSection</code> | Yes | The section to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->createUserSection("user-id", {displayName: "Sprint Notes"});
```

</details>

<details>
<summary>getUserSection</summary>

Get a section of the specified user by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getUserSection("user-id", "1-sec123");
```

</details>

<details>
<summary>deleteUserSection</summary>

Delete a section of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `ifMatch` | <code>string</code> | No | ETag of the section, for conditional deletion |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserSection("user-id", "1-sec123");
```

</details>

<details>
<summary>updateUserSection</summary>

Update a section of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `payload` | <code>OnenoteSection</code> | Yes | Updated section properties |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->updateUserSection("user-id", "1-sec123", {displayName: "Renamed Section"});
```

</details>

<details>
<summary>copyUserSectionToNotebook</summary>

Copy a section of the specified user to a notebook.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section to copy |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Copy request describing the destination notebook |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserSectionToNotebook("user-id", "1-sec123", {});
```

</details>

<details>
<summary>copyUserSectionToSectionGroup</summary>

Copy a section of the specified user to a section group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section to copy |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Copy request describing the destination section group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserSectionToSectionGroup("user-id", "1-sec123", {});
```

</details>

<details>
<summary>listUserSectionPages</summary>

List the pages of a section of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `skip` | <code>int</code> | No | Skip the first n items |
| `top` | <code>int</code> | No | Return only the first n items |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `orderby` | <code>string[]</code> | No | Fields to sort by |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `count` | <code>boolean</code> | No | Include total item count |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePageCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenotePageCollectionResponse result = check onenoteClient->listUserSectionPages("user-id", "1-sec123", top = 5);
```

</details>

<details>
<summary>createUserSectionPage</summary>

Create a page in a section of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `payload` | <code>OnenotePage</code> | Yes | The page to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->createUserSectionPage("user-id", "1-sec123", {title: "Meeting notes"});
```

</details>

<details>
<summary>getUserSectionPage</summary>

Get a page in a section of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->getUserSectionPage("user-id", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>deleteUserSectionPage</summary>

Delete a page in a section of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `ifMatch` | <code>string</code> | No | ETag of the page, for conditional deletion |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserSectionPage("user-id", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>updateUserSectionPage</summary>

Update the properties of a page in a section of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `payload` | <code>OnenotePage</code> | Yes | Updated page properties |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->updateUserSectionPage("user-id", "1-sec123", "1-pg123", {title: "Revised notes"});
```

</details>

<details>
<summary>getUserSectionPageContent</summary>

Get the HTML content of a page in a section of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] content = check onenoteClient->getUserSectionPageContent("user-id", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>updateUserSectionPageContent</summary>

Replace the HTML content of a page in a section of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `payload` | <code>byte[]</code> | Yes | HTML content of the page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->updateUserSectionPageContent("user-id", "1-sec123", "1-pg123", "<html><body>Hello</body></html>".toBytes());
```

</details>

<details>
<summary>deleteUserSectionPageContent</summary>

Delete the content of a page in a section of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserSectionPageContent("user-id", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>copyUserSectionPageToSection</summary>

Copy a page in a section of the specified user to another section.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section that contains the page |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page to copy |
| `payload` | <code>CopyPageToSectionRequest</code> | Yes | Copy request describing the destination section |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserSectionPageToSection("user-id", "1-sec123", "1-pg123", {});
```

</details>

<details>
<summary>patchUserSectionPageContent</summary>

Apply partial content updates to a page in a section of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `payload` | <code>PatchPageContentRequest</code> | Yes | Patch commands to apply to the page content |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->patchUserSectionPageContent("user-id", "1-sec123", "1-pg123", {});
```

</details>

<details>
<summary>previewUserSectionPage</summary>

Get a text preview of a page in a section of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenotePagePreview|error`

**Sample code:**

```ballerina
onenote:OnenotePagePreview result = check onenoteClient->previewUserSectionPage("user-id", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>getUserSectionPageParentNotebook</summary>

Get the notebook that contains a page in a section of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getUserSectionPageParentNotebook("user-id", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>getUserSectionPageParentSection</summary>

Get the section that contains a page in a section of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of the page |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getUserSectionPageParentSection("user-id", "1-sec123", "1-pg123");
```

</details>

<details>
<summary>countUserSectionPages</summary>

Count the pages in a section of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `string|error`

**Sample code:**

```ballerina
string count = check onenoteClient->countUserSectionPages("user-id", "1-sec123");
```

</details>

<details>
<summary>getUserSectionParentNotebook</summary>

Get the notebook that contains a section of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getUserSectionParentNotebook("user-id", "1-sec123");
```

</details>

<details>
<summary>getUserSectionParentGroup</summary>

Get the section group that contains a section of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of the section |
| `expand` | <code>string[]</code> | No | Related entities to expand |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getUserSectionParentGroup("user-id", "1-sec123");
```

</details>

<details>
<summary>countUserSections</summary>

Count the OneNote sections of the specified user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of the user |
| `filter` | <code>string</code> | No | OData filter expression |
| `search` | <code>string</code> | No | Search phrase |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `string|error`

**Sample code:**

```ballerina
string count = check onenoteClient->countUserSections("user-id");
```

</details>
