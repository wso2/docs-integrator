---
connector: true
connector_name: "ebay.browse"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Ebay Browse connector exposes the following clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Search eBay listings by keyword, category, product identifier or image, retrieve item details, and check item compatibility. |

---

## Client

The `Client` connects to the eBay Buy Browse API (`https://api.ebay.com/buy/browse/v1`). It exposes 7 operations for searching listings and retrieving item details.

### Configuration

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>OAuth2ClientCredentialsGrantConfig</code> | Required | Configurations related to client authentication |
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
import ballerinax/ebay.browse;

configurable string clientId = ?;
configurable string clientSecret = ?;

final browse:Client browseClient = check new ({
    auth: {
        clientId,
        clientSecret
    }
});
```

### Operations

#### Item summary

<details>
<summary>searchItems</summary>

<div>

Search items.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>SearchItemsHeaders</code> | No | Request headers. Optional fields: `xEBAYCMARKETPLACEID`, `acceptLanguage`, `xEBAYCENDUSERCTX`. Defaults to `{}`. |
| `charityIds` | <code>string</code> | No | The charity ID filters results to return only those items associated with the specified charity. Note: charity_ids is only supported by the US and UK marketplaces. Charity ID is a charity's unique identification number: - In the US, this is the Employer Identification Number (EIN). - In the UK, this is the Charity Registration Number (CRN), commonly called Charity Number. charity_ids may be retrieved/determined as follows: - Search for a supported charity using the Charity API's getCharityOrgs method. Important! The value to be passed in as charity_ids is that returned in the registrationId field. - Search for a supported charity by visiting Charity Search. Click on the charity's name to display its information. The EIN number is included in the charity's information block at the top of the page. For example, the charity ID for American Red Cross, is 530196605. Up to 20 comma-separated charity_ids may be specified in each query. Additionally, charity_ids may be combined with category_ids and/or q keyword values to further filter returned results. A sample query using charity_ids is: /buy/browse/v1/item_summary/search?charity_ids=13-1788491,300108469. |
| `gtin` | <code>string</code> | No | This field lets you search for a product by specifying a Global Trade Item Number (GTIN) of the product. Supported GTIN types are UPC, EAN, and ISBN. For example: /buy/browse/v1/item_summary/search?gtin=099482432621 Note: When constructing a query, gtin value may be combined with an epid value, but neither an epid or gtin value should be combined with a keywords search through the q parameter. |
| `fieldgroups` | <code>string</code> | No | A comma-separated list of values that controls what is returned in the response. The default is MATCHING_ITEMS, which returns the items that match the keyword or category specified. The other values return data that can be used to create histograms or provide additional information. Valid Values: - ASPECT_REFINEMENTS This field group adds the aspectDistributions container to the response. Note: Information returned by ASPECT_REFINEMENTS is category specific. - BUYING_OPTION_REFINEMENTS This field group adds the buyingOptionDistributions container to the response. - CATEGORY_REFINEMENTS This field group adds the categoryDistributions container to the response. - CONDITION_REFINEMENTS This field group adds the conditionDistributions containers, such as NEW, USED, etc., to the response. Within these groups are multiple states of the condition. For example, NEW can be New without tag, New in box, New without box, etc. - EXTENDED This field group adds the following fields to the response: - shortDescription - itemLocation.city - MATCHING_ITEMS (default value) This field group is intended to be used with one or more of the refinement values listed above. This is used to return the specified refinements and all matching items. - FULL This field group returns all refinement containers and all matching items. Default: MATCHING_ITEMS. |
| `offset` | <code>string</code> | No | Specifies the number of items to skip in the result set. This is used with the limit field to control the pagination of the output. For example: - If offset is 0 and limit is 10, the method will retrieve items 1-10 from the list of items returned - If offset is 10 and limit is 10, the method will retrieve items 11-20 from the list of items returned. Note: The value of offset must be either zero or a multiple of the value set in the limit field. An error is returned for invalid offset values. Note: This method can return a maximum of 10,000 items in one results set. Min: 0 Max: 9,999 Default: 0. |
| `epid` | <code>string</code> | No | The ePID is the eBay product identifier of a product from the eBay product catalog. This field limits the results to only items in the specified ePID. Use the product_summary/search method in the Catalog API to search for the ePID of the product. For example: /buy/browse/v1/item_summary/search?epid=15032 Note: When constructing a query, epid may be combined with a gtin value. However, do not specify keywords using the q parameter: keywords cannot be used in conjunction with an epid. |
| `sort` | <code>string</code> | No | Specifies the criteria on which returned items are to be sorted. Items can be sorted in ascending order based on: - Price (sort=price) Returned items are sorted based on their total cost (i.e., price + shipping cost). Items with the lowest combined price are shown first. When sorting by price, it is highly recommended that: - The X-EBAY-C-ENDUSERCTX request header is used, and - The contextualLocation parameter specifies the delivery country and postal code. These values must be URL-encoded. Refer to the following example: X-EBAY-C-ENDUSERCTX: contextualLocation=country%3DUS%2Czip%3D19406 Descending price order To sort items from highest price to lowest price insert a minus sign (-) before price as the search criterion: sort=-price - Distance (sort=distance) Returned items are sorted based on their distance from the buyer's location. Items that are closest to the buyer are listed first. Important! When sorting by distance, all required pickup filters must be included in the request. - Date Items can be sorted by date based on: - Listing date (sort=newlyListed) Returned items are sorted based on their itemOriginDate. Newly listed items are shown first. - End date (sort=endingSoonest) Returned items are sorted based on the date/time on which their listing is scheduled to end. Items that are closest to their scheduled ending date/time are shown first. If no sort parameter is submitted, the result set is sorted by "Best Match". Refer to Optimizing your listings for Best Match for additional information. For implementation help, refer to eBay API documentation at https://developer.ebay.com/api-docs/buy/browse/types/cos:SortField. |
| `aspectFilter` | <code>string</code> | No | This field lets you filter by item aspects. The aspect name/value pairs and category, which is required, is used to limit the results to specific aspects of the item. For example, in a clothing category one aspect pair would be Color/Red. Note: The category ID must be specified twice: - Once as a URI parameter in the category_ids field - Once as part of the aspect_filter field These two values must be the same. For example, to return items for a woman's red shirt, issue the following request: /buy/browse/v1/item_summary/search?q=shirt&category_ids=15724&aspect_filter=categoryId:15724,Color:&#123;Red&#125; To get a list of the aspect pairs and the category, which is returned in the dominantCategoryId field, set fieldgroups to ASPECT_REFINEMENTS as illustrated here: /buy/browse/v1/item_summary/search?q=shirt&fieldgroups=ASPECT_REFINEMENTS Note: The pipe symbol is used as a delimiter between aspect filter values. If a value contains a pipe symbol (for example, the brand name 'Bed&#124;Stü'), you must enter a backslash before the pipe character to prevent it from being evaluated as a delimiter. The following example illustrates the correct format for entering two brand names as aspect filter values, one of which contains a pipe symbol: /buy/browse/v1/item_summary/search?limit=50&category_ids=3034&filter=buyingOptions:&#123;AUCTION&#124;FIXED_PRICE&#125;&aspect_filter=categoryId:3034,Brand:&#123;Bed\&#124;Stü&#124;Nike&#125; For implementation help, refer to eBay API documentation at https://developer.ebay.com/api-docs/buy/browse/types/gct:AspectFilter. |
| `compatibilityFilter` | <code>string</code> | No | This field specifies the attributes used to define a specific product. The service searches for items matching the keyword, or matching the keyword and a product attribute value in the title of the item. Note: The only products supported are cars, trucks, and motorcycles. For example, if the keyword is brakes and compatibility-filter=Year:2018;Make:BMW, the items returned are items with brakes, 2018, or BMW in the title. The service uses the product attributes to determine whether the item is compatible. The service returns the attributes that are compatible and the CompatibilityMatchEnum value that indicates how well the item matches the attributes. Tip: Refer to the Samples section for a detailed example. Best Practice: Submit all of the product attributes for the specific product. To find the attributes and values for a specific marketplace, use the getCompatibilityProperties method in the Taxonomy API. For more information, refer to Check compatibility in the Buying Integration Guide. Note: Testing in Sandbox is only supported using mock data. Refer to Testing search in the Sandbox for details. Required: - q (keyword) - One parts-compatibility-supported category ID (such as 33559 Brakes) - At least one vehicle attribute name/value pair For implementation help, refer to eBay API documentation at https://developer.ebay.com/api-docs/buy/browse/types/gct:CompatibilityFilter. |
| `filter` | <code>string</code> | No | An array of field filters that can be used to limit/customize the result set. Refer to Buy API Field Filters for additional information and examples of all supported filters. For example, to filter shirts based on a specific range of prices, include the filter illustrated here: /buy/browse/v1/item_summary/search?q=shirt&filter=price:[10..50] Filters may also be combined within a single request as illustrated in the sample below which further refines results to return only those shirts available from specific sellers: /buy/browse/v1/item_summary/search?q=shirt&filter=price:[10..50],sellers:&#123;rpseller&#124;bigSal&#125; For implementation help, refer to eBay API documentation at https://developer.ebay.com/api-docs/buy/browse/types/cos:FilterField. |
| `q` | <code>string</code> | No | A string consisting of one or more keywords used to search for items on eBay. Note: The * wildcard character is not allowed in this field. When providing two or more keywords in a single query, the string is processed as follows: - When successive keywords are separated by a space, the list of keywords is processed as an AND request. For example, to retrieve items that include both of the keywords iphone AND ipad, submit the following query: /buy/browse/v1/item_summary/search?q=iphone ipad - When successive keywords are comma-separated and surrounded by a single pair of parentheses, OR if the keywords are each URL-encoded, the list of keywords is processed as an OR request. For example, to retrieve items that include iphone OR ipad, submit one of the following queries: /buy/browse/v1/item_summary/search?q=(iphone, ipad) /buy/browse/v1/item_summary/search?q=%28iphone%2c%20ipad%29 Note: When specifying keywords using the q parameter: - Do not include an epid or gtin parameter value as neither can be used in conjunction with a keyword search. - Strings longer than 100-characters are truncated. Maximum length: 100 characters. |
| `'limit` | <code>string</code> | No | The number of items from the result set returned in a single page. Note: If a value is set in the limit field, the value of offset must be either zero or a multiple of the limit value. An error is returned for invalid offset values. Note: This method can return a maximum of 10,000 items in one results set. Min: 1 Max: 200 Default: 50. |
| `categoryIds` | <code>string</code> | No | The category ID is used to limit the results that are returned. This field may pass in one category ID or a comma separated list of IDs as illustrated in the following examples: /buy/browse/v1/item_summary/search?category_ids=29792 /buy/browse/v1/item_summary/search?category_ids=267,29792 Note: Currently, you can pass in only one category ID per request. To refine the set of information that is returned, category_ids may be combined with EITHER: - epid and/or gtin values - q keywords For example, when looking of a toy phone, simply searching for "phone" will return mobile phones because that is the "Best Match" for the search. To further refine the request to include toy phones, include the Toys & Hobbies category ID as illustrated here: /buy/browse/v1/item_summary/search?q=phone&category_ids=220 Because the list of eBay category IDs is not published and category IDs are not the same across all eBay marketplaces, category IDs may be determined by: - Visiting the Category Changes page - Using the Taxonomy API. Refer to Get Categories for Buy APIs for complete information. - Issuing the following call to retrieve the dominantCategoryId for an item: /buy/browse/v1/item_summary/search?q= keyword&fieldgroups=ASPECT_REFINEMENTS Note: If a top-level (L1) category is specified, you must also include a q query parameter. |
| `autoCorrect` | <code>string</code> | No | A query parameter that enables auto correction. A sample is shown below: /buy/browse/v1/item_summary/search?auto_correct=KEYWORD Note: Auto correction is currently supported in the following marketplaces: - United States - Austria - Australia - Canada - Switzerland - Germany - Spain - France - United Kingdom - Ireland - Italy Valid Values: KEYWORD. |

