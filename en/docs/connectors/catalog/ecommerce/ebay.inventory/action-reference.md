---
connector: true
connector_name: "ebay.inventory"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The eBay Inventory connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Manage eBay inventory items, product compatibility, inventory item groups, offers, and fulfillment locations against the eBay Sell Inventory API |

---

## Client

The `Client` provides access to all eBay Sell Inventory API operations, enabling sellers to create and manage inventory items, offers, item groups, compatibility lists, and fulfillment locations on eBay marketplaces.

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
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding; `nil` values are treated as optional and absent fields as `nilable` types |

### Initializing the client

```ballerina
import ballerinax/ebay.inventory;

configurable string accessToken = ?;

final inventory:Client inventoryClient = check new ({auth: {token: accessToken}});
```

### Operations

#### Inventory Item Operations

<details>
<summary>List inventory items</summary>

<div>

Lists all inventory item records for the seller, with optional pagination.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `offset` | <code>string</code> | No | Page number to retrieve, starting at 0 for the first page |
| `limit` | <code>string</code> | No | Maximum number of records to return per page (1 to 200, default 25) |

**Returns:** `InventoryItems|error`

**Sample code:**

```ballerina
inventory:InventoryItems items = check inventoryClient->getInventoryItems('limit = "25", offset = "0");
```

**Sample response:**

```json
{
  "href": "https://api.ebay.com/sell/inventory/v1/inventory_item?limit=25&offset=0",
  "total": 2,
  "limit": 25,
  "offset": 0,
  "inventoryItems": [
    {
      "sku": "TSHIRT-M-BLUE",
      "locale": "en-US",
      "condition": "NEW",
      "product": {
        "title": "Classic Cotton T-Shirt Blue Medium",
        "description": "Soft 100% cotton t-shirt in medium size",
        "imageUrls": ["https://example.com/images/tshirt-blue.jpg"],
        "aspects": {"Brand": ["Unbranded"], "Size": ["M"], "Color": ["Blue"]}
      },
      "availability": {
        "shipToLocationAvailability": {"quantity": 50}
      }
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get an inventory item</summary>

<div>

Retrieves a single inventory item record identified by its seller-defined SKU.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sku` | <code>string</code> | Yes | Seller-defined SKU of the inventory item record to retrieve. Maximum length: 50 |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `InventoryItemWithSkuLocaleGroupid|error`

**Sample code:**

```ballerina
inventory:InventoryItemWithSkuLocaleGroupid item = check inventoryClient->getInventoryItem("TSHIRT-M-BLUE");
```

**Sample response:**

```json
{
  "sku": "TSHIRT-M-BLUE",
  "locale": "en-US",
  "condition": "NEW",
  "product": {
    "title": "Classic Cotton T-Shirt Blue Medium",
    "description": "Soft 100% cotton t-shirt in medium size",
    "imageUrls": ["https://example.com/images/tshirt-blue.jpg"],
    "aspects": {"Brand": ["Unbranded"], "Size": ["M"], "Color": ["Blue"]}
  },
  "availability": {
    "shipToLocationAvailability": {"quantity": 50}
  }
}
```

</div>
</details>

<details>
<summary>Create or replace an inventory item</summary>

<div>

