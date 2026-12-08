---
connector: true
connector_name: "weaviate"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Weaviate connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Interact with the full Weaviate REST API v1 — manage collections, objects, search, tenants, users, roles, backups, exports, replication, aliases, namespaces, and cluster operations |

---

## Client

The `weaviate:Client` connects to the Weaviate REST API v1 and provides operations to manage collections, objects, search indexes, tenants, users, roles, backups, exports, replication, and cluster administration.

### Configuration

`ConnectionConfig`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:BearerTokenConfig</code> | Required | Authentication configuration containing the Weaviate API key as a bearer token |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | Maximum time to wait (in seconds) for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting `forwarded`/`x-forwarded` header |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Configurations associated with redirection |
| `poolConfig` | <code>http:PoolConfiguration</code> | Optional | Configurations associated with request pooling |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching related configurations |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Specifies the way of handling the `accept-encoding` header |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | Optional | Configurations associated with the behaviour of the Circuit Breaker |
| `retryConfig` | <code>http:RetryConfig</code> | Optional | Configurations associated with retrying |
| `cookieConfig` | <code>http:CookieConfig</code> | Optional | Configurations associated with cookies |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | <code>&#123;&#125;</code> | Configurations associated with inbound response size limits |
| `secureSocket` | <code>http:ClientSecureSocket</code> | Optional | SSL/TLS-related options |
| `proxy` | <code>http:ProxyConfig</code> | Optional | Proxy server related options |
| `socketConfig` | <code>http:ClientSocketConfig</code> | <code>&#123;&#125;</code> | Provides settings related to client socket configuration |
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding on the client side; `nil` values are treated as optional and absent fields as `nilable` types |

### Initializing the client

```ballerina
import ballerinax/weaviate;

weaviate:ConnectionConfig config = {
    auth: {token: "<WEAVIATE_API_KEY>"}
};
weaviate:Client client = check new (config, "https://<your-instance>.weaviate.network/v1");
```

### Operations

#### Health & Discovery

<details>
<summary>listEndpoints</summary>

<div>

Lists all available REST endpoints exposed by this Weaviate instance.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `EndpointListResponse|error`

**Sample code:**

```ballerina
weaviate:EndpointListResponse result = check client->listEndpoints();
```

**Sample response:**

```json
{
  "links": [
    {"href": "/v1/schema", "rel": "schema"},
    {"href": "/v1/objects", "rel": "objects"}
  ]
}
```

</div>
</details>

<details>
<summary>checkLiveness</summary>

<div>

Checks whether the Weaviate application is alive and responding to HTTP requests.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->checkLiveness();
```

</div>
</details>

<details>
<summary>checkReadiness</summary>

<div>

Checks whether the Weaviate application is ready to serve traffic.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->checkReadiness();
```

</div>
</details>

<details>
<summary>getOidcConfiguration</summary>

<div>

Returns the OIDC configuration details for this Weaviate instance.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `OidcConfiguration|error`

**Sample code:**

```ballerina
weaviate:OidcConfiguration result = check client->getOidcConfiguration();
```

**Sample response:**

```json
{
  "href": "https://accounts.example.com/.well-known/openid-configuration",
  "clientId": "weaviate"
}
```

</div>
</details>

<details>
<summary>getInstanceMeta</summary>

<div>

Returns metadata about the current Weaviate instance including the server version, hostname, and loaded modules.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Meta|error`

**Sample code:**

```ballerina
weaviate:Meta result = check client->getInstanceMeta();
```

**Sample response:**

```json
{
  "hostname": "https://my-instance.weaviate.network",
  "version": "1.25.0",
  "grpcMaxMessageSize": 10485760,
  "modules": {}
}
```

</div>
</details>

#### Collections

<details>
<summary>listCollections</summary>

<div>

Returns all collection (class) definitions currently stored in the Weaviate schema.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListCollectionsHeaders</code> | No | Headers to be sent with the request |

**Returns:** `Schema|error`

**Sample code:**

```ballerina
weaviate:Schema result = check client->listCollections();
```

**Sample response:**

```json
{
  "classes": [
    {
      "class": "Article",
      "description": "News articles",
      "vectorizer": "none",
      "properties": [
        {"name": "title", "dataType": ["text"]}
      ]
    }
  ]
}
```

</div>
</details>

<details>
<summary>createCollection</summary>

<div>

Creates a new collection (class) in the Weaviate schema with the specified definition, including vectorizer, properties, and index configuration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Collection</code> | Yes | The definition of the collection (class) to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Collection|error`

**Sample code:**

```ballerina
weaviate:Collection result = check client->createCollection({
    'class: "Article",
    description: "News articles",
    vectorizer: "none",
    properties: [
        {name: "title", dataType: ["text"], description: "Article title"},
        {name: "wordCount", dataType: ["int"], description: "Number of words"}
    ]
});
```

**Sample response:**

```json
{
  "class": "Article",
  "description": "News articles",
  "vectorizer": "none",
  "properties": [
    {"name": "title", "dataType": ["text"], "description": "Article title"},
    {"name": "wordCount", "dataType": ["int"], "description": "Number of words"}
  ]
}
```

</div>
</details>

<details>
<summary>getCollection</summary>

<div>

Returns the definition of a single collection (class) by its name.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | The name of the collection (class) to retrieve |
| `headers` | <code>GetCollectionHeaders</code> | No | Headers to be sent with the request |

**Returns:** `Collection|error`

**Sample code:**

```ballerina
weaviate:Collection result = check client->getCollection("Article");
```

**Sample response:**

```json
{
  "class": "Article",
  "description": "News articles",
  "vectorizer": "none",
  "properties": [
    {"name": "title", "dataType": ["text"]}
  ]
}
```

</div>
</details>

<details>
<summary>updateCollection</summary>

<div>

Updates the definition (settings) of an existing collection (class). Modifiable fields include description, inverted index config, and replication factor.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | The name of the collection (class) to update |
| `payload` | <code>Collection</code> | Yes | The updated collection definition containing the settings to modify |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Collection|error`

**Sample code:**

```ballerina
weaviate:Collection result = check client->updateCollection("Article", {
    'class: "Article",
    description: "Updated description"
});
```

**Sample response:**

```json
{
  "class": "Article",
  "description": "Updated description",
  "vectorizer": "none"
}
```

</div>
</details>

<details>
<summary>deleteCollection</summary>

<div>

Deletes a collection (class) and all associated data permanently.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | The name of the collection (class) to delete |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteCollection("Article");
```

</div>
</details>

<details>
<summary>addCollectionProperty</summary>

<div>

Adds a new property to an existing collection (class).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | The name of the collection (class) to add the property to |
| `payload` | <code>Property</code> | Yes | The definition of the property to add |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Property|error`

**Sample code:**

```ballerina
weaviate:Property result = check client->addCollectionProperty("Article", {
    name: "category",
    dataType: ["text"],
    description: "Editorial category of the article"
});
```

**Sample response:**

```json
{
  "name": "category",
  "dataType": ["text"],
  "description": "Editorial category of the article"
}
```

</div>
</details>

<details>
<summary>getCollectionIndexes</summary>

<div>

Returns the index status for all properties of a collection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | The name of the collection whose index status to retrieve |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `IndexStatusResponse|error`

**Sample code:**

```ballerina
weaviate:IndexStatusResponse result = check client->getCollectionIndexes("Article");
```

**Sample response:**

```json
{
  "properties": [
    {"name": "title", "filterable": "ready", "searchable": "ready", "rangeFilters": "not_enabled"}
  ]
}
```

</div>
</details>

<details>
<summary>upsertPropertyIndex</summary>

<div>

Declaratively creates or migrates a property's inverted index to the specified configuration. Use `rangeable` as an alias for `rangeFilters` on the write path.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | The name of the collection containing the property |
| `propertyName` | <code>string</code> | Yes | The name of the property whose inverted index should be upserted |
| `indexName` | <code>"filterable"&#124;"searchable"&#124;"rangeFilters"&#124;"rangeable"</code> | Yes | The inverted index type to upsert |
| `payload` | <code>IndexUpsertRequest</code> | Yes | Index configuration to create or migrate on the property |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*UpsertPropertyIndexQueries</code> | No | Queries to be sent with the request |

**Returns:** `IndexUpdateResponse|error`

**Sample code:**

```ballerina
weaviate:IndexUpdateResponse result = check client->upsertPropertyIndex("Article", "title", "searchable", {});
```

**Sample response:**

```json
{
  "status": "STARTED",
  "taskId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
}
```

</div>
</details>

<details>
<summary>deletePropertyIndex</summary>

<div>

Deletes a property's inverted index of the specified type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | The name of the collection containing the property |
| `propertyName` | <code>string</code> | Yes | The name of the property whose inverted index should be deleted |
| `indexName` | <code>"filterable"&#124;"searchable"&#124;"rangeFilters"&#124;"rangeable"</code> | Yes | The name of the inverted index to delete |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deletePropertyIndex("Article", "title", "rangeFilters");
```