**Returns:** `SearchPagedCollection|error`

**Sample code:**

```ballerina
browse:SearchPagedCollection result = check browseClient->searchItems();
```

**Sample response:**

```json
{
  "next": "string",
  "total": 1,
  "offset": 1,
  "autoCorrections": {
    "q": "string"
  },
  "prev": "string",
  "warnings": [
    {
      "domain": "string",
      "subdomain": "string",
      "outputRefIds": [
        "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      ]
    }
  ]
}
```

</div>
</details>

<details>
<summary>searchItemsByImage</summary>

<div>

Search items by image.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>SearchItemsByImageHeaders</code> | Yes | Request headers, including the required `contentType`. Optional: `xEBAYCMARKETPLACEID`, `acceptLanguage`, `xEBAYCENDUSERCTX`. |
| `payload` | <code>SearchByImageRequest</code> | Yes | The container for the image information fields. |
| `charityIds` | <code>string</code> | No | The charity ID filters results to return only those items associated with the specified charity. Note: charity_ids is only supported by the US and UK marketplaces. Charity ID is a charity's unique identification number: - In the US, this is the Employer Identification Number (EIN). - In the UK, this is the Charity Registration Number (CRN), commonly called Charity Number. charity_ids may be retrieved/determined as follows: - Search for a supported charity using the Charity API's getCharityOrgs method. Important! The value to be passed in as charity_ids is that returned in the registrationId field. - Search for a supported charity by visiting Charity Search. Click on the charity's name to display its information. The EIN number is included in the charity's information block at the top of the page. For example, the charity ID for American Red Cross, is 530196605. Up to 20 comma-separated charity_ids may be specified in each query. Additionally, charity_ids may be combined with category_ids and/or q keyword values to further filter returned results. A sample query using charity_ids is: /buy/browse/v1/item_summary/search?charity_ids=13-1788491,300108469. |
| `filter` | <code>string</code> | No | An array of field filters that can be used to limit/customize the result set. Refer to Buy API Field Filters for the information about available filters. For example, to filter shirts based on a specific range of prices, include the filter illustrated here: /buy/browse/v1/item_summary/search?q=shirt&filter=price:[10..50] Filters may also be combined within a single request as illustrated in the sample below which further refines results to return only those shirts available from specific sellers: /buy/browse/v1/item_summary/search?q=shirt&filter=price:[10..50],sellers:&#123;rpseller&#124;bigSal&#125; Note: Refer to Buy API Field Filters for additional information and examples of all supported filters. For implementation help, refer to eBay API documentation at https://developer.ebay.com/api-docs/buy/browse/types/cos:FilterField. |
| `fieldgroups` | <code>string</code> | No | A comma-separated list of values that controls what is returned in the response. The default is MATCHING_ITEMS, which returns the items that match the keyword or category specified. The other values return data that can be used to create histograms or provide additional information. Valid Values: - ASPECT_REFINEMENTS This field group adds the aspectDistributions container to the response. Note: Information returned by ASPECT_REFINEMENTS is category specific. - BUYING_OPTION_REFINEMENTS This field group adds the buyingOptionDistributions container to the response. - CATEGORY_REFINEMENTS This field group adds the categoryDistributions container to the response. - CONDITION_REFINEMENTS This field group adds the conditionDistributions containers, such as NEW, USED, etc., to the response. Within these groups are multiple states of the condition. For example, NEW can be New without tag, New in box, New without box, etc. - EXTENDED This field group adds the following fields to the response: - shortDescription - itemLocation.city - MATCHING_ITEMS (default value) This field group is intended to be used with one or more of the refinement values listed above. This is used to return the specified refinements and all matching items. - FULL This field group returns all refinement containers and all matching items. Default: MATCHING_ITEMS. |
| `offset` | <code>string</code> | No | Specifies the number of items to skip in the result set. This is used with the limit field to control the pagination of the output. For example: - If offset is 0 and limit is 10, the method will retrieve items 1-10 from the list of items returned - If offset is 10 and limit is 10, the method will retrieve items 11-20 from the list of items returned. Note: The value of offset must be either zero or a multiple of the value set in the limit field. An error is returned for invalid offset values. Note: This method can return a maximum of 10,000 items in one results set. Min: 0 Max: 9,999 Default: 0. |
| `'limit` | <code>string</code> | No | The number of items from the result set returned in a single page. Note: If a value is set in the limit field, the value of offset must be either zero or a multiple of the limit value. An error is returned for invalid offset values. Note: This method can return a maximum of 10,000 items in one results set. Min: 1 Max: 200 Default: 50. |
| `categoryIds` | <code>string</code> | No | The category ID is used to limit the results that are returned. This field may pass in one category ID or a comma separated list of IDs as illustrated in the following examples: /buy/browse/v1/item_summary/searchByImage?category_ids=29792 /buy/browse/v1/item_summary/searchByImage?category_ids=267,29792 Note: Currently, you can pass in only one category ID per request. To refine the set of information that is returned, category_ids may be combined with other available filters. Because the list of eBay category IDs is not published and category IDs are not the same across all eBay marketplaces, category IDs may be determined by: - Visiting the Category Changes page - Using the Taxonomy API. Refer to Get Categories for Buy APIs for complete information. - Issuing the following call to retrieve the dominantCategoryId for an item: /buy/browse/v1/item_summary/searchByImage?q= keyword&fieldgroups=ASPECT_REFINEMENTS. |
| `sort` | <code>string</code> | No | Note: This call currently returns results in a best-match order. This query parameter presently has no practical use. For implementation help, refer to eBay API documentation at https://developer.ebay.com/api-docs/buy/browse/types/cos:SortField. |
| `aspectFilter` | <code>string</code> | No | This field lets you filter by item aspects. The aspect name/value pairs and category, which is required, is used to limit the results to specific aspects of the item. For example, in a clothing category one aspect pair would be Color/Red. Note: The category ID must be specified twice: - Once as a URI parameter in the category_ids field - Once as part of the aspect_filter field These two values must be the same. For example, to return items for a woman's red shirt, issue the following request: /buy/browse/v1/item_summary/search?q=shirt&category_ids=15724&aspect_filter=categoryId:15724,Color:&#123;Red&#125; To get a list of the aspect pairs and the category, which is returned in the dominantCategoryId field, set fieldgroups to ASPECT_REFINEMENTS as illustrated here: /buy/browse/v1/item_summary/search?q=shirt&fieldgroups=ASPECT_REFINEMENTS Note: The pipe symbol is used as a delimiter between aspect filter values. If a value contains a pipe symbol (for example, the brand name 'Bed&#124;Stü'), you must enter a backslash before the pipe character to prevent it from being evaluated as a delimiter. The following example illustrates the correct format for entering two brand names as aspect filter values, one of which contains a pipe symbol: /buy/browse/v1/item_summary/search?limit=50&category_ids=3034&filter=buyingOptions:&#123;AUCTION&#124;FIXED_PRICE&#125;&aspect_filter=categoryId:3034,Brand:&#123;Bed\&#124;Stü&#124;Nike&#125; For implementation help, refer to eBay API documentation at https://developer.ebay.com/api-docs/buy/browse/types/gct:AspectFilter. |

