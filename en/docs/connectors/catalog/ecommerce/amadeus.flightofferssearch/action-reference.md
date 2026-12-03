---
connector: true
connector_name: "amadeus.flightofferssearch"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Amadeus Flight Offers Search connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Searches for and prices flight offers with the Amadeus Flight Offers Search API. |

---

## Client

Searches for and prices flight offers with the Amadeus Flight Offers Search API.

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
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding on the client side; `nil` values are treated as optional and absent fields are handled as `nilable` types |

**OAuth2ClientCredentialsGrantConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `clientId` | <code>string</code> | Required | The client ID for OAuth2 authentication |
| `clientSecret` | <code>string</code> | Required | The client secret for OAuth2 authentication |
| `tokenUrl` | <code>string</code> | <code>"https://test.api.amadeus.com/v1/security/oauth2/token"</code> | The token endpoint URL used to obtain access tokens |

### Initializing the client

```ballerina
import ballerinax/amadeus.flightofferssearch;

flightofferssearch:ConnectionConfig config = {
    auth: {
        clientId: "<clientId>",
        clientSecret: "<clientSecret>"
    }
};
flightofferssearch:Client client = check new (config);
```

### Operations

#### Flight Offer Operations

<details>
<summary>getFlightOffers</summary>

<div>

Return list of Flight Offers based on searching criteria.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `originLocationCode` | <code>string</code> | Yes | City/airport IATA code from which the traveler will depart, e.g. `BOS` for Boston |
| `destinationLocationCode` | <code>string</code> | Yes | City/airport IATA code to which the traveler is going, e.g. `PAR` for Paris |
| `departureDate` | <code>string</code> | Yes | The date on which the traveler will depart from the origin, in ISO 8601 YYYY-MM-DD format, e.g. `2017-12-25` |
| `adults` | <code>int</code> | No | The number of adult travelers (age 12 or older on date of departure); total seated travelers cannot exceed 9. Default: `1` |
| `children` | <code>int</code> | No | The number of child travelers (older than 2 and younger than 12 on date of departure); total seated travelers cannot exceed 9 |
| `infants` | <code>int</code> | No | The number of infant travelers (age 2 or younger on date of departure); cannot exceed the number of adults |
| `travelClass` | <code>"ECONOMY"&#124;"PREMIUM_ECONOMY"&#124;"BUSINESS"&#124;"FIRST"</code> | No | Most of the flight time should be spent in a cabin of this quality or higher |
| `includedAirlineCodes` | <code>string</code> | No | Comma-separated IATA airline codes to include; cannot be combined with `excludedAirlineCodes` |
| `excludedAirlineCodes` | <code>string</code> | No | Comma-separated IATA airline codes to exclude; cannot be combined with `includedAirlineCodes` |
| `nonStop` | <code>boolean</code> | No | If `true`, find only non-stop flights. Default: `false` |
| `currencyCode` | <code>string</code> | No | The preferred currency for the flight offers in ISO 4217 format, e.g. `EUR` |
| `maxPrice` | <code>int</code> | No | Maximum price per traveler; must be a positive number with no decimals |
| `max` | <code>int</code> | No | Maximum number of flight offers to return; must be at least 1. Default: `250` |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to be sent with the request |

**Returns:** `FlightOffersResponse|error`

**Sample code:**

```ballerina
flightofferssearch:FlightOffersResponse response = check client->getFlightOffers(
    originLocationCode = "SYD",
    destinationLocationCode = "BKK",
    departureDate = "2024-11-01",
    adults = 1,
    currencyCode = "EUR",
    max = 20
);
```

**Sample response:**

