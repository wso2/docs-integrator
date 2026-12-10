---
connector: true
connector_name: "bitly"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Bitly connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Interact with the full Bitly v4 API — shorten and manage Bitlinks, read click and engagement analytics, manage groups, organisations, campaigns, channels, QR codes, Bitly Pages, webhooks, and custom domains |

---

## Client

The `bitly:Client` provides typed access to all areas of the Bitly v4 REST API, including link management, analytics, QR codes, Bitly Pages, campaigns, channels, webhooks, and account administration.

### Configuration

`ConnectionConfig`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:BearerTokenConfig</code> | Required | Bearer token configuration for Bitly personal access token authentication |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | Maximum time in seconds to wait for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting the `forwarded`/`x-forwarded` header |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Configurations associated with redirection |
| `poolConfig` | <code>http:PoolConfiguration</code> | Optional | Configurations associated with request pooling |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching related configurations |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Specifies the way of handling the `accept-encoding` header |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | Optional | Configurations associated with the circuit breaker behaviour |
| `retryConfig` | <code>http:RetryConfig</code> | Optional | Configurations associated with retrying |
| `cookieConfig` | <code>http:CookieConfig</code> | Optional | Configurations associated with cookies |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | <code>&#123;&#125;</code> | Configurations associated with inbound response size limits |
| `secureSocket` | <code>http:ClientSecureSocket</code> | Optional | SSL/TLS-related options |
| `proxy` | <code>http:ProxyConfig</code> | Optional | Proxy server related options |
| `socketConfig` | <code>http:ClientSocketConfig</code> | <code>&#123;&#125;</code> | Provides settings related to client socket configuration |
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding; nil values are treated as optional and absent fields as nilable types |

### Initializing the client

```ballerina
import ballerinax/bitly;

bitly:ConnectionConfig config = {
    auth: {token: "<BITLY_ACCESS_TOKEN>"}
};
bitly:Client bitlyClient = check new (config);
```

### Operations

#### Bitlinks

<details>
<summary>createBitlink</summary>

<div>

Shortens a long URL into a Bitlink, optionally specifying the domain and group to create the link in.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Shorten</code> | Yes | Long URL to shorten, with optional domain and group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `ShortenBitlinkBody|error`

**Sample code:**

```ballerina
bitly:ShortenBitlinkBody result = check bitlyClient->createBitlink({
    longUrl: "https://www.example.com/my/very/long/url",
    groupGuid: "Ba1bc23dE4F"
});
```

**Sample response:**

```json
{
  "id": "bit.ly/3zBfGpQ",
  "link": "https://bit.ly/3zBfGpQ",
  "long_url": "https://www.example.com/my/very/long/url",
  "title": "",
  "archived": false,
  "created_at": "2026-01-15T10:30:00+0000",
  "modified_at": "2026-01-15T10:30:00+0000",
  "tags": [],
  "deeplinks": []
}
```

</div>
</details>

<details>
<summary>createFullBitlink</summary>

<div>

Creates a Bitlink with a full set of metadata including title, tags, deep links, custom keyword, and expiration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>FullShorten</code> | Yes | Details of the Bitlink to create, such as the long URL, domain, title, tags and deep links |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `BitlinkBody|error`

**Sample code:**

```ballerina
bitly:BitlinkBody result = check bitlyClient->createFullBitlink({
    longUrl: "https://www.example.com/campaign/landing",
    groupGuid: "Ba1bc23dE4F",
    title: "Campaign landing page",
    tags: ["campaign", "example"]
});
```

**Sample response:**

```json
{
  "id": "bit.ly/3zBfGpQ",
  "link": "https://bit.ly/3zBfGpQ",
  "long_url": "https://www.example.com/campaign/landing",
  "title": "Campaign landing page",
  "archived": false,
  "created_at": "2026-01-15T10:30:00+0000",
  "modified_at": "2026-01-15T10:30:00+0000",
  "tags": ["campaign", "example"],
  "deeplinks": []
}
```

</div>
</details>

<details>
<summary>getBitlink</summary>

<div>

Retrieves the details of an existing Bitlink by its ID (domain/hash).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bitlink` | <code>string</code> | Yes | A Bitlink made of the domain and hash, e.g. `bit.ly/3zBfGpQ` |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `BitlinkBody|error`

**Sample code:**

```ballerina
bitly:BitlinkBody result = check bitlyClient->getBitlink("bit.ly/3zBfGpQ");
```

**Sample response:**

```json
{
  "id": "bit.ly/3zBfGpQ",
  "link": "https://bit.ly/3zBfGpQ",
  "long_url": "https://www.example.com/campaign/landing",
  "title": "Campaign landing page",
  "archived": false,
  "created_at": "2026-01-15T10:30:00+0000",
  "modified_at": "2026-01-15T10:30:00+0000",
  "tags": ["campaign"],
  "deeplinks": []
}
```

</div>
</details>

<details>
<summary>deleteBitlink</summary>

<div>

Deletes a Bitlink. Returns a deletion response indicating the outcome.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bitlink` | <code>string</code> | Yes | A Bitlink made of the domain and hash |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `LinkDeletionResponse|error`

**Sample code:**

```ballerina
bitly:LinkDeletionResponse result = check bitlyClient->deleteBitlink("bit.ly/3zBfGpQ");
```

**Sample response:**

```json
{
  "message": "DELETED"
}
```

</div>
</details>

<details>
<summary>updateBitlink</summary>

<div>

Updates Bitlink fields such as the title, tags, archived state, deep links, and expiration timestamp.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bitlink` | <code>string</code> | Yes | A Bitlink made of the domain and hash |
| `payload` | <code>BitlinkUpdateBody</code> | Yes | Bitlink fields to change |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `BitlinkBody|error`

**Sample code:**

```ballerina
bitly:BitlinkBody result = check bitlyClient->updateBitlink("bit.ly/3zBfGpQ", {
    tags: ["campaign", "example"],
    title: "Updated title"
});
```

**Sample response:**

```json
{
  "id": "bit.ly/3zBfGpQ",
  "link": "https://bit.ly/3zBfGpQ",
  "long_url": "https://www.example.com/campaign/landing",
  "title": "Updated title",
  "archived": false,
  "tags": ["campaign", "example"],
  "created_at": "2026-01-15T10:30:00+0000",
  "modified_at": "2026-01-16T08:00:00+0000"
}
```

</div>
</details>

<details>
<summary>expandBitlink</summary>

<div>

Expands a Bitlink back to its original long URL.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ExpandBitlink</code> | Yes | Bitlink to expand back to its long URL |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `ExpandedBitlink|error`

**Sample code:**

```ballerina
bitly:ExpandedBitlink result = check bitlyClient->expandBitlink({
    bitlinkId: "bit.ly/3zBfGpQ"
});
```

**Sample response:**

```json
{
  "id": "bit.ly/3zBfGpQ",
  "link": "https://bit.ly/3zBfGpQ",
  "long_url": "https://www.example.com/campaign/landing",
  "created_at": "2026-01-15T10:30:00+0000"
}
```

</div>
</details>

#### Bitlink Analytics

<details>
<summary>getClicksForBitlink</summary>

<div>

Returns time-series click counts for a Bitlink over a specified time window.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bitlink` | <code>string</code> | Yes | A Bitlink made of the domain and hash |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetClicksForBitlinkQueries</code> | No | Query parameters: `unit` (required), `units`, `unitReference` |

**Returns:** `Clicks|error`

**Sample code:**

```ballerina
bitly:Clicks result = check bitlyClient->getClicksForBitlink("bit.ly/3zBfGpQ", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "unit_reference": "2026-01-15T00:00:00+0000",
  "link_clicks": [
    {"date": "2026-01-15T00:00:00+0000", "clicks": 42},
    {"date": "2026-01-14T00:00:00+0000", "clicks": 38}
  ]
}
```

</div>
</details>

<details>
<summary>getClicksSummaryForBitlink</summary>

<div>

Returns a summary of total clicks for a Bitlink over a specified time window.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bitlink` | <code>string</code> | Yes | A Bitlink made of the domain and hash |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetClicksSummaryForBitlinkQueries</code> | No | Query parameters: `unit` (required), `units`, `unitReference` |

**Returns:** `ClicksSummary|error`

**Sample code:**

```ballerina
bitly:ClicksSummary result = check bitlyClient->getClicksSummaryForBitlink("bit.ly/3zBfGpQ", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "unit_reference": "2026-01-15T00:00:00+0000",
  "total_clicks": 1248
}
```

</div>
</details>

<details>
<summary>getEngagements</summary>

<div>

Returns time-series engagement counts (clicks plus QR scans) for a Bitlink over a specified time window.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bitlink` | <code>string</code> | Yes | A Bitlink made of the domain and hash |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetEngagementsQueries</code> | No | Query parameters: `unit` (required), `units`, `unitReference` |

**Returns:** `TotalEngagements|error`

**Sample code:**

```ballerina
bitly:TotalEngagements result = check bitlyClient->getEngagements("bit.ly/3zBfGpQ", unit = "day", units = 7);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 7,
  "unit_reference": "2026-01-15T00:00:00+0000",
  "engagements": [
    {"date": "2026-01-15T00:00:00+0000", "clicks": 42, "scans": 5}
  ]
}
```

</div>
</details>

<details>
<summary>getEngagementsSummary</summary>

<div>

Returns a summary of total engagements (clicks plus scans) for a Bitlink over a specified time window.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bitlink` | <code>string</code> | Yes | A Bitlink made of the domain and hash |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetEngagementsSummaryQueries</code> | No | Query parameters: `unit` (required), `units`, `unitReference` |

**Returns:** `TotalEngagementsSummary|error`

**Sample code:**

```ballerina
bitly:TotalEngagementsSummary result = check bitlyClient->getEngagementsSummary("bit.ly/3zBfGpQ", unit = "day", units = 7);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 7,
  "unit_reference": "2026-01-15T00:00:00+0000",
  "total_engagements": 329,
  "engagements": {"clicks": 310, "scans": 19}
}
```

</div>
</details>

<details>
<summary>getAgenticTrafficForBitlink</summary>

<div>

Returns agentic (AI agent) traffic metrics for a Bitlink over a specified time window.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bitlink` | <code>string</code> | Yes | A Bitlink made of the domain and hash |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetAgenticTrafficForBitlinkQueries</code> | No | Query parameters: `unit` (required), `units`, `unitReference` |

**Returns:** `ClickMetrics|error`

**Sample code:**

```ballerina
bitly:ClickMetrics result = check bitlyClient->getAgenticTrafficForBitlink("bit.ly/3zBfGpQ", unit = "day", units = 7);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 7,
  "unit_reference": "2026-01-15T00:00:00+0000",
  "facet": "agentic_traffic",
  "metrics": [
    {"value": "GPTBot", "clicks": 12},
    {"value": "ClaudeBot", "clicks": 8}
  ]
}
```

</div>
</details>

<details>
<summary>getMetricsForBitlinkByCountries</summary>

<div>

Returns click metrics for a Bitlink broken down by country.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bitlink` | <code>string</code> | Yes | A Bitlink made of the domain and hash |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetMetricsForBitlinkByCountriesQueries</code> | No | Query parameters: `unit` (required), `units`, `size`, `unitReference` |

**Returns:** `ClickMetrics|error`

**Sample code:**

```ballerina
bitly:ClickMetrics result = check bitlyClient->getMetricsForBitlinkByCountries("bit.ly/3zBfGpQ", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "facet": "countries",
  "metrics": [
    {"value": "US", "clicks": 450},
    {"value": "GB", "clicks": 120},
    {"value": "DE", "clicks": 85}
  ]
}
```

</div>
</details>

<details>
<summary>getMetricsForBitlinkByCities</summary>

<div>

Returns click metrics for a Bitlink broken down by city.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bitlink` | <code>string</code> | Yes | A Bitlink made of the domain and hash |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetMetricsForBitlinkByCitiesQueries</code> | No | Query parameters: `unit` (required), `units`, `size`, `unitReference` |

**Returns:** `CityMetrics|error`

**Sample code:**

```ballerina
bitly:CityMetrics result = check bitlyClient->getMetricsForBitlinkByCities("bit.ly/3zBfGpQ", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "facet": "cities",
  "metrics": [
    {"city": "New York", "country": "US", "region": "NY", "clicks": 110},
    {"city": "London", "country": "GB", "region": "ENG", "clicks": 65}
  ]
}
```

</div>
</details>

<details>
<summary>getMetricsForBitlinkByDevices</summary>

<div>

