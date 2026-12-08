---
connector: true
connector_name: "apideck.proxy"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Apideck Proxy connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Forward HTTP requests to downstream SaaS services through the Apideck Unify platform with automatic credential injection from Apideck Vault |

---

## Client

Forwards HTTP requests to downstream SaaS services through Apideck Unify, automatically injecting the downstream credentials stored in Apideck Vault so your code only needs a single Apideck API key.

### Configuration

#### ApiKeysConfig

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `authorization` | <code>string</code> | Required | Bearer API key used to authenticate requests. Set the `Authorization` header to `Bearer YOUR_API_KEY_HERE`. Obtain your key from the Apideck application settings page. |
| `xApideckAppId` | <code>string</code> | Required | The ID of your Unify application. Set the `x-apideck-app-id` header. Available on the same Apideck settings page as the API key. |

#### ConnectionConfig

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client. |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol. |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol. |
| `timeout` | <code>decimal</code> | <code>30</code> | The maximum time to wait (in seconds) for a response before closing the connection. |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting `forwarded`/`x-forwarded` header. |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Configurations associated with redirection. |
| `poolConfig` | <code>http:PoolConfiguration</code> | Optional | Configurations associated with request pooling. |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching related configurations. |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Specifies the way of handling compression (`accept-encoding`) header. |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | Optional | Configurations associated with the behaviour of the Circuit Breaker. |
| `retryConfig` | <code>http:RetryConfig</code> | Optional | Configurations associated with retrying. |
| `cookieConfig` | <code>http:CookieConfig</code> | Optional | Configurations associated with cookies. |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | <code>&#123;&#125;</code> | Configurations associated with inbound response size limits. |
| `secureSocket` | <code>http:ClientSecureSocket</code> | Optional | SSL/TLS-related options. |
| `proxy` | <code>http:ProxyConfig</code> | Optional | Proxy server related options. |
| `socketConfig` | <code>http:ClientSocketConfig</code> | <code>&#123;&#125;</code> | Provides settings related to client socket configuration. |
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality provided by the constraint package. |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding on the client side. When enabled, `nil` values are treated as optional and absent fields are handled as `nilable` types. |

### Initializing the client

```ballerina
import ballerinax/apideck.proxy;

configurable string apiKey = ?;
configurable string appId = ?;

final proxy:Client apideck = check new ({
    authorization: apiKey,
    xApideckAppId: appId
});
```

### Operations

#### Proxy Operations

<details>
<summary>proxyGet</summary>

<div>

Forwards a GET request to the downstream service URL specified in the `x-apideck-downstream-url` header. Apideck injects the stored consumer credentials and returns the downstream response with its original status code, headers, and body.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers forwarded with the request. Use `x-apideck-consumer-id`, `x-apideck-service-id`, and `x-apideck-downstream-url` to route the request; optionally set `x-apideck-downstream-authorization` and `x-apideck-follow-redirects` to control downstream behavior. |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
map<string|string[]> headers = {
    "x-apideck-consumer-id": consumerId,
    "x-apideck-service-id": serviceId,
    "x-apideck-downstream-url": "https://api.crm.example.com/companies"
};
http:Response response = check apideck->proxyGet(headers);
```

**Sample response:**

```json
{
  "status": "OK",
  "data": [
    {
      "id": "comp_01",
      "name": "Acme Corp",
      "website": "https://acme.example.com"
    },
    {
      "id": "comp_02",
      "name": "Globex",
      "website": "https://globex.example.com"
    }
  ]
}
```

</div>
</details>

<details>
<summary>proxyPost</summary>

<div>

Forwards a POST request with a body to the downstream service URL specified in the `x-apideck-downstream-url` header. The body can be a JSON object, a plain string, or an array of JSON objects. Apideck injects the stored consumer credentials and returns the downstream response.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ProxyRequestBody</code> | Yes | The request body forwarded to the downstream service. Accepts a JSON object (`ProxyRequestObject`), a plain string (`ProxyRequestString`), or an array of JSON objects (`ProxyRequestObjectArray`). |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers forwarded with the request. Use `x-apideck-consumer-id`, `x-apideck-service-id`, and `x-apideck-downstream-url` to route the request. |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
proxy:ProxyRequestBody company = {"name": "Acme Corp", "website": "https://acme.example.com"};
map<string|string[]> headers = {
    "x-apideck-consumer-id": consumerId,
    "x-apideck-service-id": serviceId,
    "x-apideck-downstream-url": "https://api.crm.example.com/companies"
};
http:Response response = check apideck->proxyPost(company, headers);
```

