---
connector: true
connector_name: "microsoft.onenote"
toc_max_heading_level: 4
title: "Actions"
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

<div>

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

</div>
</details>

<details>
<summary>deleteOnenote</summary>

<div>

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

</div>
</details>

<details>
<summary>updateOnenote</summary>

<div>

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

</div>
</details>

#### Notebooks

<details>
<summary>listNotebooks</summary>

<div>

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

</div>
</details>

<details>
<summary>createNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>getNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>updateNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>copyNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>countNotebooks</summary>

<div>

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

</div>
</details>

<details>
<summary>getNotebookFromWebUrl</summary>

<div>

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

</div>
</details>

<details>
<summary>getRecentNotebooks</summary>

<div>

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

</div>
</details>

#### Notebook section groups

<details>
<summary>listNotebookSectionGroups</summary>

<div>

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

</div>
</details>

<details>
<summary>createNotebookSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>getNotebookSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteNotebookSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>updateNotebookSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>countNotebookSectionGroups</summary>

<div>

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

</div>
</details>

<details>
<summary>getNbGroupParentNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>getNbGroupParentGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>listNbGroupSectionGroups</summary>

<div>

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

</div>
</details>

<details>
<summary>getNbGroupSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>countNbGroupSectionGroups</summary>

<div>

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

</div>
</details>

#### Notebook section group: sections

<details>
<summary>listNbGroupSections</summary>

<div>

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

</div>
</details>

<details>
<summary>createNbGroupSection</summary>

<div>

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

</div>
</details>

<details>
<summary>getNbGroupSection</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteNbGroupSection</summary>

<div>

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

</div>
</details>

<details>
<summary>updateNbGroupSection</summary>

<div>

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

</div>
</details>

<details>
<summary>countNbGroupSections</summary>

<div>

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

</div>
</details>

<details>
<summary>copyNbGroupSectionToNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>copyNbGroupSectionToSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>getNbGroupSectionParentNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>getNbGroupSectionParentGroup</summary>

<div>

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

</div>
</details>

#### Notebook section group: section pages

<details>
<summary>listNbGroupSectionPages</summary>

<div>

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

</div>
</details>

<details>
<summary>createNbGroupSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>getNbGroupSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteNbGroupSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>updateNbGroupSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>countNbGroupSectionPages</summary>

<div>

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

</div>
</details>

<details>
<summary>getNbGroupSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>updateNbGroupSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteNbGroupSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>copyNbGroupSectionPageToSection</summary>

<div>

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

</div>
</details>

<details>
<summary>patchNbGroupSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>previewNbGroupSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>getNbGroupSectionPageNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>getNbGroupSectionPageSection</summary>

<div>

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

</div>
</details>

#### Notebook sections

<details>
<summary>listNotebookSections</summary>

<div>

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

</div>
</details>

<details>
<summary>createNotebookSection</summary>

<div>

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

</div>
</details>

<details>
<summary>getNotebookSection</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteNotebookSection</summary>

<div>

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

</div>
</details>

<details>
<summary>updateNotebookSection</summary>

<div>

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

</div>
</details>

<details>
<summary>countNotebookSections</summary>

<div>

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

</div>
</details>

<details>
<summary>copyNbSectionToNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>copyNbSectionToSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>getNbSectionParentNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>getNbSectionParentGroup</summary>

<div>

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

</div>
</details>

#### Notebook section pages

<details>
<summary>listNbSectionPages</summary>

<div>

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

</div>
</details>

<details>
<summary>createNbSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>getNbSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteNbSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>updateNbSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>countNbSectionPages</summary>

<div>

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

</div>
</details>

<details>
<summary>getNbSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>updateNbSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteNbSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>copyNbSectionPageToSection</summary>

<div>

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

</div>
</details>

<details>
<summary>patchNbSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>previewNbSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>getNbSectionPageParentNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>getNbSectionPageParentSection</summary>

<div>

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

</div>
</details>