Creates a new inventory item or completely replaces an existing one for the given SKU. If an inventory item already exists for the SKU it is fully replaced; if not, it is created.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sku` | <code>string</code> | Yes | Seller-defined SKU value for the inventory item being created or updated. Maximum length: 50 |
| `headers` | <code>CreateOrReplaceInventoryItemHeaders</code> | Yes | Must include `contentLanguage` (e.g. `"en-US"`) and `contentType` (`"application/json"`) |
| `payload` | <code>InventoryItem</code> | Yes | Details of the inventory item record |

**Returns:** `BaseResponse|error?`

**Sample code:**

```ballerina
inventory:BaseResponse? result = check inventoryClient->createOrReplaceInventoryItem(
    "TSHIRT-M-BLUE",
    {contentLanguage: "en-US", contentType: "application/json"},
    {
        condition: "NEW",
        product: {
            title: "Classic Cotton T-Shirt Blue Medium",
            description: "Soft 100% cotton t-shirt in medium size",
            imageUrls: ["https://example.com/images/tshirt-blue.jpg"],
            aspects: {"Brand": ["Unbranded"], "Size": ["M"]}
        },
        availability: {shipToLocationAvailability: {quantity: 50}}
    }
);
```

**Sample response:**

```json
{
  "warnings": [
    {
      "errorId": 25002,
      "domain": "API_INVENTORY",
      "category": "REQUEST",
      "message": "One or more optional product identifiers were not provided.",
      "longMessage": "Consider providing at least one GTIN (EAN, ISBN, UPC) or ePID."
    }
  ]
}
```

</div>
</details>

<details>
<summary>Delete an inventory item</summary>

<div>

Deletes the inventory item record for the specified SKU. The SKU must not be associated with any active offers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sku` | <code>string</code> | Yes | Seller-defined SKU value of the inventory item to delete. Maximum length: 50 |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check inventoryClient->deleteInventoryItem("TSHIRT-M-BLUE");
```

</div>
</details>

#### Bulk Inventory Item Operations

<details>
<summary>Bulk create or replace inventory items</summary>

<div>

Creates or replaces up to 25 inventory item records in a single call. Each entry in the request is processed independently and the response contains per-item success or error details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>BulkCreateOrReplaceInventoryItemHeaders</code> | Yes | Must include `contentLanguage` (e.g. `"en-US"`) and `contentType` (`"application/json"`) |
| `payload` | <code>BulkInventoryItem</code> | Yes | Details of up to 25 inventory items with SKU and locale |

**Returns:** `BulkInventoryItemResponse|error`

**Sample code:**

```ballerina
inventory:BulkInventoryItemResponse response = check inventoryClient->bulkCreateOrReplaceInventoryItem(
    {contentLanguage: "en-US", contentType: "application/json"},
    {
        requests: [
            {
                sku: "TSHIRT-M-BLUE",
                locale: "en-US",
                inventoryItem: {
                    condition: "NEW",
                    product: {
                        title: "Classic Cotton T-Shirt Blue Medium",
                        description: "Soft cotton t-shirt",
                        imageUrls: ["https://example.com/tshirt-blue.jpg"],
                        aspects: {"Brand": ["Unbranded"]}
                    },
                    availability: {shipToLocationAvailability: {quantity: 10}}
                }
            }
        ]
    }
);
```

**Sample response:**

```json
{
  "responses": [
    {
      "sku": "TSHIRT-M-BLUE",
      "locale": "en-US",
      "statusCode": 204,
      "errors": [],
      "warnings": []
    }
  ]
}
```

</div>
</details>

<details>
<summary>Bulk get inventory items</summary>

<div>

Retrieves up to 25 inventory item records in a single call, identified by their SKUs and optional locale values.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>BulkGetInventoryItemHeaders</code> | Yes | Headers to be sent with the request |
| `payload` | <code>BulkGetInventoryItem</code> | Yes | Contains up to 25 SKU values to retrieve |

**Returns:** `BulkGetInventoryItemResponse|error`

**Sample code:**

```ballerina
inventory:BulkGetInventoryItemResponse response = check inventoryClient->bulkGetInventoryItem(
    {},
    {requests: [{sku: "TSHIRT-M-BLUE"}, {sku: "TSHIRT-L-RED"}]}
);
```

**Sample response:**

```json
{
  "responses": [
    {
      "sku": "TSHIRT-M-BLUE",
      "locale": "en-US",
      "statusCode": 200,
      "inventoryItem": {
        "condition": "NEW",
        "product": {
          "title": "Classic Cotton T-Shirt Blue Medium",
          "description": "Soft cotton t-shirt",
          "imageUrls": ["https://example.com/tshirt-blue.jpg"]
        },
        "availability": {
          "shipToLocationAvailability": {"quantity": 10}
        }
      }
    },
    {
      "sku": "TSHIRT-L-RED",
      "statusCode": 404,
      "errors": [
        {"errorId": 25001, "message": "The inventory item was not found."}
      ]
    }
  ]
}
```

</div>
</details>

<details>
<summary>Bulk update price and quantity</summary>

<div>

Updates the price and/or available quantity for up to 25 offers simultaneously. Each entry in the request is applied independently and the response includes per-offer and per-SKU results.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>BulkUpdatePriceQuantityHeaders</code> | Yes | Headers to be sent with the request |
| `payload` | <code>BulkPriceQuantity</code> | Yes | Price and allocation details for the given SKUs and marketplace |

**Returns:** `BulkPriceQuantityResponse|error`

**Sample code:**

```ballerina
inventory:BulkPriceQuantityResponse response = check inventoryClient->bulkUpdatePriceQuantity(
    {},
    {
        requests: [
            {
                sku: "TSHIRT-M-BLUE",
                shipToLocationAvailability: {quantity: 25},
                offers: [
                    {offerId: "1234567890", availableQuantity: 25, price: {currency: "USD", value: "19.99"}}
                ]
            }
        ]
    }
);
```

**Sample response:**

```json
{
  "responses": [
    {
      "sku": "TSHIRT-M-BLUE",
      "statusCode": 200,
      "offers": [
        {
          "offerId": "1234567890",
          "statusCode": 200,
          "warnings": []
        }
      ]
    }
  ]
}
```

</div>
</details>

#### Product Compatibility Operations

<details>
<summary>Get product compatibility</summary>

<div>

Retrieves the product compatibility list (vehicle or device fitment data) associated with the inventory item identified by the given SKU.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sku` | <code>string</code> | Yes | SKU of the inventory item whose product compatibility list is retrieved |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `Compatibility|error`

