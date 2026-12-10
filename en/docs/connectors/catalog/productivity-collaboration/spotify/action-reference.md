---
connector: true
connector_name: "spotify"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Spotify connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Search the Spotify catalog, manage a user's library and playlists, follow artists and users, and control playback on a user's devices |

---

## Client

The Spotify `Client` provides access to the full Spotify Web API, covering catalog browsing, user library management, playlist operations, following, playback control, and user profile and history.

### Configuration

#### ConnectionConfig

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:BearerTokenConfig&#124;OAuth2RefreshTokenGrantConfig</code> | Required | Authentication configuration; use `OAuth2RefreshTokenGrantConfig` with a refresh token for user-scoped operations |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version to use when communicating with the Spotify API |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | HTTP/1.x protocol settings |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | HTTP/2 protocol settings |
| `timeout` | <code>decimal</code> | <code>30</code> | Maximum time in seconds to wait for a response |
| `forwarded` | <code>string</code> | <code>"disable"</code> | Setting for `forwarded`/`x-forwarded` header handling |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Redirect behaviour configuration |
| `poolConfig` | <code>http:PoolConfiguration</code> | Optional | Connection pool configuration |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching configuration |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Compression handling for the `accept-encoding` header |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | Optional | Circuit breaker configuration |
| `retryConfig` | <code>http:RetryConfig</code> | Optional | Retry configuration |
| `cookieConfig` | <code>http:CookieConfig</code> | Optional | Cookie handling configuration |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | <code>&#123;&#125;</code> | Inbound response size limits |
| `secureSocket` | <code>http:ClientSecureSocket</code> | Optional | SSL/TLS configuration |
| `proxy` | <code>http:ProxyConfig</code> | Optional | Proxy server configuration |
| `socketConfig` | <code>http:ClientSocketConfig</code> | <code>&#123;&#125;</code> | Client socket configuration |
| `validation` | <code>boolean</code> | <code>true</code> | Enables inbound payload validation using the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Treats `nil` values as optional and absent fields as nilable during data binding |

### Initializing the client

```ballerina
import ballerinax/spotify;

spotify:ConnectionConfig config = {
    auth: {
        clientId: "<clientId>",
        clientSecret: "<clientSecret>",
        refreshToken: "<refreshToken>"
    }
};
spotify:Client client = check new (config);
```

### Operations

#### Catalog — Albums

<details>
<summary>Get Album</summary>

<div>

Retrieves the full details of a single album by its Spotify ID, including tracks, artists, images, and release metadata.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The Spotify ID of the album |
| `queries.market` | <code>string</code> | No | ISO 3166-1 alpha-2 country code to filter content available in that market |

**Returns:** `AlbumObject|error`

**Sample code:**

```ballerina
spotify:AlbumObject album = check client->getAlbum("4aawyAB9vmqN3uQ7FjRGTy");
```

**Sample response:**

```json
{
  "id": "4aawyAB9vmqN3uQ7FjRGTy",
  "name": "Global Warming",
  "album_type": "album",
  "total_tracks": 18,
  "release_date": "2012-11-16",
  "release_date_precision": "day",
  "type": "album",
  "uri": "spotify:album:4aawyAB9vmqN3uQ7FjRGTy",
  "href": "https://api.spotify.com/v1/albums/4aawyAB9vmqN3uQ7FjRGTy",
  "artists": [
    {
      "id": "1dfeR4HaWDbWqFHLkxsg1d",
      "name": "Pitbull",
      "type": "artist",
      "external_urls": {"spotify": "https://open.spotify.com/artist/1dfeR4HaWDbWqFHLkxsg1d"}
    }
  ],
  "images": [{"url": "https://i.scdn.co/image/ab67616d0000b273", "width": 640, "height": 640}],
  "external_urls": {"spotify": "https://open.spotify.com/album/4aawyAB9vmqN3uQ7FjRGTy"}
}
```

</div>
</details>

<details>
<summary>Get Album Tracks</summary>

<div>

Returns a paged list of simplified track objects for the specified album.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The Spotify ID of the album |
| `queries.market` | <code>string</code> | No | ISO 3166-1 alpha-2 country code to filter tracks available in that market |
| `queries.offset` | <code>int</code> | No | Index of the first item to return; default: `0` |
| `queries.limit` | <code>int</code> | No | Maximum number of items to return (1–50); default: `20` |

**Returns:** `PagingSimplifiedTrackObject|error`

**Sample code:**

```ballerina
spotify:PagingSimplifiedTrackObject tracks = check client->listAlbumTracks("4aawyAB9vmqN3uQ7FjRGTy");
```

**Sample response:**

```json
{
  "href": "https://api.spotify.com/v1/albums/4aawyAB9vmqN3uQ7FjRGTy/tracks",
  "limit": 20,
  "offset": 0,
  "total": 18,
  "next": null,
  "previous": null,
  "items": [
    {
      "id": "1301WleyT98MSxVHPZCA6M",
      "name": "Feel This Moment",
      "duration_ms": 234300,
      "explicit": false,
      "track_number": 1,
      "disc_number": 1,
      "uri": "spotify:track:1301WleyT98MSxVHPZCA6M",
      "external_urls": {"spotify": "https://open.spotify.com/track/1301WleyT98MSxVHPZCA6M"}
    }
  ]
}
```

</div>
</details>

#### Catalog — Artists

<details>
<summary>Get Artist</summary>

<div>

Retrieves the full details of a single artist by their Spotify ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The Spotify ID of the artist |

**Returns:** `ArtistObject|error`

**Sample code:**

```ballerina
spotify:ArtistObject artist = check client->getArtist("1dfeR4HaWDbWqFHLkxsg1d");
```

**Sample response:**

```json
{
  "id": "1dfeR4HaWDbWqFHLkxsg1d",
  "name": "Pitbull",
  "type": "artist",
  "uri": "spotify:artist:1dfeR4HaWDbWqFHLkxsg1d",
  "href": "https://api.spotify.com/v1/artists/1dfeR4HaWDbWqFHLkxsg1d",
  "images": [{"url": "https://i.scdn.co/image/ab6761610000e5eb", "width": 640, "height": 640}],
  "external_urls": {"spotify": "https://open.spotify.com/artist/1dfeR4HaWDbWqFHLkxsg1d"}
}
```

</div>
</details>

<details>
<summary>Get Artist's Albums</summary>

<div>

Returns a paged list of albums associated with the specified artist, optionally filtered by album group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The Spotify ID of the artist |
| `queries.market` | <code>string</code> | No | ISO 3166-1 alpha-2 country code to filter albums available in that market |
| `queries.includeGroups` | <code>string</code> | No | Comma-separated list of album types to filter: `album`, `single`, `appears_on`, `compilation` |
| `queries.offset` | <code>int</code> | No | Index of the first item to return; default: `0` |
| `queries.limit` | <code>int</code> | No | Maximum number of items to return (1–10); default: `5` |

