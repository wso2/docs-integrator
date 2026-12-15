---
connector: true
connector_name: "listennotes"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Listen Notes connector exposes the following clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Provides search, browsing, metadata retrieval, recommendations, playlist management, and podcast submission operations against the Listen Notes API. |

---

## Client

The `listennotes:Client` provides access to the full Listen Notes API surface, covering search, podcast and episode metadata retrieval, recommendations, playlist management, and podcast submission.

### Configuration

**ApiKeysConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `xListenAPIKey` | <code>string</code> | Required | API key for the Listen Notes API. Obtain from https://www.listennotes.com/api/dashboard/ |

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | Maximum time in seconds to wait for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting `forwarded`/`x-forwarded` header |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Configurations associated with Redirection |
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
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding; nil values are treated as optional and absent fields as nilable |

### Initializing the client

```ballerina
import ballerinax/listennotes;

listennotes:ApiKeysConfig config = {
    xListenAPIKey: "<your-api-key>"
};
listennotes:Client listenNotesClient = check new (config);
```

### Operations

#### Search & Discovery

<details>
<summary>Full-text search</summary>

<div>

Performs a full-text search across podcasts, episodes, and curated lists. Supports filtering by type, language, region, genre, audio length, publication date, and more. Returns paginated results with relevance or date-based sorting.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `q` | <code>string</code> | Yes | Search term. Use double quotes for verbatim match; otherwise fuzzy search is applied |
| `type` | <code>"episode"&#124;"podcast"&#124;"curated"</code> | No | Type of content to search for. Default: `"episode"` |
| `offset` | <code>int</code> | No | Offset for pagination; use `next_offset` from prior response. Default: `0` |
| `pageSize` | <code>int</code> | No | Number of results per page (1 to 10). Default: `10` |
| `sortByDate` | <code>0&#124;1</code> | No | Sort by date (`1`) or relevance (`0`). Default: `0` |
| `safeMode` | <code>0&#124;1</code> | No | Exclude explicit content. Default: `0` |
| `uniquePodcasts` | <code>0&#124;1</code> | No | Keep only one episode per podcast. Works only when `type` is `episode`. Default: `0` |
| `publishedBefore` | <code>int</code> | No | Show results published before this Epoch Unix timestamp in milliseconds |
| `publishedAfter` | <code>int</code> | No | Show results published after this Epoch Unix timestamp in milliseconds. Default: `0` |
| `language` | <code>string</code> | No | Limit results to a specific language. Use `GET /languages` for supported values |
| `region` | <code>string</code> | No | Limit results to a specific region (e.g., `us`, `gb`). Use `GET /regions` for supported codes |
| `genreIds` | <code>string</code> | No | Comma-delimited genre ids. Use `GET /genres` for ids |
| `lenMin` | <code>int</code> | No | Minimum audio length in minutes. Default: `0` |
| `lenMax` | <code>int</code> | No | Maximum audio length in minutes |
| `episodeCountMin` | <code>int</code> | No | Minimum episode count. Applicable only when `type` is `podcast` |
| `episodeCountMax` | <code>int</code> | No | Maximum episode count. Applicable only when `type` is `podcast` |
| `updateFreqMin` | <code>int</code> | No | Minimum update frequency in hours. Applicable only when `type` is `podcast` |
| `updateFreqMax` | <code>int</code> | No | Maximum update frequency in hours. Applicable only when `type` is `podcast` |
| `onlyIn` | <code>string</code> | No | Comma-delimited fields to search in (`title`, `description`, `author`, `audio`). Default: `"title,description,author,audio"` |
| `ocid` | <code>string</code> | No | Comma-delimited podcast ids (up to 5) to limit episode results to |
| `ncid` | <code>string</code> | No | Comma-delimited podcast ids (up to 5) to exclude from episode results |
| `interviewsOnly` | <code>0&#124;1</code> | No | Keep only podcasts with guest interviews. PRO/ENTERPRISE only. Default: `0` |
| `sponsoredOnly` | <code>0&#124;1</code> | No | Keep only podcasts with sponsors. PRO/ENTERPRISE only. Default: `0` |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `SearchResponse|error`

**Sample code:**

```ballerina
listennotes:SearchResponse result = check listenNotesClient->search(q = "distributed systems", 'type = "episode", pageSize = 5);
```

**Sample response:**

```json
{
  "took": 0.082,
  "count": 5,
  "total": 10000,
  "next_offset": 5,
  "results": [
    {
      "id": "ea09b575d07341b7bbae69fb64e56b90",
      "title_original": "Designing Distributed Systems",
      "description_original": "An in-depth discussion on distributed systems architecture...",
      "pub_date_ms": 1699401600000,
      "audio": "https://cdn.listennotes.com/e/p/ea09b575.mp3",
      "audio_length_sec": 3600,
      "listennotes_url": "https://www.listennotes.com/e/ea09b575d07341b7bbae69fb64e56b90",
      "explicit_content": false,
      "podcast": {
        "id": "cda18f20f1be4ac7b3cce7d0eb168fff",
        "title_original": "Software Engineering Daily",
        "publisher_original": "Software Daily",
        "listen_score": 72,
        "listen_score_global_rank": "0.5%"
      }
    }
  ]
}
```

