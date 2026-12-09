---
connector: true
connector_name: "webscraping.ai"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The WebScraping AI connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Scrape web pages with LLM-powered tools, Chromium JavaScript rendering, rotating proxies, and built-in HTML parsing |

---

## Client

The `Client` connects to the WebScraping.AI API and exposes all scraping, AI, search, structured data, and account management operations through a single interface.

### Configuration

#### ApiKeysConfig

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `apiKey` | <code>string</code> | Required | WebScraping.AI API key supplied as the `api_key` query parameter |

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
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding; `nil` values are treated as optional and absent fields as `nilable` types |

### Initializing the client

```ballerina
import ballerinax/webscraping.ai;

ai:ApiKeysConfig config = {
    apiKey: "<your-api-key>"
};
ai:Client client = check new (config);
```

### Operations

#### Page Retrieval

<details>
<summary>getHtml</summary>

<div>

Retrieves the full HTML of a web page by URL, with optional JavaScript rendering via a headless Chromium browser and rotating proxy selection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers1` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP request headers to send to the WebScraping.AI API |
| `url` | <code>string</code> | Yes | URL of the target page |
| `js` | <code>boolean</code> | No | Execute on-page JavaScript using a headless browser (default: `true`) |
| `timeout` | <code>int</code> | No | Maximum web page retrieval time in ms; values above 25000 are capped (default: `10000`) |
| `jsTimeout` | <code>int</code> | No | Maximum JavaScript rendering time in ms (default: `2000`) |
| `proxy` | <code>"datacenter"&#124;"residential"&#124;"stealth"&#124;"auto"</code> | No | Type of proxy to use (default: `"datacenter"`) |
| `country` | <code>"us"&#124;"gb"&#124;"de"&#124;"it"&#124;"fr"&#124;"ca"&#124;"es"&#124;"ru"&#124;"jp"&#124;"kr"&#124;"in"&#124;"hk"&#124;"tr"</code> | No | Country of the proxy to use (default: `"us"`) |
| `device` | <code>"desktop"&#124;"mobile"&#124;"tablet"</code> | No | Type of device emulation (default: `"desktop"`) |
| `format` | <code>"json"&#124;"text"</code> | No | Response format; `"text"` returns plain HTML, `"json"` wraps in a `result` key (default: `"text"`) |
| `jsScript` | <code>string</code> | No | Custom JavaScript code to execute on the target page |
| `returnScriptResult` | <code>boolean</code> | No | Return the result of `jsScript` execution instead of page HTML (default: `false`) |
| `waitFor` | <code>string</code> | No | CSS selector to wait for before returning the page content |
| `targetPageHeaders` | <code>TargetPageHeaders</code> | No | HTTP headers to pass to the target page |
| `errorOn404` | <code>boolean</code> | No | Return an error on 404 HTTP status on the target page (default: `false`) |
| `errorOnRedirect` | <code>boolean</code> | No | Return an error on redirect on the target page (default: `false`) |
| `customProxy` | <code>string</code> | No | Your own proxy URL in `"http://user:password@host:port"` format |

**Returns:** `string|error`

**Sample code:**

```ballerina
string html = check client->getHtml(url = "https://example.com");
```

**Sample response:**

```html
<!DOCTYPE html><html><head><title>Example Domain</title></head><body><h1>Example Domain</h1><p>This domain is for use in illustrative examples in documents.</p></body></html>
```

</div>
</details>

<details>
<summary>getText</summary>

<div>

Converts a web page to clean Markdown text, with optional JSON or XML output format that includes title, description, and content fields.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers1` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP request headers to send to the WebScraping.AI API |
| `url` | <code>string</code> | Yes | URL of the target page |
| `js` | <code>boolean</code> | No | Execute on-page JavaScript using a headless browser (default: `true`) |
| `timeout` | <code>int</code> | No | Maximum web page retrieval time in ms; values above 25000 are capped (default: `10000`) |
| `jsTimeout` | <code>int</code> | No | Maximum JavaScript rendering time in ms (default: `2000`) |
| `proxy` | <code>"datacenter"&#124;"residential"&#124;"stealth"&#124;"auto"</code> | No | Type of proxy to use (default: `"datacenter"`) |
| `country` | <code>"us"&#124;"gb"&#124;"de"&#124;"it"&#124;"fr"&#124;"ca"&#124;"es"&#124;"ru"&#124;"jp"&#124;"kr"&#124;"in"&#124;"hk"&#124;"tr"</code> | No | Country of the proxy to use (default: `"us"`) |
| `device` | <code>"desktop"&#124;"mobile"&#124;"tablet"</code> | No | Type of device emulation (default: `"desktop"`) |
| `textFormat` | <code>"plain"&#124;"xml"&#124;"json"</code> | No | Format of the text response; `"plain"` returns Markdown, `"json"`/`"xml"` add `title`, `description`, and `content` keys (default: `"plain"`) |
| `returnLinks` | <code>boolean</code> | No | Return links from the page body text; only works with `textFormat=json` (default: `false`) |
| `jsScript` | <code>string</code> | No | Custom JavaScript code to execute on the target page |
| `waitFor` | <code>string</code> | No | CSS selector to wait for before returning the page content |
| `targetPageHeaders` | <code>TargetPageHeaders</code> | No | HTTP headers to pass to the target page |
| `errorOn404` | <code>boolean</code> | No | Return an error on 404 HTTP status on the target page (default: `false`) |
| `errorOnRedirect` | <code>boolean</code> | No | Return an error on redirect on the target page (default: `false`) |
| `customProxy` | <code>string</code> | No | Your own proxy URL in `"http://user:password@host:port"` format |

