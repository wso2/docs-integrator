---
connector: true
connector_name: "ebay.recommendation"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Ebay Recommendation connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Interact with the eBay Recommendation API to retrieve Promoted Listings ad recommendations and trending bid percentages for a seller's active listings. |

---

## Client

Retrieves Promoted Listings ad recommendations and trending bid percentages that eBay sellers can use to optimize their active listings.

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
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality which provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding on the client side; `nil` values are treated as optional and absent fields are handled as `nilable` types |

### Initializing the client

```ballerina
import ballerinax/ebay.recommendation;

recommendation:ConnectionConfig config = {
    auth: {
        clientId: "<clientId>",
        clientSecret: "<clientSecret>",
        refreshToken: "<refreshToken>"
    }
};
recommendation:Client recommendationClient = check new (config);
```

### Operations

#### Listing Recommendations

<details>
<summary>findListingRecommendations</summary>

<div>

Returns a paginated collection of Promoted Listings ad recommendations for a seller's active listings, including whether eBay recommends promoting each listing and the trending bid percentage to use. Pass specific listing IDs in the request body to target a subset of listings, or send an empty body to retrieve recommendations across all active listings (eBay returns only those where `promoteWithAd` is `RECOMMENDED` in that case).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>FindListingRecommendationsHeaders</code> | Yes | Headers to be sent with the request; must include the eBay marketplace ID |
| `headers.xEBAYCMARKETPLACEID` | <code>string</code> | Yes | The eBay marketplace where the listings are active (e.g. `EBAY_US`), sent as the `X-EBAY-C-MARKETPLACE-ID` HTTP header |
| `payload` | <code>FindListingRecommendationRequest</code> | Yes | Listing IDs for which to retrieve recommendations; pass an empty record `&#123;&#125;` to target all active listings |
| `payload.listingIds` | <code>string[]</code> | No | A list of up to 500 Trading API listing IDs for which to retrieve recommendations |
| `filter` | <code>string</code> | No | Key-value filter to restrict recommendation types returned; currently only `recommendationTypes:&#123;AD&#125;` is supported. Default: `recommendationTypes:&#123;AD&#125;` |
| `offset` | <code>string</code> | No | Number of results to skip before returning the first result; use with `limit` for pagination. Default: `0` |
| `limit` | <code>string</code> | No | Maximum number of recommendations to return per page. Default: `10`, Maximum: `500` |

**Returns:** `PagedListingRecommendationCollection|error?`

**Sample code:**

```ballerina
recommendation:PagedListingRecommendationCollection? result = check recommendationClient->findListingRecommendations(
    {xEBAYCMARKETPLACEID: "EBAY_US"},
    {listingIds: ["123456789012", "234567890123"]},
    filter = "recommendationTypes:{AD}",
    'limit = "10",
    offset = "0"
);
```

**Sample response:**

```json
{
  "href": "https://api.ebay.com/sell/recommendation/v1/find?limit=10&offset=0",
  "total": 2,
  "limit": 10,
  "offset": 0,
  "listingRecommendations": [
    {
      "listingId": "123456789012",
      "marketing": {
        "ad": {
          "promoteWithAd": "RECOMMENDED",
          "bidPercentages": [
            {
              "basis": "ITEM",
              "value": "4.5"
            },
            {
              "basis": "TRENDING",
              "value": "3.2"
            }
          ]
        }
      }
    },
    {
      "listingId": "234567890123",
      "marketing": {
        "ad": {
          "promoteWithAd": "RECOMMENDED",
          "bidPercentages": [
            {
              "basis": "ITEM",
              "value": "2.8"
            },
            {
              "basis": "TRENDING",
              "value": "2.1"
            }
          ]
        }
      }
    }
  ]
}
```

</div>
</details>