#### Operations

<details>
<summary>listOperations</summary>

<div>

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

</div>
</details>

<details>
<summary>createOperation</summary>

<div>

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

</div>
</details>

<details>
<summary>getOperation</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteOperation</summary>

<div>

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

</div>
</details>

<details>
<summary>updateOperation</summary>

<div>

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

</div>
</details>

<details>
<summary>countOperations</summary>

<div>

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

</div>
</details>

#### Pages

<details>
<summary>listPages</summary>

<div>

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

</div>
</details>

<details>
<summary>createPage</summary>

<div>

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

</div>
</details>

<details>
<summary>getPage</summary>

<div>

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

</div>
</details>

<details>
<summary>deletePage</summary>

<div>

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

</div>
</details>

<details>
<summary>updatePage</summary>

<div>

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

</div>
</details>

<details>
<summary>countPages</summary>

<div>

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

</div>
</details>

<details>
<summary>getPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>updatePageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>deletePageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>copyPageToSection</summary>

<div>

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

</div>
</details>

<details>
<summary>patchPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>previewPage</summary>

<div>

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

</div>
</details>

<details>
<summary>getPageParentNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>getPageParentSection</summary>

<div>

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

</div>
</details>

#### Resources

<details>
<summary>listResources</summary>

<div>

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

</div>
</details>

<details>
<summary>createResource</summary>

<div>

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

</div>
</details>

<details>
<summary>getResource</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteResource</summary>

<div>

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

</div>
</details>

<details>
<summary>updateResource</summary>

<div>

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

</div>
</details>

<details>
<summary>countResources</summary>

<div>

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

</div>
</details>

<details>
<summary>getResourceContent</summary>

<div>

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

</div>
</details>

<details>
<summary>updateResourceContent</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteResourceContent</summary>

<div>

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

</div>
</details>

#### Section groups

<details>
<summary>listSectionGroups</summary>

<div>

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

</div>
</details>

<details>
<summary>createSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>getSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>updateSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>countSectionGroups</summary>

<div>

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

</div>
</details>

<details>
<summary>getGroupParentNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>getGroupParentGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>listGroupSectionGroups</summary>

<div>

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

</div>
</details>

<details>
<summary>getGroupSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>countGroupSectionGroups</summary>

<div>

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

</div>
</details>

#### Section group: sections

<details>
<summary>listGroupSections</summary>

<div>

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

</div>
</details>

<details>
<summary>createGroupSection</summary>

<div>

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

</div>
</details>

<details>
<summary>getGroupSection</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteGroupSection</summary>

<div>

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

</div>
</details>

<details>
<summary>updateGroupSection</summary>

<div>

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

</div>
</details>

<details>
<summary>countGroupSections</summary>

<div>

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

</div>
</details>

<details>
<summary>copyGroupSectionToNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>copyGroupSectionToSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>getGroupSectionParentNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>getGroupSectionParentGroup</summary>

<div>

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

</div>
</details>

#### Section group: section pages

<details>
<summary>listGroupSectionPages</summary>

<div>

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

</div>
</details>

<details>
<summary>createGroupSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>getGroupSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteGroupSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>updateGroupSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>countGroupSectionPages</summary>

<div>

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

</div>
</details>

<details>
<summary>getGroupSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>updateGroupSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteGroupSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>copyGroupSectionPageToSection</summary>

<div>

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

</div>
</details>

<details>
<summary>patchGroupSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>previewGroupSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>getGroupSectionPageParentNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>getGroupSectionPageParentSection</summary>

<div>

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

</div>
</details>

<details>
<summary>listSections</summary>

<div>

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

</div>
</details>

<details>
<summary>createSection</summary>

<div>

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

</div>
</details>

<details>
<summary>getSection</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteSection</summary>

<div>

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

</div>
</details>

<details>
<summary>updateSection</summary>

<div>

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

</div>
</details>

<details>
<summary>copySectionToNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>copySectionToSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>listSectionPages</summary>

