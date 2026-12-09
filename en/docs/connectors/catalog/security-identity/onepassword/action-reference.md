---
connector: true
connector_name: "onepassword"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The 1Password connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Interact with the 1Password Connect REST API for vault, item, file, activity, health, and metrics operations |

---

## Client

The `Client` connects to a 1Password Connect server and provides operations to manage vaults, items, files, API activity, and server health.

### Configuration

`ConnectionConfig`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:BearerTokenConfig</code> | Required | Configurations related to client authentication |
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
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality which provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding on the client side; `nil` values are treated as optional and absent fields as `nilable` types |

### Initializing the client

```ballerina
import ballerinax/onepassword;

configurable string connectServerUrl = ?;
configurable string connectToken = ?;

onepassword:Client onePassword = check new ({auth: {token: connectToken}}, connectServerUrl);
```

### Operations

#### API Activity

<details>
<summary>listApiActivity</summary>

<div>

Retrieves a paginated list of API requests that have been made against the Connect server, including the action performed, the resource accessed, the actor, and whether the request was allowed or denied.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `offset` | <code>int</code> | No | How far into the collection of API events the response should start (default: `0`) |
| `limit` | <code>int</code> | No | How many API events should be retrieved in a single request (default: `50`) |

**Returns:** `APIRequest[]|error`

**Sample code:**

```ballerina
onepassword:APIRequest[] activity = check onePassword->listApiActivity('limit = 20, offset = 0);
```

**Sample response:**

```json
[
  {
    "requestId": "01gwzb1z7e9n7trfbp7ajxyz01",
    "timestamp": "2024-01-15T12:00:00Z",
    "action": "READ",
    "result": "SUCCESS",
    "actor": {
      "id": "01gwzb1z7e9n7trfbp7ajxyz02",
      "account": "ACCOUNT123",
      "jti": "token-jwt-id-abc",
      "userAgent": "1Password Connect SDK v1.7.0",
      "requestIp": "192.168.1.10"
    },
    "resource": {
      "type": "ITEM",
      "vault": {"id": "01gwzb1z7e9n7trfbp7ajxyz03"},
      "item": {"id": "01gwzb1z7e9n7trfbp7ajxyz04"},
      "itemVersion": 2
    }
  }
]
```

</div>
</details>

#### Vault Management

<details>
<summary>listVaults</summary>

<div>

Returns all vaults visible to the token used to authenticate. Results can optionally be filtered by vault name using a SCIM `eq` filter expression.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `filter` | <code>string</code> | No | Filter the vault collection based on vault name using SCIM eq filter (e.g. `name eq "Personal"`) |

**Returns:** `Vault[]|error`

**Sample code:**

```ballerina
onepassword:Vault[] vaults = check onePassword->listVaults(filter = "name eq \"Personal\"");
```

**Sample response:**

```json
[
  {
    "id": "01gwzb1z7e9n7trfbp7ajxyz01",
    "name": "Personal",
    "description": "My personal vault",
    "type": "USER_CREATED",
    "attributeVersion": 1,
    "contentVersion": 42,
    "items": 10,
    "createdAt": "2024-01-01T00:00:00Z",
    "updatedAt": "2024-01-15T12:00:00Z"
  }
]
```

</div>
</details>

<details>
<summary>getVault</summary>

<div>