**Sample code:**

```ballerina
inventory:Compatibility compatibility = check inventoryClient->getProductCompatibility("BRAKE-PAD-001");
```

**Sample response:**

```json
{
  "compatibleProducts": [
    {
      "productFamilyProperties": {
        "make": "Toyota",
        "model": "Camry",
        "year": "2020",
        "trim": "SE",
        "engine": "2.5L L4"
      },
      "note": "Fits front axle only"
    },
    {
      "productFamilyProperties": {
        "make": "Honda",
        "model": "Accord",
        "year": "2019",
        "trim": "EX",
        "engine": "1.5L L4 Turbo"
      }
    }
  ]
}
```

</div>
</details>

<details>
<summary>Create or replace product compatibility</summary>

<div>

Creates or replaces the product compatibility list for the inventory item identified by the given SKU. The entire list is replaced on each call.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sku` | <code>string</code> | Yes | SKU of the inventory item to associate with the compatibility list |
| `headers` | <code>CreateOrReplaceProductCompatibilityHeaders</code> | Yes | Must include `contentLanguage` and `contentType` |
| `payload` | <code>Compatibility</code> | Yes | The compatibility list details |

**Returns:** `BaseResponse|error?`

**Sample code:**

```ballerina
inventory:BaseResponse? result = check inventoryClient->createOrReplaceProductCompatibility(
    "BRAKE-PAD-001",
    {contentLanguage: "en-US", contentType: "application/json"},
    {
        compatibleProducts: [
            {
                productFamilyProperties: {make: "Toyota", model: "Camry", year: "2020", trim: "SE", engine: "2.5L L4"},
                note: "Fits front axle only"
            }
        ]
    }
);
```

**Sample response:**

```json
{
  "warnings": []
}
```

</div>
</details>

<details>
<summary>Delete product compatibility</summary>

<div>

Deletes the entire product compatibility list associated with the inventory item identified by the given SKU.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sku` | <code>string</code> | Yes | SKU of the inventory item whose product compatibility list is deleted |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check inventoryClient->deleteProductCompatibility("BRAKE-PAD-001");
```

</div>
</details>

#### Inventory Item Group Operations

<details>
<summary>Get an inventory item group</summary>

<div>

Retrieves a single inventory item group record, which is used to manage multi-variation listings (such as a t-shirt available in multiple sizes and colors).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `inventoryItemGroupKey` | <code>string</code> | Yes | Unique seller-defined identifier of the inventory item group to retrieve |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `InventoryItemGroup|error`

**Sample code:**

```ballerina
inventory:InventoryItemGroup group = check inventoryClient->getInventoryItemGroup("TSHIRT-GROUP-001");
```

**Sample response:**

```json
{
  "inventoryItemGroupKey": "TSHIRT-GROUP-001",
  "title": "Classic Cotton T-Shirt",
  "description": "Available in multiple sizes and colors.",
  "imageUrls": ["https://example.com/images/tshirt-group.jpg"],
  "aspects": {"Brand": ["Unbranded"]},
  "variantSKUs": ["TSHIRT-M-BLUE", "TSHIRT-L-BLUE", "TSHIRT-M-RED"],
  "variesBy": {
    "aspectsImageVariesBy": ["Color"],
    "specifications": [
      {"name": "Size", "values": ["M", "L"]},
      {"name": "Color", "values": ["Blue", "Red"]}
    ]
  }
}
```

</div>
</details>

<details>
<summary>Create or replace an inventory item group</summary>

<div>

Creates a new inventory item group or completely replaces an existing one for the given key. Inventory item groups link individual variation SKUs into multi-variation listings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `inventoryItemGroupKey` | <code>string</code> | Yes | Seller-defined unique identifier of the inventory item group. Cannot be changed once set. Maximum length: 50 |
| `headers` | <code>CreateOrReplaceInventoryItemGroupHeaders</code> | Yes | Must include `contentLanguage` and `contentType` |
| `payload` | <code>InventoryItemGroup</code> | Yes | Details of the inventory item group |

**Returns:** `BaseResponse|error?`

**Sample code:**

```ballerina
inventory:BaseResponse? result = check inventoryClient->createOrReplaceInventoryItemGroup(
    "TSHIRT-GROUP-001",
    {contentLanguage: "en-US", contentType: "application/json"},
    {
        title: "Classic Cotton T-Shirt",
        description: "Available in multiple sizes and colors.",
        imageUrls: ["https://example.com/images/tshirt-group.jpg"],
        aspects: {"Brand": ["Unbranded"]},
        variantSKUs: ["TSHIRT-M-BLUE", "TSHIRT-L-BLUE"],
        variesBy: {
            specifications: [
                {name: "Size", values: ["M", "L"]},
                {name: "Color", values: ["Blue"]}
            ]
        }
    }
);
```

**Sample response:**

```json
{
  "warnings": []
}
```

</div>
</details>

<details>
<summary>Delete an inventory item group</summary>

<div>

Deletes the inventory item group record identified by the given key. Individual inventory item records linked to the group are not deleted.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `inventoryItemGroupKey` | <code>string</code> | Yes | Unique seller-defined identifier of the inventory item group to delete |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check inventoryClient->deleteInventoryItemGroup("TSHIRT-GROUP-001");
```