```json
{
  "meta": {
    "count": 1,
    "links": {
      "self": "https://test.api.amadeus.com/v2/shopping/flight-offers?originLocationCode=SYD&destinationLocationCode=BKK&departureDate=2024-11-01&adults=1"
    }
  },
  "data": [
    {
      "type": "flight-offer",
      "id": "1",
      "source": "GDS",
      "instantTicketingRequired": false,
      "nonHomogeneous": false,
      "oneWay": false,
      "lastTicketingDate": "2024-10-31",
      "numberOfBookableSeats": 9,
      "itineraries": [
        {
          "duration": "PT9H10M",
          "segments": [
            {
              "departure": {
                "iataCode": "SYD",
                "terminal": "1",
                "at": "2024-11-01T11:35:00"
              },
              "arrival": {
                "iataCode": "BKK",
                "terminal": "S",
                "at": "2024-11-01T17:15:00"
              },
              "carrierCode": "TG",
              "number": "475",
              "id": "1",
              "numberOfStops": 0
            }
          ]
        }
      ],
      "price": {
        "currency": "EUR",
        "total": "561.95",
        "base": "465.00",
        "fees": [
          {
            "amount": "0.00",
            "type": "SUPPLIER"
          }
        ],
        "taxes": [
          {
            "amount": "96.95",
            "code": "YQ"
          }
        ]
      },
      "pricingOptions": {
        "fareType": ["PUBLISHED"],
        "includedCheckedBagsOnly": true
      },
      "validatingAirlineCodes": ["TG"],
      "travelerPricings": [
        {
          "travelerId": "1",
          "fareOption": "STANDARD",
          "travelerType": "ADULT",
          "price": {
            "currency": "EUR",
            "total": "561.95",
            "base": "465.00"
          },
          "fareDetailsBySegment": [
            {
              "segmentId": "1",
              "cabin": "ECONOMY",
              "fareBasis": "YBSOW",
              "class": "Y",
              "includedCheckedBags": {
                "quantity": 1
              }
            }
          ]
        }
      ]
    }
  ],
  "dictionaries": {
    "locations": {
      "SYD": { "cityCode": "SYD", "countryCode": "AU" },
      "BKK": { "cityCode": "BKK", "countryCode": "TH" }
    },
    "aircraft": {
      "744": "BOEING 747-400"
    },
    "currencies": {
      "EUR": "EURO"
    },
    "carriers": {
      "TG": "THAI AIRWAYS INTERNATIONAL"
    }
  }
}
```

</div>
</details>

<details>
<summary>searchFlightOffers</summary>

<div>

Return list of Flight Offers based on posted searching criteria, supporting complex multi-city itineraries by accepting a full structured search request body.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>GetFlightOffersQuery</code> | Yes | List of criteria to retrieve a list of flight offers, including origin-destination pairs, traveler details, sources, and optional search criteria |
| `headers` | <code>SearchFlightOffersHeaders</code> | No | Headers to be sent with the request; defaults to `X-HTTP-Method-Override: GET` |

**GetFlightOffersQuery fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `sources` | <code>FlightOfferSource[]</code> | Yes | Allowed sources to call; currently supports `"GDS"` |
| `originDestinations` | <code>OriginDestination[]</code> | Yes | Ordered list of origin-destination pairs (1 to 6) describing the journey |
| `travelers` | <code>ExtendedTravelerInfo[]</code> | Yes | Travelers in the trip; maximum 18 total, maximum 9 older than 2 years |
| `currencyCode` | <code>string</code> | No | The ISO 4217 currency code for returned prices |
| `searchCriteria` | <code>SearchCriteria</code> | No | Additional search criteria, such as maximum number of flight offers |

**Returns:** `FlightOffersSearchResponse|error`

**Sample code:**

```ballerina
flightofferssearch:GetFlightOffersQuery query = {
    currencyCode: "EUR",
    originDestinations: [
        {id: "1", originLocationCode: "JFK", destinationLocationCode: "CDG", departureDateTimeRange: {date: "2024-11-01"}},
        {id: "2", originLocationCode: "CDG", destinationLocationCode: "NRT", departureDateTimeRange: {date: "2024-11-05"}},
        {id: "3", originLocationCode: "NRT", destinationLocationCode: "JFK", departureDateTimeRange: {date: "2024-11-10"}}
    ],
    travelers: [{id: "1", travelerType: "ADULT"}],
    sources: ["GDS"],
    searchCriteria: {maxFlightOffers: 5}
};
flightofferssearch:FlightOffersSearchResponse response = check client->searchFlightOffers(query);
```

