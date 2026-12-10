---
connector: true
connector_name: "botify"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Botify connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Interact with the Botify SaaS API for SEO crawl, log, and search analytics, covering projects, analyses, crawl reports, URL queries, exports, and jobs. |

---

## Client

The `botify:Client` provides access to all Botify REST API operations for crawl analytics, URL querying, project management, sitemap analysis, link metrics, and job execution.

### Configuration

**ApiKeysConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `authorization` | <code>string</code> | Required | Botify API token, sent as `Token <your-token>` (not Bearer) |

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | Maximum wait time in seconds for a response before closing the connection |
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
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding; `nil` values are treated as optional and absent fields as `nilable` types |

### Initializing the client

```ballerina
import ballerinax/botify;

botify:ApiKeysConfig config = {
    authorization: "Token <your-api-token>"
};
botify:Client client = check new (config);
```

### Operations

#### Analysis Management

<details>
<summary>List project analyses</summary>

<div>

Returns a paginated list of analyses for the given project. By default, only successfully finished analyses are returned.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `size` | <code>int</code> | No | Page size |
| `onlySuccess` | <code>boolean</code> | No | Return only successfully finished analyses (default: `true`) |
| `page` | <code>int</code> | No | Page number (default: `1`) |
| `fields` | <code>string</code> | No | Comma-separated list of fields to return |

**Returns:** `ProjectAnalysesList|error`

**Sample code:**

```ballerina
botify:ProjectAnalysesList result = check client->getProjectAnalyses(username, projectSlug, page = 1, size = 50);
```

**Sample response:**

```json
{
  "count": 2,
  "page": 1,
  "size": 50,
  "results": [
    {
      "slug": "20231015",
      "name": "Crawl 2023-10-15",
      "status": "done",
      "date_launched": "2023-10-15T08:00:00Z",
      "date_finished": "2023-10-15T10:30:00Z",
      "urls_done": "50000"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Create and launch an analysis</summary>

<div>

Creates and immediately launches a new crawl analysis for the specified project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |

**Returns:** `AnalysisCreateAndLaunch|error`

**Sample code:**

```ballerina
botify:AnalysisCreateAndLaunch result = check client->launchAnalysisCreate(username, projectSlug);
```

</div>
</details>

<details>
<summary>List project analyses in light format</summary>

<div>

Returns a paginated list of analyses in a reduced format containing only the most essential fields, suitable for navigation and selection use cases.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `size` | <code>int</code> | No | Page size |
| `onlySuccess` | <code>boolean</code> | No | Return only successfully finished analyses (default: `true`) |
| `page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `ProjectAnalysesLightList|error`

**Sample code:**

```ballerina
botify:ProjectAnalysesLightList result = check client->getProjectAnalysesLight(username, projectSlug, page = 1, size = 20);
```

**Sample response:**

```json
{
  "count": 5,
  "page": 1,
  "size": 20,
  "results": [
    {
      "slug": "20231015",
      "name": "Crawl 2023-10-15",
      "status": "done",
      "comparable": true,
      "has_raw_pages": false,
      "date_launched": "2023-10-15T08:00:00Z",
      "date_finished": "2023-10-15T10:30:00Z"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get analysis details</summary>

<div>

Returns detailed metadata for a single analysis, including its status, crawl configuration, and feature flags.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |
| `previousCrawl` | <code>string</code> | No | Previous analysis identifier for comparison context |

**Returns:** `AnalysisDetail|error`

**Sample code:**

```ballerina
botify:AnalysisDetail result = check client->getAnalysisSummary(username, projectSlug, analysisSlug);
```

**Sample response:**

```json
{
  "slug": "20231015",
  "name": "Crawl 2023-10-15",
  "status": "done",
  "date_launched": "2023-10-15T08:00:00Z",
  "date_finished": "2023-10-15T10:30:00Z",
  "urls_done": "50000",
  "crawl_launch_type": "manual",
  "excluded_from_trends": false
}
```

</div>
</details>

<details>
<summary>Pause an analysis</summary>

<div>

Pauses a currently running crawl analysis for the specified project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |

**Returns:** `AnalysisPause|error`

**Sample code:**

```ballerina
botify:AnalysisPause result = check client->pauseAnalysis(username, projectSlug, analysisSlug);
```

</div>
</details>

<details>
<summary>Resume an analysis</summary>

<div>

Resumes a previously paused crawl analysis for the specified project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |

**Returns:** `AnalysisResume|error`

**Sample code:**

```ballerina
botify:AnalysisResume result = check client->resumeAnalysis(username, projectSlug, analysisSlug);
```

</div>
</details>

<details>
<summary>Get analysis segments</summary>

<div>

Returns a paginated list of segments defined for the given analysis.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |
| `size` | <code>int</code> | No | Page size |
| `page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `AnalysisSegmentsList|error`

**Sample code:**

```ballerina
botify:AnalysisSegmentsList result = check client->getAnalysisSegments(username, projectSlug, analysisSlug);
```

**Sample response:**