</div>
</details>

#### Offer Operations

<details>
<summary>List offers</summary>

<div>

Retrieves a paginated list of offers for a specific SKU or for all SKUs, optionally filtered by marketplace and listing format.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `sku` | <code>string</code> | Yes | Seller-defined SKU whose offers are returned. Maximum length: 50 |
| `marketplaceId` | <code>string</code> | No | eBay marketplace ID to restrict the returned offers |
| `offset` | <code>string</code> | No | Page number to retrieve, starting at 0 |
| `format` | <code>string</code> | No | Listing format of the offers to retrieve, such as `FIXED_PRICE` |
| `limit` | <code>string</code> | No | Maximum number of records to return per page (up to 100) |

**Returns:** `Offers|error`

**Sample code:**

```ballerina
inventory:Offers offers = check inventoryClient->getOffers(sku = "TSHIRT-M-BLUE");
```

**Sample response:**

```json
{
  "href": "https://api.ebay.com/sell/inventory/v1/offer?sku=TSHIRT-M-BLUE&limit=100&offset=0",
  "total": 1,
  "limit": 100,
  "offset": 0,
  "offers": [
    {
      "offerId": "1234567890",
      "sku": "TSHIRT-M-BLUE",
      "marketplaceId": "EBAY_US",
      "format": "FIXED_PRICE",
      "categoryId": "15687",
      "availableQuantity": 50,
      "pricingSummary": {
        "price": {"currency": "USD", "value": "19.99"}
      },
      "status": "PUBLISHED",
      "listingPolicies": {
        "fulfillmentPolicyId": "1111",
        "paymentPolicyId": "2222",
        "returnPolicyId": "3333"
      },
      "listingDetails": {
        "listingId": "987654321",
        "listingStatus": "ACTIVE",
        "soldQuantity": 5
      }
    }
  ]
}
```

</div>
</details>

<details>
<summary>Create an offer</summary>

<div>

Creates a new offer for an existing inventory item. An offer defines the listing details (price, category, policies) for a specific SKU on a specific marketplace. The offer is created in draft state and must be published to become a live listing.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateOfferHeaders</code> | Yes | Must include `contentLanguage` (e.g. `"en-US"`) and `contentType` (`"application/json"`) |
| `payload` | <code>EbayOfferDetailsWithKeys</code> | Yes | Details of the offer including SKU, marketplace, pricing and business policies |

**Returns:** `OfferResponse|error`

**Sample code:**

```ballerina
inventory:OfferResponse offerResponse = check inventoryClient->createOffer(
    {contentLanguage: "en-US", contentType: "application/json"},
    {
        sku: "TSHIRT-M-BLUE",
        marketplaceId: "EBAY_US",
        format: "FIXED_PRICE",
        categoryId: "15687",
        merchantLocationKey: "WAREHOUSE-EAST",
        availableQuantity: 50,
        pricingSummary: {price: {currency: "USD", value: "19.99"}},
        listingPolicies: {
            fulfillmentPolicyId: "1111",
            paymentPolicyId: "2222",
            returnPolicyId: "3333"
        }
    }
);
```

**Sample response:**

```json
{
  "offerId": "1234567890",
  "warnings": []
}
```

</div>
</details>

<details>
<summary>Get an offer</summary>

<div>

Retrieves the full details of a single offer identified by its offer ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `offerId` | <code>string</code> | Yes | Unique identifier of the offer to retrieve |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `EbayOfferDetailsWithAll|error`

**Sample code:**