<div>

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

</div>
</details>

<details>
<summary>createSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>getSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>updateSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>getSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>updateSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>copySectionPageToSection</summary>

<div>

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

</div>
</details>

<details>
<summary>patchSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>previewSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>getSectionPageParentNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>getSectionPageParentSection</summary>

<div>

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

</div>
</details>

<details>
<summary>countSectionPages</summary>

<div>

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

</div>
</details>

<details>
<summary>getSectionParentNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>getSectionParentGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>countSections</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserOnenote</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteUserOnenote</summary>

<div>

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

</div>
</details>

<details>
<summary>updateUserOnenote</summary>

<div>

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

</div>
</details>

<details>
<summary>listUserNotebooks</summary>

<div>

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

</div>
</details>

<details>
<summary>createUserNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteUserNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>updateUserNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>copyUserNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>listUserNotebookSectionGroups</summary>

<div>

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

</div>
</details>

<details>
<summary>createUserNotebookSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserNotebookSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteUserNotebookSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>updateUserNotebookSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserNbGroupParentNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserNbGroupParentGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>listUserNbGroupSectionGroups</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserNbGroupSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>countUserNbGroupSectionGroups</summary>

<div>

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

</div>
</details>

<details>
<summary>listUserNbGroupSections</summary>

<div>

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

</div>
</details>

<details>
<summary>createUserNbGroupSection</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserNbGroupSection</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteUserNbGroupSection</summary>

<div>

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

</div>
</details>

<details>
<summary>updateUserNbGroupSection</summary>

<div>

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

</div>
</details>

<details>
<summary>copyUserNbGroupSectionToNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>copyUserNbGroupSectionToSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>listUserNbGroupSectionPages</summary>

<div>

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

</div>
</details>

<details>
<summary>createUserNbGroupSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserNbGroupSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteUserNbGroupSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>updateUserNbGroupSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserNbGroupSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>updateUserNbGroupSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteUserNbGroupSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>copyUserNbGroupSectionPageToSection</summary>

<div>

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

</div>
</details>

<details>
<summary>patchUserNbGroupSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>previewUserNbGroupSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserNbGroupSectionPageNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserNbGroupSectionPageSection</summary>

<div>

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

</div>
</details>

<details>
<summary>countUserNbGroupSectionPages</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserNbGroupSectionParentNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserNbGroupSectionParentGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>countUserNbGroupSections</summary>

<div>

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

</div>
</details>

<details>
<summary>countUserNotebookSectionGroups</summary>

<div>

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

</div>
</details>

<details>
<summary>listUserNotebookSections</summary>

<div>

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

</div>
</details>

<details>
<summary>createUserNotebookSection</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserNotebookSection</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteUserNotebookSection</summary>

<div>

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

</div>
</details>

<details>
<summary>updateUserNotebookSection</summary>

<div>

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

</div>
</details>

<details>
<summary>copyUserNbSectionToNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>copyUserNbSectionToSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>listUserNbSectionPages</summary>

<div>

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

</div>
</details>

<details>
<summary>createUserNbSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserNbSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteUserNbSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>updateUserNbSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserNbSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>updateUserNbSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteUserNbSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>copyUserNbSectionPageToSection</summary>

<div>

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

</div>
</details>

<details>
<summary>patchUserNbSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>previewUserNbSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserNbSectionPageParentNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserNbSectionPageParentSection</summary>

<div>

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

</div>
</details>

<details>
<summary>countUserNbSectionPages</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserNbSectionParentNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserNbSectionParentGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>countUserNotebookSections</summary>

<div>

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

</div>
</details>

<details>
<summary>countUserNotebooks</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserNotebookFromWebUrl</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserRecentNotebooks</summary>

<div>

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

</div>
</details>

<details>
<summary>listUserOperations</summary>

<div>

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

</div>
</details>

<details>
<summary>createUserOperation</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserOperation</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteUserOperation</summary>

