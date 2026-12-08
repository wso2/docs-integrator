---
connector: true
connector_name: "cloudmersive.validate"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Cloudmersive Validate connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Validate and enrich emails, phone numbers, addresses, domains, URLs, IP addresses, VAT numbers, and names; detect SQL injection, XSS, XXE, and SSRF threats in user input |

---

## Client

The `Client` provides access to all Cloudmersive Validation API operations, covering address, domain, URL, email, IP, name, phone, and VAT validation, security threat detection, lead enrichment, date/time parsing, and user agent analysis.

### Configuration

**ApiKeysConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `apikey` | <code>string</code> | Required | API Key Authentication |

**ConnectionConfig**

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
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding on the client side; `nil` values are treated as optional and absent fields as `nilable` types |

### Initializing the client

```ballerina
import ballerinax/cloudmersive.validate;

validate:ApiKeysConfig config = {
    apikey: "<API_KEY>"
};
validate:Client client = check new (config);
```

### Operations

#### Address Validation and Geocoding

<details>
<summary>parseAddress</summary>

<div>

**Deprecated.** Parse an unstructured input text string into an international, formatted address. This operation is deprecated; use `validateAddress` or `normalizeAddress` instead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ParseAddressRequest</code> | Yes | Input parse request |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `ParseAddressResponse|error`

**Sample code:**

```ballerina
ParseAddressResponse result = check client->parseAddress({
    addressString: "1600 Pennsylvania Ave NW, Washington, DC 20500"
});
```

**Sample response:**

```json
{
  "Building": null,
  "StateOrProvince": "DC",
  "StreetNumber": "1600",
  "Street": "Pennsylvania Ave NW",
  "PostalCode": "20500",
  "CountryFullName": "United States",
  "City": "Washington",
  "ISOTwoLetterCode": "US",
  "Successful": true
}
```

</div>
</details>

<details>
<summary>validateAddress</summary>

<div>

Validate a street address by checking the street address, city, state/province, postal code, and country against known address data, returning validation status and geocoordinates.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ValidateAddressRequest</code> | Yes | Input parse request |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `ValidateAddressResponse|error`

**Sample code:**

```ballerina
ValidateAddressResponse result = check client->validateAddress({
    streetAddress: "2950 Buskirk Ave.",
    city: "Walnut Creek",
    stateOrProvince: "CA",
    postalCode: "94597",
    countryFullName: "United States"
});
```

**Sample response:**

```json
{
  "ValidAddress": true,
  "Latitude": 37.9032,
  "Longitude": -122.0637
}
```

</div>
</details>

<details>
<summary>normalizeAddress</summary>

<div>

Normalize a street address by validating and reformatting it into a standard structured form, returning the parsed components and geocoordinates.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ValidateAddressRequest</code> | Yes | Input parse request |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `NormalizeAddressResponse|error`

**Sample code:**

```ballerina
NormalizeAddressResponse result = check client->normalizeAddress({
    streetAddress: "2950 Buskirk Ave.",
    city: "Walnut Creek",
    stateOrProvince: "CA",
    postalCode: "94597",
    countryFullName: "United States"
});
```

**Sample response:**

```json
{
  "ValidAddress": true,
  "Building": null,
  "StateOrProvince": "CA",
  "StreetNumber": "2950",
  "Street": "Buskirk Ave.",
  "PostalCode": "94597",
  "CountryFullName": "United States",
  "Latitude": 37.9032,
  "City": "Walnut Creek",
  "ISOTwoLetterCode": "US",
  "Longitude": -122.0637
}
```

</div>
</details>

<details>
<summary>validateCity</summary>

<div>

Validate a city and state/province combination for a given country and retrieve geographic location information including the centroid latitude and longitude.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ValidateCityRequest</code> | Yes | Input parse request |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `ValidateCityResponse|error`

**Sample code:**

```ballerina
ValidateCityResponse result = check client->validateCity({
    city: "Walnut Creek",
    stateOrProvince: "CA",
    countryFullName: "United States"
});
```

**Sample response:**

```json
{
  "StateOrProvince": "California",
  "ValidCity": true,
  "Latitude": 37.9032,
  "City": "Walnut Creek",
  "Longitude": -122.0637
}
```

</div>
</details>

<details>
<summary>validateState</summary>

<div>

Validate a state or province name or abbreviation for a given country and retrieve location information including the centroid latitude and longitude.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ValidateStateRequest</code> | Yes | Input parse request |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `ValidateStateResponse|error`

**Sample code:**

```ballerina
ValidateStateResponse result = check client->validateState({
    stateOrProvince: "CA",
    countryFullName: "United States"
});
```

**Sample response:**

```json
{
  "ValidState": true,
  "StateOrProvince": "California",
  "Latitude": 37.1842,
  "Longitude": -119.4696
}
```

</div>
</details>

<details>
<summary>validatePostalCode</summary>

<div>

Validate a postal code or zip code for a given country and retrieve the corresponding city, state/province, and centroid coordinates.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ValidatePostalCodeRequest</code> | Yes | Input parse request |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `ValidatePostalCodeResponse|error`

**Sample code:**

```ballerina
ValidatePostalCodeResponse result = check client->validatePostalCode({
    postalCode: "94597",
    countryFullName: "United States"
});
```

**Sample response:**

```json
{
  "StateOrProvince": "California",
  "Latitude": 37.9033,
  "City": "Walnut Creek",
  "Longitude": -122.0693,
  "ValidPostalCode": true
}
```

</div>
</details>

<details>
<summary>geocodeAddress</summary>

<div>

