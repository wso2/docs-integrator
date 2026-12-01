---
connector: true
connector_name: "microsoft.onenote"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Microsoft OneNote connector exposes the following clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Manage OneNote notebooks, section groups, sections and pages through the Microsoft Graph API, read and update page content, and copy notebooks, sections and pages. |

---

## Client

The `Client` connects to the Microsoft Graph OneNote API (`https://graph.microsoft.com/v1.0`). It exposes 318 operations. Operations are grouped by resource, and every operation acts on behalf of the signed-in user through a refresh token.

### Configuration

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:BearerTokenConfig&#124;OAuth2RefreshTokenGrantConfig</code> | Required | Configurations related to client authentication |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | The maximum time to wait (in seconds) for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting `forwarded`/`x-forwarded` header |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Configurations associated with Redirection |
| `poolConfig` | <code>http:PoolConfiguration</code> | Optional | Configurations associated with request pooling |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching related configurations |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Specifies the way of handling compression (`accept-encoding`) header |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | Optional | Configurations associated with the behaviour of the Circuit Breaker |
| `retryConfig` | <code>http:RetryConfig</code> | Optional | Configurations associated with retrying |
| `cookieConfig` | <code>http:CookieConfig</code> | Optional | Configurations associated with cookies |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | <code>&#123;&#125;</code> | Configurations associated with inbound response size limits |
| `secureSocket` | <code>http:ClientSecureSocket</code> | Optional | SSL/TLS-related options |
| `proxy` | <code>http:ProxyConfig</code> | Optional | Proxy server related options |
| `socketConfig` | <code>http:ClientSocketConfig</code> | <code>&#123;&#125;</code> | Provides settings related to client socket configuration |
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality which provided by the constraint package. Enabled by default |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding on the client side. When enabled, `nil` values are treated as optional, and absent fields are handled as `nilable` types. Enabled by default. |

### Initializing the client

```ballerina
import ballerinax/microsoft.onenote;

configurable string clientId = ?;
configurable string clientSecret = ?;
configurable string refreshToken = ?;
configurable string refreshUrl = ?;

final onenote:Client onenoteClient = check new ({
    auth: {clientId, clientSecret, refreshToken, refreshUrl}
});
```

### Operations

#### Me (OneNote root)

<details>
<summary>getOnenote</summary>

<div>

Get onenote from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `Onenote|error`

**Sample code:**

```ballerina
onenote:Onenote result = check onenoteClient->getOnenote();
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "operations": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "createdDateTime": "2026-01-15T00:00:00"
    }
  ],
  "pages": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ],
  "notebooks": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ],
  "sectionGroups": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteOnenote</summary>

<div>

Delete me onenote.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>DeleteOnenoteHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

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

Update me onenote.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Onenote</code> | Yes | Properties to update on the OneNote root resource of the user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Onenote|error`

**Sample code:**

```ballerina
onenote:Onenote result = check onenoteClient->updateOnenote({
    atOdataType: "string"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "operations": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "createdDateTime": "2026-01-15T00:00:00"
    }
  ],
  "pages": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ],
  "notebooks": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ],
  "sectionGroups": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

#### Me notebooks

<details>
<summary>listNotebooks</summary>

<div>

List notebooks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `NotebookCollectionResponse|error`

**Sample code:**

```ballerina
onenote:NotebookCollectionResponse result = check onenoteClient->listNotebooks();
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createNotebook</summary>

<div>