```json
{
  "count": 2,
  "page": 1,
  "size": 20,
  "results": [
    {
      "segments": "{\"segment_name\": \"blog\", \"rules\": []}"
    }
  ]
}
```

</div>
</details>

#### Crawl Statistics

<details>
<summary>Get crawl statistics</summary>

<div>

Returns aggregate crawl statistics for an analysis, including total pages crawled and counts broken down by HTTP status code.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |

**Returns:** `CrawlStatistics|error`

**Sample code:**

```ballerina
botify:CrawlStatistics result = check client->getCrawlStatistics(username, projectSlug, analysisSlug);
```

**Sample response:**

```json
{
  "pages_dones": 50000,
  "pages_known": 52000,
  "pages_dones_2xx": 48000,
  "pages_dones_3xx": 500,
  "pages_dones_4xx": 1200,
  "pages_dones_5xx": 300,
  "pages_dones_xxx": 0,
  "pages_dones_networkerror": 0,
  "depth_current": 5,
  "last_upd_dt": "2023-10-15T10:30:00Z"
}
```

</div>
</details>

<details>
<summary>Get crawl statistics by time frequency</summary>

<div>

Returns time-series crawl statistics aggregated at a chosen frequency (1-minute, 5-minute, or 60-minute buckets).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |
| `frequency` | <code>"1mn"&#124;"5mn"&#124;"60mn"</code> | Yes | Aggregation frequency |
| `limit` | <code>int</code> | No | Maximum number of elements to retrieve |

**Returns:** `CrawlStatisticsTime|error`

**Sample code:**

```ballerina
botify:CrawlStatisticsTime result = check client->getCrawlStatisticsByFrequency(username, projectSlug, analysisSlug, frequency = "60mn");
```

**Sample response:**

```json
{
  "frequency": "60mn",
  "last_update_date": "2023-10-15T10:30:00Z",
  "http_code_2xx": [{"datetime": "2023-10-15T08:00:00Z", "count": 1200}],
  "http_code_3xx": [{"datetime": "2023-10-15T08:00:00Z", "count": 50}],
  "http_code_4xx": [{"datetime": "2023-10-15T08:00:00Z", "count": 100}],
  "http_code_5xx": [{"datetime": "2023-10-15T08:00:00Z", "count": 20}],
  "http_code_xxx": [{"datetime": "2023-10-15T08:00:00Z", "count": 0}],
  "new_urls": [{"datetime": "2023-10-15T08:00:00Z", "count": 1370}],
  "avg_delay": [{"datetime": "2023-10-15T08:00:00Z", "count": 350}],
  "avg_size": [{"datetime": "2023-10-15T08:00:00Z", "count": 12500}]
}
```

</div>
</details>

<details>
<summary>List latest crawled URLs</summary>

<div>

Returns the most recently crawled URLs or the most recent error URLs for an analysis, depending on the `listType` path parameter.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |
| `listType` | <code>"crawled"&#124;"errors"</code> | Yes | URLs list type (crawled URLs or error URLs) |

**Returns:** `CrawlStatisticsUrls[]|error`

**Sample code:**

```ballerina
botify:CrawlStatisticsUrls[] result = check client->getCrawlStatisticsUrls(username, projectSlug, analysisSlug, "crawled");
```

**Sample response:**

```json
[
  {
    "url": "https://www.example.com/page1",
    "http": 200,
    "content_type": "text/html",
    "length": 12500,
    "delay_first_byte": 120,
    "delay_last_byte": 350,
    "gzip": true,
    "date": "2023-10-15T08:05:00Z"
  }
]
```

</div>
</details>

#### Google Analytics & Visits Orphan URLs

<details>
<summary>List Google Analytics orphan URLs</summary>

<div>

