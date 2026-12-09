---
connector: true
connector_name: "ebay.browse"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The eBay Browse connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Interact with the eBay Buy Browse API to search listings, retrieve item details, browse item groups, convert legacy IDs, and check compatibility |

---

## Client

The `Client` connects to the eBay Buy Browse API, enabling applications to search listings, retrieve item details, browse item groups, and check part compatibility.

### Configuration

#### ConnectionConfig

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>OAuth2ClientCredentialsGrantConfig</code> | Required | OAuth2 client credentials for authenticating with the eBay API |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | Maximum time to wait (in seconds) for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting `forwarded`/`x-forwarded` header |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching related configurations |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Specifies the way of handling compression (`accept-encoding`) header |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | Optional | Configurations associated with the behaviour of the Circuit Breaker |
| `retryConfig` | <code>http:RetryConfig</code> | Optional | Configurations associated with retrying |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Configurations associated with Redirection |
| `poolConfig` | <code>http:PoolConfiguration</code> | Optional | Configurations associated with request pooling |
| `cookieConfig` | <code>http:CookieConfig</code> | Optional | Configurations associated with cookies |
| `secureSocket` | <code>http:ClientSecureSocket</code> | Optional | SSL/TLS-related options |
| `proxy` | <code>http:ProxyConfig</code> | Optional | Proxy server related options |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | <code>&#123;&#125;</code> | Configurations associated with inbound response size limits |
| `socketConfig` | <code>http:ClientSocketConfig</code> | <code>&#123;&#125;</code> | Provides settings related to client socket configuration |
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding; nil values are treated as optional |

### Initializing the client

```ballerina
import ballerinax/ebay.browse;

browse:ConnectionConfig config = {
    auth: {
        clientId: "<clientId>",
        clientSecret: "<clientSecret>"
    }
};
browse:Client client = check new (config);
```

### Operations

#### Search Operations

<details>
<summary>Search items</summary>

<div>

Searches eBay listings by keyword, category, GTIN, ePID, charity, or aspect filters, with support for filtering, sorting, and pagination.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>SearchItemsHeaders</code> | No | Optional request headers including marketplace ID (`xEBAYCMARKETPLACEID`), locale (`acceptLanguage`), and affiliate/shipping context (`xEBAYCENDUSERCTX`) |
| `queries.q` | <code>string</code> | No | One or more keywords to search for items on eBay (max 100 characters) |
| `queries.categoryIds` | <code>string</code> | No | Category ID or comma-separated list of category IDs to limit results |
| `queries.filter` | <code>string</code> | No | Field filters to limit/customize the result set (e.g., `price:[10..50]`) |
| `queries.sort` | <code>string</code> | No | Sort criteria: `price`, `-price`, `distance`, `newlyListed`, or `endingSoonest` |
| `queries.limit` | <code>string</code> | No | Number of items per page (min 1, max 200, default 50) |
| `queries.offset` | <code>string</code> | No | Number of items to skip in the result set (min 0, max 9999, default 0) |
| `queries.epid` | <code>string</code> | No | eBay product identifier to limit results to a specific product |
| `queries.gtin` | <code>string</code> | No | Global Trade Item Number (UPC, EAN, or ISBN) to search by |
| `queries.charityIds` | <code>string</code> | No | Comma-separated charity IDs to filter results (US and UK only, max 20) |
| `queries.fieldgroups` | <code>string</code> | No | Additional response fields: `ASPECT_REFINEMENTS`, `BUYING_OPTION_REFINEMENTS`, `CATEGORY_REFINEMENTS`, `CONDITION_REFINEMENTS`, `EXTENDED`, `MATCHING_ITEMS`, or `FULL` |
| `queries.aspectFilter` | <code>string</code> | No | Aspect name/value pairs to filter results (e.g., `categoryId:15724,Color:{Red}`) |
| `queries.compatibilityFilter` | <code>string</code> | No | Vehicle attribute name/value pairs for parts-compatibility searches |
| `queries.autoCorrect` | <code>string</code> | No | Enable auto correction; valid value: `KEYWORD` |

**Returns:** `SearchPagedCollection|error`

**Sample code:**

```ballerina
browse:SearchPagedCollection results = check client->searchItems(
    {xEBAYCMARKETPLACEID: "EBAY_US"},
    {
        q: "wireless headphones",
        filter: "buyingOptions:{FIXED_PRICE}",
        sort: "price",
        'limit: "5"
    }
);
```

**Sample response:**