Create notebook.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Notebook</code> | Yes | The OneNote notebook to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->createNotebook({
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getNotebook</summary>

<div>

Get notebook.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>deleteNotebook</summary>

<div>

Delete me onenote notebooks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `headers` | <code>DeleteNotebookHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateNotebook</summary>

<div>

Update me onenote notebooks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `payload` | <code>Notebook</code> | Yes | Properties to update on the OneNote notebook. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->updateNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>copyNotebook</summary>

<div>

Invoke action copyNotebook.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `payload` | <code>CopyNotebookRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    notebookFolder: "string",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>listNotebookSectionGroups</summary>

<div>

List sectionGroups.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroupCollectionResponse|error`

**Sample code:**

```ballerina
onenote:SectionGroupCollectionResponse result = check onenoteClient->listNotebookSectionGroups("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createNotebookSectionGroup</summary>

<div>

Create sectionGroup.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `payload` | <code>SectionGroup</code> | Yes | The OneNote section group to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->createNotebookSectionGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getNotebookSectionGroup</summary>

<div>

Get sectionGroups from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getNotebookSectionGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>deleteNotebookSectionGroup</summary>

<div>

Delete me onenote notebooks section groups.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>DeleteNotebookSectionGroupHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteNotebookSectionGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateNotebookSectionGroup</summary>

<div>

Update me onenote notebooks section groups.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `payload` | <code>SectionGroup</code> | Yes | Properties to update on the OneNote section group. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->updateNotebookSectionGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getNbGroupParentNotebook</summary>

<div>

Get parentNotebook from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getNbGroupParentNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getNbGroupParentGroup</summary>

<div>

Get parentSectionGroup from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getNbGroupParentGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>listNbGroupSectionGroups</summary>

<div>

Get sectionGroups from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroupCollectionResponse|error`

**Sample code:**

```ballerina
onenote:SectionGroupCollectionResponse result = check onenoteClient->listNbGroupSectionGroups("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getNbGroupSectionGroup</summary>

<div>

Get sectionGroups from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `sectionGroupId1` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getNbGroupSectionGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>countNbGroupSectionGroups</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countNbGroupSectionGroups("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

<details>
<summary>listNbGroupSections</summary>

<div>

Get sections from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteSectionCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenoteSectionCollectionResponse result = check onenoteClient->listNbGroupSections("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createNbGroupSection</summary>

<div>

Create onenote notebooks section groups sections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `payload` | <code>OnenoteSection</code> | Yes | The OneNote section to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->createNbGroupSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getNbGroupSection</summary>

<div>

Get sections from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getNbGroupSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>deleteNbGroupSection</summary>

<div>

Delete onenote notebooks section groups sections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>DeleteNbGroupSectionHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteNbGroupSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateNbGroupSection</summary>

<div>

Update onenote notebooks section groups sections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>OnenoteSection</code> | Yes | Properties to update on the OneNote section. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->updateNbGroupSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>copyNbGroupSectionToNotebook</summary>

<div>

Invoke action copyToNotebook.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyNbGroupSectionToNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    renameAs: "string"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>copyNbGroupSectionToSectionGroup</summary>

<div>

Invoke action copyToSectionGroup.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyNbGroupSectionToSectionGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    renameAs: "string"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>listNbGroupSectionPages</summary>

<div>

Get pages from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenotePageCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenotePageCollectionResponse result = check onenoteClient->listNbGroupSectionPages("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createNbGroupSectionPage</summary>

<div>

Create notebooks section groups sections pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>OnenotePage</code> | Yes | The OneNote page to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->createNbGroupSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    parentSection: {
        atOdataType: "string",
        displayName: "Sample name"
    },
    parentNotebook: {
        atOdataType: "string",
        displayName: "Sample name",
        userRole: "None"
    },
    userTags: ["string"]
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>getNbGroupSectionPage</summary>

<div>

Get pages from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->getNbGroupSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>deleteNbGroupSectionPage</summary>

<div>

Delete notebooks section groups sections pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>DeleteNbGroupSectionPageHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteNbGroupSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateNbGroupSectionPage</summary>

<div>

Update notebooks section groups sections pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>OnenotePage</code> | Yes | Properties to update on the OneNote page. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->updateNbGroupSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    parentSection: {
        atOdataType: "string",
        displayName: "Sample name"
    },
    parentNotebook: {
        atOdataType: "string",
        displayName: "Sample name",
        userRole: "None"
    },
    userTags: ["string"]
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>getNbGroupSectionPageContent</summary>

<div>

Get section groups sections pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] result = check onenoteClient->getNbGroupSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `byte[]`.

</div>
</details>

<details>
<summary>updateNbGroupSectionPageContent</summary>

<div>

Replace section groups sections pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>byte[]</code> | Yes | New media content. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
byte[] fileContent = check io:fileReadBytes("invoice.pdf");
onenote:OnenotePage result = check onenoteClient->updateNbGroupSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", fileContent);
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>deleteNbGroupSectionPageContent</summary>

<div>

Delete section groups sections pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>DeleteNbGroupSectionPageContentHeaders</code> | No | Request headers. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteNbGroupSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>copyNbGroupSectionPageToSection</summary>

<div>

Invoke action copyToSection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>CopyPageToSectionRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyNbGroupSectionPageToSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    id: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>patchNbGroupSectionPageContent</summary>

<div>

Invoke action onenotePatchContent.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>PatchPageContentRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->patchNbGroupSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    commands: [{
        atOdataType: "string",
        action: "Replace",
        position: "After"
    }]
});
```

</div>
</details>

<details>
<summary>previewNbGroupSectionPage</summary>

<div>

Invoke function preview.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePagePreview|error`

**Sample code:**

```ballerina
onenote:OnenotePagePreview result = check onenoteClient->previewNbGroupSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "links": {
    "@odata.type": "string"
  },
  "previewText": "string"
}
```

</div>
</details>

<details>
<summary>getNbGroupSectionPageNotebook</summary>

<div>

Get parentNotebook from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getNbGroupSectionPageNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getNbGroupSectionPageSection</summary>

<div>

Get parentSection from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getNbGroupSectionPageSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>countNbGroupSectionPages</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countNbGroupSectionPages("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

<details>
<summary>getNbGroupSectionParentNotebook</summary>

<div>

Get parentNotebook from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getNbGroupSectionParentNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getNbGroupSectionParentGroup</summary>

<div>

Get parentSectionGroup from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getNbGroupSectionParentGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>countNbGroupSections</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countNbGroupSections("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

<details>
<summary>countNotebookSectionGroups</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countNotebookSectionGroups("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

<details>
<summary>listNotebookSections</summary>

<div>

List sections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteSectionCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenoteSectionCollectionResponse result = check onenoteClient->listNotebookSections("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createNotebookSection</summary>

<div>

Create section.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `payload` | <code>OnenoteSection</code> | Yes | The OneNote section to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->createNotebookSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getNotebookSection</summary>

<div>

Get sections from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getNotebookSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>deleteNotebookSection</summary>

<div>

Delete me onenote notebooks sections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>DeleteNotebookSectionHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteNotebookSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateNotebookSection</summary>

<div>

Update me onenote notebooks sections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>OnenoteSection</code> | Yes | Properties to update on the OneNote section. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->updateNotebookSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>copyNbSectionToNotebook</summary>

<div>

Invoke action copyToNotebook.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyNbSectionToNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    renameAs: "string"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>copyNbSectionToSectionGroup</summary>

<div>

Invoke action copyToSectionGroup.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyNbSectionToSectionGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    renameAs: "string"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>listNbSectionPages</summary>

<div>

Get pages from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenotePageCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenotePageCollectionResponse result = check onenoteClient->listNbSectionPages("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createNbSectionPage</summary>

<div>

Create onenote notebooks sections pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>OnenotePage</code> | Yes | The OneNote page to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->createNbSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    parentSection: {
        atOdataType: "string",
        displayName: "Sample name"
    },
    parentNotebook: {
        atOdataType: "string",
        displayName: "Sample name",
        userRole: "None"
    },
    userTags: ["string"]
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>getNbSectionPage</summary>

<div>

Get pages from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->getNbSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>deleteNbSectionPage</summary>

<div>

Delete onenote notebooks sections pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>DeleteNbSectionPageHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteNbSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateNbSectionPage</summary>

<div>

Update onenote notebooks sections pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>OnenotePage</code> | Yes | Properties to update on the OneNote page. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->updateNbSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    parentSection: {
        atOdataType: "string",
        displayName: "Sample name"
    },
    parentNotebook: {
        atOdataType: "string",
        displayName: "Sample name",
        userRole: "None"
    },
    userTags: ["string"]
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>getNbSectionPageContent</summary>

<div>

Get notebooks sections pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] result = check onenoteClient->getNbSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `byte[]`.

</div>
</details>

<details>
<summary>updateNbSectionPageContent</summary>

<div>

Replace notebooks sections pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>byte[]</code> | Yes | New media content. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
byte[] fileContent = check io:fileReadBytes("invoice.pdf");
onenote:OnenotePage result = check onenoteClient->updateNbSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", fileContent);
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>deleteNbSectionPageContent</summary>

<div>

Delete notebooks sections pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>DeleteNbSectionPageContentHeaders</code> | No | Request headers. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteNbSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>copyNbSectionPageToSection</summary>

<div>

Invoke action copyToSection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>CopyPageToSectionRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyNbSectionPageToSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    id: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>patchNbSectionPageContent</summary>

<div>

Invoke action onenotePatchContent.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>PatchPageContentRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->patchNbSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    commands: [{
        atOdataType: "string",
        action: "Replace",
        position: "After"
    }]
});
```

</div>
</details>

<details>
<summary>previewNbSectionPage</summary>

<div>

Invoke function preview.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePagePreview|error`

**Sample code:**

```ballerina
onenote:OnenotePagePreview result = check onenoteClient->previewNbSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "links": {
    "@odata.type": "string"
  },
  "previewText": "string"
}
```

</div>
</details>

<details>
<summary>getNbSectionPageParentNotebook</summary>

<div>

Get parentNotebook from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getNbSectionPageParentNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getNbSectionPageParentSection</summary>

<div>

Get parentSection from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getNbSectionPageParentSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>countNbSectionPages</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countNbSectionPages("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

<details>
<summary>getNbSectionParentNotebook</summary>

<div>

Get parentNotebook from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getNbSectionParentNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getNbSectionParentGroup</summary>

<div>

Get parentSectionGroup from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getNbSectionParentGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>countNotebookSections</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countNotebookSections("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

<details>
<summary>countNotebooks</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countNotebooks();
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

<details>
<summary>getNotebookFromWebUrl</summary>

<div>

Invoke action getNotebookFromWebUrl.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>GetNotebookFromWebUrlRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CopyNotebookModel|error`

**Sample code:**

```ballerina
onenote:CopyNotebookModel result = check onenoteClient->getNotebookFromWebUrl({
    webUrl: "https://example.com/resource"
});
```

**Sample response:**

```json
{
  "lastModifiedTime": "string",
  "@odata.type": "string",
  "lastModifiedBy": "string",
  "createdByIdentity": {
    "@odata.type": "string"
  },
  "lastModifiedByIdentity": {
    "@odata.type": "string"
  },
  "sectionsUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>getRecentNotebooks</summary>

<div>

Invoke function getRecentNotebooks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `includePersonalNotebooks` | <code>boolean</code> | Yes | Usage: includePersonalNotebooks=&#123;includePersonalNotebooks&#125;. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `count` | <code>boolean</code> | No | Include count of items. |

**Returns:** `RecentNotebookCollectionResponse|error`

**Sample code:**

```ballerina
onenote:RecentNotebookCollectionResponse result = check onenoteClient->getRecentNotebooks(false);
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "lastAccessedTime": "string",
      "displayName": "Sample name",
      "@odata.type": "string"
    }
  ]
}
```

</div>
</details>

#### Me operations

<details>
<summary>listOperations</summary>

<div>

Get onenoteOperation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteOperationCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenoteOperationCollectionResponse result = check onenoteClient->listOperations();
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "createdDateTime": "2026-01-15T00:00:00"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createOperation</summary>

<div>

Create me onenote operations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>OnenoteOperation</code> | Yes | The status of the long-running OneNote operation to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->createOperation({
    atOdataType: "string",
    createdDateTime: "2026-01-15T00:00:00",
    lastActionDateTime: "2026-01-15T00:00:00",
    status: "NotStarted"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>getOperation</summary>

<div>

Get onenoteOperation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteOperationId` | <code>string</code> | Yes | The unique identifier of onenoteOperation. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->getOperation("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>deleteOperation</summary>

<div>

Delete me onenote operations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteOperationId` | <code>string</code> | Yes | The unique identifier of onenoteOperation. |
| `headers` | <code>DeleteOperationHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteOperation("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateOperation</summary>

<div>

Update me onenote operations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteOperationId` | <code>string</code> | Yes | The unique identifier of onenoteOperation. |
| `payload` | <code>OnenoteOperation</code> | Yes | Properties to update on the status of the long-running OneNote operation. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->updateOperation("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdDateTime: "2026-01-15T00:00:00",
    lastActionDateTime: "2026-01-15T00:00:00",
    status: "NotStarted"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>countOperations</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countOperations();
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

#### Me pages

<details>
<summary>listPages</summary>

<div>

List onenotePages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenotePageCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenotePageCollectionResponse result = check onenoteClient->listPages();
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createPage</summary>

<div>

Create onenotePage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>OnenotePage</code> | Yes | The OneNote page to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->createPage({
    atOdataType: "string",
    parentSection: {
        atOdataType: "string",
        displayName: "Sample name"
    },
    parentNotebook: {
        atOdataType: "string",
        displayName: "Sample name",
        userRole: "None"
    },
    userTags: ["string"]
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>getPage</summary>

<div>

Get page.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->getPage("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>deletePage</summary>

<div>

Delete page.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>DeletePageHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deletePage("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updatePage</summary>

<div>

Update me onenote pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>OnenotePage</code> | Yes | Properties to update on the OneNote page. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->updatePage("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    parentSection: {
        atOdataType: "string",
        displayName: "Sample name"
    },
    parentNotebook: {
        atOdataType: "string",
        displayName: "Sample name",
        userRole: "None"
    },
    userTags: ["string"]
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>getPageContent</summary>

<div>

Get me onenote pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] result = check onenoteClient->getPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `byte[]`.

</div>
</details>

<details>
<summary>updatePageContent</summary>

<div>

Update page.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>byte[]</code> | Yes | New media content. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
byte[] fileContent = check io:fileReadBytes("invoice.pdf");
onenote:OnenotePage result = check onenoteClient->updatePageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", fileContent);
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>deletePageContent</summary>

<div>

Delete me onenote pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>DeletePageContentHeaders</code> | No | Request headers. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deletePageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>copyPageToSection</summary>

<div>

Invoke action copyToSection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>CopyPageToSectionRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyPageToSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    id: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>patchPageContent</summary>

<div>

Invoke action onenotePatchContent.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>PatchPageContentRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->patchPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    commands: [{
        atOdataType: "string",
        action: "Replace",
        position: "After"
    }]
});
```

</div>
</details>

<details>
<summary>previewPage</summary>

<div>

Invoke function preview.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePagePreview|error`

**Sample code:**

```ballerina
onenote:OnenotePagePreview result = check onenoteClient->previewPage("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "links": {
    "@odata.type": "string"
  },
  "previewText": "string"
}
```

</div>
</details>

<details>
<summary>getPageParentNotebook</summary>

<div>

Get parentNotebook from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getPageParentNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getPageParentSection</summary>

<div>

Get parentSection from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getPageParentSection("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>countPages</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countPages();
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

#### Me resources

<details>
<summary>listResources</summary>

<div>

Get resources from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteResourceCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenoteResourceCollectionResponse result = check onenoteClient->listResources();
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createResource</summary>

<div>

Create me onenote resources.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>OnenoteResource</code> | Yes | The OneNote resource to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteResource|error`

**Sample code:**

```ballerina
onenote:OnenoteResource result = check onenoteClient->createResource({
    atOdataType: "string",
    contentUrl: "https://example.com/resource",
    content: "string"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "contentUrl": "https://example.com/resource",
  "content": "string"
}
```

</div>
</details>

<details>
<summary>getResource</summary>

<div>

Get resources from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteResourceId` | <code>string</code> | Yes | The unique identifier of onenoteResource. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteResource|error`

**Sample code:**

```ballerina
onenote:OnenoteResource result = check onenoteClient->getResource("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "contentUrl": "https://example.com/resource",
  "content": "string"
}
```

</div>
</details>

<details>
<summary>deleteResource</summary>

<div>

Delete me onenote resources.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteResourceId` | <code>string</code> | Yes | The unique identifier of onenoteResource. |
| `headers` | <code>DeleteResourceHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteResource("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateResource</summary>

<div>

Update me onenote resources.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteResourceId` | <code>string</code> | Yes | The unique identifier of onenoteResource. |
| `payload` | <code>OnenoteResource</code> | Yes | Properties to update on the OneNote resource. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteResource|error`

**Sample code:**

```ballerina
onenote:OnenoteResource result = check onenoteClient->updateResource("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    contentUrl: "https://example.com/resource",
    content: "string"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "contentUrl": "https://example.com/resource",
  "content": "string"
}
```

</div>
</details>

<details>
<summary>getResourceContent</summary>

<div>

Get resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteResourceId` | <code>string</code> | Yes | The unique identifier of onenoteResource. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] result = check onenoteClient->getResourceContent("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `byte[]`.

</div>
</details>

<details>
<summary>updateResourceContent</summary>

<div>

Replace me onenote resources content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteResourceId` | <code>string</code> | Yes | The unique identifier of onenoteResource. |
| `payload` | <code>byte[]</code> | Yes | New media content. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteResource|error`

**Sample code:**

```ballerina
byte[] fileContent = check io:fileReadBytes("invoice.pdf");
onenote:OnenoteResource result = check onenoteClient->updateResourceContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", fileContent);
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "contentUrl": "https://example.com/resource",
  "content": "string"
}
```

</div>
</details>

<details>
<summary>deleteResourceContent</summary>

<div>

Delete me onenote resources content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteResourceId` | <code>string</code> | Yes | The unique identifier of onenoteResource. |
| `headers` | <code>DeleteResourceContentHeaders</code> | No | Request headers. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteResourceContent("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>countResources</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countResources();
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

#### Me section groups

<details>
<summary>listSectionGroups</summary>

<div>

List sectionGroups.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroupCollectionResponse|error`

**Sample code:**

```ballerina
onenote:SectionGroupCollectionResponse result = check onenoteClient->listSectionGroups();
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createSectionGroup</summary>

<div>

Create me onenote section groups.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SectionGroup</code> | Yes | The OneNote section group to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->createSectionGroup({
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getSectionGroup</summary>

<div>

Get sectionGroup.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getSectionGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>deleteSectionGroup</summary>

<div>

Delete me onenote section groups.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>DeleteSectionGroupHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteSectionGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateSectionGroup</summary>

<div>

Update me onenote section groups.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `payload` | <code>SectionGroup</code> | Yes | Properties to update on the OneNote section group. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->updateSectionGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getGroupParentNotebook</summary>

<div>

Get parentNotebook from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getGroupParentNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getGroupParentGroup</summary>

<div>

Get parentSectionGroup from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getGroupParentGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>listGroupSectionGroups</summary>

<div>

List sectionGroups.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroupCollectionResponse|error`

**Sample code:**

```ballerina
onenote:SectionGroupCollectionResponse result = check onenoteClient->listGroupSectionGroups("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getGroupSectionGroup</summary>

<div>

Get sectionGroups from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `sectionGroupId1` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getGroupSectionGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>countGroupSectionGroups</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countGroupSectionGroups("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

<details>
<summary>listGroupSections</summary>

<div>

List sections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteSectionCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenoteSectionCollectionResponse result = check onenoteClient->listGroupSections("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createGroupSection</summary>

<div>

Create section.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `payload` | <code>OnenoteSection</code> | Yes | The OneNote section to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->createGroupSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getGroupSection</summary>

<div>

Get sections from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getGroupSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>deleteGroupSection</summary>

<div>

Delete me onenote section groups sections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>DeleteGroupSectionHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteGroupSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateGroupSection</summary>

<div>

Update me onenote section groups sections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>OnenoteSection</code> | Yes | Properties to update on the OneNote section. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->updateGroupSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>copyGroupSectionToNotebook</summary>

<div>

Invoke action copyToNotebook.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyGroupSectionToNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    renameAs: "string"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>copyGroupSectionToSectionGroup</summary>

<div>

Invoke action copyToSectionGroup.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyGroupSectionToSectionGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    renameAs: "string"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>listGroupSectionPages</summary>

<div>

Get pages from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenotePageCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenotePageCollectionResponse result = check onenoteClient->listGroupSectionPages("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createGroupSectionPage</summary>

<div>

Create onenote section groups sections pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>OnenotePage</code> | Yes | The OneNote page to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->createGroupSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    parentSection: {
        atOdataType: "string",
        displayName: "Sample name"
    },
    parentNotebook: {
        atOdataType: "string",
        displayName: "Sample name",
        userRole: "None"
    },
    userTags: ["string"]
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>getGroupSectionPage</summary>

<div>

Get pages from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->getGroupSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>deleteGroupSectionPage</summary>

<div>

Delete onenote section groups sections pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>DeleteGroupSectionPageHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteGroupSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateGroupSectionPage</summary>

<div>

Update onenote section groups sections pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>OnenotePage</code> | Yes | Properties to update on the OneNote page. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->updateGroupSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    parentSection: {
        atOdataType: "string",
        displayName: "Sample name"
    },
    parentNotebook: {
        atOdataType: "string",
        displayName: "Sample name",
        userRole: "None"
    },
    userTags: ["string"]
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>getGroupSectionPageContent</summary>

<div>

Get section groups sections pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] result = check onenoteClient->getGroupSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `byte[]`.

</div>
</details>

<details>
<summary>updateGroupSectionPageContent</summary>

<div>

Replace section groups sections pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>byte[]</code> | Yes | New media content. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
byte[] fileContent = check io:fileReadBytes("invoice.pdf");
onenote:OnenotePage result = check onenoteClient->updateGroupSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", fileContent);
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>deleteGroupSectionPageContent</summary>

<div>

Delete section groups sections pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>DeleteGroupSectionPageContentHeaders</code> | No | Request headers. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteGroupSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>copyGroupSectionPageToSection</summary>

<div>

Invoke action copyToSection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>CopyPageToSectionRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyGroupSectionPageToSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    id: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>patchGroupSectionPageContent</summary>

<div>

Invoke action onenotePatchContent.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>PatchPageContentRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->patchGroupSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    commands: [{
        atOdataType: "string",
        action: "Replace",
        position: "After"
    }]
});
```

</div>
</details>

<details>
<summary>previewGroupSectionPage</summary>

<div>

Invoke function preview.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePagePreview|error`

**Sample code:**

```ballerina
onenote:OnenotePagePreview result = check onenoteClient->previewGroupSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "links": {
    "@odata.type": "string"
  },
  "previewText": "string"
}
```

</div>
</details>

<details>
<summary>getGroupSectionPageParentNotebook</summary>

<div>

Get parentNotebook from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getGroupSectionPageParentNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getGroupSectionPageParentSection</summary>

<div>

Get parentSection from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getGroupSectionPageParentSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>countGroupSectionPages</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countGroupSectionPages("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

<details>
<summary>getGroupSectionParentNotebook</summary>

<div>

Get parentNotebook from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getGroupSectionParentNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getGroupSectionParentGroup</summary>

<div>

Get parentSectionGroup from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getGroupSectionParentGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>countGroupSections</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countGroupSections("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

<details>
<summary>countSectionGroups</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countSectionGroups();
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

#### Me sections

<details>
<summary>listSections</summary>

<div>

List sections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteSectionCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenoteSectionCollectionResponse result = check onenoteClient->listSections();
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createSection</summary>

<div>

Create me onenote sections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>OnenoteSection</code> | Yes | The OneNote section to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->createSection({
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getSection</summary>

<div>

Get section.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getSection("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>deleteSection</summary>

<div>

Delete me onenote sections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>DeleteSectionHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteSection("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateSection</summary>

<div>

Update me onenote sections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>OnenoteSection</code> | Yes | Properties to update on the OneNote section. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->updateSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>copySectionToNotebook</summary>

<div>

Invoke action copyToNotebook.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copySectionToNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    renameAs: "string"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>copySectionToSectionGroup</summary>

<div>

Invoke action copyToSectionGroup.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copySectionToSectionGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    renameAs: "string"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>listSectionPages</summary>

<div>

List pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenotePageCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenotePageCollectionResponse result = check onenoteClient->listSectionPages("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createSectionPage</summary>

<div>

Create page.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>OnenotePage</code> | Yes | The OneNote page to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->createSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    parentSection: {
        atOdataType: "string",
        displayName: "Sample name"
    },
    parentNotebook: {
        atOdataType: "string",
        displayName: "Sample name",
        userRole: "None"
    },
    userTags: ["string"]
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>getSectionPage</summary>

<div>

Get pages from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->getSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>deleteSectionPage</summary>

<div>

Delete me onenote sections pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>DeleteSectionPageHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateSectionPage</summary>

<div>

Update me onenote sections pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>OnenotePage</code> | Yes | Properties to update on the OneNote page. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->updateSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    parentSection: {
        atOdataType: "string",
        displayName: "Sample name"
    },
    parentNotebook: {
        atOdataType: "string",
        displayName: "Sample name",
        userRole: "None"
    },
    userTags: ["string"]
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>getSectionPageContent</summary>

<div>

Get onenote sections pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] result = check onenoteClient->getSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `byte[]`.

</div>
</details>

<details>
<summary>updateSectionPageContent</summary>

<div>

Replace onenote sections pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>byte[]</code> | Yes | New media content. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
byte[] fileContent = check io:fileReadBytes("invoice.pdf");
onenote:OnenotePage result = check onenoteClient->updateSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", fileContent);
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>deleteSectionPageContent</summary>

<div>

Delete onenote sections pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>DeleteSectionPageContentHeaders</code> | No | Request headers. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>copySectionPageToSection</summary>

<div>

Invoke action copyToSection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>CopyPageToSectionRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copySectionPageToSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    id: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>patchSectionPageContent</summary>

<div>

Invoke action onenotePatchContent.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>PatchPageContentRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->patchSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    commands: [{
        atOdataType: "string",
        action: "Replace",
        position: "After"
    }]
});
```

</div>
</details>

<details>
<summary>previewSectionPage</summary>

<div>

Invoke function preview.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePagePreview|error`

**Sample code:**

```ballerina
onenote:OnenotePagePreview result = check onenoteClient->previewSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "links": {
    "@odata.type": "string"
  },
  "previewText": "string"
}
```

</div>
</details>

<details>
<summary>getSectionPageParentNotebook</summary>

<div>

Get parentNotebook from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getSectionPageParentNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getSectionPageParentSection</summary>

<div>

Get parentSection from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getSectionPageParentSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>countSectionPages</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countSectionPages("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

<details>
<summary>getSectionParentNotebook</summary>

<div>

Get parentNotebook from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getSectionParentNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getSectionParentGroup</summary>

<div>

Get parentSectionGroup from me.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getSectionParentGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>countSections</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countSections();
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

#### Users (OneNote root)

<details>
<summary>getUserOnenote</summary>

<div>

Get onenote from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `Onenote|error`

**Sample code:**

```ballerina
onenote:Onenote result = check onenoteClient->getUserOnenote("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "operations": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "createdDateTime": "2026-01-15T00:00:00"
    }
  ],
  "pages": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ],
  "notebooks": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ],
  "sectionGroups": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>deleteUserOnenote</summary>

<div>

Delete users onenote.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `headers` | <code>DeleteUserOnenoteHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserOnenote("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateUserOnenote</summary>

<div>

Update users onenote.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `payload` | <code>Onenote</code> | Yes | Properties to update on the OneNote root resource of the user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Onenote|error`

**Sample code:**

```ballerina
onenote:Onenote result = check onenoteClient->updateUserOnenote("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "operations": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "createdDateTime": "2026-01-15T00:00:00"
    }
  ],
  "pages": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ],
  "notebooks": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ],
  "sectionGroups": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

#### Users notebooks

<details>
<summary>listUserNotebooks</summary>

<div>

Get notebooks from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `NotebookCollectionResponse|error`

**Sample code:**

```ballerina
onenote:NotebookCollectionResponse result = check onenoteClient->listUserNotebooks("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createUserNotebook</summary>

<div>

Create notebooks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `payload` | <code>Notebook</code> | Yes | The OneNote notebook to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->createUserNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getUserNotebook</summary>

<div>

Get notebooks from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getUserNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>deleteUserNotebook</summary>

<div>

Delete users onenote notebooks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `headers` | <code>DeleteUserNotebookHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateUserNotebook</summary>

<div>

Update users onenote notebooks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `payload` | <code>Notebook</code> | Yes | Properties to update on the OneNote notebook. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->updateUserNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>copyUserNotebook</summary>

<div>

Invoke action copyNotebook.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `payload` | <code>CopyNotebookRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    notebookFolder: "string",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>listUserNotebookSectionGroups</summary>

<div>

Get sectionGroups from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroupCollectionResponse|error`

**Sample code:**

```ballerina
onenote:SectionGroupCollectionResponse result = check onenoteClient->listUserNotebookSectionGroups("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createUserNotebookSectionGroup</summary>

<div>

Create notebooks section groups.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `payload` | <code>SectionGroup</code> | Yes | The OneNote section group to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->createUserNotebookSectionGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getUserNotebookSectionGroup</summary>

<div>

Get sectionGroups from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getUserNotebookSectionGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>deleteUserNotebookSectionGroup</summary>

<div>

Delete users onenote notebooks section groups.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>DeleteUserNotebookSectionGroupHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserNotebookSectionGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateUserNotebookSectionGroup</summary>

<div>

Update users onenote notebooks section groups.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `payload` | <code>SectionGroup</code> | Yes | Properties to update on the OneNote section group. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->updateUserNotebookSectionGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getUserNbGroupParentNotebook</summary>

<div>

Get parentNotebook from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getUserNbGroupParentNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getUserNbGroupParentGroup</summary>

<div>

Get parentSectionGroup from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getUserNbGroupParentGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>listUserNbGroupSectionGroups</summary>

<div>

Get sectionGroups from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroupCollectionResponse|error`

**Sample code:**

```ballerina
onenote:SectionGroupCollectionResponse result = check onenoteClient->listUserNbGroupSectionGroups("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getUserNbGroupSectionGroup</summary>

<div>

Get sectionGroups from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `sectionGroupId1` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getUserNbGroupSectionGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>countUserNbGroupSectionGroups</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countUserNbGroupSectionGroups("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

<details>
<summary>listUserNbGroupSections</summary>

<div>

Get sections from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteSectionCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenoteSectionCollectionResponse result = check onenoteClient->listUserNbGroupSections("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createUserNbGroupSection</summary>

<div>

Create onenote notebooks section groups sections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `payload` | <code>OnenoteSection</code> | Yes | The OneNote section to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->createUserNbGroupSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getUserNbGroupSection</summary>

<div>

Get sections from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getUserNbGroupSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>deleteUserNbGroupSection</summary>

<div>

Delete onenote notebooks section groups sections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>DeleteUserNbGroupSectionHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserNbGroupSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateUserNbGroupSection</summary>

<div>

Update onenote notebooks section groups sections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>OnenoteSection</code> | Yes | Properties to update on the OneNote section. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->updateUserNbGroupSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>copyUserNbGroupSectionToNotebook</summary>

<div>

Invoke action copyToNotebook.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserNbGroupSectionToNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    renameAs: "string"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>copyUserNbGroupSectionToSectionGroup</summary>

<div>

Invoke action copyToSectionGroup.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserNbGroupSectionToSectionGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    renameAs: "string"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>listUserNbGroupSectionPages</summary>

<div>

Get pages from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenotePageCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenotePageCollectionResponse result = check onenoteClient->listUserNbGroupSectionPages("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createUserNbGroupSectionPage</summary>

<div>

Create notebooks section groups sections pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>OnenotePage</code> | Yes | The OneNote page to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->createUserNbGroupSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    parentSection: {
        atOdataType: "string",
        displayName: "Sample name"
    },
    parentNotebook: {
        atOdataType: "string",
        displayName: "Sample name",
        userRole: "None"
    },
    userTags: ["string"]
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>getUserNbGroupSectionPage</summary>

<div>

Get pages from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->getUserNbGroupSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>deleteUserNbGroupSectionPage</summary>

<div>

Delete notebooks section groups sections pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>DeleteUserNbGroupSectionPageHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserNbGroupSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateUserNbGroupSectionPage</summary>

<div>

Update notebooks section groups sections pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>OnenotePage</code> | Yes | Properties to update on the OneNote page. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->updateUserNbGroupSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    parentSection: {
        atOdataType: "string",
        displayName: "Sample name"
    },
    parentNotebook: {
        atOdataType: "string",
        displayName: "Sample name",
        userRole: "None"
    },
    userTags: ["string"]
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>getUserNbGroupSectionPageContent</summary>

<div>

Get section groups sections pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] result = check onenoteClient->getUserNbGroupSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `byte[]`.

</div>
</details>

<details>
<summary>updateUserNbGroupSectionPageContent</summary>

<div>

Replace section groups sections pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>byte[]</code> | Yes | New media content. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
byte[] fileContent = check io:fileReadBytes("invoice.pdf");
onenote:OnenotePage result = check onenoteClient->updateUserNbGroupSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", fileContent);
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>deleteUserNbGroupSectionPageContent</summary>

<div>

Delete section groups sections pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>DeleteUserNbGroupSectionPageContentHeaders</code> | No | Request headers. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserNbGroupSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>copyUserNbGroupSectionPageToSection</summary>

<div>

Invoke action copyToSection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>CopyPageToSectionRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserNbGroupSectionPageToSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    id: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>patchUserNbGroupSectionPageContent</summary>

<div>

Invoke action onenotePatchContent.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>PatchPageContentRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->patchUserNbGroupSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    commands: [{
        atOdataType: "string",
        action: "Replace",
        position: "After"
    }]
});
```

</div>
</details>

<details>
<summary>previewUserNbGroupSectionPage</summary>

<div>

Invoke function preview.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePagePreview|error`

**Sample code:**

```ballerina
onenote:OnenotePagePreview result = check onenoteClient->previewUserNbGroupSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "links": {
    "@odata.type": "string"
  },
  "previewText": "string"
}
```

</div>
</details>

<details>
<summary>getUserNbGroupSectionPageNotebook</summary>

<div>

Get parentNotebook from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getUserNbGroupSectionPageNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getUserNbGroupSectionPageSection</summary>

<div>

Get parentSection from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getUserNbGroupSectionPageSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>countUserNbGroupSectionPages</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countUserNbGroupSectionPages("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

<details>
<summary>getUserNbGroupSectionParentNotebook</summary>

<div>

Get parentNotebook from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getUserNbGroupSectionParentNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getUserNbGroupSectionParentGroup</summary>

<div>

Get parentSectionGroup from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getUserNbGroupSectionParentGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>countUserNbGroupSections</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countUserNbGroupSections("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

<details>
<summary>countUserNotebookSectionGroups</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countUserNotebookSectionGroups("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

<details>
<summary>listUserNotebookSections</summary>

<div>

Get sections from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteSectionCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenoteSectionCollectionResponse result = check onenoteClient->listUserNotebookSections("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createUserNotebookSection</summary>

<div>

Create notebooks sections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `payload` | <code>OnenoteSection</code> | Yes | The OneNote section to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->createUserNotebookSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getUserNotebookSection</summary>

<div>

Get sections from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getUserNotebookSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>deleteUserNotebookSection</summary>

<div>

Delete users onenote notebooks sections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>DeleteUserNotebookSectionHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserNotebookSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateUserNotebookSection</summary>

<div>

Update users onenote notebooks sections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>OnenoteSection</code> | Yes | Properties to update on the OneNote section. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->updateUserNotebookSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>copyUserNbSectionToNotebook</summary>

<div>

Invoke action copyToNotebook.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserNbSectionToNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    renameAs: "string"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>copyUserNbSectionToSectionGroup</summary>

<div>

Invoke action copyToSectionGroup.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserNbSectionToSectionGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    renameAs: "string"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>listUserNbSectionPages</summary>

<div>

Get pages from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenotePageCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenotePageCollectionResponse result = check onenoteClient->listUserNbSectionPages("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createUserNbSectionPage</summary>

<div>

Create onenote notebooks sections pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>OnenotePage</code> | Yes | The OneNote page to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->createUserNbSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    parentSection: {
        atOdataType: "string",
        displayName: "Sample name"
    },
    parentNotebook: {
        atOdataType: "string",
        displayName: "Sample name",
        userRole: "None"
    },
    userTags: ["string"]
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>getUserNbSectionPage</summary>

<div>

Get pages from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->getUserNbSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>deleteUserNbSectionPage</summary>

<div>

Delete onenote notebooks sections pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>DeleteUserNbSectionPageHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserNbSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateUserNbSectionPage</summary>

<div>

Update onenote notebooks sections pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>OnenotePage</code> | Yes | Properties to update on the OneNote page. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->updateUserNbSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    parentSection: {
        atOdataType: "string",
        displayName: "Sample name"
    },
    parentNotebook: {
        atOdataType: "string",
        displayName: "Sample name",
        userRole: "None"
    },
    userTags: ["string"]
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>getUserNbSectionPageContent</summary>

<div>

Get notebooks sections pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] result = check onenoteClient->getUserNbSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `byte[]`.

</div>
</details>

<details>
<summary>updateUserNbSectionPageContent</summary>

<div>

Replace notebooks sections pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>byte[]</code> | Yes | New media content. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
byte[] fileContent = check io:fileReadBytes("invoice.pdf");
onenote:OnenotePage result = check onenoteClient->updateUserNbSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", fileContent);
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>deleteUserNbSectionPageContent</summary>

<div>

Delete notebooks sections pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>DeleteUserNbSectionPageContentHeaders</code> | No | Request headers. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserNbSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>copyUserNbSectionPageToSection</summary>

<div>

Invoke action copyToSection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>CopyPageToSectionRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserNbSectionPageToSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    id: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>patchUserNbSectionPageContent</summary>

<div>

Invoke action onenotePatchContent.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>PatchPageContentRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->patchUserNbSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    commands: [{
        atOdataType: "string",
        action: "Replace",
        position: "After"
    }]
});
```

</div>
</details>

<details>
<summary>previewUserNbSectionPage</summary>

<div>

Invoke function preview.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePagePreview|error`

**Sample code:**

```ballerina
onenote:OnenotePagePreview result = check onenoteClient->previewUserNbSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "links": {
    "@odata.type": "string"
  },
  "previewText": "string"
}
```

</div>
</details>

<details>
<summary>getUserNbSectionPageParentNotebook</summary>

<div>

Get parentNotebook from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getUserNbSectionPageParentNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getUserNbSectionPageParentSection</summary>

<div>

Get parentSection from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getUserNbSectionPageParentSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>countUserNbSectionPages</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countUserNbSectionPages("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

<details>
<summary>getUserNbSectionParentNotebook</summary>

<div>

Get parentNotebook from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getUserNbSectionParentNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getUserNbSectionParentGroup</summary>

<div>

Get parentSectionGroup from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getUserNbSectionParentGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>countUserNotebookSections</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `notebookId` | <code>string</code> | Yes | The unique identifier of notebook. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countUserNotebookSections("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

<details>
<summary>countUserNotebooks</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countUserNotebooks("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

<details>
<summary>getUserNotebookFromWebUrl</summary>

<div>

Invoke action getNotebookFromWebUrl.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `payload` | <code>GetNotebookFromWebUrlRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CopyNotebookModel|error`

**Sample code:**

```ballerina
onenote:CopyNotebookModel result = check onenoteClient->getUserNotebookFromWebUrl("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    webUrl: "https://example.com/resource"
});
```

**Sample response:**

```json
{
  "lastModifiedTime": "string",
  "@odata.type": "string",
  "lastModifiedBy": "string",
  "createdByIdentity": {
    "@odata.type": "string"
  },
  "lastModifiedByIdentity": {
    "@odata.type": "string"
  },
  "sectionsUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>getUserRecentNotebooks</summary>

<div>

Invoke function getRecentNotebooks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `includePersonalNotebooks` | <code>boolean</code> | Yes | Usage: includePersonalNotebooks=&#123;includePersonalNotebooks&#125;. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `count` | <code>boolean</code> | No | Include count of items. |

**Returns:** `RecentNotebookCollectionResponse|error`

**Sample code:**

```ballerina
onenote:RecentNotebookCollectionResponse result = check onenoteClient->getUserRecentNotebooks("3fa85f64-5717-4562-b3fc-2c963f66afa6", false);
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "lastAccessedTime": "string",
      "displayName": "Sample name",
      "@odata.type": "string"
    }
  ]
}
```

</div>
</details>

#### Users operations

<details>
<summary>listUserOperations</summary>

<div>

Get operations from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteOperationCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenoteOperationCollectionResponse result = check onenoteClient->listUserOperations("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "createdDateTime": "2026-01-15T00:00:00"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createUserOperation</summary>

<div>

Create users onenote operations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `payload` | <code>OnenoteOperation</code> | Yes | The status of the long-running OneNote operation to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->createUserOperation("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdDateTime: "2026-01-15T00:00:00",
    lastActionDateTime: "2026-01-15T00:00:00",
    status: "NotStarted"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>getUserOperation</summary>

<div>

Get operations from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteOperationId` | <code>string</code> | Yes | The unique identifier of onenoteOperation. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->getUserOperation("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>deleteUserOperation</summary>

<div>

Delete users onenote operations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteOperationId` | <code>string</code> | Yes | The unique identifier of onenoteOperation. |
| `headers` | <code>DeleteUserOperationHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserOperation("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateUserOperation</summary>

<div>

Update users onenote operations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteOperationId` | <code>string</code> | Yes | The unique identifier of onenoteOperation. |
| `payload` | <code>OnenoteOperation</code> | Yes | Properties to update on the status of the long-running OneNote operation. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->updateUserOperation("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdDateTime: "2026-01-15T00:00:00",
    lastActionDateTime: "2026-01-15T00:00:00",
    status: "NotStarted"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>countUserOperations</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countUserOperations("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

#### Users pages

<details>
<summary>listUserPages</summary>

<div>

Get pages from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenotePageCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenotePageCollectionResponse result = check onenoteClient->listUserPages("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createUserPage</summary>

<div>

Create onenote pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `payload` | <code>OnenotePage</code> | Yes | The OneNote page to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->createUserPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    parentSection: {
        atOdataType: "string",
        displayName: "Sample name"
    },
    parentNotebook: {
        atOdataType: "string",
        displayName: "Sample name",
        userRole: "None"
    },
    userTags: ["string"]
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>getUserPage</summary>

<div>

Get pages from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->getUserPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>deleteUserPage</summary>

<div>

Delete onenote pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>DeleteUserPageHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateUserPage</summary>

<div>

Update users onenote pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>OnenotePage</code> | Yes | Properties to update on the OneNote page. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->updateUserPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    parentSection: {
        atOdataType: "string",
        displayName: "Sample name"
    },
    parentNotebook: {
        atOdataType: "string",
        displayName: "Sample name",
        userRole: "None"
    },
    userTags: ["string"]
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>getUserPageContent</summary>

<div>

Get users onenote pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] result = check onenoteClient->getUserPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `byte[]`.

</div>
</details>

<details>
<summary>updateUserPageContent</summary>

<div>

Replace onenote pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>byte[]</code> | Yes | New media content. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
byte[] fileContent = check io:fileReadBytes("invoice.pdf");
onenote:OnenotePage result = check onenoteClient->updateUserPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", fileContent);
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>deleteUserPageContent</summary>

<div>

Delete users onenote pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>DeleteUserPageContentHeaders</code> | No | Request headers. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>copyUserPageToSection</summary>

<div>

Invoke action copyToSection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>CopyPageToSectionRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserPageToSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    id: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>patchUserPageContent</summary>

<div>

Invoke action onenotePatchContent.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>PatchPageContentRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->patchUserPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    commands: [{
        atOdataType: "string",
        action: "Replace",
        position: "After"
    }]
});
```

</div>
</details>

<details>
<summary>previewUserPage</summary>

<div>

Invoke function preview.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePagePreview|error`

**Sample code:**

```ballerina
onenote:OnenotePagePreview result = check onenoteClient->previewUserPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "links": {
    "@odata.type": "string"
  },
  "previewText": "string"
}
```

</div>
</details>

<details>
<summary>getUserPageParentNotebook</summary>

<div>

Get parentNotebook from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getUserPageParentNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getUserPageParentSection</summary>

<div>

Get parentSection from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getUserPageParentSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>countUserPages</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countUserPages("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

#### Users resources

<details>
<summary>listUserResources</summary>

<div>

Get resources from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteResourceCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenoteResourceCollectionResponse result = check onenoteClient->listUserResources("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createUserResource</summary>

<div>

Create users onenote resources.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `payload` | <code>OnenoteResource</code> | Yes | The OneNote resource to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteResource|error`

**Sample code:**

```ballerina
onenote:OnenoteResource result = check onenoteClient->createUserResource("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    contentUrl: "https://example.com/resource",
    content: "string"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "contentUrl": "https://example.com/resource",
  "content": "string"
}
```

</div>
</details>

<details>
<summary>getUserResource</summary>

<div>

Get resources from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteResourceId` | <code>string</code> | Yes | The unique identifier of onenoteResource. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteResource|error`

**Sample code:**

```ballerina
onenote:OnenoteResource result = check onenoteClient->getUserResource("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "contentUrl": "https://example.com/resource",
  "content": "string"
}
```

</div>
</details>

<details>
<summary>deleteUserResource</summary>

<div>

Delete users onenote resources.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteResourceId` | <code>string</code> | Yes | The unique identifier of onenoteResource. |
| `headers` | <code>DeleteUserResourceHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserResource("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateUserResource</summary>

<div>

Update users onenote resources.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteResourceId` | <code>string</code> | Yes | The unique identifier of onenoteResource. |
| `payload` | <code>OnenoteResource</code> | Yes | Properties to update on the OneNote resource. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteResource|error`

**Sample code:**

```ballerina
onenote:OnenoteResource result = check onenoteClient->updateUserResource("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    contentUrl: "https://example.com/resource",
    content: "string"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "contentUrl": "https://example.com/resource",
  "content": "string"
}
```

</div>
</details>

<details>
<summary>getUserResourceContent</summary>

<div>

Get resources content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteResourceId` | <code>string</code> | Yes | The unique identifier of onenoteResource. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] result = check onenoteClient->getUserResourceContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `byte[]`.

</div>
</details>

<details>
<summary>updateUserResourceContent</summary>

<div>

Replace users onenote resources content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteResourceId` | <code>string</code> | Yes | The unique identifier of onenoteResource. |
| `payload` | <code>byte[]</code> | Yes | New media content. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteResource|error`

**Sample code:**

```ballerina
byte[] fileContent = check io:fileReadBytes("invoice.pdf");
onenote:OnenoteResource result = check onenoteClient->updateUserResourceContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", fileContent);
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "contentUrl": "https://example.com/resource",
  "content": "string"
}
```

</div>
</details>

<details>
<summary>deleteUserResourceContent</summary>

<div>

Delete users onenote resources content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteResourceId` | <code>string</code> | Yes | The unique identifier of onenoteResource. |
| `headers` | <code>DeleteUserResourceContentHeaders</code> | No | Request headers. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserResourceContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>countUserResources</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countUserResources("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

#### Users section groups

<details>
<summary>listUserSectionGroups</summary>

<div>

Get sectionGroups from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroupCollectionResponse|error`

**Sample code:**

```ballerina
onenote:SectionGroupCollectionResponse result = check onenoteClient->listUserSectionGroups("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createUserSectionGroup</summary>

<div>

Create users onenote section groups.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `payload` | <code>SectionGroup</code> | Yes | The OneNote section group to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->createUserSectionGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getUserSectionGroup</summary>

<div>

Get sectionGroups from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getUserSectionGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>deleteUserSectionGroup</summary>

<div>

Delete users onenote section groups.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>DeleteUserSectionGroupHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserSectionGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateUserSectionGroup</summary>

<div>

Update users onenote section groups.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `payload` | <code>SectionGroup</code> | Yes | Properties to update on the OneNote section group. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->updateUserSectionGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getUserGroupParentNotebook</summary>

<div>

Get parentNotebook from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getUserGroupParentNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getUserGroupParentGroup</summary>

<div>

Get parentSectionGroup from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getUserGroupParentGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>listUserGroupSectionGroups</summary>

<div>

Get sectionGroups from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroupCollectionResponse|error`

**Sample code:**

```ballerina
onenote:SectionGroupCollectionResponse result = check onenoteClient->listUserGroupSectionGroups("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getUserGroupSectionGroup</summary>

<div>

Get sectionGroups from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `sectionGroupId1` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getUserGroupSectionGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>countUserGroupSectionGroups</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countUserGroupSectionGroups("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

<details>
<summary>listUserGroupSections</summary>

<div>

Get sections from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteSectionCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenoteSectionCollectionResponse result = check onenoteClient->listUserGroupSections("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createUserGroupSection</summary>

<div>

Create onenote section groups sections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `payload` | <code>OnenoteSection</code> | Yes | The OneNote section to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->createUserGroupSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getUserGroupSection</summary>

<div>

Get sections from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getUserGroupSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>deleteUserGroupSection</summary>

<div>

Delete users onenote section groups sections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>DeleteUserGroupSectionHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserGroupSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateUserGroupSection</summary>

<div>

Update users onenote section groups sections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>OnenoteSection</code> | Yes | Properties to update on the OneNote section. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->updateUserGroupSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>copyUserGroupSectionToNotebook</summary>

<div>

Invoke action copyToNotebook.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserGroupSectionToNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    renameAs: "string"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>copyUserGroupSectionToSectionGroup</summary>

<div>

Invoke action copyToSectionGroup.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserGroupSectionToSectionGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    renameAs: "string"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>listUserGroupSectionPages</summary>

<div>

Get pages from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenotePageCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenotePageCollectionResponse result = check onenoteClient->listUserGroupSectionPages("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createUserGroupSectionPage</summary>

<div>

Create onenote section groups sections pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>OnenotePage</code> | Yes | The OneNote page to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->createUserGroupSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    parentSection: {
        atOdataType: "string",
        displayName: "Sample name"
    },
    parentNotebook: {
        atOdataType: "string",
        displayName: "Sample name",
        userRole: "None"
    },
    userTags: ["string"]
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>getUserGroupSectionPage</summary>

<div>

Get pages from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->getUserGroupSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>deleteUserGroupSectionPage</summary>

<div>

Delete onenote section groups sections pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>DeleteUserGroupSectionPageHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserGroupSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateUserGroupSectionPage</summary>

<div>

Update onenote section groups sections pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>OnenotePage</code> | Yes | Properties to update on the OneNote page. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->updateUserGroupSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    parentSection: {
        atOdataType: "string",
        displayName: "Sample name"
    },
    parentNotebook: {
        atOdataType: "string",
        displayName: "Sample name",
        userRole: "None"
    },
    userTags: ["string"]
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>getUserGroupSectionPageContent</summary>

<div>

Get section groups sections pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] result = check onenoteClient->getUserGroupSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `byte[]`.

</div>
</details>

<details>
<summary>updateUserGroupSectionPageContent</summary>

<div>

Replace section groups sections pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>byte[]</code> | Yes | New media content. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
byte[] fileContent = check io:fileReadBytes("invoice.pdf");
onenote:OnenotePage result = check onenoteClient->updateUserGroupSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", fileContent);
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>deleteUserGroupSectionPageContent</summary>

<div>

Delete section groups sections pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>DeleteUserGroupSectionPageContentHeaders</code> | No | Request headers. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserGroupSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>copyUserGroupSectionPageToSection</summary>

<div>

Invoke action copyToSection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>CopyPageToSectionRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserGroupSectionPageToSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    id: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>patchUserGroupSectionPageContent</summary>

<div>

Invoke action onenotePatchContent.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>PatchPageContentRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->patchUserGroupSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    commands: [{
        atOdataType: "string",
        action: "Replace",
        position: "After"
    }]
});
```

</div>
</details>

<details>
<summary>previewUserGroupSectionPage</summary>

<div>

Invoke function preview.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePagePreview|error`

**Sample code:**

```ballerina
onenote:OnenotePagePreview result = check onenoteClient->previewUserGroupSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "links": {
    "@odata.type": "string"
  },
  "previewText": "string"
}
```

</div>
</details>

<details>
<summary>getUserGroupSectionPageParentNotebook</summary>

<div>

Get parentNotebook from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getUserGroupSectionPageParentNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getUserGroupSectionPageParentSection</summary>

<div>

Get parentSection from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getUserGroupSectionPageParentSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>countUserGroupSectionPages</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countUserGroupSectionPages("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

<details>
<summary>getUserGroupSectionParentNotebook</summary>

<div>

Get parentNotebook from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getUserGroupSectionParentNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getUserGroupSectionParentGroup</summary>

<div>

Get parentSectionGroup from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getUserGroupSectionParentGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>countUserGroupSections</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `sectionGroupId` | <code>string</code> | Yes | The unique identifier of sectionGroup. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countUserGroupSections("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

<details>
<summary>countUserSectionGroups</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countUserSectionGroups("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

#### Users sections

<details>
<summary>listUserSections</summary>

<div>

Get sections from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteSectionCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenoteSectionCollectionResponse result = check onenoteClient->listUserSections("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createUserSection</summary>

<div>

Create users onenote sections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `payload` | <code>OnenoteSection</code> | Yes | The OneNote section to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->createUserSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getUserSection</summary>

<div>

Get sections from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getUserSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>deleteUserSection</summary>

<div>

Delete users onenote sections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>DeleteUserSectionHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateUserSection</summary>

<div>

Update users onenote sections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>OnenoteSection</code> | Yes | Properties to update on the OneNote section. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->updateUserSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    createdBy: {
        atOdataType: "string"
    },
    displayName: "Sample name",
    lastModifiedBy: {
        atOdataType: "string"
    }
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>copyUserSectionToNotebook</summary>

<div>

Invoke action copyToNotebook.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserSectionToNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    renameAs: "string"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>copyUserSectionToSectionGroup</summary>

<div>

Invoke action copyToSectionGroup.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>CopySectionToNotebookRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserSectionToSectionGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    renameAs: "string"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>listUserSectionPages</summary>

<div>

Get pages from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `skip` | <code>int</code> | No | Skip the first n items. |
| `top` | <code>int</code> | No | Show only the first n items. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |
| `orderby` | <code>string[]</code> | No | Order items by property values. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `count` | <code>boolean</code> | No | Include count of items. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenotePageCollectionResponse|error`

**Sample code:**

```ballerina
onenote:OnenotePageCollectionResponse result = check onenoteClient->listUserSectionPages("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.nextLink": "string",
  "@odata.count": 1,
  "value": [
    {
      "@odata.type": "string",
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "self": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createUserSectionPage</summary>

<div>

Create onenote sections pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `payload` | <code>OnenotePage</code> | Yes | The OneNote page to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->createUserSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    parentSection: {
        atOdataType: "string",
        displayName: "Sample name"
    },
    parentNotebook: {
        atOdataType: "string",
        displayName: "Sample name",
        userRole: "None"
    },
    userTags: ["string"]
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>getUserSectionPage</summary>

<div>

Get pages from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->getUserSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>deleteUserSectionPage</summary>

<div>

Delete users onenote sections pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>DeleteUserSectionPageHeaders</code> | No | Request headers. Optional fields: `ifMatch`. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>updateUserSectionPage</summary>

<div>

Update users onenote sections pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>OnenotePage</code> | Yes | Properties to update on the OneNote page. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
onenote:OnenotePage result = check onenoteClient->updateUserSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    atOdataType: "string",
    parentSection: {
        atOdataType: "string",
        displayName: "Sample name"
    },
    parentNotebook: {
        atOdataType: "string",
        displayName: "Sample name",
        userRole: "None"
    },
    userTags: ["string"]
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>getUserSectionPageContent</summary>

<div>

Get onenote sections pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] result = check onenoteClient->getUserSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `byte[]`.

</div>
</details>

<details>
<summary>updateUserSectionPageContent</summary>

<div>

Replace onenote sections pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>byte[]</code> | Yes | New media content. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePage|error`

**Sample code:**

```ballerina
byte[] fileContent = check io:fileReadBytes("invoice.pdf");
onenote:OnenotePage result = check onenoteClient->updateUserSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", fileContent);
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "parentSection": {
    "@odata.type": "string",
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "self": "string"
  },
  "contentUrl": "https://example.com/resource"
}
```

</div>
</details>

<details>
<summary>deleteUserSectionPageContent</summary>

<div>

Delete onenote sections pages content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>DeleteUserSectionPageContentHeaders</code> | No | Request headers. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->deleteUserSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</div>
</details>

<details>
<summary>copyUserSectionPageToSection</summary>

<div>

Invoke action copyToSection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>CopyPageToSectionRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenoteOperation|error`

**Sample code:**

```ballerina
onenote:OnenoteOperation result = check onenoteClient->copyUserSectionPageToSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    siteCollectionId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    groupId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    siteId: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    id: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastActionDateTime": "2026-01-15T00:00:00",
  "status": "NotStarted",
  "resourceId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</div>
</details>

<details>
<summary>patchUserSectionPageContent</summary>

<div>

Invoke action onenotePatchContent.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `payload` | <code>PatchPageContentRequest</code> | Yes | Action parameters. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check onenoteClient->patchUserSectionPageContent("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    commands: [{
        atOdataType: "string",
        action: "Replace",
        position: "After"
    }]
});
```

</div>
</details>

<details>
<summary>previewUserSectionPage</summary>

<div>

Invoke function preview.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `OnenotePagePreview|error`

**Sample code:**

```ballerina
onenote:OnenotePagePreview result = check onenoteClient->previewUserSectionPage("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "links": {
    "@odata.type": "string"
  },
  "previewText": "string"
}
```

</div>
</details>

<details>
<summary>getUserSectionPageParentNotebook</summary>

<div>

Get parentNotebook from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getUserSectionPageParentNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getUserSectionPageParentSection</summary>

<div>

Get parentSection from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `onenotePageId` | <code>string</code> | Yes | The unique identifier of onenotePage. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `OnenoteSection|error`

**Sample code:**

```ballerina
onenote:OnenoteSection result = check onenoteClient->getUserSectionPageParentSection("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>countUserSectionPages</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countUserSectionPages("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>

<details>
<summary>getUserSectionParentNotebook</summary>

<div>

Get parentNotebook from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `Notebook|error`

**Sample code:**

```ballerina
onenote:Notebook result = check onenoteClient->getUserSectionParentNotebook("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>getUserSectionParentGroup</summary>

<div>

Get parentSectionGroup from users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `onenoteSectionId` | <code>string</code> | Yes | The unique identifier of onenoteSection. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expand` | <code>string[]</code> | No | Expand related entities. |
| `'select` | <code>string[]</code> | No | Select properties to be returned. |

**Returns:** `SectionGroup|error`

**Sample code:**

```ballerina
onenote:SectionGroup result = check onenoteClient->getUserSectionParentGroup("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "@odata.type": "string",
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "self": "string",
  "createdDateTime": "2026-01-15T00:00:00",
  "lastModifiedDateTime": "2026-01-15T00:00:00",
  "createdBy": {
    "@odata.type": "string"
  }
}
```

</div>
</details>

<details>
<summary>countUserSections</summary>

<div>

Get the number of the resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The unique identifier of user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `filter` | <code>string</code> | No | Filter items by property values. |
| `search` | <code>string</code> | No | Search items by search phrases. |

**Returns:** `string|error`

**Sample code:**

```ballerina
string result = check onenoteClient->countUserSections("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

The raw response content as `string`.

</div>
</details>