Returns a paginated list of URLs that received traffic in Google Analytics but were not found during the crawl, filtered by traffic medium and source.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |
| `medium` | <code>"organic"&#124;"social"</code> | Yes | Type of traffic (`organic` from search engine or `social` from a social network) |
| `'source` | <code>"all"&#124;"aol"&#124;"ask"&#124;"baidu"&#124;"bing"&#124;"facebook"&#124;"google"&#124;"google+"&#124;"linkedin"&#124;"naver"&#124;"pinterest"&#124;"reddit"&#124;"tumblr"&#124;"twitter"&#124;"yahoo"&#124;"yandex"</code> | Yes | Traffic source |
| `size` | <code>int</code> | No | Page size |
| `page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `VisitsOrphanUrlsPage|error`

**Sample code:**

```ballerina
botify:VisitsOrphanUrlsPage result = check client->getGanalyticsOrphanURLs(username, projectSlug, analysisSlug, "organic", "google");
```

**Sample response:**

```json
{
  "count": 150,
  "page": 1,
  "size": 20,
  "results": [
    {
      "url": "https://www.example.com/old-page",
      "visits": 1250
    }
  ]
}
```

</div>
</details>

<details>
<summary>List visits orphan URLs</summary>

<div>

Returns a paginated list of URLs that received traffic from a visits data source but were not found during the crawl, filtered by traffic medium and source.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |
| `medium` | <code>"organic"&#124;"social"</code> | Yes | Type of traffic (`organic` from search engine or `social` from a social network) |
| `'source` | <code>"all"&#124;"aol"&#124;"ask"&#124;"baidu"&#124;"bing"&#124;"facebook"&#124;"google"&#124;"google+"&#124;"linkedin"&#124;"naver"&#124;"pinterest"&#124;"reddit"&#124;"tumblr"&#124;"twitter"&#124;"yahoo"&#124;"yandex"</code> | Yes | Traffic source |
| `size` | <code>int</code> | No | Page size |
| `page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `VisitsOrphanUrlsPage|error`

**Sample code:**

```ballerina
botify:VisitsOrphanUrlsPage result = check client->getVisitsOrphanURLs(username, projectSlug, analysisSlug, "organic", "google");
```

**Sample response:**

```json
{
  "count": 320,
  "page": 1,
  "size": 20,
  "results": [
    {
      "url": "https://www.example.com/deleted-page",
      "visits": 870
    }
  ]
}
```

</div>
</details>

#### Link Metrics & PageRank

<details>
<summary>Get inlinks percentiles</summary>

<div>

Returns the inbound-link count distribution across percentile buckets for the crawled domain in an analysis.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |

**Returns:** `LinksPercentiles|error`

**Sample code:**

```ballerina
botify:LinksPercentiles result = check client->getLinksPercentiles(username, projectSlug, analysisSlug);
```

**Sample response:**

```json
{
  "domain": "example.com",
  "percentiles": [
    {
      "id": 25,
      "min": 0,
      "max": 5,
      "avg": 2,
      "url_total": 15000,
      "metric_total": 30000
    },
    {
      "id": 50,
      "min": 5,
      "max": 15,
      "avg": 10,
      "url_total": 10000,
      "metric_total": 100000
    },
    {
      "id": 75,
      "min": 15,
      "max": 50,
      "avg": 30,
      "url_total": 5000,
      "metric_total": 150000
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get lost PageRank</summary>

<div>

Returns the proportion of PageRank that is being lost to external links, non-crawled pages, and pages blocked by robots.txt.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |

**Returns:** `PageRankLost|error`

**Sample code:**

```ballerina
botify:PageRankLost result = check client->getPageRankLost(username, projectSlug, analysisSlug);
```

**Sample response:**

```json
{
  "external": 0.35,
  "robots_txt": 0.12,
  "non_crawled": 0.08
}
```

</div>
</details>

<details>
<summary>List top linking domains</summary>

<div>

Returns a paginated list of external domains that link most to the crawled website, with follow and nofollow link counts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |
| `size` | <code>int</code> | No | Page size |
| `page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `LinksTopSubdomainsPage|error`

**Sample code:**

```ballerina
botify:LinksTopSubdomainsPage result = check client->getLinksTopDomains(username, projectSlug, analysisSlug, page = 1, size = 10);
```

**Sample response:**

```json
{
  "count": 50,
  "page": 1,
  "size": 10,
  "results": [
    {
      "domain": "partner.example.org",
      "follow_links": 1250,
      "nofollow_links": 50,
      "unique_follow_links": 300,
      "unique_nofollow_links": 20,
      "follow_samples": [
        {
          "url": "https://www.example.com/",
          "unique_links": 50,
          "sources": ["https://partner.example.org/resources"]
        }
      ],
      "nofollow_samples": []
    }
  ]
}
```

</div>
</details>

<details>
<summary>List top linking subdomains</summary>

<div>

Returns a paginated list of external subdomains that link most to the crawled website, with follow and nofollow link counts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |
| `size` | <code>int</code> | No | Page size |
| `page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `LinksTopSubdomainsPage|error`

**Sample code:**

```ballerina
botify:LinksTopSubdomainsPage result = check client->getLinksTopSubdomains(username, projectSlug, analysisSlug, page = 1, size = 10);
```

**Sample response:**

```json
{
  "count": 120,
  "page": 1,
  "size": 10,
  "results": [
    {
      "domain": "blog.partner.org",
      "follow_links": 850,
      "nofollow_links": 30,
      "unique_follow_links": 180,
      "unique_nofollow_links": 10,
      "follow_samples": [
        {
          "url": "https://www.example.com/article",
          "unique_links": 20,
          "sources": ["https://blog.partner.org/post/1"]
        }
      ],
      "nofollow_samples": []
    }
  ]
}
```

</div>
</details>

#### Scoring & Search Console

<details>
<summary>Get scoring summary</summary>

<div>

Returns the SEO scoring summary for an analysis, containing compliance scores across configured scoring rules.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |

**Returns:** `ScoringSummary|error`

**Sample code:**

```ballerina
botify:ScoringSummary result = check client->getScoring(username, projectSlug, analysisSlug);
```

**Sample response:**

```json
{
  "results": {
    "compliant": 0.72,
    "non_compliant": 0.28
  }
}
```

</div>
</details>

<details>
<summary>Get search console clicks and impressions</summary>

<div>

Returns Google Search Console clicks and impressions statistics aggregated over time for the analysis.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |

**Returns:** `KeywordsStats|error`

**Sample code:**

```ballerina
botify:KeywordsStats result = check client->getKeywordsStats(username, projectSlug, analysisSlug);
```

**Sample response:**

```json
{
  "stats": [
    {
      "type": "search_console",
      "url": "https://www.example.com/",
      "data": [
        {
          "date": 20231015,
          "all": {
            "clicks": 1250,
            "impressions": 45000,
            "sampled_clicks": 1250,
            "sampled_impressions": 45000
          },
          "desktop": {
            "clicks": 800,
            "impressions": 28000,
            "sampled_clicks": 800,
            "sampled_impressions": 28000
          },
          "mobile": {
            "clicks": 400,
            "impressions": 15000,
            "sampled_clicks": 400,
            "sampled_impressions": 15000
          },
          "tablet": {
            "clicks": 50,
            "impressions": 2000,
            "sampled_clicks": 50,
            "sampled_impressions": 2000
          }
        }
      ]
    }
  ]
}
```

</div>
</details>

#### Sitemap Operations

<details>
<summary>Get sitemaps report</summary>

<div>

Returns a coverage report of all sitemaps discovered during the crawl, including per-sitemap valid and invalid URL counts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |

**Returns:** `SitemapsReport|error`

**Sample code:**

```ballerina
botify:SitemapsReport result = check client->getSitemapsReport(username, projectSlug, analysisSlug);
```

**Sample response:**

```json
{
  "count": 3,
  "sitemaps": [
    {
      "url": "https://www.example.com/sitemap.xml",
      "file_type": "sitemap",
      "valid_urls": 5000,
      "invalid_urls": 12,
      "last_modified": "2023-10-14T06:00:00Z"
    }
  ],
  "sitemap_only": {
    "in_configuration": 4800,
    "out_of_configuration": 200
  }
}
```

</div>
</details>

<details>
<summary>List sitemap URLs outside the crawl configuration</summary>

<div>

Returns a paginated list of URLs present in sitemaps but falling outside the project's crawl configuration scope.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |
| `size` | <code>int</code> | No | Page size |
| `page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `SitemapOnlySamplesPage|error`

**Sample code:**

```ballerina
botify:SitemapOnlySamplesPage result = check client->getSitemapsSamplesOutOfConfig(username, projectSlug, analysisSlug);
```

**Sample response:**

```json
{
  "count": 85,
  "page": 1,
  "size": 20,
  "results": [
    "https://cdn.example.com/image1.jpg",
    "https://cdn.example.com/image2.jpg"
  ]
}
```

</div>
</details>

<details>
<summary>List URLs found only in sitemaps</summary>

<div>

Returns a paginated list of URLs that appear in sitemaps but were not discovered by the crawler during the analysis.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |
| `size` | <code>int</code> | No | Page size |
| `page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `SitemapOnlySamplesPage|error`

**Sample code:**

```ballerina
botify:SitemapOnlySamplesPage result = check client->getSitemapsSamplesSitemapsOnly(username, projectSlug, analysisSlug);
```

**Sample response:**

```json
{
  "count": 320,
  "page": 1,
  "size": 20,
  "results": [
    "https://www.example.com/sitemap-only-page-1",
    "https://www.example.com/sitemap-only-page-2"
  ]
}
```

</div>
</details>

#### Robots.txt

<details>
<summary>List robots.txt files</summary>

<div>

Returns a paginated list of robots.txt files captured during the crawl for the given analysis.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |
| `size` | <code>int</code> | No | Page size |
| `page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `RobotsTxtFile|error`

**Sample code:**

```ballerina
botify:RobotsTxtFile result = check client->getRobotsTxtIndexesView(username, projectSlug, analysisSlug);
```

**Sample response:**

```json
{
  "count": 2,
  "page": 1,
  "size": 10,
  "results": []
}
```

</div>
</details>

<details>
<summary>Get robots.txt file content</summary>

<div>

Returns the content of a specific robots.txt file captured during the crawl, identified by its filename.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |
| `robotsTxt` | <code>string</code> | Yes | Filename of the robots.txt file |
| `size` | <code>int</code> | No | Page size |
| `page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `RobotsTxtFile|error`

**Sample code:**

```ballerina
botify:RobotsTxtFile result = check client->getRobotsTxtFileView(username, projectSlug, analysisSlug, "robots.txt");
```

**Sample response:**

```json
{
  "count": 1,
  "page": 1,
  "size": 10,
  "results": []
}
```

</div>
</details>

#### URL Querying & Export

<details>
<summary>Query analysis URLs</summary>

<div>

Queries the URL dataset of an analysis with filters, sorting, and field selection, returning a paginated list of URL records.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |
| `request` | <code>http:Request</code> | Yes | Query body with optional `fields`, `filters`, and `sort` |
| `area` | <code>"current"&#124;"disappeared"&#124;"new"&#124;"search_engines_orphans"&#124;"gsc_keywords"&#124;"gsc_keywords_by_country"</code> | No | Analysis context (default: `"current"`) |
| `size` | <code>int</code> | No | Page size |
| `page` | <code>int</code> | No | Page number |
| `previousCrawl` | <code>string</code> | No | Previous analysis identifier |

**Returns:** `UrlsPage|error`

**Sample code:**

```ballerina
http:Request request = new;
request.setJsonPayload({fields: ["url", "http_code", "depth"], filters: {field: "http_code", predicate: "eq", value: 200}});
botify:UrlsPage result = check client->getUrls(username, projectSlug, analysisSlug, request, size = 100, page = 1);
```

**Sample response:**

```json
{
  "count": 48000,
  "page": 1,
  "size": 100,
  "results": [{}]
}
```

</div>
</details>

<details>
<summary>Run analysis URL aggregation queries</summary>

<div>

Executes one or more aggregation queries against the URL dataset of an analysis and returns aggregated results.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |
| `request` | <code>http:Request</code> | Yes | AggsQueries body containing one or more aggregation query objects |
| `area` | <code>"current"&#124;"disappeared"&#124;"new"&#124;"search_engines_orphans"&#124;"gsc_keywords"&#124;"gsc_keywords_by_country"</code> | No | Analysis context (default: `"current"`) |
| `previousCrawl` | <code>string</code> | No | Previous analysis identifier |

**Returns:** `Aggs[]|error`

**Sample code:**

```ballerina
http:Request request = new;
request.setJsonPayload([{aggs: [{metric: "count"}]}]);
botify:Aggs[] result = check client->getUrlsAggs(username, projectSlug, analysisSlug, request);
```

**Sample response:**

```json
[
  {"status": 200},
  {"status": 200}
]
```

</div>
</details>

<details>
<summary>Get AI suggestions for a URL</summary>

<div>

Returns AI-generated SEO suggestions for a specific URL within an analysis.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |
| `url` | <code>string</code> | Yes | Searched URL as a raw, unencoded URL (e.g. `https://www.example.com/`) |

**Returns:** `UrlAI|error`

**Sample code:**

```ballerina
botify:UrlAI result = check client->getUrlAI(username, projectSlug, analysisSlug, "https://www.example.com/page");
```

**Sample response:**

```json
{
  "result": "Consider adding more internal links to this page to improve its crawlability and PageRank distribution."
}
```

</div>
</details>

<details>
<summary>Get analysis datamodel</summary>

<div>

Returns the data model for an analysis, listing all available fields, their types, groups, and permissions that can be used in URL queries.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |
| `area` | <code>"current"&#124;"disappeared"&#124;"new"&#124;"search_engines_orphans"&#124;"gsc_keywords"&#124;"gsc_keywords_by_country"</code> | No | Analysis context (default: `"current"`) |
| `previousCrawl` | <code>string</code> | No | Previous analysis identifier |

**Returns:** `Datamodel|error`

**Sample code:**

```ballerina
botify:Datamodel result = check client->getUrlsDatamodel(username, projectSlug, analysisSlug);
```

**Sample response:**

```json
{
  "fields": [
    {
      "id": "url",
      "name": "URL",
      "type": "string",
      "subtype": "url",
      "multiple": false,
      "optional": false,
      "group": "main",
      "permissions": ["read"]
    },
    {
      "id": "http_code",
      "name": "HTTP Status Code",
      "type": "integer",
      "subtype": "http_code",
      "multiple": false,
      "optional": false,
      "group": "main",
      "permissions": ["read"]
    }
  ],
  "groups": [
    {"id": "main", "name": "Main Fields"}
  ]
}
```

</div>
</details>

<details>
<summary>Get analysis datasets</summary>

<div>

Returns all datasets available for an analysis, including their fields and category metadata.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |
| `area` | <code>"current"&#124;"disappeared"&#124;"new"&#124;"search_engines_orphans"&#124;"gsc_keywords"&#124;"gsc_keywords_by_country"</code> | No | Analysis context (default: `"current"`) |
| `deprecatedFields` | <code>boolean</code> | No | Include deprecated fields (default: `true`) |
| `previousCrawl` | <code>string</code> | No | Previous analysis identifier |
| `sequenced` | <code>boolean</code> | No | Whether to use sequenced groups (default: `false`) |

**Returns:** `Datasets|error`

**Sample code:**

```ballerina
botify:Datasets result = check client->getUrlsDatasets(username, projectSlug, analysisSlug);
```

**Sample response:**

```json
{
  "datasets": [
    {
      "id": "crawl.20231015",
      "name": "Crawl 2023-10-15",
      "category": ["crawl"],
      "fields": [],
      "groups": []
    }
  ]
}
```

</div>
</details>

<details>
<summary>List URL exports</summary>

<div>

Returns a paginated list of previously created CSV URL exports for an analysis.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |
| `size` | <code>int</code> | No | Page size |
| `page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `UrlsExportsList|error`

**Sample code:**

```ballerina
botify:UrlsExportsList result = check client->getUrlsExports(username, projectSlug, analysisSlug);
```

**Sample response:**

```json
{
  "count": 3,
  "page": 1,
  "size": 20,
  "results": [
    {
      "job_id": "abc123",
      "job_status": "DONE",
      "date_created": "2023-10-15T09:00:00Z",
      "size": 50000,
      "area": "current",
      "results": "https://downloads.botify.com/exports/abc123.csv.gz",
      "query": {"fields": ["url", "http_code"]}
    }
  ]
}
```

</div>
</details>

<details>
<summary>Create a URL export</summary>

<div>

Creates a new asynchronous CSV export of URLs matching a query for the given analysis.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |
| `request` | <code>http:Request</code> | Yes | Query body specifying `fields`, optional `filters`, and `sort` |
| `area` | <code>"current"&#124;"disappeared"&#124;"new"&#124;"search_engines_orphans"&#124;"gsc_keywords"&#124;"gsc_keywords_by_country"</code> | No | Analysis context (default: `"current"`) |
| `size` | <code>int</code> | No | Maximum size of the export |
| `previousCrawl` | <code>string</code> | No | Previous analysis identifier |
| `compression` | <code>"zip"&#124;"gzip"</code> | No | Compressed file format (default: `"gzip"`) |
| `exportSize` | <code>int</code> | No | Maximum size of the export (deprecated; use `size` instead) |

**Returns:** `CsvExportStatus|error`

**Sample code:**

```ballerina
http:Request request = new;
request.setJsonPayload({fields: ["url", "http_code"]});
botify:CsvExportStatus result = check client->createUrlsExport(username, projectSlug, analysisSlug, request);
```

**Sample response:**

```json
{
  "job_id": "abc123",
  "job_status": "PROCESSING",
  "date_created": "2023-10-15T09:00:00Z",
  "size": 50000,
  "area": "current",
  "query": {"fields": ["url", "http_code"]}
}
```

</div>
</details>

<details>
<summary>Get URL export status</summary>

<div>

Returns the current status of an existing URL export job, including the download URL once the export is complete.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |
| `urlExportId` | <code>string</code> | Yes | Url Export ID |

**Returns:** `CsvExportStatus|error`

**Sample code:**

```ballerina
botify:CsvExportStatus result = check client->getUrlsExportStatus(username, projectSlug, analysisSlug, "abc123");
```

**Sample response:**

```json
{
  "job_id": "abc123",
  "job_status": "DONE",
  "date_created": "2023-10-15T09:00:00Z",
  "size": 50000,
  "nb_results": 48000,
  "area": "current",
  "results": "https://downloads.botify.com/exports/abc123.csv.gz",
  "query": {"fields": ["url", "http_code"]}
}
```

</div>
</details>

<details>
<summary>Get URL HTML</summary>

<div>

Returns the raw HTML snapshot captured for a specific URL during the analysis crawl.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |
| `url` | <code>string</code> | Yes | Searched URL as a raw, unencoded URL (e.g. `https://www.example.com/`) |

**Returns:** `UrlHTML|error`

**Sample code:**

```ballerina
botify:UrlHTML result = check client->getUrlHTML(username, projectSlug, analysisSlug, "https://www.example.com/page");
```

</div>
</details>

<details>
<summary>Get URL details</summary>

<div>

Returns all crawl data fields for a specific URL within an analysis. Use the `fields` query parameter to limit the returned fields to those defined in the analysis datamodel.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `analysisSlug` | <code>string</code> | Yes | Analysis' identifier |
| `url` | <code>string</code> | Yes | Searched URL as a raw, unencoded URL (e.g. `https://www.example.com/`) |
| `fields` | <code>string[]</code> | No | Comma-separated list of fields to return (see the URLs Datamodel) |

**Returns:** `UrlDetail|error`

**Sample code:**

```ballerina
botify:UrlDetail result = check client->getUrlDetail(username, projectSlug, analysisSlug, "https://www.example.com/page", fields = ["url", "http_code", "depth"]);
```

</div>
</details>

#### Jobs

<details>
<summary>List jobs</summary>

<div>

Returns a paginated list of asynchronous jobs associated with the authenticated user, optionally filtered by job type, project, or analysis.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `jobType` | <code>string</code> | No | The job type |
| `size` | <code>int</code> | No | Page size |
| `project` | <code>string</code> | No | The project slug to filter by |
| `page` | <code>int</code> | No | Page number (default: `1`) |
| `analysis` | <code>string</code> | No | The analysis slug to filter by |

**Returns:** `JobsList|error`

**Sample code:**

```ballerina
botify:JobsList result = check client->getJobs(page = 1, size = 20);
```

**Sample response:**

```json
{
  "count": 5,
  "page": 1,
  "size": 20,
  "results": [
    {
      "job_id": "job_xyz789",
      "job_type": "export",
      "job_status": "DONE",
      "date_created": "2023-10-15T09:00:00Z",
      "job_url": "https://api.botify.com/v1/jobs/job_xyz789"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Create a job</summary>

<div>

Creates a new asynchronous job. The job type in the request body determines what payload the job expects.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `request` | <code>http:Request</code> | Yes | Job create body containing `job_type` and the type-specific payload |

**Returns:** `JobResults|error`

**Sample code:**

```ballerina
http:Request request = new;
request.setJsonPayload({job_type: "export", payload: "{}"});
botify:JobResults result = check client->createJob(request);
```

**Sample response:**

```json
{
  "job_id": "job_xyz789",
  "job_type": "export",
  "job_status": "PROCESSING",
  "date_created": "2023-10-15T09:00:00Z",
  "job_url": "https://api.botify.com/v1/jobs/job_xyz789"
}
```

</div>
</details>

<details>
<summary>Get a job</summary>

<div>

Returns the current status and results of a specific asynchronous job by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `jobId` | <code>string</code> | Yes | The ID of the job to retrieve |

**Returns:** `JobResults|error`

**Sample code:**

```ballerina
botify:JobResults result = check client->getJob("job_xyz789");
```

**Sample response:**

```json
{
  "job_id": "job_xyz789",
  "job_type": "export",
  "job_status": "DONE",
  "date_created": "2023-10-15T09:00:00Z",
  "job_url": "https://api.botify.com/v1/jobs/job_xyz789",
  "results": "https://downloads.botify.com/exports/job_xyz789.csv.gz"
}
```

</div>
</details>

#### Project & Filter Management

<details>
<summary>List user projects</summary>

<div>

Returns a paginated list of projects accessible to the specified user, optionally filtered by project name.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `size` | <code>int</code> | No | Page size |
| `name` | <code>string</code> | No | Project's name filter |
| `page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `UserProjectsList|error`

**Sample code:**

```ballerina
botify:UserProjectsList result = check client->getUserProjects(username, page = 1, size = 50);
```

**Sample response:**

```json
{
  "count": 3,
  "page": 1,
  "size": 50,
  "results": [
    {
      "slug": "my-website",
      "name": "My Website",
      "has_crawl": true,
      "has_logs": false,
      "has_gen_ai": true,
      "actionboard_enabled": false,
      "max_extracts": 10,
      "category": "0"
    }
  ]
}
```

</div>
</details>

<details>
<summary>List all user projects</summary>

<div>

Returns all projects for a user in a single non-paginated response.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |

**Returns:** `Project|error`

**Sample code:**

```ballerina
botify:Project result = check client->getAllUserProjects(username);
```

**Sample response:**

```json
{
  "slug": "my-website",
  "name": "My Website",
  "has_crawl": true,
  "has_logs": false,
  "has_gen_ai": true,
  "actionboard_enabled": false,
  "max_extracts": 10,
  "category": "0"
}
```

</div>
</details>

<details>
<summary>List account saved filters</summary>

<div>

Returns a paginated list of saved filters defined at the account level for a project, optionally filtered by name search.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `search` | <code>string</code> | No | Search query on the filter name |
| `disableProject` | <code>boolean</code> | No | Flag to exclude filters of this project (default: `false`) |
| `size` | <code>int</code> | No | Page size |
| `page` | <code>int</code> | No | Page number |

**Returns:** `SavedFiltersList|error`

**Sample code:**

```ballerina
botify:SavedFiltersList result = check client->getAccountSavedFilters(username, projectSlug);
```

**Sample response:**

```json
{
  "count": 5,
  "page": 1,
  "size": 20,
  "results": [
    {
      "identifier": "filter_001",
      "name": "404 Pages",
      "description": "Filters all pages with 404 status code",
      "filters": {"field": "http_code", "value": 404, "predicate": "eq"}
    }
  ]
}
```

</div>
</details>

<details>
<summary>List project collections</summary>

<div>

Returns the collections available for a project, such as crawl, logs, or search data collections.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |

**Returns:** `Collection|error`

**Sample code:**

```ballerina
botify:Collection result = check client->getProjectCollections(username, projectSlug);
```

**Sample response:**

```json
{
  "id": "crawl.20231015",
  "name": "Crawl 2023-10-15",
  "timestamped": true,
  "date": "2023-10-15",
  "date_start": "2023-10-15T08:00:00Z",
  "date_end": "2023-10-15T10:30:00Z"
}
```

</div>
</details>

<details>
<summary>Get collection details</summary>

<div>

Returns the datasets and metadata for a specific project collection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `collection` | <code>string</code> | Yes | The collection to query |
| `sequenced` | <code>boolean</code> | No | Whether to use sequenced groups (default: `false`) |

**Returns:** `CollectionDatasets|error`

**Sample code:**

```ballerina
botify:CollectionDatasets result = check client->getCollectionDetail(username, projectSlug, "crawl.20231015");
```

**Sample response:**

```json
{
  "datasets": [
    {
      "id": "crawl.20231015",
      "name": "Crawl 2023-10-15",
      "category": ["crawl"],
      "fields": [],
      "groups": []
    }
  ],
  "metadata": {
    "date_start": "2023-10-15T08:00:00Z",
    "date_end": "2023-10-15T10:30:00Z"
  }
}
```

</div>
</details>

<details>
<summary>List project saved filters</summary>

<div>

Returns a paginated list of saved URL filters defined at the project level, optionally filtered by name search.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `search` | <code>string</code> | No | Search query on the filter name |
| `size` | <code>int</code> | No | Page size |
| `page` | <code>int</code> | No | Page number |

**Returns:** `SavedFiltersList|error`

**Sample code:**

```ballerina
botify:SavedFiltersList result = check client->getSavedFilters(username, projectSlug);
```

**Sample response:**

```json
{
  "count": 8,
  "page": 1,
  "size": 20,
  "results": [
    {
      "identifier": "pf_002",
      "name": "Slow Pages",
      "description": "Pages with delay_last_byte over 2000ms",
      "filters": {"field": "delay_last_byte", "predicate": "gt", "value": 2000},
      "type": "project"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get a saved filter</summary>

<div>

Returns the full definition of a single saved, account, or recommended filter identified by its unique identifier.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `identifier` | <code>string</code> | Yes | Identifier of the saved, account or recommended filter |

**Returns:** `ProjectSavedFilter|error`

**Sample code:**

```ballerina
botify:ProjectSavedFilter result = check client->getFilter(username, projectSlug, "pf_002");
```

**Sample response:**

```json
{
  "identifier": "pf_002",
  "name": "Slow Pages",
  "description": "Pages with delay_last_byte over 2000ms",
  "filters": {"field": "delay_last_byte", "predicate": "gt", "value": 2000},
  "type": "project",
  "created_date": "2023-09-10T14:00:00Z"
}
```

</div>
</details>

<details>
<summary>List saved explorers</summary>

<div>

Returns all saved explorers for a project, each containing a stored query that can be re-executed.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |

**Returns:** `SavedExplorer|error`

**Sample code:**

```ballerina
botify:SavedExplorer result = check client->getSavedExplorers(username, projectSlug);
```

**Sample response:**

```json
{
  "uuid": "explorer_001",
  "name": "HTTP 4xx Pages",
  "description": "Lists all pages returning 4xx status codes",
  "type": "url",
  "query": {
    "filters": {"field": "http_code", "predicate": "between", "value": [400, 499]}
  },
  "created_date": "2023-09-01T12:00:00Z",
  "modified_date": "2023-10-01T08:00:00Z"
}
```

</div>
</details>

<details>
<summary>Query project collections</summary>

<div>

Executes a query against project-level collections, returning paginated results across multiple analyses or data sources.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `request` | <code>http:Request</code> | Yes | Project Query body |
| `size` | <code>int</code> | No | Page size |
| `page` | <code>int</code> | No | Page number |

**Returns:** `ProjectQueryResult|error`

**Sample code:**

```ballerina
http:Request request = new;
request.setJsonPayload({collections: ["crawl.20231015"], query: {fields: ["url"]}});
botify:ProjectQueryResult result = check client->projectQuery(username, projectSlug, request, page = 1, size = 20);
```

**Sample response:**

```json
{
  "count": 100,
  "page": 1,
  "size": 20,
  "results": [
    {
      "results": [
        "https://www.example.com/page1",
        "https://www.example.com/page2"
      ]
    }
  ]
}
```

</div>
</details>

<details>
<summary>Run project aggregation queries</summary>

<div>

Executes aggregation queries across multiple analyses within a project, enabling trend analysis over time.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `request` | <code>http:Request</code> | Yes | AggsQueries body |
| `area` | <code>"current"&#124;"disappeared"&#124;"new"&#124;"gsc_keywords"&#124;"gsc_keywords_by_country"</code> | No | Analyses context (default: `"current"`) |
| `lastAnalysisSlug` | <code>string</code> | No | Last analysis on the trend |
| `nbAnalyses` | <code>int</code> | No | Maximum number of analyses to return (default: `20`) |

**Returns:** `UrlsAggsResponse|error`

**Sample code:**

```ballerina
http:Request request = new;
request.setJsonPayload([{aggs: [{metric: "count"}]}]);
botify:UrlsAggsResponse result = check client->getProjectUrlsAggs(username, projectSlug, request, nbAnalyses = 10);
```

</div>
</details>

<details>
<summary>Clone keyword groups to another project</summary>

<div>

Clones the values list (keyword groups) from the current project to one or more target projects.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |
| `projectSlug` | <code>string</code> | Yes | Project's identifier |
| `request` | <code>http:Request</code> | Yes | JSON body for the ValuesList clone operation specifying target projects |

**Returns:** `ValuesListCloneResponse|error`

**Sample code:**

```ballerina
http:Request request = new;
request.setJsonPayload({target_projects: ["target-project-slug"]});
botify:ValuesListCloneResponse result = check client->cloneValuesList(username, projectSlug, request);
```

</div>
</details>

<details>
<summary>Get datasources summary by project</summary>

<div>

Returns a summary of all data sources (crawl, logs, search data) and their latest revision status for each project belonging to the user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | User's identifier |

**Returns:** `ProjectDatasourceSummary|error`

**Sample code:**

```ballerina
botify:ProjectDatasourceSummary result = check client->getDatasourcesSummaryByProjects(username);
```

**Sample response:**

```json
{
  "datasource": "crawl",
  "last_revision_status": "done",
  "date_last_successful_revision": "2023-10-15T10:30:00Z",
  "runnable": "true"
}
```

</div>
</details>