</div>
</details>

<details>
<summary>Typeahead search</summary>

<div>

Provides autocomplete suggestions for search terms, and optionally suggests genres and podcasts. Useful for building search-as-you-type interfaces.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `q` | <code>string</code> | Yes | Search term to autocomplete |
| `showGenres` | <code>0&#124;1</code> | No | Include genre suggestions. Default: `0` |
| `showPodcasts` | <code>0&#124;1</code> | No | Include podcast title/publisher suggestions (slower). Default: `0` |
| `safeMode` | <code>0&#124;1</code> | No | Exclude explicit content. Works only when `show_podcasts` is `1`. Default: `0` |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `TypeaheadResponse|error`

**Sample code:**

```ballerina
listennotes:TypeaheadResponse result = check listenNotesClient->typeahead(q = "machine learn", showGenres = 1);
```

**Sample response:**

```json
{
  "terms": [
    "machine learning",
    "machine learning engineering",
    "machine learning for beginners"
  ],
  "genres": [
    {
      "id": 157,
      "name": "Science",
      "parent_id": 0
    }
  ],
  "podcasts": []
}
```

</div>
</details>

<details>
<summary>Find individual episodes by searching for their titles</summary>

<div>

Searches for podcast episodes by their title, with optional filtering to a specific podcast. Supports fuzzy and verbatim matching.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `q` | <code>string</code> | Yes | Episode title to search for. Use double quotes for verbatim match |
| `podcastIdType` | <code>"listennotes_id"&#124;"itunes_id"&#124;"spotify_id"&#124;"rss"</code> | No | Format of `podcastId`. Default: `"listennotes_id"` |
| `podcastId` | <code>string</code> | No | Restrict results to this specific podcast |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `SearchEpisodeTitlesResponse|error`

**Sample code:**

```ballerina
listennotes:SearchEpisodeTitlesResponse result = check listenNotesClient->searchEpisodeTitles(q = "The Future of AI");
```

**Sample response:**

```json
{
  "took": 0.043,
  "count": 3,
  "total": 3,
  "next_offset": 3,
  "results": [
    {
      "id": "b8e7b2d4f0e14abdb7d4e4b5a0f1a234",
      "title_original": "The Future of AI with Sam Altman",
      "pub_date_ms": 1700611200000,
      "audio_length_sec": 2700,
      "listennotes_url": "https://www.listennotes.com/e/b8e7b2d4f0e14abdb7d4e4b5a0f1a234",
      "podcast": {
        "id": "d8e7b2d4f0e14abdb7d4e4b5a0f1a000",
        "title_original": "Hard Fork"
      }
    }
  ]
}
```

</div>
</details>

<details>
<summary>Fetch trending search terms</summary>

<div>

Returns a list of currently trending search terms on Listen Notes, useful for surfacing popular topics to users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `TrendingSearchesResponse|error`

**Sample code:**

```ballerina
listennotes:TrendingSearchesResponse result = check listenNotesClient->getTrendingSearches();
```

**Sample response:**

```json
{
  "terms": [
    "AI safety",
    "startup",
    "true crime",
    "meditation",
    "investing"
  ]
}
```

</div>
</details>

<details>
<summary>Fetch related search terms</summary>

<div>

Returns search terms related to a given query, helping users discover adjacent topics and refine their searches.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `q` | <code>string</code> | Yes | Search term to find related terms for |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `RelatedSearchesResponse|error`

**Sample code:**

```ballerina
listennotes:RelatedSearchesResponse result = check listenNotesClient->getRelatedSearches(q = "artificial intelligence");
```

**Sample response:**

```json
{
  "terms": [
    "machine learning",
    "deep learning",
    "neural networks",
    "ChatGPT",
    "AI ethics"
  ]
}
```

</div>
</details>

<details>
<summary>Spell check on a search term</summary>

<div>

Checks the spelling of a search term and returns suggestions for correcting any misspelled words, along with token-level detail for each correction.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `q` | <code>string</code> | Yes | Search term to spell-check |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `SpellCheckResponse|error`

**Sample code:**

```ballerina
listennotes:SpellCheckResponse result = check listenNotesClient->spellcheck(q = "artifical inteligence");
```

**Sample response:**

```json
{
  "corrected_text_html": "<b><i>artificial</i></b> <b><i>intelligence</i></b>",
  "tokens": [
    {
      "token": "artifical",
      "offset": 0,
      "suggestion": "artificial"
    },
    {
      "token": "inteligence",
      "offset": 10,
      "suggestion": "intelligence"
    }
  ]
}
```

</div>
</details>

#### Podcast Browsing

<details>
<summary>Fetch a list of best podcasts by genre</summary>

<div>

