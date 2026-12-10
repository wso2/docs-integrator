---
connector: true
connector_name: "interzoid.statedata"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Interzoid Statedata connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Standardizes state and province names and returns their two-letter abbreviations using AI-driven algorithms and knowledge bases. |

---

## Client

Standardizes state and province names and returns their official two-letter abbreviations using AI-driven algorithms and knowledge bases.

### Configuration

#### ApiKeysConfig

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `license` | <code>string</code> | Required | Interzoid API license key supplied as the license query parameter |

#### ConnectionConfig

| Field | Type | Default | Description |
|-------|------|---------|-------------|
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
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding on the client side. When enabled, `nil` values are treated as optional, and absent fields are handled as `nilable` types. Enabled by default |

### Initializing the client

```ballerina
import ballerinax/interzoid.statedata;

statedata:ApiKeysConfig apiKeyConfig = {
    license: "<license-key>"
};
statedata:Client statedataClient = check new (apiKeyConfig);
```

### Operations

#### State Standardization

<details>
<summary>getStateAbbreviation</summary>

<div>

Returns the standardized state or province name along with its official two-letter abbreviation for a given free-form input, using the specified AI model and algorithm. The response also includes the remaining API license credits.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `state` | <code>string</code> | Yes | The state or province name to standardize and abbreviate |
| `algorithm` | <code>string</code> | Yes | The algorithm and AI model used to standardize the state or province name (e.g., `ai-medium`) |
| `headers` | `map<string\|string[]>` | No | Headers to be sent with the request |

**Returns:** `StateAbbreviationResponse|error`

**Sample code:**

```ballerina
statedata:StateAbbreviationResponse result = check statedataClient->getStateAbbreviation(state = "Ohio", algorithm = "ai-medium");
```

**Sample response:**

```json
{
  "State": "Ohio",
  "Abbreviation": "OH",
  "Code": "Success",
  "Credits": 1000
}
```

</div>
</details>