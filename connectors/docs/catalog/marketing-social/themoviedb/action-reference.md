---
title: Actions
---

# Actions

The connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Access the full TMDB API surface including movies, TV series, people, search, account management, and configuration. |

---

## Client

The `Client` provides access to the full TMDB v3 API surface, covering movies, TV series, people, collections, search, account management, and configuration.

### Configuration

`ConnectionConfig`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:BearerTokenConfig</code> | Required | Bearer token (TMDB Read Access Token) used for authentication |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | HTTP version used by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | Maximum time in seconds to wait for a response |
| `forwarded` | <code>string</code> | <code>"disable"</code> | Setting for `forwarded`/`x-forwarded` header handling |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Redirect-following configuration |
| `poolConfig` | <code>http:PoolConfiguration</code> | Optional | Connection pool configuration |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching configuration |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Compression handling for `accept-encoding` |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | Optional | Circuit breaker configuration |
| `retryConfig` | <code>http:RetryConfig</code> | Optional | Retry configuration |
| `cookieConfig` | <code>http:CookieConfig</code> | Optional | Cookie handling configuration |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | <code>&#123;&#125;</code> | Inbound response size limit configuration |
| `secureSocket` | <code>http:ClientSecureSocket</code> | Optional | SSL/TLS configuration |
| `proxy` | <code>http:ProxyConfig</code> | Optional | Proxy server configuration |
| `socketConfig` | <code>http:ClientSocketConfig</code> | <code>&#123;&#125;</code> | Client socket configuration |
| `validation` | <code>boolean</code> | <code>true</code> | Enables inbound payload validation |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding; treats nil values as optional |

### Initializing the client

```ballerina
import ballerinax/themoviedb;

themoviedb:ConnectionConfig config = {
    auth: {token: "<TMDB_READ_ACCESS_TOKEN>"}
};
themoviedb:Client client = check new (config);
```

### Operations

#### Authentication

<details>
<summary>validateApiKey</summary>

Validates that the configured API key (bearer token) is accepted by TMDB and returns a confirmation status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `ValidateApiKeyResponse|error`

**Sample code:**

```ballerina
themoviedb:ValidateApiKeyResponse result = check client->validateApiKey();
```

**Sample response:**

```json
{
  "success": true,
  "status_code": 1,
  "status_message": "Success."
}
```

</details>

<details>
<summary>createGuestSession</summary>

Creates a new anonymous guest session that can be used to rate content without a registered TMDB account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `CreateGuestSessionResponse|error`

**Sample code:**

```ballerina
themoviedb:CreateGuestSessionResponse result = check client->createGuestSession();
```

**Sample response:**

```json
{
  "success": true,
  "guest_session_id": "2d3b4f5e6a7b8c9d0e1f",
  "expires_at": "2026-12-09 12:00:00 UTC"
}
```

</details>

<details>
<summary>createRequestToken</summary>

Creates a new request token that must be approved by the user before it can be exchanged for a session.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `CreateRequestTokenResponse|error`

**Sample code:**

```ballerina
themoviedb:CreateRequestTokenResponse result = check client->createRequestToken();
```

**Sample response:**

```json
{
  "success": true,
  "expires_at": "2026-12-08 22:30:00 UTC",
  "request_token": "ff5c7eeb5a8870efe3cd7fc5c95d0848b2ce719c"
}
```

</details>

<details>
<summary>createSession</summary>

Exchanges an approved request token for a user session ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateSessionRequest</code> | Yes | Approved request token to exchange |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `CreateSessionResponse|error`

**Sample code:**

```ballerina
themoviedb:CreateSessionRequest payload = {requestToken: "ff5c7eeb5a8870efe3cd7fc5c95d0848b2ce719c"};
themoviedb:CreateSessionResponse result = check client->createSession(payload);
```

**Sample response:**

```json
{
  "success": true,
  "session_id": "79191836ddaa0da3df76a5ffef6f07ad6ab0c641"
}
```

</details>

<details>
<summary>createSessionFromV4Token</summary>

Converts a TMDB v4 user access token into a v3-compatible session ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ConvertSessionRequest</code> | Yes | v4 access token to convert |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `CreateSessionFromV4TokenResponse|error`

**Sample code:**

```ballerina
themoviedb:ConvertSessionRequest payload = {accessToken: "<v4_access_token>"};
themoviedb:CreateSessionFromV4TokenResponse result = check client->createSessionFromV4Token(payload);
```

**Sample response:**

```json
{
  "success": true,
  "session_id": "79191836ddaa0da3df76a5ffef6f07ad6ab0c641"
}
```

</details>

<details>
<summary>validateTokenWithLogin</summary>

Validates a request token using TMDB account credentials (username and password), completing the login-based token approval flow.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>LoginSessionRequest</code> | Yes | Account credentials and request token |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `ValidateTokenWithLoginResponse|error`

**Sample code:**

```ballerina
themoviedb:LoginSessionRequest payload = {
    username: "myuser",
    password: "mypass",
    requestToken: "ff5c7eeb5a8870efe3cd7fc5c95d0848b2ce719c"
};
themoviedb:ValidateTokenWithLoginResponse result = check client->validateTokenWithLogin(payload);
```

**Sample response:**

```json
{
  "success": true,
  "expires_at": "2026-12-08 22:30:00 UTC",
  "request_token": "ff5c7eeb5a8870efe3cd7fc5c95d0848b2ce719c"
}
```

</details>

<details>
<summary>deleteSession</summary>

Deletes (invalidates) an existing user session.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>DeleteSessionRequest</code> | Yes | Session identifier to delete |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `DeleteSessionResponse|error`

**Sample code:**

```ballerina
themoviedb:DeleteSessionRequest payload = {sessionId: "79191836ddaa0da3df76a5ffef6f07ad6ab0c641"};
themoviedb:DeleteSessionResponse result = check client->deleteSession(payload);
```

**Sample response:**

```json
{
  "success": true
}
```

</details>

#### Account Management

<details>
<summary>getAccountDetails</summary>

Retrieves the account details for the specified account, including name, username, language and avatar.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>int</code> | Yes | TMDB account ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.sessionId` | <code>string</code> | No | Session ID for authentication |

**Returns:** `GetAccountDetailsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetAccountDetailsResponse result = check client->getAccountDetails(12345);
```

**Sample response:**

```json
{
  "id": 12345,
  "name": "John Doe",
  "username": "johndoe",
  "iso_639_1": "en",
  "iso_3166_1": "US",
  "include_adult": false,
  "avatar": {
    "gravatar": {"hash": "abc123"},
    "tmdb": {"avatar_path": "/abc.jpg"}
  }
}
```

</details>

<details>
<summary>addFavorite</summary>

Marks or unmarks a movie or TV series as a favorite for the specified account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>int</code> | Yes | TMDB account ID |
| `payload` | <code>FavoriteRequest</code> | Yes | Media item to mark or unmark as a favorite |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.sessionId` | <code>string</code> | No | Session ID for authentication |

**Returns:** `StatusResponse|error`

**Sample code:**

```ballerina
themoviedb:FavoriteRequest payload = {mediaType: "movie", mediaId: 550, favorite: true};
themoviedb:StatusResponse result = check client->addFavorite(12345, payload);
```

**Sample response:**

```json
{
  "status_code": 1,
  "status_message": "Success."
}
```

</details>

<details>
<summary>addToWatchlist</summary>

Adds or removes a movie or TV series from the watchlist of the specified account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>int</code> | Yes | TMDB account ID |
| `payload` | <code>WatchlistRequest</code> | Yes | Media item to add or remove from the watchlist |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.sessionId` | <code>string</code> | No | Session ID for authentication |

**Returns:** `StatusResponse|error`

**Sample code:**

```ballerina
themoviedb:WatchlistRequest payload = {mediaType: "movie", mediaId: 550, watchlist: true};
themoviedb:StatusResponse result = check client->addToWatchlist(12345, payload);
```

**Sample response:**

```json
{
  "status_code": 1,
  "status_message": "Success."
}
```

</details>

<details>
<summary>listFavoriteMovies</summary>

Retrieves a page of movies marked as favorites by the specified account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>int</code> | Yes | TMDB account ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.sessionId` | <code>string</code> | No | Session ID for authentication |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |
| `queries.sortBy` | <code>"created_at.asc"&#124;"created_at.desc"</code> | No | Sort order (default: `"created_at.asc"`) |

**Returns:** `ListFavoriteMoviesResponse|error`

**Sample code:**

```ballerina
themoviedb:ListFavoriteMoviesResponse result = check client->listFavoriteMovies(12345);
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 1,
  "total_results": 2,
  "results": [
    {
      "id": 550,
      "title": "Fight Club",
      "release_date": "1999-10-15",
      "vote_average": 8.4,
      "popularity": 61.4,
      "poster_path": "/pB8BM7pdSp6B6Ih7QZ4DrQ3PmJK.jpg",
      "adult": false
    }
  ]
}
```

</details>

<details>
<summary>listFavoriteTvSeries</summary>

Retrieves a page of TV series marked as favorites by the specified account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>int</code> | Yes | TMDB account ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.sessionId` | <code>string</code> | No | Session ID for authentication |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |
| `queries.sortBy` | <code>string</code> | No | Sort order |

**Returns:** `ListFavoriteTvSeriesResponse|error`

**Sample code:**

```ballerina
themoviedb:ListFavoriteTvSeriesResponse result = check client->listFavoriteTvSeries(12345);
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 1,
  "total_results": 1,
  "results": [
    {
      "id": 1396,
      "name": "Breaking Bad",
      "first_air_date": "2008-01-20",
      "vote_average": 9.5,
      "popularity": 199.3,
      "poster_path": "/ggFHVNu6YYI5L9pCfOacjizRGt.jpg"
    }
  ]
}
```

</details>

<details>
<summary>listAccountLists</summary>

Retrieves a page of custom lists created by the specified account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>int</code> | Yes | TMDB account ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.sessionId` | <code>string</code> | No | Session ID for authentication |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `ListAccountListsResponse|error`

**Sample code:**

```ballerina
themoviedb:ListAccountListsResponse result = check client->listAccountLists(12345);
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 1,
  "total_results": 1,
  "results": [
    {
      "id": "5881",
      "name": "My Watchlist",
      "description": "Movies to watch",
      "item_count": 10,
      "favorite_count": 0,
      "iso_639_1": "en",
      "poster_path": null
    }
  ]
}
```

</details>

<details>
<summary>listRatedMovies</summary>

Retrieves a page of movies rated by the specified account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>int</code> | Yes | TMDB account ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.sessionId` | <code>string</code> | No | Session ID for authentication |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |
| `queries.sortBy` | <code>string</code> | No | Sort order |

**Returns:** `ListRatedMoviesResponse|error`

**Sample code:**

```ballerina
themoviedb:ListRatedMoviesResponse result = check client->listRatedMovies(12345);
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 1,
  "total_results": 1,
  "results": [
    {
      "id": 550,
      "title": "Fight Club",
      "rating": 9,
      "release_date": "1999-10-15",
      "vote_average": 8.4,
      "adult": false
    }
  ]
}
```

</details>

<details>
<summary>listRatedTvSeries</summary>

Retrieves a page of TV series rated by the specified account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>int</code> | Yes | TMDB account ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.sessionId` | <code>string</code> | No | Session ID for authentication |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |
| `queries.sortBy` | <code>string</code> | No | Sort order |

**Returns:** `ListRatedTvSeriesResponse|error`

**Sample code:**

```ballerina
themoviedb:ListRatedTvSeriesResponse result = check client->listRatedTvSeries(12345);
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 1,
  "total_results": 1,
  "results": [
    {
      "id": 1396,
      "name": "Breaking Bad",
      "rating": 10,
      "first_air_date": "2008-01-20",
      "vote_average": 9.5,
      "adult": false
    }
  ]
}
```

</details>

<details>
<summary>listRatedTvEpisodes</summary>

Retrieves a page of TV episodes rated by the specified account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>int</code> | Yes | TMDB account ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.sessionId` | <code>string</code> | No | Session ID for authentication |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |
| `queries.sortBy` | <code>string</code> | No | Sort order |

**Returns:** `ListRatedTvEpisodesResponse|error`

**Sample code:**

```ballerina
themoviedb:ListRatedTvEpisodesResponse result = check client->listRatedTvEpisodes(12345);
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 1,
  "total_results": 1,
  "results": [
    {
      "id": 62085,
      "name": "Pilot",
      "episode_number": 1,
      "season_number": 1,
      "show_id": 1396,
      "rating": 9,
      "air_date": "2008-01-20",
      "vote_average": 7.8
    }
  ]
}
```

</details>

<details>
<summary>listWatchlistMovies</summary>

Retrieves a page of movies on the specified account's watchlist.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>int</code> | Yes | TMDB account ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.sessionId` | <code>string</code> | No | Session ID for authentication |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |
| `queries.sortBy` | <code>string</code> | No | Sort order |

**Returns:** `ListWatchlistMoviesResponse|error`

**Sample code:**

```ballerina
themoviedb:ListWatchlistMoviesResponse result = check client->listWatchlistMovies(12345);
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 1,
  "total_results": 1,
  "results": [
    {
      "id": 603,
      "title": "The Matrix",
      "release_date": "1999-03-31",
      "vote_average": 8.2,
      "adult": false
    }
  ]
}
```

</details>

<details>
<summary>listWatchlistTvSeries</summary>

Retrieves a page of TV series on the specified account's watchlist.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `accountId` | <code>int</code> | Yes | TMDB account ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.sessionId` | <code>string</code> | No | Session ID for authentication |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |
| `queries.sortBy` | <code>string</code> | No | Sort order |

**Returns:** `ListWatchlistTvSeriesResponse|error`

**Sample code:**