**Sample response:**

```json
{
  "status": "OK",
  "data": {
    "id": "comp_03"
  }
}
```

</div>
</details>

<details>
<summary>proxyPut</summary>

<div>

Forwards a PUT request with a body to the downstream service URL specified in the `x-apideck-downstream-url` header. Use this to fully replace a downstream resource. Apideck injects the stored consumer credentials and returns the downstream response.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ProxyRequestBody</code> | Yes | The request body forwarded to the downstream service. Accepts a JSON object (`ProxyRequestObject`), a plain string (`ProxyRequestString`), or an array of JSON objects (`ProxyRequestObjectArray`). |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers forwarded with the request. Use `x-apideck-consumer-id`, `x-apideck-service-id`, and `x-apideck-downstream-url` to route the request. |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
proxy:ProxyRequestBody updated = {"name": "Acme Corp Renamed", "website": "https://acme-new.example.com"};
map<string|string[]> headers = {
    "x-apideck-consumer-id": consumerId,
    "x-apideck-service-id": serviceId,
    "x-apideck-downstream-url": "https://api.crm.example.com/companies/comp_03"
};
http:Response response = check apideck->proxyPut(updated, headers);
```

**Sample response:**

```json
{
  "status": "OK",
  "data": {
    "id": "comp_03"
  }
}
```

</div>
</details>

<details>
<summary>proxyPatch</summary>

<div>

Forwards a PATCH request with a body to the downstream service URL specified in the `x-apideck-downstream-url` header. Use this to partially update a downstream resource. Apideck injects the stored consumer credentials and returns the downstream response.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ProxyRequestBody</code> | Yes | The request body forwarded to the downstream service. Accepts a JSON object (`ProxyRequestObject`), a plain string (`ProxyRequestString`), or an array of JSON objects (`ProxyRequestObjectArray`). |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers forwarded with the request. Use `x-apideck-consumer-id`, `x-apideck-service-id`, and `x-apideck-downstream-url` to route the request. |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
proxy:ProxyRequestBody update = {"name": "Globex Renamed"};
map<string|string[]> headers = {
    "x-apideck-consumer-id": consumerId,
    "x-apideck-service-id": serviceId,
    "x-apideck-downstream-url": "https://api.crm.example.com/companies/comp_02"
};
http:Response response = check apideck->proxyPatch(update, headers);
```

**Sample response:**

```json
{
  "status": "OK",
  "data": {
    "id": "comp_02"
  }
}
```

</div>
</details>

<details>
<summary>proxyDelete</summary>

<div>

Forwards a DELETE request to the downstream service URL specified in the `x-apideck-downstream-url` header. Apideck injects the stored consumer credentials and returns the downstream response with its original status code and body.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers forwarded with the request. Use `x-apideck-consumer-id`, `x-apideck-service-id`, and `x-apideck-downstream-url` to route the request. |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
map<string|string[]> headers = {
    "x-apideck-consumer-id": consumerId,
    "x-apideck-service-id": serviceId,
    "x-apideck-downstream-url": "https://api.crm.example.com/companies/comp_01"
};
http:Response response = check apideck->proxyDelete(headers);
```

**Sample response:**

```json
{
  "status": "OK",
  "data": {
    "id": "comp_01"
  }
}
```

</div>
</details>

<details>
<summary>proxyOptions</summary>

<div>

Forwards an OPTIONS request to the downstream service URL specified in the `x-apideck-downstream-url` header to discover which HTTP methods the endpoint supports. Apideck injects the stored consumer credentials and returns the downstream response.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers forwarded with the request. Use `x-apideck-consumer-id`, `x-apideck-service-id`, and `x-apideck-downstream-url` to route the request. |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
map<string|string[]> headers = {
    "x-apideck-consumer-id": consumerId,
    "x-apideck-service-id": serviceId,
    "x-apideck-downstream-url": "https://api.crm.example.com/companies/comp_01"
};
http:Response response = check apideck->proxyOptions(headers);
```

**Sample response:**

```json
{
  "status": "OK",
  "data": {
    "allow": "GET, POST, PUT, PATCH, DELETE, OPTIONS"
  }
}
```

</div>
</details>