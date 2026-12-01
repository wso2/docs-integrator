---
connector: true
connector_name: "ebay.listing"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Ebay Listing connector exposes the following clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Create eBay listing drafts from items on a partner site, with product details, pricing, charity information and listing format. |

---

## Client

The `Client` connects to the eBay Listing API (`https://api.ebay.com/sell/listing/v1_beta`). It exposes 1 operation. The operation takes the eBay marketplace ID in its `headers` record.

### Configuration

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:BearerTokenConfig&#124;OAuth2RefreshTokenGrantConfig</code> | Required | Configurations related to client authentication |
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
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding on the client side. When enabled, `nil` values are treated as optional, and absent fields are handled as `nilable` types. Enabled by default. |

### Initializing the client

```ballerina
import ballerinax/ebay.listing;

configurable string clientId = ?;
configurable string clientSecret = ?;
configurable string refreshToken = ?;

final listing:Client listingClient = check new ({
    auth: {
        clientId,
        clientSecret,
        refreshToken,
        refreshUrl: "https://api.ebay.com/identity/v1/oauth2/token"
    }
});
```

### Operations

#### Item drafts

<details>
<summary>createItemDraft</summary>

<div>

Create an item draft.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateItemDraftHeaders</code> | Yes | Request headers, including the required `xEBAYCMARKETPLACEID`. Optional: `contentLanguage`. |
| `payload` | <code>ItemDraft</code> | Yes | Item details used to create the eBay listing draft. |

**Returns:** `ItemDraftResponse|error`

**Sample code:**

```ballerina
listing:ItemDraftResponse result = check listingClient->createItemDraft({xEBAYCMARKETPLACEID: "EBAY_US"}, {condition: "NEW", categoryId: "9355", format: "FIXED_PRICE", product: {title: "Wireless Headphones", brand: "Acme"}});
```

**Sample response:**

```json
{
  "itemDraftId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "sellFlowUrl": "https://example.com/resource",
  "sellFlowNativeUri": "string"
}
```

</div>
</details>