```ballerina
themoviedb:ListWatchlistTvSeriesResponse result = check client->listWatchlistTvSeries(12345);
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 1,
  "total_results": 1,
  "results": [
    {
      "id": 1396,
      "name": "Breaking Bad",
      "first_air_date": "2008-01-20",
      "vote_average": 9.5,
      "adult": false
    }
  ]
}
```

</details>

#### Certifications

<details>
<summary>listMovieCertifications</summary>

Retrieves the official content certifications used for movies, grouped by country code.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `CertificationListResponse|error`

**Sample code:**

```ballerina
themoviedb:CertificationListResponse result = check client->listMovieCertifications();
```

**Sample response:**

```json
{
  "certifications": {
    "US": [
      {"certification": "G", "meaning": "All ages admitted.", "order": 1},
      {"certification": "PG", "meaning": "Parental guidance suggested.", "order": 2},
      {"certification": "R", "meaning": "Restricted.", "order": 4}
    ]
  }
}
```

</details>

<details>
<summary>listTvCertifications</summary>

Retrieves the official content certifications used for TV series, grouped by country code.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `CertificationListResponse|error`

**Sample code:**

```ballerina
themoviedb:CertificationListResponse result = check client->listTvCertifications();
```

**Sample response:**

```json
{
  "certifications": {
    "US": [
      {"certification": "TV-Y", "meaning": "All children.", "order": 1},
      {"certification": "TV-MA", "meaning": "Mature audience only.", "order": 6}
    ]
  }
}
```

</details>

#### Changes

<details>
<summary>listMovieChanges</summary>

Retrieves a page of movie IDs that have changed within the specified date range (maximum 14 days).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.startDate` | <code>string</code> | No | Start date filter (YYYY-MM-DD) |
| `queries.endDate` | <code>string</code> | No | End date filter (YYYY-MM-DD) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `ListMovieChangesResponse|error`

**Sample code:**

```ballerina
themoviedb:ListMovieChangesResponse result = check client->listMovieChanges(startDate = "2026-12-01");
```

**Sample response:**

```json
{
  "results": [
    {"id": 550, "adult": false},
    {"id": 603, "adult": false}
  ],
  "page": 1,
  "total_pages": 10,
  "total_results": 200
}
```

</details>

<details>
<summary>listPersonChanges</summary>

Retrieves a page of person IDs that have changed within the specified date range (maximum 14 days).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.startDate` | <code>string</code> | No | Start date filter (YYYY-MM-DD) |
| `queries.endDate` | <code>string</code> | No | End date filter (YYYY-MM-DD) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `ListPersonChangesResponse|error`

**Sample code:**

```ballerina
themoviedb:ListPersonChangesResponse result = check client->listPersonChanges(startDate = "2026-12-01");
```

**Sample response:**

```json
{
  "results": [
    {"id": 6384, "adult": false}
  ],
  "page": 1,
  "total_pages": 5,
  "total_results": 100
}
```

</details>

<details>
<summary>listTvChanges</summary>

Retrieves a page of TV series IDs that have changed within the specified date range (maximum 14 days).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.startDate` | <code>string</code> | No | Start date filter (YYYY-MM-DD) |
| `queries.endDate` | <code>string</code> | No | End date filter (YYYY-MM-DD) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `ListTvChangesResponse|error`

**Sample code:**

```ballerina
themoviedb:ListTvChangesResponse result = check client->listTvChanges(startDate = "2026-12-01");
```

**Sample response:**

```json
{
  "results": [
    {"id": 1396, "adult": false}
  ],
  "page": 1,
  "total_pages": 3,
  "total_results": 60
}
```

</details>

#### Collections

<details>
<summary>getCollectionDetails</summary>

Retrieves the details of a collection, including its overview and the list of movies it contains.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `collectionId` | <code>int</code> | Yes | TMDB collection ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |

**Returns:** `GetCollectionDetailsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetCollectionDetailsResponse result = check client->getCollectionDetails(10);
```

**Sample response:**

```json
{
  "id": 10,
  "name": "Star Wars Collection",
  "overview": "The ultimate sci-fi saga.",
  "poster_path": "/r8Ph5MYXL04Qzu4QBbq2KjqwtkQ.jpg",
  "backdrop_path": "/d8duYyyC9J5T825Hg7grmaabfxQ.jpg",
  "parts": [
    {
      "id": 11,
      "title": "Star Wars",
      "release_date": "1977-05-25",
      "adult": false
    }
  ]
}
```

</details>

<details>
<summary>getCollectionImages</summary>

Retrieves the backdrops and posters associated with a collection.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `collectionId` | <code>int</code> | Yes | TMDB collection ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.includeImageLanguage` | <code>string</code> | No | Comma-separated ISO-639-1 language codes to include |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code |

**Returns:** `GetCollectionImagesResponse|error`

**Sample code:**

```ballerina
themoviedb:GetCollectionImagesResponse result = check client->getCollectionImages(10);
```

**Sample response:**

```json
{
  "id": 10,
  "backdrops": [
    {
      "aspect_ratio": 1.778,
      "file_path": "/d8duYyyC9J5T825Hg7grmaabfxQ.jpg",
      "width": 1920,
      "height": 1080,
      "vote_average": 5.3,
      "vote_count": 2
    }
  ],
  "posters": []
}
```

</details>

<details>
<summary>getCollectionTranslations</summary>

Retrieves the translated names and overviews of a collection across all supported languages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `collectionId` | <code>int</code> | Yes | TMDB collection ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetCollectionTranslationsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetCollectionTranslationsResponse result = check client->getCollectionTranslations(10);
```

**Sample response:**

```json
{
  "id": 10,
  "translations": [
    {
      "iso_3166_1": "DE",
      "iso_639_1": "de",
      "name": "Deutsch",
      "english_name": "German",
      "data": {"title": "Star Wars Kollektion", "overview": "..."}
    }
  ]
}
```

</details>

#### Companies

<details>
<summary>getCompanyDetails</summary>

Retrieves the details of a production company, including its headquarters, homepage, and parent company.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `companyId` | <code>int</code> | Yes | TMDB company ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetCompanyDetailsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetCompanyDetailsResponse result = check client->getCompanyDetails(1);
```

**Sample response:**

```json
{
  "id": 1,
  "name": "Lucasfilm Ltd.",
  "description": "",
  "headquarters": "San Francisco, California",
  "homepage": "http://www.lucasfilm.com",
  "logo_path": "/ikxiyiqyjNiH6CdWxLSqxLnM7xe.png",
  "origin_country": "US",
  "parent_company": null
}
```

</details>

<details>
<summary>getCompanyAlternativeNames</summary>

Retrieves the alternative names of a production company.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `companyId` | <code>int</code> | Yes | TMDB company ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetCompanyAlternativeNamesResponse|error`

**Sample code:**

```ballerina
themoviedb:GetCompanyAlternativeNamesResponse result = check client->getCompanyAlternativeNames(1);
```

**Sample response:**

```json
{
  "id": 1,
  "results": [
    {"name": "Lucas Films", "type": ""}
  ]
}
```

</details>

<details>
<summary>getCompanyImages</summary>

Retrieves the logos of a production company.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `companyId` | <code>int</code> | Yes | TMDB company ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetCompanyImagesResponse|error`

**Sample code:**

```ballerina
themoviedb:GetCompanyImagesResponse result = check client->getCompanyImages(1);
```

**Sample response:**

```json
{
  "id": 1,
  "logos": [
    {
      "aspect_ratio": 2.487,
      "file_path": "/ikxiyiqyjNiH6CdWxLSqxLnM7xe.png",
      "file_type": ".png",
      "vote_average": 5.3,
      "vote_count": 2,
      "width": 2000,
      "height": 804
    }
  ]
}
```

</details>

#### Configuration

<details>
<summary>getConfiguration</summary>

Retrieves the TMDB API configuration, including the base URLs and available sizes for building image paths, and the list of change keys.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetConfigurationResponse|error`

**Sample code:**

```ballerina
themoviedb:GetConfigurationResponse result = check client->getConfiguration();
```

**Sample response:**

```json
{
  "images": {
    "base_url": "http://image.tmdb.org/t/p/",
    "secure_base_url": "https://image.tmdb.org/t/p/",
    "backdrop_sizes": ["w300", "w780", "w1280", "original"],
    "poster_sizes": ["w92", "w154", "w185", "w342", "w500", "w780", "original"]
  },
  "change_keys": ["adult", "air_date", "budget", "genres"]
}
```

</details>

<details>
<summary>listConfigurationCountries</summary>

Retrieves the list of countries used across TMDB, optionally translated to the specified language.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |

**Returns:** `ListConfigurationCountriesResponse[]|error`

**Sample code:**

```ballerina
themoviedb:ListConfigurationCountriesResponse[] result = check client->listConfigurationCountries();
```

**Sample response:**

```json
[
  {"iso_3166_1": "US", "english_name": "United States of America", "native_name": "United States"},
  {"iso_3166_1": "GB", "english_name": "United Kingdom", "native_name": "United Kingdom"}
]
```

</details>

<details>
<summary>listConfigurationJobs</summary>

Retrieves the list of departments and the jobs within each department used to categorise crew members.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `ListConfigurationJobsResponse[]|error`

**Sample code:**

```ballerina
themoviedb:ListConfigurationJobsResponse[] result = check client->listConfigurationJobs();
```

**Sample response:**

```json
[
  {
    "department": "Directing",
    "jobs": ["Director", "Co-Director", "Assistant Director"]
  }
]
```

</details>

<details>
<summary>listConfigurationLanguages</summary>

Retrieves the list of languages used across TMDB.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `ListConfigurationLanguagesResponse[]|error`

**Sample code:**

```ballerina
themoviedb:ListConfigurationLanguagesResponse[] result = check client->listConfigurationLanguages();
```

**Sample response:**

```json
[
  {"iso_639_1": "en", "english_name": "English", "name": "English"},
  {"iso_639_1": "fr", "english_name": "French", "name": "Français"}
]
```

</details>

<details>
<summary>listPrimaryTranslations</summary>

Retrieves the list of primary translation locale codes supported by TMDB (e.g., `"en-US"`, `"fr-FR"`).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `string[]|error`

**Sample code:**

```ballerina
string[] result = check client->listPrimaryTranslations();
```

**Sample response:**

```json
["af-ZA", "ar-AE", "de-DE", "en-US", "es-ES", "fr-FR", "ja-JP", "zh-CN"]
```

</details>

<details>
<summary>listConfigurationTimezones</summary>

Retrieves the list of timezones grouped by country code.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `ListConfigurationTimezonesResponse[]|error`

**Sample code:**

```ballerina
themoviedb:ListConfigurationTimezonesResponse[] result = check client->listConfigurationTimezones();
```

**Sample response:**

```json
[
  {
    "iso_3166_1": "US",
    "zones": ["America/New_York", "America/Chicago", "America/Los_Angeles"]
  }
]
```

</details>

#### Credits

<details>
<summary>getCreditDetails</summary>

Retrieves the details of a specific credit entry, including the person and the media item it relates to.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `creditId` | <code>string</code> | Yes | TMDB credit ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |

**Returns:** `GetCreditDetailsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetCreditDetailsResponse result = check client->getCreditDetails("5256c8b219c2956ff6047cd8");
```

**Sample response:**

```json
{
  "credit_type": "cast",
  "department": "Acting",
  "job": "Actor",
  "media_type": "movie",
  "id": "5256c8b219c2956ff6047cd8",
  "person": {
    "id": 819,
    "name": "Edward Norton",
    "profile_path": "/8nytsqL59SFJTVYVrN72k6qkGgJ.jpg"
  }
}
```

</details>

#### Discover

<details>
<summary>discoverMovies</summary>

Discovers movies matching a set of filters such as genres, release dates, ratings, and watch providers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.sortBy` | <code>string</code> | No | Sort order (default: `"popularity.desc"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |
| `queries.withGenres` | <code>string</code> | No | Comma- or pipe-separated genre IDs |
| `queries.primaryReleaseDateGte` | <code>string</code> | No | Filter by minimum primary release date |
| `queries.year` | <code>int</code> | No | Filter by release year |
| `queries.withCast` | <code>string</code> | No | Comma- or pipe-separated person IDs |
| `queries.watchRegion` | <code>string</code> | No | ISO 3166-1 region for watch provider filtering |
| `queries.withWatchProviders` | <code>string</code> | No | Watch provider IDs to filter by |

**Returns:** `DiscoverMoviesResponse|error`

**Sample code:**

```ballerina
themoviedb:DiscoverMoviesResponse result = check client->discoverMovies(sortBy = "vote_average.desc", withGenres = "28");
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 500,
  "total_results": 10000,
  "results": [
    {
      "id": 550,
      "title": "Fight Club",
      "release_date": "1999-10-15",
      "vote_average": 8.4,
      "popularity": 61.4,
      "adult": false
    }
  ]
}
```

</details>

<details>
<summary>discoverTvSeries</summary>

Discovers TV series matching a set of filters such as genres, air dates, ratings, networks, and watch providers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.sortBy` | <code>string</code> | No | Sort order (default: `"popularity.desc"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |
| `queries.withGenres` | <code>string</code> | No | Comma- or pipe-separated genre IDs |
| `queries.watchRegion` | <code>string</code> | No | ISO 3166-1 region for watch provider filtering |
| `queries.withWatchProviders` | <code>string</code> | No | Watch provider IDs to filter by |
| `queries.timezone` | <code>string</code> | No | Timezone for filtering |

**Returns:** `DiscoverTvSeriesResponse|error`

**Sample code:**

```ballerina
themoviedb:DiscoverTvSeriesResponse result = check client->discoverTvSeries(withGenres = "18", sortBy = "vote_average.desc");
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 200,
  "total_results": 4000,
  "results": [
    {
      "id": 1396,
      "name": "Breaking Bad",
      "first_air_date": "2008-01-20",
      "vote_average": 9.5,
      "popularity": 199.3
    }
  ]
}
```

</details>

#### Find

<details>
<summary>findByExternalId</summary>

Looks up movies, TV series, seasons, episodes, and people by an external ID from sources such as IMDb, TVDB, or social media platforms.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | The external ID to look up |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.externalSource` | <code>"imdb_id"&#124;"facebook_id"&#124;"instagram_id"&#124;"tvdb_id"&#124;"tiktok_id"&#124;"twitter_id"&#124;"wikidata_id"&#124;"youtube_id"</code> | Yes | The external source identifier type |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |

**Returns:** `FindByExternalIdResponse|error`

**Sample code:**

```ballerina
themoviedb:FindByExternalIdResponse result = check client->findByExternalId("tt0137523", externalSource = "imdb_id");
```

**Sample response:**

```json
{
  "movie_results": [
    {
      "id": 550,
      "title": "Fight Club",
      "release_date": "1999-10-15",
      "adult": false
    }
  ],
  "tv_results": [],
  "person_results": [],
  "tv_episode_results": [],
  "tv_season_results": []
}
```

</details>

#### Genres

<details>
<summary>listMovieGenres</summary>

Retrieves the official list of movie genres.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |

**Returns:** `ListMovieGenresResponse|error`

**Sample code:**

```ballerina
themoviedb:ListMovieGenresResponse result = check client->listMovieGenres();
```

**Sample response:**

```json
{
  "genres": [
    {"id": 28, "name": "Action"},
    {"id": 12, "name": "Adventure"},
    {"id": 16, "name": "Animation"},
    {"id": 18, "name": "Drama"}
  ]
}
```

</details>

<details>
<summary>listTvGenres</summary>

Retrieves the official list of TV genres.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |

**Returns:** `ListTvGenresResponse|error`

**Sample code:**

```ballerina
themoviedb:ListTvGenresResponse result = check client->listTvGenres();
```

**Sample response:**

```json
{
  "genres": [
    {"id": 10759, "name": "Action & Adventure"},
    {"id": 16, "name": "Animation"},
    {"id": 35, "name": "Comedy"},
    {"id": 18, "name": "Drama"}
  ]
}
```

</details>

#### Guest Sessions

<details>
<summary>listGuestRatedMovies</summary>

Retrieves a page of movies rated during the specified guest session.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `guestSessionId` | <code>string</code> | Yes | The guest session ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |
| `queries.sortBy` | <code>"created_at.asc"&#124;"created_at.desc"</code> | No | Sort order |

**Returns:** `ListGuestRatedMoviesResponse|error`

**Sample code:**

```ballerina
themoviedb:ListGuestRatedMoviesResponse result = check client->listGuestRatedMovies("2d3b4f5e6a7b8c9d0e1f");
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 1,
  "total_results": 1,
  "results": [
    {
      "id": 550,
      "title": "Fight Club",
      "rating": 8.0,
      "release_date": "1999-10-15",
      "vote_average": 8.4,
      "adult": false
    }
  ]
}
```

</details>

<details>
<summary>listGuestRatedTvSeries</summary>

Retrieves a page of TV series rated during the specified guest session.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `guestSessionId` | <code>string</code> | Yes | The guest session ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |
| `queries.sortBy` | <code>"created_at.asc"&#124;"created_at.desc"</code> | No | Sort order |

**Returns:** `ListGuestRatedTvSeriesResponse|error`

**Sample code:**

```ballerina
themoviedb:ListGuestRatedTvSeriesResponse result = check client->listGuestRatedTvSeries("2d3b4f5e6a7b8c9d0e1f");
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 1,
  "total_results": 1,
  "results": [
    {
      "id": 1396,
      "name": "Breaking Bad",
      "rating": 9,
      "first_air_date": "2008-01-20",
      "vote_average": 9.5
    }
  ]
}
```

</details>

<details>
<summary>listGuestRatedTvEpisodes</summary>

Retrieves a page of TV episodes rated during the specified guest session.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `guestSessionId` | <code>string</code> | Yes | The guest session ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |
| `queries.sortBy` | <code>string</code> | No | Sort order |

**Returns:** `ListGuestRatedTvEpisodesResponse|error`

**Sample code:**

```ballerina
themoviedb:ListGuestRatedTvEpisodesResponse result = check client->listGuestRatedTvEpisodes("2d3b4f5e6a7b8c9d0e1f");
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 1,
  "total_results": 1,
  "results": [
    {
      "id": 62085,
      "name": "Pilot",
      "episode_number": 1,
      "season_number": 1,
      "show_id": 1396,
      "rating": 8.5,
      "air_date": "2008-01-20",
      "vote_average": 7.8
    }
  ]
}
```

</details>

#### Keywords

<details>
<summary>getKeywordDetails</summary>

Retrieves the details of a keyword, including its ID and name.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `keywordId` | <code>int</code> | Yes | TMDB keyword ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetKeywordDetailsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetKeywordDetailsResponse result = check client->getKeywordDetails(1721);
```

**Sample response:**

```json
{
  "id": 1721,
  "name": "fight"
}
```

</details>

<details>
<summary>listKeywordMovies</summary>

Retrieves a page of movies tagged with the specified keyword.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `keywordId` | <code>int</code> | Yes | TMDB keyword ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.includeAdult` | <code>boolean</code> | No | Include adult content (default: `false`) |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `ListKeywordMoviesResponse|error`

**Sample code:**

```ballerina
themoviedb:ListKeywordMoviesResponse result = check client->listKeywordMovies(1721);
```

**Sample response:**

```json
{
  "id": 1721,
  "page": 1,
  "total_pages": 2,
  "total_results": 30,
  "results": [
    {
      "id": 550,
      "title": "Fight Club",
      "release_date": "1999-10-15",
      "vote_average": 8.4,
      "adult": false
    }
  ]
}
```

</details>

#### Custom Lists

<details>
<summary>createList</summary>

Creates a new custom list for the authenticated user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateListRequest</code> | Yes | Name, description, and language of the new list |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.sessionId` | <code>string</code> | Yes | Session ID for authentication |

**Returns:** `CreateListResponse|error`

**Sample code:**

```ballerina
themoviedb:CreateListRequest payload = {name: "My Favourites", description: "Top picks", language: "en"};
themoviedb:CreateListResponse result = check client->createList(payload, sessionId = "79191836ddaa0da3df76a5ffef6f07ad6ab0c641");
```

**Sample response:**

```json
{
  "status_message": "The item/record was created successfully.",
  "success": true,
  "status_code": 1,
  "list_id": 5881
}
```

</details>

<details>
<summary>getListDetails</summary>

Retrieves the details of a custom list, including its items, creator, and item count.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `listId` | <code>int</code> | Yes | TMDB list ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `GetListDetailsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetListDetailsResponse result = check client->getListDetails(5881);
```

**Sample response:**

```json
{
  "id": "5881",
  "name": "My Favourites",
  "description": "Top picks",
  "created_by": "johndoe",
  "iso_639_1": "en",
  "item_count": 2,
  "favorite_count": 0,
  "poster_path": null,
  "items": [
    {"id": 550, "title": "Fight Club", "media_type": "movie"}
  ]
}
```

</details>

<details>
<summary>addMovieToList</summary>

Adds a movie to the specified custom list.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `listId` | <code>int</code> | Yes | TMDB list ID |
| `payload` | <code>ListItemRequest</code> | Yes | Movie to add to the list |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.sessionId` | <code>string</code> | Yes | Session ID for authentication |

**Returns:** `ListStatusResponse|error`

**Sample code:**

```ballerina
themoviedb:ListItemRequest payload = {mediaId: 550};
themoviedb:ListStatusResponse result = check client->addMovieToList(5881, payload, sessionId = "79191836ddaa0da3df76a5ffef6f07ad6ab0c641");
```

**Sample response:**

```json
{
  "status_message": "The item/record was updated successfully.",
  "status_code": 12
}
```

</details>

<details>
<summary>removeMovieFromList</summary>

Removes a movie from the specified custom list.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `listId` | <code>int</code> | Yes | TMDB list ID |
| `payload` | <code>ListItemRequest</code> | Yes | Movie to remove from the list |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.sessionId` | <code>string</code> | Yes | Session ID for authentication |

**Returns:** `DeleteStatusResponse|error`

**Sample code:**

```ballerina
themoviedb:ListItemRequest payload = {mediaId: 550};
themoviedb:DeleteStatusResponse result = check client->removeMovieFromList(5881, payload, sessionId = "79191836ddaa0da3df76a5ffef6f07ad6ab0c641");
```

**Sample response:**

```json
{
  "status_message": "The item/record was deleted successfully.",
  "status_code": 13
}
```

</details>

<details>
<summary>checkListItemStatus</summary>

Checks whether a specific movie is already present on the specified custom list.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `listId` | <code>int</code> | Yes | TMDB list ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.movieId` | <code>int</code> | No | TMDB movie ID to check |

**Returns:** `CheckListItemStatusResponse|error`

**Sample code:**

```ballerina
themoviedb:CheckListItemStatusResponse result = check client->checkListItemStatus(5881, movieId = 550);
```

**Sample response:**

```json
{
  "id": 5881,
  "item_present": true
}
```

</details>

<details>
<summary>clearList</summary>

Removes all items from the specified custom list. The `confirm` query parameter must be set to `true` for the operation to proceed.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `listId` | <code>int</code> | Yes | TMDB list ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.confirm` | <code>boolean</code> | Yes | Must be `true` to confirm clearing (default: `false`) |
| `queries.sessionId` | <code>string</code> | Yes | Session ID for authentication |

**Returns:** `ListStatusResponse|error`

**Sample code:**

```ballerina
themoviedb:ListStatusResponse result = check client->clearList(5881, confirm = true, sessionId = "79191836ddaa0da3df76a5ffef6f07ad6ab0c641");
```

**Sample response:**

```json
{
  "status_message": "The item/record was updated successfully.",
  "status_code": 12
}
```

</details>

<details>
<summary>deleteList</summary>

Permanently deletes the specified custom list.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `listId` | <code>int</code> | Yes | TMDB list ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.sessionId` | <code>string</code> | Yes | Session ID for authentication |

**Returns:** `ListStatusResponse|error`

**Sample code:**

```ballerina
themoviedb:ListStatusResponse result = check client->deleteList(5881, sessionId = "79191836ddaa0da3df76a5ffef6f07ad6ab0c641");
```

**Sample response:**

```json
{
  "status_message": "The item/record was deleted successfully.",
  "status_code": 13
}
```

</details>

#### Movies

<details>
<summary>getMovieDetails</summary>

Retrieves the full details of a movie, including genres, runtime, production companies, and revenue.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `movieId` | <code>int</code> | Yes | TMDB movie ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.appendToResponse` | <code>string</code> | No | Comma-separated list of sub-requests to append (max 20) |

**Returns:** `GetMovieDetailsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetMovieDetailsResponse result = check client->getMovieDetails(550);
```

**Sample response:**

```json
{
  "id": 550,
  "title": "Fight Club",
  "original_title": "Fight Club",
  "overview": "A ticking-time-bomb insomniac and a slippery soap salesman channel primal male aggression into a shocking new form of therapy.",
  "release_date": "1999-10-15",
  "runtime": 139,
  "budget": 63000000,
  "revenue": 101209702,
  "vote_average": 8.433,
  "vote_count": 28000,
  "popularity": 61.4,
  "status": "Released",
  "adult": false,
  "genres": [{"id": 18, "name": "Drama"}, {"id": 53, "name": "Thriller"}]
}
```

</details>

<details>
<summary>getMovieAccountStates</summary>

Retrieves the favorite, rating, and watchlist state of a movie for the authenticated account or guest session.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `movieId` | <code>int</code> | Yes | TMDB movie ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.sessionId` | <code>string</code> | No | Session ID for authentication |
| `queries.guestSessionId` | <code>string</code> | No | Guest session ID |

**Returns:** `AccountStatesResponse|error`

**Sample code:**

```ballerina
themoviedb:AccountStatesResponse result = check client->getMovieAccountStates(550, sessionId = "79191836ddaa0da3df76a5ffef6f07ad6ab0c641");
```

**Sample response:**

```json
{
  "id": 550,
  "favorite": true,
  "watchlist": false,
  "rated": {"value": 9}
}
```

</details>

<details>
<summary>getMovieAlternativeTitles</summary>

Retrieves the alternative titles of a movie, organized by country.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `movieId` | <code>int</code> | Yes | TMDB movie ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.country` | <code>string</code> | No | ISO 3166-1 country code to filter results |

**Returns:** `GetMovieAlternativeTitlesResponse|error`

**Sample code:**

```ballerina
themoviedb:GetMovieAlternativeTitlesResponse result = check client->getMovieAlternativeTitles(550);
```

**Sample response:**

```json
{
  "id": 550,
  "titles": [
    {"iso_3166_1": "DE", "title": "Fight Club", "type": ""},
    {"iso_3166_1": "BR", "title": "Clube da Luta", "type": ""}
  ]
}
```

</details>

<details>
<summary>getMovieChanges</summary>

Retrieves the data changes made to a movie within the specified date range.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `movieId` | <code>int</code> | Yes | TMDB movie ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.startDate` | <code>string</code> | No | Start date filter (YYYY-MM-DD) |
| `queries.endDate` | <code>string</code> | No | End date filter (YYYY-MM-DD) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `GetMovieChangesResponse|error`

**Sample code:**

```ballerina
themoviedb:GetMovieChangesResponse result = check client->getMovieChanges(550);
```

**Sample response:**

```json
{
  "changes": [
    {
      "key": "poster",
      "items": [
        {
          "id": "5a0b2c3d4e5f",
          "action": "added",
          "time": "2026-12-01 10:00:00 UTC",
          "value": {"file_path": "/newposter.jpg"}
        }
      ]
    }
  ]
}
```

</details>

<details>
<summary>getMovieCredits</summary>

Retrieves the full cast and crew of a movie.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `movieId` | <code>int</code> | Yes | TMDB movie ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |

**Returns:** `GetMovieCreditsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetMovieCreditsResponse result = check client->getMovieCredits(550);
```