</div>
</details>

<details>
<summary>rebuildPropertyIndex</summary>

<div>

Submits a task to rebuild a property's inverted index with its current (unchanged) configuration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | The name of the collection containing the property |
| `propertyName` | <code>string</code> | Yes | The name of the property whose inverted index should be rebuilt |
| `indexName` | <code>"filterable"&#124;"searchable"&#124;"rangeFilters"&#124;"rangeable"</code> | Yes | The inverted index type to rebuild |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*RebuildPropertyIndexQueries</code> | No | Queries to be sent with the request |

**Returns:** `IndexUpdateResponse|error`

**Sample code:**

```ballerina
weaviate:IndexUpdateResponse result = check client->rebuildPropertyIndex("Article", "title", "filterable");
```

**Sample response:**

```json
{
  "status": "STARTED",
  "taskId": "b2c3d4e5-f6a7-8901-bcde-f12345678901"
}
```

</div>
</details>

<details>
<summary>cancelPropertyReindex</summary>

<div>

Cancels an in-flight reindex task on a property's inverted index. Returns `{"status":"CANCELLED","taskId":...}` when a running task is cancelled or `{"status":"NO_OP"}` if there was nothing to cancel.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | The name of the collection containing the property |
| `propertyName` | <code>string</code> | Yes | The name of the property whose reindex task should be cancelled |
| `indexName` | <code>"filterable"&#124;"searchable"&#124;"rangeFilters"&#124;"rangeable"</code> | Yes | The inverted index type whose in-flight task should be cancelled |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `IndexUpdateResponse|error`

**Sample code:**

```ballerina
weaviate:IndexUpdateResponse result = check client->cancelPropertyReindex("Article", "title", "filterable");
```

**Sample response:**

```json
{
  "status": "CANCELLED",
  "taskId": "b2c3d4e5-f6a7-8901-bcde-f12345678901"
}
```

</div>
</details>

<details>
<summary>tokenizePropertyText</summary>

<div>

Tokenizes text using the tokenization configuration of a specific collection property.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | The name of the collection containing the property |
| `propertyName` | <code>string</code> | Yes | The name of the property whose tokenization configuration should be used |
| `payload` | <code>PropertyTokenizeRequest</code> | Yes | Text to tokenize using the property's tokenization settings |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `TokenizeResponse|error`

**Sample code:**

```ballerina
weaviate:TokenizeResponse result = check client->tokenizePropertyText("Article", "title", {text: "Open source vector databases"});
```

**Sample response:**

```json
{
  "tokens": ["open", "source", "vector", "databases"]
}
```

</div>
</details>

<details>
<summary>deleteVectorIndex</summary>

<div>

Deletes a named vector index from a collection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | The name of the collection containing the vector index |
| `vectorIndexName` | <code>string</code> | Yes | The name of the vector index to delete |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteVectorIndex("Article", "default");
```

</div>
</details>

<details>
<summary>listCollectionShards</summary>

<div>

Returns the status of all shards belonging to the specified collection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | The name of the collection whose shards to query |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*ListCollectionShardsQueries</code> | No | Queries to be sent with the request |

**Returns:** `ShardStatusList|error`

**Sample code:**

```ballerina
weaviate:ShardStatusList result = check client->listCollectionShards("Article");
```

**Sample response:**

```json
[
  {"name": "0d2QkKNYLhzb", "status": "READY", "vectorQueueSize": 0}
]
```

</div>
</details>

<details>
<summary>updateShardStatus</summary>

<div>

Updates the status of a specific shard in a collection (e.g., set to `READONLY` or `READY`).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | The name of the collection containing the shard |
| `shardName` | <code>string</code> | Yes | The name of the shard to update |
| `payload` | <code>ShardStatus</code> | Yes | The shard status object containing the desired new status |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ShardStatus|error`

**Sample code:**

```ballerina
weaviate:ShardStatus result = check client->updateShardStatus("Article", "0d2QkKNYLhzb", {status: "READONLY"});
```

**Sample response:**

```json
{
  "status": "READONLY"
}
```

</div>
</details>

#### Objects

<details>
<summary>listObjects</summary>

<div>

Returns a paginated list of objects across all collections or filtered to a specific collection when the `class` query parameter is provided.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*ListObjectsQueries</code> | No | Queries to be sent with the request (supports `class`, `limit`, `offset`, `after`, `include`) |

**Returns:** `ObjectsListResponse|error`

**Sample code:**

```ballerina
weaviate:ObjectsListResponse result = check client->listObjects(queries = {'class: "Article"});
```

**Sample response:**

```json
{
  "objects": [
    {
      "id": "a3b4c5d6-e7f8-9012-abcd-ef1234567890",
      "class": "Article",
      "properties": {"title": "Vector databases explained", "wordCount": 1200}
    }
  ],
  "totalResults": 1
}
```

</div>
</details>

<details>
<summary>createObject</summary>

<div>

Creates a single object in Weaviate, optionally with a pre-computed vector.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>WeaviateObject</code> | Yes | The object to be created |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*CreateObjectQueries</code> | No | Queries to be sent with the request |

**Returns:** `WeaviateObject|error`

**Sample code:**

```ballerina
weaviate:WeaviateObject result = check client->createObject({
    'class: "Article",
    properties: {"title": "Vector databases explained", "wordCount": 1200}
});
```

**Sample response:**

```json
{
  "id": "a3b4c5d6-e7f8-9012-abcd-ef1234567890",
  "class": "Article",
  "properties": {"title": "Vector databases explained", "wordCount": 1200},
  "creationTimeUnix": 1700000000000
}
```

</div>
</details>

<details>
<summary>getCollectionObject</summary>

<div>

Returns a single object identified by its collection name and UUID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | Name of the collection (class) the object belongs to |
| `id` | <code>string</code> | Yes | Unique UUID of the object to be retrieved |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*GetCollectionObjectQueries</code> | No | Queries to be sent with the request (supports `include`, `consistency_level`, `tenant`, `node_name`) |

**Returns:** `WeaviateObject|error`

**Sample code:**

```ballerina
weaviate:WeaviateObject result = check client->getCollectionObject("Article", "a3b4c5d6-e7f8-9012-abcd-ef1234567890");
```

**Sample response:**

```json
{
  "id": "a3b4c5d6-e7f8-9012-abcd-ef1234567890",
  "class": "Article",
  "properties": {"title": "Vector databases explained", "wordCount": 1200},
  "creationTimeUnix": 1700000000000
}
```

</div>
</details>

<details>
<summary>replaceCollectionObject</summary>

<div>

Fully replaces (PUT) an existing object identified by its collection name and UUID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | Name of the collection (class) the object belongs to |
| `id` | <code>string</code> | Yes | Unique UUID of the object to be replaced |
| `payload` | <code>WeaviateObject</code> | Yes | The object definition to replace the existing object with |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*ReplaceCollectionObjectQueries</code> | No | Queries to be sent with the request |

**Returns:** `WeaviateObject|error`

**Sample code:**

```ballerina
weaviate:WeaviateObject result = check client->replaceCollectionObject("Article", "a3b4c5d6-e7f8-9012-abcd-ef1234567890", {
    'class: "Article",
    properties: {"title": "Updated title", "wordCount": 1500}
});
```

**Sample response:**

```json
{
  "id": "a3b4c5d6-e7f8-9012-abcd-ef1234567890",
  "class": "Article",
  "properties": {"title": "Updated title", "wordCount": 1500}
}
```

</div>
</details>

<details>
<summary>deleteCollectionObject</summary>

<div>

Deletes an object identified by its collection name and UUID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | Name of the collection (class) the object belongs to |
| `id` | <code>string</code> | Yes | Unique UUID of the object to be deleted |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*DeleteCollectionObjectQueries</code> | No | Queries to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteCollectionObject("Article", "a3b4c5d6-e7f8-9012-abcd-ef1234567890");
```

</div>
</details>

<details>
<summary>updateCollectionObject</summary>

<div>

Partially updates (PATCH) an object identified by its collection name and UUID using a JSON merge patch. Only the fields provided in the payload are modified.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | Name of the collection (class) the object belongs to |
| `id` | <code>string</code> | Yes | Unique UUID of the object to be patched |
| `payload` | <code>WeaviateObject</code> | Yes | RFC 7396-style JSON merge patch containing the fields to update |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*UpdateCollectionObjectQueries</code> | No | Queries to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->updateCollectionObject("Article", "a3b4c5d6-e7f8-9012-abcd-ef1234567890", {
    properties: {"wordCount": 1500}
});
```

</div>
</details>

<details>
<summary>checkCollectionObjectExists</summary>

<div>