Returns a paginated list of top-ranked podcasts, optionally filtered by genre, region, publisher region, language, and explicit content. Useful for building a podcast directory or featured content page.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `genreId` | <code>string</code> | No | Genre id from `GET /genres`. Omit for overall best podcasts |
| `region` | <code>string</code> | No | Country code (e.g., `us`, `gb`) from `GET /regions`. Default: `"us"` |
| `publisherRegion` | <code>string</code> | No | Filter by the country where the podcast is produced |
| `language` | <code>string</code> | No | Filter by podcast language from `GET /languages` |
| `page` | <code>int</code> | No | Page number |
| `safeMode` | <code>0&#124;1</code> | No | Exclude explicit podcasts. Default: `0` |
| `sort` | <code>"recent_added_first"&#124;"oldest_added_first"&#124;"recent_published_first"&#124;"oldest_published_first"&#124;"listen_score"</code> | No | Sort order. Default: `"recent_added_first"` |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `BestPodcastsResponse|error`

**Sample code:**

```ballerina
listennotes:BestPodcastsResponse result = check listenNotesClient->getBestPodcasts(genreId = "157", region = "us");
```

**Sample response:**

```json
{
  "id": 157,
  "name": "Science",
  "total": 500,
  "has_next": true,
  "has_previous": false,
  "page_number": 1,
  "next_page_number": 2,
  "previous_page_number": 0,
  "listennotes_url": "https://www.listennotes.com/best-science-podcasts/",
  "podcasts": [
    {
      "id": "cda18f20f1be4ac7b3cce7d0eb168fff",
      "title": "Radiolab",
      "publisher": "WNYC Studios",
      "image": "https://cdn.listennotes.com/podcasts/radiolab-wnyc-studios.jpg",
      "listen_score": 87,
      "listen_score_global_rank": "0.1%",
      "total_episodes": 800,
      "language": "English",
      "country": "us"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Fetch curated lists of podcasts</summary>

<div>

Returns a paginated collection of curated podcast lists published on the web, each containing a small set of recommended podcasts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `page` | <code>int</code> | No | Page number. Default: `1` |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetCuratedPodcastsResponse|error`

**Sample code:**

```ballerina
listennotes:GetCuratedPodcastsResponse result = check listenNotesClient->getCuratedPodcasts(page = 1);
```

**Sample response:**

```json
{
  "total": 4500,
  "has_next": true,
  "has_previous": false,
  "page_number": 1,
  "next_page_number": 2,
  "previous_page_number": 0,
  "curated_lists": [
    {
      "id": "SDFKduyJ47r",
      "title": "10 Brilliant History Podcasts",
      "description": "A list of must-listen history podcasts.",
      "total": 10,
      "source_domain": "historyhit.com",
      "source_url": "https://www.historyhit.com/best-history-podcasts/",
      "pub_date_ms": 1699401600000,
      "listennotes_url": "https://www.listennotes.com/curated-podcasts/SDFKduyJ47r",
      "podcasts": [
        {
          "id": "abc123",
          "title": "Revolutions",
          "publisher": "Mike Duncan"
        }
      ]
    }
  ]
}
```

</div>
</details>

<details>
<summary>Fetch a curated list of podcasts by id</summary>

<div>

Retrieves the full metadata and complete podcast list for a specific curated list, identified by its id.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Id of the curated list, obtained from `GET /search?type=curated` or `GET /curated_podcasts` |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `CuratedListFull|error`

**Sample code:**

```ballerina
listennotes:CuratedListFull result = check listenNotesClient->getCuratedPodcastById("SDFKduyJ47r");
```

**Sample response:**

```json
{
  "id": "SDFKduyJ47r",
  "title": "10 Brilliant History Podcasts",
  "description": "A list of must-listen history podcasts.",
  "total": 10,
  "source_domain": "historyhit.com",
  "source_url": "https://www.historyhit.com/best-history-podcasts/",
  "pub_date_ms": 1699401600000,
  "listennotes_url": "https://www.listennotes.com/curated-podcasts/SDFKduyJ47r",
  "podcasts": [
    {
      "id": "abc123",
      "title": "Revolutions",
      "publisher": "Mike Duncan",
      "image": "https://cdn.listennotes.com/podcasts/revolutions.jpg",
      "language": "English",
      "total_episodes": 215
    }
  ]
}
```

</div>
</details>

<details>
<summary>Fetch a list of podcast genres</summary>

<div>

Returns all podcast genres supported by Listen Notes. Can be restricted to top-level genres only. Genre ids are used to filter results in search and best-podcasts endpoints.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `topLevelOnly` | <code>0&#124;1</code> | No | Return only top-level genres (`1`) or all genres (`0`). Default: `0` |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetGenresResponse|error`

**Sample code:**

```ballerina
listennotes:GetGenresResponse result = check listenNotesClient->getGenres(topLevelOnly = 1);
```

**Sample response:**

```json
{
  "genres": [
    {
      "id": 93,
      "name": "Business",
      "parent_id": 0
    },
    {
      "id": 67,
      "name": "News",
      "parent_id": 0
    },
    {
      "id": 157,
      "name": "Science",
      "parent_id": 0
    }
  ]
}
```

