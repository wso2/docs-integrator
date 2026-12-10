---
connector: true
connector_name: "bintable"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Bintable connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Look up card information from a Bank Identification Number (BIN) and check account balance and expiry using the Bintable API. |

---

## Client

Look up card metadata from a Bank Identification Number (BIN) and check the remaining account balance and expiry using the Bintable API.

### Configuration

**ApiKeysConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `apiKey` | <code>string</code> | Required | The API key, which you can get from the bintable.com website. |

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client. |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol. |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol. |
| `timeout` | <code>decimal</code> | <code>30</code> | The maximum time to wait (in seconds) for a response before closing the connection. |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting `forwarded`/`x-forwarded` header. |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Configurations associated with Redirection. |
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
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding on the client side. When enabled, `nil` values are treated as optional, and absent fields are handled as `nilable` types. |

### Initializing the client

```ballerina
import ballerinax/bintable;

bintable:ApiKeysConfig config = {
    apiKey: "<your-api-key>"
};
bintable:Client bintableClient = check new (config);
```

### Operations

#### BIN Lookup and Account Management

<details>
<summary>lookupBin</summary>

<div>

Looks up card information from a Bank Identification Number (BIN), returning the card brand, type, issuer, and country details associated with the leading digits of a payment card number.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bin` | <code>string</code> | Yes | The BIN code (leading digits of the card number) to look up. |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request. |

**Returns:** `ResponseItem|error`

**Sample code:**

```ballerina
bintable:ResponseItem result = check bintableClient->lookupBin("45717360");
```

**Sample response:**

```json
{
  "result": 1,
  "message": "SUCCESS",
  "data": {
    "bin": "45717360",
    "brand": "VISA",
    "sub_brand": "",
    "country_code": "US",
    "country_name": "United States",
    "country_flag": "🇺🇸",
    "bank_name": "Chase",
    "card_type": "CREDIT",
    "card_level": "CLASSIC",
    "currency": "USD",
    "latitude": 37.09024,
    "longitude": -95.712891,
    "query_time": "0ms",
    "apis_called": 1,
    "apis_remaining": 999
  }
}
```

</div>
</details>

<details>
<summary>getBalance</summary>

<div>

Checks the remaining account balance and package expiry for the authenticated Bintable API key, allowing callers to verify that lookups are still available before spending them.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request. |

**Returns:** `ResponseItem|error`

**Sample code:**

```ballerina
bintable:ResponseItem result = check bintableClient->getBalance();
```

**Sample response:**

```json
{
  "result": 1,
  "message": "SUCCESS",
  "data": {
    "balance": 950,
    "expiry_date": "2025-12-31",
    "package_name": "Starter"
  }
}
```

</div>
</details>