Geocode a street address into latitude and longitude coordinates.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ValidateAddressRequest</code> | Yes | Input parse request |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `ValidateAddressResponse|error`

**Sample code:**

```ballerina
ValidateAddressResponse result = check client->geocodeAddress({
    streetAddress: "1600 Pennsylvania Ave NW",
    city: "Washington",
    stateOrProvince: "DC",
    postalCode: "20500",
    countryFullName: "United States"
});
```

**Sample response:**

```json
{
  "ValidAddress": true,
  "Latitude": 38.8977,
  "Longitude": -77.0366
}
```

</div>
</details>

<details>
<summary>reverseGeocodeAddress</summary>

<div>

Reverse geocode a latitude and longitude coordinate pair into a street address.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ReverseGeocodeAddressRequest</code> | Yes | Input reverse geocoding request |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `ReverseGeocodeAddressResponse|error`

**Sample code:**

```ballerina
ReverseGeocodeAddressResponse result = check client->reverseGeocodeAddress({
    latitude: 38.8977,
    longitude: -77.0366
});
```

**Sample response:**

```json
{
  "StreetAddress": "1600 Pennsylvania Ave NW",
  "StateOrProvince": "DC",
  "PostalCode": "20500",
  "CountryFullName": "United States",
  "City": "Washington",
  "CountryCode": "USA",
  "Successful": true
}
```

</div>
</details>

#### Country and Timezone Operations

<details>
<summary>validateCountry</summary>

<div>

Validate and normalize country information from a raw country input (two-letter code, three-letter code, or country name) and return ISO 3166-1 codes, currency, timezones, region, and EU membership status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ValidateCountryRequest</code> | Yes | Input request |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `ValidateCountryResponse|error`

**Sample code:**

```ballerina
ValidateCountryResponse result = check client->validateCountry({
    rawCountryInput: "US"
});
```

**Sample response:**

```json
{
  "Subregion": "NorthernAmerica",
  "FIPSTwoLetterCode": "US",
  "Timezones": [
    {"Name": "America/New_York", "BaseUTCOffset": "-05:00:00", "Now": "2024-01-15T10:30:00"}
  ],
  "ISOCurrencyCode": "USD",
  "CurrencyEnglishName": "United States Dollar",
  "CountryFullName": "United States",
  "Region": "Americas",
  "ThreeLetterCode": "USA",
  "ISOTwoLetterCode": "US",
  "Successful": true,
  "IsEuropeanUnionMember": false,
  "CurrencySymbol": "$"
}
```

</div>
</details>

<details>
<summary>listCountries</summary>

<div>

Retrieve a complete list of ISO 3166-1 countries with codes, currency, regional classification, and EU membership status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `CountryListResult|error`

**Sample code:**

```ballerina
CountryListResult result = check client->listCountries();
```

**Sample response:**

```json
{
  "Countries": [
    {
      "Subregion": "NorthernAmerica",
      "ISOCurrencyCode": "USD",
      "CountryName": "United States",
      "CurrencyEnglishName": "United States Dollar",
      "Region": "Americas",
      "ThreeLetterCode": "USA",
      "ISOTwoLetterCode": "US",
      "IsEuropeanUnionMember": false,
      "CurrencySymbol": "$"
    }
  ],
  "Successful": true
}
```

</div>
</details>

<details>
<summary>checkEuMembership</summary>

<div>

Check if a given country is a current member of the European Union and return full country details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ValidateCountryRequest</code> | Yes | Input request |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `ValidateCountryResponse|error`

**Sample code:**

```ballerina
ValidateCountryResponse result = check client->checkEuMembership({
    rawCountryInput: "DE"
});
```

**Sample response:**

```json
{
  "CountryFullName": "Germany",
  "ISOTwoLetterCode": "DE",
  "ThreeLetterCode": "DEU",
  "IsEuropeanUnionMember": true,
  "Successful": true,
  "Region": "Europe",
  "ISOCurrencyCode": "EUR",
  "CurrencyEnglishName": "Euro",
  "CurrencySymbol": "€"
}
```

</div>
</details>

<details>
<summary>getCountryCurrency</summary>

<div>

Retrieve the currency information (ISO 4217 code, English name, and symbol) for a given country.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ValidateCountryRequest</code> | Yes | Input request |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `ValidateCountryResponse|error`

**Sample code:**

```ballerina
ValidateCountryResponse result = check client->getCountryCurrency({
    rawCountryInput: "Japan"
});
```

**Sample response:**

```json
{
  "CountryFullName": "Japan",
  "ISOTwoLetterCode": "JP",
  "ThreeLetterCode": "JPN",
  "ISOCurrencyCode": "JPY",
  "CurrencyEnglishName": "Japanese Yen",
  "CurrencySymbol": "¥",
  "Successful": true
}
```

</div>
</details>

<details>
<summary>getCountryRegion</summary>

<div>

Retrieve the region (continent) and subregion for a given country.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ValidateCountryRequest</code> | Yes | Input request |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `ValidateCountryResponse|error`

**Sample code:**

```ballerina
ValidateCountryResponse result = check client->getCountryRegion({
    rawCountryInput: "AU"
});
```

**Sample response:**

```json
{
  "CountryFullName": "Australia",
  "ISOTwoLetterCode": "AU",
  "ThreeLetterCode": "AUS",
  "Region": "Oceania",
  "Subregion": "AustraliaandNewZealand",
  "Successful": true
}
```

</div>
</details>

<details>
<summary>getTimezones</summary>

<div>