```json
{
  "total": 1842,
  "limit": 5,
  "offset": 0,
  "href": "https://api.ebay.com/buy/browse/v1/item_summary/search?q=wireless+headphones&limit=5",
  "next": "https://api.ebay.com/buy/browse/v1/item_summary/search?q=wireless+headphones&limit=5&offset=5",
  "itemSummaries": [
    {
      "itemId": "v1|2**********1|0",
      "title": "Sony WH-1000XM5 Wireless Noise Canceling Headphones",
      "condition": "New",
      "conditionId": "1000",
      "price": {
        "value": "279.99",
        "currency": "USD"
      },
      "seller": {
        "username": "electronics_depot",
        "feedbackScore": 42350,
        "feedbackPercentage": "99.8"
      },
      "buyingOptions": ["FIXED_PRICE"],
      "itemWebUrl": "https://www.ebay.com/itm/2**********1",
      "image": {
        "imageUrl": "https://i.ebayimg.com/images/g/abc123/s-l400.jpg"
      },
      "shippingOptions": [
        {
          "shippingCostType": "FIXED",
          "shippingCost": { "value": "0.00", "currency": "USD" }
        }
      ],
      "topRatedBuyingExperience": true,
      "itemCreationDate": "2024-10-15T08:30:00.000Z"
    }
  ],
  "refinement": {
    "dominantCategoryId": "112529"
  }
}
```

</div>
</details>

<details>
<summary>Search items by image</summary>

<div>

Searches eBay listings for items that visually match a supplied Base64-encoded image, with optional category, filter, and pagination parameters.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>SearchItemsByImageHeaders</code> | Yes | Request headers; `contentType` is required and must be `application/json`; `xEBAYCMARKETPLACEID`, `acceptLanguage`, and `xEBAYCENDUSERCTX` are optional |
| `payload` | <code>SearchByImageRequest</code> | Yes | Container for the image; `image` field holds the Base64-encoded image string |
| `queries.categoryIds` | <code>string</code> | No | Category ID or comma-separated list to limit results |
| `queries.filter` | <code>string</code> | No | Field filters to limit the result set |
| `queries.sort` | <code>string</code> | No | Sort criteria (currently best-match only) |
| `queries.limit` | <code>string</code> | No | Number of items per page (min 1, max 200, default 50) |
| `queries.offset` | <code>string</code> | No | Number of items to skip (min 0, max 9999, default 0) |
| `queries.fieldgroups` | <code>string</code> | No | Additional response fields: `ASPECT_REFINEMENTS`, `BUYING_OPTION_REFINEMENTS`, `CATEGORY_REFINEMENTS`, `CONDITION_REFINEMENTS`, `EXTENDED`, `MATCHING_ITEMS`, or `FULL` |
| `queries.charityIds` | <code>string</code> | No | Comma-separated charity IDs (US and UK only, max 20) |
| `queries.aspectFilter` | <code>string</code> | No | Aspect name/value pairs to filter results |

**Returns:** `SearchPagedCollection|error`

**Sample code:**

```ballerina
browse:SearchByImageRequest imageRequest = {
    image: "<base64EncodedImageString>"
};
browse:SearchPagedCollection results = check client->searchItemsByImage(
    {contentType: "application/json", xEBAYCMARKETPLACEID: "EBAY_US"},
    imageRequest,
    {categoryIds: "29792", 'limit: "10"}
);
```

**Sample response:**

```json
{
  "total": 320,
  "limit": 10,
  "offset": 0,
  "href": "https://api.ebay.com/buy/browse/v1/item_summary/search_by_image?limit=10",
  "itemSummaries": [
    {
      "itemId": "v1|3**********5|0",
      "title": "Nike Air Max 270 Men's Running Shoes Black White",
      "condition": "New",
      "conditionId": "1000",
      "price": {
        "value": "89.99",
        "currency": "USD"
      },
      "seller": {
        "username": "sneaker_world",
        "feedbackScore": 15200,
        "feedbackPercentage": "99.5"
      },
      "buyingOptions": ["FIXED_PRICE"],
      "image": {
        "imageUrl": "https://i.ebayimg.com/images/g/xyz456/s-l400.jpg"
      },
      "itemWebUrl": "https://www.ebay.com/itm/3**********5"
    }
  ]
}
```

</div>
</details>

#### Item Retrieval

<details>
<summary>Get item</summary>

<div>

Retrieves the full details of a single eBay item by its RESTful item ID, including pricing, shipping, seller information, and return terms.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `itemId` | <code>string</code> | Yes | The unique RESTful item ID (format: `v1\|#\|#`). For single-SKU listings use `v1\|2**********2\|0`; for multi-SKU variations use `v1\|1**********2\|4**********2` |
| `headers` | <code>GetItemHeaders</code> | No | Optional request headers including `xEBAYCMARKETPLACEID`, `acceptLanguage`, and `xEBAYCENDUSERCTX` |
| `queries.fieldgroups` | <code>string</code> | No | Controls what is returned: `PRODUCT`, `COMPACT`, `ADDITIONAL_SELLER_DETAILS`, or `CHARITY_DETAILS` |
| `queries.quantityForShippingEstimate` | <code>string</code> | No | Item quantity used when calculating shipping estimates |

