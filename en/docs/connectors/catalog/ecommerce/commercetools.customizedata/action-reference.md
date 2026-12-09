---
connector: true
connector_name: "commercetools.customizedata"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The commercetools Customize Data connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Manage custom objects, product types, and custom types in a commercetools project |

---

## Client

The `Client` provides operations to manage custom objects, product types, and custom types within a commercetools project using the commercetools HTTP API v1.

### Configuration

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>OAuth2ClientCredentialsGrantConfig</code> | Required | OAuth 2.0 client credentials configuration including token URL, client ID, and client secret |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | Optional | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | Optional | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | The maximum time to wait (in seconds) for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting `forwarded`/`x-forwarded` header |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Configurations associated with redirection |
| `poolConfig` | <code>http:PoolConfiguration</code> | Optional | Configurations associated with request pooling |
| `cache` | <code>http:CacheConfig</code> | Optional | HTTP caching related configurations |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Specifies the way of handling compression (`accept-encoding`) header |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | Optional | Configurations associated with the behaviour of the Circuit Breaker |
| `retryConfig` | <code>http:RetryConfig</code> | Optional | Configurations associated with retrying |
| `cookieConfig` | <code>http:CookieConfig</code> | Optional | Configurations associated with cookies |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | Optional | Configurations associated with inbound response size limits |
| `secureSocket` | <code>http:ClientSecureSocket</code> | Optional | SSL/TLS-related options |
| `proxy` | <code>http:ProxyConfig</code> | Optional | Proxy server related options |
| `socketConfig` | <code>http:ClientSocketConfig</code> | Optional | Provides settings related to client socket configuration |
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding on the client side; `nil` values are treated as optional and absent fields are handled as `nilable` types |

### Initializing the client

```ballerina
import ballerinax/commercetools.customizedata;

customizedata:ConnectionConfig config = {
    auth: {
        tokenUrl: "https://auth.us-central1.gcp.commercetools.com/oauth/token",
        clientId: "<clientId>",
        clientSecret: "<clientSecret>"
    }
};
customizedata:Client client = check new (config, "https://api.us-central1.gcp.commercetools.com");
```

### Operations

#### Custom Object Operations

<details>
<summary>listCustomObjects</summary>

<div>

Query all custom objects within a commercetools project, with optional filtering, sorting, and pagination.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The `key` of the Project |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | A field to expand; reference fields can be expanded to include the referenced resource inline |
| `offset` | <code>int</code> | No | Number of results to skip, used for pagination; defaults to 0, maximum 10000 |
| `withTotal` | <code>boolean</code> | No | If false, the total count is not calculated, which improves performance of paged queries; defaults to true |
| `limit` | <code>int</code> | No | Number of results to return per page; defaults to 20, maximum 500 |
| `where` | <code>string[]</code> | No | Query predicate to filter the results |
| `sort` | <code>string[]</code> | No | Sort expression; can be repeated to sort by several fields, for example `createdAt desc` |

**Returns:** `CustomObjectPagedQueryResponse|error`

**Sample code:**

```ballerina
customizedata:CustomObjectPagedQueryResponse response = check client->listCustomObjects("my-project");
```

**Sample response:**