Checks whether an object exists in a collection using a HEAD request. Returns an HTTP response with status 204 if it exists or 404 if it does not.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | Name of the collection (class) the object belongs to |
| `id` | <code>string</code> | Yes | Unique UUID of the object to check |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*CheckCollectionObjectExistsQueries</code> | No | Queries to be sent with the request (supports `consistency_level`, `tenant`) |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response result = check client->checkCollectionObjectExists("Article", "a3b4c5d6-e7f8-9012-abcd-ef1234567890");
```

**Sample response:**

```json
{}
```

</div>
</details>

<details>
<summary>validateObject</summary>

<div>

Validates an object definition against the schema without persisting it.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>WeaviateObject</code> | Yes | The object definition to validate |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->validateObject({
    'class: "Article",
    properties: {"title": "Test article"}
});
```

</div>
</details>

#### Object References

<details>
<summary>replaceCollectionObjectReferences</summary>

<div>

Replaces all references on a specified property of an object with a new list of references.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | Name of the collection (class) the source object belongs to |
| `id` | <code>string</code> | Yes | Unique UUID of the source object |
| `propertyName` | <code>string</code> | Yes | Unique name of the reference property of the source object |
| `payload` | <code>MultipleRef</code> | Yes | The new list of references |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*ReplaceCollectionObjectReferencesQueries</code> | No | Queries to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->replaceCollectionObjectReferences("Article", "a3b4c5d6-e7f8-9012-abcd-ef1234567890", "hasAuthor", [
    {beacon: "weaviate://localhost/Author/b4c5d6e7-f8a9-0123-bcde-f01234567891"}
]);
```

</div>
</details>

<details>
<summary>addCollectionObjectReference</summary>

<div>

Adds a single reference to a property of an object without removing existing references.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | Name of the collection (class) the source object belongs to |
| `id` | <code>string</code> | Yes | Unique UUID of the source object |
| `propertyName` | <code>string</code> | Yes | Unique name of the reference property of the source object |
| `payload` | <code>SingleRef</code> | Yes | The reference to add |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*AddCollectionObjectReferenceQueries</code> | No | Queries to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->addCollectionObjectReference("Article", "a3b4c5d6-e7f8-9012-abcd-ef1234567890", "hasAuthor", {
    beacon: "weaviate://localhost/Author/b4c5d6e7-f8a9-0123-bcde-f01234567891"
});
```

</div>
</details>

<details>
<summary>deleteCollectionObjectReference</summary>

<div>

