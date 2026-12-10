---
connector: true
connector_name: "ebay.metadata"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The eBay Metadata connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Retrieve marketplace-specific configuration data including category listing policies, shipping options, parts compatibility information, sales tax jurisdictions, and hazardous material compliance labels. |

---

## Client

The `Client` provides access to all eBay Metadata API operations across marketplace policies, shipping configuration, parts compatibility lookups, and compliance label retrieval.

### Configuration

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>OAuth2ClientCredentialsGrantConfig&#124;http:BearerTokenConfig&#124;OAuth2RefreshTokenGrantConfig</code> | Required | Configurations related to client authentication |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | The maximum time to wait (in seconds) for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting `forwarded`/`x-forwarded` header |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Configurations associated with Redirection |
| `poolConfig` | <code>http:PoolConfiguration</code> | Optional | Configurations associated with request pooling |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching related configurations |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Specifies the way of handling compression (accept-encoding) header |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | Optional | Configurations associated with the behaviour of the Circuit Breaker |
| `retryConfig` | <code>http:RetryConfig</code> | Optional | Configurations associated with retrying |
| `cookieConfig` | <code>http:CookieConfig</code> | Optional | Configurations associated with cookies |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | <code>&#123;&#125;</code> | Configurations associated with inbound response size limits |
| `secureSocket` | <code>http:ClientSecureSocket</code> | Optional | SSL/TLS-related options |
| `proxy` | <code>http:ProxyConfig</code> | Optional | Proxy server related options |
| `socketConfig` | <code>http:ClientSocketConfig</code> | <code>&#123;&#125;</code> | Provides settings related to client socket configuration |
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding; `nil` values are treated as optional and absent fields are handled as `nilable` types |

### Initializing the client

```ballerina
import ballerinax/ebay.metadata;

metadata:ConnectionConfig config = {
    auth: {
        clientId: "<client-id>",
        clientSecret: "<client-secret>",
        scopes: ["https://api.ebay.com/oauth/api_scope"]
    }
};
metadata:Client client = check new (config);
```

### Operations

#### Category Policies

<details>
<summary>Get automotive parts compatibility policies</summary>

<div>

Retrieves automotive parts compatibility policies for the specified eBay marketplace, including which categories support compatibility by specification or by vehicle assembly, the compatible vehicle types, and the maximum number of compatible vehicles allowed per listing. Only a subset of marketplaces support this feature (e.g., `EBAY_MOTORS_US`, `EBAY_AU`, `EBAY_DE`, `EBAY_GB`).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `marketplaceId` | <code>string</code> | Yes | The eBay marketplace ID for which to retrieve automotive parts compatibility policies. |
| `filter` | <code>string</code> | No | Limits the response to specific leaf category IDs. Example: `categoryIds:{183521&#124;183523}`. Maximum 50 IDs. |
| `Accept-Encoding` | <code>string</code> | No | Set to `gzip` to request a compressed response. |

**Returns:** `AutomotivePartsCompatibilityPolicyResponse|error?`

**Sample code:**

```ballerina
metadata:AutomotivePartsCompatibilityPolicyResponse? result = check client->getAutomotivePartsCompatibilityPolicies(
    "EBAY_MOTORS_US",
    {},
    {filter: "categoryIds:{6030}"}
);
```

**Sample response:**