```ballerina
inventory:EbayOfferDetailsWithAll offer = check inventoryClient->getOffer("1234567890");
```

**Sample response:**

```json
{
  "offerId": "1234567890",
  "sku": "TSHIRT-M-BLUE",
  "marketplaceId": "EBAY_US",
  "format": "FIXED_PRICE",
  "categoryId": "15687",
  "availableQuantity": 50,
  "merchantLocationKey": "WAREHOUSE-EAST",
  "pricingSummary": {
    "price": {"currency": "USD", "value": "19.99"}
  },
  "status": "UNPUBLISHED",
  "listingPolicies": {
    "fulfillmentPolicyId": "1111",
    "paymentPolicyId": "2222",
    "returnPolicyId": "3333"
  }
}
```

</div>
</details>

<details>
<summary>Update an offer</summary>

<div>

Updates an existing offer. All fields currently set on the offer must be passed even if unchanged; updating a published offer also updates the live listing.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `offerId` | <code>string</code> | Yes | Unique identifier of the offer being updated |
| `headers` | <code>UpdateOfferHeaders</code> | Yes | Must include `contentLanguage` and `contentType` |
| `payload` | <code>EbayOfferDetailsWithId</code> | Yes | Updated offer details; all currently-set fields must be included |

**Returns:** `OfferResponse|error?`

**Sample code:**

```ballerina
inventory:OfferResponse? updateResult = check inventoryClient->updateOffer(
    "1234567890",
    {contentLanguage: "en-US", contentType: "application/json"},
    {
        availableQuantity: 75,
        includeCatalogProductDetails: true,
        pricingSummary: {price: {currency: "USD", value: "17.99"}},
        listingPolicies: {
            fulfillmentPolicyId: "1111",
            paymentPolicyId: "2222",
            returnPolicyId: "3333"
        },
        categoryId: "15687",
        merchantLocationKey: "WAREHOUSE-EAST"
    }
);
```

**Sample response:**

```json
{
  "offerId": "1234567890",
  "warnings": []
}
```

</div>
</details>

<details>
<summary>Delete an offer</summary>

<div>