</div>
</details>

<details>
<summary>Fetch a list of supported countries/regions for best podcasts</summary>

<div>

Returns a map of all country/region codes supported for filtering best podcasts. The keys are country codes (e.g., `us`, `gb`) and the values are display names.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetRegionsResponse|error`

**Sample code:**

```ballerina
listennotes:GetRegionsResponse result = check listenNotesClient->getRegions();
```

**Sample response:**

```json
{
  "regions": {
    "us": "United States",
    "gb": "United Kingdom",
    "ca": "Canada",
    "au": "Australia",
    "in": "India"
  }
}
```

</div>
</details>

<details>
<summary>Fetch a list of supported languages for podcasts</summary>

<div>

Returns all podcast languages supported by Listen Notes. These language values can be used with the `language` query parameter in search and best-podcast endpoints.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetLanguagesResponse|error`

**Sample code:**

```ballerina
listennotes:GetLanguagesResponse result = check listenNotesClient->getLanguages();
```

**Sample response:**

```json
{
  "languages": [
    "English",
    "Spanish",
    "Chinese",
    "German",
    "French",
    "Japanese",
    "Portuguese"
  ]
}
```

</div>
</details>

<details>
<summary>Fetch a random podcast episode</summary>

<div>

Returns a single randomly selected episode from the Listen Notes database. Useful for discovery features or "just hit play" interfaces.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `EpisodeSimple|error`

**Sample code:**

```ballerina
listennotes:EpisodeSimple result = check listenNotesClient->justListen();
```

**Sample response:**

```json
{
  "id": "ea09b575d07341b7bbae69fb64e56b90",
  "title": "How to Learn Anything",
  "audio": "https://cdn.listennotes.com/e/p/ea09b575.mp3",
  "audio_length_sec": 1980,
  "pub_date_ms": 1700352000000,
  "explicit_content": false,
  "listennotes_url": "https://www.listennotes.com/e/ea09b575d07341b7bbae69fb64e56b90",
  "podcast": {
    "id": "cda18f20f1be4ac7b3cce7d0eb168fff",
    "title": "The Tim Ferriss Show",
    "publisher": "Tim Ferriss"
  }
}
```

</div>
</details>

<details>
<summary>Fetch podcasts by a publisher's domain name</summary>

<div>

Returns a paginated list of podcasts published by a specific domain (e.g., `nytimes.com`, `npr.org`). Useful for surfacing all podcasts associated with a particular media organisation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `domainName` | <code>string</code> | Yes | The publisher's domain name (e.g., `nytimes.com`, `npr.org`) |
| `page` | <code>int</code> | No | Page number. Default: `1` |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `PodcastDomainResponse|error`

**Sample code:**

```ballerina
listennotes:PodcastDomainResponse result = check listenNotesClient->getPodcastsByDomainName("npr.org");
```

**Sample response:**

```json
{
  "has_next": true,
  "has_previous": false,
  "page_number": 1,
  "next_page_number": 2,
  "previous_page_number": 0,
  "podcasts": [
    {
      "id": "abc123npr",
      "title": "Fresh Air",
      "publisher": "NPR",
      "image": "https://cdn.listennotes.com/podcasts/fresh-air.jpg",
      "language": "English",
      "total_episodes": 1200,
      "listen_score": 90
    }
  ]
}
```

</div>
</details>

#### Podcast & Episode Metadata

<details>
<summary>Fetch detailed meta data and episodes for a podcast by id</summary>

<div>

Returns full metadata for a podcast including its episodes, publisher, genre, listen score, and more. Supports paginating through episodes using `next_episode_pub_date`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Podcast id obtained from search or best-podcasts endpoints |
| `nextEpisodePubDate` | <code>int</code> | No | Epoch Unix timestamp in milliseconds for episode pagination |
| `sort` | <code>"recent_first"&#124;"oldest_first"</code> | No | Episode sort order. Default: `"recent_first"` |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `PodcastFull|error`

**Sample code:**

```ballerina
listennotes:PodcastFull result = check listenNotesClient->getPodcastById("cda18f20f1be4ac7b3cce7d0eb168fff");
```

**Sample response:**

```json
{
  "id": "cda18f20f1be4ac7b3cce7d0eb168fff",
  "title": "Radiolab",
  "publisher": "WNYC Studios",
  "description": "<p>Radiolab is on a curiosity bender...</p>",
  "image": "https://cdn.listennotes.com/podcasts/radiolab-wnyc-studios.jpg",
  "language": "English",
  "country": "us",
  "type": "episodic",
  "total_episodes": 800,
  "listen_score": 87,
  "listen_score_global_rank": "0.1%",
  "latest_pub_date_ms": 1700438400000,
  "earliest_pub_date_ms": 946684800000,
  "next_episode_pub_date": 1697846400000,
  "genre_ids": [157, 111],
  "listennotes_url": "https://www.listennotes.com/podcasts/radiolab-wnyc-studios-cda18f20/",
  "episodes": [
    {
      "id": "b2e4a1c3f8914d2bb4c3e5a7b0f1d234",
      "title": "The Walls",
      "audio_length_sec": 3120,
      "pub_date_ms": 1700438400000
    }
  ]
}
```