**Returns:** `string|error`

**Sample code:**

```ballerina
string text = check client->getText(url = "https://example.com");
```

**Sample response:**

```
# Example Domain

This domain is for use in illustrative examples in documents. You may use this
domain in literature without prior coordination or asking for permission.
```

</div>
</details>

#### CSS Area Selection

<details>
<summary>getSelected</summary>

<div>

Returns the inner HTML of the first page element that matches a given CSS selector, with optional JavaScript rendering.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers1` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP request headers to send to the WebScraping.AI API |
| `url` | <code>string</code> | Yes | URL of the target page |
| `selector` | <code>string</code> | No | CSS selector of the page area to return; the inner HTML of the first matching element is returned |
| `js` | <code>boolean</code> | No | Execute on-page JavaScript using a headless browser (default: `true`) |
| `timeout` | <code>int</code> | No | Maximum web page retrieval time in ms; values above 25000 are capped (default: `10000`) |
| `jsTimeout` | <code>int</code> | No | Maximum JavaScript rendering time in ms (default: `2000`) |
| `proxy` | <code>"datacenter"&#124;"residential"&#124;"stealth"&#124;"auto"</code> | No | Type of proxy to use (default: `"datacenter"`) |
| `country` | <code>"us"&#124;"gb"&#124;"de"&#124;"it"&#124;"fr"&#124;"ca"&#124;"es"&#124;"ru"&#124;"jp"&#124;"kr"&#124;"in"&#124;"hk"&#124;"tr"</code> | No | Country of the proxy to use (default: `"us"`) |
| `device` | <code>"desktop"&#124;"mobile"&#124;"tablet"</code> | No | Type of device emulation (default: `"desktop"`) |
| `format` | <code>"json"&#124;"text"</code> | No | Response format; `"text"` returns plain HTML/text, `"json"` wraps in a `result` key (default: `"text"`) |
| `jsScript` | <code>string</code> | No | Custom JavaScript code to execute on the target page |
| `waitFor` | <code>string</code> | No | CSS selector to wait for before returning the page content |
| `targetPageHeaders` | <code>TargetPageHeaders</code> | No | HTTP headers to pass to the target page |
| `errorOn404` | <code>boolean</code> | No | Return an error on 404 HTTP status on the target page (default: `false`) |
| `errorOnRedirect` | <code>boolean</code> | No | Return an error on redirect on the target page (default: `false`) |
| `customProxy` | <code>string</code> | No | Your own proxy URL in `"http://user:password@host:port"` format |

**Returns:** `string|error`

**Sample code:**

```ballerina
string area = check client->getSelected(url = "https://example.com", selector = "h1");
```

**Sample response:**

```html
<h1>Example Domain</h1>
```

</div>
</details>

<details>
<summary>getSelectedMultiple</summary>

<div>

Returns the inner HTML of all page elements matching each of the given CSS selectors, with one array of matches per selector in request order.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers1` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP request headers to send to the WebScraping.AI API |
| `url` | <code>string</code> | Yes | URL of the target page |
| `selectors` | <code>string[]</code> | No | Multiple CSS selectors; repeat the parameter once per selector |
| `js` | <code>boolean</code> | No | Execute on-page JavaScript using a headless browser (default: `true`) |
| `timeout` | <code>int</code> | No | Maximum web page retrieval time in ms; values above 25000 are capped (default: `10000`) |
| `jsTimeout` | <code>int</code> | No | Maximum JavaScript rendering time in ms (default: `2000`) |
| `proxy` | <code>"datacenter"&#124;"residential"&#124;"stealth"&#124;"auto"</code> | No | Type of proxy to use (default: `"datacenter"`) |
| `country` | <code>"us"&#124;"gb"&#124;"de"&#124;"it"&#124;"fr"&#124;"ca"&#124;"es"&#124;"ru"&#124;"jp"&#124;"kr"&#124;"in"&#124;"hk"&#124;"tr"</code> | No | Country of the proxy to use (default: `"us"`) |
| `device` | <code>"desktop"&#124;"mobile"&#124;"tablet"</code> | No | Type of device emulation (default: `"desktop"`) |
| `jsScript` | <code>string</code> | No | Custom JavaScript code to execute on the target page |
| `waitFor` | <code>string</code> | No | CSS selector to wait for before returning the page content |
| `targetPageHeaders` | <code>TargetPageHeaders</code> | No | HTTP headers to pass to the target page |
| `errorOn404` | <code>boolean</code> | No | Return an error on 404 HTTP status on the target page (default: `false`) |
| `errorOnRedirect` | <code>boolean</code> | No | Return an error on redirect on the target page (default: `false`) |
| `customProxy` | <code>string</code> | No | Your own proxy URL in `"http://user:password@host:port"` format |