Retrieves details and metadata for a specific vault identified by its UUID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `vaultUuid` | <code>string</code> | Yes | The UUID of the vault to fetch |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Vault|error`

**Sample code:**

```ballerina
onepassword:Vault vault = check onePassword->getVault("01gwzb1z7e9n7trfbp7ajxyz01");
```

**Sample response:**

```json
{
  "id": "01gwzb1z7e9n7trfbp7ajxyz01",
  "name": "Personal",
  "description": "My personal vault",
  "type": "USER_CREATED",
  "attributeVersion": 1,
  "contentVersion": 42,
  "items": 10,
  "createdAt": "2024-01-01T00:00:00Z",
  "updatedAt": "2024-01-15T12:00:00Z"
}
```

</div>
</details>

#### Item Management

<details>
<summary>listItems</summary>

<div>

Returns all items stored in the specified vault. Results can optionally be filtered by item title using a SCIM `eq` filter expression.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `vaultUuid` | <code>string</code> | Yes | The UUID of the vault to fetch items from |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `filter` | <code>string</code> | No | Filter the item collection based on item name using SCIM eq filter (e.g. `title eq "My Login"`) |

**Returns:** `Item[]|error`

**Sample code:**

```ballerina
onepassword:Item[] items = check onePassword->listItems("01gwzb1z7e9n7trfbp7ajxyz01", filter = "title eq \"My Login\"");
```

**Sample response:**

```json
[
  {
    "id": "01gwzb1z7e9n7trfbp7ajxyz05",
    "title": "My Login",
    "category": "LOGIN",
    "vault": {"id": "01gwzb1z7e9n7trfbp7ajxyz01"},
    "favorite": false,
    "version": 1,
    "urls": [{"href": "https://example.com", "primary": true}],
    "createdAt": "2024-01-10T08:00:00Z",
    "updatedAt": "2024-01-15T12:00:00Z"
  }
]
```

</div>
</details>

<details>
<summary>createItem</summary>

<div>

Creates a new item in the specified vault. The item payload must include a category, vault reference, and any desired fields, sections, and URLs. Password fields with `generate: true` will have a secure value generated by the server.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `vaultUuid` | <code>string</code> | Yes | The UUID of the vault to create an item in |
| `payload` | <code>FullItem</code> | Yes | The item to create, including its fields, sections, and URLs |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `FullItem|error`

**Sample code:**

```ballerina
onepassword:FullItem created = check onePassword->createItem("01gwzb1z7e9n7trfbp7ajxyz01", {
    title: "My Login",
    category: "LOGIN",
    vault: {id: "01gwzb1z7e9n7trfbp7ajxyz01"},
    fields: [
        {id: "username", 'type: "STRING", purpose: "USERNAME", value: "user@example.com"},
        {id: "password", 'type: "CONCEALED", purpose: "PASSWORD", generate: true}
    ]
});
```

**Sample response:**

```json
{
  "id": "01gwzb1z7e9n7trfbp7ajxyz05",
  "title": "My Login",
  "category": "LOGIN",
  "vault": {"id": "01gwzb1z7e9n7trfbp7ajxyz01"},
  "favorite": false,
  "version": 1,
  "fields": [
    {"id": "username", "type": "STRING", "purpose": "USERNAME", "value": "user@example.com"},
    {"id": "password", "type": "CONCEALED", "purpose": "PASSWORD", "value": "G3n3r@tedP@ss!"}
  ],
  "createdAt": "2024-01-15T12:00:00Z",
  "updatedAt": "2024-01-15T12:00:00Z"
}
```

</div>
</details>

<details>
<summary>getItem</summary>

<div>

Retrieves the full details of a specific item, including its fields, sections, URLs, and attached files, by vault UUID and item UUID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `vaultUuid` | <code>string</code> | Yes | The UUID of the vault to fetch the item from |
| `itemUuid` | <code>string</code> | Yes | The UUID of the item to fetch |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `FullItem|error`

**Sample code:**

```ballerina
onepassword:FullItem item = check onePassword->getItem("01gwzb1z7e9n7trfbp7ajxyz01", "01gwzb1z7e9n7trfbp7ajxyz05");
```

**Sample response:**

```json
{
  "id": "01gwzb1z7e9n7trfbp7ajxyz05",
  "title": "My Login",
  "category": "LOGIN",
  "vault": {"id": "01gwzb1z7e9n7trfbp7ajxyz01"},
  "favorite": false,
  "version": 1,
  "fields": [
    {"id": "username", "type": "STRING", "purpose": "USERNAME", "value": "user@example.com"},
    {"id": "password", "type": "CONCEALED", "purpose": "PASSWORD", "value": "s3cr3t!"}
  ],
  "urls": [{"href": "https://example.com", "primary": true}],
  "createdAt": "2024-01-10T08:00:00Z",
  "updatedAt": "2024-01-15T12:00:00Z"
}
```

</div>
</details>

<details>
<summary>updateItem</summary>

<div>

Replaces an existing item in its entirety with the provided payload. All fields, sections, and URLs in the stored item are overwritten by the values in the request body.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `vaultUuid` | <code>string</code> | Yes | The UUID of the item's vault |
| `itemUuid` | <code>string</code> | Yes | The UUID of the item to update |
| `payload` | <code>FullItem</code> | Yes | The complete item to store in place of the existing one |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `FullItem|error`

**Sample code:**

```ballerina
onepassword:FullItem updated = check onePassword->updateItem("01gwzb1z7e9n7trfbp7ajxyz01", "01gwzb1z7e9n7trfbp7ajxyz05", {
    title: "Updated Login",
    category: "LOGIN",
    vault: {id: "01gwzb1z7e9n7trfbp7ajxyz01"},
    fields: [
        {id: "username", 'type: "STRING", purpose: "USERNAME", value: "newuser@example.com"},
        {id: "password", 'type: "CONCEALED", purpose: "PASSWORD", value: "N3wP@ss!"}
    ]
});
```

**Sample response:**

```json
{
  "id": "01gwzb1z7e9n7trfbp7ajxyz05",
  "title": "Updated Login",
  "category": "LOGIN",
  "vault": {"id": "01gwzb1z7e9n7trfbp7ajxyz01"},
  "favorite": false,
  "version": 2,
  "fields": [
    {"id": "username", "type": "STRING", "purpose": "USERNAME", "value": "newuser@example.com"},
    {"id": "password", "type": "CONCEALED", "purpose": "PASSWORD", "value": "N3wP@ss!"}
  ],
  "createdAt": "2024-01-10T08:00:00Z",
  "updatedAt": "2024-01-16T09:00:00Z"
}
```

</div>
</details>

<details>
<summary>deleteItem</summary>

<div>

Permanently deletes the specified item from the vault. This operation cannot be undone.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `vaultUuid` | <code>string</code> | Yes | The UUID of the vault the item is in |
| `itemUuid` | <code>string</code> | Yes | The UUID of the item to delete |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check onePassword->deleteItem("01gwzb1z7e9n7trfbp7ajxyz01", "01gwzb1z7e9n7trfbp7ajxyz05");
```

</div>
</details>

<details>
<summary>patchItem</summary>

<div>

Applies a list of RFC 6902 JSON Patch operations to a specific item, allowing partial updates to item attributes, fields, and field attributes. If no patch operations are provided, the item is returned unmodified.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `vaultUuid` | <code>string</code> | Yes | The UUID of the vault the item is in |
| `itemUuid` | <code>string</code> | Yes | The UUID of the item to update |
| `payload` | <code>PatchItemRequest</code> | Yes | The list of patch operations to apply to the item |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `FullItem|error`

**Sample code:**

```ballerina
onepassword:FullItem patched = check onePassword->patchItem("01gwzb1z7e9n7trfbp7ajxyz01", "01gwzb1z7e9n7trfbp7ajxyz05", [
    {op: "replace", path: "/title", value: "Renamed Login"}
]);
```

**Sample response:**

```json
{
  "id": "01gwzb1z7e9n7trfbp7ajxyz05",
  "title": "Renamed Login",
  "category": "LOGIN",
  "vault": {"id": "01gwzb1z7e9n7trfbp7ajxyz01"},
  "favorite": false,
  "version": 3,
  "fields": [
    {"id": "username", "type": "STRING", "purpose": "USERNAME", "value": "user@example.com"},
    {"id": "password", "type": "CONCEALED", "purpose": "PASSWORD", "value": "s3cr3t!"}
  ],
  "createdAt": "2024-01-10T08:00:00Z",
  "updatedAt": "2024-01-17T10:00:00Z"
}
```

</div>
</details>

#### File Operations

<details>
<summary>listItemFiles</summary>

<div>

Returns all files attached to the specified item. Setting `inlineFiles` to `true` causes the server to include base64-encoded file contents in the response for files that do not exceed the server's maximum inline file size.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `vaultUuid` | <code>string</code> | Yes | The UUID of the vault to fetch items from |
| `itemUuid` | <code>string</code> | Yes | The UUID of the item to fetch files from |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `inlineFiles` | <code>boolean</code> | No | Tells server to return the base64-encoded file contents in the response |

**Returns:** `File[]|error`

**Sample code:**

```ballerina
onepassword:File[] files = check onePassword->listItemFiles("01gwzb1z7e9n7trfbp7ajxyz01", "01gwzb1z7e9n7trfbp7ajxyz05");
```

**Sample response:**

```json
[
  {
    "id": "01gwzb1z7e9n7trfbp7ajxyz10",
    "name": "certificate.pem",
    "size": 2048,
    "content_path": "/v1/vaults/01gwzb1z7e9n7trfbp7ajxyz01/items/01gwzb1z7e9n7trfbp7ajxyz05/files/01gwzb1z7e9n7trfbp7ajxyz10/content"
  }
]
```

</div>
</details>

<details>
<summary>getItemFile</summary>

<div>

Retrieves the metadata for a specific file attached to an item. Setting `inlineFiles` to `true` includes the base64-encoded file content in the response if the file does not exceed the server's maximum inline file size.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `vaultUuid` | <code>string</code> | Yes | The UUID of the vault to fetch the item from |
| `itemUuid` | <code>string</code> | Yes | The UUID of the item to fetch the file from |
| `fileUuid` | <code>string</code> | Yes | The UUID of the file to fetch |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `inlineFiles` | <code>boolean</code> | No | Tells server to return the base64-encoded file contents in the response |

**Returns:** `File|error`

**Sample code:**

```ballerina
onepassword:File fileDetails = check onePassword->getItemFile(
    "01gwzb1z7e9n7trfbp7ajxyz01",
    "01gwzb1z7e9n7trfbp7ajxyz05",
    "01gwzb1z7e9n7trfbp7ajxyz10"
);
```

**Sample response:**

```json
{
  "id": "01gwzb1z7e9n7trfbp7ajxyz10",
  "name": "certificate.pem",
  "size": 2048,
  "content_path": "/v1/vaults/01gwzb1z7e9n7trfbp7ajxyz01/items/01gwzb1z7e9n7trfbp7ajxyz05/files/01gwzb1z7e9n7trfbp7ajxyz10/content",
  "section": {"id": "section_01"}
}
```

</div>
</details>

<details>
<summary>downloadItemFile</summary>

<div>

Downloads the raw binary content of a specific file attached to an item, returned as a byte array.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `vaultUuid` | <code>string</code> | Yes | The UUID of the vault the item is in |
| `itemUuid` | <code>string</code> | Yes | The UUID of the item the file is in |
| `fileUuid` | <code>string</code> | Yes | UUID of the file to get content from |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] content = check onePassword->downloadItemFile(
    "01gwzb1z7e9n7trfbp7ajxyz01",
    "01gwzb1z7e9n7trfbp7ajxyz05",
    "01gwzb1z7e9n7trfbp7ajxyz10"
);
```

**Sample response:**

```json
[80, 75, 3, 4, 20, 0, 0, 0, 8, 0]
```

</div>
</details>

#### Server Health and Metrics

<details>
<summary>getHeartbeat</summary>

<div>

Pings the Connect server to confirm it is alive and reachable. Returns a plain string response (typically `.`) when the server is healthy.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `string|error`

**Sample code:**

```ballerina
string heartbeat = check onePassword->getHeartbeat();
```

**Sample response:**

```json
"."
```

</div>
</details>

<details>
<summary>getServerHealth</summary>

<div>

Returns the current health state of the Connect server and all its registered service dependencies, including their status and a human-readable message.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ServerHealth|error`

**Sample code:**

```ballerina
onepassword:ServerHealth health = check onePassword->getServerHealth();
```

**Sample response:**

```json
{
  "name": "1Password Connect",
  "version": "1.7.1",
  "dependencies": [
    {
      "service": "1Password.com",
      "status": "ACTIVE",
      "message": "Connected"
    },
    {
      "service": "local-storage",
      "status": "ACTIVE",
      "message": "OK"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getPrometheusMetrics</summary>

<div>

Queries the Connect server for its exposed Prometheus metrics, returned as a plain text string in the standard Prometheus exposition format.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `string|error`

**Sample code:**

```ballerina
string metrics = check onePassword->getPrometheusMetrics();
```

**Sample response:**

```json
"# HELP op_connect_requests_total Total number of requests processed\n# TYPE op_connect_requests_total counter\nop_connect_requests_total{action=\"READ\",result=\"SUCCESS\"} 42\n"
```

</div>
</details>