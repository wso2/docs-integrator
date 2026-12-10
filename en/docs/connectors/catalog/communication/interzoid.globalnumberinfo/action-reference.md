---
connector: true
connector_name: "interzoid.globalnumberinfo"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Interzoid Global Number Info connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Retrieve geographic and demographic information for international telephone numbers, including country, region, city, language, and mobile device identification. |

---

## Client

Retrieves geographic, demographic, and mobile device information for international telephone numbers using the Interzoid Get Global Phone Number Information API.

### Configuration

**ApiKeysConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `license` | <code>string</code> | Required | Your Interzoid license API key. Register at www.interzoid.com/register |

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
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding; `nil` values are treated as optional and absent fields as `nilable` types |

### Initializing the client

```ballerina
import ballerinax/interzoid.globalnumberinfo as gni;

gni:ApiKeysConfig apiKeyConfig = {
    license: "<YOUR_LICENSE_KEY>"
};
gni:Client globalNumberInfoClient = check new (apiKeyConfig);
```

### Operations

#### Global Number Lookup

<details>
<summary>getGlobalNumberInfo</summary>

<div>

Returns geographic and demographic information for an international telephone number, including the associated country, region, primary city, primary and secondary languages spoken in the area, a mobile device indicator, a country wealth indicator, and the number of remaining API credits.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `intlnumber` | <code>string</code> | Yes | International telephone number with country code to retrieve information for |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `GlobalNumberInfo|error`

**Sample code:**

```ballerina
gni:GlobalNumberInfo info = check globalNumberInfoClient->getGlobalNumberInfo(intlnumber = "+14155552671");
```

**Sample response:**

```json
{
  "Country": "United States",
  "Region": "California",
  "PrimaryCity": "San Francisco",
  "PrimaryLanguage": "English",
  "Language2": "Spanish",
  "Language3": "Chinese",
  "Mobile": "Yes",
  "Wealth": "High",
  "Code": "Success",
  "Credits": "2500"
}
```

</div>
</details>