Returns click metrics for a Bitlink broken down by device type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bitlink` | <code>string</code> | Yes | A Bitlink made of the domain and hash |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetMetricsForBitlinkByDevicesQueries</code> | No | Query parameters: `unit` (required), `units`, `size`, `unitReference` |

**Returns:** `DeviceMetrics|error`

**Sample code:**

```ballerina
bitly:DeviceMetrics result = check bitlyClient->getMetricsForBitlinkByDevices("bit.ly/3zBfGpQ", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "facet": "devices",
  "metrics": [
    {"device_type": "mobile", "clicks": 720},
    {"device_type": "desktop", "clicks": 430},
    {"device_type": "tablet", "clicks": 98}
  ]
}
```

</div>
</details>

<details>
<summary>getMetricsForBitlinkByReferrers</summary>

<div>

Returns click metrics for a Bitlink broken down by referrer URL.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bitlink` | <code>string</code> | Yes | A Bitlink made of the domain and hash |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetMetricsForBitlinkByReferrersQueries</code> | No | Query parameters: `unit` (required), `units`, `size`, `unitReference` |

**Returns:** `ClickMetrics|error`

**Sample code:**

```ballerina
bitly:ClickMetrics result = check bitlyClient->getMetricsForBitlinkByReferrers("bit.ly/3zBfGpQ", unit = "day", units = 7);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 7,
  "facet": "referrers",
  "metrics": [
    {"value": "direct", "clicks": 310},
    {"value": "twitter.com", "clicks": 95}
  ]
}
```

</div>
</details>

<details>
<summary>getMetricsForBitlinkByReferrerName</summary>

<div>

Returns click metrics for a Bitlink broken down by referrer name.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bitlink` | <code>string</code> | Yes | A Bitlink made of the domain and hash |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetMetricsForBitlinkByReferrerNameQueries</code> | No | Query parameters: `unit` (required), `units`, `size`, `unitReference` |

**Returns:** `ClickMetrics|error`

**Sample code:**

```ballerina
bitly:ClickMetrics result = check bitlyClient->getMetricsForBitlinkByReferrerName("bit.ly/3zBfGpQ", unit = "day", units = 7);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 7,
  "facet": "referrer_name",
  "metrics": [
    {"value": "Twitter", "clicks": 95},
    {"value": "Facebook", "clicks": 42}
  ]
}
```

</div>
</details>

<details>
<summary>getBitlinkReferringDomains</summary>

<div>

Returns click metrics for a Bitlink broken down by referring domain.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bitlink` | <code>string</code> | Yes | A Bitlink made of the domain and hash |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetBitlinkReferringDomainsQueries</code> | No | Query parameters: `unit` (required), `units`, `size`, `unitReference` |

**Returns:** `ClickMetrics|error`

**Sample code:**

```ballerina
bitly:ClickMetrics result = check bitlyClient->getBitlinkReferringDomains("bit.ly/3zBfGpQ", unit = "day", units = 7);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 7,
  "facet": "referring_domains",
  "metrics": [
    {"value": "twitter.com", "clicks": 95},
    {"value": "linkedin.com", "clicks": 48}
  ]
}
```

</div>
</details>

<details>
<summary>getBitlinkReferrersByDomains</summary>

<div>

Returns click metrics for a Bitlink broken down by referrers grouped within each referring domain.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `bitlink` | <code>string</code> | Yes | A Bitlink made of the domain and hash |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetBitlinkReferrersByDomainsQueries</code> | No | Query parameters: `unit` (required), `units`, `size`, `unitReference` |

**Returns:** `ReferrersByDomains|error`

**Sample code:**

```ballerina
bitly:ReferrersByDomains result = check bitlyClient->getBitlinkReferrersByDomains("bit.ly/3zBfGpQ", unit = "day", units = 7);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 7,
  "facet": "referrers_by_domains",
  "referrers_by_domain": [
    {
      "network": "twitter.com",
      "referrers": [
        {"value": "https://t.co/abc", "clicks": 60},
        {"value": "https://twitter.com/home", "clicks": 35}
      ]
    }
  ]
}
```

</div>
</details>

#### Custom Bitlinks

<details>
<summary>addCustomBitlink</summary>

<div>

Attaches a custom back-half keyword to an existing Bitlink, creating a custom Bitlink.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AddCustomBitlink</code> | Yes | Bitlink and the custom Bitlink back-half to attach to it |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `CustomBitlink|error`

**Sample code:**

```ballerina
bitly:CustomBitlink result = check bitlyClient->addCustomBitlink({
    bitlinkId: "bit.ly/3zBfGpQ",
    customBitlink: "example.com/my-campaign"
});
```

**Sample response:**

```json
{
  "custom_bitlink": "example.com/my-campaign",
  "bitlink_id": "bit.ly/3zBfGpQ",
  "references": {
    "bitlink": "https://api-ssl.bitly.com/v4/bitlinks/bit.ly/3zBfGpQ"
  }
}
```

</div>
</details>

<details>
<summary>getCustomBitlink</summary>

<div>

Retrieves the details of an existing custom Bitlink.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customBitlink` | <code>string</code> | Yes | A custom Bitlink made of the domain and keyword |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `CustomBitlink|error`

**Sample code:**

```ballerina
bitly:CustomBitlink result = check bitlyClient->getCustomBitlink("example.com/my-campaign");
```

**Sample response:**

```json
{
  "custom_bitlink": "example.com/my-campaign",
  "bitlink_id": "bit.ly/3zBfGpQ",
  "references": {
    "bitlink": "https://api-ssl.bitly.com/v4/bitlinks/bit.ly/3zBfGpQ"
  }
}
```

</div>
</details>

<details>
<summary>updateCustomBitlink</summary>

<div>

Changes the Bitlink that a custom Bitlink points to.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customBitlink` | <code>string</code> | Yes | A custom Bitlink made of the domain and keyword |
| `payload` | <code>UpdateCustomBitlink</code> | Yes | Bitlink that the custom Bitlink should point to |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `CustomBitlink|error`

**Sample code:**

```ballerina
bitly:CustomBitlink result = check bitlyClient->updateCustomBitlink("example.com/my-campaign", {
    bitlinkId: "bit.ly/4aCdHiJ"
});
```

**Sample response:**

```json
{
  "custom_bitlink": "example.com/my-campaign",
  "bitlink_id": "bit.ly/4aCdHiJ",
  "references": {
    "bitlink": "https://api-ssl.bitly.com/v4/bitlinks/bit.ly/4aCdHiJ"
  }
}
```

</div>
</details>

<details>
<summary>getCustomBitlinkMetricsByDestination</summary>

<div>

Returns click metrics for a custom Bitlink broken down by destination Bitlink.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customBitlink` | <code>string</code> | Yes | A custom Bitlink made of the domain and keyword |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetCustomBitlinkMetricsByDestinationQueries</code> | No | Query parameters: `unit` (required), `units`, `unitReference` |

**Returns:** `ClickMetrics|error`

**Sample code:**

```ballerina
bitly:ClickMetrics result = check bitlyClient->getCustomBitlinkMetricsByDestination("example.com/my-campaign", unit = "day", units = 7);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 7,
  "facet": "destinations",
  "metrics": [
    {"value": "bit.ly/3zBfGpQ", "clicks": 320},
    {"value": "bit.ly/4aCdHiJ", "clicks": 115}
  ]
}
```

</div>
</details>

<details>
<summary>getClicksForCustomBitlink</summary>

<div>

Returns time-series click counts for a custom Bitlink across its entire history of destination changes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customBitlink` | <code>string</code> | Yes | A custom Bitlink made of the domain and keyword |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetClicksForCustomBitlinkQueries</code> | No | Query parameters: `unit` (required), `units`, `unitReference` |

**Returns:** `Clicks|error`

**Sample code:**

```ballerina
bitly:Clicks result = check bitlyClient->getClicksForCustomBitlink("example.com/my-campaign", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "unit_reference": "2026-01-15T00:00:00+0000",
  "link_clicks": [
    {"date": "2026-01-15T00:00:00+0000", "clicks": 72},
    {"date": "2026-01-14T00:00:00+0000", "clicks": 58}
  ]
}
```

</div>
</details>

#### Groups

<details>
<summary>getGroups</summary>

<div>

Retrieves all groups accessible to the authenticated user, optionally filtered by organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetGroupsQueries</code> | No | Query parameters: `organizationGuid` |

**Returns:** `Groups|error`

**Sample code:**

```ballerina
bitly:Groups result = check bitlyClient->getGroups();
```

**Sample response:**

```json
{
  "groups": [
    {
      "guid": "Ba1bc23dE4F",
      "name": "My Group",
      "is_active": true,
      "role": "admin",
      "organization_guid": "Or4bc23dE4G",
      "bsds": [],
      "created": "2024-06-01T12:00:00+0000",
      "modified": "2026-01-01T09:00:00+0000"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getGroup</summary>

<div>

Retrieves a single group by its GUID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Group|error`

**Sample code:**

```ballerina
bitly:Group result = check bitlyClient->getGroup("Ba1bc23dE4F");
```

**Sample response:**

```json
{
  "guid": "Ba1bc23dE4F",
  "name": "My Group",
  "is_active": true,
  "role": "admin",
  "organization_guid": "Or4bc23dE4G",
  "bsds": [],
  "created": "2024-06-01T12:00:00+0000",
  "modified": "2026-01-01T09:00:00+0000"
}
```

</div>
</details>

<details>
<summary>updateGroup</summary>

<div>

Updates group settings such as the name, organization, and branded short domains.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `payload` | <code>GroupUpdate</code> | Yes | Group settings to change |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Group|error`

**Sample code:**

```ballerina
bitly:Group result = check bitlyClient->updateGroup("Ba1bc23dE4F", {name: "Renamed Group"});
```

**Sample response:**

```json
{
  "guid": "Ba1bc23dE4F",
  "name": "Renamed Group",
  "is_active": true,
  "role": "admin",
  "organization_guid": "Or4bc23dE4G",
  "bsds": [],
  "created": "2024-06-01T12:00:00+0000",
  "modified": "2026-01-16T10:00:00+0000"
}
```

</div>
</details>

<details>
<summary>getGroupTags</summary>

<div>

Retrieves all tags that have been applied to Bitlinks within a group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetGroupTagsQueries</code> | No | Optional query parameters |

**Returns:** `Tags|error`

**Sample code:**

```ballerina
bitly:Tags result = check bitlyClient->getGroupTags("Ba1bc23dE4F");
```

**Sample response:**

```json
{
  "tags": ["campaign", "social", "newsletter"]
}
```

</div>
</details>

<details>
<summary>getBitlinksByGroup</summary>

<div>

Retrieves a paginated list of Bitlinks belonging to a group, with rich filtering options including tags, campaigns, channels, deeplinks, and QR codes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetBitlinksByGroupQueries</code> | No | Query parameters: `size`, `searchAfter`, `archived`, `tags`, `query`, `createdBefore`, `createdAfter`, and many more filters |

**Returns:** `Bitlinks|error`

**Sample code:**

```ballerina
bitly:Bitlinks result = check bitlyClient->getBitlinksByGroup("Ba1bc23dE4F", size = 10);
```

**Sample response:**

```json
{
  "links": [
    {
      "id": "bit.ly/3zBfGpQ",
      "link": "https://bit.ly/3zBfGpQ",
      "long_url": "https://www.example.com/campaign/landing",
      "title": "Campaign landing page",
      "archived": false,
      "tags": ["campaign"],
      "created_at": "2026-01-15T10:30:00+0000",
      "modified_at": "2026-01-16T08:00:00+0000"
    }
  ],
  "pagination": {
    "search_after": "eyJjcmVhdGVkIjoiMjAyNi0wMS0xNVQxMDozMDowMCswMDAwIn0=",
    "size": 10,
    "total": 42,
    "page": 1,
    "prev": "",
    "next": "https://api-ssl.bitly.com/v4/groups/Ba1bc23dE4F/bitlinks?search_after=..."
  }
}
```

</div>
</details>

<details>
<summary>updateBitlinksByGroup</summary>

<div>

Performs a bulk action (archive or edit tags) on a set of Bitlinks within a group, up to 100 at a time.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `payload` | <code>BulkUpdateRequest</code> | Yes | Bulk action to apply, such as archiving or editing tags |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `BulkUpdate|error`

**Sample code:**

```ballerina
bitly:BulkUpdate result = check bitlyClient->updateBitlinksByGroup("Ba1bc23dE4F", {
    action: "edit_tags",
    addTags: ["bulk-tagged"],
    links: ["bit.ly/3zBfGpQ", "bit.ly/4aCdHiJ"]
});
```

**Sample response:**

```json
{
  "links": ["bit.ly/3zBfGpQ", "bit.ly/4aCdHiJ"]
}
```

</div>
</details>

<details>
<summary>getTopLinksAndQRCodesByEngagements</summary>

<div>

Retrieves the top-performing Bitlinks and decoupled QR codes within a group, ranked together by engagement count.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetTopLinksAndQRCodesByEngagementsQueries</code> | No | Query parameters for time window and size |

**Returns:** `TopLinksAndQRCodes|error`

**Sample code:**

```ballerina
bitly:TopLinksAndQRCodes result = check bitlyClient->getTopLinksAndQRCodesByEngagements("Ba1bc23dE4F");
```

**Sample response:**

```json
{
  "links": [
    {"id": "bit.ly/3zBfGpQ", "link": "https://bit.ly/3zBfGpQ", "long_url": "https://example.com/campaign"}
  ],
  "qr_codes": [],
  "sorted_engagements": [
    {"id": "bit.ly/3zBfGpQ", "engagements": 1248}
  ]
}
```

</div>
</details>

<details>
<summary>getSortedBitlinks</summary>

<div>

Retrieves Bitlinks for a group sorted by the number of clicks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `sort` | <code>"clicks"</code> | Yes | The type of sorting; currently only `"clicks"` is supported |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetSortedBitlinksQueries</code> | No | Query parameters: `unit`, `units`, `size`, `unitReference` |

**Returns:** `SortedLinks|error`

**Sample code:**

```ballerina
bitly:SortedLinks result = check bitlyClient->getSortedBitlinks("Ba1bc23dE4F", "clicks", size = 10);
```

**Sample response:**

```json
{
  "sorted_links": [
    {"id": "bit.ly/3zBfGpQ", "clicks": 1248}
  ],
  "links": [
    {"id": "bit.ly/3zBfGpQ", "link": "https://bit.ly/3zBfGpQ", "long_url": "https://example.com"}
  ]
}
```

</div>
</details>

<details>
<summary>getGroupPreferences</summary>

<div>

Retrieves preferences for a group, such as the default domain used when shortening new links.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GroupPreferences|error`