**Returns:** `PagingArtistDiscographyAlbumObject|error`

**Sample code:**

```ballerina
spotify:PagingArtistDiscographyAlbumObject albums = check client->listArtistAlbums("1dfeR4HaWDbWqFHLkxsg1d", queries = {includeGroups: "album,single"});
```

**Sample response:**

```json
{
  "href": "https://api.spotify.com/v1/artists/1dfeR4HaWDbWqFHLkxsg1d/albums",
  "limit": 5,
  "offset": 0,
  "total": 23,
  "next": "https://api.spotify.com/v1/artists/1dfeR4HaWDbWqFHLkxsg1d/albums?offset=5&limit=5",
  "previous": null,
  "items": [
    {
      "id": "4aawyAB9vmqN3uQ7FjRGTy",
      "name": "Global Warming",
      "album_type": "album",
      "album_group": "album",
      "total_tracks": 18,
      "release_date": "2012-11-16",
      "release_date_precision": "day",
      "type": "album",
      "uri": "spotify:album:4aawyAB9vmqN3uQ7FjRGTy",
      "external_urls": {"spotify": "https://open.spotify.com/album/4aawyAB9vmqN3uQ7FjRGTy"}
    }
  ]
}
```

</div>
</details>

#### Catalog — Shows and Episodes

<details>
<summary>Get Show</summary>

<div>

Retrieves the full details of a podcast show by its Spotify ID, including its episodes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The Spotify ID of the show |
| `queries.market` | <code>string</code> | No | ISO 3166-1 alpha-2 country code to filter content available in that market |

**Returns:** `ShowObject|error`

**Sample code:**

```ballerina
spotify:ShowObject show = check client->getShow("38bS44xjbVVZ3No3ByF1dJ");
```

**Sample response:**

```json
{
  "id": "38bS44xjbVVZ3No3ByF1dJ",
  "name": "Radiolab",
  "description": "Radiolab is on a curiosity bender.",
  "type": "show",
  "total_episodes": 150,
  "explicit": false,
  "uri": "spotify:show:38bS44xjbVVZ3No3ByF1dJ",
  "href": "https://api.spotify.com/v1/shows/38bS44xjbVVZ3No3ByF1dJ",
  "images": [{"url": "https://i.scdn.co/image/ab6765630000ba8a", "width": 640, "height": 640}],
  "languages": ["en"],
  "external_urls": {"spotify": "https://open.spotify.com/show/38bS44xjbVVZ3No3ByF1dJ"}
}
```

</div>
</details>

<details>
<summary>Get Show Episodes</summary>

<div>

Returns a paged list of simplified episode objects for the specified show.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The Spotify ID of the show |
| `queries.market` | <code>string</code> | No | ISO 3166-1 alpha-2 country code to filter content available in that market |
| `queries.offset` | <code>int</code> | No | Index of the first item to return; default: `0` |
| `queries.limit` | <code>int</code> | No | Maximum number of items to return (1–50); default: `20` |

**Returns:** `PagingSimplifiedEpisodeObject|error`

**Sample code:**

```ballerina
spotify:PagingSimplifiedEpisodeObject episodes = check client->listShowEpisodes("38bS44xjbVVZ3No3ByF1dJ");
```

**Sample response:**