**Returns:** `Item|error`

**Sample code:**

```ballerina
browse:Item item = check client->getItem(
    "v1|2**********2|0",
    {xEBAYCMARKETPLACEID: "EBAY_US"},
    {fieldgroups: "PRODUCT"}
);
```

**Sample response:**

```json
{
  "itemId": "v1|2**********2|0",
  "title": "Apple AirPods Pro (2nd Generation) with MagSafe Case",
  "condition": "New",
  "conditionId": "1000",
  "price": {
    "value": "189.99",
    "currency": "USD"
  },
  "seller": {
    "username": "apple_authorized_seller",
    "feedbackScore": 98100,
    "feedbackPercentage": "99.9"
  },
  "legacyItemId": "2**********2",
  "categoryId": "112529",
  "categoryPath": "Consumer Electronics, Portable Audio & Headphones, Headphones",
  "buyingOptions": ["FIXED_PRICE"],
  "itemWebUrl": "https://www.ebay.com/itm/2**********2",
  "image": {
    "imageUrl": "https://i.ebayimg.com/images/g/airpods/s-l400.jpg"
  },
  "shippingOptions": [
    {
      "type": "STANDARD",
      "shippingCost": { "value": "0.00", "currency": "USD" },
      "shippingCostType": "FIXED",
      "minEstimatedDeliveryDate": "2026-12-05T08:00:00.000Z",
      "maxEstimatedDeliveryDate": "2026-12-07T20:00:00.000Z"
    }
  ],
  "returnTerms": {
    "returnsAccepted": true,
    "returnPeriod": { "value": 30, "unit": "DAY" },
    "returnShippingCostPayer": "SELLER",
    "refundMethod": "MONEY_BACK"
  },
  "topRatedBuyingExperience": true,
  "eligibleForInlineCheckout": true
}
```

</div>
</details>

<details>
<summary>Get item by legacy ID</summary>

<div>

Retrieves a single eBay item using its legacy item ID (the traditional ID seen in listing URLs), converting it to the RESTful Browse API format.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>GetItemByLegacyIdHeaders</code> | No | Optional request headers including `xEBAYCMARKETPLACEID`, `acceptLanguage`, and `xEBAYCENDUSERCTX` |
| `queries.legacyItemId` | <code>string</code> | Yes | The legacy eBay item ID as seen in listing URLs |
| `queries.legacyVariationId` | <code>string</code> | No | The legacy item ID of a specific variation in a multi-SKU listing |
| `queries.legacyVariationSku` | <code>string</code> | No | The legacy SKU of a specific variation; must be used with `legacyItemId` |
| `queries.fieldgroups` | <code>string</code> | No | Additional response fields: `PRODUCT`, `ADDITIONAL_SELLER_DETAILS`, or `CHARITY_DETAILS` |
| `queries.quantityForShippingEstimate` | <code>string</code> | No | Item quantity used when calculating shipping estimates |

**Returns:** `Item|error`

**Sample code:**

```ballerina
browse:Item item = check client->getItemByLegacyId(
    {xEBAYCMARKETPLACEID: "EBAY_US"},
    {legacyItemId: "1**********9"}
);
```

**Sample response:**

```json
{
  "itemId": "v1|1**********9|0",
  "title": "Vintage Levi's 501 Jeans - Size 32x30 - Blue Wash",
  "condition": "Used",
  "conditionId": "3000",
  "legacyItemId": "1**********9",
  "price": {
    "value": "45.00",
    "currency": "USD"
  },
  "seller": {
    "username": "vintage_threads",
    "feedbackScore": 3200,
    "feedbackPercentage": "98.7"
  },
  "buyingOptions": ["FIXED_PRICE", "BEST_OFFER"],
  "itemWebUrl": "https://www.ebay.com/itm/1**********9",
  "categoryId": "11483",
  "topRatedBuyingExperience": false,
  "eligibleForInlineCheckout": true
}
```

</div>
</details>

<details>
<summary>Get multiple items</summary>

<div>

Retrieves details for up to 20 items or up to 10 item groups in a single request; `item_ids` and `item_group_ids` are mutually exclusive within a single call.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>GetItemsHeaders</code> | No | Optional request headers including `xEBAYCMARKETPLACEID`, `acceptLanguage`, and `xEBAYCENDUSERCTX` |
| `queries.itemIds` | <code>string</code> | No | Comma-separated RESTful item IDs to retrieve (max 20); mutually exclusive with `itemGroupIds` |
| `queries.itemGroupIds` | <code>string</code> | No | Comma-separated item group IDs to retrieve (max 10); mutually exclusive with `itemIds` |
| `queries.quantityForShippingEstimate` | <code>string</code> | No | Item quantity used when calculating shipping estimates |