**Sample response:**

```json
{
  "meta": {
    "count": 1,
    "oneWayCombinations": []
  },
  "data": [
    {
      "type": "flight-offer",
      "id": "1",
      "source": "GDS",
      "instantTicketingRequired": false,
      "nonHomogeneous": false,
      "numberOfBookableSeats": 4,
      "itineraries": [
        {
          "duration": "PT7H15M",
          "segments": [
            {
              "departure": {
                "iataCode": "JFK",
                "terminal": "1",
                "at": "2024-11-01T18:00:00"
              },
              "arrival": {
                "iataCode": "CDG",
                "terminal": "2E",
                "at": "2024-11-02T07:15:00"
              },
              "carrierCode": "AF",
              "number": "11",
              "id": "1",
              "numberOfStops": 0
            }
          ]
        },
        {
          "duration": "PT11H50M",
          "segments": [
            {
              "departure": {
                "iataCode": "CDG",
                "terminal": "2E",
                "at": "2024-11-05T13:30:00"
              },
              "arrival": {
                "iataCode": "NRT",
                "terminal": "1",
                "at": "2024-11-06T08:20:00"
              },
              "carrierCode": "AF",
              "number": "274",
              "id": "2",
              "numberOfStops": 0
            }
          ]
        },
        {
          "duration": "PT13H05M",
          "segments": [
            {
              "departure": {
                "iataCode": "NRT",
                "terminal": "2",
                "at": "2024-11-10T11:00:00"
              },
              "arrival": {
                "iataCode": "JFK",
                "terminal": "1",
                "at": "2024-11-10T10:05:00"
              },
              "carrierCode": "JL",
              "number": "5",
              "id": "3",
              "numberOfStops": 0
            }
          ]
        }
      ],
      "price": {
        "currency": "EUR",
        "total": "2847.30",
        "base": "2300.00",
        "fees": [
          {
            "amount": "0.00",
            "type": "SUPPLIER"
          }
        ]
      },
      "pricingOptions": {
        "fareType": ["PUBLISHED"],
        "includedCheckedBagsOnly": true
      },
      "validatingAirlineCodes": ["AF"],
      "travelerPricings": [
        {
          "travelerId": "1",
          "fareOption": "STANDARD",
          "travelerType": "ADULT",
          "price": {
            "currency": "EUR",
            "total": "2847.30",
            "base": "2300.00"
          },
          "fareDetailsBySegment": [
            {
              "segmentId": "1",
              "cabin": "ECONOMY",
              "fareBasis": "YOW",
              "class": "Y",
              "includedCheckedBags": { "quantity": 1 }
            },
            {
              "segmentId": "2",
              "cabin": "ECONOMY",
              "fareBasis": "YOW",
              "class": "Y",
              "includedCheckedBags": { "quantity": 1 }
            },
            {
              "segmentId": "3",
              "cabin": "ECONOMY",
              "fareBasis": "YOW",
              "class": "Y",
              "includedCheckedBags": { "quantity": 1 }
            }
          ]
        }
      ]
    }
  ],
  "dictionaries": {
    "locations": {
      "JFK": { "cityCode": "NYC", "countryCode": "US" },
      "CDG": { "cityCode": "PAR", "countryCode": "FR" },
      "NRT": { "cityCode": "TYO", "countryCode": "JP" }
    },
    "aircraft": {
      "77W": "BOEING 777-300ER"
    },
    "currencies": {
      "EUR": "EURO"
    },
    "carriers": {
      "AF": "AIR FRANCE",
      "JL": "JAPAN AIRLINES"
    }
  }
}
```

</div>
</details>