```json
{
  "href": "https://api.spotify.com/v1/shows/38bS44xjbVVZ3No3ByF1dJ/episodes",
  "limit": 20,
  "offset": 0,
  "total": 150,
  "next": "https://api.spotify.com/v1/shows/38bS44xjbVVZ3No3ByF1dJ/episodes?offset=20&limit=20",
  "previous": null,
  "items": [
    {
      "id": "512ojhOuo1ktJprKbVcKyQ",
      "name": "Bit Flip",
      "description": "A mathematical quirk that explains cosmic rays and voting machines.",
      "duration_ms": 1801333,
      "explicit": false,
      "release_date": "2019-08-09",
      "release_date_precision": "day",
      "type": "episode",
      "uri": "spotify:episode:512ojhOuo1ktJprKbVcKyQ",
      "href": "https://api.spotify.com/v1/episodes/512ojhOuo1ktJprKbVcKyQ"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get Episode</summary>

<div>

Retrieves the full details of a podcast episode by its Spotify ID, including its parent show.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The Spotify ID of the episode |
| `queries.market` | <code>string</code> | No | ISO 3166-1 alpha-2 country code to filter content available in that market |

**Returns:** `EpisodeObject|error`

**Sample code:**

```ballerina
spotify:EpisodeObject episode = check client->getEpisode("512ojhOuo1ktJprKbVcKyQ");
```

**Sample response:**

```json
{
  "id": "512ojhOuo1ktJprKbVcKyQ",
  "name": "Bit Flip",
  "description": "A mathematical quirk that explains cosmic rays and voting machines.",
  "duration_ms": 1801333,
  "explicit": false,
  "release_date": "2019-08-09",
  "release_date_precision": "day",
  "type": "episode",
  "uri": "spotify:episode:512ojhOuo1ktJprKbVcKyQ",
  "href": "https://api.spotify.com/v1/episodes/512ojhOuo1ktJprKbVcKyQ",
  "show": {
    "id": "38bS44xjbVVZ3No3ByF1dJ",
    "name": "Radiolab",
    "type": "show",
    "uri": "spotify:show:38bS44xjbVVZ3No3ByF1dJ"
  },
  "external_urls": {"spotify": "https://open.spotify.com/episode/512ojhOuo1ktJprKbVcKyQ"}
}
```

</div>
</details>

#### Catalog — Audiobooks and Chapters

<details>
<summary>Get an Audiobook</summary>

<div>

Retrieves the full details of a single audiobook by its Spotify ID, including its chapters.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The Spotify ID of the audiobook |
| `queries.market` | <code>string</code> | No | ISO 3166-1 alpha-2 country code to filter content available in that market |

**Returns:** `AudiobookObject|error`

**Sample code:**

```ballerina
spotify:AudiobookObject audiobook = check client->getAudiobook("7iHfbu1YPACw6oZPAFJtqe");
```

**Sample response:**

```json
{
  "id": "7iHfbu1YPACw6oZPAFJtqe",
  "name": "Harry Potter and the Philosopher's Stone",
  "description": "Narrated by Stephen Fry.",
  "type": "audiobook",
  "total_chapters": 17,
  "explicit": false,
  "uri": "spotify:audiobook:7iHfbu1YPACw6oZPAFJtqe",
  "href": "https://api.spotify.com/v1/audiobooks/7iHfbu1YPACw6oZPAFJtqe",
  "authors": [{"name": "J.K. Rowling"}],
  "narrators": [{"name": "Stephen Fry"}],
  "languages": ["en"],
  "images": [{"url": "https://i.scdn.co/image/ab676663000022a8", "width": 300, "height": 300}],
  "external_urls": {"spotify": "https://open.spotify.com/audiobook/7iHfbu1YPACw6oZPAFJtqe"}
}
```

</div>
</details>

<details>
<summary>Get Audiobook Chapters</summary>

<div>

Returns a paged list of simplified chapter objects for the specified audiobook.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The Spotify ID of the audiobook |
| `queries.market` | <code>string</code> | No | ISO 3166-1 alpha-2 country code to filter content available in that market |
| `queries.offset` | <code>int</code> | No | Index of the first item to return; default: `0` |
| `queries.limit` | <code>int</code> | No | Maximum number of items to return (1–50); default: `20` |

**Returns:** `PagingSimplifiedChapterObject|error`

**Sample code:**

```ballerina
spotify:PagingSimplifiedChapterObject chapters = check client->listAudiobookChapters("7iHfbu1YPACw6oZPAFJtqe");
```

**Sample response:**

```json
{
  "href": "https://api.spotify.com/v1/audiobooks/7iHfbu1YPACw6oZPAFJtqe/chapters",
  "limit": 20,
  "offset": 0,
  "total": 17,
  "next": null,
  "previous": null,
  "items": [
    {
      "id": "0D5wENdkdwbqlrHoaJ9g29",
      "name": "Chapter 1 - The Boy Who Lived",
      "chapter_number": 1,
      "duration_ms": 1998333,
      "explicit": false,
      "type": "episode",
      "uri": "spotify:chapter:0D5wENdkdwbqlrHoaJ9g29",
      "href": "https://api.spotify.com/v1/chapters/0D5wENdkdwbqlrHoaJ9g29"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get a Chapter</summary>

<div>

Retrieves the full details of a single audiobook chapter by its Spotify ID, including its parent audiobook.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The Spotify ID of the chapter |
| `queries.market` | <code>string</code> | No | ISO 3166-1 alpha-2 country code to filter content available in that market |

**Returns:** `ChapterObject|error`

**Sample code:**

```ballerina
spotify:ChapterObject chapter = check client->getChapter("0D5wENdkdwbqlrHoaJ9g29");
```

**Sample response:**

```json
{
  "id": "0D5wENdkdwbqlrHoaJ9g29",
  "name": "Chapter 1 - The Boy Who Lived",
  "chapter_number": 1,
  "duration_ms": 1998333,
  "explicit": false,
  "type": "episode",
  "uri": "spotify:chapter:0D5wENdkdwbqlrHoaJ9g29",
  "href": "https://api.spotify.com/v1/chapters/0D5wENdkdwbqlrHoaJ9g29",
  "audiobook": {
    "id": "7iHfbu1YPACw6oZPAFJtqe",
    "name": "Harry Potter and the Philosopher's Stone",
    "type": "audiobook"
  },
  "external_urls": {"spotify": "https://open.spotify.com/chapter/0D5wENdkdwbqlrHoaJ9g29"}
}
```

</div>
</details>

#### Catalog — Tracks

<details>
<summary>Get Track</summary>

<div>

Retrieves the full details of a single track by its Spotify ID, including album, artists, and duration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The Spotify ID of the track |
| `queries.market` | <code>string</code> | No | ISO 3166-1 alpha-2 country code to filter content available in that market |

**Returns:** `TrackObject|error`

**Sample code:**

```ballerina
spotify:TrackObject track = check client->getTrack("4iV5W9uYEdYUVa79Axb7Rh");
```

**Sample response:**

```json
{
  "id": "4iV5W9uYEdYUVa79Axb7Rh",
  "name": "I Will Survive",
  "duration_ms": 198466,
  "explicit": false,
  "track_number": 1,
  "disc_number": 1,
  "type": "track",
  "uri": "spotify:track:4iV5W9uYEdYUVa79Axb7Rh",
  "href": "https://api.spotify.com/v1/tracks/4iV5W9uYEdYUVa79Axb7Rh",
  "artists": [
    {
      "id": "2wIVse2owClT7go1WT98tk",
      "name": "Gloria Gaynor",
      "type": "artist",
      "external_urls": {"spotify": "https://open.spotify.com/artist/2wIVse2owClT7go1WT98tk"}
    }
  ],
  "album": {
    "id": "1je1IMUlBXcx1Fz0WE7oPT",
    "name": "I Will Survive",
    "album_type": "single",
    "total_tracks": 1,
    "release_date": "1978-10-01",
    "release_date_precision": "day",
    "type": "album"
  },
  "external_urls": {"spotify": "https://open.spotify.com/track/4iV5W9uYEdYUVa79Axb7Rh"}
}
```

</div>
</details>

#### Search

<details>
<summary>Search for Item</summary>

<div>

Searches the Spotify catalog for tracks, albums, artists, playlists, shows, episodes, or audiobooks matching the given query string.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries.q` | <code>string</code> | Yes | Search query; supports field filters such as `artist:`, `album:`, `track:`, `year:`, `genre:` |
| `queries.type` | <code>("album"&#124;"artist"&#124;"playlist"&#124;"track"&#124;"show"&#124;"episode"&#124;"audiobook")[]</code> | Yes | Item types to search across |
| `queries.market` | <code>string</code> | No | ISO 3166-1 alpha-2 country code to filter results to a specific market |
| `queries.offset` | <code>int</code> | No | Index of the first result to return (0–1000); default: `0` |
| `queries.limit` | <code>int</code> | No | Maximum number of results per type (1–10); default: `5` |
| `queries.includeExternal` | <code>"audio"</code> | No | Pass `"audio"` to include externally hosted audio content in results |

**Returns:** `SearchResultsResponse|error`

**Sample code:**

```ballerina
spotify:SearchResultsResponse results = check client->searchItems(queries = {q: "Bohemian Rhapsody", 'type: ["track", "artist"]});
```

**Sample response:**

```json
{
  "tracks": {
    "href": "https://api.spotify.com/v1/search?query=Bohemian+Rhapsody&type=track&offset=0&limit=5",
    "limit": 5,
    "offset": 0,
    "total": 143,
    "next": "https://api.spotify.com/v1/search?query=Bohemian+Rhapsody&type=track&offset=5&limit=5",
    "previous": null,
    "items": [
      {
        "id": "7tFiyTwD0nx5a1eklYtX2J",
        "name": "Bohemian Rhapsody",
        "duration_ms": 354947,
        "explicit": false,
        "type": "track",
        "uri": "spotify:track:7tFiyTwD0nx5a1eklYtX2J"
      }
    ]
  },
  "artists": {
    "href": "https://api.spotify.com/v1/search?query=Bohemian+Rhapsody&type=artist&offset=0&limit=5",
    "limit": 5,
    "offset": 0,
    "total": 1,
    "items": [
      {
        "id": "1dfeR4HaWDbWqFHLkxsg1d",
        "name": "Queen",
        "type": "artist",
        "uri": "spotify:artist:1dfeR4HaWDbWqFHLkxsg1d"
      }
    ]
  }
}
```

</div>
</details>

#### User Profile

<details>
<summary>Get Current User's Profile</summary>

<div>

Retrieves the profile information for the currently authenticated user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional request headers |

**Returns:** `PrivateUserObject|error`

**Sample code:**

```ballerina
spotify:PrivateUserObject profile = check client->getCurrentUserProfile();
```

**Sample response:**

```json
{
  "id": "smedjan",
  "display_name": "JM Wizzler",
  "account_id": "d8c9e8e3-4e76-4e3c-8d84-4e2a3f8e7c1a",
  "type": "user",
  "uri": "spotify:user:smedjan",
  "href": "https://api.spotify.com/v1/users/smedjan",
  "external_urls": {"spotify": "https://open.spotify.com/user/smedjan"}
}
```

</div>
</details>

#### Playlists

<details>
<summary>Get Playlist</summary>

<div>

Retrieves the full details of a playlist by its Spotify ID, including its owner, images, and items.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `playlistId` | <code>string</code> | Yes | The Spotify ID of the playlist |
| `queries.market` | <code>string</code> | No | ISO 3166-1 alpha-2 country code to filter tracks available in that market |
| `queries.additionalTypes` | <code>string</code> | No | Comma-separated list of additional item types beyond `track` to include (e.g. `episode`) |
| `queries.fields` | <code>string</code> | No | Comma-separated list of fields to return; prefix a field with `!` to exclude it |

**Returns:** `PlaylistObject|error`

**Sample code:**

```ballerina
spotify:PlaylistObject playlist = check client->getPlaylist("3cEYpjA9oz9GiPac4AsH4n");
```

**Sample response:**

```json
{
  "id": "3cEYpjA9oz9GiPac4AsH4n",
  "name": "This Is Queen",
  "description": "The definitive collection of songs by Queen.",
  "public": true,
  "collaborative": false,
  "snapshot_id": "MTYsNmNiM2Y0NThjZDI5NzUyMWY1NzZhNGVlYTkxMTkxNjE4MDEwZWM=",
  "type": "playlist",
  "uri": "spotify:playlist:3cEYpjA9oz9GiPac4AsH4n",
  "href": "https://api.spotify.com/v1/playlists/3cEYpjA9oz9GiPac4AsH4n",
  "owner": {"id": "spotify", "type": "user", "uri": "spotify:user:spotify"},
  "images": [{"url": "https://i.scdn.co/image/ab67706f00000002", "width": 300, "height": 300}],
  "external_urls": {"spotify": "https://open.spotify.com/playlist/3cEYpjA9oz9GiPac4AsH4n"}
}
```

</div>
</details>

<details>
<summary>Change Playlist Details</summary>

<div>

Updates the name, description, or public/collaborative status of a playlist. The authenticated user must own the playlist or be a designated collaborator.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `playlistId` | <code>string</code> | Yes | The Spotify ID of the playlist |
| `payload` | <code>UpdatePlaylistDetailsRequest</code> | Yes | Fields to update: `name`, `public`, `collaborative`, and/or `description` |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->updatePlaylistDetails("3cEYpjA9oz9GiPac4AsH4n", {name: "My Renamed Playlist", description: "Updated description"});
```

</div>
</details>

<details>
<summary>Get Playlist Items</summary>

<div>

Returns a paged list of track and episode objects in the specified playlist.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `playlistId` | <code>string</code> | Yes | The Spotify ID of the playlist |
| `queries.market` | <code>string</code> | No | ISO 3166-1 alpha-2 country code to filter items available in that market |
| `queries.additionalTypes` | <code>string</code> | No | Comma-separated additional item types beyond `track` to include (e.g. `episode`) |
| `queries.fields` | <code>string</code> | No | Comma-separated list of fields to return; prefix a field with `!` to exclude it |
| `queries.offset` | <code>int</code> | No | Index of the first item to return; default: `0` |
| `queries.limit` | <code>int</code> | No | Maximum number of items to return (1–50); default: `20` |

**Returns:** `PagingPlaylistTrackObject|error`

**Sample code:**

```ballerina
spotify:PagingPlaylistTrackObject items = check client->listPlaylistItems("3cEYpjA9oz9GiPac4AsH4n");
```

**Sample response:**

```json
{
  "href": "https://api.spotify.com/v1/playlists/3cEYpjA9oz9GiPac4AsH4n/items",
  "limit": 20,
  "offset": 0,
  "total": 50,
  "next": "https://api.spotify.com/v1/playlists/3cEYpjA9oz9GiPac4AsH4n/items?offset=20&limit=20",
  "previous": null,
  "items": [
    {
      "added_at": "2021-01-01T00:00:00Z",
      "is_local": false,
      "item": {
        "id": "7tFiyTwD0nx5a1eklYtX2J",
        "name": "Bohemian Rhapsody",
        "duration_ms": 354947,
        "type": "track",
        "uri": "spotify:track:7tFiyTwD0nx5a1eklYtX2J"
      }
    }
  ]
}
```

</div>
</details>

<details>
<summary>Update Playlist Items</summary>

<div>

Replaces the items in a playlist with a new list of URIs, or reorders a range of items within the playlist. Returns the new snapshot ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `playlistId` | <code>string</code> | Yes | The Spotify ID of the playlist |
| `payload` | <code>UpdatePlaylistItemsRequest</code> | Yes | Either `uris` to replace all items, or `range_start`/`insert_before`/`range_length` to reorder; optionally a `snapshot_id` to validate against |
| `queries.uris` | <code>string</code> | No | Comma-separated Spotify URIs to set (overrides body URIs if present in query string) |

**Returns:** `PlaylistSnapshotResponse|error`

**Sample code:**

```ballerina
spotify:PlaylistSnapshotResponse snapshot = check client->updatePlaylistItems(
    "3cEYpjA9oz9GiPac4AsH4n",
    {uris: ["spotify:track:4iV5W9uYEdYUVa79Axb7Rh", "spotify:track:1301WleyT98MSxVHPZCA6M"]}
);
```

**Sample response:**

```json
{
  "snapshot_id": "MTYsNmNiM2Y0NThjZDI5NzUyMWY1NzZhNGVlYTkxMTkxNjE4MDEwZWM="
}
```

</div>
</details>

<details>
<summary>Add Items to Playlist</summary>

<div>

Appends or inserts tracks and episodes into the specified playlist and returns the new snapshot ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `playlistId` | <code>string</code> | Yes | The Spotify ID of the playlist |
| `payload` | <code>AddItemsToPlaylistRequest</code> | Yes | Array of Spotify `uris` to add, and an optional zero-based `position` at which to insert them |
| `queries.uris` | <code>string</code> | No | Comma-separated Spotify URIs to add (overrides body URIs if present in query string) |
| `queries.position` | <code>int</code> | No | Zero-based index at which to insert the items |

**Returns:** `PlaylistSnapshotResponse|error`

**Sample code:**

```ballerina
spotify:PlaylistSnapshotResponse snapshot = check client->addItemsToPlaylist(
    "3cEYpjA9oz9GiPac4AsH4n",
    {uris: ["spotify:track:4iV5W9uYEdYUVa79Axb7Rh"]}
);
```

**Sample response:**

```json
{
  "snapshot_id": "MTYsNmNiM2Y0NThjZDI5NzUyMWY1NzZhNGVlYTkxMTkxNjE4MDEwZWM="
}
```

</div>
</details>

<details>
<summary>Remove Playlist Items</summary>

<div>

Removes one or more tracks or episodes from the specified playlist and returns the new snapshot ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `playlistId` | <code>string</code> | Yes | The Spotify ID of the playlist |
| `payload` | <code>RemovePlaylistItemsRequest</code> | Yes | Array of item objects with `uri` fields to remove; optionally a `snapshotId` to validate against |

**Returns:** `PlaylistSnapshotResponse|error`

**Sample code:**

```ballerina
spotify:PlaylistSnapshotResponse snapshot = check client->removePlaylistItems(
    "3cEYpjA9oz9GiPac4AsH4n",
    {items: [{uri: "spotify:track:4iV5W9uYEdYUVa79Axb7Rh"}]}
);
```

**Sample response:**

```json
{
  "snapshot_id": "MTYsNmNiM2Y0NThjZDI5NzUyMWY1NzZhNGVlYTkxMTkxNjE4MDEwZWM="
}
```

</div>
</details>

<details>
<summary>Get Current User's Playlists</summary>

<div>

Returns a paged list of the playlists owned or followed by the current authenticated user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries.offset` | <code>int</code> | No | Index of the first playlist to return; default: `0` |
| `queries.limit` | <code>int</code> | No | Maximum number of playlists to return (1–50); default: `20` |

**Returns:** `PagingPlaylistObject|error`

**Sample code:**

```ballerina
spotify:PagingPlaylistObject playlists = check client->listCurrentUserPlaylists();
```

**Sample response:**

```json
{
  "href": "https://api.spotify.com/v1/me/playlists",
  "limit": 20,
  "offset": 0,
  "total": 4,
  "next": null,
  "previous": null,
  "items": [
    {
      "id": "3cEYpjA9oz9GiPac4AsH4n",
      "name": "My Playlist",
      "public": false,
      "collaborative": false,
      "type": "playlist",
      "uri": "spotify:playlist:3cEYpjA9oz9GiPac4AsH4n",
      "external_urls": {"spotify": "https://open.spotify.com/playlist/3cEYpjA9oz9GiPac4AsH4n"}
    }
  ]
}
```

</div>
</details>

<details>
<summary>Create Playlist</summary>

<div>

Creates a new empty playlist in the current user's account and returns the created playlist object.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreatePlaylistRequest</code> | Yes | Playlist details: `name` (required), and optional `public`, `collaborative`, and `description` |

**Returns:** `PlaylistObject|error`

**Sample code:**

```ballerina
spotify:PlaylistObject playlist = check client->createPlaylist({
    name: "My Top Tracks",
    'public: false,
    description: "Created via Ballerina"
});
```

**Sample response:**

```json
{
  "id": "7i9thNcQEMBMYv0R0q9q3l",
  "name": "My Top Tracks",
  "description": "Created via Ballerina",
  "public": false,
  "collaborative": false,
  "snapshot_id": "MTYsNmNiM2Y0NThjZDI5NzUyMWY1NzZhNGVlYTkxMTkxNjE4MDEwZWM=",
  "type": "playlist",
  "uri": "spotify:playlist:7i9thNcQEMBMYv0R0q9q3l",
  "href": "https://api.spotify.com/v1/playlists/7i9thNcQEMBMYv0R0q9q3l",
  "external_urls": {"spotify": "https://open.spotify.com/playlist/7i9thNcQEMBMYv0R0q9q3l"}
}
```

</div>
</details>

<details>
<summary>Get Playlist Cover Image</summary>

<div>

Returns the cover image objects for the specified playlist in descending order of size.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `playlistId` | <code>string</code> | Yes | The Spotify ID of the playlist |

**Returns:** `ImageObject[]|error`

**Sample code:**

```ballerina
spotify:ImageObject[] images = check client->getPlaylistCoverImage("3cEYpjA9oz9GiPac4AsH4n");
```

**Sample response:**

```json
[
  {"url": "https://i.scdn.co/image/ab67706f00000002", "width": 640, "height": 640},
  {"url": "https://i.scdn.co/image/ab67706f00000003", "width": 300, "height": 300}
]
```

</div>
</details>

<details>
<summary>Add Custom Playlist Cover Image</summary>

<div>

Uploads a custom JPEG cover image (Base64-encoded) for the specified playlist. The authenticated user must own the playlist.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `playlistId` | <code>string</code> | Yes | The Spotify ID of the playlist |
| `request` | <code>http:Request</code> | Yes | An HTTP request whose body is the Base64-encoded JPEG image data with content type `image/jpeg` |

**Returns:** `error?`

**Sample code:**

```ballerina
http:Request imageRequest = new;
imageRequest.setPayload(base64EncodedJpeg, "image/jpeg");
check client->uploadPlaylistCoverImage("3cEYpjA9oz9GiPac4AsH4n", imageRequest);
```

</div>
</details>

#### Library

<details>
<summary>Get User's Saved Audiobooks</summary>

<div>

Returns a paged list of simplified audiobook objects saved in the current user's library.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries.offset` | <code>int</code> | No | Index of the first item to return; default: `0` |
| `queries.limit` | <code>int</code> | No | Maximum number of items to return (1–50); default: `20` |

**Returns:** `PagingSimplifiedAudiobookObject|error`

**Sample code:**

```ballerina
spotify:PagingSimplifiedAudiobookObject audiobooks = check client->listSavedAudiobooks();
```

**Sample response:**

```json
{
  "href": "https://api.spotify.com/v1/me/audiobooks",
  "limit": 20,
  "offset": 0,
  "total": 1,
  "next": null,
  "previous": null,
  "items": [
    {
      "id": "7iHfbu1YPACw6oZPAFJtqe",
      "name": "Harry Potter and the Philosopher's Stone",
      "type": "audiobook",
      "total_chapters": 17,
      "authors": [{"name": "J.K. Rowling"}],
      "narrators": [{"name": "Stephen Fry"}],
      "uri": "spotify:audiobook:7iHfbu1YPACw6oZPAFJtqe"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get User's Saved Albums</summary>

<div>

Returns a paged list of saved album objects from the current user's library, each wrapped with the date the album was saved.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries.market` | <code>string</code> | No | ISO 3166-1 alpha-2 country code to filter albums available in that market |
| `queries.offset` | <code>int</code> | No | Index of the first item to return; default: `0` |
| `queries.limit` | <code>int</code> | No | Maximum number of items to return (1–50); default: `20` |

**Returns:** `PagingSavedAlbumObject|error`

**Sample code:**

```ballerina
spotify:PagingSavedAlbumObject savedAlbums = check client->listSavedAlbums();
```

**Sample response:**

```json
{
  "href": "https://api.spotify.com/v1/me/albums",
  "limit": 20,
  "offset": 0,
  "total": 2,
  "next": null,
  "previous": null,
  "items": [
    {
      "added_at": "2023-05-10T10:00:00Z",
      "album": {
        "id": "4aawyAB9vmqN3uQ7FjRGTy",
        "name": "Global Warming",
        "album_type": "album",
        "total_tracks": 18,
        "release_date": "2012-11-16",
        "release_date_precision": "day",
        "type": "album",
        "uri": "spotify:album:4aawyAB9vmqN3uQ7FjRGTy"
      }
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get User's Saved Tracks</summary>

<div>

Returns a paged list of saved track objects from the current user's library, each wrapped with the date the track was saved.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries.market` | <code>string</code> | No | ISO 3166-1 alpha-2 country code to filter tracks available in that market |
| `queries.offset` | <code>int</code> | No | Index of the first item to return; default: `0` |
| `queries.limit` | <code>int</code> | No | Maximum number of items to return (1–50); default: `20` |

**Returns:** `PagingSavedTrackObject|error`

**Sample code:**

```ballerina
spotify:PagingSavedTrackObject savedTracks = check client->listSavedTracks();
```

**Sample response:**

```json
{
  "href": "https://api.spotify.com/v1/me/tracks",
  "limit": 20,
  "offset": 0,
  "total": 53,
  "next": "https://api.spotify.com/v1/me/tracks?offset=20&limit=20",
  "previous": null,
  "items": [
    {
      "added_at": "2023-11-01T09:30:00Z",
      "track": {
        "id": "4iV5W9uYEdYUVa79Axb7Rh",
        "name": "I Will Survive",
        "duration_ms": 198466,
        "type": "track",
        "uri": "spotify:track:4iV5W9uYEdYUVa79Axb7Rh"
      }
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get User's Saved Episodes</summary>

<div>

Returns a paged list of saved episode objects from the current user's library, each wrapped with the date the episode was saved.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries.market` | <code>string</code> | No | ISO 3166-1 alpha-2 country code to filter episodes available in that market |
| `queries.offset` | <code>int</code> | No | Index of the first item to return; default: `0` |
| `queries.limit` | <code>int</code> | No | Maximum number of items to return (1–50); default: `20` |

**Returns:** `PagingSavedEpisodeObject|error`

**Sample code:**

```ballerina
spotify:PagingSavedEpisodeObject savedEpisodes = check client->listSavedEpisodes();
```

**Sample response:**

```json
{
  "href": "https://api.spotify.com/v1/me/episodes",
  "limit": 20,
  "offset": 0,
  "total": 10,
  "next": null,
  "previous": null,
  "items": [
    {
      "added_at": "2024-01-15T14:00:00Z",
      "episode": {
        "id": "512ojhOuo1ktJprKbVcKyQ",
        "name": "Bit Flip",
        "duration_ms": 1801333,
        "type": "episode",
        "uri": "spotify:episode:512ojhOuo1ktJprKbVcKyQ"
      }
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get User's Saved Shows</summary>

<div>

Returns a paged list of saved show (podcast) objects from the current user's library, each wrapped with the date the show was saved.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries.offset` | <code>int</code> | No | Index of the first item to return; default: `0` |
| `queries.limit` | <code>int</code> | No | Maximum number of items to return (1–50); default: `20` |

**Returns:** `PagingSavedShowObject|error`

**Sample code:**

```ballerina
spotify:PagingSavedShowObject savedShows = check client->listSavedShows();
```

**Sample response:**

```json
{
  "href": "https://api.spotify.com/v1/me/shows",
  "limit": 20,
  "offset": 0,
  "total": 2,
  "next": null,
  "previous": null,
  "items": [
    {
      "added_at": "2023-06-20T08:00:00Z",
      "show": {
        "id": "38bS44xjbVVZ3No3ByF1dJ",
        "name": "Radiolab",
        "total_episodes": 150,
        "type": "show",
        "uri": "spotify:show:38bS44xjbVVZ3No3ByF1dJ"
      }
    }
  ]
}
```

</div>
</details>

<details>
<summary>Save Items to Library</summary>

<div>

Saves one or more Spotify items (tracks, albums, episodes, shows, audiobooks, users, or playlists) to the current user's library.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries.uris` | <code>string</code> | Yes | Comma-separated list of Spotify URIs to save (maximum 40); supported types: `track`, `album`, `episode`, `show`, `audiobook`, `user`, `playlist` |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->saveLibraryItems(queries = {uris: "spotify:track:4iV5W9uYEdYUVa79Axb7Rh,spotify:album:4aawyAB9vmqN3uQ7FjRGTy"});
```

</div>
</details>

<details>
<summary>Remove Items from Library</summary>

<div>

Removes one or more Spotify items from the current user's library.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries.uris` | <code>string</code> | Yes | Comma-separated list of Spotify URIs to remove (maximum 40); supported types: `track`, `album`, `episode`, `show`, `audiobook`, `user`, `playlist` |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->removeLibraryItems(queries = {uris: "spotify:track:4iV5W9uYEdYUVa79Axb7Rh"});
```

</div>
</details>

<details>
<summary>Check User's Saved Items</summary>

<div>

Checks whether one or more Spotify items are saved in the current user's library. Returns a boolean array in the same order as the input URIs.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries.uris` | <code>string</code> | Yes | Comma-separated list of Spotify URIs to check (maximum 40); supported types: `track`, `album`, `episode`, `show`, `audiobook`, `artist`, `user`, `playlist` |

**Returns:** `boolean[]|error`

**Sample code:**

```ballerina
boolean[] isSaved = check client->checkSavedLibraryItems(queries = {uris: "spotify:track:4iV5W9uYEdYUVa79Axb7Rh,spotify:track:1301WleyT98MSxVHPZCA6M"});
```

**Sample response:**

```json
[true, false]
```

</div>
</details>

#### User History and Top Items

<details>
<summary>Get User's Top Items</summary>

<div>

Returns a paged list of the current user's top artists or tracks based on calculated affinity over a chosen time range.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `type` | <code>"artists"&#124;"tracks"</code> | Yes | The type of entity to return |
| `queries.timeRange` | <code>string</code> | No | Time frame for affinity calculation: `long_term` (~1 year), `medium_term` (~6 months), or `short_term` (~4 weeks); default: `"medium_term"` |
| `queries.offset` | <code>int</code> | No | Index of the first item to return; default: `0` |
| `queries.limit` | <code>int</code> | No | Maximum number of items to return (1–50); default: `20` |

**Returns:** `PagingArtistOrTrackResponse|error`

**Sample code:**

```ballerina
spotify:PagingArtistOrTrackResponse topTracks = check client->listTopItems("tracks", queries = {timeRange: "short_term", 'limit: 10});
```

**Sample response:**

```json
{
  "href": "https://api.spotify.com/v1/me/top/tracks?time_range=short_term&limit=10&offset=0",
  "limit": 10,
  "offset": 0,
  "total": 50,
  "next": "https://api.spotify.com/v1/me/top/tracks?time_range=short_term&limit=10&offset=10",
  "previous": null,
  "items": [
    {
      "id": "4iV5W9uYEdYUVa79Axb7Rh",
      "name": "I Will Survive",
      "duration_ms": 198466,
      "type": "track",
      "uri": "spotify:track:4iV5W9uYEdYUVa79Axb7Rh"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get Recently Played Tracks</summary>

<div>

Returns a cursor-paged list of the current user's recently played tracks, optionally bounded by a Unix timestamp cursor.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries.limit` | <code>int</code> | No | Maximum number of items to return (1–50); default: `20` |
| `queries.after` | <code>int</code> | No | Unix timestamp in milliseconds; return items played after this cursor (mutually exclusive with `before`) |
| `queries.before` | <code>int</code> | No | Unix timestamp in milliseconds; return items played before this cursor (mutually exclusive with `after`) |

**Returns:** `CursorPagingPlayHistoryObject|error`

**Sample code:**

```ballerina
spotify:CursorPagingPlayHistoryObject history = check client->listRecentlyPlayed(queries = {'limit: 10});
```

**Sample response:**

```json
{
  "href": "https://api.spotify.com/v1/me/player/recently-played?limit=10",
  "limit": 10,
  "next": "https://api.spotify.com/v1/me/player/recently-played?before=1484811043508&limit=10",
  "cursors": {
    "after": "1484811043508",
    "before": "1484811043506"
  },
  "total": 50,
  "items": [
    {
      "played_at": "2024-11-15T14:22:00Z",
      "track": {
        "id": "7tFiyTwD0nx5a1eklYtX2J",
        "name": "Bohemian Rhapsody",
        "duration_ms": 354947,
        "type": "track",
        "uri": "spotify:track:7tFiyTwD0nx5a1eklYtX2J"
      }
    }
  ]
}
```

</div>
</details>

#### Following

<details>
<summary>Get Followed Artists</summary>

<div>

Returns a cursor-paged list of artists that the current user follows.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries.type` | <code>"artist"</code> | Yes | The ID type; must be `"artist"` |
| `queries.limit` | <code>int</code> | No | Maximum number of items to return (1–50); default: `20` |
| `queries.after` | <code>string</code> | No | The last artist ID from the previous page, used as a cursor for pagination |

**Returns:** `FollowedArtistsResponse|error`

**Sample code:**

```ballerina
spotify:FollowedArtistsResponse followed = check client->listFollowedArtists(queries = {'type: "artist"});
```

**Sample response:**

```json
{
  "artists": {
    "href": "https://api.spotify.com/v1/me/following?type=artist&limit=20",
    "limit": 20,
    "total": 3,
    "next": null,
    "cursors": {"after": "1dfeR4HaWDbWqFHLkxsg1d"},
    "items": [
      {
        "id": "1dfeR4HaWDbWqFHLkxsg1d",
        "name": "Pitbull",
        "type": "artist",
        "uri": "spotify:artist:1dfeR4HaWDbWqFHLkxsg1d",
        "external_urls": {"spotify": "https://open.spotify.com/artist/1dfeR4HaWDbWqFHLkxsg1d"}
      }
    ]
  }
}
```

</div>
</details>

#### Playback

<details>
<summary>Get Playback State</summary>

<div>

Returns information about the user's current playback state including the active device, playing item, progress, shuffle state, and repeat mode. Returns `()` (nil) when nothing is currently playing.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries.market` | <code>string</code> | No | ISO 3166-1 alpha-2 country code to filter the content |
| `queries.additionalTypes` | <code>string</code> | No | Comma-separated additional item types beyond `track` to include (e.g. `episode`) |

**Returns:** `CurrentlyPlayingContextObject|error?`

**Sample code:**

```ballerina
spotify:CurrentlyPlayingContextObject? state = check client->getPlaybackState();
```

**Sample response:**

```json
{
  "is_playing": true,
  "currently_playing_type": "track",
  "progress_ms": 73067,
  "timestamp": 1484811043508,
  "shuffle_state": false,
  "repeat_state": "off",
  "device": {
    "id": "74ASZWbe4lXaubB36ztrGX",
    "name": "My MacBook Pro",
    "type": "computer",
    "is_active": true,
    "is_private_session": false,
    "is_restricted": false,
    "volume_percent": 50,
    "supports_volume": true
  },
  "item": {
    "id": "7tFiyTwD0nx5a1eklYtX2J",
    "name": "Bohemian Rhapsody",
    "duration_ms": 354947,
    "type": "track",
    "uri": "spotify:track:7tFiyTwD0nx5a1eklYtX2J"
  }
}
```

</div>
</details>

<details>
<summary>Transfer Playback</summary>

<div>

Transfers playback to a different device, optionally starting or resuming playback on that device.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>TransferPlaybackRequest</code> | Yes | Array of one `device_ids` entry to transfer to; set `play` to `true` to force playback to start on the new device |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->transferPlayback({device_ids: ["74ASZWbe4lXaubB36ztrGX"]});
```

</div>
</details>

<details>
<summary>Get Available Devices</summary>

<div>

Returns a list of devices on which the current authenticated user can play Spotify.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional request headers |

**Returns:** `DevicesResponse|error`

**Sample code:**

```ballerina
spotify:DevicesResponse devicesResponse = check client->listDevices();
```

**Sample response:**

```json
{
  "devices": [
    {
      "id": "74ASZWbe4lXaubB36ztrGX",
      "name": "My MacBook Pro",
      "type": "computer",
      "is_active": true,
      "is_private_session": false,
      "is_restricted": false,
      "volume_percent": 50,
      "supports_volume": true
    },
    {
      "id": "ExampleSpeakerId",
      "name": "Kitchen Speaker",
      "type": "speaker",
      "is_active": false,
      "is_private_session": false,
      "is_restricted": false,
      "volume_percent": 80,
      "supports_volume": true
    }
  ]
}
```

</div>
</details>

<details>
<summary>Get Currently Playing Track</summary>

<div>

Returns information about the track or episode currently playing on the user's active device. Returns `()` (nil) when nothing is playing.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries.market` | <code>string</code> | No | ISO 3166-1 alpha-2 country code to filter the content |
| `queries.additionalTypes` | <code>string</code> | No | Comma-separated additional item types beyond `track` to include (e.g. `episode`) |

**Returns:** `CurrentlyPlayingContextObject|error?`

**Sample code:**

```ballerina
spotify:CurrentlyPlayingContextObject? nowPlaying = check client->getCurrentlyPlaying();
```

**Sample response:**

```json
{
  "is_playing": true,
  "currently_playing_type": "track",
  "progress_ms": 120500,
  "timestamp": 1484811043508,
  "item": {
    "id": "7tFiyTwD0nx5a1eklYtX2J",
    "name": "Bohemian Rhapsody",
    "duration_ms": 354947,
    "type": "track",
    "uri": "spotify:track:7tFiyTwD0nx5a1eklYtX2J"
  }
}
```

</div>
</details>

<details>
<summary>Start/Resume Playback</summary>

<div>

Starts or resumes playback on the user's active device, optionally specifying a context URI (album, artist, playlist), a list of track URIs, an offset within the context, or a starting position in milliseconds.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>StartPlaybackRequest</code> | Yes | Optional `context_uri` (album/artist/playlist), `uris` (track URI array), `offset` (position or URI within context), and `position_ms` |
| `queries.deviceId` | <code>string</code> | No | The ID of the target device; defaults to the user's currently active device |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->startPlayback({context_uri: "spotify:album:4aawyAB9vmqN3uQ7FjRGTy"});
```

</div>
</details>

<details>
<summary>Pause Playback</summary>

<div>

Pauses playback on the user's currently active device or a specified device.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries.deviceId` | <code>string</code> | No | The ID of the target device; defaults to the user's currently active device |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->pausePlayback();
```

</div>
</details>

<details>
<summary>Skip To Next</summary>

<div>

Skips to the next track or episode in the user's queue.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries.deviceId` | <code>string</code> | No | The ID of the target device; defaults to the user's currently active device |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->skipToNext();
```

</div>
</details>

<details>
<summary>Skip To Previous</summary>

<div>

Skips to the previous track or episode in the user's queue.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries.deviceId` | <code>string</code> | No | The ID of the target device; defaults to the user's currently active device |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->skipToPrevious();
```

</div>
</details>

<details>
<summary>Seek To Position</summary>

<div>

Seeks to a given position in the currently playing track. If the position exceeds the track length, the player moves to the next track.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries.positionMs` | <code>int</code> | Yes | Position in milliseconds to seek to; must be a positive number |
| `queries.deviceId` | <code>string</code> | No | The ID of the target device; defaults to the user's currently active device |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->seekToPosition(queries = {positionMs: 60000});
```

</div>
</details>

<details>
<summary>Set Repeat Mode</summary>

<div>

Sets the repeat mode for the user's current playback: `track` repeats the current track, `context` repeats the current album or playlist, and `off` turns repeat off.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries.state` | <code>string</code> | Yes | Repeat mode: `"track"`, `"context"`, or `"off"` |
| `queries.deviceId` | <code>string</code> | No | The ID of the target device; defaults to the user's currently active device |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->setRepeatMode(queries = {state: "context"});
```

</div>
</details>

<details>
<summary>Set Playback Volume</summary>

<div>

Sets the volume for the user's current playback device to a percentage between 0 and 100.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries.volumePercent` | <code>int</code> | Yes | Volume level as a percentage (0–100) |
| `queries.deviceId` | <code>string</code> | No | The ID of the target device; defaults to the user's currently active device |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->setPlaybackVolume(queries = {volumePercent: 75});
```

</div>
</details>

<details>
<summary>Toggle Playback Shuffle</summary>

<div>

Turns shuffle on or off for the user's current playback.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries.state` | <code>boolean</code> | Yes | `true` to enable shuffle; `false` to disable |
| `queries.deviceId` | <code>string</code> | No | The ID of the target device; defaults to the user's currently active device |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->setShuffle(queries = {state: true});
```

</div>
</details>

<details>
<summary>Get the User's Queue</summary>

<div>

Returns the currently playing item and the queued tracks and episodes for the user's active player.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Additional request headers |

**Returns:** `QueueObject|error`

**Sample code:**

```ballerina
spotify:QueueObject queue = check client->getQueue();
```

**Sample response:**

```json
{
  "currently_playing": {
    "id": "7tFiyTwD0nx5a1eklYtX2J",
    "name": "Bohemian Rhapsody",
    "duration_ms": 354947,
    "type": "track",
    "uri": "spotify:track:7tFiyTwD0nx5a1eklYtX2J"
  },
  "queue": [
    {
      "id": "4iV5W9uYEdYUVa79Axb7Rh",
      "name": "I Will Survive",
      "duration_ms": 198466,
      "type": "track",
      "uri": "spotify:track:4iV5W9uYEdYUVa79Axb7Rh"
    }
  ]
}
```

</div>
</details>

<details>
<summary>Add Item to Playback Queue</summary>

<div>

Adds a track or episode to the end of the user's current playback queue.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries.uri` | <code>string</code> | Yes | The Spotify URI of the track or episode to add to the queue |
| `queries.device_id` | <code>string</code> | No | The ID of the target device; defaults to the user's currently active device |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->addToQueue(queries = {uri: "spotify:track:4iV5W9uYEdYUVa79Axb7Rh"});
```

</div>
</details>