**Returns:** `SearchPagedCollection|error`

**Sample code:**

```ballerina
browse:SearchPagedCollection result = check browseClient->searchItemsByImage({contentType: "string"}, {
    image: "string"
});
```

**Sample response:**

```json
{
  "next": "string",
  "total": 1,
  "offset": 1,
  "autoCorrections": {
    "q": "string"
  },
  "prev": "string",
  "warnings": [
    {
      "domain": "string",
      "subdomain": "string",
      "outputRefIds": [
        "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      ]
    }
  ]
}
```

</div>
</details>

#### Item

<details>
<summary>getItem</summary>

<div>

Get item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `itemId` | <code>string</code> | Yes | This path parameter specifies the unique RESTful identifier of the item being retrieved. |
| `headers` | <code>GetItemHeaders</code> | No | Request headers. Optional fields: `xEBAYCMARKETPLACEID`, `acceptLanguage`, `xEBAYCENDUSERCTX`. Defaults to `{}`. |
| `fieldgroups` | <code>string</code> | No | This parameter controls what is returned in the response. If this field is not set, the method returns all the details of the item. Note: Multiple fieldgroups can be set and applied simultaneously. However, COMPACT must be used alone. Otherwise, an error will occur. Valid Values: - PRODUCT This field group adds the product container to the response. - COMPACTThis field group returns only the following fields which let you quickly check if the availability or price of the item has changed, if the item has been revised by the seller, or if an item's top-rated plus status has changed for items you have stored. - itemId - bidCount - currentBidPrice - eligibleForInlineCheckout - estimatedAvailabilities - gtin - immediatePay - itemAffiliateWebURL - itemCreationDate - itemWebUrl - legacyItemId - minimumPriceToBid - price - priorityListing - reservePriceMet - sellerItemRevision - shippingOptions - taxes - topRatedBuyingExperience - uniqueBidderCount For Example: To determine if a stored item's information is current, perform the following: - Pass in the item ID and set fieldgroups to COMPACT. item/v1&#124;4**********8&#124;0?fieldgroups=COMPACT - Do one of the following: - If sellerItemRevision is returned and a revision number for this item has not been stored, record the number and pass in the item ID in the getItem method to retrieve the most recent information. - If the revision number is different from the value you have stored, update the value and pass in the item ID in the getItem method to retrieve the most recent information. - If sellerItemRevision is not returned or has not changed, where needed, update the item information with the information returned in the response. - ADDITIONAL_SELLER_DETAILS This adds the userId field to the response. - CHARITY_DETAILS This adds the the charityTerms container to the response, if applicable. |
| `quantityForShippingEstimate` | <code>string</code> | No | This query parameter sets the item quantity to be used when calculating the shipping estimate information returned in the shippingOptions container of the response. This value must be a positive integer value and should not exceed the quantity available in the listing. This field is not recommended for auction listings, as they will always have a quantity of 1. |