Retrieve the IANA/Olsen time zones for a given country, including UTC offset and current local time in each zone.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>GetTimezonesRequest</code> | Yes | Input request |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `GetTimezonesResponse|error`

**Sample code:**

```ballerina
GetTimezonesResponse result = check client->getTimezones({
    countryCodeOrName: "US"
});
```

**Sample response:**

```json
{
  "FIPSTwoLetterCode": "US",
  "Timezones": [
    {"Name": "America/New_York", "BaseUTCOffset": "-05:00:00", "Now": "2024-01-15T10:30:00"},
    {"Name": "America/Chicago", "BaseUTCOffset": "-06:00:00", "Now": "2024-01-15T09:30:00"},
    {"Name": "America/Los_Angeles", "BaseUTCOffset": "-08:00:00", "Now": "2024-01-15T07:30:00"}
  ],
  "CountryFullName": "United States",
  "ThreeLetterCode": "USA",
  "ISOTwoLetterCode": "US",
  "Successful": true
}
```

</div>
</details>

#### Date and Time Operations

<details>
<summary>getCurrentDateTime</summary>

<div>

Retrieve the current date and time in both GMT and local time zones as of now.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `DateTimeNowResult|error`

**Sample code:**

```ballerina
DateTimeNowResult result = check client->getCurrentDateTime();
```

**Sample response:**

```json
{
  "NowGmt": "2024-01-15T15:30:00Z",
  "Now": "2024-01-15T15:30:00Z",
  "Successful": true
}
```

</div>
</details>

<details>
<summary>getPublicHolidays</summary>

<div>

Retrieve a list of public holidays for a specified country and year, including holiday name, date, type, and whether it is nationwide.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>GetPublicHolidaysRequest</code> | Yes | Input request |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `PublicHolidaysResponse|error`

**Sample code:**

```ballerina
PublicHolidaysResponse result = check client->getPublicHolidays({
    rawCountryInput: "US",
    year: 2024
});
```

**Sample response:**

```json
{
  "PublicHolidays": [
    {
      "HolidayType": "Public",
      "OccurrenceDate": "2024-01-01T00:00:00",
      "Nationwide": true,
      "EnglishName": "New Year's Day",
      "LocalName": "New Year's Day"
    },
    {
      "HolidayType": "Public",
      "OccurrenceDate": "2024-07-04T00:00:00",
      "Nationwide": true,
      "EnglishName": "Independence Day",
      "LocalName": "Independence Day"
    }
  ],
  "Successful": true
}
```

</div>
</details>

<details>
<summary>parseStandardDateTime</summary>

<div>

Parse a standardized date and time string into its component date and time fields, with optional country-specific date formatting.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>DateTimeStandardizedParseRequest</code> | Yes | Input request |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `DateTimeStandardizedParseResponse|error`

**Sample code:**

```ballerina
DateTimeStandardizedParseResponse result = check client->parseStandardDateTime({
    rawDateTimeInput: "2024-01-15T10:30:00",
    countryCode: "US"
});
```

**Sample response:**

```json
{
  "Month": 1,
  "DayOfWeek": "Monday",
  "Year": 2024,
  "Minute": 30,
  "Second": 0,
  "Hour": 10,
  "ParsedDateResult": "2024-01-15T10:30:00",
  "Successful": true,
  "Day": 15
}
```

</div>
</details>

<details>
<summary>parseNaturalLanguageDateTime</summary>

<div>

Parse a free-form natural language date and time string (e.g. "next Monday at 3pm") into structured date and time components.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>DateTimeNaturalLanguageParseRequest</code> | Yes | Input request |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `DateTimeStandardizedParseResponse|error`

**Sample code:**

```ballerina
DateTimeStandardizedParseResponse result = check client->parseNaturalLanguageDateTime({
    rawDateTimeInput: "January 15 2024 at 10:30 AM"
});
```

**Sample response:**

```json
{
  "Month": 1,
  "DayOfWeek": "Monday",
  "Year": 2024,
  "Minute": 30,
  "Second": 0,
  "Hour": 10,
  "ParsedDateResult": "2024-01-15T10:30:00",
  "Successful": true,
  "Day": 15
}
```

</div>
</details>

#### Domain and URL Validation

<details>
<summary>validateDomain</summary>

<div>

Validate a domain name to check whether it is real and reachable.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | Domain name to check, e.g. `"cloudmersive.com"`. Must be enclosed in double-quotes as a JSON string |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `CheckResponse|error`

**Sample code:**

```ballerina
CheckResponse result = check client->validateDomain("\"cloudmersive.com\"");
```

**Sample response:**

```json
{
  "ValidDomain": true
}
```

</div>
</details>

<details>
<summary>getDomainQualityScore</summary>

<div>

Assess the quality score of a domain name on a scale from 0.0 (lowest quality) to 10.0 (highest quality).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | Domain name to check, e.g. `"cloudmersive.com"` |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `DomainQualityResponse|error`

**Sample code:**

```ballerina
DomainQualityResponse result = check client->getDomainQualityScore("\"cloudmersive.com\"");
```

**Sample response:**

```json
{
  "DomainQualityScore": 9.1
}
```

</div>
</details>

<details>
<summary>getDomainWhois</summary>

<div>

Perform a WHOIS lookup on a domain name and return registrant contact information, registration date, and raw WHOIS text.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | Domain name to check, e.g. `"cloudmersive.com"`. Must be enclosed in double-quotes as a JSON string |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `WhoisResponse|error`

**Sample code:**

```ballerina
WhoisResponse result = check client->getDomainWhois("\"cloudmersive.com\"");
```

**Sample response:**