**Sample response:**

```json
{
  "id": 550,
  "cast": [
    {
      "id": 819,
      "name": "Edward Norton",
      "character": "The Narrator",
      "order": 0,
      "profile_path": "/8nytsqL59SFJTVYVrN72k6qkGgJ.jpg",
      "adult": false
    }
  ],
  "crew": [
    {
      "id": 7467,
      "name": "David Fincher",
      "department": "Directing",
      "job": "Director",
      "profile_path": "/tpEczFclQZeKAiCeKZZ6kFe3SFM.jpg"
    }
  ]
}
```

</details>

<details>
<summary>getMovieExternalIds</summary>

Retrieves the external IDs for a movie, such as the IMDb ID and social media identifiers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `movieId` | <code>int</code> | Yes | TMDB movie ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetMovieExternalIdsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetMovieExternalIdsResponse result = check client->getMovieExternalIds(550);
```

**Sample response:**

```json
{
  "id": 550,
  "imdb_id": "tt0137523",
  "facebook_id": "FightClubMovie",
  "twitter_id": null,
  "wikidata_id": null
}
```

</details>

<details>
<summary>getMovieImages</summary>

Retrieves the backdrops, logos, and posters available for a movie.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `movieId` | <code>int</code> | Yes | TMDB movie ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code |
| `queries.includeImageLanguage` | <code>string</code> | No | Comma-separated ISO-639-1 language codes to include |

**Returns:** `MediaImagesResponse|error`

**Sample code:**

```ballerina
themoviedb:MediaImagesResponse result = check client->getMovieImages(550);
```

**Sample response:**

```json
{
  "id": 550,
  "backdrops": [
    {
      "aspect_ratio": 1.778,
      "file_path": "/backdrop.jpg",
      "width": 1920,
      "height": 1080,
      "vote_average": 5.3,
      "vote_count": 4
    }
  ],
  "posters": [
    {
      "aspect_ratio": 0.667,
      "file_path": "/pB8BM7pdSp6B6Ih7QZ4DrQ3PmJK.jpg",
      "width": 1000,
      "height": 1500,
      "vote_average": 5.3,
      "vote_count": 7
    }
  ],
  "logos": []
}
```

</details>

<details>
<summary>getMovieKeywords</summary>

Retrieves the keywords associated with a movie.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `movieId` | <code>int</code> | Yes | TMDB movie ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetMovieKeywordsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetMovieKeywordsResponse result = check client->getMovieKeywords(550);
```

**Sample response:**

```json
{
  "id": 550,
  "keywords": [
    {"id": 1721, "name": "fight"},
    {"id": 825, "name": "support group"},
    {"id": 851, "name": "dual identity"}
  ]
}
```

</details>

<details>
<summary>getLatestMovie</summary>

Retrieves the most recently added movie in the TMDB database.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetLatestMovieResponse|error`

**Sample code:**

```ballerina
themoviedb:GetLatestMovieResponse result = check client->getLatestMovie();
```

**Sample response:**

```json
{
  "id": 1234567,
  "title": "New Release",
  "release_date": "2026-12-07",
  "adult": false,
  "vote_average": 0.0,
  "status": "Released"
}
```

</details>

<details>
<summary>getMovieLists</summary>

Retrieves a page of custom lists that contain the specified movie.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `movieId` | <code>int</code> | Yes | TMDB movie ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `GetMovieListsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetMovieListsResponse result = check client->getMovieLists(550);
```

**Sample response:**

```json
{
  "id": 550,
  "page": 1,
  "total_pages": 3,
  "total_results": 50,
  "results": [
    {
      "id": 5881,
      "name": "90s Classics",
      "item_count": 20,
      "iso_639_1": "en",
      "list_type": "movie"
    }
  ]
}
```

</details>

<details>
<summary>getMovieRecommendations</summary>

Retrieves a page of movies recommended based on the specified movie.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `movieId` | <code>int</code> | Yes | TMDB movie ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `GetMovieRecommendationsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetMovieRecommendationsResponse result = check client->getMovieRecommendations(550);
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 2,
  "total_results": 40,
  "results": [
    {
      "id": 807,
      "title": "Se7en",
      "release_date": "1995-09-22",
      "vote_average": 8.4,
      "adult": false
    }
  ]
}
```

</details>

<details>
<summary>getMovieReleaseDates</summary>

Retrieves the release dates and content certifications for a movie, organized by country.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `movieId` | <code>int</code> | Yes | TMDB movie ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetMovieReleaseDatesResponse|error`

**Sample code:**

```ballerina
themoviedb:GetMovieReleaseDatesResponse result = check client->getMovieReleaseDates(550);
```

**Sample response:**

```json
{
  "id": 550,
  "results": [
    {
      "iso_3166_1": "US",
      "release_dates": [
        {
          "certification": "R",
          "release_date": "1999-10-15T00:00:00.000Z",
          "type": 3,
          "iso_639_1": ""
        }
      ]
    }
  ]
}
```

</details>

<details>
<summary>getMovieReviews</summary>

Retrieves a page of user reviews for a movie.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `movieId` | <code>int</code> | Yes | TMDB movie ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `GetMovieReviewsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetMovieReviewsResponse result = check client->getMovieReviews(550);
```

**Sample response:**

```json
{
  "id": 550,
  "page": 1,
  "total_pages": 1,
  "total_results": 2,
  "results": [
    {
      "id": "5b1c13b40e0a265847002c47",
      "author": "crastie",
      "content": "One of my all time favourite films.",
      "url": "https://www.themoviedb.org/review/5b1c13b40e0a265847002c47",
      "created_at": "2018-06-09T17:17:08.609Z",
      "updated_at": "2021-06-23T16:21:24.034Z",
      "author_details": {
        "name": "crastie",
        "username": "crastie",
        "rating": 10,
        "avatar_path": null
      }
    }
  ]
}
```

</details>

<details>
<summary>getSimilarMovies</summary>

Retrieves a page of movies similar to the specified movie.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `movieId` | <code>int</code> | Yes | TMDB movie ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `GetSimilarMoviesResponse|error`

**Sample code:**

```ballerina
themoviedb:GetSimilarMoviesResponse result = check client->getSimilarMovies(550);
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 3,
  "total_results": 60,
  "results": [
    {
      "id": 807,
      "title": "Se7en",
      "release_date": "1995-09-22",
      "vote_average": 8.4,
      "adult": false
    }
  ]
}
```

</details>

<details>
<summary>getMovieTranslations</summary>

Retrieves the translated metadata (title and overview) of a movie across all supported languages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `movieId` | <code>int</code> | Yes | TMDB movie ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetMovieTranslationsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetMovieTranslationsResponse result = check client->getMovieTranslations(550);
```

**Sample response:**

```json
{
  "id": 550,
  "translations": [
    {
      "iso_3166_1": "DE",
      "iso_639_1": "de",
      "name": "Deutsch",
      "english_name": "German",
      "data": {"title": "Fight Club", "overview": "Ein Mann mit Schlafstörungen..."}
    }
  ]
}
```

</details>

<details>
<summary>getMovieVideos</summary>

Retrieves the trailers, teasers, and clips available for a movie.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `movieId` | <code>int</code> | Yes | TMDB movie ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |

**Returns:** `GetMovieVideosResponse|error`

**Sample code:**

```ballerina
themoviedb:GetMovieVideosResponse result = check client->getMovieVideos(550);
```

**Sample response:**

```json
{
  "id": 550,
  "results": [
    {
      "id": "5c9294240e0a1600536e5d10",
      "key": "SUXWAEX2jlg",
      "name": "Fight Club | #TBT Trailer",
      "site": "YouTube",
      "type": "Trailer",
      "official": true,
      "published_at": "2014-10-02T19:20:22.000Z",
      "iso_3166_1": "US",
      "iso_639_1": "en",
      "size": 1080
    }
  ]
}
```

</details>

<details>
<summary>getMovieWatchProviders</summary>

Retrieves the streaming, rental, and purchase providers for a movie, grouped by country code.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `movieId` | <code>int</code> | Yes | TMDB movie ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetMovieWatchProvidersResponse|error`

**Sample code:**

```ballerina
themoviedb:GetMovieWatchProvidersResponse providers = check client->getMovieWatchProviders(550);
map<themoviedb:WatchProviderCountry> byCountry = providers.results ?: {};
themoviedb:WatchProviderCountry? us = byCountry["US"];
```

**Sample response:**

```json
{
  "id": 550,
  "results": {
    "US": {
      "link": "https://www.themoviedb.org/movie/550/watch?locale=US",
      "flatrate": [
        {"provider_id": 8, "provider_name": "Netflix", "logo_path": "/t2yyOv40HZeVlLjYsCsPHnWLk4W.jpg"}
      ],
      "rent": [
        {"provider_id": 2, "provider_name": "Apple TV", "logo_path": "/9ghgSC0MA082EL6HLCW3GalykFD.jpg"}
      ],
      "buy": [
        {"provider_id": 2, "provider_name": "Apple TV", "logo_path": "/9ghgSC0MA082EL6HLCW3GalykFD.jpg"}
      ]
    }
  }
}
```

</details>

<details>
<summary>addMovieRating</summary>

Submits a rating for a movie on behalf of the authenticated user or guest session. The rating value must be between 0.5 and 10.0 in 0.5 increments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `movieId` | <code>int</code> | Yes | TMDB movie ID |
| `payload` | <code>RatingRequest</code> | Yes | Rating value to submit |
| `headers` | <code>AddMovieRatingHeaders</code> | No | Request headers including Content-Type |
| `queries.sessionId` | <code>string</code> | No | Session ID for authentication |
| `queries.guestSessionId` | <code>string</code> | No | Guest session ID |

**Returns:** `StatusResponse|error`

**Sample code:**

```ballerina
themoviedb:RatingRequest payload = {value: 8.5};
themoviedb:StatusResponse result = check client->addMovieRating(550, payload, sessionId = "79191836ddaa0da3df76a5ffef6f07ad6ab0c641");
```

**Sample response:**

```json
{
  "status_code": 1,
  "status_message": "Success."
}
```

</details>

<details>
<summary>deleteMovieRating</summary>

Removes the rating previously submitted for a movie by the authenticated user or guest session.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `movieId` | <code>int</code> | Yes | TMDB movie ID |
| `headers` | <code>DeleteMovieRatingHeaders</code> | No | Request headers |
| `queries.sessionId` | <code>string</code> | No | Session ID for authentication |
| `queries.guestSessionId` | <code>string</code> | No | Guest session ID |

**Returns:** `DeleteStatusResponse|error`

**Sample code:**

```ballerina
themoviedb:DeleteStatusResponse result = check client->deleteMovieRating(550, sessionId = "79191836ddaa0da3df76a5ffef6f07ad6ab0c641");
```

**Sample response:**

```json
{
  "status_code": 13,
  "status_message": "The item/record was deleted successfully."
}
```

</details>

<details>
<summary>listNowPlayingMovies</summary>

Retrieves a page of movies currently playing in theatres.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |
| `queries.region` | <code>string</code> | No | ISO 3166-1 country code |

**Returns:** `ListNowPlayingMoviesResponse|error`

**Sample code:**

```ballerina
themoviedb:ListNowPlayingMoviesResponse result = check client->listNowPlayingMovies(region = "US");
```

**Sample response:**

```json
{
  "dates": {
    "maximum": "2026-12-24",
    "minimum": "2026-11-13"
  },
  "page": 1,
  "total_pages": 10,
  "total_results": 200,
  "results": [
    {
      "id": 1234,
      "title": "New Release",
      "release_date": "2026-12-01",
      "vote_average": 7.2,
      "adult": false
    }
  ]
}
```

</details>

<details>
<summary>listPopularMovies</summary>

Retrieves a page of the currently popular movies on TMDB.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |
| `queries.region` | <code>string</code> | No | ISO 3166-1 country code |

**Returns:** `ListPopularMoviesResponse|error`

**Sample code:**

```ballerina
themoviedb:ListPopularMoviesResponse result = check client->listPopularMovies();
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 500,
  "total_results": 10000,
  "results": [
    {
      "id": 550,
      "title": "Fight Club",
      "release_date": "1999-10-15",
      "popularity": 61.4,
      "vote_average": 8.4,
      "adult": false
    }
  ]
}
```

</details>

<details>
<summary>listTopRatedMovies</summary>

Retrieves a page of the top-rated movies on TMDB.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |
| `queries.region` | <code>string</code> | No | ISO 3166-1 country code |

**Returns:** `ListTopRatedMoviesResponse|error`

**Sample code:**

```ballerina
themoviedb:ListTopRatedMoviesResponse result = check client->listTopRatedMovies();
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 500,
  "total_results": 10000,
  "results": [
    {
      "id": 278,
      "title": "The Shawshank Redemption",
      "release_date": "1994-09-23",
      "vote_average": 8.7,
      "adult": false
    }
  ]
}
```

</details>

<details>
<summary>listUpcomingMovies</summary>

Retrieves a page of upcoming movies and the date range they are expected to be released.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |
| `queries.region` | <code>string</code> | No | ISO 3166-1 country code |

**Returns:** `ListUpcomingMoviesResponse|error`

**Sample code:**

```ballerina
themoviedb:ListUpcomingMoviesResponse result = check client->listUpcomingMovies(region = "US");
```

**Sample response:**

```json
{
  "dates": {
    "maximum": "2027-01-15",
    "minimum": "2026-12-18"
  },
  "page": 1,
  "total_pages": 3,
  "total_results": 60,
  "results": [
    {
      "id": 9999,
      "title": "Upcoming Blockbuster",
      "release_date": "2026-12-25",
      "vote_average": 0,
      "adult": false
    }
  ]
}
```

</details>

#### Networks

<details>
<summary>getNetworkDetails</summary>