**Returns:** `SelectedAreas|error`

**Sample code:**

```ballerina
ai:SelectedAreas areas = check client->getSelectedMultiple(url = "https://example.com", selectors = ["h1", "p"]);
```

**Sample response:**

```json
[
  ["<h1>Example Domain</h1>"],
  [
    "<p>This domain is for use in illustrative examples in documents.</p>",
    "<p>You may use this domain in literature without prior coordination or asking for permission.</p>"
  ]
]
```

</div>
</details>

#### AI-Powered Operations

<details>
<summary>getAnswer</summary>

<div>

Sends a natural language question about a web page to an LLM and returns the model's answer as a string.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers1` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP request headers to send to the WebScraping.AI API |
| `url` | <code>string</code> | Yes | URL of the target page |
| `question` | <code>string</code> | No | Question or instructions to ask the LLM model about the target page |
| `js` | <code>boolean</code> | No | Execute on-page JavaScript using a headless browser (default: `true`) |
| `timeout` | <code>int</code> | No | Maximum web page retrieval time in ms; values above 25000 are capped (default: `10000`) |
| `jsTimeout` | <code>int</code> | No | Maximum JavaScript rendering time in ms (default: `2000`) |
| `proxy` | <code>"datacenter"&#124;"residential"&#124;"stealth"&#124;"auto"</code> | No | Type of proxy to use (default: `"datacenter"`) |
| `country` | <code>"us"&#124;"gb"&#124;"de"&#124;"it"&#124;"fr"&#124;"ca"&#124;"es"&#124;"ru"&#124;"jp"&#124;"kr"&#124;"in"&#124;"hk"&#124;"tr"</code> | No | Country of the proxy to use (default: `"us"`) |
| `device` | <code>"desktop"&#124;"mobile"&#124;"tablet"</code> | No | Type of device emulation (default: `"desktop"`) |
| `format` | <code>"json"&#124;"text"</code> | No | Response format; `"text"` returns the plain answer, `"json"` wraps it in a `result` key (default: `"text"`) |
| `jsScript` | <code>string</code> | No | Custom JavaScript code to execute on the target page |
| `waitFor` | <code>string</code> | No | CSS selector to wait for before returning the page content |
| `targetPageHeaders` | <code>TargetPageHeaders</code> | No | HTTP headers to pass to the target page |
| `errorOn404` | <code>boolean</code> | No | Return an error on 404 HTTP status on the target page (default: `false`) |
| `errorOnRedirect` | <code>boolean</code> | No | Return an error on redirect on the target page (default: `false`) |
| `customProxy` | <code>string</code> | No | Your own proxy URL in `"http://user:password@host:port"` format |