```json
{
  "WhoisServer": "whois.iana.org",
  "CreatedDt": "2015-03-10T00:00:00",
  "ValidDomain": true,
  "RegistrantName": "Cloudmersive Inc.",
  "RegistrantEmail": "admin@cloudmersive.com",
  "RegistrantCountry": "United States",
  "RegistrantOrganization": "Cloudmersive Inc.",
  "RawTextRecord": "Domain Name: cloudmersive.com\nCreated: 2015-03-10"
}
```

</div>
</details>

<details>
<summary>validateUrlSyntax</summary>

<div>

Validate a URL for syntactic correctness only without checking whether the endpoint is live, and return the well-formed URL and top-level domain name.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ValidateUrlRequestSyntaxOnly</code> | Yes | Input URL information |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `ValidateUrlResponseSyntaxOnly|error`

**Sample code:**

```ballerina
ValidateUrlResponseSyntaxOnly result = check client->validateUrlSyntax({
    uRL: "https://www.cloudmersive.com/validate-api"
});
```

**Sample response:**

```json
{
  "ValidURL": true,
  "TopLevelDomainName": "cloudmersive.com",
  "WellFormedURL": "https://www.cloudmersive.com/validate-api"
}
```

</div>
</details>

<details>
<summary>validateUrl</summary>

<div>

Fully validate a URL by checking its syntax, domain existence, and whether the endpoint is reachable and passes a virus scan.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ValidateUrlRequestFull</code> | Yes | Input URL request |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `ValidateUrlResponseFull|error`

**Sample code:**

```ballerina
ValidateUrlResponseFull result = check client->validateUrl({
    uRL: "https://www.cloudmersive.com"
});
```

**Sample response:**

```json
{
  "ValidURL": true,
  "Valid_Syntax": true,
  "Valid_Endpoint": true,
  "Valid_Domain": true,
  "WellFormedURL": "https://www.cloudmersive.com"
}
```

</div>
</details>

<details>
<summary>getTopLevelDomain</summary>

<div>

Extract the top-level domain name from a URL and return the well-formed URL and validity status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ValidateUrlRequestSyntaxOnly</code> | Yes | Input URL information |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `ValidateUrlResponseSyntaxOnly|error`

**Sample code:**

```ballerina
ValidateUrlResponseSyntaxOnly result = check client->getTopLevelDomain({
    uRL: "https://subdomain.cloudmersive.com/path"
});
```

**Sample response:**

```json
{
  "ValidURL": true,
  "TopLevelDomainName": "cloudmersive.com",
  "WellFormedURL": "https://subdomain.cloudmersive.com/path"
}
```

</div>
</details>

<details>
<summary>checkUrlPhishing</summary>

<div>

Check a URL for known phishing threats and return whether the URL is clean and the type of phishing threat detected, if any.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PhishingCheckRequest</code> | Yes | Input URL request |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `PhishingCheckResponse|error`

**Sample code:**

```ballerina
PhishingCheckResponse result = check client->checkUrlPhishing({uRL: referrerUrl});
```

**Sample response:**

```json
{
  "CleanURL": true,
  "ThreatType": null
}
```

</div>
</details>

<details>
<summary>checkAdminPath</summary>

<div>

Check whether a URL path is a high-risk or vulnerable server administration path (e.g. `/admin/login`).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | URL or relative path to check, e.g. `"/admin/login"`. Must be enclosed in double-quotes as a JSON string |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `IsAdminPathResponse|error`

**Sample code:**

```ballerina
IsAdminPathResponse result = check client->checkAdminPath("\"/admin/login\"");
```

**Sample response:**

```json
{
  "IsAdminPathNode": true,
  "Successful": true
}
```

</div>
</details>

<details>
<summary>checkUrlSafety</summary>

<div>

Check a URL for safety threats including forced downloads, viruses, malware,
and phishing, returning clean status and threat type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UrlSafetyCheckRequestFull</code> | Yes | Input URL request |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `UrlSafetyCheckResponseFull|error`

**Sample code:**

```ballerina
UrlSafetyCheckResponseFull result = check client->checkUrlSafety({
    uRL: "https://www.cloudmersive.com"
});
```

**Sample response:**

```json
{
  "CleanURL": true,
  "ThreatType": null
}
```

</div>
</details>

<details>
<summary>checkUrlSsrf</summary>

<div>

Check a URL for Server-Side Request Forgery (SSRF) threats, optionally blocking specific domains, and return the threat level and clean status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UrlSsrfRequestFull</code> | Yes | Input URL request |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `UrlSsrfResponseFull|error`

**Sample code:**

```ballerina
UrlSsrfResponseFull result = check client->checkUrlSsrf({
    uRL: "https://www.cloudmersive.com",
    blockedDomains: ["internal.company.com"]
});
```

**Sample response:**

```json
{
  "ThreatLevel": "None",
  "CleanURL": true
}
```

</div>
</details>

<details>
<summary>checkUrlSsrfBatch</summary>

<div>

Check multiple URLs for SSRF threats in a single batch request, returning threat level and clean status for each URL in the same order as the input.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UrlSsrfRequestBatch</code> | Yes | Input URL request as a batch of multiple URLs |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `UrlSsrfResponseBatch|error`

**Sample code:**

```ballerina
UrlSsrfResponseBatch result = check client->checkUrlSsrfBatch({
    inputItems: [
        {uRL: "https://www.cloudmersive.com"},
        {uRL: "https://api.example.com"}
    ]
});
```

**Sample response:**

```json
{
  "OutputItems": [
    {"ThreatLevel": "None", "CleanURL": true},
    {"ThreatLevel": "None", "CleanURL": true}
  ]
}
```

