---
connector: true
connector_name: "interzoid.emailinfo"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Interzoid Email Info connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Validates an email address and returns domain intelligence, deliverability status, and organizational enrichment data. |

---

## Client

Validates email addresses and retrieves domain intelligence, organizational data, and deliverability information for a given email address.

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
import ballerinax/interzoid.emailinfo;

emailinfo:ApiKeysConfig apiKeyConfig = {
    license: "<YOUR_LICENSE_KEY>"
};
emailinfo:Client emailInfoClient = check new (apiKeyConfig);
```

### Operations

#### Email Validation and Domain Intelligence

<details>
<summary>getEmailInfo</summary>

<div>

Retrieves detailed validation and enrichment data for a given email address, including deliverability status, domain ownership, organizational details (company name, description, revenue, headcount, headquarters), geolocation, social media handle, and remaining API credits.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `email` | <code>string</code> | Yes | The email address to retrieve information for |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `EmailInfo|error`

**Sample code:**

```ballerina
emailinfo:EmailInfo info = check emailInfoClient->getEmailInfo(email = "user@example.com");
```

**Sample response:**

```json
{
  "Email": "user@amazon.com",
  "Response": "valid",
  "Info": "mail server ok",
  "Domain": "amazon.com",
  "IsGovernment": "",
  "IsEducational": "",
  "IsOrganizational": "",
  "IsDisposable": "",
  "IsVulgar": "",
  "IsGeneric": "",
  "Geolocation": "",
  "DomainOwner": "Amazon.com, Inc.",
  "XHandle": "@amazon",
  "Organization": "Amazon.com, Inc.",
  "Revenue": "469.8 billion USD (2021)",
  "Employees": "1540000",
  "HeadquartersCountry": "United States",
  "HeadquartersCity": "Seattle, Washington",
  "Currency": "USD",
  "Rate": "1.000",
  "Description": "Amazon is a global e-commerce and cloud computing company.",
  "Code": "Success",
  "Credits": 206513
}
```

</div>
</details>