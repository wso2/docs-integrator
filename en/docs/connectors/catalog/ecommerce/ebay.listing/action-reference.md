---
connector: true
connector_name: "ebay.listing"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The eBay Listing connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Create eBay listing drafts from partner-site item details via the eBay Listing API |

---

## Client

The `ebay.listing:Client` submits item draft requests to the eBay Listing API so that sellers can review and publish listings created from partner-site item details.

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
| `followRedirects` | <code>http:FollowRedirects</code> | None | Configurations associated with redirection |
| `poolConfig` | <code>http:PoolConfiguration</code> | None | Configurations associated with request pooling |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching related configurations |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Specifies the way of handling compression (`accept-encoding`) header |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | None | Configurations associated with the behaviour of the Circuit Breaker |
| `retryConfig` | <code>http:RetryConfig</code> | None | Configurations associated with retrying |
| `cookieConfig` | <code>http:CookieConfig</code> | None | Configurations associated with cookies |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | <code>&#123;&#125;</code> | Configurations associated with inbound response size limits |
| `secureSocket` | <code>http:ClientSecureSocket</code> | None | SSL/TLS-related options |
| `proxy` | <code>http:ProxyConfig</code> | None | Proxy server related options |
| `socketConfig` | <code>http:ClientSocketConfig</code> | <code>&#123;&#125;</code> | Provides settings related to client socket configuration |
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding; `nil` values are treated as optional and absent fields as `nilable` types |

### Initializing the client

```ballerina
import ballerinax/ebay.listing;

listing:ConnectionConfig config = {
    auth: {
        clientId: "<clientId>",
        clientSecret: "<clientSecret>",
        refreshToken: "<refreshToken>",
        refreshUrl: "https://api.ebay.com/identity/v1/oauth2/token"
    }
};
listing:Client client = check new (config);
```

### Operations

#### Listing Draft Management

<details>
<summary>createItemDraft</summary>

<div>

Automatically creates an eBay listing draft from item details supplied by a partner site, returning the draft ID and a URL that the seller visits to review and publish the listing.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateItemDraftHeaders</code> | Yes | Request headers including the target eBay marketplace ID and optional content language |
| `headers.xEBAYCMARKETPLACEID` | <code>string</code> | Yes | The eBay marketplace ID to target (e.g. `EBAY_US`) |
| `headers.contentLanguage` | <code>string</code> | No | The natural language of the seller; required as `fr-CA` when targeting `EBAY_CA` in French |
| `payload` | <code>ItemDraft</code> | Yes | The item details used to create the eBay listing draft |
| `payload.condition` | <code>string</code> | No | Condition of the item, e.g. `NEW`, `USED_EXCELLENT`, or `CERTIFIED_REFURBISHED` |
| `payload.format` | <code>string</code> | No | Listing format: `FIXED_PRICE` or `AUCTION` |
| `payload.categoryId` | <code>string</code> | No | The ID of the leaf eBay category for the item |
| `payload.product` | <code>Product</code> | No | Product details including title, brand, description, images, and item aspects |
| `payload.pricingSummary` | <code>PricingSummary</code> | No | Pricing details including fixed price, auction start price, and auction reserve price |
| `payload.charity` | <code>Charity</code> | No | Charitable organization and donation percentage to associate with the listing |

**Returns:** `ItemDraftResponse|error`

**Sample code:**

```ballerina
listing:ItemDraft draft = {
    condition: "NEW",
    format: "FIXED_PRICE",
    categoryId: "15032",
    product: {
        title: "Levi's 501 size 10 black jeans",
        brand: "Levi's",
        description: "Classic straight-leg jeans in excellent condition."
    },
    pricingSummary: {
        price: {currency: "USD", value: "49.99"}
    }
};
listing:ItemDraftResponse response = check client->createItemDraft(
    {xEBAYCMARKETPLACEID: "EBAY_US"},
    draft
);
```

**Sample response:**

```json
{
  "itemDraftId": "v1|1234567890|0",
  "sellFlowUrl": "https://www.ebay.com/sl/prelist/suggest?id_token=<session_token>",
  "sellFlowNativeUri": "ebay://sell/listing?id_token=<session_token>"
}
```

</div>
</details>