</div>
</details>

<details>
<summary>checkUrlHtmlSsrf</summary>

<div>

Check a URL for SSRF threats embedded in HTML content, returning whether the URL is clean and the HTTP response code.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UrlHtmlSsrfRequestFull</code> | Yes | Input URL request |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `UrlHtmlSsrfResponseFull|error`

**Sample code:**

```ballerina
UrlHtmlSsrfResponseFull result = check client->checkUrlHtmlSsrf({
    uRL: "https://www.cloudmersive.com"
});
```

**Sample response:**

```json
{
  "CleanURL": true,
  "HttpResponseCode": 200
}
```

</div>
</details>

#### Email Validation

<details>
<summary>validateEmailSyntax</summary>

<div>

Validate an email address for syntactic correctness only without connecting to any mail server, and return whether the domain uses a free or disposable email provider.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | Email address to validate, e.g. `"support@cloudmersive.com"`. Must be enclosed in double-quotes as a JSON string |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `AddressVerifySyntaxOnlyResponse|error`

**Sample code:**

```ballerina
AddressVerifySyntaxOnlyResponse result = check client->validateEmailSyntax("\"support@cloudmersive.com\"");
```

**Sample response:**

```json
{
  "ValidAddress": true,
  "IsFreeEmailProvider": false,
  "Domain": "cloudmersive.com",
  "IsDisposable": false
}
```

</div>
</details>

<details>
<summary>checkEmailServers</summary>

<div>

Partially validate an email address by checking its syntax and looking up the mail servers (MX records) for the domain, without sending a test message.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | Email address to validate, e.g. `"support@cloudmersive.com"`. Must be enclosed in double-quotes as a JSON string |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `AddressGetServersResponse|error`

**Sample code:**

```ballerina
AddressGetServersResponse result = check client->checkEmailServers("\"support@cloudmersive.com\"");
```

**Sample response:**

```json
{
  "Servers": ["mail1.cloudmersive.com", "mail2.cloudmersive.com"],
  "Success": true
}
```

</div>
</details>

<details>
<summary>validateEmailFully</summary>

<div>

Fully validate an email address by checking its syntax, domain validity, mail server existence, and SMTP deliverability, also flagging disposable and free-provider addresses.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | Email address to validate, e.g. `"support@cloudmersive.com"`. Must be enclosed in double-quotes as a JSON string |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `FullEmailValidationResponse|error`

**Sample code:**

```ballerina
FullEmailValidationResponse result = check client->validateEmailFully(string `"${email}"`);
```

**Sample response:**

```json
{
  "ValidAddress": true,
  "MailServerUsedForValidation": "mail.cloudmersive.com",
  "Valid_Syntax": true,
  "IsCatchallDomain": false,
  "Valid_SMTP": true,
  "Valid_Domain": true,
  "IsFreeEmailProvider": false,
  "Domain": "cloudmersive.com",
  "IsDisposable": false
}
```

</div>
</details>

#### IP Intelligence and Geolocation

<details>
<summary>getIpIntelligence</summary>

<div>

Retrieve comprehensive intelligence about an IP address including geolocation, threat classification, Tor node and bot detection, currency, and EU membership.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | IP address to process, e.g. `"55.55.55.55"`. Must be enclosed in double-quotes as a JSON string |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `IPIntelligenceResponse|error`

**Sample code:**

```ballerina
IPIntelligenceResponse result = check client->getIpIntelligence("\"55.55.55.55\"");
```

**Sample response:**

```json
{
  "CurrencyCode": "USD",
  "IsTorNode": false,
  "RegionArea": "Americas",
  "IsBot": false,
  "IsEU": false,
  "SubregionArea": "NorthernAmerica",
  "IsThreat": false,
  "Location": {
    "RegionCode": "NY",
    "CountryName": "United States",
    "RegionName": "New York",
    "ZipCode": "10001",
    "TimezoneStandardName": "America/New_York",
    "Latitude": 40.7128,
    "City": "New York",
    "CountryCode": "US",
    "Longitude": -74.0059
  },
  "CurrencyName": "United States Dollar"
}
```

</div>
</details>

<details>
<summary>geolocateIp</summary>

<div>

Geolocate an IP address to retrieve its country, region, city, zip code, timezone, and coordinates.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | IP address to geolocate, e.g. `"55.55.55.55"`. Must be enclosed in double-quotes as a JSON string |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `GeolocateResponse|error`

**Sample code:**

```ballerina
GeolocateResponse result = check client->geolocateIp(string `"${clientIp}"`);
```

**Sample response:**

```json
{
  "RegionCode": "NY",
  "CountryName": "United States",
  "RegionName": "New York",
  "ZipCode": "10001",
  "TimezoneStandardName": "America/New_York",
  "Latitude": 40.7128,
  "City": "New York",
  "CountryCode": "US",
  "Longitude": -74.0059
}
```

</div>
</details>

<details>
<summary>geolocateIpToStreetAddress</summary>

<div>

Geolocate an IP address to street address level, returning city, region, country, and postal code information.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | IP address to geolocate, e.g. `"55.55.55.55"`. Must be enclosed in double-quotes as a JSON string |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `GeolocateStreetAddressResponse|error`

**Sample code:**

```ballerina
GeolocateStreetAddressResponse result = check client->geolocateIpToStreetAddress("\"55.55.55.55\"");
```

**Sample response:**

```json
{
  "StreetAddress": "123 Main St",
  "CountryName": "United States",
  "RegionName": "New York",
  "ZipCode": "10001",
  "City": "New York",
  "CountryCode": "US"
}
```