<div>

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

</div>
</details>

<details>
<summary>updateUserOperation</summary>

<div>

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

</div>
</details>

<details>
<summary>countUserOperations</summary>

<div>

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

</div>
</details>

<details>
<summary>listUserPages</summary>

<div>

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

</div>
</details>

<details>
<summary>createUserPage</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserPage</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteUserPage</summary>

<div>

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

</div>
</details>

<details>
<summary>updateUserPage</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>updateUserPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteUserPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>copyUserPageToSection</summary>

<div>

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

</div>
</details>

<details>
<summary>patchUserPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>previewUserPage</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserPageParentNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserPageParentSection</summary>

<div>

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

</div>
</details>

<details>
<summary>countUserPages</summary>

<div>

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

</div>
</details>

<details>
<summary>listUserResources</summary>

<div>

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

</div>
</details>

<details>
<summary>createUserResource</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserResource</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteUserResource</summary>

<div>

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

</div>
</details>

<details>
<summary>updateUserResource</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserResourceContent</summary>

<div>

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

</div>
</details>

<details>
<summary>updateUserResourceContent</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteUserResourceContent</summary>

<div>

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

</div>
</details>

<details>
<summary>countUserResources</summary>

<div>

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

</div>
</details>

<details>
<summary>listUserSectionGroups</summary>

<div>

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

</div>
</details>

<details>
<summary>createUserSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteUserSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>updateUserSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserGroupParentNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserGroupParentGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>listUserGroupSectionGroups</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserGroupSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>countUserGroupSectionGroups</summary>

<div>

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

</div>
</details>

<details>
<summary>listUserGroupSections</summary>

<div>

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

</div>
</details>

<details>
<summary>createUserGroupSection</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserGroupSection</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteUserGroupSection</summary>

<div>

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

</div>
</details>

<details>
<summary>updateUserGroupSection</summary>

<div>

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

</div>
</details>

<details>
<summary>copyUserGroupSectionToNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>copyUserGroupSectionToSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>listUserGroupSectionPages</summary>

<div>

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

</div>
</details>

<details>
<summary>createUserGroupSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserGroupSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteUserGroupSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>updateUserGroupSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserGroupSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>updateUserGroupSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteUserGroupSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>copyUserGroupSectionPageToSection</summary>

<div>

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

</div>
</details>

<details>
<summary>patchUserGroupSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>previewUserGroupSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserGroupSectionPageParentNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserGroupSectionPageParentSection</summary>

<div>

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

</div>
</details>

<details>
<summary>countUserGroupSectionPages</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserGroupSectionParentNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserGroupSectionParentGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>countUserGroupSections</summary>

<div>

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

</div>
</details>

<details>
<summary>countUserSectionGroups</summary>

<div>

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

</div>
</details>

<details>
<summary>listUserSections</summary>

<div>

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

</div>
</details>

<details>
<summary>createUserSection</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserSection</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteUserSection</summary>

<div>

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

</div>
</details>

<details>
<summary>updateUserSection</summary>

<div>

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

</div>
</details>

<details>
<summary>copyUserSectionToNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>copyUserSectionToSectionGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>listUserSectionPages</summary>

<div>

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

</div>
</details>

<details>
<summary>createUserSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteUserSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>updateUserSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>updateUserSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>deleteUserSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>copyUserSectionPageToSection</summary>

<div>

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

</div>
</details>

<details>
<summary>patchUserSectionPageContent</summary>

<div>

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

</div>
</details>

<details>
<summary>previewUserSectionPage</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserSectionPageParentNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserSectionPageParentSection</summary>

<div>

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

</div>
</details>

<details>
<summary>countUserSectionPages</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserSectionParentNotebook</summary>

<div>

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

</div>
</details>

<details>
<summary>getUserSectionParentGroup</summary>

<div>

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

</div>
</details>

<details>
<summary>countUserSections</summary>

<div>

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

</div>
</details>