</div>
</details>

<details>
<summary>Request to delete a podcast</summary>

<div>

Submits a deletion request for a podcast from the Listen Notes database. Use `reason=testing` to simulate the request without actually deleting.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Podcast id to delete |
| `reason` | <code>string</code> | No | Reason for deletion (e.g., copyright violation). Use `"testing"` to test without deleting |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `DeletePodcastResponse|error`

**Sample code:**

```ballerina
listennotes:DeletePodcastResponse result = check listenNotesClient->deletePodcastById("cda18f20f1be4ac7b3cce7d0eb168fff", reason = "testing");
```

**Sample response:**

```json
{
  "status": "in review"
}
```

</div>
</details>

<details>
<summary>Batch fetch basic meta data for podcasts</summary>

<div>

Fetches basic metadata for multiple podcasts in a single request using Listen Notes ids, RSS feeds, iTunes ids, or Spotify ids. Optionally returns up to 15 latest episodes per podcast.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>GetPodcastsInBatchForm</code> | Yes | Podcast identifiers and options |
| `payload.ids` | <code>string</code> | No | Comma-separated Listen Notes podcast ids |
| `payload.rsses` | <code>string</code> | No | Comma-separated RSS feed URLs |
| `payload.itunesIds` | <code>string</code> | No | Comma-separated Apple Podcasts (iTunes) ids |
| `payload.spotifyIds` | <code>string</code> | No | Comma-separated Spotify ids |
| `payload.showLatestEpisodes` | <code>0&#124;1</code> | No | Include up to 15 latest episodes sorted by pub_date. Default: `0` |
| `payload.nextEpisodePubDate` | <code>int</code> | No | Epoch Unix timestamp for episode pagination |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetPodcastsInBatchResponse|error`

**Sample code:**

```ballerina
listennotes:GetPodcastsInBatchResponse result = check listenNotesClient->getPodcastsInBatch({ids: "cda18f20f1be4ac7b3cce7d0eb168fff,abc456def789"});
```

**Sample response:**

```json
{
  "podcasts": [
    {
      "id": "cda18f20f1be4ac7b3cce7d0eb168fff",
      "title": "Radiolab",
      "publisher": "WNYC Studios",
      "listen_score": 87,
      "total_episodes": 800
    },
    {
      "id": "abc456def789",
      "title": "Freakonomics Radio",
      "publisher": "Freakonomics Radio + Stitcher",
      "listen_score": 83
    }
  ]
}
```

</div>
</details>

<details>
<summary>Fetch detailed meta data for an episode by id</summary>

<div>

Returns full metadata for a single episode including its audio URL, description, publication date, and parent podcast. The transcript can be included for PRO/ENTERPRISE plan subscribers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Episode id obtained from search or other endpoints |
| `showTranscript` | <code>int</code> | No | Include transcript in response (`1`) or not (`0`). PRO/ENTERPRISE only. Default: `0` |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `EpisodeFull|error`

**Sample code:**

```ballerina
listennotes:EpisodeFull result = check listenNotesClient->getEpisodeById("ea09b575d07341b7bbae69fb64e56b90");
```

**Sample response:**

```json
{
  "id": "ea09b575d07341b7bbae69fb64e56b90",
  "title": "How to Learn Anything",
  "description": "<p>In this episode we explore techniques...</p>",
  "audio": "https://cdn.listennotes.com/e/p/ea09b575.mp3",
  "audio_length_sec": 1980,
  "pub_date_ms": 1700352000000,
  "explicit_content": false,
  "maybe_audio_invalid": false,
  "listennotes_url": "https://www.listennotes.com/e/ea09b575d07341b7bbae69fb64e56b90",
  "listennotes_edit_url": "https://www.listennotes.com/e/edit/ea09b575d07341b7bbae69fb64e56b90",
  "podcast": {
    "id": "cda18f20f1be4ac7b3cce7d0eb168fff",
    "title": "The Tim Ferriss Show",
    "publisher": "Tim Ferriss",
    "listen_score": 85
  }
}
```

</div>
</details>

<details>
<summary>Batch fetch basic meta data for episodes</summary>

<div>

Fetches basic metadata for multiple episodes in a single request using a comma-separated list of episode ids.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>GetEpisodesInBatchForm</code> | Yes | Batch episode request options |
| `payload.ids` | <code>string</code> | Yes | Comma-separated list of episode ids (up to 10) |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetEpisodesInBatchResponse|error`

**Sample code:**

```ballerina
listennotes:GetEpisodesInBatchResponse result = check listenNotesClient->getEpisodesInBatch({ids: "ea09b575d07341b7bbae69fb64e56b90,b8e7b2d4f0e14abdb7d4e4b5a0f1a234"});
```