**Sample code:**

```ballerina
bitly:GroupPreferences result = check bitlyClient->getGroupPreferences("Ba1bc23dE4F");
```

**Sample response:**

```json
{
  "group_guid": "Ba1bc23dE4F",
  "domain_preference": "bit.ly"
}
```

</div>
</details>

<details>
<summary>updateGroupPreferences</summary>

<div>

Updates preferences for a group, such as the default domain for new Bitlinks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `payload` | <code>GroupPreferences</code> | Yes | Group preferences to change |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GroupPreferences|error`

**Sample code:**

```ballerina
bitly:GroupPreferences result = check bitlyClient->updateGroupPreferences("Ba1bc23dE4F", {
    groupGuid: "Ba1bc23dE4F",
    domainPreference: "example.com"
});
```

**Sample response:**

```json
{
  "group_guid": "Ba1bc23dE4F",
  "domain_preference": "example.com"
}
```

</div>
</details>

<details>
<summary>getSitesForGroup</summary>

<div>

Retrieves all Bitly Pages (Sites) belonging to a group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetSitesForGroupQueries</code> | No | Query parameters: `size`, `searchAfter`, `sitesUrlParam` |

**Returns:** `BitlySites|error`

**Sample code:**

```ballerina
bitly:BitlySites result = check bitlyClient->getSitesForGroup("Ba1bc23dE4F");
```

**Sample response:**

```json
{
  "sites": [
    {
      "guid": "Si1bc23dE4F",
      "group_guid": "Ba1bc23dE4F",
      "uri": "my-links",
      "display_name": "My Link Page",
      "status": "published",
      "created": "2026-01-01T12:00:00+0000",
      "modified": "2026-01-15T08:00:00+0000"
    }
  ]
}
```

</div>
</details>

#### Group Analytics

<details>
<summary>getGroupShortenCounts</summary>

<div>

Returns time-series counts of how many Bitlinks were created by a group over a time window.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetGroupShortenCountsQueries</code> | No | Query parameters: `unit` (required), `units`, `unitReference` |

**Returns:** `Metrics|error`

**Sample code:**

```ballerina
bitly:Metrics result = check bitlyClient->getGroupShortenCounts("Ba1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "unit_reference": "2026-01-15T00:00:00+0000",
  "metrics": [
    {"key": "2026-01-15", "value": 12},
    {"key": "2026-01-14", "value": 8}
  ]
}
```

</div>
</details>

<details>
<summary>getGroupMetricsByCountries</summary>

<div>

Returns click metrics for all Bitlinks in a group, broken down by country.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetGroupMetricsByCountriesQueries</code> | No | Query parameters: `unit` (required), `units`, `size`, `unitReference` |

**Returns:** `ClickMetrics|error`

**Sample code:**

```ballerina
bitly:ClickMetrics result = check bitlyClient->getGroupMetricsByCountries("Ba1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "facet": "countries",
  "metrics": [
    {"value": "US", "clicks": 4500},
    {"value": "GB", "clicks": 1200}
  ]
}
```

</div>
</details>

<details>
<summary>getGroupMetricsByCities</summary>

<div>

Returns click metrics for all Bitlinks in a group, broken down by city.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetGroupMetricsByCitiesQueries</code> | No | Query parameters: `unit` (required), `units`, `size`, `unitReference` |

**Returns:** `CityMetrics|error`

**Sample code:**

```ballerina
bitly:CityMetrics result = check bitlyClient->getGroupMetricsByCities("Ba1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "facet": "cities",
  "metrics": [
    {"city": "New York", "country": "US", "region": "NY", "clicks": 820}
  ]
}
```

</div>
</details>

<details>
<summary>getGroupMetricsByDevices</summary>

<div>

Returns click metrics for all Bitlinks in a group, broken down by device type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetGroupMetricsByDevicesQueries</code> | No | Query parameters: `unit` (required), `units`, `size`, `unitReference` |

**Returns:** `DeviceMetrics|error`

**Sample code:**

```ballerina
bitly:DeviceMetrics result = check bitlyClient->getGroupMetricsByDevices("Ba1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "facet": "devices",
  "metrics": [
    {"device_type": "mobile", "clicks": 7200},
    {"device_type": "desktop", "clicks": 4300}
  ]
}
```

</div>
</details>

<details>
<summary>getGroupMetricsByReferringNetworks</summary>

<div>

Returns click metrics for all Bitlinks in a group, broken down by referring network.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetGroupMetricsByReferringNetworksQueries</code> | No | Query parameters: `unit` (required), `units`, `size`, `unitReference` |

**Returns:** `ClickMetrics|error`

**Sample code:**

```ballerina
bitly:ClickMetrics result = check bitlyClient->getGroupMetricsByReferringNetworks("Ba1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "facet": "referring_networks",
  "metrics": [
    {"value": "direct", "clicks": 3100},
    {"value": "social", "clicks": 1950}
  ]
}
```

</div>
</details>

<details>
<summary>getGroupMetricsByReferrer</summary>

<div>

Returns click metrics for all Bitlinks in a group, broken down by referrer URL.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetGroupMetricsByReferrerQueries</code> | No | Query parameters: `unit` (required), `units`, `size`, `unitReference` |

**Returns:** `ClickMetrics|error`

**Sample code:**

```ballerina
bitly:ClickMetrics result = check bitlyClient->getGroupMetricsByReferrer("Ba1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "facet": "referrers",
  "metrics": [
    {"value": "direct", "clicks": 3100},
    {"value": "twitter.com", "clicks": 950}
  ]
}
```

</div>
</details>

<details>
<summary>getGroupTopMetrics</summary>

<div>

Returns the top-performing Bitlinks in a group by engagement count.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetGroupTopMetricsQueries</code> | No | Query parameters for time window and size |

**Returns:** `SortedLinks|error`

**Sample code:**

```ballerina
bitly:SortedLinks result = check bitlyClient->getGroupTopMetrics("Ba1bc23dE4F");
```

**Sample response:**

```json
{
  "sorted_links": [
    {"id": "bit.ly/3zBfGpQ", "clicks": 1248}
  ],
  "links": [
    {"id": "bit.ly/3zBfGpQ", "link": "https://bit.ly/3zBfGpQ", "long_url": "https://example.com"}
  ]
}
```

</div>
</details>

<details>
<summary>getGroupMetricsOverTime</summary>

<div>

Returns time-series engagement metrics for all Bitlinks in a group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetGroupMetricsOverTimeQueries</code> | No | Query parameters: `unit` (required), `units`, `unitReference` |

**Returns:** `GroupClicks|error`

**Sample code:**

```ballerina
bitly:GroupClicks result = check bitlyClient->getGroupMetricsOverTime("Ba1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "unit_reference": "2026-01-15T00:00:00+0000",
  "group_clicks": [
    {"date": "2026-01-15T00:00:00+0000", "clicks": 320}
  ]
}
```

</div>
</details>

<details>
<summary>getGroupClicks</summary>

<div>

Returns time-series click counts for all Bitlinks in a group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetGroupClicksQueries</code> | No | Query parameters: `unit` (required), `units`, `unitReference` |

**Returns:** `GroupClicks|error`

**Sample code:**

```ballerina
bitly:GroupClicks result = check bitlyClient->getGroupClicks("Ba1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "unit_reference": "2026-01-15T00:00:00+0000",
  "group_clicks": [
    {"date": "2026-01-15T00:00:00+0000", "clicks": 320},
    {"date": "2026-01-14T00:00:00+0000", "clicks": 285}
  ]
}
```

</div>
</details>

<details>
<summary>createGroupExport</summary>

<div>

Creates an inline CSV export for a group, returning the CSV data as a base64-encoded data URI.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `payload` | <code>GroupExportRequestBody</code> | Yes | Export request describing what to export, the time range, filters and whether to include metrics |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GroupExportResponse|error`

**Sample code:**

```ballerina
bitly:GroupExportResponse result = check bitlyClient->createGroupExport("Ba1bc23dE4F", {
    exportType: "links_list"
});
```

**Sample response:**

```json
{
  "export_type": "links_list",
  "filename": "links_export_2026-01-15.csv",
  "media_type": "text/csv",
  "data_uri": "data:text/csv;base64,aWQsbG9uZ191cmwsdGl0bGUNCmJpdC5seS8zekJmR3BRLGh0dHBzOi8v...",
  "row_count": 42,
  "column_count": 5,
  "size_bytes": 2048,
  "truncated": false
}
```

</div>
</details>

<details>
<summary>getGroupFeatureUsage</summary>

<div>

Returns current limit usage statistics for a group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetGroupFeatureUsageQueries</code> | No | Query parameters: `name` to filter by feature name |

**Returns:** `GroupFeatureUsage|error`

**Sample code:**

```ballerina
bitly:GroupFeatureUsage result = check bitlyClient->getGroupFeatureUsage("Ba1bc23dE4F");
```

**Sample response:**

```json
{
  "group_guid": "Ba1bc23dE4F",
  "usage": [
    {"name": "bitlinks", "count": 450, "description": "Bitlinks created this period"}
  ]
}
```

</div>
</details>

<details>
<summary>getGroupHistoricalUsage</summary>

<div>

Returns historical limit usage for a group over a date range.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetGroupHistoricalUsageQueries</code> | No | Query parameters: `unit`, `startDate`, `endDate`, `name` |

**Returns:** `GroupHistoricalUsage|error`

**Sample code:**

```ballerina
bitly:GroupHistoricalUsage result = check bitlyClient->getGroupHistoricalUsage("Ba1bc23dE4F");
```

**Sample response:**

```json
{
  "group_guid": "Ba1bc23dE4F",
  "usage": [
    {
      "name": "bitlinks",
      "usage": [
        {"period_start": "2026-01-01", "count": 120}
      ]
    }
  ]
}
```

</div>
</details>

<details>
<summary>getGroupAgenticTrafficRollup</summary>

<div>