```json
{
  "automotivePartsCompatibilityPolicies": [
    {
      "categoryId": "6030",
      "categoryTreeId": "100",
      "compatibilityBasedOn": "ASSEMBLY",
      "compatibleVehicleTypes": ["US_CARS_AND_TRUCKS", "US_MOTORCYCLES"],
      "maxNumberOfCompatibleVehicles": 3000
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get category policies</summary>

<div>

Retrieves category-level listing policies for the specified eBay marketplace, including whether categories support auto pay, reserve prices, item variations, specific product identifiers (UPC, EAN, ISBN), B2B VAT, intangible goods, and other category-specific features.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `marketplaceId` | <code>string</code> | Yes | The eBay marketplace ID for which to retrieve category policies. |
| `filter` | <code>string</code> | No | Limits the response to specific leaf category IDs. Example: `categoryIds:{3767&#124;171784}`. Maximum 50 IDs. |
| `Accept-Language` | <code>string</code> | No | Required to retrieve metadata for French Canada (`fr-CA`), French Belgium (`fr-BE`), or Dutch Belgium (`nl-BE`) locales. |

**Returns:** `CategoryPolicyResponse|error?`

**Sample code:**

```ballerina
metadata:CategoryPolicyResponse? result = check client->getCategoryPolicies(
    "EBAY_US",
    {},
    {filter: "categoryIds:{3767}"}
);
```

**Sample response:**

```json
{
  "categoryPolicies": [
    {
      "categoryId": "3767",
      "categoryTreeId": "0",
      "valueCategory": false,
      "autoPayEnabled": true,
      "reservePriceAllowed": true,
      "upcSupport": "ENABLED",
      "eanSupport": "DISABLED",
      "isbnSupport": "DISABLED"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get classified ad policies</summary>

<div>

Retrieves classified ad listing policies for the specified eBay marketplace, including whether categories support classified ad formats, Best Offer auto-accept and auto-decline features, counter offers, seller contact details, and payment method display for classified listings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `marketplaceId` | <code>string</code> | Yes | The eBay marketplace ID for which to retrieve classified ad policies. |
| `filter` | <code>string</code> | No | Limits the response to specific leaf category IDs. Example: `categoryIds:{3767&#124;171784}`. Maximum 50 IDs. |
| `Accept-Language` | <code>string</code> | No | Required to retrieve metadata for French Canada (`fr-CA`), French Belgium (`fr-BE`), or Dutch Belgium (`nl-BE`) locales. |

**Returns:** `ClassifiedAdPolicyResponse|error?`

**Sample code:**

```ballerina
metadata:ClassifiedAdPolicyResponse? result = check client->getClassifiedAdPolicies(
    "EBAY_US",
    {},
    {filter: "categoryIds:{3767}"}
);
```

**Sample response:**

```json
{
  "classifiedAdPolicies": [
    {
      "categoryId": "3767",
      "categoryTreeId": "0",
      "adFormatEnabled": "ENABLED",
      "classifiedAdBestOfferEnabled": "ENABLED",
      "classifiedAdAutoAcceptEnabled": true,
      "classifiedAdAutoDeclineEnabled": true,
      "classifiedAdCounterOfferEnabled": true,
      "classifiedAdContactByPhoneEnabled": true,
      "classifiedAdContactByEmailEnabled": true,
      "sellerContactDetailsEnabled": true
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get extended producer responsibility policies</summary>

<div>

Retrieves Extended Producer Responsibility (EPR) policies for the specified eBay marketplace, detailing which categories support eco-participation fees, take-back policies, and repair scores, and whether these attributes can be enabled at the variation level.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `marketplaceId` | <code>string</code> | Yes | The eBay marketplace ID for which to retrieve EPR policies. |
| `filter` | <code>string</code> | No | Limits the response to specific category IDs. Up to 50 IDs in a pipe-separated list. |
| `Accept-Encoding` | <code>string</code> | No | Set to `gzip` to request a compressed response. |
| `Accept-Language` | <code>string</code> | No | Required to retrieve metadata for French Canada (`fr-CA`), French Belgium (`fr-BE`), or Dutch Belgium (`nl-BE`) locales. |

**Returns:** `ExtendedProducerResponsibilityPolicyResponse|error?`

**Sample code:**

```ballerina
metadata:ExtendedProducerResponsibilityPolicyResponse? result = check client->getExtendedProducerResponsibilityPolicies(
    "EBAY_FR",
    {},
    {filter: "categoryIds:{100}"}
);
```

**Sample response:**

```json
{
  "extendedProducerResponsibilities": [
    {
      "categoryId": "100",
      "categoryTreeId": "71",
      "supportedAttributes": [
        {
          "name": "ECO_PARTICIPATION_FEE",
          "usage": "REQUIRED",
          "enabledForVariations": false
        },
        {
          "name": "TAKE_BACK_POLICY",
          "usage": "OPTIONAL",
          "enabledForVariations": false
        },
        {
          "name": "REPAIR_SCORE",
          "usage": "OPTIONAL",
          "enabledForVariations": false
        }
      ]
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get item condition policies</summary>

<div>

Retrieves item condition policies for the specified eBay marketplace, including which item conditions are allowed in each category, whether specifying a condition is required, and any associated condition descriptors (such as card grading details) and their constraints.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `marketplaceId` | <code>string</code> | Yes | The eBay marketplace ID for which to retrieve item condition policies. |
| `filter` | <code>string</code> | No | Limits the response to specific leaf category IDs. Example: `categoryIds:{3767&#124;171784}`. Maximum 50 IDs. |
| `Accept-Encoding` | <code>string</code> | No | Set to `gzip` to request a compressed response. |
| `Accept-Language` | <code>string</code> | No | Required to retrieve metadata for French Canada (`fr-CA`), French Belgium (`fr-BE`), or Dutch Belgium (`nl-BE`) locales. |

**Returns:** `ItemConditionPolicyResponse|error?`

**Sample code:**

```ballerina
metadata:ItemConditionPolicyResponse? result = check client->getItemConditionPolicies(
    "EBAY_US",
    {},
    {filter: "categoryIds:{3767}"}
);
```

**Sample response:**

```json
{
  "itemConditionPolicies": [
    {
      "categoryId": "3767",
      "categoryTreeId": "0",
      "itemConditionRequired": true,
      "itemConditions": [
        {
          "conditionId": "1000",
          "conditionDescription": "New"
        },
        {
          "conditionId": "3000",
          "conditionDescription": "Used"
        },
        {
          "conditionId": "7000",
          "conditionDescription": "For parts or not working"
        }
      ]
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get listing structure policies</summary>

<div>

Retrieves listing structure policies for the specified eBay marketplace, indicating whether categories support multi-variation listings (i.e., listings with multiple sizes or colors within a single listing).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `marketplaceId` | <code>string</code> | Yes | The eBay marketplace ID for which to retrieve listing structure policies. |
| `filter` | <code>string</code> | No | Limits the response to specific leaf category IDs. Example: `categoryIds:{3767&#124;171784}`. Maximum 50 IDs. |
| `Accept-Encoding` | <code>string</code> | No | Set to `gzip` to request a compressed response. |
| `Accept-Language` | <code>string</code> | No | Required to retrieve metadata for French Canada (`fr-CA`), French Belgium (`fr-BE`), or Dutch Belgium (`nl-BE`) locales. |

**Returns:** `ListingStructurePolicyResponse|error?`

**Sample code:**

```ballerina
metadata:ListingStructurePolicyResponse? result = check client->getListingStructurePolicies(
    "EBAY_US",
    {},
    {filter: "categoryIds:{3767}"}
);
```

**Sample response:**

```json
{
  "listingStructurePolicies": [
    {
      "categoryId": "3767",
      "categoryTreeId": "0",
      "variationsSupported": true
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get listing type policies</summary>

<div>

Retrieves listing type policies for the specified eBay marketplace, including which listing formats (auction, fixed-price, classified ad) and durations are supported for each category, and whether Click and Collect or digital goods delivery is enabled.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `marketplaceId` | <code>string</code> | Yes | The eBay marketplace ID for which to retrieve listing type policies. |
| `filter` | <code>string</code> | No | Limits the response to specific leaf category IDs. Example: `categoryIds:{3767&#124;171784}`. Maximum 50 IDs. |
| `Accept-Language` | <code>string</code> | No | Required to retrieve metadata for French Canada (`fr-CA`), French Belgium (`fr-BE`), or Dutch Belgium (`nl-BE`) locales. |

**Returns:** `ListingTypePoliciesResponse|error?`

**Sample code:**

```ballerina
metadata:ListingTypePoliciesResponse? result = check client->getListingTypePolicies(
    "EBAY_US",
    {},
    {filter: "categoryIds:{3767}"}
);
```

**Sample response:**

```json
{
  "listingTypePolicies": [
    {
      "categoryId": "3767",
      "categoryTreeId": "0",
      "pickupDropOffEnabled": false,
      "digitalGoodDeliveryEnabled": false,
      "listingDurations": [
        {
          "listingType": "AUCTION",
          "durationValues": ["DAYS_1", "DAYS_3", "DAYS_5", "DAYS_7", "DAYS_10"]
        },
        {
          "listingType": "FIXED_PRICE_ITEM",
          "durationValues": ["GTC"]
        }
      ]
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get minimum listing price policies</summary>

<div>

Retrieves minimum listing price policies for the specified eBay marketplace, returning the minimum starting prices for supported listing types (auction, fixed-price) and the minimum Buy It Now price percentage above the starting bid for auction listings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `marketplaceId` | <code>string</code> | Yes | The eBay marketplace ID for which to retrieve minimum listing price policies. |

**Returns:** `GetMinimumListingPricePoliciesResponse|error?`

**Sample code:**

```ballerina
metadata:GetMinimumListingPricePoliciesResponse? result = check client->getMinimumListingPricePolicies("EBAY_US");
```

**Sample response:**

```json
{
  "minimumListingPricePolicies": [
    {
      "listingType": "AUCTION",
      "description": "Auction listing minimum starting price",
      "startPrice": {
        "currency": "USD",
        "value": "0.99"
      },
      "minBuyItNowPricePercent": "30"
    },
    {
      "listingType": "FIXED_PRICE_ITEM",
      "description": "Fixed-price listing minimum price",
      "startPrice": {
        "currency": "USD",
        "value": "0.99"
      }
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get eBay Motors listing policies</summary>

<div>

Retrieves eBay Motors listing policies for the specified marketplace, including which categories support VIN, VRM, K-type, or ePID compatibility lookups, local market listing distances for different dealer subscription tiers, and seller contact information settings for Motors Pro and local classified ad listings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `marketplaceId` | <code>string</code> | Yes | The eBay marketplace ID for which to retrieve Motors listing policies. |
| `filter` | <code>string</code> | No | Limits the response to specific leaf category IDs. Example: `categoryIds:{6001&#124;6016}`. Maximum 50 IDs. |
| `Accept-Language` | <code>string</code> | No | Required to retrieve metadata for French Canada (`fr-CA`), French Belgium (`fr-BE`), or Dutch Belgium (`nl-BE`) locales. |

**Returns:** `MotorsListingPoliciesResponse|error?`

**Sample code:**

```ballerina
metadata:MotorsListingPoliciesResponse? result = check client->getMotorsListingPolicies(
    "EBAY_MOTORS_US",
    {},
    {filter: "categoryIds:{6001}"}
);
```

**Sample response:**

```json
{
  "motorsListingPolicies": [
    {
      "categoryId": "6001",
      "categoryTreeId": "100",
      "vinSupported": true,
      "vrmSupported": false,
      "epidSupported": false,
      "kTypeSupported": false,
      "sellerProvidedTitleSupported": true,
      "depositSupported": true,
      "minItemCompatibility": 0,
      "maxItemCompatibility": 0,
      "regularSubscription": "LocalOptional",
      "premiumSubscription": "LocalOptional",
      "specialitySubscription": "LocalOptional",
      "nonSubscription": "National"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get negotiated price policies</summary>

<div>

Retrieves negotiated price policies for the specified eBay marketplace, indicating whether categories support Best Offer auto-accept, auto-decline, and counter-offer features for seller-buyer price negotiations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `marketplaceId` | <code>string</code> | Yes | The eBay marketplace ID for which to retrieve negotiated price policies. |
| `filter` | <code>string</code> | No | Limits the response to specific leaf category IDs. Example: `categoryIds:{100&#124;101}`. Maximum 50 IDs. |
| `Accept-Encoding` | <code>string</code> | No | Set to `gzip` to request a compressed response. |
| `Accept-Language` | <code>string</code> | No | Required to retrieve metadata for French Canada (`fr-CA`), French Belgium (`fr-BE`), or Dutch Belgium (`nl-BE`) locales. |

**Returns:** `NegotiatedPricePolicyResponse|error?`

**Sample code:**

```ballerina
metadata:NegotiatedPricePolicyResponse? result = check client->getNegotiatedPricePolicies(
    "EBAY_US",
    {},
    {filter: "categoryIds:{3767}"}
);
```

**Sample response:**

```json
{
  "negotiatedPricePolicies": [
    {
      "categoryId": "3767",
      "categoryTreeId": "0",
      "bestOfferAutoAcceptEnabled": true,
      "bestOfferAutoDeclineEnabled": true,
      "bestOfferCounterEnabled": true
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get regulatory policies</summary>

<div>

Retrieves regulatory compliance policies for the specified eBay marketplace, indicating which categories require sellers to supply hazardous materials labels, energy efficiency class data, manufacturer contacts, or product safety information when creating listings. Not supported in the EBAY_HK, EBAY_MY, EBAY_TW, or EBAY_PH marketplaces.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `marketplaceId` | <code>string</code> | Yes | The eBay marketplace ID for which to retrieve regulatory policies. Not supported in EBAY_HK, EBAY_MY, EBAY_TW, or EBAY_PH. |
| `filter` | <code>string</code> | No | Limits the response to specific category IDs. Up to 50 IDs in a pipe-separated list. |
| `Accept-Language` | <code>string</code> | No | Required to retrieve metadata for French Canada (`fr-CA`), French Belgium (`fr-BE`), or Dutch Belgium (`nl-BE`) locales. |

**Returns:** `RegulatoryPolicyResponse|error?`

**Sample code:**

```ballerina
metadata:RegulatoryPolicyResponse? result = check client->getRegulatoryPolicies(
    "EBAY_DE",
    {},
    {filter: "categoryIds:{100}"}
);
```

**Sample response:**

```json
{
  "regulatoryPolicies": [
    {
      "categoryId": "100",
      "categoryTreeId": "77",
      "supportedAttributes": [
        {
          "name": "HAZMAT",
          "usage": "OPTIONAL"
        },
        {
          "name": "ENERGY_EFFICIENCY",
          "usage": "REQUIRED"
        },
        {
          "name": "PRODUCT_SAFETY",
          "usage": "OPTIONAL"
        }
      ]
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get return policies</summary>

<div>

Retrieves return policies for the specified eBay marketplace, including whether categories require a return policy, the supported refund methods, return shipping cost payers, return methods, return periods, and whether detailed return policy descriptions are allowed.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `marketplaceId` | <code>string</code> | Yes | The eBay marketplace ID for which to retrieve return policies. |
| `filter` | <code>string</code> | No | Limits the response to specific leaf category IDs. Example: `categoryIds:{100&#124;101&#124;102}`. Maximum 50 IDs. |
| `Accept-Encoding` | <code>string</code> | No | Set to `gzip` to request a compressed response. |
| `Accept-Language` | <code>string</code> | No | Required to retrieve metadata for French Canada (`fr-CA`), French Belgium (`fr-BE`), or Dutch Belgium (`nl-BE`) locales. |

**Returns:** `ReturnPolicyResponse|error?`

**Sample code:**

```ballerina
metadata:ReturnPolicyResponse? result = check client->getReturnPolicies(
    "EBAY_US",
    {},
    {filter: "categoryIds:{3767}"}
);
```

**Sample response:**

```json
{
  "returnPolicies": [
    {
      "categoryId": "3767",
      "categoryTreeId": "0",
      "required": false,
      "domestic": {
        "returnsAcceptanceEnabled": true,
        "refundMethods": ["MONEY_BACK"],
        "returnShippingCostPayers": ["BUYER", "SELLER"],
        "policyDescriptionEnabled": false,
        "returnPeriods": [
          { "unit": "DAY", "value": 14 },
          { "unit": "DAY", "value": 30 },
          { "unit": "DAY", "value": 60 }
        ]
      }
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get shipping policies</summary>

<div>

Retrieves shipping policies for the specified eBay marketplace, including whether categories require shipping terms, support the Global Shipping Program, have flat shipping cost caps per buyer group, and whether a handling time is applicable.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `marketplaceId` | <code>string</code> | Yes | The eBay marketplace ID for which to retrieve shipping policies. |
| `filter` | <code>string</code> | No | Limits the response to specific leaf category IDs. Example: `categoryIds:{3767&#124;171784}`. Maximum 50 IDs. |
| `Accept-Language` | <code>string</code> | No | Required to retrieve metadata for French Canada (`fr-CA`), French Belgium (`fr-BE`), or Dutch Belgium (`nl-BE`) locales. |

**Returns:** `ShippingPoliciesResponse|error?`

**Sample code:**

```ballerina
metadata:ShippingPoliciesResponse? result = check client->getShippingPolicies(
    "EBAY_US",
    {},
    {filter: "categoryIds:{3767}"}
);
```

**Sample response:**

```json
{
  "shippingPolicies": [
    {
      "categoryId": "3767",
      "categoryTreeId": "0",
      "shippingTermsRequired": true,
      "handlingTimeEnabled": true,
      "globalShippingEnabled": true,
      "maxFlatShippingCost": {
        "currency": "USD",
        "value": "50.00"
      },
      "group1MaxFlatShippingCost": {
        "currency": "USD",
        "value": "10.00"
      }
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get site visibility policies</summary>

<div>

Retrieves site visibility (cross-border trading) policies for the specified eBay marketplace, indicating whether categories support exposing listings on additional eBay sites such as eBay UK, eBay Australia, or eBay Canada.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `marketplaceId` | <code>string</code> | Yes | The eBay marketplace ID for which to retrieve site visibility policies. |
| `filter` | <code>string</code> | No | Limits the response to specific leaf category IDs. Example: `categoryIds:{3767&#124;171784}`. Maximum 50 IDs. |
| `Accept-Language` | <code>string</code> | No | Required to retrieve metadata for French Canada (`fr-CA`), French Belgium (`fr-BE`), or Dutch Belgium (`nl-BE`) locales. |

**Returns:** `SiteVisibilityPoliciesResponse|error?`

**Sample code:**

```ballerina
metadata:SiteVisibilityPoliciesResponse? result = check client->getSiteVisibilityPolicies(
    "EBAY_US",
    {},
    {filter: "categoryIds:{3767}"}
);
```

**Sample response:**

```json
{
  "siteVisibilityPolicies": [
    {
      "categoryId": "3767",
      "categoryTreeId": "0",
      "crossBorderTradeNorthAmericaEnabled": true,
      "crossBorderTradeGBEnabled": true,
      "crossBorderTradeAustraliaEnabled": false
    }
  ]
}
```

</div>
</details>

#### Marketplace Information

<details>
<summary>Get marketplace currencies</summary>

<div>

Retrieves the default currency for the specified eBay marketplace, returning the ISO 4217 currency code and its description.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `marketplaceId` | <code>string</code> | Yes | The eBay marketplace ID for which to retrieve currency information. |
| `Accept-Language` | <code>string</code> | No | Required to retrieve metadata for French Canada (`fr-CA`) or French Belgium (`fr-BE`) locales. |

**Returns:** `GetCurrenciesResponse|error?`

**Sample code:**

```ballerina
metadata:GetCurrenciesResponse? result = check client->getCurrencies("EBAY_US");
```

**Sample response:**

```json
{
  "marketplaceId": "EBAY_US",
  "defaultCurrency": {
    "code": "USD",
    "description": "US Dollar"
  }
}
```

</div>
</details>

<details>
<summary>Get sales tax jurisdictions</summary>

<div>

Retrieves a list of sales tax jurisdiction IDs for the specified country. Sales tax tables are only available for the US and Canada marketplaces; therefore only `US` and `CA` are supported as country codes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `countryCode` | <code>string</code> | Yes | The two-letter ISO 3166 country code. Only `US` and `CA` are supported. |

**Returns:** `SalesTaxJurisdictions|error`

**Sample code:**

```ballerina
metadata:SalesTaxJurisdictions result = check client->getSalesTaxJurisdictions("US");
```

**Sample response:**

```json
{
  "salesTaxJurisdictions": [
    { "salesTaxJurisdictionId": "AL" },
    { "salesTaxJurisdictionId": "AK" },
    { "salesTaxJurisdictionId": "AZ" },
    { "salesTaxJurisdictionId": "CA" },
    { "salesTaxJurisdictionId": "NY" },
    { "salesTaxJurisdictionId": "TX" }
  ]
}
```

</div>
</details>

#### Parts Compatibility

<details>
<summary>Get compatibilities by specification</summary>

<div>

Retrieves a list of compatible vehicle applications for a part or accessory based on a set of specification properties (such as make, model, year, and trim), for a compatibility-enabled eBay category. Supports pagination and optional sort ordering of results.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `X-EBAY-C-MARKETPLACE-ID` | <code>string</code> | Yes | The eBay marketplace ID of the seller. |
| `Content-Type` | <code>string</code> | Yes | Must be set to `application/json`. |
| `payload` | <code>SpecificationRequest</code> | Yes | The request containing the category ID and specification properties to match compatible applications. |

**Returns:** `SpecificationResponse|error?`

**Sample code:**

```ballerina
metadata:SpecificationResponse? result = check client->getCompatibilitiesBySpecification(
    {xEBAYCMARKETPLACEID: "EBAY_US", contentType: "application/json"},
    {
        categoryId: "6030",
        specifications: [
            {propertyName: "Make", propertyValue: "Toyota"},
            {propertyName: "Year", propertyValue: "2020"}
        ]
    }
);
```

**Sample response:**

```json
{
  "pagination": {
    "total": 12,
    "offset": 0,
    "count": 12,
    "limit": 50
  },
  "compatibilityDetails": [
    {
      "compatibilityDetails": [
        { "propertyName": "Make", "propertyValue": "Toyota" },
        { "propertyName": "Model", "propertyValue": "Camry" },
        { "propertyName": "Year", "propertyValue": "2020" },
        { "propertyName": "Trim", "propertyValue": "LE" }
      ]
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get compatibility property names</summary>

<div>

Retrieves the names of compatibility properties available for a specified eBay leaf category, such as Make, Model, Year, Engine, and Trim for automotive categories, which are used when specifying parts compatibility in a listing.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `X-EBAY-C-MARKETPLACE-ID` | <code>string</code> | Yes | The eBay marketplace ID of the seller. |
| `Content-Type` | <code>string</code> | Yes | Must be set to `application/json`. |
| `payload` | <code>PropertyNamesRequest</code> | Yes | The request containing the category ID and optional dataset filter. |

**Returns:** `PropertyNamesResponse|error?`

**Sample code:**

```ballerina
metadata:PropertyNamesResponse? result = check client->getCompatibilityPropertyNames(
    {xEBAYCMARKETPLACEID: "EBAY_US", contentType: "application/json"},
    {categoryId: "6030"}
);
```

**Sample response:**

```json
{
  "categoryId": "6030",
  "properties": [
    {
      "dataset": "Searchable",
      "propertyNames": [
        { "propertyName": "Make", "propertyDisplayName": "Make" },
        { "propertyName": "Model", "propertyDisplayName": "Model" },
        { "propertyName": "Year", "propertyDisplayName": "Year" },
        { "propertyName": "Trim", "propertyDisplayName": "Trim" },
        { "propertyName": "Engine", "propertyDisplayName": "Engine" }
      ]
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get compatibility property values</summary>

<div>

Retrieves the valid values for a specified compatibility property name in a given eBay leaf category, optionally filtered by other property name-value pairs to narrow down results (e.g., retrieving all models for a specific make).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `X-EBAY-C-MARKETPLACE-ID` | <code>string</code> | Yes | The eBay marketplace ID of the seller. |
| `Content-Type` | <code>string</code> | Yes | Must be set to `application/json`. |
| `payload` | <code>PropertyValuesRequest</code> | Yes | The request containing the category ID, property name, and optional property filters. |

**Returns:** `PropertyValuesResponse|error?`

**Sample code:**

```ballerina
metadata:PropertyValuesResponse? result = check client->getCompatibilityPropertyValues(
    {xEBAYCMARKETPLACEID: "EBAY_US", contentType: "application/json"},
    {
        categoryId: "6030",
        propertyName: "Model",
        propertyFilters: [{propertyName: "Make", propertyValue: "Toyota"}]
    }
);
```

**Sample response:**

```json
{
  "propertyName": "Model",
  "metadataVersion": "1.0.0",
  "propertyValues": [
    "4Runner",
    "Avalon",
    "Camry",
    "Corolla",
    "Highlander",
    "RAV4",
    "Tacoma",
    "Tundra"
  ]
}
```

</div>
</details>

<details>
<summary>Get multiple compatibility property values</summary>

<div>

Retrieves the valid values for multiple compatibility property names in a single request for a given eBay leaf category, filtered by one or more required property name-value pairs. More efficient than making separate calls for each property name.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `X-EBAY-C-MARKETPLACE-ID` | <code>string</code> | Yes | The eBay marketplace ID of the seller. |
| `Content-Type` | <code>string</code> | Yes | Must be set to `application/json`. |
| `payload` | <code>MultiCompatibilityPropertyValuesRequest</code> | Yes | The request containing the category ID, property names to retrieve, and required property filters (at least one name-value pair). |

**Returns:** `MultiCompatibilityPropertyValuesResponse|error?`

**Sample code:**

```ballerina
metadata:MultiCompatibilityPropertyValuesResponse? result = check client->getMultiCompatibilityPropertyValues(
    {xEBAYCMARKETPLACEID: "EBAY_US", contentType: "application/json"},
    {
        categoryId: "6030",
        propertyNames: ["Model", "Trim"],
        propertyFilters: [
            {propertyName: "Make", propertyValue: "Toyota"},
            {propertyName: "Year", propertyValue: "2020"}
        ]
    }
);
```

**Sample response:**

```json
{
  "metadataVersion": "1.0.0",
  "compatibilities": [
    {
      "compatibilityDetails": [
        { "propertyName": "Model", "propertyValue": "Camry" },
        { "propertyName": "Trim", "propertyValue": "LE" }
      ]
    },
    {
      "compatibilityDetails": [
        { "propertyName": "Model", "propertyValue": "Camry" },
        { "propertyName": "Trim", "propertyValue": "SE" }
      ]
    },
    {
      "compatibilityDetails": [
        { "propertyName": "Model", "propertyValue": "RAV4" },
        { "propertyName": "Trim", "propertyValue": "XLE" }
      ]
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get product compatibilities</summary>

<div>

Retrieves a list of vehicle applications compatible with a specific product identified by its EAN, UPC, ISBN, ePID, or product ID, within a compatibility-enabled eBay category. Supports pagination, sort ordering, and optional filtering by application properties.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `X-EBAY-C-MARKETPLACE-ID` | <code>string</code> | Yes | The eBay marketplace ID of the seller. |
| `Content-Type` | <code>string</code> | Yes | Must be set to `application/json`. |
| `payload` | <code>ProductRequest</code> | Yes | The request containing the product identifier (UPC, EAN, ePID, etc.) and optional filters and sort orders. |

**Returns:** `ProductResponse|error?`

**Sample code:**

```ballerina
metadata:ProductResponse? result = check client->getProductCompatibilities(
    {xEBAYCMARKETPLACEID: "EBAY_US", contentType: "application/json"},
    {
        productIdentifier: {upc: "012345678901"}
    }
);
```

**Sample response:**

```json
{
  "pagination": {
    "total": 3,
    "offset": 0,
    "count": 3,
    "limit": 100
  },
  "compatibilityDetails": [
    {
      "productDetails": [
        { "propertyName": "Make", "propertyValue": "Toyota" },
        { "propertyName": "Model", "propertyValue": "Camry" },
        { "propertyName": "Year", "propertyValue": "2018" },
        { "propertyName": "Trim", "propertyValue": "LE" }
      ]
    },
    {
      "productDetails": [
        { "propertyName": "Make", "propertyValue": "Toyota" },
        { "propertyName": "Model", "propertyValue": "Camry" },
        { "propertyName": "Year", "propertyValue": "2019" },
        { "propertyName": "Trim", "propertyValue": "SE" }
      ]
    }
  ]
}
```

</div>
</details>

#### Compliance Labels

<details>
<summary>Get hazardous materials labels</summary>

<div>

Retrieves the hazardous materials label details available for the specified eBay marketplace, including pictograms (with IDs, descriptions, and image URLs), signal words, and hazard statements required for regulatory compliance when listing hazardous items.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `marketplaceId` | <code>string</code> | Yes | The eBay marketplace ID for which to retrieve hazardous materials label data. |
| `Accept-Language` | <code>string</code> | No | Required to retrieve metadata for French Canada (`fr-CA`), French Belgium (`fr-BE`), or Dutch Belgium (`nl-BE`) locales. |

**Returns:** `HazardousMaterialDetailsResponse|error?`

**Sample code:**

```ballerina
metadata:HazardousMaterialDetailsResponse? result = check client->getHazardousMaterialsLabels("EBAY_DE");
```

**Sample response:**

```json
{
  "pictograms": [
    {
      "pictogramId": "SGH01",
      "pictogramDescription": "Exploding Bomb",
      "pictogramUrl": "https://ir.ebaystatic.com/pictures/app/sellflow/SGH01.svg"
    },
    {
      "pictogramId": "SGH02",
      "pictogramDescription": "Flame",
      "pictogramUrl": "https://ir.ebaystatic.com/pictures/app/sellflow/SGH02.svg"
    }
  ],
  "signalWords": [
    {
      "signalWordId": "DANGER",
      "signalWordDescription": "Danger"
    },
    {
      "signalWordId": "WARNING",
      "signalWordDescription": "Warning"
    }
  ],
  "statements": [
    {
      "statementId": "H200",
      "statementDescription": "Unstable explosive"
    },
    {
      "statementId": "H225",
      "statementDescription": "Highly flammable liquid and vapour"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get product safety labels</summary>

<div>

Retrieves the product safety label pictograms and statements available for the specified eBay marketplace, used to include required safety information when creating compliant listings. Not supported in the EBAY_HK, EBAY_MY, EBAY_TW, or EBAY_PH marketplaces.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `marketplaceId` | <code>string</code> | Yes | The eBay marketplace ID for which to retrieve product safety labels. Not supported in EBAY_HK, EBAY_MY, EBAY_TW, or EBAY_PH. |

**Returns:** `ProductSafetyLabelsResponse|error?`

**Sample code:**

```ballerina
metadata:ProductSafetyLabelsResponse? result = check client->getProductSafetyLabels("EBAY_DE");
```

**Sample response:**

```json
{
  "pictograms": [
    {
      "pictogramId": "PS01",
      "pictogramDescription": "General warning sign",
      "pictogramUrl": "https://ir.ebaystatic.com/pictures/app/sellflow/PS01.svg"
    },
    {
      "pictogramId": "PS02",
      "pictogramDescription": "Keep out of reach of children",
      "pictogramUrl": "https://ir.ebaystatic.com/pictures/app/sellflow/PS02.svg"
    }
  ],
  "statements": [
    {
      "statementId": "PS_S01",
      "statementDescription": "Keep out of reach of children"
    },
    {
      "statementId": "PS_S02",
      "statementDescription": "Read the instructions carefully before use"
    }
  ]
}
```

</div>
</details>

#### Shipping Options

<details>
<summary>Get excluded shipping locations</summary>

<div>

Retrieves the complete list of geographical regions, countries, domestic areas, and special locations for the specified eBay marketplace that sellers can designate as excluded shipping locations in their listings or fulfillment business policies.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `marketplaceId` | <code>string</code> | Yes | The eBay marketplace ID for which to retrieve excluded shipping locations. |
| `Accept-Language` | <code>string</code> | No | Required to retrieve metadata for French Canada (`fr-CA`), French Belgium (`fr-BE`), or Dutch Belgium (`nl-BE`) locales. |

**Returns:** `ShippingExcludeLocationResponse|error`

**Sample code:**

```ballerina
metadata:ShippingExcludeLocationResponse result = check client->getExcludeShippingLocations("EBAY_US");
```

**Sample response:**

```json
{
  "excludeShippingLocations": [
    {
      "location": "Africa",
      "description": "Africa",
      "region": "Africa"
    },
    {
      "location": "PO Box",
      "description": "PO Box",
      "region": "North America"
    },
    {
      "location": "APO/FPO",
      "description": "APO/FPO",
      "region": "North America"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get handling times</summary>

<div>

Retrieves the list of supported handling time options for the specified eBay marketplace, including their descriptions and the maximum number of handling days for each option, used when setting seller dispatch times in listings or fulfillment business policies.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `marketplaceId` | <code>string</code> | Yes | The eBay marketplace ID for which to retrieve handling times. |
| `Accept-Language` | <code>string</code> | No | Required to retrieve metadata for French Canada (`fr-CA`), French Belgium (`fr-BE`), or Dutch Belgium (`nl-BE`) locales. |

**Returns:** `ShippingHandlingTimeResponse|error`

**Sample code:**

```ballerina
metadata:ShippingHandlingTimeResponse result = check client->getHandlingTimes("EBAY_US");
```

**Sample response:**

```json
{
  "handlingTimes": [
    {
      "maxHandlingTime": 0,
      "description": "Same business day"
    },
    {
      "maxHandlingTime": 1,
      "description": "1 business day"
    },
    {
      "maxHandlingTime": 2,
      "description": "2 business days"
    },
    {
      "maxHandlingTime": 3,
      "description": "3 business days"
    },
    {
      "maxHandlingTime": 5,
      "description": "5 business days"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get shipping carriers</summary>

<div>

Retrieves the list of shipping carriers supported by the specified eBay marketplace, including their carrier codes and localized descriptions, which are used for providing shipment tracking information when marking orders as shipped.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `marketplaceId` | <code>string</code> | Yes | The eBay marketplace ID for which to retrieve shipping carriers. |
| `Accept-Language` | <code>string</code> | No | Required to retrieve metadata for French Canada (`fr-CA`), French Belgium (`fr-BE`), or Dutch Belgium (`nl-BE`) locales. |

**Returns:** `ShippingCarrierResponse|error`

**Sample code:**

```ballerina
metadata:ShippingCarrierResponse result = check client->getShippingCarriers("EBAY_US");
```

**Sample response:**

```json
{
  "shippingCarriers": [
    {
      "shippingCarrier": "USPS",
      "description": "US Postal Service"
    },
    {
      "shippingCarrier": "UPS",
      "description": "UPS"
    },
    {
      "shippingCarrier": "FedEx",
      "description": "FedEx"
    },
    {
      "shippingCarrier": "DHL",
      "description": "DHL"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get shipping locations</summary>

<div>

Retrieves the complete list of geographical regions, countries, domestic areas, and special locations for the specified eBay marketplace that sellers can set as ship-to locations in their listings or fulfillment business policies.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `marketplaceId` | <code>string</code> | Yes | The eBay marketplace ID for which to retrieve shipping locations. |
| `Accept-Language` | <code>string</code> | No | Required to retrieve metadata for French Canada (`fr-CA`), French Belgium (`fr-BE`), or Dutch Belgium (`nl-BE`) locales. |

**Returns:** `ShippingLocationResponse|error`

**Sample code:**

```ballerina
metadata:ShippingLocationResponse result = check client->getShippingLocations("EBAY_US");
```

**Sample response:**

```json
{
  "shippingLocations": [
    {
      "shippingLocation": "Worldwide",
      "description": "Worldwide"
    },
    {
      "shippingLocation": "Americas",
      "description": "Americas"
    },
    {
      "shippingLocation": "US",
      "description": "United States"
    },
    {
      "shippingLocation": "CA",
      "description": "Canada"
    },
    {
      "shippingLocation": "GB",
      "description": "United Kingdom"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get shipping services</summary>

<div>

Retrieves the complete list of shipping services available for the specified eBay marketplace, including their carriers, categories (Economy, Standard, Expedited), supported shipping cost types (flat rate, calculated, freight), valid selling flow status, minimum and maximum shipping times, and package dimension and weight limits.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `marketplaceId` | <code>string</code> | Yes | The eBay marketplace ID for which to retrieve shipping services. |
| `Accept-Language` | <code>string</code> | No | Required to retrieve metadata for French Canada (`fr-CA`), French Belgium (`fr-BE`), or Dutch Belgium (`nl-BE`) locales. |

**Returns:** `ShippingServiceResponse|error`

**Sample code:**

```ballerina
metadata:ShippingServiceResponse result = check client->getShippingServices("EBAY_US");
```

**Sample response:**

```json
{
  "shippingServices": [
    {
      "shippingService": "USPSPriorityMail",
      "description": "USPS Priority Mail",
      "shippingCarrier": "USPS",
      "shippingCategory": "EXPEDITED",
      "validForSellingFlow": true,
      "internationalService": false,
      "minShippingTime": 1,
      "maxShippingTime": 3,
      "shippingCostTypes": ["FLAT_RATE", "CALCULATED"],
      "packageLimits": {
        "maxWeight": 70.0,
        "weightUnit": "POUND",
        "maxLength": 108.0,
        "dimensionUnit": "INCH"
      }
    },
    {
      "shippingService": "USPSFirstClass",
      "description": "USPS First Class",
      "shippingCarrier": "USPS",
      "shippingCategory": "STANDARD",
      "validForSellingFlow": true,
      "internationalService": false,
      "minShippingTime": 1,
      "maxShippingTime": 5,
      "shippingCostTypes": ["FLAT_RATE", "CALCULATED"],
      "packageLimits": {
        "maxWeight": 0.8125,
        "weightUnit": "POUND",
        "dimensionUnit": "INCH"
      }
    }
  ]
}
```

</div>
</details>