**Sample response:**

```json
{
  "episodes": [
    {
      "id": "ea09b575d07341b7bbae69fb64e56b90",
      "title": "How to Learn Anything",
      "audio_length_sec": 1980,
      "pub_date_ms": 1700352000000,
      "audio": "https://cdn.listennotes.com/e/p/ea09b575.mp3"
    },
    {
      "id": "b8e7b2d4f0e14abdb7d4e4b5a0f1a234",
      "title": "The Future of AI with Sam Altman",
      "audio_length_sec": 2700,
      "pub_date_ms": 1700611200000
    }
  ]
}
```

</div>
</details>

<details>
<summary>Fetch audience demographics for a podcast</summary>

<div>

Returns audience demographic data for a podcast broken down by region, expressed as percentage ratios. Useful for understanding where a podcast's listeners are located.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Podcast id |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `PodcastAudienceResponse|error`

**Sample code:**

```ballerina
listennotes:PodcastAudienceResponse result = check listenNotesClient->getPodcastAudience("cda18f20f1be4ac7b3cce7d0eb168fff");
```

**Sample response:**

```json
{
  "by_regions": [
    {
      "region": "us",
      "ratio": "62.5%"
    },
    {
      "region": "gb",
      "ratio": "12.3%"
    },
    {
      "region": "ca",
      "ratio": "8.1%"
    }
  ]
}
```

</div>
</details>

#### Recommendations

<details>
<summary>Fetch recommendations for a podcast</summary>

<div>

Returns a list of podcasts recommended based on a given podcast id. Optionally excludes podcasts with explicit content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Podcast id to base recommendations on |
| `safeMode` | <code>0&#124;1</code> | No | Exclude explicit podcasts (`1`). Default: `0` |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetPodcastRecommendationsResponse|error`

**Sample code:**

```ballerina
listennotes:GetPodcastRecommendationsResponse result = check listenNotesClient->getPodcastRecommendations("cda18f20f1be4ac7b3cce7d0eb168fff");
```

**Sample response:**

```json
{
  "recommendations": [
    {
      "id": "def789abc123",
      "title": "Hidden Brain",
      "publisher": "NPR",
      "listen_score": 86,
      "listen_score_global_rank": "0.1%",
      "total_episodes": 350
    },
    {
      "id": "ghi456jkl789",
      "title": "Freakonomics Radio",
      "publisher": "Freakonomics Radio + Stitcher",
      "listen_score": 83
    }
  ]
}
```

</div>
</details>

<details>
<summary>Fetch recommendations for an episode</summary>

<div>

Returns a list of episodes recommended based on a given episode id. Optionally excludes episodes from podcasts with explicit content.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Episode id to base recommendations on |
| `safeMode` | <code>0&#124;1</code> | No | Exclude explicit content (`1`). Default: `0` |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetEpisodeRecommendationsResponse|error`

**Sample code:**

```ballerina
listennotes:GetEpisodeRecommendationsResponse result = check listenNotesClient->getEpisodeRecommendations("ea09b575d07341b7bbae69fb64e56b90");
```

**Sample response:**

```json
{
  "recommendations": [
    {
      "id": "b2e4a1c3f8914d2bb4c3e5a7b0f1d234",
      "title": "The Psychology of Learning",
      "audio_length_sec": 2400,
      "pub_date_ms": 1699315200000,
      "podcast": {
        "id": "def789abc123",
        "title": "Hidden Brain",
        "publisher": "NPR"
      }
    }
  ]
}
```

</div>
</details>

#### Podcast Submission

<details>
<summary>Submit a podcast to Listen Notes database</summary>

<div>

Submits a new podcast via its RSS feed URL for inclusion in the Listen Notes database. If an email is provided, a notification is sent when the podcast is accepted.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SubmitPodcastForm</code> | Yes | Podcast submission payload |
| `payload.rss` | <code>string</code> | Yes | Valid RSS feed URL of the podcast |
| `payload.email` | <code>string</code> | No | Email address to notify when the podcast is accepted |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `SubmitPodcastResponse|error`

**Sample code:**

```ballerina
listennotes:SubmitPodcastResponse result = check listenNotesClient->submitPodcast({rss: "https://feeds.example.com/mypodcast.rss", email: "producer@example.com"});
```

**Sample response:**

```json
{
  "status": "in review",
  "podcast": {
    "id": "new123podcast456",
    "title": "My New Podcast",
    "publisher": "Example Publisher",
    "image": "https://cdn.listennotes.com/podcasts/my-new-podcast.jpg"
  }
}
```

</div>
</details>

<details>
<summary>Refresh RSS feed of a podcast</summary>

<div>

Triggers a refresh of the RSS feed for a podcast identified by its id. Returns the refresh status and the timestamp of the last refresh.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Podcast id whose RSS feed should be refreshed |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `RefreshRssResponse|error`

**Sample code:**

