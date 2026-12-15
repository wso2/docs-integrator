---
connector: true
connector_name: "cloudmersive.currency"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Cloudmersive Currency connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Retrieve live exchange rates, list supported currencies, and convert prices between currencies |

---

## Client

The `Client` connects to the Cloudmersive Currency API, enabling applications to list supported currencies, retrieve live exchange rates, and convert prices between currencies.

### Configuration

#### ApiKeysConfig

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `apikey` | <code>string</code> | Required | API Key Authentication |

#### ConnectionConfig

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
import ballerinax/cloudmersive.currency;

currency:ApiKeysConfig config = {
    apikey: "<API_KEY>"
};
currency:Client currencyClient = check new (config);
```

### Operations

#### Currency Operations

<details>
<summary>listAvailableCurrencies</summary>

<div>

Get a list of available currencies and corresponding countries supported by the Cloudmersive Currency API.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AvailableCurrencyResponse|error`

**Sample code:**

```ballerina
currency:AvailableCurrencyResponse result = check currencyClient->listAvailableCurrencies();
```

**Sample response:**

```json
{
  "Currencies": [
    {
      "CountryThreeLetterCode": "USA",
      "ISOCurrencyCode": "USD",
      "CountryName": "United States",
      "CurrencyEnglishName": "US Dollar",
      "CurrencySymbol": "$",
      "IsEuropeanUnionMember": false,
      "CountryISOTwoLetterCode": "US"
    },
    {
      "CountryThreeLetterCode": "DEU",
      "ISOCurrencyCode": "EUR",
      "CountryName": "Germany",
      "CurrencyEnglishName": "Euro",
      "CurrencySymbol": "€",
      "IsEuropeanUnionMember": true,
      "CountryISOTwoLetterCode": "DE"
    }
  ]
}
```

</div>
</details>

<details>
<summary>convertCurrency</summary>

<div>

Converts a price from the source currency into the destination currency using live exchange rates and returns the result with the formatted price string, ISO currency code, converted price, and currency symbol.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'source` | <code>string</code> | Yes | Source currency three-digit code (ISO 4217), e.g. USD, EUR, etc |
| `destination` | <code>string</code> | Yes | Destination currency three-digit code (ISO 4217), e.g. USD, EUR, etc |
| `payload` | <code>decimal</code> | Yes | Input price, such as 19.99 in source currency |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `ConvertedCurrencyResult|error`

**Sample code:**

```ballerina
currency:ConvertedCurrencyResult result = check currencyClient->convertCurrency("USD", "EUR", 19.99);
```

**Sample response:**

```json
{
  "FormattedPriceAsString": "€18.45",
  "ISOCurrencyCode": "EUR",
  "ConvertedPrice": 18.45,
  "CurrencySymbol": "€"
}
```

</div>
</details>

<details>
<summary>getExchangeRate</summary>

<div>

Gets the live exchange rate from the source currency into the destination currency as a decimal value.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'source` | <code>string</code> | Yes | Source currency three-digit code (ISO 4217), e.g. USD, EUR, etc |
| `destination` | <code>string</code> | Yes | Destination currency three-digit code (ISO 4217), e.g. USD, EUR, etc |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `ExchangeRateResult|error`

**Sample code:**

```ballerina
currency:ExchangeRateResult result = check currencyClient->getExchangeRate("USD", "EUR");
```

**Sample response:**

```json
{
  "ExchangeRate": 0.9225
}
```

</div>
</details>