**Returns:** `Item|error`

**Sample code:**

```ballerina
browse:Item result = check browseClient->getItem("3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "seller": {
    "feedbackPercentage": "string",
    "feedbackScore": 1,
    "sellerAccountType": "string"
  },
  "primaryProductReviewRating": {
    "reviewCount": 1,
    "averageRating": "string"
  },
  "inferredEpid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "legacyItemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "quantityLimitPerBuyer": 1,
  "priceDisplayCondition": "string"
}
```

</div>
</details>

<details>
<summary>getItemByLegacyId</summary>

<div>

Get item by legacy ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>GetItemByLegacyIdHeaders</code> | No | Request headers. Optional fields: `xEBAYCMARKETPLACEID`, `acceptLanguage`, `xEBAYCENDUSERCTX`. Defaults to `{}`. |
| `fieldgroups` | <code>string</code> | No | This field controls what is returned in the response. If this field is not set, the method returns all details about the item. Multiple fieldgroups can be set. Valid Values: - PRODUCT This field group adds the product container to the response. - ADDITIONAL_SELLER_DETAILS This field group adds the userId field to the response. - CHARITY_DETAILS This field group adds the the charityTerms container to the response, if applicable. |
| `legacyItemId` | <code>string</code> | Yes | This query parameter is the unique identifier that specifies the item being retrieved. Note: When passing in the ID for a multi-variation listing, you must also use the legacy_variation_id field and pass in the ID of the specific item variation. If not, all variation within the multi-SKU listing will be retrieved. The following is an example of using the value of the ItemID field for a specific item to get the RESTful itemId value. browse/v1/item/get_item_by_legacy_id?legacy_item_id=1**********9. |
| `legacyVariationSku` | <code>string</code> | No | This query parameter specifies the legacy SKU of an item. SKUs are the unique identifiers of an item created by the seller. The following is an example of using the value of the ItemID and SKU fields to get the RESTful itemId value. browse/v1/item/get_item_by_legacy_id?legacy_item_id=1**********9&legacy_variation_sku=V**********M Important! A legacy_item_id value must always be passed in when specifying a legacy_variation_sku value. |
| `legacyVariationId` | <code>string</code> | No | This query parameter specifies the legacy item ID of a specific item in a multi-variation listing, such as that for the red shirt size L item. Important! A legacy_item_id value must always be passed in when specifying a legacy_variation_id value. |
| `quantityForShippingEstimate` | <code>string</code> | No | This query parameter sets the item quantity to be used when calculating the shipping estimate information returned in the shippingOptions container of the response. This value must be a positive integer value and should not exceed the quantity available in the listing. This field is not recommended for auction listings, as they will always have a quantity of 1. |