```ballerina
listennotes:RefreshRssResponse result = check listenNotesClient->refreshRss("cda18f20f1be4ac7b3cce7d0eb168fff");
```

**Sample response:**

```json
{
  "status": "refreshing",
  "last_refreshed_at_ms": 1700352000000
}
```

</div>
</details>

#### Playlist Management

<details>
<summary>Fetch a list of your playlists</summary>

<div>

Returns a paginated list of playlists belonging to the authenticated user, with summary metadata including episode and podcast counts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sort` | <code>"recent_added_first"&#124;"oldest_added_first"&#124;"name_a_to_z"&#124;"name_z_to_a"</code> | No | Sort order for playlists. Default: `"recent_added_first"` |
| `page` | <code>int</code> | No | Page number. Default: `1` |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `PlaylistsResponse|error`

**Sample code:**

```ballerina
listennotes:PlaylistsResponse result = check listenNotesClient->getPlaylists(sort = "name_a_to_z");
```

**Sample response:**

```json
{
  "total": 3,
  "has_next": false,
  "has_previous": false,
  "page_number": 1,
  "next_page_number": 2,
  "previous_page_number": 0,
  "playlists": [
    {
      "id": "m1pe7z60bsw",
      "name": "Distributed systems reading list",
      "description": "Best episodes on distributed systems",
      "visibility": "private",
      "type": "episode_list",
      "episode_count": 5,
      "podcast_count": 0,
      "total_audio_length_sec": 18000,
      "listennotes_url": "https://www.listennotes.com/listen/m1pe7z60bsw"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Create a playlist</summary>

<div>

Creates a new playlist for the authenticated user. The playlist can hold episodes, custom audio, or podcasts depending on the `type` setting.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreatePlaylistRequest</code> | Yes | Playlist creation payload |
| `payload.name` | <code>string</code> | Yes | Playlist name (1 to 4096 characters, non-blank; `rss` is reserved) |
| `payload.description` | <code>string</code> | No | Playlist description (up to 4096 characters) |
| `payload.visibility` | <code>"public"&#124;"unlisted"&#124;"private"</code> | No | Who can view the playlist. Default: `"public"` |
| `payload.type` | <code>"episode_list"&#124;"podcast_list"</code> | No | Default view type. Default: `"episode_list"` |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `PlaylistSummary|error`

**Sample code:**

```ballerina
listennotes:PlaylistSummary result = check listenNotesClient->createPlaylist({name: "Distributed systems reading list", visibility: "private"});
```

**Sample response:**

```json
{
  "id": "m1pe7z60bsw",
  "name": "Distributed systems reading list",
  "description": "",
  "visibility": "private",
  "type": "episode_list",
  "episode_count": 0,
  "podcast_count": 0,
  "total_audio_length_sec": 0,
  "listennotes_url": "https://www.listennotes.com/listen/m1pe7z60bsw"
}
```

</div>
</details>

<details>
<summary>Fetch a playlist's info and items (i.e., episodes or podcasts)</summary>

<div>

Returns full details and a paginated list of items for a specific playlist. Items can be episodes, podcasts, or custom audio. The view type (`episode_list` or `podcast_list`) can be overridden per request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | 11-character playlist id (e.g., `m1pe7z60bsw`) |
| `lastTimestampMs` | <code>int</code> | No | Epoch Unix timestamp for item pagination. Default: `0` |
| `sort` | <code>"recent_added_first"&#124;"oldest_added_first"&#124;"recent_published_first"&#124;"oldest_published_first"</code> | No | Item sort order. Default: `"recent_added_first"` |
| `type` | <code>"episode_list"&#124;"podcast_list"</code> | No | View type override; does not change the saved default |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `PlaylistResponse|error`

**Sample code:**

```ballerina
listennotes:PlaylistResponse result = check listenNotesClient->getPlaylistById("m1pe7z60bsw");
```

**Sample response:**

```json
{
  "id": "m1pe7z60bsw",
  "name": "Distributed systems reading list",
  "description": "Best episodes on distributed systems",
  "visibility": "private",
  "type": "episode_list",
  "total": 2,
  "total_audio_length_sec": 7200,
  "last_timestamp_ms": 1700352000000,
  "listennotes_url": "https://www.listennotes.com/listen/m1pe7z60bsw",
  "items": [
    {
      "id": 101,
      "type": "episode",
      "added_at_ms": 1700438400000,
      "notes": "Found by searching for distributed systems",
      "data": {
        "id": "ea09b575d07341b7bbae69fb64e56b90",
        "title": "How to Build a Raft",
        "audio_length_sec": 3600,
        "pub_date_ms": 1700352000000,
        "podcast": {
          "id": "cda18f20f1be4ac7b3cce7d0eb168fff",
          "title": "Software Engineering Daily"
        }
      }
    }
  ]
}
```

</div>
</details>

<details>
<summary>Update playlist metadata</summary>

<div>

Updates the name, description, visibility, or default view type of an existing playlist. Only provided fields are updated.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | 11-character playlist id |
| `payload` | <code>UpdatePlaylistRequest</code> | Yes | Fields to update |
| `payload.name` | <code>string</code> | No | New playlist name (1 to 4096 characters, non-blank) |
| `payload.description` | <code>string</code> | No | New playlist description. An empty string clears it |
| `payload.visibility` | <code>"public"&#124;"unlisted"&#124;"private"</code> | No | New visibility setting |
| `payload.type` | <code>"episode_list"&#124;"podcast_list"</code> | No | New saved default view. Changing it preserves all items |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `PlaylistSummary|error`

**Sample code:**

```ballerina
listennotes:PlaylistSummary result = check listenNotesClient->updatePlaylist("m1pe7z60bsw", {name: "Updated Playlist Name", visibility: "public"});
```

**Sample response:**

```json
{
  "id": "m1pe7z60bsw",
  "name": "Updated Playlist Name",
  "description": "Best episodes on distributed systems",
  "visibility": "public",
  "type": "episode_list",
  "episode_count": 5,
  "podcast_count": 0,
  "total_audio_length_sec": 18000,
  "listennotes_url": "https://www.listennotes.com/listen/m1pe7z60bsw"
}
```

</div>
</details>

<details>
<summary>Delete a playlist</summary>

<div>

Permanently deletes a playlist and all of its saved items and notes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | 11-character playlist id to delete |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `DeletePlaylistResponse|error`

**Sample code:**

```ballerina
listennotes:DeletePlaylistResponse result = check listenNotesClient->deletePlaylist("m1pe7z60bsw");
```

**Sample response:**

```json
{
  "deleted": true,
  "id": "m1pe7z60bsw"
}
```

</div>
</details>

<details>
<summary>Add an episode or podcast to a playlist</summary>

<div>

Adds an episode or a podcast to the specified playlist. Supply either `episodeId` or `podcastId`. Optional notes can be attached to the item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | 11-character playlist id |
| `payload` | <code>AddPlaylistItemRequest</code> | Yes | Item and notes to add |
| `payload.episodeId` | <code>string</code> | No | Episode UUID to add. Supply this or `podcastId` |
| `payload.podcastId` | <code>string</code> | No | Podcast UUID to add. Supply this or `episodeId` |
| `payload.notes` | <code>string</code> | No | Plain-text notes for the item (up to 1024 characters). An empty string clears notes |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `PlaylistItem|error`

**Sample code:**

```ballerina
listennotes:PlaylistItem result = check listenNotesClient->addPlaylistItem("m1pe7z60bsw", {episodeId: "ea09b575d07341b7bbae69fb64e56b90", notes: "Found by searching for distributed systems"});
```

**Sample response:**

```json
{
  "id": 101,
  "type": "episode",
  "added_at_ms": 1700438400000,
  "notes": "Found by searching for distributed systems",
  "data": {
    "id": "ea09b575d07341b7bbae69fb64e56b90",
    "title": "How to Build a Raft",
    "audio_length_sec": 3600,
    "pub_date_ms": 1700352000000,
    "podcast": {
      "id": "cda18f20f1be4ac7b3cce7d0eb168fff",
      "title": "Software Engineering Daily"
    }
  }
}
```

</div>
</details>

<details>
<summary>Update notes for a playlist item</summary>

<div>

Updates the plain-text notes for a specific item in a playlist. Sending an empty string clears existing notes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | 11-character playlist id |
| `itemId` | <code>int</code> | Yes | Integer playlist-item id returned by `GET /playlists/{id}` or the add-item endpoint |
| `payload` | <code>UpdatePlaylistItemNotesRequest</code> | Yes | Updated notes payload |
| `payload.notes` | <code>string</code> | Yes | Plain-text notes (up to 1024 characters). An empty string clears existing notes |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `PlaylistItem|error`

**Sample code:**

```ballerina
listennotes:PlaylistItem result = check listenNotesClient->updatePlaylistItemNotes("m1pe7z60bsw", 101, {notes: "Highly recommended for Raft consensus algorithm overview"});
```

**Sample response:**

```json
{
  "id": 101,
  "type": "episode",
  "added_at_ms": 1700438400000,
  "notes": "Highly recommended for Raft consensus algorithm overview",
  "data": {
    "id": "ea09b575d07341b7bbae69fb64e56b90",
    "title": "How to Build a Raft",
    "audio_length_sec": 3600
  }
}
```

</div>
</details>

<details>
<summary>Remove an item from a playlist</summary>

<div>

Permanently removes a specific item from a playlist by its integer playlist-item id.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | 11-character playlist id |
| `itemId` | <code>int</code> | Yes | Integer playlist-item id returned by `GET /playlists/{id}` or the add-item endpoint |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `DeletePlaylistItemResponse|error`

**Sample code:**

```ballerina
listennotes:DeletePlaylistItemResponse result = check listenNotesClient->deletePlaylistItem("m1pe7z60bsw", 101);
```

**Sample response:**

```json
{
  "deleted": true,
  "id": 101
}
```

</div>
</details>