</div>
</details>

<details>
<summary>checkIpThreat</summary>

<div>

Check whether an IP address is a known threat, including blocklist, botnet, or web bot classification.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | IP address to check, e.g. `"55.55.55.55"`. Must be enclosed in double-quotes as a JSON string |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `IPThreatResponse|error`

**Sample code:**

```ballerina
IPThreatResponse result = check client->checkIpThreat(string `"${clientIp}"`);
```

**Sample response:**

```json
{
  "ThreatType": null,
  "IsThreat": false
}
```

</div>
</details>

<details>
<summary>checkIpTorNode</summary>

<div>

Check whether an IP address is a known Tor exit node server.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | IP address to check, e.g. `"55.55.55.55"`. Must be enclosed in double-quotes as a JSON string |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `TorNodeResponse|error`

**Sample code:**

```ballerina
TorNodeResponse result = check client->checkIpTorNode("\"55.55.55.55\"");
```

**Sample response:**

```json
{
  "IsTorNode": false
}
```

</div>
</details>

<details>
<summary>checkIpBot</summary>

<div>

Check whether an IP address is classified as a bot or robot client.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | IP address to check, e.g. `"55.55.55.55"`. Must be enclosed in double-quotes as a JSON string |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `BotCheckResponse|error`

**Sample code:**

```ballerina
BotCheckResponse result = check client->checkIpBot("\"55.55.55.55\"");
```

**Sample response:**

```json
{
  "IsBot": false
}
```

</div>
</details>

<details>
<summary>reverseLookupIp</summary>

<div>

Perform a reverse DNS lookup on an IP address to retrieve the associated fully-qualified host name.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | IP address to check, e.g. `"55.55.55.55"`. Must be enclosed in double-quotes as a JSON string |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `IPReverseDNSLookupResponse|error`

**Sample code:**

```ballerina
IPReverseDNSLookupResponse result = check client->reverseLookupIp("\"55.55.55.55\"");
```

**Sample response:**

```json
{
  "Successful": true,
  "HostName": "host.cloudmersive.com"
}
```

</div>
</details>

#### Lead Enrichment

<details>
<summary>enrichLead</summary>

<div>

Enrich an input sales lead by filling in additional fields such as company name, address, VAT number, employee count, and lead type based on known fields provided.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>LeadEnrichmentRequest</code> | Yes | Input lead with known fields set, and unknown fields left blank |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `LeadEnrichmentResponse|error`

**Sample code:**

```ballerina
LeadEnrichmentResponse result = check client->enrichLead({
    contactBusinessEmail: "john.doe@cloudmersive.com",
    companyDomainName: "cloudmersive.com"
});
```

**Sample response:**

```json
{
  "ContactBusinessEmail": "john.doe@cloudmersive.com",
  "CompanyDomainName": "cloudmersive.com",
  "CompanyName": "Cloudmersive Inc.",
  "EmployeeCount": 50,
  "LeadType": "SmallBusiness",
  "Successful": true,
  "CompanyCity": "San Francisco",
  "CompanyStateOrProvince": "CA",
  "CompanyCountryCode": "US",
  "CompanyCountry": "United States",
  "ContactGender": "Male"
}
```

</div>
</details>

<details>
<summary>getCompanyInformation</summary>

<div>

Retrieve company information associated with a given business email address, returning company name, address, size, and lead type classification.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>EmailLead</code> | Yes | Input email address lead |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `LeadEnrichmentResponse|error`

**Sample code:**

```ballerina
LeadEnrichmentResponse result = check client->getCompanyInformation({
    emailAddress: "john.doe@cloudmersive.com"
});
```

**Sample response:**

```json
{
  "ContactBusinessEmail": "john.doe@cloudmersive.com",
  "CompanyDomainName": "cloudmersive.com",
  "CompanyName": "Cloudmersive Inc.",
  "EmployeeCount": 50,
  "LeadType": "SmallBusiness",
  "Successful": true,
  "CompanyCity": "San Francisco",
  "CompanyStateOrProvince": "CA",
  "CompanyCountryCode": "US",
  "CompanyCountry": "United States"
}
```

</div>
</details>

#### Name Validation

<details>
<summary>validateFullName</summary>

<div>

Parse and validate a full name string, extracting title, first name, middle name, last name, suffix, and nickname with individual validation results for first and last name components.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>FullNameValidationRequest</code> | Yes | Validation request information |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `FullNameValidationResponse|error`

**Sample code:**

```ballerina
FullNameValidationResponse result = check client->validateFullName({fullNameString: fullName});
```

**Sample response:**

```json
{
  "Suffix": "Jr.",
  "ValidationResult_LastName": "ValidLastName",
  "FirstName": "John",
  "ValidationResult_FirstName": "ValidFirstName",
  "DisplayName": "Mr. John Michael Smith Jr.",
  "Title": "Mr.",
  "LastName": "Smith",
  "MiddleName": "Michael",
  "NickName": null,
  "Successful": true
}
```

</div>
</details>

<details>
<summary>validateFirstName</summary>

<div>

Validate a first name and return a validation result indicating whether it is a valid known name, a valid unknown name, or contains invalid characters or spam input.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>FirstNameValidationRequest</code> | Yes | Validation request information |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `FirstNameValidationResponse|error`

**Sample code:**

```ballerina
FirstNameValidationResponse result = check client->validateFirstName({
    firstName: "John"
});
```

**Sample response:**

```json
{
  "ValidationResult": "ValidFirstName",
  "Successful": true
}
```

</div>
</details>