Deletes a single offer identified by its offer ID. Only unpublished offers can be deleted; published offers must first be withdrawn.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `offerId` | <code>string</code> | Yes | Unique identifier of the offer to delete |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check inventoryClient->deleteOffer("1234567890");
```

</div>
</details>

<details>
<summary>Get listing fees for offers</summary>

<div>

Returns the estimated listing fees for up to 250 unpublished offers. Fees are computed per marketplace and may be returned even when their value is 0.00.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>GetListingFeesHeaders</code> | Yes | Must include `contentType` (`"application/json"`) |
| `payload` | <code>OfferKeysWithId</code> | Yes | List of up to 250 unpublished offer IDs to retrieve expected fees for |

**Returns:** `FeesSummaryResponse|error`

**Sample code:**

```ballerina
inventory:FeesSummaryResponse feeSummary = check inventoryClient->getListingFees(
    {contentType: "application/json"},
    {offers: [{offerId: "1234567890"}]}
);
```

**Sample response:**

```json
{
  "feeSummaries": [
    {
      "marketplaceId": "EBAY_US",
      "fees": [
        {
          "feeType": "INSERTION_FEE",
          "amount": {"currency": "USD", "value": "0.00"}
        },
        {
          "feeType": "FINAL_VALUE_FEE",
          "amount": {"currency": "USD", "value": "2.70"}
        }
      ],
      "warnings": []
    }
  ]
}
```

</div>
</details>

<details>
<summary>Publish an offer</summary>

<div>

Publishes a single offer, creating or updating a live eBay listing for the associated inventory item. The offer must have all required fields set (price, category, business policies) before it can be published.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `offerId` | <code>string</code> | Yes | Unique identifier of the offer to publish |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `PublishResponse|error`

**Sample code:**

```ballerina
inventory:PublishResponse published = check inventoryClient->publishOffer("1234567890");
```

**Sample response:**

```json
{
  "listingId": "987654321",
  "warnings": []
}
```

</div>
</details>

<details>
<summary>Publish offers by inventory item group</summary>

<div>

Publishes all offers associated with a specified inventory item group on a given eBay marketplace, creating a multi-variation listing.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>PublishOfferByInventoryItemGroupHeaders</code> | Yes | Must include `contentLanguage` and `contentType` |
| `payload` | <code>PublishByInventoryItemGroupRequest</code> | Yes | The inventory item group key and the eBay marketplace where the listing will be published |

**Returns:** `PublishResponse|error`

**Sample code:**

```ballerina
inventory:PublishResponse published = check inventoryClient->publishOfferByInventoryItemGroup(
    {contentLanguage: "en-US", contentType: "application/json"},
    {inventoryItemGroupKey: "TSHIRT-GROUP-001", marketplaceId: "EBAY_US"}
);
```

**Sample response:**

```json
{
  "listingId": "987654322",
  "warnings": []
}
```

</div>
</details>

<details>
<summary>Withdraw an offer</summary>

<div>

Withdraws a single published offer, ending the associated live eBay listing. The offer returns to unpublished (draft) state and can be re-published later.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `offerId` | <code>string</code> | Yes | Unique identifier of the published offer to withdraw |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `WithdrawResponse|error`

**Sample code:**

```ballerina
inventory:WithdrawResponse withdrawal = check inventoryClient->withdrawOffer("1234567890");
```

**Sample response:**

```json
{
  "listingId": "987654321",
  "warnings": []
}
```

</div>
</details>

<details>
<summary>Withdraw offers by inventory item group</summary>

<div>

Withdraws all published offers associated with an inventory item group, ending the multi-variation eBay listing.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>WithdrawOfferByInventoryItemGroupHeaders</code> | Yes | Must include `contentLanguage` and `contentType` |
| `payload` | <code>WithdrawByInventoryItemGroupRequest</code> | Yes | The inventory item group key and marketplace ID of the listing to withdraw |

**Returns:** `error?`

**Sample code:**

```ballerina
check inventoryClient->withdrawOfferByInventoryItemGroup(
    {contentLanguage: "en-US", contentType: "application/json"},
    {inventoryItemGroupKey: "TSHIRT-GROUP-001", marketplaceId: "EBAY_US"}
);
```

</div>
</details>

#### Bulk Offer Operations

<details>
<summary>Bulk create offers</summary>

<div>

Creates up to 25 offers in a single call. Each offer entry in the request is processed independently and the response contains per-offer success or error details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>BulkCreateOfferHeaders</code> | Yes | Must include `contentLanguage` and `contentType` |
| `payload` | <code>BulkEbayOfferDetailsWithKeys</code> | Yes | Details of up to 25 offers to create |

**Returns:** `BulkOfferResponse|error`

**Sample code:**

```ballerina
inventory:BulkOfferResponse response = check inventoryClient->bulkCreateOffer(
    {contentLanguage: "en-US", contentType: "application/json"},
    {
        requests: [
            {
                sku: "TSHIRT-M-BLUE",
                marketplaceId: "EBAY_US",
                format: "FIXED_PRICE",
                categoryId: "15687",
                availableQuantity: 50,
                merchantLocationKey: "WAREHOUSE-EAST",
                pricingSummary: {price: {currency: "USD", value: "19.99"}},
                listingPolicies: {
                    fulfillmentPolicyId: "1111",
                    paymentPolicyId: "2222",
                    returnPolicyId: "3333"
                }
            }
        ]
    }
);
```

**Sample response:**

```json
{
  "responses": [
    {
      "sku": "TSHIRT-M-BLUE",
      "offerId": "1234567890",
      "marketplaceId": "EBAY_US",
      "statusCode": 200,
      "errors": [],
      "warnings": []
    }
  ]
}
```

</div>
</details>

<details>
<summary>Bulk publish offers</summary>

<div>

Publishes up to 25 offers in a single call. Each offer entry is processed independently and the response includes per-offer listing IDs or errors.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>BulkPublishOfferHeaders</code> | Yes | Headers to be sent with the request |
| `payload` | <code>BulkOffer</code> | Yes | Up to 25 offer IDs to publish |

**Returns:** `BulkPublishResponse|error`

**Sample code:**

```ballerina
inventory:BulkPublishResponse response = check inventoryClient->bulkPublishOffer(
    {},
    {requests: [{offerId: "1234567890"}, {offerId: "1234567891"}]}
);
```

**Sample response:**

```json
{
  "responses": [
    {
      "offerId": "1234567890",
      "statusCode": 200,
      "listingId": "987654321",
      "errors": [],
      "warnings": []
    },
    {
      "offerId": "1234567891",
      "statusCode": 200,
      "listingId": "987654322",
      "errors": [],
      "warnings": []
    }
  ]
}
```

</div>
</details>

#### Inventory Location Operations

<details>
<summary>List inventory locations</summary>

<div>

Retrieves a paginated list of all inventory locations defined for the seller's account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |
| `offset` | <code>string</code> | No | Number of locations to skip before returning the first location. Default: 0 |
| `limit` | <code>string</code> | No | Maximum number of records to return per page. Up to 100 records if not set |

**Returns:** `LocationResponse|error`

**Sample code:**

```ballerina
inventory:LocationResponse locations = check inventoryClient->getInventoryLocations('limit = "50");
```

**Sample response:**

```json
{
  "href": "https://api.ebay.com/sell/inventory/v1/location?limit=50&offset=0",
  "total": 2,
  "limit": 50,
  "offset": 0,
  "locations": [
    {
      "merchantLocationKey": "WAREHOUSE-EAST",
      "name": "East Coast Warehouse",
      "merchantLocationStatus": "ENABLED",
      "location": {
        "address": {
          "addressLine1": "123 Warehouse Ave",
          "city": "Atlanta",
          "stateOrProvince": "GA",
          "postalCode": "30301",
          "country": "US"
        }
      },
      "locationTypes": ["WAREHOUSE"]
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get an inventory location</summary>

<div>

Retrieves a single inventory location record identified by the merchant-defined location key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `merchantLocationKey` | <code>string</code> | Yes | Unique merchant-defined key (ID) of the inventory location to retrieve. Maximum length: 36 |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `InventoryLocationResponse|error`

**Sample code:**

```ballerina
inventory:InventoryLocationResponse location = check inventoryClient->getInventoryLocation("WAREHOUSE-EAST");
```

**Sample response:**

```json
{
  "merchantLocationKey": "WAREHOUSE-EAST",
  "name": "East Coast Warehouse",
  "merchantLocationStatus": "ENABLED",
  "location": {
    "address": {
      "addressLine1": "123 Warehouse Ave",
      "city": "Atlanta",
      "stateOrProvince": "GA",
      "postalCode": "30301",
      "country": "US"
    }
  },
  "locationTypes": ["WAREHOUSE"],
  "operatingHours": []
}
```

</div>
</details>

<details>
<summary>Create an inventory location</summary>

<div>

Creates a new inventory location for the seller's account using the specified merchant-defined key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `merchantLocationKey` | <code>string</code> | Yes | Unique merchant-defined key (ID) for the new inventory location. Maximum length: 36 |
| `headers` | <code>CreateInventoryLocationHeaders</code> | Yes | Must include `contentLanguage` and `contentType` |
| `payload` | <code>InventoryLocationFull</code> | Yes | Inventory location details including address and location type |

**Returns:** `error?`

**Sample code:**

```ballerina
check inventoryClient->createInventoryLocation(
    "WAREHOUSE-EAST",
    {contentLanguage: "en-US", contentType: "application/json"},
    {
        name: "East Coast Warehouse",
        location: {
            address: {
                addressLine1: "123 Warehouse Ave",
                city: "Atlanta",
                stateOrProvince: "GA",
                postalCode: "30301",
                country: "US"
            }
        },
        locationTypes: ["WAREHOUSE"]
    }
);
```

</div>
</details>

<details>
<summary>Delete an inventory location</summary>

<div>

Deletes an inventory location record. The location must have no active SKU mappings before it can be deleted.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `merchantLocationKey` | <code>string</code> | Yes | Unique merchant-defined key (ID) of the inventory location to delete. Maximum length: 36 |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check inventoryClient->deleteInventoryLocation("WAREHOUSE-EAST");
```

</div>
</details>

<details>
<summary>Disable an inventory location</summary>

<div>

Disables an enabled inventory location so that it can no longer be used to fulfil orders. Existing offers referencing this location are unaffected until the location is re-enabled or replaced.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `merchantLocationKey` | <code>string</code> | Yes | Unique merchant-defined key (ID) of the inventory location to disable. Maximum length: 36 |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `record {}|error`

**Sample code:**

```ballerina
record {} result = check inventoryClient->disableInventoryLocation("WAREHOUSE-EAST");
```

**Sample response:**

```json
{}
```

</div>
</details>

<details>
<summary>Enable an inventory location</summary>

<div>

Re-enables a previously disabled inventory location, making it available again for order fulfillment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `merchantLocationKey` | <code>string</code> | Yes | Unique merchant-defined key (ID) of the disabled inventory location to enable. Maximum length: 36 |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `record {}|error`

**Sample code:**

```ballerina
record {} result = check inventoryClient->enableInventoryLocation("WAREHOUSE-EAST");
```

**Sample response:**

```json
{}
```

</div>
</details>

<details>
<summary>Update inventory location details</summary>

<div>

Updates mutable details of an existing inventory location such as name, address, operating hours, and special hours. The merchant location key cannot be changed.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `merchantLocationKey` | <code>string</code> | Yes | Unique merchant-defined key (ID) of the inventory location to update. Maximum length: 36 |
| `headers` | <code>UpdateInventoryLocationHeaders</code> | Yes | Must include `contentLanguage` and `contentType` |
| `payload` | <code>InventoryLocation</code> | Yes | The inventory location details to update |

**Returns:** `error?`

**Sample code:**

```ballerina
check inventoryClient->updateInventoryLocation(
    "WAREHOUSE-EAST",
    {contentLanguage: "en-US", contentType: "application/json"},
    {
        name: "East Coast Distribution Center",
        location: {
            address: {
                addressLine1: "456 Distribution Blvd",
                city: "Atlanta",
                stateOrProvince: "GA",
                postalCode: "30302",
                country: "US"
            }
        }
    }
);
```

</div>
</details>

#### SKU Location Mapping Operations

<details>
<summary>Get a SKU location mapping</summary>

<div>

Retrieves the fulfillment center inventory locations mapped to a specific SKU within a given listing.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `listingId` | <code>string</code> | Yes | Unique identifier of the listing that contains the SKU whose mapped locations are retrieved |
| `sku` | <code>string</code> | Yes | Seller-defined SKU of the item or variation whose location mappings are retrieved |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `LocationMapping|error`

**Sample code:**

```ballerina
inventory:LocationMapping mapping = check inventoryClient->getSkuLocationMapping("987654321", "TSHIRT-M-BLUE");
```

**Sample response:**

```json
{
  "locations": [
    {"merchantLocationKey": "WAREHOUSE-EAST"},
    {"merchantLocationKey": "WAREHOUSE-WEST"}
  ]
}
```

</div>
</details>

<details>
<summary>Create or replace a SKU location mapping</summary>

<div>

Creates or replaces the mapping of fulfillment center inventory locations to a specific SKU within a listing. The entire mapping is replaced on each call.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `listingId` | <code>string</code> | Yes | Unique identifier of the listing in which fulfillment center locations are mapped to a SKU |
| `sku` | <code>string</code> | Yes | Seller-defined SKU of the item or variation to map fulfillment center locations to |
| `headers` | <code>CreateOrReplaceSkuLocationMappingHeaders</code> | Yes | Must include `contentType` (`"application/json"`) |
| `payload` | <code>LocationMapping</code> | Yes | Fulfillment locations to map to the listing and SKU combination |

**Returns:** `error?`

**Sample code:**

```ballerina
check inventoryClient->createOrReplaceSkuLocationMapping(
    "987654321",
    "TSHIRT-M-BLUE",
    {contentType: "application/json"},
    {locations: [{merchantLocationKey: "WAREHOUSE-EAST"}, {merchantLocationKey: "WAREHOUSE-WEST"}]}
);
```

</div>
</details>

<details>
<summary>Delete a SKU location mapping</summary>

<div>

Removes all fulfillment center inventory location mappings for a specific SKU within a given listing.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `listingId` | <code>string</code> | Yes | Unique identifier of the listing that contains the SKU whose mapped locations are removed |
| `sku` | <code>string</code> | Yes | Seller-defined SKU of the item or variation whose location mappings are removed |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check inventoryClient->deleteSkuLocationMapping("987654321", "TSHIRT-M-BLUE");
```

</div>
</details>

#### Bulk Listing Migration

<details>
<summary>Bulk migrate listings</summary>

<div>

Migrates up to 25 active eBay listings created with the Trading API into the Inventory API model. After migration the listings are managed exclusively through the Inventory API.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>BulkMigrateListingHeaders</code> | Yes | Must include `contentLanguage` and `contentType` |
| `payload` | <code>BulkMigrateListing</code> | Yes | Details of up to 25 active listing IDs to migrate |

**Returns:** `BulkMigrateListingResponse|error`

**Sample code:**

```ballerina
inventory:BulkMigrateListingResponse response = check inventoryClient->bulkMigrateListing(
    {contentLanguage: "en-US", contentType: "application/json"},
    {requests: [{listingId: "111222333444"}, {listingId: "111222333445"}]}
);
```

**Sample response:**

```json
{
  "responses": [
    {
      "listingId": "111222333444",
      "statusCode": 200,
      "inventoryItems": [
        {
          "sku": "MIGRATED-SKU-001",
          "inventoryItemGroupKey": null
        }
      ],
      "offers": [
        {
          "offerId": "5556667778",
          "marketplaceId": "EBAY_US"
        }
      ],
      "errors": [],
      "warnings": []
    },
    {
      "listingId": "111222333445",
      "statusCode": 200,
      "inventoryItems": [
        {
          "sku": "MIGRATED-SKU-002",
          "inventoryItemGroupKey": null
        }
      ],
      "offers": [
        {
          "offerId": "5556667779",
          "marketplaceId": "EBAY_US"
        }
      ],
      "errors": [],
      "warnings": []
    }
  ]
}
```

</div>
</details>