**Returns:** `Item|error`

**Sample code:**

```ballerina
browse:Item result = check browseClient->getItemByLegacyId(legacyItemId = "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "seller": {
    "feedbackPercentage": "string",
    "feedbackScore": 1,
    "sellerAccountType": "string"
  },
  "primaryProductReviewRating": {
    "reviewCount": 1,
    "averageRating": "string"
  },
  "inferredEpid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "legacyItemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "quantityLimitPerBuyer": 1,
  "priceDisplayCondition": "string"
}
```

</div>
</details>

<details>
<summary>getItems</summary>

<div>

Get multiple items.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>GetItemsHeaders</code> | No | Request headers. Optional fields: `xEBAYCMARKETPLACEID`, `acceptLanguage`, `xEBAYCENDUSERCTX`. Defaults to `{}`. |
| `itemGroupIds` | <code>string</code> | No | A comma separated list of the unique identifiers of the item groups being retrieved (maximum 10). Note: In any given request, either item_ids or item_group_ids can be retrieved. Attempting to retrieve both will result in an error. RESTful Group Item ID Format: ############ For example: 3**********9. |
| `itemIds` | <code>string</code> | No | A comma separated list of the unique identifiers of the items to retrieve (maximum 20). Note: In any given request, either item_ids or item_group_ids can be retrieved. Attempting to retrieve both will result in an error. RESTful Item ID Format: v1&#124;#&#124;# For a single SKU listing, pass in the item ID: v1&#124;2**********2&#124;0 For a multi-SKU listing, pass in the identifier of the variation: v1&#124;1**********2&#124;4**********2 For more information about item IDs for RESTful APIs, refer to Item ID legacy API compatibility overview in the Buying Integration Guide. |
| `quantityForShippingEstimate` | <code>string</code> | No | This query parameter sets the item quantity to be used when calculating the shipping estimate information returned in the shippingOptions container of the response. This value must be a positive integer value and should not exceed the quantity available in the listing. This field is not recommended for auction listings, as they will always have a quantity of 1. |