Retrieves the details of a TV network, including its headquarters, homepage, and logo.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `networkId` | <code>int</code> | Yes | TMDB network ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetNetworkDetailsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetNetworkDetailsResponse result = check client->getNetworkDetails(49);
```

**Sample response:**

```json
{
  "id": 49,
  "name": "HBO",
  "headquarters": "New York City, New York",
  "homepage": "https://www.hbo.com",
  "logo_path": "/tuomPhY2UtuPTqqFnKMVHvSb724.png",
  "origin_country": "US"
}
```

</details>

<details>
<summary>getNetworkAlternativeNames</summary>

Retrieves the alternative names of a TV network.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `networkId` | <code>int</code> | Yes | TMDB network ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetNetworkAlternativeNamesResponse|error`

**Sample code:**

```ballerina
themoviedb:GetNetworkAlternativeNamesResponse result = check client->getNetworkAlternativeNames(49);
```

**Sample response:**

```json
{
  "id": 49,
  "results": [
    {"name": "Home Box Office", "type": ""}
  ]
}
```

</details>

<details>
<summary>getNetworkImages</summary>

Retrieves the logos of a TV network.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `networkId` | <code>int</code> | Yes | TMDB network ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetNetworkImagesResponse|error`

**Sample code:**

```ballerina
themoviedb:GetNetworkImagesResponse result = check client->getNetworkImages(49);
```

**Sample response:**

```json
{
  "id": 49,
  "logos": [
    {
      "aspect_ratio": 1.778,
      "file_path": "/tuomPhY2UtuPTqqFnKMVHvSb724.png",
      "file_type": ".png",
      "vote_average": 5.3,
      "vote_count": 2,
      "width": 1920,
      "height": 1080
    }
  ]
}
```

</details>

#### People

<details>
<summary>getPersonDetails</summary>

Retrieves the full details of a person, including their biography, birthday, and known-for department.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `personId` | <code>int</code> | Yes | TMDB person ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.appendToResponse` | <code>string</code> | No | Comma-separated sub-requests to append (max 20) |

**Returns:** `GetPersonDetailsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetPersonDetailsResponse result = check client->getPersonDetails(819);
```

**Sample response:**

```json
{
  "id": 819,
  "name": "Edward Norton",
  "biography": "Edward Harrison Norton is an American actor and filmmaker.",
  "birthday": "1969-08-18",
  "deathday": null,
  "gender": 2,
  "known_for_department": "Acting",
  "place_of_birth": "Boston, Massachusetts, USA",
  "popularity": 15.6,
  "profile_path": "/8nytsqL59SFJTVYVrN72k6qkGgJ.jpg",
  "imdb_id": "nm0001570",
  "adult": false,
  "also_known_as": ["Ed Norton"]
}
```

</details>

<details>
<summary>getPersonChanges</summary>

Retrieves the data changes made to a person within the specified date range.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `personId` | <code>int</code> | Yes | TMDB person ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.startDate` | <code>string</code> | No | Start date filter (YYYY-MM-DD) |
| `queries.endDate` | <code>string</code> | No | End date filter (YYYY-MM-DD) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `GetPersonChangesResponse|error`

**Sample code:**

```ballerina
themoviedb:GetPersonChangesResponse result = check client->getPersonChanges(819);
```

**Sample response:**

```json
{
  "changes": [
    {
      "key": "biography",
      "items": [
        {
          "id": "abc123",
          "action": "updated",
          "time": "2026-12-01 10:00:00 UTC",
          "value": "Updated biography text."
        }
      ]
    }
  ]
}
```

</details>

<details>
<summary>getPersonCombinedCredits</summary>

Retrieves all movie and TV cast and crew credits for a person.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `personId` | <code>int</code> | Yes | TMDB person ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |

**Returns:** `GetPersonCombinedCreditsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetPersonCombinedCreditsResponse result = check client->getPersonCombinedCredits(819);
```

**Sample response:**

```json
{
  "id": 819,
  "cast": [
    {
      "id": 550,
      "title": "Fight Club",
      "character": "The Narrator",
      "media_type": "movie",
      "release_date": "1999-10-15",
      "vote_average": 8.4
    }
  ],
  "crew": []
}
```

</details>

<details>
<summary>getPersonExternalIds</summary>

Retrieves the external IDs for a person, such as IMDb and social media identifiers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `personId` | <code>int</code> | Yes | TMDB person ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetPersonExternalIdsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetPersonExternalIdsResponse result = check client->getPersonExternalIds(819);
```

**Sample response:**

```json
{
  "id": 819,
  "imdb_id": "nm0001570",
  "facebook_id": null,
  "instagram_id": null,
  "twitter_id": null,
  "wikidata_id": "Q185234"
}
```

</details>

<details>
<summary>getPersonImages</summary>

Retrieves the profile images of a person.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `personId` | <code>int</code> | Yes | TMDB person ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetPersonImagesResponse|error`

**Sample code:**

```ballerina
themoviedb:GetPersonImagesResponse result = check client->getPersonImages(819);
```

**Sample response:**

```json
{
  "id": 819,
  "profiles": [
    {
      "aspect_ratio": 0.667,
      "file_path": "/8nytsqL59SFJTVYVrN72k6qkGgJ.jpg",
      "width": 1000,
      "height": 1500,
      "vote_average": 5.3,
      "vote_count": 7
    }
  ]
}
```

</details>

<details>
<summary>getLatestPerson</summary>

Retrieves the most recently added person in the TMDB database.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetLatestPersonResponse|error`

**Sample code:**

```ballerina
themoviedb:GetLatestPersonResponse result = check client->getLatestPerson();
```

**Sample response:**

```json
{
  "id": 9999999,
  "name": "New Person",
  "biography": "",
  "birthday": null,
  "gender": 0,
  "known_for_department": null,
  "popularity": 0,
  "adult": false
}
```

</details>

<details>
<summary>getPersonMovieCredits</summary>

Retrieves the movie cast and crew credits for a person.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `personId` | <code>int</code> | Yes | TMDB person ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |

**Returns:** `GetPersonMovieCreditsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetPersonMovieCreditsResponse result = check client->getPersonMovieCredits(819);
```

**Sample response:**

```json
{
  "id": 819,
  "cast": [
    {
      "id": 550,
      "title": "Fight Club",
      "character": "The Narrator",
      "release_date": "1999-10-15",
      "vote_average": 8.4,
      "adult": false
    }
  ],
  "crew": []
}
```

</details>

<details>
<summary>getPersonTvCredits</summary>

Retrieves the TV cast and crew credits for a person.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `personId` | <code>int</code> | Yes | TMDB person ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |

**Returns:** `GetPersonTvCreditsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetPersonTvCreditsResponse result = check client->getPersonTvCredits(819);
```

**Sample response:**

```json
{
  "id": 819,
  "cast": [
    {
      "id": 1396,
      "name": "Incredible Hulk",
      "character": "Bruce Banner",
      "first_air_date": "2008-01-01",
      "episode_count": 2,
      "vote_average": 7.2
    }
  ],
  "crew": []
}
```

</details>

<details>
<summary>getPersonTaggedImages</summary>

Retrieves a page of images in which the person has been tagged.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `personId` | <code>int</code> | Yes | TMDB person ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `GetPersonTaggedImagesResponse|error`

**Sample code:**

```ballerina
themoviedb:GetPersonTaggedImagesResponse result = check client->getPersonTaggedImages(819);
```

**Sample response:**

```json
{
  "id": 819,
  "page": 1,
  "total_pages": 1,
  "total_results": 1,
  "results": [
    {
      "aspect_ratio": 1.778,
      "file_path": "/backdrop.jpg",
      "width": 1920,
      "height": 1080,
      "media_type": "movie",
      "vote_average": 5.3,
      "vote_count": 2
    }
  ]
}
```

</details>

<details>
<summary>getPersonTranslations</summary>

Retrieves the translated biographies of a person across all supported languages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `personId` | <code>int</code> | Yes | TMDB person ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetPersonTranslationsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetPersonTranslationsResponse result = check client->getPersonTranslations(819);
```

**Sample response:**

```json
{
  "id": 819,
  "translations": [
    {
      "iso_3166_1": "DE",
      "iso_639_1": "de",
      "name": "Deutsch",
      "english_name": "German",
      "data": {"name": "Edward Norton", "biography": "Edward Harrison Norton ist ein US-amerikanischer Schauspieler."}
    }
  ]
}
```

</details>

<details>
<summary>listPopularPeople</summary>

Retrieves a page of the currently popular people on TMDB.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `ListPopularPeopleResponse|error`

**Sample code:**

```ballerina
themoviedb:ListPopularPeopleResponse result = check client->listPopularPeople();
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 500,
  "total_results": 10000,
  "results": [
    {
      "id": 819,
      "name": "Edward Norton",
      "popularity": 15.6,
      "known_for_department": "Acting",
      "profile_path": "/8nytsqL59SFJTVYVrN72k6qkGgJ.jpg",
      "adult": false,
      "known_for": [
        {"id": 550, "title": "Fight Club", "media_type": "movie"}
      ]
    }
  ]
}
```

</details>

#### Reviews

<details>
<summary>getReviewDetails</summary>

Retrieves the details of a specific user review, including the author, content, and rating.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `reviewId` | <code>string</code> | Yes | TMDB review ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetReviewDetailsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetReviewDetailsResponse result = check client->getReviewDetails("5b1c13b40e0a265847002c47");
```

**Sample response:**

```json
{
  "id": "5b1c13b40e0a265847002c47",
  "author": "crastie",
  "content": "One of my all time favourite films.",
  "media_id": 550,
  "media_title": "Fight Club",
  "media_type": "movie",
  "url": "https://www.themoviedb.org/review/5b1c13b40e0a265847002c47",
  "created_at": "2018-06-09T17:17:08.609Z",
  "updated_at": "2021-06-23T16:21:24.034Z",
  "iso_639_1": "en",
  "author_details": {
    "name": "crastie",
    "username": "crastie",
    "rating": 10,
    "avatar_path": null
  }
}
```

</details>

#### Search

<details>
<summary>searchMovies</summary>

Searches the TMDB movie catalogue by title, returning a page of matching results.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.query` | <code>string</code> | Yes | Search query string |
| `queries.includeAdult` | <code>boolean</code> | No | Include adult content (default: `false`) |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |
| `queries.region` | <code>string</code> | No | ISO 3166-1 country code |
| `queries.primaryReleaseYear` | <code>string</code> | No | Filter by primary release year |
| `queries.year` | <code>string</code> | No | Filter by release year |

**Returns:** `SearchMoviesResponse|error`

**Sample code:**

```ballerina
themoviedb:SearchMoviesResponse result = check client->searchMovies(query = "Fight Club");
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 1,
  "total_results": 1,
  "results": [
    {
      "id": 550,
      "title": "Fight Club",
      "original_title": "Fight Club",
      "overview": "A ticking-time-bomb insomniac and a slippery soap salesman...",
      "release_date": "1999-10-15",
      "vote_average": 8.4,
      "popularity": 61.4,
      "adult": false,
      "poster_path": "/pB8BM7pdSp6B6Ih7QZ4DrQ3PmJK.jpg"
    }
  ]
}
```

</details>

<details>
<summary>searchTvSeries</summary>

Searches the TMDB TV series catalogue by name, returning a page of matching results.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.query` | <code>string</code> | Yes | Search query string |
| `queries.includeAdult` | <code>boolean</code> | No | Include adult content (default: `false`) |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |
| `queries.year` | <code>int</code> | No | Filter by air date year |
| `queries.firstAirDateYear` | <code>int</code> | No | Filter by first air date year |

**Returns:** `SearchTvSeriesResponse|error`

**Sample code:**

```ballerina
themoviedb:SearchTvSeriesResponse result = check client->searchTvSeries(query = "Breaking Bad");
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 1,
  "total_results": 1,
  "results": [
    {
      "id": 1396,
      "name": "Breaking Bad",
      "first_air_date": "2008-01-20",
      "vote_average": 9.5,
      "popularity": 199.3,
      "adult": false,
      "poster_path": "/ggFHVNu6YYI5L9pCfOacjizRGt.jpg"
    }
  ]
}
```

</details>

<details>
<summary>searchCollections</summary>

Searches for movie collections by name, returning a page of matching results.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.query` | <code>string</code> | Yes | Search query string |
| `queries.includeAdult` | <code>boolean</code> | No | Include adult content (default: `false`) |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |
| `queries.region` | <code>string</code> | No | ISO 3166-1 country code |

**Returns:** `SearchCollectionsResponse|error`

**Sample code:**

```ballerina
themoviedb:SearchCollectionsResponse result = check client->searchCollections(query = "Star Wars");
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 1,
  "total_results": 1,
  "results": [
    {
      "id": 10,
      "name": "Star Wars Collection",
      "overview": "The ultimate sci-fi saga.",
      "adult": false,
      "poster_path": "/r8Ph5MYXL04Qzu4QBbq2
KjqwtkQ.jpg",
      "backdrop_path": "/d8duYyyC9J5T825Hg7grmaabfxQ.jpg"
    }
  ]
}
```

</details>

<details>
<summary>searchCompanies</summary>

Searches for production companies by name, returning a page of matching results.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.query` | <code>string</code> | Yes | Search query string |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `SearchCompaniesResponse|error`

**Sample code:**

```ballerina
themoviedb:SearchCompaniesResponse result = check client->searchCompanies(query = "Lucasfilm");
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 1,
  "total_results": 1,
  "results": [
    {
      "id": 1,
      "name": "Lucasfilm Ltd.",
      "logo_path": "/ikxiyiqyjNiH6CdWxLSqxLnM7xe.png",
      "origin_country": "US"
    }
  ]
}
```

</details>

<details>
<summary>searchKeywords</summary>

