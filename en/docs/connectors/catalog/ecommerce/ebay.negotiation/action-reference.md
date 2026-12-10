---
connector: true
connector_name: "ebay.negotiation"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The eBay Negotiation connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Interact with the eBay Negotiation API to find eligible listings and send discount offers to interested buyers |

---

## Client

The Client provides access to the eBay Negotiation API, enabling sellers to find eligible listings and send discount offers to buyers who have shown interest in their items.

### Configuration

#### ConnectionConfig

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
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding on the client side; nil values are treated as optional and absent fields as nilable types |

### Initializing the client

```ballerina
import ballerinax/ebay.negotiation;

negotiation:ConnectionConfig config = {
    auth: {
        clientId: "<clientId>",
        clientSecret: "<clientSecret>",
        refreshToken: "<refreshToken>",
        refreshUrl: "https://api.ebay.com/identity/v1/oauth2/token"
    }
};
negotiation:Client client = check new (config);
```

### Operations

#### Listing Discovery

<details>
<summary>findEligibleItems</summary>

<div>

Find eBay listings that are eligible for seller-initiated discount offers. These are listings where buyers have shown interest, such as by adding an item to their watchlist or abandoning a shopping cart. Results are paginated using the `limit` and `offset` query parameters, allowing callers to page through large result sets.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `xEBAYCMARKETPLACEID` | <code>string</code> | Yes | The eBay marketplace on which to search for eligible listings (e.g., `EBAY_US`) |
| `limit` | <code>string</code> | No | Maximum number of items to return per page. Min: 1, Max: 200. Default: 10 |
| `offset` | <code>string</code> | No | Number of results to skip before returning the first result. Default: 0 |

**Returns:** `PagedEligibleItemCollection|error?`

**Sample code:**

```ballerina
negotiation:PagedEligibleItemCollection? result = check client->findEligibleItems(
    {xEBAYCMARKETPLACEID: "EBAY_US"},
    'limit = "10",
    offset = "0"
);
```

**Sample response:**

```json
{
  "href": "https://api.ebay.com/sell/negotiation/v1/find_eligible_items?limit=10&offset=0",
  "total": 25,
  "offset": 0,
  "limit": 10,
  "next": "https://api.ebay.com/sell/negotiation/v1/find_eligible_items?limit=10&offset=10",
  "eligibleItems": [
    {
      "listingId": "264787319805"
    },
    {
      "listingId": "264787319806"
    }
  ]
}
```

</div>
</details>

#### Offer Management

<details>
<summary>sendOfferToInterestedBuyers</summary>

<div>

Send a discount offer to buyers who have shown interest in a specific listing. The seller can discount the item by a percentage off the original listing price or by specifying a new lower price directly. Each request targets exactly one listing at a time, so `offeredItems` must contain a single element. The offer includes a configurable duration, an optional seller message to increase conversion, and a flag controlling whether the buyer may submit a counter-offer (currently must be `false`).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `xEBAYCMARKETPLACEID` | <code>string</code> | Yes | The eBay marketplace on which your listings with eligible buyers appear |
| `contentType` | <code>string</code> | Yes | Format of the request body; must be `application/json` |
| `payload` | <code>SendOffersRequest</code> | Yes | The offer details to send to interested buyers |
| `payload.allowCounterOffer` | <code>boolean</code> | No | If `true`, the buyer may submit a counter-offer; currently must be set to `false` |
| `payload.offeredItems` | <code>OfferedItem[]</code> | No | Array of items and their offer details; currently supports exactly one element per request |
| `payload.offerDuration` | <code>TimeDuration</code> | No | The duration of the offer, specified as a unit and integer value (e.g., DAY and 2) |
| `payload.message` | <code>string</code> | No | A seller-defined message sent to interested buyers alongside the offer (maximum 2,000 characters) |

**Returns:** `SendOffersResponse|error`

**Sample code:**

```ballerina
negotiation:SendOffersResponse result = check client->sendOfferToInterestedBuyers(
    {xEBAYCMARKETPLACEID: "EBAY_US", contentType: "application/json"},
    {
        allowCounterOffer: false,
        message: "Special discount just for you!",
        offerDuration: {unit: "DAY", value: 2},
        offeredItems: [{listingId: "264787319805", discountPercentage: "10", quantity: 1}]
    }
);
```

**Sample response:**

```json
{
  "offers": [
    {
      "offerId": "5006896482",
      "offerStatus": "PENDING",
      "offerType": "SELLER_INITIATED_OFFER",
      "creationDate": "2024-01-15T10:30:00.000Z",
      "lastModifiedDate": "2024-01-15T10:30:00.000Z",
      "initiatedBy": "seller_username",
      "allowCounterOffer": false,
      "message": "Special discount just for you!",
      "offerDuration": {
        "unit": "DAY",
        "value": 2
      },
      "offeredItems": [
        {
          "listingId": "264787319805",
          "discountPercentage": "10",
          "quantity": 1,
          "price": {
            "value": "90.00",
            "currency": "USD"
          }
        }
      ],
      "buyer": {
        "maskedUsername": "b***r"
      },
      "revision": "1"
    }
  ]
}
```

</div>
</details>