<details>
<summary>validateLastName</summary>

<div>

Validate a last name (surname) and return a validation result indicating whether it is valid, unknown, or contains invalid characters or spam input.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>LastNameValidationRequest</code> | Yes | Validation request information |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `LastNameValidationResponse|error`

**Sample code:**

```ballerina
LastNameValidationResponse result = check client->validateLastName({
    lastName: "Smith"
});
```

**Sample response:**

```json
{
  "ValidationResult": "ValidLastName",
  "Successful": true
}
```

</div>
</details>

<details>
<summary>getGender</summary>

<div>

Determine the most likely gender (Male, Female, or Neutral) for a given first name, optionally scoped to a specific country.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>GetGenderRequest</code> | Yes | Gender request information |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `GetGenderResponse|error`

**Sample code:**

```ballerina
GetGenderResponse result = check client->getGender({
    firstName: "John",
    countryCode: "US"
});
```

**Sample response:**

```json
{
  "Gender": "Male",
  "Successful": true
}
```

</div>
</details>

<details>
<summary>validateIdentifier</summary>

<div>

Validate a code identifier against configurable rules for allowed characters (whitespace, numbers, hyphens, underscores, periods) and length constraints, returning any validation errors.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ValidateIdentifierRequest</code> | Yes | Identifier validation request information |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `ValidateIdentifierResponse|error`

**Sample code:**

```ballerina
ValidateIdentifierResponse result = check client->validateIdentifier({
    input: "myVariableName",
    allowWhitespace: false,
    allowNumbers: true,
    allowPeriods: false,
    allowUnderscore: true,
    allowHyphens: false,
    minLength: 1,
    maxLength: 50
});
```

**Sample response:**

```json
{
  "ValidIdentifier": true,
  "Error": null
}
```

</div>
</details>

#### Phone Number Validation

<details>
<summary>validatePhoneNumber</summary>

<div>

Validate a phone number and return its international format, E.164 format, national format, country information, and phone number type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PhoneNumberValidateRequest</code> | Yes | Phone number to validate in a PhoneNumberValidateRequest object |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `PhoneNumberValidationResponse|error`

**Sample code:**

```ballerina
PhoneNumberValidationResponse result = check client->validatePhoneNumber({
    phoneNumber: phoneNumber,
    defaultCountryCode: defaultCountryCode
});
```

**Sample response:**

```json
{
  "InternationalFormat": "+18004633339",
  "NationalFormat": "(800) 463-3339",
  "CountryName": "United States",
  "E164Format": "+18004633339",
  "CountryCode": "US",
  "Successful": true,
  "PhoneNumberType": "TollFree",
  "IsValid": true
}
```

</div>
</details>

#### Security Threat Detection

<details>
<summary>checkSqlInjection</summary>

<div>

Check a text input string for SQL injection (SQLI) attack patterns, with configurable detection levels from Normal (low false positives) to High (maximum sensitivity).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | User-facing text input to scan |
| `headers` | <code>CheckSqlInjectionHeaders</code> | No | Optional headers including `detectionLevel` (`"Normal"` or `"High"`; default `"Normal"`) |

**Returns:** `SqlInjectionDetectionResult|error`

**Sample code:**

```ballerina
SqlInjectionDetectionResult result = check client->checkSqlInjection(string `"${submittedText}"`);
```

**Sample response:**

```json
{
  "ContainedSqlInjectionAttack": false,
  "Successful": true,
  "OriginalInput": "hello world"
}
```

</div>
</details>

<details>
<summary>checkSqlInjectionBatch</summary>

<div>

Check multiple text inputs for SQL injection attacks in a single batch request, with configurable detection level, returning results in the same order as the input.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SqlInjectionCheckBatchRequest</code> | Yes | User-facing text input items to scan |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `SqlInjectionCheckBatchResponse|error`

**Sample code:**

```ballerina
SqlInjectionCheckBatchResponse result = check client->checkSqlInjectionBatch({
    requestItems: [
        {inputText: "SELECT * FROM users"},
        {inputText: "hello world"}
    ],
    detectionLevel: "Normal"
});
```

**Sample response:**

```json
{
  "ResultItems": [
    {"ContainedSqlInjectionAttack": true, "Successful": true, "OriginalInput": "SELECT * FROM users"},
    {"ContainedSqlInjectionAttack": false, "Successful": true, "OriginalInput": "hello world"}
  ]
}
```

</div>
</details>

<details>
<summary>checkXss</summary>

<div>

Check a text input for Cross-Site-Scripting (XSS) attack patterns and return whether the input contains XSS scripting along with the original input.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | User-facing text input to scan |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `XssProtectionResult|error`

**Sample code:**

```ballerina
XssProtectionResult result = check client->checkXss("\"<script>alert('xss')</script>\"");
```

**Sample response:**

```json
{
  "NormalizedResult": "",
  "ContainedXss": true,
  "Successful": true,
  "OriginalInput": "<script>alert('xss')</script>"
}
```

</div>
</details>

<details>
<summary>protectXss</summary>

<div>

Protect a text input from XSS attacks by normalizing it (stripping or escaping malicious script content) and return the cleaned output alongside detection status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | User-facing text input to protect |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `XssProtectionResult|error`

**Sample code:**

```ballerina
XssProtectionResult result = check client->protectXss("\"<b>Hello</b><script>alert('xss')</script>\"");
```

**Sample response:**

```json
{
  "NormalizedResult": "<b>Hello</b>",
  "ContainedXss": true,
  "Successful": true,
  "OriginalInput": "<b>Hello</b><script>alert('xss')</script>"
}
```