Searches for keywords by name, returning a page of matching results.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.query` | <code>string</code> | Yes | Search query string |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `SearchKeywordsResponse|error`

**Sample code:**

```ballerina
themoviedb:SearchKeywordsResponse result = check client->searchKeywords(query = "fight");
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 1,
  "total_results": 2,
  "results": [
    {"id": 1721, "name": "fight"},
    {"id": 10944, "name": "street fight"}
  ]
}
```

</details>

<details>
<summary>searchPeople</summary>

Searches for people (actors, directors, etc.) by name, returning a page of matching results.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.query` | <code>string</code> | Yes | Search query string |
| `queries.includeAdult` | <code>boolean</code> | No | Include adult content (default: `false`) |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `SearchPeopleResponse|error`

**Sample code:**

```ballerina
themoviedb:SearchPeopleResponse result = check client->searchPeople(query = "Edward Norton");
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 1,
  "total_results": 1,
  "results": [
    {
      "id": 819,
      "name": "Edward Norton",
      "popularity": 15.6,
      "known_for_department": "Acting",
      "profile_path": "/8nytsqL59SFJTVYVrN72k6qkGgJ.jpg",
      "adult": false,
      "known_for": [
        {"id": 550, "title": "Fight Club", "media_type": "movie"}
      ]
    }
  ]
}
```

</details>

<details>
<summary>searchMulti</summary>

Searches across movies, TV series, and people simultaneously, returning a combined page of matching results.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.query` | <code>string</code> | Yes | Search query string |
| `queries.includeAdult` | <code>boolean</code> | No | Include adult content (default: `false`) |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `SearchMultiResponse|error`

**Sample code:**

```ballerina
themoviedb:SearchMultiResponse result = check client->searchMulti(query = "fight club");
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 1,
  "total_results": 2,
  "results": [
    {
      "id": 550,
      "title": "Fight Club",
      "media_type": "movie",
      "release_date": "1999-10-15",
      "vote_average": 8.4,
      "adult": false
    },
    {
      "id": 819,
      "name": "Edward Norton",
      "media_type": "person",
      "popularity": 15.6,
      "known_for_department": "Acting"
    }
  ]
}
```

</details>

#### Trending

<details>
<summary>listTrendingAll</summary>

Retrieves a page of trending movies, TV series, and people for the specified time window.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `timeWindow` | <code>"day"&#124;"week"</code> | Yes | Time window for trending data |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1-ISO 3166-1 locale code (default: `"en-US"`) |

**Returns:** `TrendingResponse|error`

**Sample code:**

```ballerina
themoviedb:TrendingResponse result = check client->listTrendingAll("week");
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 1000,
  "total_results": 20000,
  "results": [
    {
      "id": 550,
      "title": "Fight Club",
      "media_type": "movie",
      "popularity": 100.5,
      "vote_average": 8.4,
      "adult": false
    }
  ]
}
```

</details>

<details>
<summary>listTrendingMovies</summary>

Retrieves a page of trending movies for the specified time window.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `timeWindow` | <code>"day"&#124;"week"</code> | Yes | Time window for trending data |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1-ISO 3166-1 locale code (default: `"en-US"`) |

**Returns:** `TrendingResponse|error`

**Sample code:**

```ballerina
themoviedb:TrendingResponse result = check client->listTrendingMovies("day");
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 1000,
  "total_results": 20000,
  "results": [
    {
      "id": 550,
      "title": "Fight Club",
      "media_type": "movie",
      "release_date": "1999-10-15",
      "popularity": 100.5,
      "vote_average": 8.4,
      "adult": false
    }
  ]
}
```

</details>

<details>
<summary>listTrendingPeople</summary>

Retrieves a page of trending people for the specified time window.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `timeWindow` | <code>"day"&#124;"week"</code> | Yes | Time window for trending data |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1-ISO 3166-1 locale code (default: `"en-US"`) |

**Returns:** `ListTrendingPeopleResponse|error`

**Sample code:**

```ballerina
themoviedb:ListTrendingPeopleResponse result = check client->listTrendingPeople("week");
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 500,
  "total_results": 10000,
  "results": [
    {
      "id": 819,
      "name": "Edward Norton",
      "popularity": 50.2,
      "known_for_department": "Acting",
      "profile_path": "/8nytsqL59SFJTVYVrN72k6qkGgJ.jpg",
      "adult": false,
      "known_for": [
        {"id": 550, "title": "Fight Club", "media_type": "movie"}
      ]
    }
  ]
}
```

</details>

<details>
<summary>listTrendingTvSeries</summary>

Retrieves a page of trending TV series for the specified time window.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `timeWindow` | <code>"day"&#124;"week"</code> | Yes | Time window for trending data |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1-ISO 3166-1 locale code (default: `"en-US"`) |

**Returns:** `ListTrendingTvSeriesResponse|error`

**Sample code:**

```ballerina
themoviedb:ListTrendingTvSeriesResponse result = check client->listTrendingTvSeries("week");
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 1000,
  "total_results": 20000,
  "results": [
    {
      "id": 1396,
      "name": "Breaking Bad",
      "first_air_date": "2008-01-20",
      "popularity": 200.1,
      "vote_average": 9.5,
      "adult": false
    }
  ]
}
```

</details>

#### TV Series

<details>
<summary>getTvSeriesDetails</summary>

Retrieves the full details of a TV series, including seasons, networks, creators, and production information.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.appendToResponse` | <code>string</code> | No | Comma-separated sub-requests to append (max 20) |

**Returns:** `GetTvSeriesDetailsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvSeriesDetailsResponse result = check client->getTvSeriesDetails(1396);
```

**Sample response:**

```json
{
  "id": 1396,
  "name": "Breaking Bad",
  "original_name": "Breaking Bad",
  "overview": "When Walter White, a New Mexico chemistry teacher, is diagnosed with Stage III cancer...",
  "first_air_date": "2008-01-20",
  "last_air_date": "2013-09-29",
  "status": "Ended",
  "number_of_seasons": 5,
  "number_of_episodes": 62,
  "vote_average": 9.5,
  "popularity": 199.3,
  "in_production": false,
  "adult": false,
  "genres": [{"id": 18, "name": "Drama"}, {"id": 80, "name": "Crime"}],
  "seasons": [
    {"id": 3572, "name": "Season 1", "season_number": 1, "episode_count": 7, "air_date": "2008-01-20"}
  ]
}
```

</details>

<details>
<summary>getTvSeriesAccountStates</summary>

Retrieves the favorite, rating, and watchlist state of a TV series for the authenticated account or guest session.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.sessionId` | <code>string</code> | No | Session ID for authentication |
| `queries.guestSessionId` | <code>string</code> | No | Guest session ID |

**Returns:** `AccountStatesResponse|error`

**Sample code:**

```ballerina
themoviedb:AccountStatesResponse result = check client->getTvSeriesAccountStates(1396, sessionId = "79191836ddaa0da3df76a5ffef6f07ad6ab0c641");
```

**Sample response:**

```json
{
  "id": 1396,
  "favorite": true,
  "watchlist": false,
  "rated": {"value": 10}
}
```

</details>

<details>
<summary>getTvSeriesAggregateCredits</summary>

Retrieves the aggregated cast and crew of a TV series across all episodes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |

**Returns:** `GetTvSeriesAggregateCreditsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvSeriesAggregateCreditsResponse result = check client->getTvSeriesAggregateCredits(1396);
```

**Sample response:**

```json
{
  "id": 1396,
  "cast": [
    {
      "id": 17419,
      "name": "Bryan Cranston",
      "total_episode_count": 62,
      "order": 0,
      "known_for_department": "Acting",
      "roles": [{"character": "Walter White", "episode_count": 62, "credit_id": "52542282760ee31328001a7b"}]
    }
  ],
  "crew": []
}
```

</details>

<details>
<summary>getTvSeriesAlternativeTitles</summary>

Retrieves the alternative titles of a TV series, organized by country.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetTvSeriesAlternativeTitlesResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvSeriesAlternativeTitlesResponse result = check client->getTvSeriesAlternativeTitles(1396);
```

**Sample response:**

```json
{
  "id": 1396,
  "results": [
    {"iso_3166_1": "DE", "title": "Breaking Bad", "type": ""},
    {"iso_3166_1": "JP", "title": "ブレイキング・バッド", "type": ""}
  ]
}
```

</details>

<details>
<summary>getTvSeriesChanges</summary>

Retrieves the data changes made to a TV series within the specified date range.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.startDate` | <code>string</code> | No | Start date filter (YYYY-MM-DD) |
| `queries.endDate` | <code>string</code> | No | End date filter (YYYY-MM-DD) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `GetTvSeriesChangesResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvSeriesChangesResponse result = check client->getTvSeriesChanges(1396);
```

**Sample response:**

```json
{
  "changes": [
    {
      "key": "poster",
      "items": [
        {"id": "abc123", "action": "added", "time": "2026-12-01 10:00:00 UTC"}
      ]
    }
  ]
}
```

</details>

<details>
<summary>getTvSeriesContentRatings</summary>

Retrieves the content ratings of a TV series, organized by country.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetTvSeriesContentRatingsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvSeriesContentRatingsResponse result = check client->getTvSeriesContentRatings(1396);
```

**Sample response:**

```json
{
  "id": 1396,
  "results": [
    {"iso_3166_1": "US", "rating": "TV-MA"},
    {"iso_3166_1": "GB", "rating": "18"}
  ]
}
```

</details>

<details>
<summary>getTvSeriesCredits</summary>

Retrieves the cast and crew of the latest season of a TV series.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |

**Returns:** `GetTvSeriesCreditsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvSeriesCreditsResponse result = check client->getTvSeriesCredits(1396);
```

**Sample response:**

```json
{
  "id": 1396,
  "cast": [
    {
      "id": 17419,
      "name": "Bryan Cranston",
      "character": "Walter White",
      "order": 0,
      "profile_path": "/7Jahy5LZX2Fo8fGJltMreAI49hC.jpg",
      "adult": false
    }
  ],
  "crew": [
    {
      "id": 66633,
      "name": "Vince Gilligan",
      "department": "Writing",
      "job": "Creator",
      "profile_path": "/wSTvJGz7QbJf1HK2Mv1Cev6W9TV.jpg"
    }
  ]
}
```

</details>

<details>
<summary>getTvSeriesEpisodeGroups</summary>

Retrieves the episode groups defined for a TV series (e.g., DVD order, production order).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetTvSeriesEpisodeGroupsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvSeriesEpisodeGroupsResponse result = check client->getTvSeriesEpisodeGroups(1396);
```

**Sample response:**

```json
{
  "id": 1396,
  "results": [
    {
      "id": "5acf93e60e0a26346d0000ce",
      "name": "Aired Order",
      "type": 1,
      "episode_count": 62,
      "group_count": 5
    }
  ]
}
```

</details>

<details>
<summary>getTvSeriesExternalIds</summary>

Retrieves the external IDs for a TV series, such as the IMDb ID and TVDB identifiers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetTvSeriesExternalIdsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvSeriesExternalIdsResponse result = check client->getTvSeriesExternalIds(1396);
```

**Sample response:**

```json
{
  "id": 1396,
  "imdb_id": "tt0903747",
  "tvdb_id": 81189,
  "freebase_id": "/en/breaking_bad",
  "freebase_mid": "/m/03d34x8",
  "tvrage_id": 18164,
  "wikidata_id": "Q1079"
}
```

</details>

<details>
<summary>getTvSeriesImages</summary>

Retrieves the backdrops, logos, and posters available for a TV series.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code |
| `queries.includeImageLanguage` | <code>string</code> | No | Comma-separated ISO-639-1 language codes to include |

**Returns:** `MediaImagesResponse|error`

**Sample code:**

```ballerina
themoviedb:MediaImagesResponse result = check client->getTvSeriesImages(1396);
```

**Sample response:**

```json
{
  "id": 1396,
  "backdrops": [
    {
      "aspect_ratio": 1.778,
      "file_path": "/tsRy63Mu5cu8etL1X7ZLyf7UP1M.jpg",
      "width": 1920,
      "height": 1080,
      "vote_average": 5.3,
      "vote_count": 4
    }
  ],
  "posters": [
    {
      "aspect_ratio": 0.667,
      "file_path": "/ggFHVNu6YYI5L9pCfOacjizRGt.jpg",
      "width": 1000,
      "height": 1500,
      "vote_average": 5.3,
      "vote_count": 7
    }
  ],
  "logos": []
}
```

</details>

<details>
<summary>getTvSeriesKeywords</summary>

Retrieves the keywords associated with a TV series.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetTvSeriesKeywordsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvSeriesKeywordsResponse result = check client->getTvSeriesKeywords(1396);
```

**Sample response:**

```json
{
  "id": 1396,
  "results": [
    {"id": 41525, "name": "meth"},
    {"id": 6262, "name": "drug"},
    {"id": 15572, "name": "chemistry"}
  ]
}
```

</details>

<details>
<summary>getLatestTvSeries</summary>

Retrieves the most recently added TV series in the TMDB database.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetLatestTvSeriesResponse|error`

**Sample code:**

```ballerina
themoviedb:GetLatestTvSeriesResponse result = check client->getLatestTvSeries();
```

**Sample response:**

```json
{
  "id": 9999999,
  "name": "New Series",
  "original_name": "New Series",
  "first_air_date": "2026-12-07",
  "status": "In Production",
  "number_of_seasons": 1,
  "number_of_episodes": 0,
  "vote_average": 0,
  "in_production": true,
  "adult": false
}
```

</details>

<details>
<summary>getTvSeriesLists</summary>

Retrieves a page of custom lists that contain the specified TV series.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `GetTvSeriesListsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvSeriesListsResponse result = check client->getTvSeriesLists(1396);
```

**Sample response:**

```json
{
  "id": 1396,
  "page": 1,
  "total_pages": 1,
  "total_results": 2,
  "results": [
    {
      "id": 5881,
      "name": "Best Drama Series",
      "item_count": 15,
      "iso_639_1": "en",
      "iso_3166_1": "US"
    }
  ]
}
```

</details>

<details>
<summary>getTvSeriesRecommendations</summary>