**Returns:** `Items|error`

**Sample code:**

```ballerina
browse:Items result = check browseClient->getItems();
```

**Sample response:**

```json
{
  "total": 1,
  "warnings": [
    {
      "domain": "string",
      "subdomain": "string",
      "outputRefIds": [
        "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      ]
    }
  ],
  "items": [
    {
      "inferredEpid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "legacyItemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "quantityLimitPerBuyer": 1
    }
  ]
}
```

</div>
</details>

<details>
<summary>getItemsByItemGroup</summary>

<div>

Get items by item group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>GetItemsByItemGroupHeaders</code> | No | Request headers. Optional fields: `xEBAYCMARKETPLACEID`, `acceptLanguage`, `xEBAYCENDUSERCTX`. Defaults to `{}`. |
| `fieldgroups` | <code>string</code> | No | This field controls what is returned in the response. If this field is not set, the method returns all details about the item. Valid Values: ADDITIONAL_SELLER_DETAILS - This field group adds the userId field to the response. CHARITY_DETAILS - This field group adds the the charityTerms container to the response, if applicable. |
| `itemGroupId` | <code>string</code> | Yes | This query parameter specifies the unique identifier of an item group for which information is to be returned. An item group is an item that has various aspect differences, such as color, size, storage capacity, etc. This ID is returned in the itemGroupHref field of the search and getItem methods. For Example: https://api.ebay.com/buy/browse/v1/item/get_items_by_item_group?item_group_id=3**********6. |
| `quantityForShippingEstimate` | <code>string</code> | No | This query parameter sets the item quantity to be used when calculating the shipping estimate information returned in the shippingOptions container of the response. This value must be a positive integer value and should not exceed the quantity available in the listing. This field is not recommended for auction listings, as they will always have a quantity of 1. |