**Returns:** `string|error`

**Sample code:**

```ballerina
string answer = check client->getAnswer(url = "https://example.com", question = "What is this page about?");
```

**Sample response:**

```
The page is about Example Domain, a domain reserved by IANA for use in illustrative
examples and documentation. It explains that you may use the domain without prior
coordination or permission.
```

</div>
</details>

<details>
<summary>getFields</summary>

<div>

Extracts named structured fields from a web page using LLM-powered intelligence; each field is described by a natural language description supplied in the request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers1` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP request headers to send to the WebScraping.AI API |
| `url` | <code>string</code> | Yes | URL of the target page |
| `fields` | <code>FieldDescriptions</code> | Yes | Object describing fields to extract from the page, keyed by field name with natural language descriptions as values |
| `js` | <code>boolean</code> | No | Execute on-page JavaScript using a headless browser (default: `true`) |
| `timeout` | <code>int</code> | No | Maximum web page retrieval time in ms; values above 25000 are capped (default: `10000`) |
| `jsTimeout` | <code>int</code> | No | Maximum JavaScript rendering time in ms (default: `2000`) |
| `proxy` | <code>"datacenter"&#124;"residential"&#124;"stealth"&#124;"auto"</code> | No | Type of proxy to use (default: `"datacenter"`) |
| `country` | <code>"us"&#124;"gb"&#124;"de"&#124;"it"&#124;"fr"&#124;"ca"&#124;"es"&#124;"ru"&#124;"jp"&#124;"kr"&#124;"in"&#124;"hk"&#124;"tr"</code> | No | Country of the proxy to use (default: `"us"`) |
| `device` | <code>"desktop"&#124;"mobile"&#124;"tablet"</code> | No | Type of device emulation (default: `"desktop"`) |
| `jsScript` | <code>string</code> | No | Custom JavaScript code to execute on the target page |
| `waitFor` | <code>string</code> | No | CSS selector to wait for before returning the page content |
| `targetPageHeaders` | <code>TargetPageHeaders</code> | No | HTTP headers to pass to the target page |
| `errorOn404` | <code>boolean</code> | No | Return an error on 404 HTTP status on the target page (default: `false`) |
| `errorOnRedirect` | <code>boolean</code> | No | Return an error on redirect on the target page (default: `false`) |
| `customProxy` | <code>string</code> | No | Your own proxy URL in `"http://user:password@host:port"` format |

**Returns:** `FieldsResult|error`

**Sample code:**

```ballerina
ai:FieldsResult fields = check client->getFields(
    url = "https://example.com",
    fields = {"title": "Main title of the page", "description": "Brief description of the page purpose"}
);
```

**Sample response:**

```json
{
  "result": {
    "title": "Example Domain",
    "description": "A domain reserved for use in illustrative examples in documents."
  }
}
```

</div>
</details>

#### Search and Structured Data

<details>
<summary>getSerp</summary>

<div>

Retrieves a parsed search engine results page (SERP) for a given query, including organic results, related searches, and pagination information.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP request headers to send to the WebScraping.AI API |
| `q` | <code>string</code> | Yes | Search query |
| `engine` | <code>"google"</code> | No | Search engine to query (default: `"google"`) |
| `hl` | <code>string</code> | No | Two-letter language code for the results (Google `hl` parameter) (default: `"en"`) |
| `gl` | <code>string</code> | No | Two-letter country code for geolocation of the search (Google `gl` parameter) (default: `"us"`) |
| `page` | <code>int</code> | No | Results page number (10 results per page), from 1 to 100 (default: `1`) |

**Returns:** `SerpResult|error`

**Sample code:**

```ballerina
ai:SerpResult serp = check client->getSerp(q = "web scraping api");
```

**Sample response:**

```json
{
  "search_parameters": {
    "q": "web scraping api",
    "engine": "google",
    "hl": "en",
    "gl": "us",
    "page": 1
  },
  "search_information": {
    "query_displayed": "web scraping api",
    "organic_results_state": "Results for exact spelling"
  },
  "organic_results": [
    {
      "position": 1,
      "title": "WebScraping.AI - Web Scraping API",
      "link": "https://webscraping.ai",
      "domain": "webscraping.ai",
      "displayed_link": "https://webscraping.ai",
      "snippet": "Web scraping API with JavaScript rendering, rotating proxies, and LLM-powered tools."
    }
  ],
  "related_searches": [
    {"query": "web scraping tools"},
    {"query": "scraping api python"}
  ],
  "pagination": {
    "current": 1,
    "next": 2
  }
}
```

</div>
</details>

<details>
<summary>getData</summary>

<div>

Returns structured data for a page on a supported site (such as YouTube, TikTok, Twitter, LinkedIn, Instagram, or Reddit), with the shape of the `data` field depending on the detected provider and page type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP request headers to send to the WebScraping.AI API |
| `url` | <code>string</code> | Yes | URL of a page on a supported site |
| `country` | <code>string</code> | No | Two-letter country code of the proxy used to fetch the page (default: `"us"`) |
| `transcript` | <code>boolean</code> | No | YouTube videos only: also fetch the video's transcript into `data.transcript` (default: `false`) |
| `transcriptLanguage` | <code>string</code> | No | YouTube videos only, used with `transcript=true`: caption language to pick, e.g. `"en"` or `"de"` |

**Returns:** `DataResult|error`

**Sample code:**

```ballerina
ai:DataResult data = check client->getData(url = "https://www.youtube.com/watch?v=dQw4w9WgXcQ");
```

**Sample response:**

```json
{
  "parse_status": "ok",
  "request_parameters": {
    "provider": "youtube",
    "type": "video",
    "url": "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
  },
  "data": {
    "title": "Rick Astley - Never Gonna Give You Up (Official Music Video)",
    "channel": "Rick Astley",
    "views": 1400000000,
    "description": "The official video for \"Never Gonna Give You Up\" by Rick Astley."
  }
}
```

</div>
</details>

#### Account Management

<details>
<summary>getAccount</summary>

<div>

Returns your WebScraping.AI account's remaining API credits, pay-as-you-go balance, concurrency limit, and next billing cycle reset time.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional HTTP request headers to send to the WebScraping.AI API |

**Returns:** `Account|error`

**Sample code:**

```ballerina
ai:Account account = check client->getAccount();
```

**Sample response:**

```json
{
  "email": "user@example.com",
  "remaining_total_credits": 1000,
  "remaining_monthly_credits": 800,
  "remaining_payg_credits": 200,
  "remaining_concurrency": 5,
  "resets_at": 1735689600
}
```

</div>
</details>