Retrieves a page of TV series recommended based on the specified TV series.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `GetTvSeriesRecommendationsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvSeriesRecommendationsResponse result = check client->getTvSeriesRecommendations(1396);
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 2,
  "total_results": 40,
  "results": [
    {
      "id": 1301,
      "name": "Better Call Saul",
      "first_air_date": "2015-02-08",
      "vote_average": 8.9,
      "adult": false
    }
  ]
}
```

</details>

<details>
<summary>getTvSeriesReviews</summary>

Retrieves a page of user reviews for a TV series.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `GetTvSeriesReviewsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvSeriesReviewsResponse result = check client->getTvSeriesReviews(1396);
```

**Sample response:**

```json
{
  "id": 1396,
  "page": 1,
  "total_pages": 1,
  "total_results": 1,
  "results": [
    {
      "id": "5acf93e60e0a26346d0000ce",
      "author": "movie_fan",
      "content": "One of the greatest TV series ever made.",
      "created_at": "2018-04-12T10:00:00.000Z",
      "author_details": {
        "name": "movie_fan",
        "username": "movie_fan",
        "rating": 10
      }
    }
  ]
}
```

</details>

<details>
<summary>getTvSeriesScreenedTheatrically</summary>

Retrieves the episodes of a TV series that were screened theatrically.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetTvSeriesScreenedTheatricallyResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvSeriesScreenedTheatricallyResponse result = check client->getTvSeriesScreenedTheatrically(1396);
```

**Sample response:**

```json
{
  "id": 1396,
  "results": [
    {
      "id": 62127,
      "season_number": 5,
      "episode_number": 14
    }
  ]
}
```

</details>

<details>
<summary>getSimilarTvSeries</summary>

Retrieves a page of TV series similar to the specified TV series.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `GetSimilarTvSeriesResponse|error`

**Sample code:**

```ballerina
themoviedb:GetSimilarTvSeriesResponse result = check client->getSimilarTvSeries(1396);
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 3,
  "total_results": 60,
  "results": [
    {
      "id": 1301,
      "name": "Better Call Saul",
      "first_air_date": "2015-02-08",
      "vote_average": 8.9,
      "adult": false
    }
  ]
}
```

</details>

<details>
<summary>getTvSeriesTranslations</summary>

Retrieves the translated metadata of a TV series across all supported languages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetTvSeriesTranslationsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvSeriesTranslationsResponse result = check client->getTvSeriesTranslations(1396);
```

**Sample response:**

```json
{
  "id": 1396,
  "translations": [
    {
      "iso_3166_1": "DE",
      "iso_639_1": "de",
      "name": "Deutsch",
      "english_name": "German",
      "data": {"name": "Breaking Bad", "overview": "Walter White ist Chemielehrer..."}
    }
  ]
}
```

</details>

<details>
<summary>getTvSeriesVideos</summary>

Retrieves the trailers, teasers, and clips available for a TV series.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.includeVideoLanguage` | <code>string</code> | No | Comma-separated language codes to filter videos |

**Returns:** `GetTvSeriesVideosResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvSeriesVideosResponse result = check client->getTvSeriesVideos(1396);
```

**Sample response:**

```json
{
  "id": 1396,
  "results": [
    {
      "id": "abc123",
      "key": "HhesaQXLuRY",
      "name": "Breaking Bad Official Trailer",
      "site": "YouTube",
      "type": "Trailer",
      "official": true,
      "published_at": "2008-01-10T00:00:00.000Z",
      "iso_3166_1": "US",
      "iso_639_1": "en",
      "size": 1080
    }
  ]
}
```

</details>

<details>
<summary>getTvSeriesWatchProviders</summary>

Retrieves the streaming, rental, and purchase providers for a TV series, grouped by country code.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetTvSeriesWatchProvidersResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvSeriesWatchProvidersResponse result = check client->getTvSeriesWatchProviders(1396);
```

**Sample response:**

```json
{
  "id": 1396,
  "results": {
    "US": {
      "link": "https://www.themoviedb.org/tv/1396/watch?locale=US",
      "flatrate": [
        {"provider_id": 8, "provider_name": "Netflix", "logo_path": "/t2yyOv40HZeVlLjYsCsPHnWLk4W.jpg"}
      ]
    }
  }
}
```

</details>

<details>
<summary>addTvSeriesRating</summary>

Submits a rating for a TV series on behalf of the authenticated user or guest session. The rating value must be between 0.5 and 10.0 in 0.5 increments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `payload` | <code>RatingRequest</code> | Yes | Rating value to submit |
| `headers` | <code>AddTvSeriesRatingHeaders</code> | No | Request headers including Content-Type |
| `queries.sessionId` | <code>string</code> | No | Session ID for authentication |
| `queries.guestSessionId` | <code>string</code> | No | Guest session ID |

**Returns:** `StatusResponse|error`

**Sample code:**

```ballerina
themoviedb:RatingRequest payload = {value: 9.5};
themoviedb:StatusResponse result = check client->addTvSeriesRating(1396, payload, sessionId = "79191836ddaa0da3df76a5ffef6f07ad6ab0c641");
```

**Sample response:**

```json
{
  "status_code": 1,
  "status_message": "Success."
}
```

</details>

<details>
<summary>deleteTvSeriesRating</summary>

Removes the rating previously submitted for a TV series by the authenticated user or guest session.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `headers` | <code>DeleteTvSeriesRatingHeaders</code> | No | Request headers |
| `queries.sessionId` | <code>string</code> | No | Session ID for authentication |
| `queries.guestSessionId` | <code>string</code> | No | Guest session ID |

**Returns:** `DeleteStatusResponse|error`

**Sample code:**

```ballerina
themoviedb:DeleteStatusResponse result = check client->deleteTvSeriesRating(1396, sessionId = "79191836ddaa0da3df76a5ffef6f07ad6ab0c641");
```

**Sample response:**

```json
{
  "status_code": 13,
  "status_message": "The item/record was deleted successfully."
}
```

</details>

<details>
<summary>listTvSeriesAiringToday</summary>

Retrieves a page of TV series with at least one episode airing today.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |
| `queries.timezone` | <code>string</code> | No | Timezone for the airing date query |

**Returns:** `ListTvSeriesAiringTodayResponse|error`

**Sample code:**

```ballerina
themoviedb:ListTvSeriesAiringTodayResponse result = check client->listTvSeriesAiringToday();
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 10,
  "total_results": 200,
  "results": [
    {
      "id": 12345,
      "name": "Current Series",
      "first_air_date": "2024-01-01",
      "vote_average": 7.5,
      "adult": false
    }
  ]
}
```

</details>

<details>
<summary>listTvSeriesOnTheAir</summary>

Retrieves a page of TV series with an episode airing within the next seven days.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |
| `queries.timezone` | <code>string</code> | No | Timezone for the airing date query |

**Returns:** `ListTvSeriesOnTheAirResponse|error`

**Sample code:**

```ballerina
themoviedb:ListTvSeriesOnTheAirResponse result = check client->listTvSeriesOnTheAir();
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 20,
  "total_results": 400,
  "results": [
    {
      "id": 12345,
      "name": "On Air Series",
      "first_air_date": "2024-01-01",
      "vote_average": 7.5,
      "adult": false
    }
  ]
}
```

</details>

<details>
<summary>listPopularTvSeries</summary>

Retrieves a page of the currently popular TV series on TMDB.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `ListPopularTvSeriesResponse|error`

**Sample code:**

```ballerina
themoviedb:ListPopularTvSeriesResponse result = check client->listPopularTvSeries();
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 500,
  "total_results": 10000,
  "results": [
    {
      "id": 1396,
      "name": "Breaking Bad",
      "first_air_date": "2008-01-20",
      "popularity": 199.3,
      "vote_average": 9.5,
      "adult": false
    }
  ]
}
```

</details>

<details>
<summary>listTopRatedTvSeries</summary>

Retrieves a page of the top-rated TV series on TMDB.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `ListTopRatedTvSeriesResponse|error`

**Sample code:**

```ballerina
themoviedb:ListTopRatedTvSeriesResponse result = check client->listTopRatedTvSeries();
```

**Sample response:**

```json
{
  "page": 1,
  "total_pages": 500,
  "total_results": 10000,
  "results": [
    {
      "id": 1396,
      "name": "Breaking Bad",
      "first_air_date": "2008-01-20",
      "vote_average": 9.5,
      "adult": false
    }
  ]
}
```

</details>

#### TV Seasons

<details>
<summary>getTvSeasonDetails</summary>

Retrieves the full details of a TV season, including all its episodes and air date.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `seasonNumber` | <code>int</code> | Yes | Season number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.appendToResponse` | <code>string</code> | No | Comma-separated sub-requests to append (max 20) |

**Returns:** `GetTvSeasonDetailsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvSeasonDetailsResponse result = check client->getTvSeasonDetails(1396, 1);
```

**Sample response:**

```json
{
  "id": 3572,
  "name": "Season 1",
  "overview": "Chemistry teacher Walter White learns he has terminal cancer.",
  "air_date": "2008-01-20",
  "season_number": 1,
  "vote_average": 8.5,
  "poster_path": "/season1.jpg",
  "episodes": [
    {
      "id": 62085,
      "name": "Pilot",
      "episode_number": 1,
      "air_date": "2008-01-20",
      "runtime": 58,
      "vote_average": 7.8
    }
  ]
}
```

</details>

<details>
<summary>getTvSeasonAccountStates</summary>

Retrieves the rating state of each episode in a season for the authenticated account or guest session.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `seasonNumber` | <code>int</code> | Yes | Season number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.sessionId` | <code>string</code> | No | Session ID for authentication |
| `queries.guestSessionId` | <code>string</code> | No | Guest session ID |

**Returns:** `GetTvSeasonAccountStatesResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvSeasonAccountStatesResponse result = check client->getTvSeasonAccountStates(1396, 1, sessionId = "79191836ddaa0da3df76a5ffef6f07ad6ab0c641");
```

**Sample response:**

```json
{
  "id": 3572,
  "results": [
    {
      "id": 62085,
      "episode_number": 1,
      "rated": {"value": 8}
    }
  ]
}
```

</details>

<details>
<summary>getTvSeasonAggregateCredits</summary>

Retrieves the aggregated cast and crew of a TV season across all its episodes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `seasonNumber` | <code>int</code> | Yes | Season number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |

**Returns:** `GetTvSeasonAggregateCreditsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvSeasonAggregateCreditsResponse result = check client->getTvSeasonAggregateCredits(1396, 1);
```

**Sample response:**

```json
{
  "id": 3572,
  "cast": [
    {
      "id": 17419,
      "name": "Bryan Cranston",
      "total_episode_count": 7,
      "order": 0,
      "roles": [{"character": "Walter White", "episode_count": 7, "credit_id": "abc123"}],
      "adult": false
    }
  ],
  "crew": []
}
```

</details>

<details>
<summary>getTvSeasonChanges</summary>

Retrieves the data changes made to a TV season within the specified date range.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seasonId` | <code>int</code> | Yes | TMDB season ID (not the season number) |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.startDate` | <code>string</code> | No | Start date filter (YYYY-MM-DD) |
| `queries.endDate` | <code>string</code> | No | End date filter (YYYY-MM-DD) |
| `queries.page` | <code>int</code> | No | Page number (default: `1`) |

**Returns:** `GetTvSeasonChangesResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvSeasonChangesResponse result = check client->getTvSeasonChanges(3572);
```

**Sample response:**

```json
{
  "changes": [
    {
      "key": "episode",
      "items": [
        {"id": "abc", "action": "updated", "time": "2026-12-01 10:00:00 UTC"}
      ]
    }
  ]
}
```

</details>

<details>
<summary>getTvSeasonCredits</summary>

Retrieves the cast and crew of a TV season.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `seasonNumber` | <code>int</code> | Yes | Season number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |

**Returns:** `GetTvSeasonCreditsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvSeasonCreditsResponse result = check client->getTvSeasonCredits(1396, 1);
```

**Sample response:**

```json
{
  "id": 3572,
  "cast": [
    {
      "id": 17419,
      "name": "Bryan Cranston",
      "character": "Walter White",
      "order": 0,
      "profile_path": "/7Jahy5LZX2Fo8fGJltMreAI49hC.jpg",
      "adult": false
    }
  ],
  "crew": []
}
```

</details>

<details>
<summary>getTvSeasonExternalIds</summary>

Retrieves the external IDs for a TV season, such as TVDB identifiers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `seasonNumber` | <code>int</code> | Yes | Season number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetTvSeasonExternalIdsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvSeasonExternalIdsResponse result = check client->getTvSeasonExternalIds(1396, 1);
```

**Sample response:**

```json
{
  "id": 3572,
  "tvdb_id": 364731,
  "freebase_id": "/en/breaking_bad_season_1",
  "freebase_mid": "/m/02r8p0d",
  "tvrage_id": null,
  "wikidata_id": "Q2366622"
}
```

</details>

<details>
<summary>getTvSeasonImages</summary>

Retrieves the posters available for a TV season.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `seasonNumber` | <code>int</code> | Yes | Season number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code |
| `queries.includeImageLanguage` | <code>string</code> | No | Comma-separated ISO-639-1 language codes to include |

**Returns:** `GetTvSeasonImagesResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvSeasonImagesResponse result = check client->getTvSeasonImages(1396, 1);
```

**Sample response:**

```json
{
  "id": 3572,
  "posters": [
    {
      "aspect_ratio": 0.667,
      "file_path": "/season1.jpg",
      "width": 1000,
      "height": 1500,
      "iso_639_1": "en",
      "vote_average": 5.3,
      "vote_count": 4
    }
  ]
}
```

</details>

<details>
<summary>getTvSeasonTranslations</summary>

Retrieves the translated metadata of a TV season across all supported languages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `seasonNumber` | <code>int</code> | Yes | Season number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetTvSeasonTranslationsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvSeasonTranslationsResponse result = check client->getTvSeasonTranslations(1396, 1);
```