**Returns:** `ItemGroup|error`

**Sample code:**

```ballerina
browse:ItemGroup result = check browseClient->getItemsByItemGroup(itemGroupId = "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "commonDescriptions": [
    {
      "itemIds": [
        "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      ],
      "description": "Sample description"
    }
  ],
  "warnings": [
    {
      "domain": "string",
      "subdomain": "string",
      "outputRefIds": [
        "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      ]
    }
  ],
  "items": [
    {
      "inferredEpid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "legacyItemId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "quantityLimitPerBuyer": 1
    }
  ]
}
```

</div>
</details>

<details>
<summary>checkCompatibility</summary>

<div>

Check item compatibility.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `itemId` | <code>string</code> | Yes | This path parameter specifies the unique RESTful identifier of an item (such as the park you want to check). |
| `headers` | <code>CheckCompatibilityHeaders</code> | Yes | Request headers, including the required `contentType`. Optional: `xEBAYCMARKETPLACEID`, `acceptLanguage`. |
| `payload` | <code>CompatibilityPayload</code> | Yes | Product compatibility details to check against the item. |

**Returns:** `CompatibilityResponse|error`

**Sample code:**

```ballerina
browse:CompatibilityResponse result = check browseClient->checkCompatibility("3fa85f64-5717-4562-b3fc-2c963f66afa6", {contentType: "string"}, {
    compatibilityProperties: [{
        name: "Sample name",
        value: "string"
    }]
});
```

**Sample response:**

```json
{
  "compatibilityStatus": "string",
  "warnings": [
    {
      "domain": "string",
      "subdomain": "string",
      "outputRefIds": [
        "3fa85f64-5717-4562-b3fc-2c963f66afa6"
      ]
    }
  ]
}
```

</div>
</details>