```json
{
  "count": 2,
  "total": 2,
  "offset": 0,
  "limit": 20,
  "results": [
    {
      "id": "5a76eac8-6d35-4b98-a5b0-80ca11a8c7ae",
      "version": 1,
      "container": "app-settings",
      "key": "ui-preferences",
      "value": {"theme": "dark", "pageSize": 25},
      "createdAt": "2024-01-15T10:30:00.000Z",
      "lastModifiedAt": "2024-01-15T10:30:00.000Z"
    },
    {
      "id": "9b87fbd9-7e46-5c09-b6c1-91db22b9d8bf",
      "version": 2,
      "container": "app-settings",
      "key": "notifications",
      "value": {"emailEnabled": true},
      "createdAt": "2024-01-10T08:00:00.000Z",
      "lastModifiedAt": "2024-01-12T14:00:00.000Z"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createOrUpdateCustomObject</summary>

<div>

Create a new custom object or replace an existing one identified by container and key; when a version is provided in the draft the update is version-safe.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The `key` of the Project |
| `payload` | <code>CustomObjectDraft</code> | Yes | Custom object draft with container, key, value and optional version |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | A field to expand; reference fields can be expanded to include the referenced resource inline |

**Returns:** `CustomObject|error`

**Sample code:**

```ballerina
customizedata:CustomObject stored = check client->createOrUpdateCustomObject("my-project", {
    container: "app-settings",
    'key: "ui-preferences",
    value: {"theme": "dark", "pageSize": 25}
});
```

**Sample response:**

```json
{
  "id": "5a76eac8-6d35-4b98-a5b0-80ca11a8c7ae",
  "version": 1,
  "container": "app-settings",
  "key": "ui-preferences",
  "value": {"theme": "dark", "pageSize": 25},
  "createdAt": "2024-01-15T10:30:00.000Z",
  "lastModifiedAt": "2024-01-15T10:30:00.000Z"
}
```

</div>
</details>

<details>
<summary>listCustomObjectsByContainer</summary>

<div>

Query all custom objects within a specific container, with optional filtering, sorting, and pagination.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The `key` of the Project |
| `container` | <code>string</code> | Yes | The container of the custom objects |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | A field to expand; reference fields can be expanded to include the referenced resource inline |
| `offset` | <code>int</code> | No | Number of results to skip, used for pagination; defaults to 0, maximum 10000 |
| `withTotal` | <code>boolean</code> | No | If false, the total count is not calculated, which improves performance of paged queries; defaults to true |
| `limit` | <code>int</code> | No | Number of results to return per page; defaults to 20, maximum 500 |
| `where` | <code>string[]</code> | No | Query predicate to filter the results |
| `sort` | <code>string[]</code> | No | Sort expression; can be repeated to sort by several fields, for example `createdAt desc` |

**Returns:** `CustomObjectPagedQueryResponse|error`

**Sample code:**

```ballerina
customizedata:CustomObjectPagedQueryResponse page = check client->listCustomObjectsByContainer(
    "my-project", "app-settings", 'limit = 20, offset = 0);
```

**Sample response:**

```json
{
  "count": 1,
  "total": 1,
  "offset": 0,
  "limit": 20,
  "results": [
    {
      "id": "5a76eac8-6d35-4b98-a5b0-80ca11a8c7ae",
      "version": 1,
      "container": "app-settings",
      "key": "ui-preferences",
      "value": {"theme": "dark", "pageSize": 25},
      "createdAt": "2024-01-15T10:30:00.000Z",
      "lastModifiedAt": "2024-01-15T10:30:00.000Z"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getCustomObjectByContainerAndKey</summary>

<div>

Retrieve a single custom object identified by its container and key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The `key` of the Project |
| `container` | <code>string</code> | Yes | The container of the custom object |
| `key` | <code>string</code> | Yes | User-defined unique identifier of the custom object within its container |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | A field to expand; reference fields can be expanded to include the referenced resource inline |

**Returns:** `CustomObject|error`

**Sample code:**

```ballerina
customizedata:CustomObject fetched = check client->getCustomObjectByContainerAndKey(
    "my-project", "app-settings", "ui-preferences");
```

**Sample response:**

```json
{
  "id": "5a76eac8-6d35-4b98-a5b0-80ca11a8c7ae",
  "version": 1,
  "container": "app-settings",
  "key": "ui-preferences",
  "value": {"theme": "dark", "pageSize": 25},
  "createdAt": "2024-01-15T10:30:00.000Z",
  "lastModifiedAt": "2024-01-15T10:30:00.000Z"
}
```

</div>
</details>

<details>
<summary>deleteCustomObjectByContainerAndKey</summary>

<div>

Delete a custom object identified by its container and key; returns the deleted object. Supply `version` for optimistic locking and `dataErasure` to erase personal data under GDPR.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The `key` of the Project |
| `container` | <code>string</code> | Yes | The container of the custom object |
| `key` | <code>string</code> | Yes | User-defined unique identifier of the custom object within its container |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | A field to expand; reference fields can be expanded to include the referenced resource inline |
| `version` | <code>int</code> | No | Expected current version of the resource; the request fails with a concurrency error if it does not match |
| `dataErasure` | <code>boolean</code> | No | If true, personal data related to the resource is erased from all related resources and logs (GDPR); defaults to false |

**Returns:** `CustomObject|error`

**Sample code:**

```ballerina
customizedata:CustomObject deleted = check client->deleteCustomObjectByContainerAndKey(
    "my-project", "app-settings", "ui-preferences", version = 1);
```

**Sample response:**

```json
{
  "id": "5a76eac8-6d35-4b98-a5b0-80ca11a8c7ae",
  "version": 1,
  "container": "app-settings",
  "key": "ui-preferences",
  "value": {"theme": "dark", "pageSize": 25},
  "createdAt": "2024-01-15T10:30:00.000Z",
  "lastModifiedAt": "2024-01-15T10:30:00.000Z"
}
```

</div>
</details>

#### Product Type Operations

<details>
<summary>listProductTypes</summary>

<div>

Query all product types within a commercetools project, with optional filtering, sorting, and pagination.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The `key` of the Project |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | A field to expand; reference fields can be expanded to include the referenced resource inline |
| `offset` | <code>int</code> | No | Number of results to skip, used for pagination; defaults to 0, maximum 10000 |
| `withTotal` | <code>boolean</code> | No | If false, the total count is not calculated, which improves performance of paged queries; defaults to true |
| `limit` | <code>int</code> | No | Number of results to return per page; defaults to 20, maximum 500 |
| `where` | <code>string[]</code> | No | Query predicate to filter the results |
| `sort` | <code>string[]</code> | No | Sort expression; can be repeated to sort by several fields, for example `createdAt desc` |

**Returns:** `ProductTypePagedQueryResponse|error`

**Sample code:**

```ballerina
customizedata:ProductTypePagedQueryResponse response = check client->listProductTypes("my-project");
```

**Sample response:**

```json
{
  "count": 1,
  "total": 1,
  "offset": 0,
  "limit": 20,
  "results": [
    {
      "id": "a3c18e0d-2b4f-4d12-9e1f-7f6e9c8b5a3d",
      "version": 2,
      "key": "shoe",
      "name": "Shoe",
      "description": "Attributes shared by all shoes",
      "attributes": [
        {
          "name": "color",
          "label": {"en": "Color"},
          "isRequired": true,
          "isSearchable": false,
          "attributeConstraint": "None",
          "inputHint": "SingleLine",
          "level": "Variant",
          "type": {"name": "text"}
        }
      ],
      "createdAt": "2024-01-15T10:30:00.000Z",
      "lastModifiedAt": "2024-01-15T11:00:00.000Z"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createProductType</summary>

<div>

Create a new product type with an optional initial set of attribute definitions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The `key` of the Project |
| `payload` | <code>ProductTypeDraft</code> | Yes | Product type draft with key, name, description and attribute definitions |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | A field to expand; reference fields can be expanded to include the referenced resource inline |

**Returns:** `ProductType|error`

**Sample code:**

```ballerina
customizedata:ProductType created = check client->createProductType("my-project", {
    'key: "shoe",
    name: "Shoe",
    description: "Attributes shared by all shoes",
    attributes: [
        {
            name: "color",
            label: {"en": "Color"},
            isRequired: true,
            'type: {name: "text"}
        }
    ]
});
```

**Sample response:**

```json
{
  "id": "a3c18e0d-2b4f-4d12-9e1f-7f6e9c8b5a3d",
  "version": 1,
  "key": "shoe",
  "name": "Shoe",
  "description": "Attributes shared by all shoes",
  "attributes": [
    {
      "name": "color",
      "label": {"en": "Color"},
      "isRequired": true,
      "isSearchable": false,
      "attributeConstraint": "None",
      "inputHint": "SingleLine",
      "level": "Variant",
      "type": {"name": "text"}
    }
  ],
  "createdAt": "2024-01-15T10:30:00.000Z",
  "lastModifiedAt": "2024-01-15T10:30:00.000Z"
}
```

</div>
</details>

<details>
<summary>getProductTypeByKey</summary>

<div>

Retrieve a single product type by its user-defined key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The `key` of the Project |
| `key` | <code>string</code> | Yes | User-defined unique identifier of the product type |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | A field to expand; reference fields can be expanded to include the referenced resource inline |

**Returns:** `ProductType|error`

**Sample code:**

```ballerina
customizedata:ProductType productType = check client->getProductTypeByKey("my-project", "shoe");
```

**Sample response:**

```json
{
  "id": "a3c18e0d-2b4f-4d12-9e1f-7f6e9c8b5a3d",
  "version": 2,
  "key": "shoe",
  "name": "Shoe",
  "description": "Attributes shared by all shoes",
  "attributes": [
    {
      "name": "color",
      "label": {"en": "Color"},
      "isRequired": true,
      "isSearchable": false,
      "attributeConstraint": "None",
      "inputHint": "SingleLine",
      "level": "Variant",
      "type": {"name": "text"}
    },
    {
      "name": "size",
      "label": {"en": "Size"},
      "isRequired": false,
      "isSearchable": false,
      "attributeConstraint": "None",
      "inputHint": "SingleLine",
      "level": "Variant",
      "type": {"name": "number"}
    }
  ],
  "createdAt": "2024-01-15T10:30:00.000Z",
  "lastModifiedAt": "2024-01-15T11:00:00.000Z"
}
```

</div>
</details>

<details>
<summary>updateProductTypeByKey</summary>

<div>

Apply update actions to a product type identified by its user-defined key using version-based optimistic locking.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The `key` of the Project |
| `key` | <code>string</code> | Yes | User-defined unique identifier of the product type |
| `payload` | <code>ProductTypeUpdate</code> | Yes | Version and update actions to apply to the product type identified by key |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | A field to expand; reference fields can be expanded to include the referenced resource inline |

**Returns:** `ProductType|error`

**Sample code:**

```ballerina
customizedata:ProductType updated = check client->updateProductTypeByKey("my-project", "shoe", {
    version: 1,
    actions: [
        {
            action: "addAttributeDefinition",
            "attribute": {
                name: "size",
                label: {"en": "Size"},
                isRequired: false,
                'type: {name: "number"}
            }
        }
    ]
});
```

**Sample response:**

```json
{
  "id": "a3c18e0d-2b4f-4d12-9e1f-7f6e9c8b5a3d",
  "version": 2,
  "key": "shoe",
  "name": "Shoe",
  "description": "Attributes shared by all shoes",
  "attributes": [
    {
      "name": "color",
      "label": {"en": "Color"},
      "isRequired": true,
      "isSearchable": false,
      "attributeConstraint": "None",
      "inputHint": "SingleLine",
      "level": "Variant",
      "type": {"name": "text"}
    },
    {
      "name": "size",
      "label": {"en": "Size"},
      "isRequired": false,
      "isSearchable": false,
      "attributeConstraint": "None",
      "inputHint": "SingleLine",
      "level": "Variant",
      "type": {"name": "number"}
    }
  ],
  "createdAt": "2024-01-15T10:30:00.000Z",
  "lastModifiedAt": "2024-01-15T11:00:00.000Z"
}
```

</div>
</details>

<details>
<summary>deleteProductTypeByKey</summary>

<div>

Delete a product type identified by its user-defined key; `version` is required for optimistic locking.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The `key` of the Project |
| `key` | <code>string</code> | Yes | User-defined unique identifier of the product type |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | A field to expand; reference fields can be expanded to include the referenced resource inline |
| `version` | <code>int</code> | Yes | Expected current version of the resource; the request fails with a concurrency error if it does not match |

**Returns:** `ProductType|error`

**Sample code:**

```ballerina
customizedata:ProductType deleted = check client->deleteProductTypeByKey(
    "my-project", "shoe", version = 2);
```

**Sample response:**

```json
{
  "id": "a3c18e0d-2b4f-4d12-9e1f-7f6e9c8b5a3d",
  "version": 2,
  "key": "shoe",
  "name": "Shoe",
  "description": "Attributes shared by all shoes",
  "attributes": [],
  "createdAt": "2024-01-15T10:30:00.000Z",
  "lastModifiedAt": "2024-01-15T11:00:00.000Z"
}
```

</div>
</details>

<details>
<summary>getProductTypeById</summary>

<div>

Retrieve a single product type by its system-generated ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The `key` of the Project |
| `id` | <code>string</code> | Yes | System-generated unique identifier of the product type |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | A field to expand; reference fields can be expanded to include the referenced resource inline |

**Returns:** `ProductType|error`

**Sample code:**

```ballerina
customizedata:ProductType productType = check client->getProductTypeById(
    "my-project", "a3c18e0d-2b4f-4d12-9e1f-7f6e9c8b5a3d");
```

**Sample response:**

```json
{
  "id": "a3c18e0d-2b4f-4d12-9e1f-7f6e9c8b5a3d",
  "version": 1,
  "key": "shoe",
  "name": "Shoe",
  "description": "Attributes shared by all shoes",
  "attributes": [
    {
      "name": "color",
      "label": {"en": "Color"},
      "isRequired": true,
      "isSearchable": false,
      "attributeConstraint": "None",
      "inputHint": "SingleLine",
      "level": "Variant",
      "type": {"name": "text"}
    }
  ],
  "createdAt": "2024-01-15T10:30:00.000Z",
  "lastModifiedAt": "2024-01-15T10:30:00.000Z"
}
```

</div>
</details>

<details>
<summary>updateProductTypeById</summary>

<div>

Apply update actions to a product type identified by its system-generated ID using version-based optimistic locking.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The `key` of the Project |
| `id` | <code>string</code> | Yes | System-generated unique identifier of the product type |
| `payload` | <code>ProductTypeUpdate</code> | Yes | Version and update actions to apply to the product type identified by ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | A field to expand; reference fields can be expanded to include the referenced resource inline |

**Returns:** `ProductType|error`

**Sample code:**

```ballerina
customizedata:ProductType updated = check client->updateProductTypeById(
    "my-project", "a3c18e0d-2b4f-4d12-9e1f-7f6e9c8b5a3d", {
    version: 1,
    actions: [
        {
            action: "addAttributeDefinition",
            "attribute": {
                name: "size",
                label: {"en": "Size"},
                isRequired: false,
                'type: {name: "number"}
            }
        }
    ]
});
```

**Sample response:**

```json
{
  "id": "a3c18e0d-2b4f-4d12-9e1f-7f6e9c8b5a3d",
  "version": 2,
  "key": "shoe",
  "name": "Shoe",
  "description": "Attributes shared by all shoes",
  "attributes": [
    {
      "name": "color",
      "label": {"en": "Color"},
      "isRequired": true,
      "isSearchable": false,
      "attributeConstraint": "None",
      "inputHint": "SingleLine",
      "level": "Variant",
      "type": {"name": "text"}
    },
    {
      "name": "size",
      "label": {"en": "Size"},
      "isRequired": false,
      "isSearchable": false,
      "attributeConstraint": "None",
      "inputHint": "SingleLine",
      "level": "Variant",
      "type": {"name": "number"}
    }
  ],
  "createdAt": "2024-01-15T10:30:00.000Z",
  "lastModifiedAt": "2024-01-15T11:00:00.000Z"
}
```

</div>
</details>

<details>
<summary>deleteProductTypeById</summary>

<div>

Delete a product type identified by its system-generated ID; `version` is required for optimistic locking.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The `key` of the Project |
| `id` | <code>string</code> | Yes | System-generated unique identifier of the product type |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | A field to expand; reference fields can be expanded to include the referenced resource inline |
| `version` | <code>int</code> | Yes | Expected current version of the resource; the request fails with a concurrency error if it does not match |

**Returns:** `ProductType|error`

**Sample code:**

```ballerina
customizedata:ProductType deleted = check client->deleteProductTypeById(
    "my-project", "a3c18e0d-2b4f-4d12-9e1f-7f6e9c8b5a3d", version = 2);
```

**Sample response:**

```json
{
  "id": "a3c18e0d-2b4f-4d12-9e1f-7f6e9c8b5a3d",
  "version": 2,
  "key": "shoe",
  "name": "Shoe",
  "description": "Attributes shared by all shoes",
  "attributes": [],
  "createdAt": "2024-01-15T10:30:00.000Z",
  "lastModifiedAt": "2024-01-15T11:00:00.000Z"
}
```

</div>
</details>

#### Custom Type Operations

<details>
<summary>listTypes</summary>

<div>

Query all custom types within a commercetools project, with optional filtering, sorting, and pagination.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The `key` of the Project |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | A field to expand; reference fields can be expanded to include the referenced resource inline |
| `offset` | <code>int</code> | No | Number of results to skip, used for pagination; defaults to 0, maximum 10000 |
| `withTotal` | <code>boolean</code> | No | If false, the total count is not calculated, which improves performance of paged queries; defaults to true |
| `limit` | <code>int</code> | No | Number of results to return per page; defaults to 20, maximum 500 |
| `where` | <code>string[]</code> | No | Query predicate to filter the results |
| `sort` | <code>string[]</code> | No | Sort expression; can be repeated to sort by several fields, for example `createdAt desc` |

**Returns:** `TypePagedQueryResponse|error`

**Sample code:**

```ballerina
customizedata:TypePagedQueryResponse response = check client->listTypes("my-project");
```

**Sample response:**

```json
{
  "count": 1,
  "total": 1,
  "offset": 0,
  "limit": 20,
  "results": [
    {
      "id": "b4d29f1e-3c5a-4e23-af20-8h7i0d1c6b4e",
      "version": 1,
      "key": "my-custom-type",
      "name": {"en": "My Custom Type"},
      "description": {"en": "A custom type for product prices"},
      "resourceTypeIds": ["product-price"],
      "fieldDefinitions": [
        {
          "name": "promotion-label",
          "label": {"en": "Promotion Label"},
          "required": false,
          "type": {"name": "String"},
          "inputHint": "SingleLine"
        }
      ],
      "createdAt": "2024-01-15T10:30:00.000Z",
      "lastModifiedAt": "2024-01-15T10:30:00.000Z"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createType</summary>

<div>

Create a new custom type that extends one or more commercetools resource types with additional fields.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The `key` of the Project |
| `payload` | <code>TypeDraft</code> | Yes | Type draft with key, name, resource type IDs and field definitions |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | A field to expand; reference fields can be expanded to include the referenced resource inline |

**Returns:** `Type|error`

**Sample code:**

```ballerina
customizedata:Type created = check client->createType("my-project", {
    'key: "my-custom-type",
    name: {"en": "My Custom Type"},
    resourceTypeIds: ["product-price"],
    fieldDefinitions: [
        {
            name: "promotion-label",
            label: {"en": "Promotion Label"},
            required: false,
            'type: {name: "String"},
            inputHint: "SingleLine"
        }
    ]
});
```

**Sample response:**

```json
{
  "id": "b4d29f1e-3c5a-4e23-af20-8h7i0d1c6b4e",
  "version": 1,
  "key": "my-custom-type",
  "name": {"en": "My Custom Type"},
  "resourceTypeIds": ["product-price"],
  "fieldDefinitions": [
    {
      "name": "promotion-label",
      "label": {"en": "Promotion Label"},
      "required": false,
      "type": {"name": "String"},
      "inputHint": "SingleLine"
    }
  ],
  "createdAt": "2024-01-15T10:30:00.000Z",
  "lastModifiedAt": "2024-01-15T10:30:00.000Z"
}
```

</div>
</details>

<details>
<summary>getTypeByKey</summary>

<div>

Retrieve a single custom type by its user-defined key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The `key` of the Project |
| `key` | <code>string</code> | Yes | User-defined unique identifier of the custom type |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | A field to expand; reference fields can be expanded to include the referenced resource inline |

**Returns:** `Type|error`

**Sample code:**

```ballerina
customizedata:Type customType = check client->getTypeByKey("my-project", "my-custom-type");
```

**Sample response:**

```json
{
  "id": "b4d29f1e-3c5a-4e23-af20-8h7i0d1c6b4e",
  "version": 1,
  "key": "my-custom-type",
  "name": {"en": "My Custom Type"},
  "description": {"en": "A custom type for product prices"},
  "resourceTypeIds": ["product-price"],
  "fieldDefinitions": [
    {
      "name": "promotion-label",
      "label": {"en": "Promotion Label"},
      "required": false,
      "type": {"name": "String"},
      "inputHint": "SingleLine"
    }
  ],
  "createdAt": "2024-01-15T10:30:00.000Z",
  "lastModifiedAt": "2024-01-15T10:30:00.000Z"
}
```

</div>
</details>

<details>
<summary>updateTypeByKey</summary>

<div>

Apply update actions to a custom type identified by its user-defined key using version-based optimistic locking.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The `key` of the Project |
| `key` | <code>string</code> | Yes | User-defined unique identifier of the custom type |
| `payload` | <code>TypeUpdate</code> | Yes | Version and update actions to apply to the type identified by key |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | A field to expand; reference fields can be expanded to include the referenced resource inline |

**Returns:** `Type|error`

**Sample code:**

```ballerina
customizedata:Type updated = check client->updateTypeByKey("my-project", "my-custom-type", {
    version: 1,
    actions: [
        {
            action: "addFieldDefinition",
            "fieldDefinition": {
                name: "discount-code",
                label: {"en": "Discount Code"},
                required: false,
                'type: {name: "String"},
                inputHint: "SingleLine"
            }
        }
    ]
});
```

**Sample response:**

```json
{
  "id": "b4d29f1e-3c5a-4e23-af20-8h7i0d1c6b4e",
  "version": 2,
  "key": "my-custom-type",
  "name": {"en": "My Custom Type"},
  "resourceTypeIds": ["product-price"],
  "fieldDefinitions": [
    {
      "name": "promotion-label",
      "label": {"en": "Promotion Label"},
      "required": false,
      "type": {"name": "String"},
      "inputHint": "SingleLine"
    },
    {
      "name": "discount-code",
      "label": {"en": "Discount Code"},
      "required": false,
      "type": {"name": "String"},
      "inputHint": "SingleLine"
    }
  ],
  "createdAt": "2024-01-15T10:30:00.000Z",
  "lastModifiedAt": "2024-01-15T11:00:00.000Z"
}
```

</div>
</details>

<details>
<summary>deleteTypeByKey</summary>

<div>

Delete a custom type identified by its user-defined key; `version` is required for optimistic locking.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The `key` of the Project |
| `key` | <code>string</code> | Yes | User-defined unique identifier of the custom type |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | A field to expand; reference fields can be expanded to include the referenced resource inline |
| `version` | <code>int</code> | Yes | Expected current version of the resource; the request fails with a concurrency error if it does not match |

**Returns:** `Type|error`

**Sample code:**

```ballerina
customizedata:Type deleted = check client->deleteTypeByKey("my-project", "my-custom-type", version = 2);
```

**Sample response:**

```json
{
  "id": "b4d29f1e-3c5a-4e23-af20-8h7i0d1c6b4e",
  "version": 2,
  "key": "my-custom-type",
  "name": {"en": "My Custom Type"},
  "resourceTypeIds": ["product-price"],
  "fieldDefinitions": [],
  "createdAt": "2024-01-15T10:30:00.000Z",
  "lastModifiedAt": "2024-01-15T11:00:00.000Z"
}
```

</div>
</details>

<details>
<summary>getTypeById</summary>

<div>

Retrieve a single custom type by its system-generated ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The `key` of the Project |
| `id` | <code>string</code> | Yes | System-generated unique identifier of the custom type |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | A field to expand; reference fields can be expanded to include the referenced resource inline |

**Returns:** `Type|error`

**Sample code:**

```ballerina
customizedata:Type customType = check client->getTypeById(
    "my-project", "b4d29f1e-3c5a-4e23-af20-8h7i0d1c6b4e");
```

**Sample response:**

```json
{
  "id": "b4d29f1e-3c5a-4e23-af20-8h7i0d1c6b4e",
  "version": 1,
  "key": "my-custom-type",
  "name": {"en": "My Custom Type"},
  "description": {"en": "A custom type for product prices"},
  "resourceTypeIds": ["product-price"],
  "fieldDefinitions": [
    {
      "name": "promotion-label",
      "label": {"en": "Promotion Label"},
      "required": false,
      "type": {"name": "String"},
      "inputHint": "SingleLine"
    }
  ],
  "createdAt": "2024-01-15T10:30:00.000Z",
  "lastModifiedAt": "2024-01-15T10:30:00.000Z"
}
```

</div>
</details>

<details>
<summary>updateTypeById</summary>

<div>

Apply update actions to a custom type identified by its system-generated ID using version-based optimistic locking.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The `key` of the Project |
| `id` | <code>string</code> | Yes | System-generated unique identifier of the custom type |
| `payload` | <code>TypeUpdate</code> | Yes | Version and update actions to apply to the type identified by ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | A field to expand; reference fields can be expanded to include the referenced resource inline |

**Returns:** `Type|error`

**Sample code:**

```ballerina
customizedata:Type updated = check client->updateTypeById(
    "my-project", "b4d29f1e-3c5a-4e23-af20-8h7i0d1c6b4e", {
    version: 1,
    actions: [
        {
            action: "addFieldDefinition",
            "fieldDefinition": {
                name: "discount-code",
                label: {"en": "Discount Code"},
                required: false,
                'type: {name: "String"},
                inputHint: "SingleLine"
            }
        }
    ]
});
```

**Sample response:**

```json
{
  "id": "b4d29f1e-3c5a-4e23-af20-8h7i0d1c6b4e",
  "version": 2,
  "key": "my-custom-type",
  "name": {"en": "My Custom Type"},
  "resourceTypeIds": ["product-price"],
  "fieldDefinitions": [
    {
      "name": "promotion-label",
      "label": {"en": "Promotion Label"},
      "required": false,
      "type": {"name": "String"},
      "inputHint": "SingleLine"
    },
    {
      "name": "discount-code",
      "label": {"en": "Discount Code"},
      "required": false,
      "type": {"name": "String"},
      "inputHint": "SingleLine"
    }
  ],
  "createdAt": "2024-01-15T10:30:00.000Z",
  "lastModifiedAt": "2024-01-15T11:00:00.000Z"
}
```

</div>
</details>

<details>
<summary>deleteTypeById</summary>

<div>

Delete a custom type identified by its system-generated ID; `version` is required for optimistic locking.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The `key` of the Project |
| `id` | <code>string</code> | Yes | System-generated unique identifier of the custom type |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `expand` | <code>string[]</code> | No | A field to expand; reference fields can be expanded to include the referenced resource inline |
| `version` | <code>int</code> | Yes | Expected current version of the resource; the request fails with a concurrency error if it does not match |

**Returns:** `Type|error`

**Sample code:**

```ballerina
customizedata:Type deleted = check client->deleteTypeById(
    "my-project", "b4d29f1e-3c5a-4e23-af20-8h7i0d1c6b4e", version = 2);
```

**Sample response:**

```json
{
  "id": "b4d29f1e-3c5a-4e23-af20-8h7i0d1c6b4e",
  "version": 2,
  "key": "my-custom-type",
  "name": {"en": "My Custom Type"},
  "resourceTypeIds": ["product-price"],
  "fieldDefinitions": [],
  "createdAt": "2024-01-15T10:30:00.000Z",
  "lastModifiedAt": "2024-01-15T11:00:00.000Z"
}
```

</div>
</details>