**Sample response:**

```json
{
  "id": 3572,
  "translations": [
    {
      "iso_3166_1": "DE",
      "iso_639_1": "de",
      "name": "Deutsch",
      "english_name": "German",
      "data": {"name": "Staffel 1", "overview": "Walter White wird Chemielehrer..."}
    }
  ]
}
```

</details>

<details>
<summary>getTvSeasonVideos</summary>

Retrieves the trailers, teasers, and clips available for a TV season.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `seasonNumber` | <code>int</code> | Yes | Season number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.includeVideoLanguage` | <code>string</code> | No | Comma-separated language codes to filter videos |

**Returns:** `VideosResponse|error`

**Sample code:**

```ballerina
themoviedb:VideosResponse result = check client->getTvSeasonVideos(1396, 1);
```

**Sample response:**

```json
{
  "id": 3572,
  "results": [
    {
      "id": "xyz456",
      "key": "HhesaQXLuRY",
      "name": "Season 1 Trailer",
      "site": "YouTube",
      "type": "Trailer",
      "official": true,
      "iso_3166_1": "US",
      "iso_639_1": "en",
      "size": 1080
    }
  ]
}
```

</details>

<details>
<summary>getTvSeasonWatchProviders</summary>

Retrieves the streaming, rental, and purchase providers for a TV season, grouped by country code.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `seasonNumber` | <code>int</code> | Yes | Season number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |

**Returns:** `GetTvSeasonWatchProvidersResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvSeasonWatchProvidersResponse result = check client->getTvSeasonWatchProviders(1396, 1);
```

**Sample response:**

```json
{
  "id": 3572,
  "results": {
    "US": {
      "link": "https://www.themoviedb.org/tv/1396/season/1/watch?locale=US",
      "flatrate": [
        {"provider_id": 8, "provider_name": "Netflix", "logo_path": "/t2yyOv40HZeVlLjYsCsPHnWLk4W.jpg"}
      ]
    }
  }
}
```

</details>

#### TV Episodes

<details>
<summary>getTvEpisodeDetails</summary>

Retrieves the full details of a TV episode, including air date, runtime, crew, and guest stars.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `seasonNumber` | <code>int</code> | Yes | Season number |
| `episodeNumber` | <code>int</code> | Yes | Episode number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.appendToResponse` | <code>string</code> | No | Comma-separated sub-requests to append (max 20) |

**Returns:** `GetTvEpisodeDetailsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvEpisodeDetailsResponse result = check client->getTvEpisodeDetails(1396, 1, 1);
```

**Sample response:**

```json
{
  "id": 62085,
  "name": "Pilot",
  "overview": "Walter White, a chemistry teacher, discovers he has terminal lung cancer.",
  "air_date": "2008-01-20",
  "episode_number": 1,
  "season_number": 1,
  "runtime": 58,
  "vote_average": 7.8,
  "vote_count": 540,
  "production_code": "",
  "crew": [
    {"id": 66633, "name": "Vince Gilligan", "job": "Director", "department": "Directing"}
  ],
  "guest_stars": []
}
```

</details>

<details>
<summary>getTvEpisodeAccountStates</summary>

Retrieves the rating state of a TV episode for the authenticated account or guest session.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `seasonNumber` | <code>int</code> | Yes | Season number |
| `episodeNumber` | <code>int</code> | Yes | Episode number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.sessionId` | <code>string</code> | No | Session ID for authentication |
| `queries.guestSessionId` | <code>string</code> | No | Guest session ID |

**Returns:** `AccountStatesResponse|error`

**Sample code:**

```ballerina
themoviedb:AccountStatesResponse result = check client->getTvEpisodeAccountStates(1396, 1, 1, sessionId = "79191836ddaa0da3df76a5ffef6f07ad6ab0c641");
```

**Sample response:**

```json
{
  "id": 62085,
  "favorite": false,
  "watchlist": false,
  "rated": {"value": 8}
}
```

</details>

<details>
<summary>getTvEpisodeChanges</summary>

Retrieves the data changes made to a TV episode within the specified date range.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `episodeId` | <code>int</code> | Yes | TMDB episode ID (not the episode number) |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetTvEpisodeChangesResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvEpisodeChangesResponse result = check client->getTvEpisodeChanges(62085);
```

**Sample response:**

```json
{
  "changes": [
    {
      "key": "overview",
      "items": [
        {"id": "abc", "action": "updated", "time": "2026-12-01 10:00:00 UTC", "value": "Updated overview."}
      ]
    }
  ]
}
```

</details>

<details>
<summary>getTvEpisodeCredits</summary>

Retrieves the cast, crew, and guest stars of a TV episode.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `seasonNumber` | <code>int</code> | Yes | Season number |
| `episodeNumber` | <code>int</code> | Yes | Episode number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |

**Returns:** `GetTvEpisodeCreditsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvEpisodeCreditsResponse result = check client->getTvEpisodeCredits(1396, 1, 1);
```

**Sample response:**

```json
{
  "id": 62085,
  "cast": [
    {
      "id": 17419,
      "name": "Bryan Cranston",
      "character": "Walter White",
      "order": 0,
      "adult": false
    }
  ],
  "crew": [
    {
      "id": 66633,
      "name": "Vince Gilligan",
      "department": "Directing",
      "job": "Director"
    }
  ],
  "guest_stars": []
}
```

</details>

<details>
<summary>getTvEpisodeExternalIds</summary>

Retrieves the external IDs for a TV episode, such as the IMDb and TVDB identifiers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `seasonNumber` | <code>int</code> | Yes | Season number |
| `episodeNumber` | <code>int</code> | Yes | Episode number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetTvEpisodeExternalIdsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvEpisodeExternalIdsResponse result = check client->getTvEpisodeExternalIds(1396, 1, 1);
```

**Sample response:**

```json
{
  "id": 62085,
  "imdb_id": "tt0959621",
  "tvdb_id": 349232,
  "freebase_id": null,
  "freebase_mid": null,
  "tvrage_id": 0,
  "wikidata_id": "Q1079417"
}
```

</details>

<details>
<summary>getTvEpisodeImages</summary>

Retrieves the still images available for a TV episode.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `seasonNumber` | <code>int</code> | Yes | Season number |
| `episodeNumber` | <code>int</code> | Yes | Episode number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code |
| `queries.includeImageLanguage` | <code>string</code> | No | Comma-separated ISO-639-1 language codes to include |

**Returns:** `GetTvEpisodeImagesResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvEpisodeImagesResponse result = check client->getTvEpisodeImages(1396, 1, 1);
```

**Sample response:**

```json
{
  "id": 62085,
  "stills": [
    {
      "aspect_ratio": 1.778,
      "file_path": "/episode_still.jpg",
      "width": 1920,
      "height": 1080,
      "vote_average": 5.3,
      "vote_count": 2
    }
  ]
}
```

</details>

<details>
<summary>getTvEpisodeTranslations</summary>

Retrieves the translated metadata of a TV episode across all supported languages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `seasonNumber` | <code>int</code> | Yes | Season number |
| `episodeNumber` | <code>int</code> | Yes | Episode number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetTvEpisodeTranslationsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvEpisodeTranslationsResponse result = check client->getTvEpisodeTranslations(1396, 1, 1);
```

**Sample response:**

```json
{
  "id": 62085,
  "translations": [
    {
      "iso_3166_1": "DE",
      "iso_639_1": "de",
      "name": "Deutsch",
      "english_name": "German",
      "data": {"name": "Pilot", "overview": "Walter White, ein Chemielehrer..."}
    }
  ]
}
```

</details>

<details>
<summary>getTvEpisodeVideos</summary>

Retrieves the trailers, teasers, and clips available for a TV episode.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `seasonNumber` | <code>int</code> | Yes | Season number |
| `episodeNumber` | <code>int</code> | Yes | Episode number |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.includeVideoLanguage` | <code>string</code> | No | Comma-separated language codes to filter videos |

**Returns:** `VideosResponse|error`

**Sample code:**

```ballerina
themoviedb:VideosResponse result = check client->getTvEpisodeVideos(1396, 1, 1);
```

**Sample response:**

```json
{
  "id": 62085,
  "results": [
    {
      "id": "xyz789",
      "key": "ABC123",
      "name": "Pilot - Behind the Scenes",
      "site": "YouTube",
      "type": "Featurette",
      "official": false,
      "iso_3166_1": "US",
      "iso_639_1": "en",
      "size": 720
    }
  ]
}
```

</details>

<details>
<summary>addTvEpisodeRating</summary>

Submits a rating for a TV episode on behalf of the authenticated user or guest session. The rating value must be between 0.5 and 10.0 in 0.5 increments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `seasonNumber` | <code>int</code> | Yes | Season number |
| `episodeNumber` | <code>int</code> | Yes | Episode number |
| `payload` | <code>RatingRequest</code> | Yes | Rating value to submit |
| `headers` | <code>AddTvEpisodeRatingHeaders</code> | No | Request headers including Content-Type |
| `queries.sessionId` | <code>string</code> | No | Session ID for authentication |
| `queries.guestSessionId` | <code>string</code> | No | Guest session ID |

**Returns:** `StatusResponse|error`

**Sample code:**

```ballerina
themoviedb:RatingRequest payload = {value: 8.0};
themoviedb:StatusResponse result = check client->addTvEpisodeRating(1396, 1, 1, payload, sessionId = "79191836ddaa0da3df76a5ffef6f07ad6ab0c641");
```

**Sample response:**

```json
{
  "status_code": 1,
  "status_message": "Success."
}
```

</details>

<details>
<summary>deleteTvEpisodeRating</summary>

Removes the rating previously submitted for a TV episode by the authenticated user or guest session.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `seriesId` | <code>int</code> | Yes | TMDB TV series ID |
| `seasonNumber` | <code>int</code> | Yes | Season number |
| `episodeNumber` | <code>int</code> | Yes | Episode number |
| `headers` | <code>DeleteTvEpisodeRatingHeaders</code> | No | Request headers |
| `queries.sessionId` | <code>string</code> | No | Session ID for authentication |
| `queries.guestSessionId` | <code>string</code> | No | Guest session ID |

**Returns:** `DeleteStatusResponse|error`

**Sample code:**

```ballerina
themoviedb:DeleteStatusResponse result = check client->deleteTvEpisodeRating(1396, 1, 1, sessionId = "79191836ddaa0da3df76a5ffef6f07ad6ab0c641");
```

**Sample response:**

```json
{
  "status_code": 13,
  "status_message": "The item/record was deleted successfully."
}
```

</details>

<details>
<summary>getTvEpisodeGroupDetails</summary>

Retrieves the details of a TV episode group, including its groups and the episodes within each group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `tvEpisodeGroupId` | <code>string</code> | Yes | TMDB episode group ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GetTvEpisodeGroupDetailsResponse|error`

**Sample code:**

```ballerina
themoviedb:GetTvEpisodeGroupDetailsResponse result = check client->getTvEpisodeGroupDetails("5acf93e60e0a26346d0000ce");
```

**Sample response:**

```json
{
  "id": "5acf93e60e0a26346d0000ce",
  "name": "Aired Order",
  "type": 1,
  "description": "",
  "episode_count": 62,
  "group_count": 5,
  "network": null,
  "groups": [
    {
      "id": "group1",
      "name": "Season 1",
      "order": 0,
      "episodes": [
        {"id": 62085, "name": "Pilot", "episode_number": 1}
      ]
    }
  ]
}
```

</details>

#### Watch Providers

<details>
<summary>listWatchProviderRegions</summary>

Retrieves the list of regions supported by the TMDB watch provider data.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |

**Returns:** `ListWatchProviderRegionsResponse|error`

**Sample code:**

```ballerina
themoviedb:ListWatchProviderRegionsResponse result = check client->listWatchProviderRegions();
```

**Sample response:**

```json
{
  "results": [
    {"iso_3166_1": "US", "english_name": "United States of America", "native_name": "United States"},
    {"iso_3166_1": "GB", "english_name": "United Kingdom", "native_name": "United Kingdom"}
  ]
}
```

</details>

<details>
<summary>listMovieWatchProviders</summary>

Retrieves the full list of movie watch providers available on TMDB, optionally filtered by region.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.watchRegion` | <code>string</code> | No | ISO 3166-1 country code to filter providers |

**Returns:** `WatchProviderListResponse|error`

**Sample code:**

```ballerina
themoviedb:WatchProviderListResponse result = check client->listMovieWatchProviders(watchRegion = "US");
```

**Sample response:**

```json
{
  "results": [
    {
      "provider_id": 8,
      "provider_name": "Netflix",
      "logo_path": "/t2yyOv40HZeVlLjYsCsPHnWLk4W.jpg",
      "display_priority": 0
    },
    {
      "provider_id": 2,
      "provider_name": "Apple TV",
      "logo_path": "/9ghgSC0MA082EL6HLCW3GalykFD.jpg",
      "display_priority": 1
    }
  ]
}
```

</details>

<details>
<summary>listTvWatchProviders</summary>

Retrieves the full list of TV watch providers available on TMDB, optionally filtered by region.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `queries.language` | <code>string</code> | No | ISO 639-1 language code (default: `"en-US"`) |
| `queries.watchRegion` | <code>string</code> | No | ISO 3166-1 country code to filter providers |

**Returns:** `WatchProviderListResponse|error`

**Sample code:**

```ballerina
themoviedb:WatchProviderListResponse result = check client->listTvWatchProviders(watchRegion = "US");
```

**Sample response:**

```json
{
  "results": [
    {
      "provider_id": 8,
      "provider_name": "Netflix",
      "logo_path": "/t2yyOv40HZeVlLjYsCsPHnWLk4W.jpg",
      "display_priority": 0
    },
    {
      "provider_id": 1899,
      "provider_name": "Max",
      "logo_path": "/Ajqyt5aNxNGjmF9uOfxArGrdf3X.jpg",
      "display_priority": 2
    }
  ]
}
```

</details>