**Returns:** `Items|error`

**Sample code:**

```ballerina
browse:Items result = check client->getItems(
    {xEBAYCMARKETPLACEID: "EBAY_US"},
    {itemIds: "v1|2**********2|0,v1|3**********5|0"}
);
```

**Sample response:**

```json
{
  "total": 2,
  "items": [
    {
      "itemId": "v1|2**********2|0",
      "title": "Apple AirPods Pro (2nd Generation)",
      "condition": "New",
      "price": { "value": "189.99", "currency": "USD" },
      "seller": { "username": "apple_authorized_seller", "feedbackScore": 98100 },
      "buyingOptions": ["FIXED_PRICE"]
    },
    {
      "itemId": "v1|3**********5|0",
      "title": "Sony WH-1000XM5 Wireless Headphones",
      "condition": "New",
      "price": { "value": "279.99", "currency": "USD" },
      "seller": { "username": "electronics_depot", "feedbackScore": 42350 },
      "buyingOptions": ["FIXED_PRICE"]
    }
  ]
}
```

</div>
</details>

#### Item Group Browsing

<details>
<summary>Get items by item group</summary>

<div>

Retrieves all item variations belonging to a specified item group, such as all available colors and sizes of a clothing item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>GetItemsByItemGroupHeaders</code> | No | Optional request headers including `xEBAYCMARKETPLACEID`, `acceptLanguage`, and `xEBAYCENDUSERCTX` |
| `queries.itemGroupId` | <code>string</code> | Yes | The unique identifier of the item group to retrieve |
| `queries.fieldgroups` | <code>string</code> | No | Additional response fields: `ADDITIONAL_SELLER_DETAILS` or `CHARITY_DETAILS` |
| `queries.quantityForShippingEstimate` | <code>string</code> | No | Item quantity used when calculating shipping estimates |

**Returns:** `ItemGroup|error`

**Sample code:**

```ballerina
browse:ItemGroup group = check client->getItemsByItemGroup(
    {xEBAYCMARKETPLACEID: "EBAY_US"},
    {itemGroupId: "3**********6"}
);
```

**Sample response:**

```json
{
  "items": [
    {
      "itemId": "v1|3**********6|4**********1",
      "title": "Nike Air Force 1 Low Men's Shoe",
      "condition": "New",
      "conditionId": "1000",
      "price": { "value": "110.00", "currency": "USD" },
      "color": "White",
      "size": "10",
      "seller": { "username": "nike_official", "feedbackScore": 125000 },
      "buyingOptions": ["FIXED_PRICE"],
      "eligibleForInlineCheckout": true
    },
    {
      "itemId": "v1|3**********6|4**********2",
      "title": "Nike Air Force 1 Low Men's Shoe",
      "condition": "New",
      "conditionId": "1000",
      "price": { "value": "110.00", "currency": "USD" },
      "color": "Black",
      "size": "10",
      "seller": { "username": "nike_official", "feedbackScore": 125000 },
      "buyingOptions": ["FIXED_PRICE"],
      "eligibleForInlineCheckout": true
    }
  ],
  "commonDescriptions": [
    {
      "description": "Classic court style with a durable leather upper.",
      "itemIds": ["v1|3**********6|4**********1", "v1|3**********6|4**********2"]
    }
  ]
}
```

</div>
</details>

#### Compatibility

<details>
<summary>Check item compatibility</summary>

<div>

Checks whether a part or accessory item is compatible with a specific vehicle or product by submitting a set of attribute name/value pairs (such as Year, Make, Model) against the item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `itemId` | <code>string</code> | Yes | The unique RESTful item ID of the part or accessory to check (format: `v1\|#\|#`) |
| `headers` | <code>CheckCompatibilityHeaders</code> | Yes | `contentType` is required and must be `application/json`; `xEBAYCMARKETPLACEID` and `acceptLanguage` are optional |
| `payload` | <code>CompatibilityPayload</code> | Yes | Array of `compatibilityProperties` with `name`/`value` pairs (e.g., `Year`, `Make`, `Model`, `Trim`, `Engine`) |

**Returns:** `CompatibilityResponse|error`

**Sample code:**

```ballerina
browse:CompatibilityResponse compatibility = check client->checkCompatibility(
    "v1|2**********2|0",
    {contentType: "application/json", xEBAYCMARKETPLACEID: "EBAY_US"},
    {
        compatibilityProperties: [
            {name: "Year", value: "2019"},
            {name: "Make", value: "BMW"},
            {name: "Model", value: "X5"},
            {name: "Trim", value: "xDrive40i"}
        ]
    }
);
```

**Sample response:**

```json
{
  "compatibilityStatus": "COMPATIBLE"
}
```

</div>
</details>