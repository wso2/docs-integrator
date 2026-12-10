---
connector: true
connector_name: "cloudmersive.security"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Cloudmersive Security connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Detect security threats in text and network inputs, including SQL injection, XSS, XXE, insecure deserialization, SSRF, and IP-based threats |

---

## Client

The `Client` provides operations to detect and block security threats in application input and network traffic, including injection attacks, scripting exploits, and malicious IP addresses.

### Configuration

#### `ApiKeysConfig`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `apikey` | <code>string</code> | Required | API Key Authentication |

#### `ConnectionConfig`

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
import ballerinax/cloudmersive.security;

configurable string apiKey = ?;

final security:Client securityClient = check new ({apikey: apiKey});
```

### Operations

#### Threat Detection

<details>
<summary>detectThreats</summary>

<div>

Automatically scans a text string for all major injection and scripting attack types in a single call, including SQL injection, XSS, XXE, SSRF, and insecure deserialization. Returns a breakdown of which threat types were detected and whether the overall input is clean.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | User-facing text input to scan |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `AutomaticThreatDetectionResult|error`

**Sample code:**

```ballerina
security:AutomaticThreatDetectionResult result = check securityClient->detectThreats("Hello, world!");
```

**Sample response:**

```json
{
  "ContainedSqlInjectionThreat": false,
  "ContainedSsrfThreat": false,
  "IsXML": false,
  "ContainedXxeThreat": false,
  "ContainedJsonInsecureDeserializationAttack": false,
  "ContainedXssThreat": false,
  "IsJSON": false,
  "Successful": true,
  "CleanResult": true,
  "OriginalInput": "Hello, world!",
  "IsURL": false
}
```

</div>
</details>

<details>
<summary>detectInsecureDeserialization</summary>

<div>

Checks a text string for Insecure Deserialization JSON (JID) attack patterns. Returns whether the input contained a detected insecure deserialization attack.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | User-facing text input to check |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `InsecureDeserializationResult|error`

**Sample code:**

```ballerina
security:InsecureDeserializationResult result = check securityClient->detectInsecureDeserialization("{\"name\": \"test\"}");
```

**Sample response:**

```json
{
  "ContainedJsonInsecureDeserializationAttack": false,
  "Successful": true,
  "OriginalInput": "{\"name\": \"test\"}"
}
```

</div>
</details>

<details>
<summary>checkSqlInjection</summary>

<div>

Checks a text string for SQL Injection (SQLI) attack patterns. Returns whether the input contained a SQL injection attempt along with the original input.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | User-facing text input to check |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `SqlInjectionResult|error`

**Sample code:**

```ballerina
security:SqlInjectionResult result = check securityClient->checkSqlInjection("John Doe");
```

**Sample response:**

```json
{
  "ContainedSqlInjectionAttack": false,
  "Successful": true,
  "OriginalInput": "John Doe"
}
```

</div>
</details>

<details>
<summary>protectXss</summary>

<div>

Scans a text string for Cross-Site Scripting (XSS) content and normalizes it by removing malicious payloads while preserving the safe portions of the input. Returns both the detection result and the sanitized output.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | User-facing text input to protect |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `XssProtectionResult|error`

**Sample code:**

```ballerina
security:XssProtectionResult result = check securityClient->protectXss("<script>alert('xss')</script>Hello world");
```

**Sample response:**

```json
{
  "NormalizedResult": "Hello world",
  "ContainedXss": true,
  "Successful": true,
  "OriginalInput": "<script>alert('xss')</script>Hello world"
}
```

</div>
</details>

<details>
<summary>checkXxe</summary>

<div>

Checks a text string for XML External Entity (XXE) attack patterns. Returns whether the input contained an XXE threat.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | User-facing text input to check |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `XxeDetectionResult|error`

**Sample code:**

```ballerina
security:XxeDetectionResult result = check securityClient->checkXxe("<?xml version=\"1.0\"?><data>test</data>");
```

**Sample response:**

```json
{
  "Successful": true,
  "ContainedXxe": false
}
```

</div>
</details>

#### Network Vetting

<details>
<summary>detectSsrf</summary>

<div>

Checks a URL for Server-Side Request Forgery (SSRF) risks. Supports configurable domain blocking to prevent access to internal or restricted domains. Returns the threat level and whether the URL is considered clean.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SsrfDetectionRequest</code> | Yes | Input URL request including the URL to validate and optional blocked domains |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `SsrfDetectionResponse|error`

**Sample code:**

```ballerina
security:SsrfDetectionResponse result = check securityClient->detectSsrf({
    uRL: "https://example.com/callback",
    blockedDomains: ["internal.company.com"]
});
```

**Sample response:**

```json
{
  "ThreatLevel": "None",
  "CleanURL": true
}
```

</div>
</details>

<details>
<summary>checkIpThreat</summary>

<div>

Checks an IP address against known threat intelligence lists, including botnets, web bots, and blocklists. Returns the threat type and whether the IP is flagged as a threat.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | IP address to check, e.g. `"55.55.55.55"`. The input is a string so be sure to enclose it in double-quotes |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `IpThreatResponse|error`

**Sample code:**

```ballerina
security:IpThreatResponse result = check securityClient->checkIpThreat("\"55.55.55.55\"");
```

**Sample response:**

```json
{
  "ThreatType": "Blocklist",
  "IsThreat": true
}
```

</div>
</details>

<details>
<summary>checkIpBot</summary>

<div>

Checks whether an IP address is associated with a known bot or automated robot client. Returns a boolean indicating if the IP is classified as a bot.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | IP address to check, e.g. `"55.55.55.55"`. The input is a string so be sure to enclose it in double-quotes |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `BotCheckResponse|error`

**Sample code:**

```ballerina
security:BotCheckResponse result = check securityClient->checkIpBot("\"55.55.55.55\"");
```

**Sample response:**

```json
{
  "IsBot": false
}
```

</div>
</details>

<details>
<summary>checkIpTorNode</summary>

<div>

Checks whether an IP address is a known Tor exit node. Returns a boolean indicating if the IP is part of the Tor anonymization network.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | IP address to check, e.g. `"55.55.55.55"`. The input is a string so be sure to enclose it in double-quotes |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `TorNodeCheckResponse|error`

**Sample code:**

```ballerina
security:TorNodeCheckResponse result = check securityClient->checkIpTorNode("\"55.55.55.55\"");
```

**Sample response:**

```json
{
  "IsTorNode": false
}
```

</div>
</details>