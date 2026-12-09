---
connector: true
connector_name: "interzoid.weatherzip"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Interzoid Weatherzip connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Retrieve current weather conditions for any US zip code using real-time weather data. |

---

## Client

The `Client` connects to the Interzoid Current Weather Zip Code API and retrieves real-time weather conditions for any US zip code.

### Configuration

**`ApiKeysConfig`**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `license` | <code>string</code> | Required | Interzoid API license key supplied as the `license` query parameter |

**`ConnectionConfig`**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | The maximum time to wait (in seconds) for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting `forwarded`/`x-forwarded` header |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Configurations associated with redirection |
| `poolConfig` | <code>http:PoolConfiguration</code> | Optional | Configurations associated with request pooling |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching related configurations |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Specifies the way of handling the `accept-encoding` header |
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
import ballerinax/interzoid.weatherzip;

weatherzip:ApiKeysConfig config = {
    license: "<YOUR_API_KEY>"
};
weatherzip:Client client = check new (config);
```

### Operations

#### Weather Data

<details>
<summary>Retrieve Current Weather by Zip Code</summary>

<div>

Retrieves real-time weather conditions for the specified US zip code, including temperature (Fahrenheit and Celsius), wind speed and direction, relative humidity, visibility, precipitation, wind chill, heat index, and the city and state associated with the zip code. Each response also returns the remaining Interzoid API license credits.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `zip` | <code>string</code> | Yes | The US zip code for which weather data is retrieved |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Headers to be sent with the request |

**Returns:** `WeatherResponse|error`

**Sample code:**

```ballerina
weatherzip:WeatherResponse result = check client->getWeatherByZipCode(zip = "90210");
```

**Sample response:**

```json
{
  "Code": "Success",
  "City": "Beverly Hills",
  "State": "CA",
  "Weather": "Partly Cloudy",
  "TempF": "72",
  "TempC": "22",
  "WindMPH": "8",
  "WindDir": "W",
  "WindChill": "NA",
  "RelativeHumidity": "55",
  "VisibilityMiles": "10",
  "PrecipitationLastHour": "0.00",
  "HeatIndex": "NA",
  "Credits": "98"
}
```

</div>
</details>