Returns an agentic (AI agent) traffic rollup summary for all Bitlinks in a group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GroupBitlinksCountRollup|error`

**Sample code:**

```ballerina
bitly:GroupBitlinksCountRollup result = check bitlyClient->getGroupAgenticTrafficRollup("Ba1bc23dE4F");
```

**Sample response:**

```json
{
  "group_guid": "Ba1bc23dE4F",
  "total_count": 352,
  "links_with_traffic": 18
}
```

</div>
</details>

<details>
<summary>getGroupLinkClicksOverTime</summary>

<div>

Returns time-series link click counts for a group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetGroupLinkClicksOverTimeQueries</code> | No | Query parameters: `unit` (required), `units`, `unitReference` |

**Returns:** `GroupClicks|error`

**Sample code:**

```ballerina
bitly:GroupClicks result = check bitlyClient->getGroupLinkClicksOverTime("Ba1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "group_clicks": [
    {"date": "2026-01-15T00:00:00+0000", "clicks": 310}
  ]
}
```

</div>
</details>

<details>
<summary>getGroupLinkClicksByDevice</summary>

<div>

Returns link click metrics for a group, broken down by device type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetGroupLinkClicksByDeviceQueries</code> | No | Query parameters: `unit` (required), `units`, `size`, `unitReference` |

**Returns:** `GroupDeviceClicks|error`

**Sample code:**

```ballerina
bitly:GroupDeviceClicks result = check bitlyClient->getGroupLinkClicksByDevice("Ba1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "metrics": [
    {"device_type": "mobile", "clicks": 7200},
    {"device_type": "desktop", "clicks": 4300}
  ]
}
```

</div>
</details>

<details>
<summary>getGroupLinkClicksByReferrer</summary>

<div>

Returns link click metrics for a group, broken down by referrer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetGroupLinkClicksByReferrerQueries</code> | No | Query parameters: `unit` (required), `units`, `size`, `unitReference` |

**Returns:** `ClickMetrics|error`

**Sample code:**

```ballerina
bitly:ClickMetrics result = check bitlyClient->getGroupLinkClicksByReferrer("Ba1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "facet": "referrers",
  "metrics": [
    {"value": "direct", "clicks": 3100},
    {"value": "twitter.com", "clicks": 950}
  ]
}
```

</div>
</details>

<details>
<summary>getGroupLinkClicksByCountry</summary>

<div>

Returns link click metrics for a group, broken down by country.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetGroupLinkClicksByCountryQueries</code> | No | Query parameters: `unit` (required), `units`, `size`, `unitReference` |

**Returns:** `ClickMetrics|error`

**Sample code:**

```ballerina
bitly:ClickMetrics result = check bitlyClient->getGroupLinkClicksByCountry("Ba1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "facet": "countries",
  "metrics": [
    {"value": "US", "clicks": 4500},
    {"value": "GB", "clicks": 1200}
  ]
}
```

</div>
</details>

<details>
<summary>getGroupLinkClicksByCity</summary>

<div>

Returns link click metrics for a group, broken down by city.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetGroupLinkClicksByCityQueries</code> | No | Query parameters: `unit` (required), `units`, `size`, `unitReference` |

**Returns:** `CityMetrics|error`

**Sample code:**

```ballerina
bitly:CityMetrics result = check bitlyClient->getGroupLinkClicksByCity("Ba1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "facet": "cities",
  "metrics": [
    {"city": "New York", "country": "US", "region": "NY", "clicks": 820}
  ]
}
```

</div>
</details>

<details>
<summary>getGroupTopLinkClicks</summary>

<div>

Returns the top-performing Bitlinks in a group, ranked by click count.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetGroupTopLinkClicksQueries</code> | No | Query parameters: `unit` (required), `units`, `size`, `unitReference` |

**Returns:** `SortedLinks|error`

**Sample code:**

```ballerina
bitly:SortedLinks result = check bitlyClient->getGroupTopLinkClicks("Ba1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "sorted_links": [
    {"id": "bit.ly/3zBfGpQ", "clicks": 1248}
  ],
  "links": [
    {"id": "bit.ly/3zBfGpQ", "link": "https://bit.ly/3zBfGpQ", "long_url": "https://example.com"}
  ]
}
```

</div>
</details>

<details>
<summary>getGroupCodeScansOverTime</summary>

<div>

Returns time-series QR code scan counts for a group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetGroupCodeScansOverTimeQueries</code> | No | Query parameters: `unit` (required), `units`, `unitReference` |

**Returns:** `GroupClicks|error`

**Sample code:**

```ballerina
bitly:GroupClicks result = check bitlyClient->getGroupCodeScansOverTime("Ba1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "group_clicks": [
    {"date": "2026-01-15T00:00:00+0000", "clicks": 95}
  ]
}
```

</div>
</details>

<details>
<summary>getGroupCodeScansByCountry</summary>

<div>

Returns QR code scan metrics for a group, broken down by country.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetGroupCodeScansByCountryQueries</code> | No | Query parameters: `unit` (required), `units`, `size`, `unitReference` |

**Returns:** `ClickMetrics|error`

**Sample code:**

```ballerina
bitly:ClickMetrics result = check bitlyClient->getGroupCodeScansByCountry("Ba1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "facet": "countries",
  "metrics": [
    {"value": "US", "clicks": 450},
    {"value": "GB", "clicks": 120}
  ]
}
```

</div>
</details>

<details>
<summary>getGroupCodeScansByCity</summary>

<div>

Returns QR code scan metrics for a group, broken down by city.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetGroupCodeScansByCityQueries</code> | No | Query parameters: `unit` (required), `units`, `unitReference` |

**Returns:** `CityMetrics|error`

**Sample code:**

```ballerina
bitly:CityMetrics result = check bitlyClient->getGroupCodeScansByCity("Ba1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "facet": "cities",
  "metrics": [
    {"city": "New York", "country": "US", "region": "NY", "clicks": 110}
  ]
}
```

</div>
</details>

<details>
<summary>getGroupTopCodeScans</summary>

<div>

Returns the top-performing QR codes for a group, ranked by scan count.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetGroupTopCodeScansQueries</code> | No | Query parameters: `unit` (required), `units`, `unitReference`, `decoupled` |

**Returns:** `GroupTopCodeScans|error`

**Sample code:**

```ballerina
bitly:GroupTopCodeScans result = check bitlyClient->getGroupTopCodeScans("Ba1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "sorted_links": [
    {"id": "bit.ly/3zBfGpQ", "clicks": 320}
  ],
  "links": [
    {"id": "bit.ly/3zBfGpQ", "link": "https://bit.ly/3zBfGpQ", "long_url": "https://example.com"}
  ]
}
```

</div>
</details>

#### Organisations

<details>
<summary>getOrganizations</summary>

<div>

Retrieves all Bitly organizations accessible to the authenticated user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetOrganizationsQueries</code> | No | Optional query parameters |

**Returns:** `Organizations|error`

**Sample code:**

```ballerina
bitly:Organizations result = check bitlyClient->getOrganizations();
```

**Sample response:**

```json
{
  "organizations": [
    {
      "guid": "Or4bc23dE4G",
      "name": "My Organization",
      "is_active": true,
      "role": "admin",
      "bsds": ["example.com"],
      "tier": "enterprise",
      "created": "2023-01-01T12:00:00+0000",
      "modified": "2026-01-01T09:00:00+0000"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getOrganization</summary>

<div>

Retrieves a single organization by its GUID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `organizationGuid` | <code>string</code> | Yes | A GUID for a Bitly organization |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Organization|error`

**Sample code:**

```ballerina
bitly:Organization result = check bitlyClient->getOrganization("Or4bc23dE4G");
```

**Sample response:**

```json
{
  "guid": "Or4bc23dE4G",
  "name": "My Organization",
  "is_active": true,
  "role": "admin",
  "bsds": ["example.com"],
  "tier": "enterprise",
  "created": "2023-01-01T12:00:00+0000",
  "modified": "2026-01-01T09:00:00+0000"
}
```

</div>
</details>

<details>
<summary>getOrganizationShortenCounts</summary>

<div>

Returns time-series counts of Bitlinks created across the whole organization over a time window.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `organizationGuid` | <code>string</code> | Yes | A GUID for a Bitly organization |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetOrganizationShortenCountsQueries</code> | No | Query parameters: `unit` (required), `units`, `unitReference` |

**Returns:** `Metrics|error`

**Sample code:**

```ballerina
bitly:Metrics result = check bitlyClient->getOrganizationShortenCounts("Or4bc23dE4G", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "metrics": [
    {"key": "2026-01-15", "value": 45}
  ]
}
```

</div>
</details>

<details>
<summary>getOrganizationShortenCountsByGroup</summary>

<div>

Returns shorten counts for an organization partitioned by group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `organizationGuid` | <code>string</code> | Yes | A GUID for a Bitly organization |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Metrics|error`

**Sample code:**

```ballerina
bitly:Metrics result = check bitlyClient->getOrganizationShortenCountsByGroup("Or4bc23dE4G");
```

**Sample response:**

```json
{
  "unit": "day",
  "units": -1,
  "metrics": [
    {"key": "Ba1bc23dE4F", "value": 320}
  ]
}
```

</div>
</details>

<details>
<summary>getPlanLimits</summary>

<div>

Returns the plan limits for an organization, including counts of features used versus the plan cap.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `organizationGuid` | <code>string</code> | Yes | A GUID for a Bitly organization |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `PlanLimits|error`

**Sample code:**

```ballerina
bitly:PlanLimits result = check bitlyClient->getPlanLimits("Or4bc23dE4G");
```

**Sample response:**

```json
{
  "organization_guid": "Or4bc23dE4G",
  "plan_limits": [
    {"name": "bitlinks", "limit": 10000, "count": 450, "description": "Bitlinks created this period"}
  ],
  "references": {}
}
```

</div>
</details>

#### Custom Domains

<details>
<summary>getCustomDomain</summary>

<div>

Retrieves the details and DNS status of a specific custom domain.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customDomain` | <code>string</code> | Yes | A custom domain on your account |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `CustomDomainBody|error`

**Sample code:**

```ballerina
bitly:CustomDomainBody result = check bitlyClient->getCustomDomain("example.com");
```

**Sample response:**

```json
{
  "custom_domain": "example.com",
  "is_active": true,
  "validation_status": "ok",
  "https_enabled": true,
  "hsts_enabled": false,
  "https_bitlinks": true,
  "root_redirect": "https://www.example.com",
  "wildcard_redirect": "https://www.example.com/not-found",
  "group_guids": ["Ba1bc23dE4F"],
  "created": "2024-01-01T12:00:00+0000",
  "modified": "2026-01-01T09:00:00+0000"
}
```

</div>
</details>

<details>
<summary>editCustomDomain</summary>

<div>

Edits settings for a custom domain, such as redirects and HTTPS options.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customDomain` | <code>string</code> | Yes | A custom domain on your account |
| `payload` | <code>DomainUpdate</code> | Yes | Custom domain settings to change |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `CustomDomainBody|error`

**Sample code:**

```ballerina
bitly:CustomDomainBody result = check bitlyClient->editCustomDomain("example.com", {
    wildcardRedirect: "https://www.example.com/404"
});
```

**Sample response:**

```json
{
  "custom_domain": "example.com",
  "is_active": true,
  "validation_status": "ok",
  "wildcard_redirect": "https://www.example.com/404",
  "https_enabled": true,
  "created": "2024-01-01T12:00:00+0000",
  "modified": "2026-01-16T10:00:00+0000"
}
```

</div>
</details>

<details>
<summary>getCustomDomains</summary>

<div>

Retrieves all custom domains for an organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetCustomDomainsQueries</code> | No | Query parameters: `organizationGuid` |

**Returns:** `CustomDomains|error`

**Sample code:**

```ballerina
bitly:CustomDomains result = check bitlyClient->getCustomDomains(organizationGuid = "Or4bc23dE4G");
```

**Sample response:**

```json
{
  "custom_domains": [
    {
      "custom_domain": "example.com",
      "is_active": true,
      "validation_status": "ok",
      "https_enabled": true
    }
  ]
}
```

</div>
</details>

<details>
<summary>validateCustomDomain</summary>

<div>

Adds and validates a custom domain you own, or pre-validates it without creating a record.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>DomainValidateBody</code> | Yes | Custom domain to validate, with the organization and groups it belongs to |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `DomainValidate|error`

**Sample code:**

```ballerina
bitly:DomainValidate result = check bitlyClient->validateCustomDomain({
    customDomain: "links.mycompany.com",
    organizationGuid: "Or4bc23dE4G",
    groupGuids: ["Ba1bc23dE4F"]
});
```

**Sample response:**

```json
{
  "custom_domain": "links.mycompany.com",
  "validation_status": "pending",
  "is_active": false
}
```

</div>
</details>

<details>
<summary>getCustomDomainDNS</summary>

<div>

Retrieves the DNS records required for a custom domain to be validated by Bitly.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customDomain` | <code>string</code> | Yes | A custom domain on your account |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetCustomDomainDNSQueries</code> | Yes | Query parameters: `organizationGuid` (required) |

**Returns:** `DomainDNS|error`

**Sample code:**

```ballerina
bitly:DomainDNS result = check bitlyClient->getCustomDomainDNS("links.mycompany.com", organizationGuid = "Or4bc23dE4G");
```

**Sample response:**

```json
{
  "custom_domain": "links.mycompany.com",
  "required_records": [
    {"host": "@", "type": "A", "value": "67.199.248.12"},
    {"host": "@", "type": "CNAME", "value": "cname.bitly.com"}
  ]
}
```

</div>
</details>

#### Branded Short Domains

<details>
<summary>getBSDs</summary>

<div>

Returns all branded short domains (BSDs) the authenticated user can shorten links with.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `BSDsResponse|error`

**Sample code:**

```ballerina
bitly:BSDsResponse result = check bitlyClient->getBSDs();
```

**Sample response:**

```json
{
  "bsds": ["bit.ly", "example.com", "links.mycompany.com"]
}
```

</div>
</details>

<details>
<summary>searchAvailableDomains</summary>

<div>

Searches for branded short domains available to register.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>SearchAvailableDomainsQueries</code> | Yes | Query parameters: `query` (required, up to 32 chars), `limit`, `organizationGuid` |

**Returns:** `BSDSearchResults|error`

**Sample code:**

```ballerina
bitly:BSDSearchResults result = check bitlyClient->searchAvailableDomains(query = "mylinks");
```

**Sample response:**

```json
{
  "results": [
    {"domain": "mylinks.co", "available": true, "price": 1200},
    {"domain": "mylinks.io", "available": false}
  ]
}
```

</div>
</details>

<details>
<summary>purchaseBsd</summary>

<div>

Registers (purchases) a branded short domain for an organization, given an accepted agreement key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PurchaseBSD</code> | Yes | Branded short domain to purchase, with the accepted agreement keys and the organization that buys it |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `PurchaseBSDResponse|error`

**Sample code:**

```ballerina
bitly:PurchaseBSDResponse result = check bitlyClient->purchaseBsd({
    domain: "mylinks.co",
    organizationGuid: "Or4bc23dE4G",
    agreementKeys: ["agreement-key-abc123"]
});
```

**Sample response:**

```json
{
  "custom_domain": "mylinks.co",
  "organization_guid": "Or4bc23dE4G",
  "validation_status": "pending"
}
```

</div>
</details>

<details>
<summary>fetchDomainAgreements</summary>

<div>

Retrieves the purchase agreements that must be accepted before registering a branded short domain.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `domain` | <code>string</code> | Yes | A web domain to retrieve purchase agreements for |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>FetchDomainAgreementsQueries</code> | No | Optional query parameters |

**Returns:** `DomainAgreements|error`

**Sample code:**

```ballerina
bitly:DomainAgreements result = check bitlyClient->fetchDomainAgreements("mylinks.co");
```

**Sample response:**

```json
{
  "domain_agreements": [
    {
      "key": "agreement-key-abc123",
      "title": "Domain Registration Agreement",
      "url": "https://www.iana.org/domains/registry-agreements/abc",
      "agreement_type": "DNPA"
    }
  ]
}
```

</div>
</details>

#### User

<details>
<summary>getUser</summary>

<div>

Retrieves the profile of the authenticated user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `User|error`

**Sample code:**

```ballerina
bitly:User result = check bitlyClient->getUser();
```

**Sample response:**

```json
{
  "login": "jsmith",
  "name": "Jane Smith",
  "emails": [
    {"email": "jane@example.com", "is_primary": true, "is_verified": true}
  ],
  "is_active": true,
  "created": "2023-01-01T12:00:00+0000",
  "modified": "2026-01-01T09:00:00+0000",
  "default_group_guid": "Ba1bc23dE4F"
}
```

</div>
</details>

<details>
<summary>updateUser</summary>

<div>

Updates the authenticated user's profile, such as the display name and default group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UserUpdate</code> | Yes | User profile fields to change |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `User|error`

**Sample code:**

```ballerina
bitly:User result = check bitlyClient->updateUser({
    name: "Jane Smith",
    defaultGroupGuid: "Ba1bc23dE4F"
});
```

**Sample response:**

```json
{
  "login": "jsmith",
  "name": "Jane Smith",
  "is_active": true,
  "default_group_guid": "Ba1bc23dE4F",
  "created": "2023-01-01T12:00:00+0000",
  "modified": "2026-01-16T10:00:00+0000"
}
```

</div>
</details>

<details>
<summary>getPlatformLimits</summary>

<div>

Returns the platform-level rate limits applicable to the authenticated user's plan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetPlatformLimitsQueries</code> | No | Optional query parameters |

**Returns:** `PlatformLimits|error`

**Sample code:**

```ballerina
bitly:PlatformLimits result = check bitlyClient->getPlatformLimits();
```

**Sample response:**

```json
{
  "platform_limits": [
    {
      "endpoint": "/v4/shorten",
      "methods": [
        {"name": "POST", "limit": 500, "count": 42}
      ]
    }
  ]
}
```

</div>
</details>

#### Campaigns

<details>
<summary>getCampaigns</summary>

<div>

Retrieves all campaigns accessible to the authenticated user, optionally filtered by group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetCampaignsQueries</code> | No | Query parameters: `groupGuid` |

**Returns:** `Campaigns|error`

**Sample code:**

```ballerina
bitly:Campaigns result = check bitlyClient->getCampaigns(groupGuid = "Ba1bc23dE4F");
```

**Sample response:**
```json
{
  "campaigns": [
    {
      "guid": "Ca1bc23dE4F",
      "name": "Q1 Campaign",
      "description": "First quarter marketing campaign",
      "group_guid": "Ba1bc23dE4F",
      "created": "2026-01-01T12:00:00+0000",
      "modified": "2026-01-15T08:00:00+0000",
      "created_by": "jsmith"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createCampaign</summary>

<div>

Creates a new campaign with a name, description, group, and optional channels.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CampaignModify</code> | Yes | Details of the campaign to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Campaign|error`

**Sample code:**

```ballerina
bitly:Campaign result = check bitlyClient->createCampaign({
    name: "Q1 Campaign",
    description: "First quarter marketing campaign",
    groupGuid: "Ba1bc23dE4F"
});
```

**Sample response:**

```json
{
  "guid": "Ca1bc23dE4F",
  "name": "Q1 Campaign",
  "description": "First quarter marketing campaign",
  "group_guid": "Ba1bc23dE4F",
  "created": "2026-01-15T10:30:00+0000",
  "modified": "2026-01-15T10:30:00+0000",
  "created_by": "jsmith"
}
```

</div>
</details>

<details>
<summary>getCampaign</summary>

<div>

Retrieves a single campaign by its GUID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignGuid` | <code>string</code> | Yes | A GUID for a Bitly campaign |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Campaign|error`

**Sample code:**

```ballerina
bitly:Campaign result = check bitlyClient->getCampaign("Ca1bc23dE4F");
```

**Sample response:**

```json
{
  "guid": "Ca1bc23dE4F",
  "name": "Q1 Campaign",
  "group_guid": "Ba1bc23dE4F",
  "created": "2026-01-01T12:00:00+0000",
  "modified": "2026-01-15T08:00:00+0000"
}
```

</div>
</details>

<details>
<summary>updateCampaign</summary>

<div>

Updates campaign fields such as the name, description, and channels.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `campaignGuid` | <code>string</code> | Yes | A GUID for a Bitly campaign |
| `payload` | <code>CampaignModify</code> | Yes | Campaign fields to change |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Campaign|error`

**Sample code:**

```ballerina
bitly:Campaign result = check bitlyClient->updateCampaign("Ca1bc23dE4F", {
    name: "Q1 Campaign — Updated"
});
```

**Sample response:**

```json
{
  "guid": "Ca1bc23dE4F",
  "name": "Q1 Campaign — Updated",
  "group_guid": "Ba1bc23dE4F",
  "created": "2026-01-01T12:00:00+0000",
  "modified": "2026-01-16T10:00:00+0000"
}
```

</div>
</details>

#### Channels

<details>
<summary>getChannels</summary>

<div>

Retrieves all channels, optionally filtered by group or campaign.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetChannelsQueries</code> | No | Query parameters: `groupGuid`, `campaignGuid` |

**Returns:** `Channels|error`

**Sample code:**

```ballerina
bitly:Channels result = check bitlyClient->getChannels(groupGuid = "Ba1bc23dE4F");
```

**Sample response:**

```json
{
  "channels": [
    {
      "guid": "Ch1bc23dE4F",
      "name": "Twitter",
      "group_guid": "Ba1bc23dE4F",
      "created": "2026-01-01T12:00:00+0000",
      "modified": "2026-01-15T08:00:00+0000"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createChannel</summary>

<div>

Creates a new channel with associated Bitlinks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ChannelModify</code> | Yes | Details of the channel to create, with the Bitlinks to add to it |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Channel|error`

**Sample code:**

```ballerina
bitly:Channel result = check bitlyClient->createChannel({
    name: "Twitter",
    groupGuid: "Ba1bc23dE4F"
});
```

**Sample response:**

```json
{
  "guid": "Ch1bc23dE4F",
  "name": "Twitter",
  "group_guid": "Ba1bc23dE4F",
  "created": "2026-01-15T10:30:00+0000",
  "modified": "2026-01-15T10:30:00+0000"
}
```

</div>
</details>

<details>
<summary>getChannel</summary>

<div>

Retrieves a single channel by its GUID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `channelGuid` | <code>string</code> | Yes | A GUID for a Bitly channel |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Channel|error`

**Sample code:**

```ballerina
bitly:Channel result = check bitlyClient->getChannel("Ch1bc23dE4F");
```

**Sample response:**

```json
{
  "guid": "Ch1bc23dE4F",
  "name": "Twitter",
  "group_guid": "Ba1bc23dE4F",
  "created": "2026-01-01T12:00:00+0000",
  "modified": "2026-01-15T08:00:00+0000"
}
```

</div>
</details>

<details>
<summary>updateChannel</summary>

<div>

Updates channel fields and associated Bitlinks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `channelGuid` | <code>string</code> | Yes | A GUID for a Bitly channel |
| `payload` | <code>ChannelModify</code> | Yes | Channel fields to change, with the Bitlinks to add to it |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Channel|error`

**Sample code:**

```ballerina
bitly:Channel result = check bitlyClient->updateChannel("Ch1bc23dE4F", {
    name: "Twitter / X"
});
```

**Sample response:**

```json
{
  "guid": "Ch1bc23dE4F",
  "name": "Twitter / X",
  "group_guid": "Ba1bc23dE4F",
  "created": "2026-01-01T12:00:00+0000",
  "modified": "2026-01-16T10:00:00+0000"
}
```

</div>
</details>

<details>
<summary>addChannelBitlinks</summary>

<div>

Adds Bitlinks to a channel and associates them with a campaign.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `channelGuid` | <code>string</code> | Yes | A GUID for a Bitly channel |
| `payload` | <code>AddChannelBitlinksRequest</code> | Yes | Bitlinks to add to the channel, and the campaign they belong to |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `AddChannelBitlinksResponse|error`

**Sample code:**

```ballerina
bitly:AddChannelBitlinksResponse result = check bitlyClient->addChannelBitlinks("Ch1bc23dE4F", {
    campaignGuid: "Ca1bc23dE4F",
    bitlinks: [{bitlinkId: "bit.ly/3zBfGpQ", campaignGuid: "Ca1bc23dE4F"}]
});
```

**Sample response:**

```json
{
  "channel_guid": "Ch1bc23dE4F",
  "campaign_guid": "Ca1bc23dE4F",
  "bitlinks": ["bit.ly/3zBfGpQ"]
}
```

</div>
</details>

#### Webhooks

<details>
<summary>getWebhooks</summary>

<div>

Retrieves all webhooks configured for an organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `organizationGuid` | <code>string</code> | Yes | A GUID for a Bitly organization |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Webhooks|error`

**Sample code:**

```ballerina
bitly:Webhooks result = check bitlyClient->getWebhooks("Or4bc23dE4G");
```

**Sample response:**

```json
{
  "webhooks": [
    {
      "guid": "Wh1bc23dE4F",
      "name": "Click Events",
      "url": "https://hooks.example.com/bitly",
      "event": "clicks",
      "is_active": true,
      "is_alert": false,
      "organization_guid": "Or4bc23dE4G",
      "created": "2026-01-01T12:00:00+0000",
      "modified": "2026-01-01T12:00:00+0000"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createWebhook</summary>

<div>

Creates a new webhook to receive real-time link events.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>WebhookCreate</code> | Yes | Details of the webhook to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Webhook|error`

**Sample code:**

```ballerina
bitly:Webhook result = check bitlyClient->createWebhook({
    name: "Click Events",
    url: "https://hooks.example.com/bitly",
    event: "clicks",
    organizationGuid: "Or4bc23dE4G"
});
```

**Sample response:**

```json
{
  "guid": "Wh1bc23dE4F",
  "name": "Click Events",
  "url": "https://hooks.example.com/bitly",
  "event": "clicks",
  "is_active": true,
  "is_alert": false,
  "organization_guid": "Or4bc23dE4G",
  "created": "2026-01-15T10:30:00+0000",
  "modified": "2026-01-15T10:30:00+0000"
}
```

</div>
</details>

<details>
<summary>getWebhook</summary>

<div>

Retrieves a single webhook by its GUID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `webhookGuid` | <code>string</code> | Yes | A GUID for a Bitly webhook |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Webhook|error`

**Sample code:**

```ballerina
bitly:Webhook result = check bitlyClient->getWebhook("Wh1bc23dE4F");
```

**Sample response:**

```json
{
  "guid": "Wh1bc23dE4F",
  "name": "Click Events",
  "url": "https://hooks.example.com/bitly",
  "event": "clicks",
  "is_active": true,
  "organization_guid": "Or4bc23dE4G",
  "created": "2026-01-01T12:00:00+0000",
  "modified": "2026-01-01T12:00:00+0000"
}
```

</div>
</details>

<details>
<summary>deleteWebhook</summary>

<div>

Deletes a webhook permanently.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `webhookGuid` | <code>string</code> | Yes | A GUID for a Bitly webhook |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitlyClient->deleteWebhook("Wh1bc23dE4F");
```

</div>
</details>

<details>
<summary>updateWebhook</summary>

<div>

Updates webhook settings such as its name, event type, callback URL, and active state.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `webhookGuid` | <code>string</code> | Yes | A GUID for a Bitly webhook |
| `payload` | <code>WebhookUpdate</code> | Yes | Webhook fields to change |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Webhook|error`

**Sample code:**

```ballerina
bitly:Webhook result = check bitlyClient->updateWebhook("Wh1bc23dE4F", {
    guid: "Wh1bc23dE4F",
    isActive: false
});
```

**Sample response:**

```json
{
  "guid": "Wh1bc23dE4F",
  "name": "Click Events",
  "url": "https://hooks.example.com/bitly",
  "event": "clicks",
  "is_active": false,
  "organization_guid": "Or4bc23dE4G",
  "created": "2026-01-01T12:00:00+0000",
  "modified": "2026-01-16T10:00:00+0000"
}
```

</div>
</details>

<details>
<summary>verifyWebhook</summary>

<div>

Sends a test event to a webhook's callback URL to verify it is reachable.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `webhookGuid` | <code>string</code> | Yes | A GUID for a Bitly webhook |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Webhook|error`

**Sample code:**

```ballerina
bitly:Webhook result = check bitlyClient->verifyWebhook("Wh1bc23dE4F");
```

**Sample response:**

```json
{
  "guid": "Wh1bc23dE4F",
  "name": "Click Events",
  "url": "https://hooks.example.com/bitly",
  "event": "clicks",
  "is_active": true,
  "status": "verified",
  "organization_guid": "Or4bc23dE4G",
  "created": "2026-01-01T12:00:00+0000",
  "modified": "2026-01-16T10:00:00+0000"
}
```

</div>
</details>

#### QR Codes

<details>
<summary>createQRCodePublic</summary>

<div>

Creates a new dynamic QR code with a destination, optional appearance customisations, and tags.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PublicCreateQRCodeRequest</code> | Yes | Details of the QR code to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `QRCodeMinimal|error`

**Sample code:**

```ballerina
bitly:QRCodeMinimal result = check bitlyClient->createQRCodePublic({
    groupGuid: "Ba1bc23dE4F",
    destination: {longUrl: "https://www.example.com"},
    title: "Product QR"
});
```

**Sample response:**

```json
{
  "qrcode_id": "Qr1bc23dE4F",
  "title": "Product QR",
  "group_guid": "Ba1bc23dE4F",
  "archived": false,
  "created": "2026-01-15T10:30:00+0000",
  "modified": "2026-01-15T10:30:00+0000"
}
```

</div>
</details>

<details>
<summary>createStaticQRCodePublic</summary>

<div>

Generates a static QR code image that encodes arbitrary content, returned as a base64-encoded image or raw SVG/PNG depending on the `Accept` header.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PublicCreateStaticQRCodeRequest</code> | Yes | Content to encode in the static QR code, with optional appearance settings |
| `headers` | <code>CreateStaticQRCodePublicHeaders</code> | No | Optional `Accept` header to control response format: `application/json`, `image/svg+xml`, or `image/png` |
| `queries` | <code>CreateStaticQRCodePublicQueries</code> | No | Optional query parameters |

**Returns:** `PublicStaticQRCodeResponse|error`

**Sample code:**

```ballerina
bitly:PublicStaticQRCodeResponse result = check bitlyClient->createStaticQRCodePublic({
    groupGuid: "Ba1bc23dE4F",
    content: "https://www.example.com"
});
```

**Sample response:**

```json
{
  "image": "PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciPi4uLjwvc3ZnPg=="
}
```

</div>
</details>

<details>
<summary>getQRCodeImagePublic</summary>

<div>

Retrieves the image of an existing QR code as a base64-encoded string.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `qrcodeId` | <code>string</code> | Yes | The QR code ID |
| `headers` | <code>GetQRCodeImagePublicHeaders</code> | No | Optional `Accept` header to control the image format |
| `queries` | <code>GetQRCodeImagePublicQueries</code> | No | Optional query parameters |

**Returns:** `PublicQRCodeImageResponse|error`

**Sample code:**

```ballerina
bitly:PublicQRCodeImageResponse result = check bitlyClient->getQRCodeImagePublic("Qr1bc23dE4F");
```

**Sample response:**

```json
{
  "qr_code_image": "PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciPi4uLjwvc3ZnPg=="
}
```

</div>
</details>

<details>
<summary>getQRCodeByIdPublic</summary>

<div>

Retrieves the full details and metadata of a QR code by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `qrcodeId` | <code>string</code> | Yes | The QR code ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `QRCodeDetails|error`

**Sample code:**

```ballerina
bitly:QRCodeDetails result = check bitlyClient->getQRCodeByIdPublic("Qr1bc23dE4F");
```

**Sample response:**

```json
{
  "qrcode_id": "Qr1bc23dE4F",
  "title": "Product QR",
  "group_guid": "Ba1bc23dE4F",
  "archived": false,
  "qr_code_type": "bitlink",
  "bitlink_id": "bit.ly/3zBfGpQ",
  "domain": "bit.ly",
  "tags": ["product"],
  "created": "2026-01-15T10:30:00+0000",
  "modified": "2026-01-15T10:30:00+0000"
}
```

</div>
</details>

<details>
<summary>deleteQRCode</summary>

<div>

Deletes a QR code and optionally its associated Bitlink.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `qrcodeId` | <code>string</code> | Yes | The QR code ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `PublicDeleteQRCodeResponse|error`

**Sample code:**

```ballerina
bitly:PublicDeleteQRCodeResponse result = check bitlyClient->deleteQRCode("Qr1bc23dE4F");
```

**Sample response:**

```json
{
  "qrcodes_deleted": [{"id": "Qr1bc23dE4F"}],
  "links_deleted": []
}
```

</div>
</details>

<details>
<summary>updateQRCodePublic</summary>

<div>

Updates a QR code's title, appearance, archived state, expiration, and tags.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `qrcodeId` | <code>string</code> | Yes | The QR code ID |
| `payload` | <code>PublicUpdateQRCodeRequest</code> | Yes | QR code fields to change |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `QRCodeMinimal|error`

**Sample code:**

```ballerina
bitly:QRCodeMinimal result = check bitlyClient->updateQRCodePublic("Qr1bc23dE4F", {
    title: "Updated Product QR",
    tags: ["product", "updated"]
});
```

**Sample response:**

```json
{
  "qrcode_id": "Qr1bc23dE4F",
  "title": "Updated Product QR",
  "group_guid": "Ba1bc23dE4F",
  "archived": false,
  "created": "2026-01-15T10:30:00+0000",
  "modified": "2026-01-16T10:00:00+0000"
}
```

</div>
</details>

<details>
<summary>listQRMinimal</summary>

<div>

Retrieves a minimal list of QR codes belonging to a group, with optional filters for type, tags, and creator.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>ListQRMinimalQueries</code> | No | Query parameters: `creatingLogin`, `qrcType`, `tags`, `size`, `searchAfter` |

**Returns:** `QRCodesMinimal|error`

**Sample code:**

```ballerina
bitly:QRCodesMinimal result = check bitlyClient->listQRMinimal("Ba1bc23dE4F");
```

**Sample response:**

```json
{
  "qr_codes": [
    {
      "qrcode_id": "Qr1bc23dE4F",
      "title": "Product QR",
      "archived": false,
      "created": "2026-01-15T10:30:00+0000"
    }
  ],
  "pagination": {"size": 50, "search_after": null}
}
```

</div>
</details>

<details>
<summary>updateQRCodesByGroup</summary>

<div>

Performs a bulk action (archive or edit tags) on up to 100 QR codes in a group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupGuid` | <code>string</code> | Yes | A GUID for a Bitly group |
| `payload` | <code>QRCBulkUpdateRequest</code> | Yes | Bulk action to apply to a set of QR codes |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `QRCBulkUpdate|error`

**Sample code:**

```ballerina
bitly:QRCBulkUpdate result = check bitlyClient->updateQRCodesByGroup("Ba1bc23dE4F", {
    action: "edit_tags",
    addTags: ["bulk-tagged"],
    qrCodeIds: ["Qr1bc23dE4F", "Qr2de34fG5H"]
});
```

**Sample response:**

```json
{
  "qr_code_ids": ["Qr1bc23dE4F", "Qr2de34fG5H"]
}
```

</div>
</details>

<details>
<summary>upgradeQRCodeToBitlink</summary>

<div>

Upgrades a standalone (decoupled long-URL) QR code to a Bitlink-backed QR code, enabling click analytics.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `qrcodeId` | <code>string</code> | Yes | The ID of the standalone QR code to upgrade |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `BitlinkBody|error`

**Sample code:**

```ballerina
bitly:BitlinkBody result = check bitlyClient->upgradeQRCodeToBitlink("Qr1bc23dE4F");
```

**Sample response:**

```json
{
  "id": "bit.ly/3zBfGpQ",
  "link": "https://bit.ly/3zBfGpQ",
  "long_url": "https://www.example.com",
  "archived": false,
  "tags": [],
  "created_at": "2026-01-15T10:30:00+0000",
  "modified_at": "2026-01-16T10:00:00+0000"
}
```

</div>
</details>

<details>
<summary>redirectQRCodeDestination</summary>

<div>

Changes the destination URL of a standalone QR code without creating a new QR code image.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `qrcodeId` | <code>string</code> | Yes | The ID of the standalone QR code whose destination changes |
| `payload` | <code>RedirectQRCodeRequest</code> | Yes | New destination URL for the QR code |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `QRCodeMinimal|error`

**Sample code:**

```ballerina
bitly:QRCodeMinimal result = check bitlyClient->redirectQRCodeDestination("Qr1bc23dE4F", {
    longUrl: "https://www.example.com/new-page"
});
```

**Sample response:**

```json
{
  "qrcode_id": "Qr1bc23dE4F",
  "title": "Product QR",
  "group_guid": "Ba1bc23dE4F",
  "archived": false,
  "created": "2026-01-15T10:30:00+0000",
  "modified": "2026-01-16T10:00:00+0000"
}
```

</div>
</details>

#### QR Code Scan Metrics

<details>
<summary>getScanMetricsForQRCode</summary>

<div>

Returns time-series scan counts for a QR code over a specified time window.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `qrcodeId` | <code>string</code> | Yes | The QR code ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetScanMetricsForQRCodeQueries</code> | No | Query parameters: `unit` (required), `units`, `unitReference` |

**Returns:** `BitlinkScans|error`

**Sample code:**

```ballerina
bitly:BitlinkScans result = check bitlyClient->getScanMetricsForQRCode("Qr1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "unit_reference": "2026-01-15T00:00:00+0000",
  "scans": [
    {"date": "2026-01-15T00:00:00+0000", "scans": 15},
    {"date": "2026-01-14T00:00:00+0000", "scans": 12}
  ]
}
```

</div>
</details>

<details>
<summary>getScanMetricsSummaryForQRCode</summary>

<div>

Returns a summary of total scans for a QR code over a specified time window.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `qrcodeId` | <code>string</code> | Yes | The QR code ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetScanMetricsSummaryForQRCodeQueries</code> | No | Query parameters: `unit` (required), `units`, `unitReference` |

**Returns:** `BitlinkScansSummary|error`

**Sample code:**

```ballerina
bitly:BitlinkScansSummary result = check bitlyClient->getScanMetricsSummaryForQRCode("Qr1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "unit_reference": "2026-01-15T00:00:00+0000",
  "total_scans": 420
}
```

</div>
</details>

<details>
<summary>getScanMetricsForQRCodeByCountries</summary>

<div>

Returns QR code scan metrics broken down by country.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `qrcodeId` | <code>string</code> | Yes | The QR code ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetScanMetricsForQRCodeByCountriesQueries</code> | No | Query parameters: `unit` (required), `units`, `size`, `unitReference` |

**Returns:** `ScanMetrics|error`

**Sample code:**

```ballerina
bitly:ScanMetrics result = check bitlyClient->getScanMetricsForQRCodeByCountries("Qr1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "metrics": [
    {"value": "US", "scans": 180},
    {"value": "GB", "scans": 60}
  ]
}
```

</div>
</details>

<details>
<summary>getScanMetricsForQRCodeByCities</summary>

<div>

Returns QR code scan metrics broken down by city.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `qrcodeId` | <code>string</code> | Yes | The QR code ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetScanMetricsForQRCodeByCitiesQueries</code> | No | Query parameters: `unit` (required), `units`, `size`, `unitReference` |

**Returns:** `CityScanMetrics|error`

**Sample code:**

```ballerina
bitly:CityScanMetrics result = check bitlyClient->getScanMetricsForQRCodeByCities("Qr1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "metrics": [
    {"city": "New York", "country": "US", "region": "NY", "scans": 55}
  ]
}
```

</div>
</details>

<details>
<summary>getScanMetricsForQRCodeByDevicesOS</summary>

<div>

Returns QR code scan metrics broken down by device operating system.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `qrcodeId` | <code>string</code> | Yes | The QR code ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetScanMetricsForQRCodeByDevicesOSQueries</code> | No | Query parameters: `unit` (required), `units`, `size`, `unitReference` |

**Returns:** `ScanMetrics|error`

**Sample code:**

```ballerina
bitly:ScanMetrics result = check bitlyClient->getScanMetricsForQRCodeByDevicesOS("Qr1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "metrics": [
    {"value": "ios", "scans": 250},
    {"value": "android", "scans": 150}
  ]
}
```

</div>
</details>

<details>
<summary>getScanMetricsForQRCodeByBrowser</summary>

<div>

Returns QR code scan metrics broken down by browser.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `qrcodeId` | <code>string</code> | Yes | The QR code ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetScanMetricsForQRCodeByBrowserQueries</code> | No | Query parameters: `unit` (required), `units`, `size`, `unitReference` |

**Returns:** `ScanMetrics|error`

**Sample code:**

```ballerina
bitly:ScanMetrics result = check bitlyClient->getScanMetricsForQRCodeByBrowser("Qr1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "metrics": [
    {"value": "Safari", "scans": 220},
    {"value": "Chrome Mobile", "scans": 160}
  ]
}
```

</div>
</details>

#### Bitly Pages (Sites)

<details>
<summary>createSite</summary>

<div>

Creates a new Bitly Page (link-in-bio landing page) for a group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateLaunchpad</code> | Yes | Details of the Bitly Page to create, such as the group, domain and keyword |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `BitlySite|error`

**Sample code:**

```ballerina
bitly:BitlySite result = check bitlyClient->createSite({
    groupGuid: "Ba1bc23dE4F",
    uri: "my-links"
});
```

**Sample response:**

```json
{
  "guid": "Si1bc23dE4F",
  "group_guid": "Ba1bc23dE4F",
  "uri": "my-links",
  "display_name": "",
  "status": "draft",
  "created": "2026-01-15T10:30:00+0000",
  "modified": "2026-01-15T10:30:00+0000"
}
```

</div>
</details>

<details>
<summary>getTemplates</summary>

<div>

Retrieves available Bitly Page templates, optionally filtered by category.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetTemplatesQueries</code> | No | Query parameters: `category` to filter by template category |

**Returns:** `Template[]|error`

**Sample code:**

```ballerina
bitly:Template[] result = check bitlyClient->getTemplates(category = "Link-in-bio");
```

**Sample response:**

```json
[
  {
    "guid": "Tm1bc23dE4F",
    "name": "Modern Link-in-Bio",
    "category": "Link-in-bio",
    "preview_url": "https://bitly.com/templates/modern-link-in-bio"
  }
]
```

</div>
</details>

<details>
<summary>applyTemplate</summary>

<div>

Applies a template to an existing Bitly Page, replacing its current appearance.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | A GUID for a Bitly Site |
| `payload` | <code>ApplyTemplateRequest</code> | Yes | Template to apply to the Bitly Page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `BitlySite|error`

**Sample code:**

```ballerina
bitly:BitlySite result = check bitlyClient->applyTemplate("Si1bc23dE4F", {
    templateGuid: "Tm1bc23dE4F"
});
```

**Sample response:**

```json
{
  "guid": "Si1bc23dE4F",
  "group_guid": "Ba1bc23dE4F",
  "uri": "my-links",
  "status": "draft",
  "created": "2026-01-15T10:30:00+0000",
  "modified": "2026-01-16T09:00:00+0000"
}
```

</div>
</details>

<details>
<summary>getSite</summary>

<div>

Retrieves all data necessary to render a Bitly Page, including its blocks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | A GUID for a Bitly Site |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetSiteQueries</code> | No | Optional query parameters |

**Returns:** `BitlySiteWithBlocks|error`

**Sample code:**

```ballerina
bitly:BitlySiteWithBlocks result = check bitlyClient->getSite("Si1bc23dE4F");
```

**Sample response:**

```json
{
  "guid": "Si1bc23dE4F",
  "group_guid": "Ba1bc23dE4F",
  "uri": "my-links",
  "display_name": "My Links",
  "status": "published",
  "blocks": [],
  "created": "2026-01-15T10:30:00+0000",
  "modified": "2026-01-16T09:00:00+0000"
}
```

</div>
</details>

<details>
<summary>deleteSite</summary>

<div>

Permanently deletes a Bitly Page.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | A GUID for a Bitly Site |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitlyClient->deleteSite("Si1bc23dE4F");
```

</div>
</details>

<details>
<summary>updateSite</summary>

<div>

Updates Bitly Page fields such as the URI, display name, description, and attached QR code.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | A GUID for a Bitly Site |
| `payload` | <code>UpdateSite</code> | Yes | Bitly Page fields to change |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `BitlySite|error`

**Sample code:**

```ballerina
bitly:BitlySite result = check bitlyClient->updateSite("Si1bc23dE4F", {
    displayName: "My Updated Links Page"
});
```

**Sample response:**

```json
{
  "guid": "Si1bc23dE4F",
  "group_guid": "Ba1bc23dE4F",
  "uri": "my-links",
  "display_name": "My Updated Links Page",
  "status": "draft",
  "created": "2026-01-15T10:30:00+0000",
  "modified": "2026-01-16T10:00:00+0000"
}
```

</div>
</details>

<details>
<summary>updateSiteAppearance</summary>

<div>

Replaces the full appearance settings for a Bitly Page, including theme, layout, font, and header.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | A GUID for a Bitly Site |
| `payload` | <code>BitlySiteAppearance</code> | Yes | Appearance settings for the Bitly Page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitlyClient->updateSiteAppearance("Si1bc23dE4F", {
    backgroundColor: "#ffffff",
    textColor: "#000000",
    themeId: 1
});
```

</div>
</details>

<details>
<summary>publishSite</summary>

<div>

Publishes a draft Bitly Page so it becomes the live production version.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | A GUID for a Bitly Site |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `BitlySite|error`

**Sample code:**

```ballerina
bitly:BitlySite result = check bitlyClient->publishSite("Si1bc23dE4F");
```

**Sample response:**

```json
{
  "guid": "Si1bc23dE4F",
  "group_guid": "Ba1bc23dE4F",
  "uri": "my-links",
  "display_name": "My Links",
  "status": "published",
  "created": "2026-01-15T10:30:00+0000",
  "modified": "2026-01-16T10:00:00+0000"
}
```

</div>
</details>

<details>
<summary>cloneSite</summary>

<div>

Creates a new Bitly Page as a copy of an existing one.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | A GUID for a Bitly Site to clone from |
| `payload` | <code>SiteCloneRequest</code> | Yes | URI for the cloned Bitly Page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `BitlySite|error`

**Sample code:**

```ballerina
bitly:BitlySite result = check bitlyClient->cloneSite("Si1bc23dE4F", {
    uri: "my-links-copy"
});
```

**Sample response:**

```json
{
  "guid": "Si2cd34eF5G",
  "group_guid": "Ba1bc23dE4F",
  "uri": "my-links-copy",
  "display_name": "My Links",
  "status": "draft",
  "created": "2026-01-16T10:00:00+0000",
  "modified": "2026-01-16T10:00:00+0000"
}
```

</div>
</details>

<details>
<summary>discardSiteDraft</summary>

<div>

Discards the current draft of a Bitly Page, reverting to the last published version.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | A GUID for a Bitly Site |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitlyClient->discardSiteDraft("Si1bc23dE4F");
```

</div>
</details>

<details>
<summary>deleteSiteRedirect</summary>

<div>

Removes a custom domain redirect configured on a Bitly Page.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | A GUID for a Bitly Site |
| `domain` | <code>string</code> | Yes | The custom domain the redirect is configured on |
| `keyword` | <code>string</code> | Yes | The keyword (back-half) of the redirect to delete |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitlyClient->deleteSiteRedirect("Si1bc23dE4F", "example.com", "my-links");
```

</div>
</details>

<details>
<summary>createContainer</summary>

<div>

Creates a container block (grid or carousel) on a Bitly Page.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | A GUID for a Bitly Site |
| `payload` | <code>SiteBlockContainerRequest</code> | Yes | Type of container block to add to the Bitly Page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `SiteBlock|error`

**Sample code:**

```ballerina
bitly:SiteBlock result = check bitlyClient->createContainer("Si1bc23dE4F", {
    'type: "grid"
});
```

**Sample response:**

```json
{
  "id": "Bl1bc23dE4F",
  "type": "grid",
  "site_id": "Si1bc23dE4F",
  "created": "2026-01-15T10:30:00+0000",
  "modified": "2026-01-15T10:30:00+0000"
}
```

</div>
</details>

<details>
<summary>createSiteBlock</summary>

<div>

Creates a content block (Bitlink, image, video, social, text, or digital business card) on a Bitly Page.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | A GUID for a Bitly Site |
| `payload` | <code>SiteBlockCreateRequest</code> | Yes | Content block to add to the Bitly Page, with its type and content |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `SiteBlock|error`

**Sample code:**

```ballerina
bitly:SiteBlock result = check bitlyClient->createSiteBlock("Si1bc23dE4F", {
    'type: "bitlink",
    content: {bitlinkId: "bit.ly/3zBfGpQ", linkTitle: "Visit our website"}
});
```

**Sample response:**

```json
{
  "id": "Bl2de34fG5H",
  "type": "bitlink",
  "site_id": "Si1bc23dE4F",
  "content": {
    "bitlink_id": "bit.ly/3zBfGpQ",
    "link_title": "Visit our website"
  },
  "created": "2026-01-15T10:30:00+0000",
  "modified": "2026-01-15T10:30:00+0000"
}
```

</div>
</details>

<details>
<summary>deleteSiteBlock</summary>

<div>

Removes a content block from a Bitly Page.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | A GUID for a Bitly Site |
| `blockId` | <code>string</code> | Yes | A GUID for a Bitly Site content block |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitlyClient->deleteSiteBlock("Si1bc23dE4F", "Bl2de34fG5H");
```

</div>
</details>

<details>
<summary>updateSiteBlock</summary>

<div>

Updates a content block's content, appearance, schedule, or pinned state.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | A GUID for a Bitly Site |
| `blockId` | <code>string</code> | Yes | A GUID for a Bitly Site content block |
| `payload` | <code>SiteBlockRequest</code> | Yes | Block fields to change |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `SiteBlock|error`

**Sample code:**

```ballerina
bitly:SiteBlock result = check bitlyClient->updateSiteBlock("Si1bc23dE4F", "Bl2de34fG5H", {
    content: {bitlinkId: "bit.ly/3zBfGpQ", linkTitle: "Updated title"}
});
```

**Sample response:**

```json
{
  "id": "Bl2de34fG5H",
  "type": "bitlink",
  "site_id": "Si1bc23dE4F",
  "content": {
    "bitlink_id": "bit.ly/3zBfGpQ",
    "link_title": "Updated title"
  },
  "created": "2026-01-15T10:30:00+0000",
  "modified": "2026-01-16T10:00:00+0000"
}
```

</div>
</details>

<details>
<summary>prevalidateYouTubeVideoButton</summary>

<div>

Pre-validates a YouTube video ID before using it as a button on a Bitly Page.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `launchpadId` | <code>string</code> | Yes | A GUID for a Bitly Link Launchpad (site) |
| `payload` | <code>PrevalidateYouTubeVideoRequest</code> | Yes | YouTube video to validate before it is used as a button |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `YoutubeVideoRequest|error`

**Sample code:**

```ballerina
bitly:YoutubeVideoRequest result = check bitlyClient->prevalidateYouTubeVideoButton("Si1bc23dE4F", {
    videoId: "dQw4w9WgXcQ"
});
```

**Sample response:**

```json
{
  "video_id": "dQw4w9WgXcQ",
  "title": "Example Video",
  "thumbnail_url": "https://img.youtube.com/vi/dQw4w9WgXcQ/maxresdefault.jpg"
}
```

</div>
</details>

<details>
<summary>createSiteImage</summary>

<div>

Adds an image to a Bitly Page from an upload GUID or URL, with an intended use and optional crop.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | A GUID for a Bitly Site |
| `payload` | <code>SiteImageUpload</code> | Yes | Image to add to the Bitly Page |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `ImageUploadResponse|error`

**Sample code:**

```ballerina
bitly:ImageUploadResponse result = check bitlyClient->createSiteImage("Si1bc23dE4F", {
    imageUrl: "https://www.example.com/logo.png"
});
```

**Sample response:**

```json
{
  "image_guid": "Im1bc23dE4F",
  "image_url": "https://cdn.bitly.com/sites/Si1bc23dE4F/Im1bc23dE4F.png"
}
```

</div>
</details>

#### Site Aggregate Analytics

<details>
<summary>getAggregateSitesOverview</summary>

<div>

Returns an overview of total views and clicks across multiple Bitly Pages for a time window.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetAggregateSitesOverviewQueries</code> | Yes | Query parameters: `unit` (required), `units`, `site` (filter by site GUIDs), `unitReference`, `reportGuid` |

**Returns:** `SitesOverview|error`

**Sample code:**

```ballerina
bitly:SitesOverview result = check bitlyClient->getAggregateSitesOverview(unit = "day", units = 30);
```

**Sample response:**

```json
{
  "views": 4850.0,
  "clicks": 1320.0,
  "info": "Aggregate overview for all sites in the time window"
}
```

</div>
</details>

<details>
<summary>getAggregateSiteViewsOverTime</summary>

<div>

Returns time-series view counts across multiple Bitly Pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetAggregateSiteViewsOverTimeQueries</code> | Yes | Query parameters: `unit` (required), `units`, `site`, `unitReference`, `reportGuid` |

**Returns:** `AggregateClicksForBitlinks|error`

**Sample code:**

```ballerina
bitly:AggregateClicksForBitlinks result = check bitlyClient->getAggregateSiteViewsOverTime(unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "link_clicks": [
    {"date": "2026-01-15T00:00:00+0000", "clicks": 320},
    {"date": "2026-01-14T00:00:00+0000", "clicks": 285}
  ]
}
```

</div>
</details>

<details>
<summary>getAggregateSiteViewsByCity</summary>

<div>

Returns site view metrics broken down by city across multiple Bitly Pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetAggregateSiteViewsByCityQueries</code> | Yes | Query parameters: `unit` (required), `units`, `site`, `unitReference`, `reportGuid` |

**Returns:** `AggregateClicksForBitlinksByCitiesFacet|error`

**Sample code:**

```ballerina
bitly:AggregateClicksForBitlinksByCitiesFacet result = check bitlyClient->getAggregateSiteViewsByCity(unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "facet": "cities",
  "metrics": [
    {"city": "New York", "country": "US", "region": "NY", "clicks": 410}
  ]
}
```

</div>
</details>

<details>
<summary>getAggregateSiteViewsByCountry</summary>

<div>

Returns site view metrics broken down by country across multiple Bitly Pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetAggregateSiteViewsByCountryQueries</code> | Yes | Query parameters: `unit` (required), `units`, `site`, `unitReference`, `reportGuid` |

**Returns:** `AggregateClicksForBitlinksByFacet|error`

**Sample code:**

```ballerina
bitly:AggregateClicksForBitlinksByFacet result = check bitlyClient->getAggregateSiteViewsByCountry(unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "facet": "countries",
  "metrics": [
    {"value": "US", "clicks": 2100},
    {"value": "GB", "clicks": 580}
  ]
}
```

</div>
</details>

<details>
<summary>getAggregateSiteViewsByDevice</summary>

<div>

Returns site view metrics broken down by device type across multiple Bitly Pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetAggregateSiteViewsByDeviceQueries</code> | Yes | Query parameters: `unit` (required), `units`, `site`, `unitReference`, `reportGuid` |

**Returns:** `AggregateClicksForBitlinksByFacet|error`

**Sample code:**

```ballerina
bitly:AggregateClicksForBitlinksByFacet result = check bitlyClient->getAggregateSiteViewsByDevice(unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "facet": "devices",
  "metrics": [
    {"value": "mobile", "clicks": 3200},
    {"value": "desktop", "clicks": 1200}
  ]
}
```

</div>
</details>

<details>
<summary>getAggregateSiteViewsByReferrer</summary>

<div>

Returns site view metrics broken down by referrer across multiple Bitly Pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetAggregateSiteViewsByReferrerQueries</code> | Yes | Query parameters: `unit` (required), `units`, `site`, `unitReference`, `reportGuid` |

**Returns:** `AggregateClicksForBitlinksByFacet|error`

**Sample code:**

```ballerina
bitly:AggregateClicksForBitlinksByFacet result = check bitlyClient->getAggregateSiteViewsByReferrer(unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "facet": "referrers",
  "metrics": [
    {"value": "instagram.com", "clicks": 1800},
    {"value": "direct", "clicks": 1200}
  ]
}
```

</div>
</details>

<details>
<summary>getSiteClicksOverTime</summary>

<div>

Returns time-series button click counts across multiple Bitly Pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetSiteClicksOverTimeQueries</code> | Yes | Query parameters: `unit` (required), `units`, `site`, `unitReference`, `reportGuid` |

**Returns:** `AggregateClicksForBitlinks|error`

**Sample code:**

```ballerina
bitly:AggregateClicksForBitlinks result = check bitlyClient->getSiteClicksOverTime(unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "link_clicks": [
    {"date": "2026-01-15T00:00:00+0000", "clicks": 95}
  ]
}
```

</div>
</details>

<details>
<summary>getSiteClicksByCities</summary>

<div>

Returns site button click metrics broken down by city across multiple Bitly Pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetSiteClicksByCitiesQueries</code> | Yes | Query parameters: `unit` (required), `units`, `site`, `unitReference`, `reportGuid` |

**Returns:** `AggregateClicksForBitlinksByCitiesFacet|error`

**Sample code:**

```ballerina
bitly:AggregateClicksForBitlinksByCitiesFacet result = check bitlyClient->getSiteClicksByCities(unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "facet": "cities",
  "metrics": [
    {"city": "London", "country": "GB", "region": "ENG", "clicks": 85}
  ]
}
```

</div>
</details>

<details>
<summary>getSiteClicksByCountries</summary>

<div>

Returns site button click metrics broken down by country across multiple Bitly Pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetSiteClicksByCountriesQueries</code> | Yes | Query parameters: `unit` (required), `units`, `site`, `unitReference`, `reportGuid` |

**Returns:** `AggregateClicksForBitlinksByFacet|error`

**Sample code:**

```ballerina
bitly:AggregateClicksForBitlinksByFacet result = check bitlyClient->getSiteClicksByCountries(unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "facet": "countries",
  "metrics": [
    {"value": "US", "clicks": 450},
    {"value": "CA", "clicks": 120}
  ]
}
```

</div>
</details>

<details>
<summary>getSiteClicksByDevices</summary>

<div>

Returns site button click metrics broken down by device type across multiple Bitly Pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetSiteClicksByDevicesQueries</code> | Yes | Query parameters: `unit` (required), `units`, `site`, `unitReference`, `reportGuid` |

**Returns:** `AggregateClicksForBitlinksByFacet|error`

**Sample code:**

```ballerina
bitly:AggregateClicksForBitlinksByFacet result = check bitlyClient->getSiteClicksByDevices(unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "facet": "devices",
  "metrics": [
    {"value": "mobile", "clicks": 680},
    {"value": "desktop", "clicks": 220}
  ]
}
```

</div>
</details>

<details>
<summary>getSiteFilteredTopPageButtons</summary>

<div>

Returns the top-performing buttons on Bitly Pages, ranked by click count.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetSiteFilteredTopPageButtonsQueries</code> | Yes | Query parameters: `unit` (required), `units`, `site`, `unitReference`, `reportGuid` |

**Returns:** `SortedButtons|error`

**Sample code:**

```ballerina
bitly:SortedButtons result = check bitlyClient->getSiteFilteredTopPageButtons(unit = "day", units = 30);
```

**Sample response:**

```json
{
  "buttons": [
    {
      "id": "Bl2de34fG5H",
      "title": "Visit our website",
      "button_type": "bitlink",
      "microsite_guid": "Si1bc23dE4F"
    }
  ]
}
```

</div>
</details>

<details>
<summary>getDigitalCardDownloadsOverTime</summary>

<div>

Returns time-series download counts for digital business cards hosted on Bitly Pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetDigitalCardDownloadsOverTimeQueries</code> | Yes | Query parameters: `unit` (required), `units`, `site`, `unitReference`, `reportGuid` |

**Returns:** `AggregateClicksForBitlinks|error`

**Sample code:**

```ballerina
bitly:AggregateClicksForBitlinks result = check bitlyClient->getDigitalCardDownloadsOverTime(unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "link_clicks": [
    {"date": "2026-01-15T00:00:00+0000", "clicks": 18}
  ]
}
```

</div>
</details>

#### Site Analytics

<details>
<summary>getMetricsForSitesByCountries</summary>

<div>

Returns view metrics for a specific Bitly Page broken down by country.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | A GUID for a Bitly Site |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetMetricsForSitesByCountriesQueries</code> | No | Query parameters: `unit`, `units`, `size`, `unitReference` |

**Returns:** `SiteViewMetrics|error`

**Sample code:**

```ballerina
bitly:SiteViewMetrics result = check bitlyClient->getMetricsForSitesByCountries("Si1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "facet": "countries",
  "site_views": [
    {"value": "US", "views": 1800},
    {"value": "GB", "views": 420}
  ]
}
```

</div>
</details>

<details>
<summary>getMetricsForSiteByCities</summary>

<div>

Returns view metrics for a specific Bitly Page broken down by city.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | A GUID for a Bitly Site |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetMetricsForSiteByCitiesQueries</code> | No | Query parameters: `unit`, `units`, `size`, `unitReference` |

**Returns:** `SiteCityViewMetrics|error`

**Sample code:**

```ballerina
bitly:SiteCityViewMetrics result = check bitlyClient->getMetricsForSiteByCities("Si1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "facet": "cities",
  "site_views": [
    {"city": "New York", "country": "US", "region": "NY", "views": 410}
  ]
}
```

</div>
</details>

<details>
<summary>getMetricsForSiteByDevices</summary>

<div>

Returns view metrics for a specific Bitly Page broken down by device type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | A GUID for a Bitly Site |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetMetricsForSiteByDevicesQueries</code> | No | Query parameters: `unit`, `units`, `size`, `unitReference` |

**Returns:** `SiteViewMetrics|error`

**Sample code:**

```ballerina
bitly:SiteViewMetrics result = check bitlyClient->getMetricsForSiteByDevices("Si1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "facet": "devices",
  "site_views": [
    {"value": "mobile", "views": 2800},
    {"value": "desktop", "views": 980}
  ]
}
```

</div>
</details>

<details>
<summary>getMetricsForSiteByReferrers</summary>

<div>

Returns view metrics for a specific Bitly Page broken down by referrer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | A GUID for a Bitly Site |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetMetricsForSiteByReferrersQueries</code> | No | Query parameters: `unit`, `units`, `size`, `unitReference` |

**Returns:** `SiteViewMetrics|error`

**Sample code:**

```ballerina
bitly:SiteViewMetrics result = check bitlyClient->getMetricsForSiteByReferrers("Si1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "facet": "referrers",
  "site_views": [
    {"value": "instagram.com", "views": 1500},
    {"value": "direct", "views": 980}
  ]
}
```

</div>
</details>

<details>
<summary>getLinkPerformanceForSite</summary>

<div>

Returns click performance counts for each button/link on a Bitly Page.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | A GUID for a Bitly Site |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetLinkPerformanceForSiteQueries</code> | No | Query parameters: `unit`, `units`, `size`, `unitReference`, `page` |

**Returns:** `SiteLinkPerformance|error`

**Sample code:**

```ballerina
bitly:SiteLinkPerformance result = check bitlyClient->getLinkPerformanceForSite("Si1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "total": 3,
  "link_clicks": [
    {
      "bitlink_id": "bit.ly/3zBfGpQ",
      "title": "Visit our website",
      "clicks": 320,
      "is_active": true
    }
  ]
}
```

</div>
</details>

<details>
<summary>getViewsForSite</summary>

<div>

Returns time-series view counts for a specific Bitly Page.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | A GUID for a Bitly Site |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetViewsForSiteQueries</code> | No | Query parameters: `unit`, `units`, `size`, `unitReference` |

**Returns:** `SiteViewMetrics|error`

**Sample code:**

```ballerina
bitly:SiteViewMetrics result = check bitlyClient->getViewsForSite("Si1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "facet": "views",
  "site_views": [
    {"value": "2026-01-15", "views": 320}
  ]
}
```

</div>
</details>

<details>
<summary>getViewsSummaryForSite</summary>

<div>

Returns a summary of total views for a specific Bitly Page over a time window.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | A GUID for a Bitly Site |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries` | <code>GetViewsSummaryForSiteQueries</code> | No | Query parameters: `unit`, `units`, `unitReference` |

**Returns:** `SiteViewsSummary|error`

**Sample code:**

```ballerina
bitly:SiteViewsSummary result = check bitlyClient->getViewsSummaryForSite("Si1bc23dE4F", unit = "day", units = 30);
```

**Sample response:**

```json
{
  "unit": "day",
  "units": 30,
  "unit_reference": "2026-01-15T00:00:00+0000",
  "total_views": 4850
}
```

</div>
</details>

#### OAuth App

<details>
<summary>getOAuthApp</summary>

<div>

Retrieves details of a registered OAuth application by its client ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `clientId` | <code>string</code> | Yes | The client ID of an OAuth app |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `OAuthApp|error`

**Sample code:**

```ballerina
bitly:OAuthApp result = check bitlyClient->getOAuthApp("my-oauth-client-id");
```

**Sample response:**

```json
{
  "client_id": "my-oauth-client-id",
  "name": "My Integration App",
  "description": "App that integrates with Bitly",
  "link": "https://www.example.com",
  "owner": "jsmith"
}
```

</div>
</details>