</div>
</details>

<details>
<summary>checkXssBatch</summary>

<div>

Check and protect multiple text inputs for XSS attacks in a single batch request, returning the normalized (cleaned) results in the same order as the input.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>XssProtectionBatchRequest</code> | Yes | User-facing text input items to scan and protect |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `XssProtectionBatchResponse|error`

**Sample code:**

```ballerina
XssProtectionBatchResponse result = check client->checkXssBatch({
    requestItems: [
        {inputText: "<script>alert('xss')</script>"},
        {inputText: "Safe input text"}
    ]
});
```

**Sample response:**

```json
{
  "ResultItems": [
    {"NormalizedResult": "", "ContainedXss": true, "Successful": true, "OriginalInput": "<script>alert('xss')</script>"},
    {"NormalizedResult": "Safe input text", "ContainedXss": false, "Successful": true, "OriginalInput": "Safe input text"}
  ]
}
```

</div>
</details>

<details>
<summary>checkHtmlSsrf</summary>

<div>

Scan HTML input for Server-Side Request Forgery (SSRF) threats embedded in URLs within the HTML content, with an option to allow `cid:` scheme URLs for email attachments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | User-facing HTML input to scan |
| `headers` | <code>CheckHtmlSsrfHeaders</code> | No | Optional headers including `allowCidScheme` (boolean; set to `true` to allow `cid:` scheme URLs; default `false`) |

**Returns:** `HtmlSsrfDetectionResult|error`

**Sample code:**

```ballerina
HtmlSsrfDetectionResult result = check client->checkHtmlSsrf(
    "\"<html><body><a href='https://safe.com'>Link</a></body></html>\""
);
```

**Sample response:**

```json
{
  "ContainedThreats": false,
  "Successful": true
}
```

</div>
</details>

<details>
<summary>checkXxe</summary>

<div>

Scan text input for XML External Entity (XXE) attack patterns, with options to control Internet-based URL dependencies and specify known safe/unsafe URLs.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string</code> | Yes | User-facing text input to scan for XXE threats |
| `headers` | <code>CheckXxeHeaders</code> | No | Optional headers: `allowInternetUrls` (boolean; default `false`), `knownSafeUrls` (comma-separated list), `knownUnsafeUrls` (comma-separated list) |

**Returns:** `XxeDetectionResult|error`

**Sample code:**

```ballerina
XxeDetectionResult result = check client->checkXxe("\"<?xml version='1.0'?><data>safe content</data>\"");
```

**Sample response:**

```json
{
  "Successful": true,
  "ContainedXxe": false
}
```

</div>
</details>

<details>
<summary>checkXxeBatch</summary>

<div>

Scan multiple text inputs for XXE attack patterns in a single batch request, with per-item configuration for allowed Internet URLs and known safe/unsafe URL lists.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>XxeDetectionBatchRequest</code> | Yes | Batch of text inputs to scan for XXE attacks |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `XxeDetectionBatchResponse|error`

**Sample code:**

```ballerina
XxeDetectionBatchResponse result = check client->checkXxeBatch({
    requestItems: [
        {inputText: "<?xml version='1.0'?><data>safe</data>", allowInternetUrls: false},
        {inputText: "normal text input", allowInternetUrls: false}
    ]
});
```

**Sample response:**

```json
{
  "ResultItems": [
    {"Successful": true, "ContainedXxe": false},
    {"Successful": true, "ContainedXxe": false}
  ]
}
```

</div>
</details>

#### User Agent

<details>
<summary>parseUserAgent</summary>

<div>

Parse an HTTP User-Agent string to identify the browser, browser version, operating system, device type, and whether the request originates from a known robot.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UserAgentValidateRequest</code> | Yes | Input parse request |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `UserAgentValidateResponse|error`

**Sample code:**

```ballerina
UserAgentValidateResponse result = check client->parseUserAgent({
    userAgentString: "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/120.0.0.0 Safari/537.36"
});
```

**Sample response:**

```json
{
  "OperatingSystem": "Windows",
  "DeviceModel": null,
  "BrowserName": "Chrome",
  "IsBot": false,
  "OperatingSystemVersion": "10",
  "DeviceBrandName": "Microsoft",
  "Successful": true,
  "BrowserEngineVersion": "537.36",
  "DeviceType": "DESKTOP",
  "OperatingSystemCPUPlatform": "x64",
  "BotURL": null,
  "BrowserEngineName": "WebKit",
  "BrowserVersion": "120.0.0.0",
  "BotName": null
}
```

</div>
</details>

#### VAT Validation

<details>
<summary>validateVat</summary>

<div>

Validate a VAT number and retrieve the associated business name, address, and country information from the VAT registry.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>VatLookupRequest</code> | Yes | Input VAT code |
| `headers` | `map<string\|string[]>` | No | Additional headers to be sent with the request |

**Returns:** `VatLookupResponse|error`

**Sample code:**

```ballerina
VatLookupResponse result = check client->validateVat({
    vatCode: "CZ25123891"
});
```

**Sample response:**

```json
{
  "BusinessStreetNumber": "1",
  "BusinessCity": "Prague",
  "BusinessName": "Example s.r.o.",
  "BusinessBuilding": null,
  "BusinessStreet": "Wenceslas Square",
  "BusinessPostalCode": "11000",
  "BusinessStateOrProvince": null,
  "CountryCode": "CZ",
  "BusinessCountry": "Czech Republic",
  "VatNumber": "CZ25123891",
  "BusinessAddress": "Wenceslas Square 1, 11000 Prague",
  "IsValid": true
}
```

</div>
</details>