Removes a specific reference from a property of an object.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | Name of the collection (class) the source object belongs to |
| `id` | <code>string</code> | Yes | Unique UUID of the source object |
| `propertyName` | <code>string</code> | Yes | Unique name of the reference property of the source object |
| `payload` | <code>SingleRef</code> | Yes | The reference to remove |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*DeleteCollectionObjectReferenceQueries</code> | No | Queries to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteCollectionObjectReference("Article", "a3b4c5d6-e7f8-9012-abcd-ef1234567890", "hasAuthor", {
    beacon: "weaviate://localhost/Author/b4c5d6e7-f8a9-0123-bcde-f01234567891"
});
```

</div>
</details>

#### Batch Operations

<details>
<summary>createObjectsBatch</summary>

<div>

Imports a batch of objects in a single request. Each object in the response includes its individual creation status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchObjectsBody</code> | Yes | The request body containing the objects to be created |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*CreateObjectsBatchQueries</code> | No | Queries to be sent with the request |

**Returns:** `ObjectsGetResponse[]|error`

**Sample code:**

```ballerina
weaviate:ObjectsGetResponse[] result = check client->createObjectsBatch({
    objects: [
        {'class: "Article", properties: {"title": "Vector databases explained", "wordCount": 1200}},
        {'class: "Article", properties: {"title": "Quarterly results", "wordCount": 800}}
    ]
});
```

**Sample response:**

```json
[
  {
    "id": "a3b4c5d6-e7f8-9012-abcd-ef1234567890",
    "class": "Article",
    "properties": {"title": "Vector databases explained", "wordCount": 1200},
    "result": {"status": "SUCCESS"}
  },
  {
    "id": "b4c5d6e7-f8a9-0123-bcde-f01234567891",
    "class": "Article",
    "properties": {"title": "Quarterly results", "wordCount": 800},
    "result": {"status": "SUCCESS"}
  }
]
```

</div>
</details>

<details>
<summary>deleteObjectsBatch</summary>

<div>

Deletes all objects matching a `where` filter in a single request. Use `output: "verbose"` to see each matched object's deletion result.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchDelete</code> | Yes | The request body containing the match filter and output configuration |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*DeleteObjectsBatchQueries</code> | No | Queries to be sent with the request |

**Returns:** `BatchDeleteResponse|error`

**Sample code:**

```ballerina
weaviate:BatchDeleteResponse result = check client->deleteObjectsBatch({
    output: "verbose",
    'match: {
        'class: "Article",
        'where: {path: ["category"], operator: "Equal", valueText: "business"}
    }
});
```

**Sample response:**

```json
{
  "results": {
    "successful": 1,
    "failed": 0,
    "limit": 10000,
    "matches": 1,
    "objects": [
      {"id": "b4c5d6e7-f8a9-0123-bcde-f01234567891", "status": "SUCCESS"}
    ]
  }
}
```

</div>
</details>

<details>
<summary>createReferencesBatch</summary>

<div>

Creates cross-references in bulk. The response indicates the status of each individual reference.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BatchReference[]</code> | Yes | A list of references to be batched |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*CreateReferencesBatchQueries</code> | No | Queries to be sent with the request |

**Returns:** `BatchReferenceResponse[]|error`

**Sample code:**

```ballerina
weaviate:BatchReferenceResponse[] result = check client->createReferencesBatch([
    {
        'from: "weaviate://localhost/Article/a3b4c5d6-e7f8-9012-abcd-ef1234567890/hasAuthor",
        'to: "weaviate://localhost/Author/b4c5d6e7-f8a9-0123-bcde-f01234567891"
    }
]);
```

**Sample response:**

```json
[
  {
    "from": "weaviate://localhost/Article/a3b4c5d6-e7f8-9012-abcd-ef1234567890/hasAuthor",
    "to": "weaviate://localhost/Author/b4c5d6e7-f8a9-0123-bcde-f01234567891",
    "result": {"status": "SUCCESS"}
  }
]
```

</div>
</details>

#### Search

<details>
<summary>searchBm25</summary>

<div>

Searches a collection using BM25 keyword search.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `collection` | <code>string</code> | Yes | The name (or alias) of the collection to search |
| `payload` | <code>SearchBm25Request</code> | Yes | The BM25 search request |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `SearchResponse|error`

**Sample code:**

```ballerina
weaviate:SearchResponse result = check client->searchBm25("Article", {
    query: "vector database",
    properties: ["title"],
    'limit: 5
});
```

**Sample response:**

```json
{
  "objects": [
    {
      "properties": {"title": "Vector databases explained"},
      "metadata": {"score": 1.42}
    }
  ]
}
```

</div>
</details>

<details>
<summary>searchHybrid</summary>

<div>

Searches a collection using hybrid search, combining BM25 keyword and vector similarity.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `collection` | <code>string</code> | Yes | The name (or alias) of the collection to search |
| `payload` | <code>SearchHybridRequest</code> | Yes | The hybrid search request |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `SearchResponse|error`

**Sample code:**

```ballerina
weaviate:SearchResponse result = check client->searchHybrid("Article", {
    query: "vector database",
    alpha: 0.5,
    'limit: 5
});
```

**Sample response:**

```json
{
  "objects": [
    {
      "properties": {"title": "Vector databases explained"},
      "metadata": {"score": 0.87, "explainScore": "hybrid score: 0.87"}
    }
  ]
}
```

</div>
</details>

<details>
<summary>searchNearObject</summary>

<div>

Searches a collection for objects most similar to a given object identified by its UUID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `collection` | <code>string</code> | Yes | The name (or alias) of the collection to search |
| `payload` | <code>SearchNearObjectRequest</code> | Yes | The near-object search request |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `SearchResponse|error`

**Sample code:**

```ballerina
weaviate:SearchResponse result = check client->searchNearObject("Article", {
    id: "a3b4c5d6-e7f8-9012-abcd-ef1234567890",
    distance: 0.3,
    'limit: 5
});
```

**Sample response:**

```json
{
  "objects": [
    {
      "properties": {"title": "Open source vector databases"},
      "metadata": {"distance": 0.12}
    }
  ]
}
```

</div>
</details>

<details>
<summary>searchNearText</summary>

<div>

Searches a collection using semantic near-text search, finding objects whose vectors are closest to the vectorized query text.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `collection` | <code>string</code> | Yes | The name (or alias) of the collection to search |
| `payload` | <code>SearchNearTextRequest</code> | Yes | The near-text search request |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `SearchResponse|error`

**Sample code:**

```ballerina
weaviate:SearchResponse result = check client->searchNearText("Article", {
    query: ["vector database semantic search"],
    distance: 0.4,
    'limit: 5
});
```

**Sample response:**

```json
{
  "objects": [
    {
      "properties": {"title": "Vector databases explained"},
      "metadata": {"distance": 0.15, "certainty": 0.925}
    }
  ]
}
```

</div>
</details>

#### Aggregation

<details>
<summary>aggregateCollection</summary>

<div>

Aggregates data across objects in a collection with optional filtering and grouping.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `collection` | <code>string</code> | Yes | The name (or alias) of the collection to aggregate over |
| `payload` | <code>AggregateRequest</code> | Yes | The aggregate request |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `AggregateResponse|error`

**Sample code:**

```ballerina
weaviate:AggregateResponse result = check client->aggregateCollection("Article", {
    aggregations: [{property: "wordCount", metrics: ["mean", "sum"]}]
});
```

**Sample response:**

```json
{
  "aggregations": [
    {
      "property": "wordCount",
      "mean": 1000.0,
      "sum": 2000.0,
      "count": 2
    }
  ]
}
```

</div>
</details>

#### GraphQL

<details>
<summary>executeGraphql</summary>

<div>

Executes a single GraphQL query against the Weaviate instance.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>GraphQLQuery</code> | Yes | The GraphQL query to execute, including the query string and optional variables |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `GraphQLResponse|error`

**Sample code:**

```ballerina
weaviate:GraphQLResponse result = check client->executeGraphql({
    query: "{ Get { Article(limit: 2) { title wordCount } } }"
});
```

**Sample response:**

```json
{
  "data": {
    "Get": {
      "Article": [
        {"title": "Vector databases explained", "wordCount": 1200}
      ]
    }
  }
}
```

</div>
</details>

<details>
<summary>executeGraphqlBatch</summary>

<div>

Executes multiple GraphQL queries in a single batch request, returning an array of results corresponding to each query.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>GraphQLQueries</code> | Yes | An array containing multiple GraphQL query objects to execute in batch |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `GraphQLResponses|error`

**Sample code:**

```ballerina
weaviate:GraphQLResponses result = check client->executeGraphqlBatch([
    {query: "{ Get { Article(limit: 1) { title } } }"},
    {query: "{ Aggregate { Article { meta { count } } } }"}
]);
```

**Sample response:**

```json
[
  {"data": {"Get": {"Article": [{"title": "Vector databases explained"}]}}},
  {"data": {"Aggregate": {"Article": [{"meta": {"count": 2}}]}}}
]
```

</div>
</details>

#### Tenants

<details>
<summary>listTenants</summary>

<div>

Returns all tenants belonging to a multi-tenant enabled collection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | The name of the collection whose tenants to list |
| `headers` | <code>ListTenantsHeaders</code> | No | Headers to be sent with the request |

**Returns:** `Tenant[]|error`

**Sample code:**

```ballerina
weaviate:Tenant[] result = check client->listTenants("Article");
```

**Sample response:**

```json
[
  {"name": "tenant1", "activityStatus": "HOT"},
  {"name": "tenant2", "activityStatus": "COLD"}
]
```

</div>
</details>

<details>
<summary>createTenants</summary>

<div>

Creates one or more tenants in a multi-tenant enabled collection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | The name of the multi-tenant enabled collection |
| `payload` | <code>Tenant[]</code> | Yes | An array of tenant objects to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Tenant[]|error`

**Sample code:**

```ballerina
weaviate:Tenant[] result = check client->createTenants("Article", [
    {name: "tenant1"},
    {name: "tenant2"}
]);
```

**Sample response:**

```json
[
  {"name": "tenant1", "activityStatus": "HOT"},
  {"name": "tenant2", "activityStatus": "HOT"}
]
```

</div>
</details>

<details>
<summary>updateTenants</summary>

<div>

Updates the status of one or more tenants in a collection (e.g., activate or deactivate).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | The name of the collection containing the tenants |
| `payload` | <code>Tenant[]</code> | Yes | An array of tenant objects specifying the tenants to update and their desired new status |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Tenant[]|error`

**Sample code:**

```ballerina
weaviate:Tenant[] result = check client->updateTenants("Article", [
    {name: "tenant2", activityStatus: "COLD"}
]);
```

**Sample response:**

```json
[
  {"name": "tenant2", "activityStatus": "COLD"}
]
```

</div>
</details>

<details>
<summary>deleteTenants</summary>

<div>

Deletes one or more tenants from a collection along with all their data.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | The name of the collection from which to delete tenants |
| `payload` | <code>string[]</code> | Yes | An array of tenant names to delete |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteTenants("Article", ["tenant2"]);
```

</div>
</details>

<details>
<summary>getTenant</summary>

<div>

Returns the details of a specific tenant in a collection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | The name of the collection containing the tenant |
| `tenantName` | <code>string</code> | Yes | The name of the tenant to retrieve |
| `headers` | <code>GetTenantHeaders</code> | No | Headers to be sent with the request |

**Returns:** `Tenant|error`

**Sample code:**

```ballerina
weaviate:Tenant result = check client->getTenant("Article", "tenant1");
```

**Sample response:**

```json
{
  "name": "tenant1",
  "activityStatus": "HOT"
}
```

</div>
</details>

<details>
<summary>checkTenantExists</summary>

<div>

Checks whether a tenant exists within a collection using a HEAD request. Returns 200 if it exists or 404 if not.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | The name of the collection to check within |
| `tenantName` | <code>string</code> | Yes | The name of the tenant to check for |
| `headers` | <code>CheckTenantExistsHeaders</code> | No | Headers to be sent with the request |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response result = check client->checkTenantExists("Article", "tenant1");
```

**Sample response:**

```json
{}
```

</div>
</details>

#### Aliases

<details>
<summary>listAliases</summary>

<div>

Returns all collection aliases, optionally filtered to those pointing to a specific collection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*ListAliasesQueries</code> | No | Queries to be sent with the request |

**Returns:** `AliasResponse|error`

**Sample code:**

```ballerina
weaviate:AliasResponse result = check client->listAliases();
```

**Sample response:**

```json
{
  "aliases": [
    {"alias": "articles-v2", "class": "ArticleV2"}
  ]
}
```

</div>
</details>

<details>
<summary>createAlias</summary>

<div>

Creates a new alias that points to an existing collection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Alias</code> | Yes | Alias name and the collection it should point to |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Alias|error`

**Sample code:**

```ballerina
weaviate:Alias result = check client->createAlias({
    alias: "articles-v2",
    'class: "ArticleV2"
});
```

**Sample response:**

```json
{
  "alias": "articles-v2",
  "class": "ArticleV2"
}
```

</div>
</details>

<details>
<summary>getAlias</summary>

<div>

Returns the details of a specific alias by name.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `aliasName` | <code>string</code> | Yes | The name of the alias to retrieve |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Alias|error`

**Sample code:**

```ballerina
weaviate:Alias result = check client->getAlias("articles-v2");
```

**Sample response:**

```json
{
  "alias": "articles-v2",
  "class": "ArticleV2"
}
```

</div>
</details>

<details>
<summary>updateAlias</summary>

<div>

Updates an existing alias to point to a different collection (atomic blue-green swap).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `aliasName` | <code>string</code> | Yes | The name of the alias to update |
| `payload` | <code>UpdateAliasRequest</code> | Yes | The collection that the alias should point to |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Alias|error`

**Sample code:**

```ballerina
weaviate:Alias result = check client->updateAlias("articles-v2", {'class: "ArticleV3"});
```

**Sample response:**

```json
{
  "alias": "articles-v2",
  "class": "ArticleV3"
}
```

</div>
</details>

<details>
<summary>deleteAlias</summary>

<div>

Deletes an alias. The underlying collection is not affected.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `aliasName` | <code>string</code> | Yes | The name of the alias to delete |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAlias("articles-v2");
```

</div>
</details>

#### Namespaces

<details>
<summary>listNamespaces</summary>

<div>

Returns all namespaces defined in this Weaviate instance.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `NamespaceListResponse|error`

**Sample code:**

```ballerina
weaviate:NamespaceListResponse result = check client->listNamespaces();
```

**Sample response:**

```json
{
  "namespaces": [
    {"name": "myns", "status": "ACTIVE", "home_node": "node1"}
  ]
}
```

</div>
</details>

<details>
<summary>getNamespace</summary>

<div>

Returns the details of a specific namespace by its identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `namespaceId` | <code>string</code> | Yes | The name of the namespace |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Namespace|error`

**Sample code:**

```ballerina
weaviate:Namespace result = check client->getNamespace("myns");
```

**Sample response:**

```json
{
  "name": "myns",
  "status": "ACTIVE",
  "home_node": "node1"
}
```

</div>
</details>

<details>
<summary>createNamespace</summary>

<div>

Creates a new namespace. The name must start with a lowercase letter, contain only lowercase letters and digits, have length 3–36, and must not be a reserved name.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `namespaceId` | <code>string</code> | Yes | The name of the namespace to create |
| `payload` | <code>NamespaceCreateRequest</code> | Yes | Optional body; when omitted, `home_node` is picked automatically |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Namespace|error`

**Sample code:**

```ballerina
weaviate:Namespace result = check client->createNamespace("myns", {});
```

**Sample response:**

```json
{
  "name": "myns",
  "status": "ACTIVE",
  "home_node": "node1"
}
```

</div>
</details>

<details>
<summary>updateNamespace</summary>

<div>

Updates a namespace, allowing the `home_node` placement to be changed.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `namespaceId` | <code>string</code> | Yes | The name of the namespace to update |
| `payload` | <code>NamespaceUpdateRequest</code> | Yes | Required body; `home_node` is the new placement target |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Namespace|error`

**Sample code:**

```ballerina
weaviate:Namespace result = check client->updateNamespace("myns", {home_node: "node2"});
```

**Sample response:**

```json
{
  "name": "myns",
  "status": "ACTIVE",
  "home_node": "node2"
}
```

</div>
</details>

<details>
<summary>deleteNamespace</summary>

<div>

Marks a namespace for deletion. Cleanup of its collections, aliases, and users completes asynchronously.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `namespaceId` | <code>string</code> | Yes | The name of the namespace to delete |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteNamespace("myns");
```

</div>
</details>

<details>
<summary>suspendNamespace</summary>

<div>

Suspends a namespace, making its collections temporarily unavailable.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `namespaceId` | <code>string</code> | Yes | The name of the namespace to suspend |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->suspendNamespace("myns");
```

</div>
</details>

<details>
<summary>resumeNamespace</summary>

<div>

Resumes a suspended namespace, making its collections active again.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `namespaceId` | <code>string</code> | Yes | The name of the namespace to resume |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->resumeNamespace("myns");
```

</div>
</details>

#### Backups

<details>
<summary>listBackups</summary>

<div>

Lists all backups stored in a specified backend (filesystem, GCS, S3, or Azure).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `backend` | <code>string</code> | Yes | The backend storage system (e.g., `filesystem`, `gcs`, `s3`, `azure`) |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*ListBackupsQueries</code> | No | Queries to be sent with the request |

**Returns:** `BackupListResponse|error`

**Sample code:**

```ballerina
weaviate:BackupListResponse result = check client->listBackups("s3");
```

**Sample response:**

```json
[
  {
    "id": "backup-2024-01-01",
    "status": "SUCCESS",
    "backend": "s3",
    "collections": ["Article", "Author"]
  }
]
```

</div>
</details>

<details>
<summary>createBackup</summary>

<div>

Initiates a backup to the specified backend. Use `getBackupStatus` to poll for completion.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `backend` | <code>string</code> | Yes | The backend storage system where the backup will be stored |
| `payload` | <code>BackupCreateRequest</code> | Yes | Backup ID and collections to include or exclude |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `BackupCreateResponse|error`

**Sample code:**

```ballerina
weaviate:BackupCreateResponse result = check client->createBackup("s3", {
    id: "backup-2024-01-01",
    include: ["Article", "Author"]
});
```

**Sample response:**

```json
{
  "id": "backup-2024-01-01",
  "status": "STARTED",
  "backend": "s3",
  "collections": ["Article", "Author"]
}
```

</div>
</details>

<details>
<summary>getBackupStatus</summary>

<div>

Returns the creation status of a backup identified by its backend and ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `backend` | <code>string</code> | Yes | The backend storage system where the backup resides |
| `id` | <code>string</code> | Yes | The unique identifier of the backup |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*GetBackupStatusQueries</code> | No | Queries to be sent with the request |

**Returns:** `BackupCreateStatusResponse|error`

**Sample code:**

```ballerina
weaviate:BackupCreateStatusResponse result = check client->getBackupStatus("s3", "backup-2024-01-01");
```

**Sample response:**

```json
{
  "id": "backup-2024-01-01",
  "status": "SUCCESS",
  "backend": "s3",
  "startedAt": "2024-01-01T10:00:00Z",
  "completedAt": "2024-01-01T10:05:00Z"
}
```

</div>
</details>

<details>
<summary>cancelBackup</summary>

<div>

Cancels an in-progress backup.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `backend` | <code>string</code> | Yes | The backend storage system where the backup resides |
| `id` | <code>string</code> | Yes | The unique identifier of the backup to cancel |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*CancelBackupQueries</code> | No | Queries to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->cancelBackup("s3", "backup-2024-01-01");
```

</div>
</details>

<details>
<summary>restoreBackup</summary>

<div>

Initiates a restore from an existing backup. Use `getBackupRestoreStatus` to poll for completion.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `backend` | <code>string</code> | Yes | The backend storage system where the backup resides |
| `id` | <code>string</code> | Yes | The unique identifier of the backup to restore from |
| `payload` | <code>BackupRestoreRequest</code> | Yes | Collections to include or exclude and optional node mapping |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `BackupRestoreResponse|error`

**Sample code:**

```ballerina
weaviate:BackupRestoreResponse result = check client->restoreBackup("s3", "backup-2024-01-01", {
    include: ["Article"]
});
```

**Sample response:**

```json
{
  "id": "backup-2024-01-01",
  "status": "STARTED",
  "backend": "s3",
  "collections": ["Article"]
}
```

</div>
</details>

<details>
<summary>getBackupRestoreStatus</summary>

<div>

Returns the restoration status of a backup.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `backend` | <code>string</code> | Yes | The backend storage system where the backup resides |
| `id` | <code>string</code> | Yes | The unique identifier of the backup being restored |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*GetBackupRestoreStatusQueries</code> | No | Queries to be sent with the request |

**Returns:** `BackupRestoreStatusResponse|error`

**Sample code:**

```ballerina
weaviate:BackupRestoreStatusResponse result = check client->getBackupRestoreStatus("s3", "backup-2024-01-01");
```

**Sample response:**

```json
{
  "id": "backup-2024-01-01",
  "status": "SUCCESS",
  "backend": "s3",
  "startedAt": "2024-01-01T11:00:00Z",
  "completedAt": "2024-01-01T11:03:00Z"
}
```

</div>
</details>

<details>
<summary>cancelBackupRestore</summary>

<div>

Cancels an in-progress backup restoration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `backend` | <code>string</code> | Yes | The backend storage system where the backup resides |
| `id` | <code>string</code> | Yes | The unique identifier of the backup restoration to cancel |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*CancelBackupRestoreQueries</code> | No | Queries to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->cancelBackupRestore("s3", "backup-2024-01-01");
```

</div>
</details>

#### Exports

<details>
<summary>createExport</summary>

<div>

Starts a new data export operation to the specified backend and file format.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `backend` | <code>string</code> | Yes | The backend storage system to use for the export (e.g., `filesystem`, `gcs`, `s3`, `azure`) |
| `payload` | <code>ExportCreateRequest</code> | Yes | Export identifier and the collections and file format to export |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ExportCreateResponse|error`

**Sample code:**

```ballerina
weaviate:ExportCreateResponse result = check client->createExport("s3", {
    id: "export-2024-01-01",
    collections: ["Article"]
});
```

**Sample response:**

```json
{
  "id": "export-2024-01-01",
  "status": "STARTED",
  "backend": "s3"
}
```

</div>
</details>

<details>
<summary>getExportStatus</summary>

<div>

Returns the status of an export operation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `backend` | <code>string</code> | Yes | The backend storage system where the export is stored |
| `id` | <code>string</code> | Yes | The unique identifier of the export |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ExportStatusResponse|error`

**Sample code:**

```ballerina
weaviate:ExportStatusResponse result = check client->getExportStatus("s3", "export-2024-01-01");
```

**Sample response:**

```json
{
  "id": "export-2024-01-01",
  "status": "SUCCESS",
  "backend": "s3",
  "startedAt": "2024-01-01T12:00:00Z",
  "completedAt": "2024-01-01T12:02:00Z"
}
```

</div>
</details>

<details>
<summary>cancelExport</summary>

<div>

Cancels an in-progress export operation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `backend` | <code>string</code> | Yes | The backend storage system where the export is stored |
| `id` | <code>string</code> | Yes | The unique identifier of the export to cancel |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->cancelExport("s3", "export-2024-01-01");
```

</div>
</details>

#### Replication

<details>
<summary>startReplication</summary>

<div>

Initiates a replica movement (copy) operation between nodes. Returns the ID of the registered replication operation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ReplicationReplicateReplicaRequest</code> | Yes | Collection, shard, source and target nodes for the replica movement |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ReplicationReplicateReplicaResponse|error`

**Sample code:**

```ballerina
weaviate:ReplicationReplicateReplicaResponse result = check client->startReplication({
    collection: "Article",
    shard: "shard1",
    sourceNode: "node1",
    targetNode: "node2"
});
```

**Sample response:**

```json
{
  "id": "c3d4e5f6-a7b8-9012-cdef-012345678902"
}
```

</div>
</details>

<details>
<summary>listReplications</summary>

<div>

Lists all replication operations, optionally filtered by collection, shard, or node.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*ListReplicationsQueries</code> | No | Queries to be sent with the request |

**Returns:** `ReplicationReplicateDetailsReplicaResponse[]|error`

**Sample code:**

```ballerina
weaviate:ReplicationReplicateDetailsReplicaResponse[] result = check client->listReplications();
```

**Sample response:**

```json
[
  {
    "id": "c3d4e5f6-a7b8-9012-cdef-012345678902",
    "collection": "Article",
    "shard": "shard1",
    "sourceNode": "node1",
    "targetNode": "node2",
    "status": "RUNNING"
  }
]
```

</div>
</details>

<details>
<summary>getReplication</summary>

<div>

Returns the details of a specific replication operation by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the replication operation to get details for |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*GetReplicationQueries</code> | No | Queries to be sent with the request |

**Returns:** `ReplicationReplicateDetailsReplicaResponse|error`

**Sample code:**

```ballerina
weaviate:ReplicationReplicateDetailsReplicaResponse result = check client->getReplication("c3d4e5f6-a7b8-9012-cdef-012345678902");
```

**Sample response:**

```json
{
  "id": "c3d4e5f6-a7b8-9012-cdef-012345678902",
  "collection": "Article",
  "shard": "shard1",
  "sourceNode": "node1",
  "targetNode": "node2",
  "status": "SUCCESS"
}
```

</div>
</details>

<details>
<summary>deleteReplication</summary>

<div>

Deletes a completed or cancelled replication operation record by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the replication operation to delete |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteReplication("c3d4e5f6-a7b8-9012-cdef-012345678902");
```

</div>
</details>

<details>
<summary>deleteAllReplications</summary>

<div>

Deletes all replication operation records.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAllReplications();
```

</div>
</details>

<details>
<summary>forceDeleteReplications</summary>

<div>

Force-deletes replication operations matching a filter, even if they are still in progress.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ReplicationReplicateForceDeleteRequest</code> | Yes | Filter selecting the replication operations to force delete |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ReplicationReplicateForceDeleteResponse|error`

**Sample code:**

```ballerina
weaviate:ReplicationReplicateForceDeleteResponse result = check client->forceDeleteReplications({
    collection: "Article"
});
```

**Sample response:**

```json
{
  "deleted": 3
}
```

</div>
</details>

<details>
<summary>cancelReplication</summary>

<div>

Cancels a running replication operation by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the replication operation to cancel |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->cancelReplication("c3d4e5f6-a7b8-9012-cdef-012345678902");
```

</div>
</details>

<details>
<summary>getCollectionShardingState</summary>

<div>

Returns the sharding state for a collection, mapping each shard to its set of replicas across the cluster.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*GetCollectionShardingStateQueries</code> | No | Queries to be sent with the request (supports `collection` and `shard` filters) |

**Returns:** `ReplicationShardingStateResponse|error`

**Sample code:**

```ballerina
weaviate:ReplicationShardingStateResponse result = check client->getCollectionShardingState(queries = {collection: "Article"});
```

**Sample response:**

```json
{
  "collection": "Article",
  "shards": [
    {"shard": "shard1", "replicas": ["node1", "node2"]}
  ]
}
```

</div>
</details>

<details>
<summary>getReplicationScalePlan</summary>

<div>

Returns a plan describing which nodes would be added or removed per shard when scaling replication.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*GetReplicationScalePlanQueries</code> | No | Queries to be sent with the request |

**Returns:** `ReplicationScalePlan|error`

**Sample code:**

```ballerina
weaviate:ReplicationScalePlan result = check client->getReplicationScalePlan(queries = {collection: "Article", replicationFactor: 3});
```

**Sample response:**

```json
{
  "collection": "Article",
  "replicationFactor": 3,
  "shards": [
    {"shard": "shard1", "additions": ["node3"], "removals": []}
  ]
}
```

</div>
</details>

<details>
<summary>applyReplicationScalePlan</summary>

<div>

Applies a replication scaling plan, initiating the necessary replica copy operations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ReplicationScalePlan</code> | Yes | The replication scaling plan specifying the collection and its shard-level replica adjustments |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ReplicationScaleApplyResponse|error`

**Sample code:**

```ballerina
weaviate:ReplicationScaleApplyResponse result = check client->applyReplicationScalePlan({
    collection: "Article",
    replicationFactor: 3,
    shards: [{shard: "shard1", additions: ["node3"], removals: []}]
});
```

**Sample response:**

```json
{
  "operationIds": ["d4e5f6a7-b8c9-0123-def0-123456789003"]
}
```

</div>
</details>

#### Users

<details>
<summary>getOwnUserInfo</summary>

<div>

Returns information about the currently authenticated user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `UserOwnInfo|error`

**Sample code:**

```ballerina
weaviate:UserOwnInfo result = check client->getOwnUserInfo();
```

**Sample response:**

```json
{
  "username": "admin",
  "roles": ["root"]
}
```

</div>
</details>

<details>
<summary>listUsers</summary>

<div>

Returns a list of all database users registered in this Weaviate instance.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*ListUsersQueries</code> | No | Queries to be sent with the request |

**Returns:** `DBUserInfo[]|error`

**Sample code:**

```ballerina
weaviate:DBUserInfo[] result = check client->listUsers();
```

**Sample response:**

```json
[
  {"userId": "article-reader-user", "active": true, "roles": ["article-reader"]}
]
```

</div>
</details>

<details>
<summary>getUser</summary>

<div>

Returns the details of a specific database user by their user ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The name of the user |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*GetUserQueries</code> | No | Queries to be sent with the request |

**Returns:** `DBUserInfo|error`

**Sample code:**

```ballerina
weaviate:DBUserInfo result = check client->getUser("article-reader-user");
```

**Sample response:**

```json
{
  "userId": "article-reader-user",
  "active": true,
  "roles": ["article-reader"]
}
```

</div>
</details>

<details>
<summary>createUser</summary>

<div>

Creates a new database user and returns a one-time API key that must be stored securely.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The name of the user |
| `payload` | <code>CreateUserRequest</code> | Yes | Optional settings for creating the database user |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `UserApiKey|error`

**Sample code:**

```ballerina
weaviate:UserApiKey result = check client->createUser("article-reader-user", {});
```

**Sample response:**

```json
{
  "apikey": "sk-weaviate-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
}
```

</div>
</details>

<details>
<summary>deleteUser</summary>

<div>

Permanently deletes a database user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The name of the user |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteUser("article-reader-user");
```

</div>
</details>

<details>
<summary>rotateUserApiKey</summary>

<div>

Rotates the API key of a database user, invalidating the old key and returning a new one.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The name of the user |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `UserApiKey|error`

**Sample code:**

```ballerina
weaviate:UserApiKey result = check client->rotateUserApiKey("article-reader-user");
```

**Sample response:**

```json
{
  "apikey": "sk-weaviate-yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy"
}
```

</div>
</details>

<details>
<summary>activateUser</summary>

<div>

Activates a previously deactivated database user, restoring their ability to authenticate.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The name of the user |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->activateUser("article-reader-user");
```

</div>
</details>

<details>
<summary>deactivateUser</summary>

<div>

Deactivates a database user, optionally revoking their API key at the same time.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | The name of the user |
| `payload` | <code>DeactivateUserRequest</code> | Yes | Options for deactivating the user, including key revocation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deactivateUser("article-reader-user", {revokeKey: true});
```

</div>
</details>

<details>
<summary>exportDbUsers</summary>

<div>

Exports all database user credentials including their hashed keys and status for migration purposes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `UserExportResponse|error`

**Sample code:**

```ballerina
weaviate:UserExportResponse result = check client->exportDbUsers();
```

**Sample response:**

```json
{
  "users": [
    {"userId": "article-reader-user", "active": true, "keyHash": "sha256:abcdef..."}
  ]
}
```

</div>
</details>

<details>
<summary>importDbUsers</summary>

<div>

Imports database user credentials with their hashes and status, returning per-user import results.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UserImportRequest</code> | Yes | Database user credentials to import, with their hashes and status |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `UserImportResponse|error`

**Sample code:**

```ballerina
weaviate:UserImportResponse result = check client->importDbUsers({
    users: [
        {userId: "article-reader-user", active: true, keyHash: "sha256:abcdef..."}
    ]
});
```

**Sample response:**

```json
{
  "results": [
    {"userId": "article-reader-user", "status": "SUCCESS"}
  ]
}
```

</div>
</details>

#### Roles

<details>
<summary>listRoles</summary>

<div>

Returns all roles defined in this Weaviate instance.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `RolesListResponse|error`

**Sample code:**

```ballerina
weaviate:RolesListResponse result = check client->listRoles();
```

**Sample response:**

```json
[
  {
    "name": "article-reader",
    "permissions": [
      {"action": "read_collections", "collections": {"collection": "Article*"}},
      {"action": "read_data", "data": {"collection": "Article*"}}
    ]
  }
]
```

</div>
</details>

<details>
<summary>createRole</summary>

<div>

Creates a new role with the specified name and permissions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Role</code> | Yes | Role name and the permissions granted to the new role |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->createRole({
    name: "article-reader",
    permissions: [
        {action: "read_collections", collections: {collection: "Article*"}},
        {action: "read_data", data: {collection: "Article*"}}
    ]
});
```

</div>
</details>

<details>
<summary>getRole</summary>

<div>

Returns the definition of a specific role by its name.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The name of the role |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Role|error`

**Sample code:**

```ballerina
weaviate:Role result = check client->getRole("article-reader");
```

**Sample response:**

```json
{
  "name": "article-reader",
  "permissions": [
    {"action": "read_collections", "collections": {"collection": "Article*"}},
    {"action": "read_data", "data": {"collection": "Article*"}}
  ]
}
```

</div>
</details>

<details>
<summary>deleteRole</summary>

<div>

Permanently deletes a role. Any user or group assignments to this role are also removed.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The name of the role |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteRole("article-reader");
```

</div>
</details>

<details>
<summary>addRolePermissions</summary>

<div>

Adds additional permissions to an existing role without removing its current permissions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The name (ID) of the role being modified |
| `payload` | <code>AddRolePermissionsRequest</code> | Yes | Permissions to add to the role |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->addRolePermissions("article-reader", {
    permissions: [
        {action: "create_data", data: {collection: "Article*"}}
    ]
});
```

</div>
</details>

<details>
<summary>removeRolePermissions</summary>

<div>

Removes specific permissions from an existing role.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The name of the role being modified |
| `payload` | <code>RemoveRolePermissionsRequest</code> | Yes | Permissions to remove from the role |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->removeRolePermissions("article-reader", {
    permissions: [
        {action: "create_data", data: {collection: "Article*"}}
    ]
});
```

</div>
</details>

<details>
<summary>checkRolePermission</summary>

<div>

Checks whether a role currently possesses a specific permission, returning `true` if it does.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The name of the role |
| `payload` | <code>Permission</code> | Yes | The permission to check |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `boolean|error`

**Sample code:**

```ballerina
boolean result = check client->checkRolePermission("article-reader", {
    action: "read_data",
    data: {collection: "Article*"}
});
```

**Sample response:**

```json
true
```

</div>
</details>

<details>
<summary>getRoleUserAssignments</summary>

<div>

Returns a list of all users (with their type) that have been assigned the specified role.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The name (ID) of the role |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `RoleUserAssignment[]|error`

**Sample code:**

```ballerina
weaviate:RoleUserAssignment[] result = check client->getRoleUserAssignments("article-reader");
```

**Sample response:**

```json
[
  {"userId": "article-reader-user", "userType": "db"}
]
```

</div>
</details>

<details>
<summary>getRoleGroupAssignments</summary>

<div>

Returns a list of all groups that have the specified role assigned.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The unique name of the role |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `RoleGroupAssignment[]|error`

**Sample code:**

```ballerina
weaviate:RoleGroupAssignment[] result = check client->getRoleGroupAssignments("article-reader");
```

**Sample response:**

```json
[
  {"groupId": "readers-group", "groupType": "oidc"}
]
```

</div>
</details>

<details>
<summary>getUserRolesByType</summary>

<div>

Returns all roles assigned to a user, filtered by user type (`oidc` or `db`).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The name of the user |
| `userType` | <code>"oidc"&#124;"db"</code> | Yes | The type of the user |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*GetUserRolesByTypeQueries</code> | No | Queries to be sent with the request |

**Returns:** `RolesListResponse|error`

**Sample code:**

```ballerina
weaviate:RolesListResponse result = check client->getUserRolesByType("article-reader-user", "db");
```

**Sample response:**

```json
[
  {
    "name": "article-reader",
    "permissions": [
      {"action": "read_collections", "collections": {"collection": "Article*"}}
    ]
  }
]
```

</div>
</details>

<details>
<summary>assignRoleToUser</summary>

<div>

Assigns one or more roles to a user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The name of the user |
| `payload` | <code>AssignRoleToUserRequest</code> | Yes | Roles to assign to the user and the user type |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->assignRoleToUser("article-reader-user", {roles: ["article-reader"], userType: "db"});
```

</div>
</details>

<details>
<summary>revokeRoleFromUser</summary>

<div>

Revokes one or more roles from a user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The name of the user |
| `payload` | <code>RevokeRoleFromUserRequest</code> | Yes | Roles to revoke from the user and the user type |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->revokeRoleFromUser("article-reader-user", {roles: ["article-reader"], userType: "db"});
```

</div>
</details>

<details>
<summary>assignRoleToGroup</summary>

<div>

Assigns one or more roles to a group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The name of the group |
| `payload` | <code>AssignRoleToGroupRequest</code> | Yes | Roles to assign to the group and the group type |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->assignRoleToGroup("readers-group", {roles: ["article-reader"], groupType: "oidc"});
```

</div>
</details>

<details>
<summary>revokeRoleFromGroup</summary>

<div>

Revokes one or more roles from a group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The name of the group |
| `payload` | <code>RevokeRoleFromGroupRequest</code> | Yes | Roles to revoke from the group and the group type |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->revokeRoleFromGroup("readers-group", {roles: ["article-reader"], groupType: "oidc"});
```

</div>
</details>

<details>
<summary>getGroupRoles</summary>

<div>

Returns all roles assigned to a specific group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The unique name of the group |
| `groupType` | <code>"oidc"</code> | Yes | The type of the group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*GetGroupRolesQueries</code> | No | Queries to be sent with the request |

**Returns:** `RolesListResponse|error`

**Sample code:**

```ballerina
weaviate:RolesListResponse result = check client->getGroupRoles("readers-group", "oidc");
```

**Sample response:**

```json
[
  {"name": "article-reader", "permissions": [{"action": "read_data"}]}
]
```

</div>
</details>

<details>
<summary>listGroups</summary>

<div>

Lists all groups of a specific type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupType` | <code>"oidc"</code> | Yes | The type of group to retrieve |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `string[]|error`

**Sample code:**

```ballerina
string[] result = check client->listGroups("oidc");
```

**Sample response:**

```json
["readers-group", "admin-group"]
```

</div>
</details>

#### Classifications

<details>
<summary>startClassification</summary>

<div>

Initiates a classification task that labels objects in a target collection by learning from training data references.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Classification</code> | Yes | Configuration parameters including type, target properties, and training data references |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Classification|error`

**Sample code:**

```ballerina
weaviate:Classification result = check client->startClassification({
    'class: "Article",
    classifyProperties: ["category"],
    basedOnProperties: ["title"],
    type: "knn",
    settings: {k: 3}
});
```

**Sample response:**

```json
{
  "id": "e5f6a7b8-c9d0-1234-ef01-234567890904",
  "class": "Article",
  "type": "knn",
  "status": "running",
  "classifyProperties": ["category"],
  "basedOnProperties": ["title"]
}
```

</div>
</details>

<details>
<summary>getClassification</summary>

<div>

Returns the status and details of a classification task identified by its UUID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The unique identifier (UUID) of the classification task |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Classification|error`

**Sample code:**

```ballerina
weaviate:Classification result = check client->getClassification("e5f6a7b8-c9d0-1234-ef01-234567890904");
```

**Sample response:**

```json
{
  "id": "e5f6a7b8-c9d0-1234-ef01-234567890904",
  "class": "Article",
  "type": "knn",
  "status": "completed",
  "classifyProperties": ["category"],
  "basedOnProperties": ["title"]
}
```

</div>
</details>

#### Cluster

<details>
<summary>getClusterStatistics</summary>

<div>

Returns Raft cluster statistics including node counts, leader information, and consensus state.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `ClusterStatisticsResponse|error`

**Sample code:**

```ballerina
weaviate:ClusterStatisticsResponse result = check client->getClusterStatistics();
```

**Sample response:**

```json
{
  "statistics": [
    {"id": "node1", "leaderID": "node1", "isLeader": true, "open": true, "bootstrapped": true}
  ],
  "synchronized": true
}
```

</div>
</details>

<details>
<summary>listNodes</summary>

<div>

Returns the status and shard details for all nodes in the cluster.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*ListNodesQueries</code> | No | Queries to be sent with the request (supports `output` verbosity) |

**Returns:** `NodesStatusResponse|error`

**Sample code:**

```ballerina
weaviate:NodesStatusResponse result = check client->listNodes(queries = {output: "verbose"});
```

**Sample response:**

```json
{
  "nodes": [
    {
      "name": "node1",
      "status": "HEALTHY",
      "version": "1.25.0",
      "gitHash": "abc123",
      "stats": {"shardCount": 2, "objectCount": 1000}
    }
  ]
}
```

</div>
</details>

<details>
<summary>listCollectionNodes</summary>

<div>

Returns the status of nodes that host shards for a specific collection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `className` | <code>string</code> | Yes | The name of the collection for which to retrieve node status |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*ListCollectionNodesQueries</code> | No | Queries to be sent with the request |

**Returns:** `NodesStatusResponse|error`

**Sample code:**

```ballerina
weaviate:NodesStatusResponse result = check client->listCollectionNodes("Article");
```

**Sample response:**

```json
{
  "nodes": [
    {
      "name": "node1",
      "status": "HEALTHY",
      "shards": [{"name": "shard1", "class": "Article", "objectCount": 500}]
    }
  ]
}
```

</div>
</details>

<details>
<summary>listDistributedTasks</summary>

<div>

Lists all distributed tasks currently registered in the cluster, such as reindex or replication tasks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `DistributedTasks|error`

**Sample code:**

```ballerina
weaviate:DistributedTasks result = check client->listDistributedTasks();
```

**Sample response:**

```json
{
  "tasks": {
    "Article": {
      "reindex": {
        "id": "b2c3d4e5-f6a7-8901-bcde-f12345678901",
        "status": "STARTED",
        "units": [
          {"id": "unit1", "nodeId": "node1", "status": "STARTED", "progress": 0.42}
        ]
      }
    }
  }
}
```

</div>
</details>

#### Tokenization

<details>
<summary>tokenizeText</summary>

<div>

Tokenizes arbitrary text using a specified tokenization method without requiring a collection property context.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>TokenizeRequest</code> | Yes | Text to tokenize and the tokenization method to apply |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `TokenizeResponse|error`

**Sample code:**

```ballerina
weaviate:TokenizeResponse result = check client->tokenizeText({
    text: "Open source AI-native vector databases",
    tokenization: "word"
});
```

**Sample response:**

```json
{
  "tokens": ["open", "source", "ai-native", "vector", "databases"]
}
```

</div>
</details>

#### MCP

<details>
<summary>sendMcpRequest</summary>

<div>

Sends a JSON-RPC 2.0 request to the Weaviate MCP (Model Context Protocol) endpoint and returns the response or an SSE stream.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>record &#123;&#125;</code> | Yes | JSON-RPC 2.0 request message |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `record {}|error`

**Sample code:**

```ballerina
record {} result = check client->sendMcpRequest({
    jsonrpc: "2.0",
    method: "tools/list",
    id: 1
});
```

**Sample response:**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "tools": [
      {"name": "search", "description": "Search for objects in Weaviate"}
    ]
  }
}
```

</div>
</details>

<details>
<summary>endMcpSession</summary>

<div>

Ends an MCP session. Since Weaviate MCP is stateless, this operation is accepted but has no session state to terminate.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->endMcpSession();
```

</div>
</details>

#### Deprecated Operations

> **Note:** The following operations are deprecated. Use their collection-scoped replacements instead.

<details>
<summary>getObject (deprecated)</summary>

<div>

Returns an object by its UUID without specifying the collection. Deprecated — use `getCollectionObject` instead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Unique UUID of the object to be retrieved |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*GetObjectQueries</code> | No | Queries to be sent with the request |

**Returns:** `WeaviateObject|error`

**Sample code:**

```ballerina
weaviate:WeaviateObject result = check client->getObject("a3b4c5d6-e7f8-9012-abcd-ef1234567890");
```

**Sample response:**

```json
{
  "id": "a3b4c5d6-e7f8-9012-abcd-ef1234567890",
  "class": "Article",
  "properties": {"title": "Vector databases explained"}
}
```

</div>
</details>

<details>
<summary>replaceObject (deprecated)</summary>

<div>

Fully replaces an object by UUID without specifying the collection. Deprecated — use `replaceCollectionObject` instead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Unique UUID of the object to be replaced |
| `payload` | <code>WeaviateObject</code> | Yes | The object definition to replace the existing object with |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*ReplaceObjectQueries</code> | No | Queries to be sent with the request |

**Returns:** `WeaviateObject|error`

**Sample code:**

```ballerina
weaviate:WeaviateObject result = check client->replaceObject("a3b4c5d6-e7f8-9012-abcd-ef1234567890", {
    'class: "Article",
    properties: {"title": "Updated title"}
});
```

**Sample response:**

```json
{
  "id": "a3b4c5d6-e7f8-9012-abcd-ef1234567890",
  "class": "Article",
  "properties": {"title": "Updated title"}
}
```

</div>
</details>

<details>
<summary>deleteObject (deprecated)</summary>

<div>

Deletes an object by UUID without specifying the collection. Deprecated — use `deleteCollectionObject` instead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Unique UUID of the object to be deleted |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*DeleteObjectQueries</code> | No | Queries to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteObject("a3b4c5d6-e7f8-9012-abcd-ef1234567890");
```

</div>
</details>

<details>
<summary>updateObject (deprecated)</summary>

<div>

Partially updates an object by UUID without specifying the collection. Deprecated — use `updateCollectionObject` instead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Unique UUID of the object to be patched |
| `payload` | <code>WeaviateObject</code> | Yes | RFC 7396-style JSON merge patch containing the fields to update |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*UpdateObjectQueries</code> | No | Queries to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->updateObject("a3b4c5d6-e7f8-9012-abcd-ef1234567890", {
    properties: {"wordCount": 1500}
});
```

</div>
</details>

<details>
<summary>checkObjectExists (deprecated)</summary>

<div>

Checks if an object exists by UUID without specifying the collection. Deprecated — use `checkCollectionObjectExists` instead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Unique UUID of the object to check |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response result = check client->checkObjectExists("a3b4c5d6-e7f8-9012-abcd-ef1234567890");
```

**Sample response:**

```json
{}
</div>
</details>

<details>
<summary>replaceObjectReferences (deprecated)</summary>

<div>

Replaces all references on a property by object UUID without specifying the collection. Deprecated — use `replaceCollectionObjectReferences` instead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Unique UUID of the source object |
| `propertyName` | <code>string</code> | Yes | Unique name of the reference property of the source object |
| `payload` | <code>MultipleRef</code> | Yes | The new list of references |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*ReplaceObjectReferencesQueries</code> | No | Queries to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->replaceObjectReferences("a3b4c5d6-e7f8-9012-abcd-ef1234567890", "hasAuthor", [
    {beacon: "weaviate://localhost/Author/b4c5d6e7-f8a9-0123-bcde-f01234567891"}
]);
```

</div>
</details>

<details>
<summary>addObjectReference (deprecated)</summary>

<div>

Adds a single reference to a property by object UUID without specifying the collection. Deprecated — use `addCollectionObjectReference` instead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Unique UUID of the source object |
| `propertyName` | <code>string</code> | Yes | Unique name of the reference property of the source object |
| `payload` | <code>SingleRef</code> | Yes | The reference to add |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*AddObjectReferenceQueries</code> | No | Queries to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->addObjectReference("a3b4c5d6-e7f8-9012-abcd-ef1234567890", "hasAuthor", {
    beacon: "weaviate://localhost/Author/b4c5d6e7-f8a9-0123-bcde-f01234567891"
});
```

</div>
</details>

<details>
<summary>deleteObjectReference (deprecated)</summary>

<div>

Removes a specific reference from a property by object UUID without specifying the collection. Deprecated — use `deleteCollectionObjectReference` instead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Unique UUID of the source object |
| `propertyName` | <code>string</code> | Yes | Unique name of the reference property of the source object |
| `payload` | <code>SingleRef</code> | Yes | The reference to remove |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `queries` | <code>*DeleteObjectReferenceQueries</code> | No | Queries to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteObjectReference("a3b4c5d6-e7f8-9012-abcd-ef1234567890", "hasAuthor", {
    beacon: "weaviate://localhost/Author/b4c5d6e7-f8a9-0123-bcde-f01234567891"
});
```

</div>
</details>

<details>
<summary>getRoleUsers (deprecated)</summary>

<div>

Returns the names of users assigned to a role as a plain string array. Deprecated — use `getRoleUserAssignments` instead, which also returns the user type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The name of the role |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `string[]|error`

**Sample code:**

```ballerina
string[] result = check client->getRoleUsers("article-reader");
```

**Sample response:**

```json
["article-reader-user"]
```

</div>
</details>

<details>
<summary>getUserRoles (deprecated)</summary>

<div>

Returns all roles assigned to a user without filtering by user type. Deprecated — use `getUserRolesByType` instead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The name of the user |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `RolesListResponse|error`

**Sample code:**

```ballerina
weaviate:RolesListResponse result = check client->getUserRoles("article-reader-user");
```

**Sample response:**

```json
[
  {"name": "article-reader", "permissions": [{"action": "read_data"}]}
]
```

</div>
</details>