---
connector: true
connector_name: "interzoid.currencyrate"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Interzoid Currency Rate connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Retrieve live currency exchange rates for a given currency symbol |

---

## Client

The `Client` connects to the Interzoid Live Currency Exchange Rates API to retrieve real-time exchange rate data for a specified currency symbol.

### Configuration

**ApiKeysConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `license` | <code>string</code> | Required | Interzoid API license key supplied as the license query parameter |

**ConnectionConfig**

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
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality which provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding on the client side. When enabled, `nil` values are treated as optional, and absent fields are handled as `nilable` types |

### Initializing the client

```ballerina
import ballerinax/interzoid.currencyrate;

currencyrate:ApiKeysConfig apiKeysConfig = {
    license: "<API_LICENSE_KEY>"
};
currencyrate:Client client = check new (apiKeysConfig);
```

### Operations

#### Currency Rate Operations

<details>
<summary>Retrieve Live Currency Exchange Rate</summary>

<div>

Retrieves the live currency exchange rate for a specified currency symbol, returning the currency name, associated country or region, current exchange rate, and remaining API license credits.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `symbol` | <code>string</code> | Yes | The currency symbol for which the exchange rate is retrieved (e.g., EUR, USD) |

**Returns:** `CurrencyRate|error`

**Sample code:**

```ballerina
currencyrate:CurrencyRate rate = check client->getCurrencyRate(symbol = "EUR");
```

**Sample response:**

```json
{
  "Symbol": "EUR",
  "Name": "Euro",
  "Country": "European Union",
  "Rate": "1.0821",
  "Credits": 9950,
  "Code": "Success"
}
```

</div>
</details>
