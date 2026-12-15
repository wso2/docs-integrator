---
connector: true
connector_name: "soundcloud"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Soundcloud connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Provides access to SoundCloud users, tracks, playlists, comments, likes, reposts, and followings, so applications can browse, upload, and manage audio content on behalf of authenticated users. |

---

## Client

Provides access to SoundCloud users, tracks, playlists, comments, likes, reposts, and followings, so applications can browse, upload, and manage audio content on behalf of authenticated users.

### Configuration

#### ConnectionConfig

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>OAuth2ClientCredentialsGrantConfig&#124;http:BearerTokenConfig&#124;OAuth2RefreshTokenGrantConfig&#124;ApiKeysConfig</code> | Required | Authentication configuration |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | Maximum time (in seconds) to wait for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting `forwarded`/`x-forwarded` header |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Configurations associated with redirection |
| `poolConfig` | <code>http:PoolConfiguration</code> | Optional | Configurations associated with request pooling |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching related configurations |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Specifies the way of handling compression (`accept-encoding`) header |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | Optional | Configurations associated with the behaviour of the circuit breaker |
| `retryConfig` | <code>http:RetryConfig</code> | Optional | Configurations associated with retrying |
| `cookieConfig` | <code>http:CookieConfig</code> | Optional | Configurations associated with cookies |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | <code>&#123;&#125;</code> | Configurations associated with inbound response size limits |
| `secureSocket` | <code>http:ClientSecureSocket</code> | Optional | SSL/TLS-related options |
| `proxy` | <code>http:ProxyConfig</code> | Optional | Proxy server related options |
| `socketConfig` | <code>http:ClientSocketConfig</code> | <code>&#123;&#125;</code> | Provides settings related to client socket configuration |
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding; `nil` values treated as optional and absent fields handled as `nilable` types |

#### ApiKeysConfig

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `authorization` | <code>string</code> | Required | The string "OAuth" followed by the user's access token: `OAuth ACCESS_TOKEN`. Obtained in oAuth2.1 flow |

### Initializing the client

```ballerina
import ballerinax/soundcloud;

soundcloud:ConnectionConfig config = {
    auth: {
        authorization: "OAuth <ACCESS_TOKEN>"
    }
};
soundcloud:Client soundcloudClient = check new (config);
```

### Operations

#### Authenticated User

<details>
<summary>getMe</summary>

<div>

Returns the authenticated user's information.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request |

**Returns:** `Me|error`

**Sample code:**

```ballerina
soundcloud:Me me = check soundcloudClient->getMe();
```

**Sample response:**

```json
{
  "urn": "soundcloud:users:12345",
  "username": "artist_name",
  "full_name": "Artist Name",
  "permalink": "artist-name",
  "permalink_url": "https://soundcloud.com/artist-name",
  "avatar_url": "https://i1.sndcdn.com/avatars-000000000-000000-large.jpg",
  "description": "Electronic music producer",
  "country": "US",
  "city": "New York",
  "followers_count": 1024,
  "followings_count": 256,
  "track_count": 42,
  "playlist_count": 5,
  "public_favorites_count": 300,
  "reposts_count": 18,
  "plan": "Free",
  "uri": "https://api.soundcloud.com/users/12345",
  "kind": "user",
  "primary_email_confirmed": true,
  "quota": {
    "unlimited_upload_quota": false,
    "upload_seconds_used": 7200,
    "upload_seconds_left": 10800
  }
}
```

</div>
</details>

<details>
<summary>listMyFeed</summary>

<div>

Returns the authenticated user's feed.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `access` | <code>("playable"&#124;"preview"&#124;"blocked")[]</code> | No | Filters content by access level. Include all options to see all tracks |
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |

**Returns:** `Activities|error`

**Sample code:**

```ballerina
soundcloud:Activities feed = check soundcloudClient->listMyFeed(access = ["playable"], 'limit = 25);
```

**Sample response:**

```json
{
  "collection": [
    {
      "type": "track",
      "created_at": "2024-01-15T10:30:00Z",
      "origin": {
        "urn": "soundcloud:tracks:98765",
        "title": "Night Drive",
        "duration": 240000,
        "genre": "Electronic",
        "user": {
          "username": "producer_x",
          "urn": "soundcloud:users:11111"
        }
      }
    }
  ],
  "next_href": "https://api.soundcloud.com/me/feed?cursor=abc123",
  "future_href": "https://api.soundcloud.com/me/feed?cursor=xyz789"
}
```

</div>
</details>

<details>
<summary>listMyFeedTracks</summary>

<div>

Returns the authenticated user's recent track-related feed.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `access` | <code>("playable"&#124;"preview"&#124;"blocked")[]</code> | No | Filters content by access level |
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |

**Returns:** `Activities|error`

**Sample code:**

```ballerina
soundcloud:Activities trackFeed = check soundcloudClient->listMyFeedTracks(access = ["playable", "preview"], 'limit = 20);
```

**Sample response:**

```json
{
  "collection": [
    {
      "type": "track",
      "created_at": "2024-01-14T18:00:00Z",
      "origin": {
        "urn": "soundcloud:tracks:11111",
        "title": "Sunrise Beats",
        "duration": 180000,
        "genre": "House",
        "user": {
          "username": "dj_sunrise"
        }
      }
    }
  ],
  "next_href": null,
  "future_href": "https://api.soundcloud.com/me/feed/tracks?cursor=future123"
}
```

</div>
</details>

<details>
<summary>listMyRecentlyPlayedTracks</summary>

<div>

Returns the authenticated user's last 25 recently played tracks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `access` | <code>("playable"&#124;"preview"&#124;"blocked")[]</code> | No | Filters content by access level |

**Returns:** `TracksResult|error`

**Sample code:**

```ballerina
soundcloud:TracksResult recentTracks = check soundcloudClient->listMyRecentlyPlayedTracks(access = ["playable"]);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:tracks:98765",
      "title": "Night Drive",
      "duration": 240000,
      "genre": "Electronic",
      "sharing": "public",
      "access": "playable",
      "playback_count": 15000,
      "favoritings_count": 342,
      "user": {
        "username": "producer_x",
        "urn": "soundcloud:users:12345"
      }
    }
  ],
  "next_href": null
}
```

</div>
</details>

<details>
<summary>listMyLikedTracks</summary>

<div>

Returns a list of favorited or liked tracks of the authenticated user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `access` | <code>("playable"&#124;"preview"&#124;"blocked")[]</code> | No | Filters content by access level |
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |
| `linkedPartitioning` | <code>boolean</code> | No | Returns paginated collection of items (recommended) |

**Returns:** `TracksResult|error`

**Sample code:**

```ballerina
soundcloud:TracksResult likedTracks = check soundcloudClient->listMyLikedTracks(access = ["playable"], 'limit = 50, linkedPartitioning = true);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:tracks:98765",
      "title": "Night Drive",
      "duration": 240000,
      "genre": "Electronic",
      "sharing": "public",
      "access": "playable",
      "playback_count": 15000,
      "favoritings_count": 342,
      "user": {
        "username": "producer_x"
      }
    }
  ],
  "next_href": "https://api.soundcloud.com/me/likes/tracks?limit=50&cursor=abc"
}
```

</div>
</details>

<details>
<summary>listMyLikedPlaylists</summary>

<div>

Returns a list of favorited or liked playlists of the authenticated user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |
| `linkedPartitioning` | <code>boolean</code> | No | Returns paginated collection of items (recommended) |

**Returns:** `PlaylistsResult|error`

**Sample code:**

```ballerina
soundcloud:PlaylistsResult likedPlaylists = check soundcloudClient->listMyLikedPlaylists('limit = 20, linkedPartitioning = true);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:playlists:1212781357",
      "title": "Late Night Sessions",
      "sharing": "public",
      "track_count": 12,
      "duration": 2880000,
      "user": {
        "username": "artist_name"
      }
    }
  ],
  "next_href": null
}
```

</div>
</details>

<details>
<summary>listMyLikedSystemPlaylists</summary>

<div>

Returns a list of liked system playlists (stations) of the authenticated user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |
| `linkedPartitioning` | <code>boolean</code> | No | Returns paginated collection of items (recommended) |

**Returns:** `SystemPlaylistsResult|error`

**Sample code:**

```ballerina
soundcloud:SystemPlaylistsResult likedStations = check soundcloudClient->listMyLikedSystemPlaylists('limit = 10, linkedPartitioning = true);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:system-playlists:track-stations:98765",
      "title": "Night Drive Station",
      "playlist_type": "track-station",
      "track_count": 25,
      "kind": "system-playlist"
    }
  ],
  "next_href": null
}
```

</div>
</details>

<details>
<summary>listMyPlaylists</summary>

<div>

Returns user's playlists (sets).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |
| `showTracks` | <code>boolean</code> | No | Request a playlist with or without tracks. Default is `true` |
| `linkedPartitioning` | <code>boolean</code> | No | Returns paginated collection of items (recommended) |

**Returns:** `PlaylistsResult|error`

**Sample code:**

```ballerina
soundcloud:PlaylistsResult myPlaylists = check soundcloudClient->listMyPlaylists('limit = 20, showTracks = false, linkedPartitioning = true);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:playlists:1212781357",
      "title": "Late Night Sessions",
      "sharing": "public",
      "track_count": 12,
      "duration": 2880000,
      "playlist_type": "playlist",
      "created_at": "2024-01-10T08:00:00Z",
      "user": {
        "username": "artist_name"
      }
    }
  ],
  "next_href": null
}
```

</div>
</details>

<details>
<summary>listMyTracks</summary>

<div>

Returns a list of the authenticated user's tracks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |
| `sort` | <code>"asc"&#124;"desc"</code> | No | Sort order by upload date. Default is `"desc"` (newest first) |
| `linkedPartitioning` | <code>boolean</code> | No | Returns paginated collection of items (recommended) |

**Returns:** `TracksResult|error`

**Sample code:**

```ballerina
soundcloud:TracksResult myTracks = check soundcloudClient->listMyTracks('limit = 50, sort = "desc", linkedPartitioning = true);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:tracks:98765",
      "title": "Night Drive",
      "duration": 240000,
      "genre": "Electronic",
      "sharing": "public",
      "created_at": "2024-01-10T08:00:00Z",
      "playback_count": 15000
    }
  ],
  "next_href": null
}
```

</div>
</details>

<details>
<summary>listMyTrackReposts</summary>

<div>

Returns a list of track reposts of the authenticated user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `access` | <code>("playable"&#124;"preview"&#124;"blocked")[]</code> | No | Filters content by access level |
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |
| `linkedPartitioning` | <code>boolean</code> | No | Returns paginated collection of items (recommended) |

**Returns:** `TracksResult|error`

**Sample code:**

```ballerina
soundcloud:TracksResult repostedTracks = check soundcloudClient->listMyTrackReposts(access = ["playable"], 'limit = 50, linkedPartitioning = true);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:tracks:55555",
      "title": "Cosmic Journey",
      "duration": 300000,
      "genre": "Ambient",
      "sharing": "public",
      "reposts_count": 120,
      "user": {
        "username": "ambient_artist"
      }
    }
  ],
  "next_href": null
}
```

</div>
</details>

<details>
<summary>listMyPlaylistReposts</summary>

<div>

Returns a list of playlist reposts of the authenticated user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |
| `linkedPartitioning` | <code>boolean</code> | No | Returns paginated collection of items (recommended) |

**Returns:** `PlaylistsResult|error`

**Sample code:**

```ballerina
soundcloud:PlaylistsResult repostedPlaylists = check soundcloudClient->listMyPlaylistReposts('limit = 20, linkedPartitioning = true);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:playlists:9988776",
      "title": "Deep House Essentials",
      "sharing": "public",
      "track_count": 20,
      "duration": 4800000,
      "user": {
        "username": "curator_x"
      }
    }
  ],
  "next_href": null
}
```

</div>
</details>

#### Social Connections

<details>
<summary>listMyFollowings</summary>

<div>

Returns a list of users who are followed by the authenticated user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |

**Returns:** `Users|error`

**Sample code:**

```ballerina
soundcloud:Users followings = check soundcloudClient->listMyFollowings('limit = 50);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:users:11111",
      "username": "producer_x",
      "permalink": "producer-x",
      "avatar_url": "https://i1.sndcdn.com/avatars-000000000-000000-large.jpg",
      "followers_count": 5000
    }
  ],
  "next_href": null
}
```

</div>
</details>

<details>
<summary>listMyFollowingsTracks</summary>

<div>

Returns a list of recent tracks from users followed by the authenticated user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `access` | <code>("playable"&#124;"preview"&#124;"blocked")[]</code> | No | Filters content by access level |
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |

**Returns:** `TracksList|error`

**Sample code:**

```ballerina
soundcloud:TracksList followingsTracks = check soundcloudClient->listMyFollowingsTracks(access = ["playable"], 'limit = 20);
```

**Sample response:**

```json
[
  {
    "urn": "soundcloud:tracks:98765",
    "title": "Night Drive",
    "duration": 240000,
    "genre": "Electronic",
    "user": {
      "username": "producer_x"
    }
  }
]
```

</div>
</details>

<details>
<summary>listMyFollowers</summary>

<div>

Returns a list of users who are following the authenticated user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |

**Returns:** `Users|error`

**Sample code:**

```ballerina
soundcloud:Users followers = check soundcloudClient->listMyFollowers('limit = 50);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:users:99999",
      "username": "listener_one",
      "permalink": "listener-one",
      "avatar_url": "https://i1.sndcdn.com/avatars-000000000-000001-large.jpg",
      "followers_count": 42
    }
  ],
  "next_href": null
}
```

</div>
</details>

<details>
<summary>followUser</summary>

<div>

Follows a user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userUrn` | <code>string</code> | Yes | SoundCloud User id |

**Returns:** `json|User|error`

**Sample code:**

```ballerina
json|soundcloud:User result = check soundcloudClient->followUser("soundcloud:users:11111");
```

**Sample response:**

```json
{
  "urn": "soundcloud:users:11111",
  "username": "producer_x",
  "permalink": "producer-x",
  "avatar_url": "https://i1.sndcdn.com/avatars-000000000-000000-large.jpg",
  "followers_count": 5001
}
```

</div>
</details>

<details>
<summary>unfollowUser</summary>

<div>

Deletes a user who is followed by the authenticated user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userUrn` | <code>string</code> | Yes | SoundCloud User id |

**Returns:** `json|error`

**Sample code:**

```ballerina
json result = check soundcloudClient->unfollowUser("soundcloud:users:11111");
```

**Sample response:**

```json
{}
```

</div>
</details>

#### Tracks

<details>
<summary>searchTracks</summary>

<div>

Performs a track search based on a query.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `q` | <code>string</code> | No | Search query string |
| `genres` | <code>string</code> | No | Comma-separated list of genres to filter results |
| `tags` | <code>string</code> | No | Comma-separated list of tags to filter results |
| `access` | <code>("playable"&#124;"preview"&#124;"blocked")[]</code> | No | Filters content by access level |
| `urns` | <code>string</code> | No | Comma-separated list of track URNs to filter on |
| `bpm` | <code>bpm</code> | No | Filter tracks within a BPM range (`from`, `to`) |
| `duration` | <code>duration</code> | No | Filter tracks within a duration range in milliseconds (`from`, `to`) |
| `createdAt` | <code>created_at</code> | No | Filter tracks created within a date range (`from`, `to` in `yyyy-mm-dd hh:mm:ss`) |
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |
| `linkedPartitioning` | <code>boolean</code> | No | Returns paginated collection of items (recommended) |

**Returns:** `TracksResult|error`

**Sample code:**

```ballerina
soundcloud:TracksResult result = check soundcloudClient->searchTracks(q = "night drive", genres = "electronic", 'limit = 20, linkedPartitioning = true);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:tracks:98765",
      "title": "Night Drive",
      "description": "A late night drive through the city",
      "duration": 240000,
      "genre": "Electronic",
      "sharing": "public",
      "access": "playable",
      "playback_count": 15000,
      "favoritings_count": 342,
      "reposts_count": 58,
      "created_at": "2024-01-10T08:00:00Z",
      "artwork_url": "https://i1.sndcdn.com/artworks-000000000-000000-large.jpg",
      "permalink_url": "https://soundcloud.com/producer-x/night-drive",
      "user": {
        "username": "producer_x",
        "urn": "soundcloud:users:12345"
      },
      "kind": "track"
    }
  ],
  "next_href": "https://api.soundcloud.com/tracks?limit=20&offset=20"
}
```

</div>
</details>

<details>
<summary>uploadTrack</summary>

<div>

Uploads a new track.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UploadTrackFormRequest</code> | Yes | Track metadata and the audio file to upload |
| `payload.trackAssetData` | <code>record &#123;byte[] fileContent; string fileName;&#125;</code> | No | The audio file bytes and filename |
| `payload.trackTitle` | <code>string</code> | No | Track title |
| `payload.trackSharing` | <code>"public"&#124;"private"</code> | No | Sharing visibility (default `"public"`) |
| `payload.trackGenre` | <code>string</code> | No | Track genre |
| `payload.trackDescription` | <code>string</code> | No | Track description |
| `payload.trackTagList` | <code>string</code> | No | Space-separated tags; multiword tags in double quotes |
| `payload.trackLicense` | <code>string</code> | No | License type (e.g. `"cc-by"`, `"all-rights-reserved"`) |
| `payload.trackDownloadable` | <code>boolean</code> | No | Whether the track can be downloaded (default `true`) |
| `payload.trackStreamable` | <code>boolean</code> | No | Whether the track can be streamed (default `true`) |
| `payload.trackCommentable` | <code>boolean</code> | No | Whether comments are enabled (default `true`) |
| `payload.trackReleaseDate` | <code>string</code> | No | Release date formatted as `yyyy-mm-dd` |
| `payload.trackArtworkData` | <code>record &#123;byte[] fileContent; string fileName;&#125;</code> | No | Artwork image bytes and filename |
| `payload.trackArtist` | <code>string</code> | No | Optional artist name when different from account username |
| `payload.trackIsrc` | <code>string</code> | No | ISRC code |
| `payload.trackLabelName` | <code>string</code> | No | Label name |
| `payload.trackPurchaseUrl` | <code>string</code> | No | External purchase URL |
| `payload.trackEmbeddableBy` | <code>"all"&#124;"me"&#124;"none"</code> | No | Who can embed this track |
| `payload.trackRevealComments` | <code>boolean</code> | No | When false (quiet mode), comments are hidden |
| `payload.trackRevealStats` | <code>boolean</code> | No | When false (quiet mode), play and favorite counts are hidden |
| `payload.trackPermalink` | <code>string</code> | No | Custom permalink for the track |

**Returns:** `Track|error`

**Sample code:**

```ballerina
soundcloud:Track uploaded = check soundcloudClient->uploadTrack({
    trackTitle: "Night Drive",
    trackGenre: "Electronic",
    trackSharing: "public",
    trackDescription: "A late night drive through the city",
    trackAssetData: {fileContent: check io:fileReadBytes("night_drive.mp3"), fileName: "night_drive.mp3"}
});
```

**Sample response:**

```json
{
  "urn": "soundcloud:tracks:98765",
  "title": "Night Drive",
  "description": "A late night drive through the city",
  "duration": 240000,
  "genre": "Electronic",
  "sharing": "public",
  "access": "playable",
  "created_at": "2024-01-10T08:00:00Z",
  "permalink": "night-drive",
  "permalink_url": "https://soundcloud.com/artist-name/night-drive",
  "user": {
    "username": "artist_name",
    "urn": "soundcloud:users:12345"
  },
  "kind": "track"
}
```

</div>
</details>

<details>
<summary>getTrack</summary>

<div>

Returns a track.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `trackUrn` | <code>string</code> | Yes | SoundCloud Track URN |
| `secretToken` | <code>string</code> | No | A secret token to fetch private tracks |

**Returns:** `Track|error`

**Sample code:**

```ballerina
soundcloud:Track track = check soundcloudClient->getTrack("soundcloud:tracks:98765");
```

**Sample response:**

```json
{
  "urn": "soundcloud:tracks:98765",
  "title": "Night Drive",
  "description": "A late night drive through the city",
  "duration": 240000,
  "genre": "Electronic",
  "sharing": "public",
  "access": "playable",
  "playback_count": 15000,
  "favoritings_count": 342,
  "reposts_count": 58,
  "comment_count": 27,
  "created_at": "2024-01-10T08:00:00Z",
  "artwork_url": "https://i1.sndcdn.com/artworks-000000000-000000-large.jpg",
  "waveform_url": "https://wave.sndcdn.com/abc123_m.png",
  "permalink_url": "https://soundcloud.com/producer-x/night-drive",
  "user": {
    "username": "producer_x",
    "urn": "soundcloud:users:12345"
  },
  "kind": "track"
}
```

</div>
</details>

<details>
<summary>updateTrack</summary>

<div>

Updates a track's information.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `trackUrn` | <code>string</code> | Yes | SoundCloud Track URN |
| `payload` | <code>TrackMetadataRequest</code> | Yes | Track metadata payload |
| `payload.track.title` | <code>string</code> | No | Track title |
| `payload.track.description` | <code>string</code> | No | Track description |
| `payload.track.genre` | <code>string</code> | No | Track genre |
| `payload.track.sharing` | <code>"public"&#124;"private"</code> | No | Sharing visibility (default `"public"`) |
| `payload.track.tagList` | <code>string</code> | No | Space-separated tags |
| `payload.track.license` | <code>string</code> | No | License type |
| `payload.track.downloadable` | <code>boolean</code> | No | Whether track is downloadable (default `true`) |
| `payload.track.streamable` | <code>boolean</code> | No | Whether track is streamable (default `true`) |
| `payload.track.commentable` | <code>boolean</code> | No | Whether comments are enabled (default `true`) |
| `payload.track.releaseDate` | <code>string</code> | No | Release date formatted as `yyyy-mm-dd` |
| `payload.track.purchaseUrl` | <code>string</code> | No | External purchase URL |
| `payload.track.embeddableBy` | <code>"all"&#124;"me"&#124;"none"</code> | No | Who can embed this track |
| `payload.track.revealStats` | <code>boolean</code> | No | When false (quiet mode), play and favorite counts are hidden |
| `payload.track.revealComments` | <code>boolean</code> | No | When false (quiet mode), comments are hidden |
| `payload.track.metadataArtist` | <code>string</code> | No | Optional artist name when different from account username |
| `payload.track.permalink` | <code>string</code> | No | Custom permalink |
| `payload.track.labelName` | <code>string</code> | No | Label name |
| `payload.track.isrc` | <code>string</code> | No | ISRC code |

**Returns:** `Track|error`

**Sample code:**

```ballerina
soundcloud:Track updated = check soundcloudClient->updateTrack("soundcloud:tracks:98765", {
    track: {
        title: "Night Drive (Remaster)",
        description: "Remastered version",
        genre: "Electronic"
    }
});
```

**Sample response:**

```json
{
  "urn": "soundcloud:tracks:98765",
  "title": "Night Drive (Remaster)",
  "description": "Remastered version",
  "duration": 240000,
  "genre": "Electronic",
  "sharing": "public",
  "user": {
    "username": "producer_x"
  },
  "kind": "track"
}
```

</div>
</details>

<details>
<summary>deleteTrack</summary>

<div>

Deletes a track.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `trackUrn` | <code>string</code> | Yes | SoundCloud Track URN |

**Returns:** `error?`

**Sample code:**

```ballerina
check soundcloudClient->deleteTrack("soundcloud:tracks:98765");
```

</div>
</details>

<details>
<summary>updateTrackStorefront</summary>

<div>

Creates or updates the storefront (Artist Storefront) of a track. The request replaces the whole storefront; omitted optional fields are cleared.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `trackUrn` | <code>string</code> | Yes | SoundCloud Track URN |
| `payload` | <code>StorefrontUpdateRequest</code> | Yes | Storefront payload |
| `payload.title` | <code>string</code> | Yes | Card title shown on the storefront module (max 100 chars) |
| `payload.link` | <code>string</code> | Yes | External http(s) URL the storefront button opens (max 255 chars) |
| `payload.type` | <code>"digital"&#124;"vinyl"&#124;"cd"&#124;"cassette"&#124;"apparel"&#124;"sample_pack"&#124;"subscription"&#124;"live_event"&#124;"live_stream"&#124;"other"</code> | Yes | The type of item offered |
| `payload.price` | <code>string</code> | No | Display-only price text (max 20 chars). Omit to clear |
| `payload.description` | <code>string</code> | No | Description shown on the storefront module (max 500 chars). Omit to clear |
| `payload.linkTitle` | <code>string</code> | No | Label of the storefront button. Omit to clear |

**Returns:** `Storefront|error`

**Sample code:**

```ballerina
soundcloud:Storefront storefront = check soundcloudClient->updateTrackStorefront("soundcloud:tracks:98765", {
    title: "Night Drive - Buy Now",
    link: "https://bandcamp.com/track/night-drive",
    'type: "digital",
    price: "$1.99",
    description: "Get the full lossless download",
    linkTitle: "Buy on Bandcamp"
});
```

**Sample response:**

```json
{
  "track_urn": "soundcloud:tracks:98765",
  "title": "Night Drive - Buy Now",
  "type": "digital",
  "link": "https://bandcamp.com/track/night-drive",
  "link_title": "Buy on Bandcamp",
  "description": "Get the full lossless download",
  "price": "$1.99",
  "image_url": null
}
```

</div>
</details>

<details>
<summary>getTrackPreview</summary>

<div>

Starts playback of a preview of the track. Returns an HTTP redirect (302) to the preview stream URL.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `trackUrn` | <code>string</code> | Yes | SoundCloud Track URN |
| `secretToken` | <code>string</code> | No | A secret token to fetch private tracks |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response response = check soundcloudClient->getTrackPreview("soundcloud:tracks:98765");
string? location = response.getHeader("Location");
```

**Sample response:**

```json
{
  "statusCode": 302,
  "headers": {
    "Location": "https://cf-media.sndcdn.com/media/preview/abc123.mp3?Policy=..."
  }
}
```

</div>
</details>

<details>
<summary>getTrackStreams</summary>

<div>

Returns a track's streamable URLs. Authentication must be maintained for the returned URLs to remain valid.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `trackUrn` | <code>string</code> | Yes | SoundCloud Track URN |
| `secretToken` | <code>string</code> | No | A secret token to fetch private tracks |

**Returns:** `Streams|error`

**Sample code:**

```ballerina
soundcloud:Streams streams = check soundcloudClient->getTrackStreams("soundcloud:tracks:98765");
```

**Sample response:**

```json
{
  "hls_mp3_128_url": "https://cf-hls-media.sndcdn.com/media/abc123/index.m3u8?Policy=...",
  "hls_aac_160_url": "https://cf-hls-media.sndcdn.com/media/xyz789/index.m3u8?Policy=...",
  "preview_mp3_128_url": "https://cf-media.sndcdn.com/media/preview/abc123.mp3?Policy=..."
}
```

</div>
</details>

<details>
<summary>listTrackComments</summary>

<div>

Returns the comments posted on the track.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `trackUrn` | <code>string</code> | Yes | SoundCloud Track URN |
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |
| `linkedPartitioning` | <code>boolean</code> | No | Returns paginated collection of items (recommended) |

**Returns:** `Comments|error`

**Sample code:**

```ballerina
soundcloud:Comments comments = check soundcloudClient->listTrackComments("soundcloud:tracks:98765", 'limit = 10, linkedPartitioning = true);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:comments:11111",
      "body": "Amazing track!",
      "created_at": "2024-01-15T14:00:00Z",
      "timestamp": "00:01:30",
      "track_urn": "soundcloud:tracks:98765",
      "user": {
        "username": "listener_one",
        "urn": "soundcloud:users:99999"
      },
      "kind": "comment"
    }
  ],
  "next_href": null
}
```

</div>
</details>

<details>
<summary>createTrackComment</summary>

<div>

Creates a comment on a track.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `trackUrn` | <code>string</code> | Yes | SoundCloud Track URN |
| `payload` | <code>CreateTrackCommentRequest</code> | Yes | Body of a comment |
| `payload.comment.body` | <code>string</code> | Yes | Comment text content |
| `payload.comment.timestamp` | <code>string&#124;decimal</code> | No | Playback timestamp the comment is anchored to |

**Returns:** `Comment|error`

**Sample code:**

```ballerina
soundcloud:Comment posted = check soundcloudClient->createTrackComment("soundcloud:tracks:98765", {
    comment: {body: "Great track!", timestamp: "00:01:30"}
});
```

**Sample response:**

```json
{
  "urn": "soundcloud:comments:22222",
  "body": "Great track!",
  "created_at": "2024-01-16T09:00:00Z",
  "timestamp": "00:01:30",
  "track_urn": "soundcloud:tracks:98765",
  "user_urn": "soundcloud:users:12345",
  "user": {
    "username": "artist_name",
    "urn": "soundcloud:users:12345"
  },
  "kind": "comment"
}
```

</div>
</details>

<details>
<summary>listTrackFavoriters</summary>

<div>

Returns a list of users who have favorited or liked the track.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `trackUrn` | <code>string</code> | Yes | SoundCloud Track URN |
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |
| `linkedPartitioning` | <code>boolean</code> | No | Returns paginated collection of items (recommended) |

**Returns:** `Users|error`

**Sample code:**

```ballerina
soundcloud:Users favoriters = check soundcloudClient->listTrackFavoriters("soundcloud:tracks:98765", 'limit = 10, linkedPartitioning = true);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:users:99999",
      "username": "listener_one",
      "permalink": "listener-one",
      "avatar_url": "https://i1.sndcdn.com/avatars-000000000-000001-large.jpg",
      "followers_count": 42
    }
  ],
  "next_href": null
}
```

</div>
</details>

<details>
<summary>listTrackReposters</summary>

<div>

Returns a collection of track's reposters.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `trackUrn` | <code>string</code> | Yes | SoundCloud Track URN |
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |

**Returns:** `Users|error`

**Sample code:**

```ballerina
soundcloud:Users reposters = check soundcloudClient->listTrackReposters("soundcloud:tracks:98765", 'limit = 20);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:users:77777",
      "username": "reposter_one",
      "permalink": "reposter-one",
      "followers_count": 300
    }
  ],
  "next_href": null
}
```

</div>
</details>

<details>
<summary>listRelatedTracks</summary>

<div>

Returns all related tracks of a track on SoundCloud.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `trackUrn` | <code>string</code> | Yes | SoundCloud Track URN |
| `access` | <code>("playable"&#124;"preview"&#124;"blocked")[]</code> | No | Filters content by access level |
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |
| `linkedPartitioning` | <code>boolean</code> | No | Returns paginated collection of items (recommended) |

**Returns:** `TracksResult|error`

**Sample code:**

```ballerina
soundcloud:TracksResult related = check soundcloudClient->listRelatedTracks("soundcloud:tracks:98765", access = ["playable"], 'limit = 10, linkedPartitioning = true);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:tracks:11111",
      "title": "City Lights",
      "duration": 210000,
      "genre": "Electronic",
      "access": "playable",
      "user": {
        "username": "producer_y"
      }
    }
  ],
  "next_href": null
}
```

</div>
</details>

#### Playlists

<details>
<summary>searchPlaylists</summary>

<div>

Performs a playlist search based on a query.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `q` | <code>string</code> | No | Search query string |
| `access` | <code>("playable"&#124;"preview"&#124;"blocked")[]</code> | No | Filters content by access level |
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |
| `showTracks` | <code>boolean</code> | No | Request a playlist with or without tracks. Default is `true` |
| `linkedPartitioning` | <code>boolean</code> | No | Returns paginated collection of items (recommended) |

**Returns:** `PlaylistsResult|error`

**Sample code:**

```ballerina
soundcloud:PlaylistsResult result = check soundcloudClient->searchPlaylists(q = "chill vibes", access = ["playable"], 'limit = 20, linkedPartitioning = true);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:playlists:1212781357",
      "title": "Chill Vibes Mix",
      "description": "Best chill tracks for relaxing",
      "sharing": "public",
      "track_count": 15,
      "duration": 3600000,
      "genre": "Chill",
      "user": {
        "username": "curator_x"
      }
    }
  ],
  "next_href": null
}
```

</div>
</details>

<details>
<summary>createPlaylist</summary>

<div>

Creates a playlist.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateUpdatePlaylistRequest</code> | Yes | Create playlist request |
| `payload.playlist.title` | <code>string</code> | No | Playlist title |
| `payload.playlist.description` | <code>string</code> | No | Playlist description |
| `payload.playlist.sharing` | <code>"public"&#124;"private"</code> | No | Sharing visibility |
| `payload.playlist.setType` | <code>"album"&#124;"playlist"</code> | No | Playlist or album type |
| `payload.playlist.tracks` | <code>CreateUpdatePlaylistRequestPlaylistTracks[]</code> | No | List of track URNs to add to the playlist |
| `payload.playlist.genre` | <code>string</code> | No | Playlist genre |
| `payload.playlist.tagList` | <code>string</code> | No | Comma-separated list of tags |
| `payload.playlist.license` | <code>string</code> | No | License number |
| `payload.playlist.releaseDate` | <code>string</code> | No | Release date |
| `payload.playlist.purchaseUrl` | <code>string</code> | No | Purchase URL |
| `payload.playlist.purchaseTitle` | <code>string</code> | No | Purchase title |
| `payload.playlist.ean` | <code>string</code> | No | European Article Number |
| `payload.playlist.labelName` | <code>string</code> | No | Label name |
| `payload.playlist.permalink` | <code>string</code> | No | Playlist permalink |

**Returns:** `Playlist|error`

**Sample code:**

```ballerina
soundcloud:Playlist playlist = check soundcloudClient->createPlaylist({
    playlist: {
        title: "Synthwave Picks",
        description: "Top synthwave tracks",
        sharing: "private",
        tracks: [{urn: "soundcloud:tracks:98765"}, {urn: "soundcloud:tracks:11111"}]
    }
});
```

**Sample response:**

```json
{
  "urn": "soundcloud:playlists:1212781357",
  "title": "Synthwave Picks",
  "description": "Top synthwave tracks",
  "sharing": "private",
  "track_count": 2,
  "duration": 450000,
  "created_at": "2024-01-16T10:00:00Z",
  "permalink": "synthwave-picks",
  "permalink_url": "https://soundcloud.com/artist-name/sets/synthwave-picks",
  "user": {
    "username": "artist_name"
  },
  "kind": "playlist"
}
```

</div>
</details>

<details>
<summary>getPlaylist</summary>

<div>

Returns a playlist. Accepts user playlist URNs (e.g. `soundcloud:playlists:1212781357`) and system playlist URNs (e.g. `soundcloud:system-playlists:track-stations:2287580618`).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `playlistUrn` | <code>string</code> | Yes | User playlist URN or system playlist (station) URN |
| `access` | <code>("playable"&#124;"preview"&#124;"blocked")[]</code> | No | Filters tracks within the playlist by access level |
| `showTracks` | <code>boolean</code> | No | Whether to include tracks in the response. Default is `true` |
| `secretToken` | <code>string</code> | No | A secret token to fetch private playlists |

**Returns:** `Playlist|error`

**Sample code:**

```ballerina
soundcloud:Playlist playlist = check soundcloudClient->getPlaylist("soundcloud:playlists:1212781357", showTracks = true);
```

**Sample response:**

```json
{
  "urn": "soundcloud:playlists:1212781357",
  "title": "Late Night Sessions",
  "description": "Best tracks for late night drives",
  "sharing": "public",
  "track_count": 12,
  "duration": 2880000,
  "genre": "Electronic",
  "created_at": "2024-01-10T08:00:00Z",
  "permalink": "late-night-sessions",
  "permalink_url": "https://soundcloud.com/artist-name/sets/late-night-sessions",
  "tracks": [
    {
      "urn": "soundcloud:tracks:98765",
      "title": "Night Drive"
    }
  ],
  "user": {
    "username": "artist_name"
  },
  "kind": "playlist"
}
```

</div>
</details>

<details>
<summary>updatePlaylist</summary>

<div>

Updates a playlist.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `playlistUrn` | <code>string</code> | Yes | SoundCloud playlist id |
| `payload` | <code>CreateUpdatePlaylistRequest</code> | Yes | Playlist payload |
| `payload.playlist.title` | <code>string</code> | No | Playlist title |
| `payload.playlist.description` | <code>string</code> | No | Playlist description |
| `payload.playlist.sharing` | <code>"public"&#124;"private"</code> | No | Sharing visibility |
| `payload.playlist.setType` | <code>"album"&#124;"playlist"</code> | No | Playlist or album type |
| `payload.playlist.tracks` | <code>CreateUpdatePlaylistRequestPlaylistTracks[]</code> | No | Updated list of track URNs |
| `payload.playlist.genre` | <code>string</code> | No | Playlist genre |
| `payload.playlist.tagList` | <code>string</code> | No | Comma-separated list of tags |

**Returns:** `Playlist|error`

**Sample code:**

```ballerina
soundcloud:Playlist updated = check soundcloudClient->updatePlaylist("soundcloud:playlists:1212781357", {
    playlist: {
        title: "Late Night Sessions Vol. 2",
        sharing: "public"
    }
});
```

**Sample response:**

```json
{
  "urn": "soundcloud:playlists:1212781357",
  "title": "Late Night Sessions Vol. 2",
  "sharing": "public",
  "track_count": 12,
  "duration": 2880000,
  "user": {
    "username": "artist_name"
  },
  "kind": "playlist"
}
```

</div>
</details>

<details>
<summary>deletePlaylist</summary>

<div>

Deletes a playlist.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `playlistUrn` | <code>string</code> | Yes | SoundCloud playlist id |

**Returns:** `error?`

**Sample code:**

```ballerina
check soundcloudClient->deletePlaylist("soundcloud:playlists:1212781357");
```

</div>
</details>

<details>
<summary>listPlaylistTracks</summary>

<div>

Returns tracks under a playlist. Accepts user playlist URNs and system playlist (station) URNs.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `playlistUrn` | <code>string</code> | Yes | User playlist URN or system playlist (station) URN |
| `access` | <code>("playable"&#124;"preview"&#124;"blocked")[]</code> | No | Filters tracks by access level |
| `secretToken` | <code>string</code> | No | A secret token to fetch private playlists |
| `linkedPartitioning` | <code>boolean</code> | No | Returns paginated collection of items (recommended) |

**Returns:** `TracksResult|error`

**Sample code:**

```ballerina
soundcloud:TracksResult tracks = check soundcloudClient->listPlaylistTracks("soundcloud:playlists:1212781357", linkedPartitioning = true);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:tracks:98765",
      "title": "Night Drive",
      "duration": 240000,
      "genre": "Electronic",
      "access": "playable",
      "user": {
        "username": "producer_x"
      }
    }
  ],
  "next_href": null
}
```

</div>
</details>

<details>
<summary>listPlaylistReposters</summary>

<div>

Returns a collection of a playlist's reposters. Accepts user playlist URNs and system playlist (station) URNs.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `playlistUrn` | <code>string</code> | Yes | User playlist URN or system playlist (station) URN |
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |

**Returns:** `Users|error`

**Sample code:**

```ballerina
soundcloud:Users reposters = check soundcloudClient->listPlaylistReposters("soundcloud:playlists:1212781357", 'limit = 20);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:users:77777",
      "username": "reposter_one",
      "permalink": "reposter-one",
      "followers_count": 300
    }
  ],
  "next_href": null
}
```

</div>
</details>

<details>
<summary>getSystemPlaylist</summary>

<div>

Returns a system playlist. Accepts a full URN (e.g. `soundcloud:system-playlists:track-stations:2287580618`) or the identifier portion (e.g. `track-stations:2287580618`).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | System playlist URN or identifier |
| `access` | <code>("playable"&#124;"preview"&#124;"blocked")[]</code> | No | Filters tracks within the system playlist by access level |

**Returns:** `SystemPlaylist|error`

**Sample code:**

```ballerina
soundcloud:SystemPlaylist station = check soundcloudClient->getSystemPlaylist("soundcloud:system-playlists:track-stations:2287580618", access = ["playable"]);
```

**Sample response:**

```json
{
  "urn": "soundcloud:system-playlists:track-stations:2287580618",
  "title": "Night Drive Station",
  "playlist_type": "track-station",
  "track_count": 25,
  "description": "Tracks similar to Night Drive",
  "permalink": "track-stations:2287580618",
  "permalink_url": "https://soundcloud.com/discover/sets/track-stations:2287580618",
  "kind": "system-playlist",
  "tracks": [
    {
      "urn": "soundcloud:tracks:11111",
      "title": "City Lights"
    }
  ]
}
```

</div>
</details>

#### Users

<details>
<summary>searchUsers</summary>

<div>

Performs a user search based on a query.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `q` | <code>string</code> | No | Search query string |
| `urns` | <code>string</code> | No | Comma-separated list of user URNs to filter on |
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |
| `linkedPartitioning` | <code>boolean</code> | No | Returns paginated collection of items (recommended) |

**Returns:** `Users|error`

**Sample code:**

```ballerina
soundcloud:Users users = check soundcloudClient->searchUsers(q = "producer", 'limit = 20, linkedPartitioning = true);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:users:12345",
      "username": "producer_x",
      "full_name": "Producer X",
      "permalink": "producer-x",
      "avatar_url": "https://i1.sndcdn.com/avatars-000000000-000000-large.jpg",
      "followers_count": 5000,
      "track_count": 42
    }
  ],
  "next_href": null
}
```

</div>
</details>

<details>
<summary>getUser</summary>

<div>

Returns a user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userUrn` | <code>string</code> | Yes | SoundCloud User id |

**Returns:** `User|error`

**Sample code:**

```ballerina
soundcloud:User user = check soundcloudClient->getUser("soundcloud:users:12345");
```

**Sample response:**

```json
{
  "urn": "soundcloud:users:12345",
  "username": "producer_x",
  "full_name": "Producer X",
  "description": "Electronic music producer based in Berlin",
  "country": "DE",
  "city": "Berlin",
  "followers_count": 5000,
  "followings_count": 200,
  "track_count": 42,
  "playlist_count": 8,
  "reposts_count": 25,
  "permalink": "producer-x",
  "permalink_url": "https://soundcloud.com/producer-x",
  "avatar_url": "https://i1.sndcdn.com/avatars-000000000-000000-large.jpg",
  "uri": "https://api.soundcloud.com/users/12345",
  "kind": "user"
}
```

</div>
</details>

<details>
<summary>listRelatedUsers</summary>

<div>

Returns related artist recommendations for a user on SoundCloud.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userUrn` | <code>string</code> | Yes | SoundCloud User id |
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |
| `linkedPartitioning` | <code>boolean</code> | No | Returns paginated collection of items (recommended) |

**Returns:** `Users|error`

**Sample code:**

```ballerina
soundcloud:Users related = check soundcloudClient->listRelatedUsers("soundcloud:users:12345", 'limit = 10, linkedPartitioning = true);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:users:22222",
      "username": "producer_y",
      "followers_count": 3000,
      "track_count": 30
    }
  ],
  "next_href": null
}
```

</div>
</details>

<details>
<summary>listUserFollowers</summary>

<div>

Returns a list of a user's followers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userUrn` | <code>string</code> | Yes | SoundCloud User id |
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |

**Returns:** `Users|error`

**Sample code:**

```ballerina
soundcloud:Users userFollowers = check soundcloudClient->listUserFollowers("soundcloud:users:12345", 'limit = 50);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:users:99999",
      "username": "listener_one",
      "permalink": "listener-one",
      "followers_count": 42
    }
  ],
  "next_href": null
}
```

</div>
</details>

<details>
<summary>listUserFollowings</summary>

<div>

Returns a list of a user's followings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userUrn` | <code>string</code> | Yes | SoundCloud User id |
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |

**Returns:** `Users|error`

**Sample code:**

```ballerina
soundcloud:Users userFollowings = check soundcloudClient->listUserFollowings("soundcloud:users:12345", 'limit = 50);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:users:11111",
      "username": "producer_a",
      "permalink": "producer-a",
      "followers_count": 8000
    }
  ],
  "next_href": null
}
```

</div>
</details>

<details>
<summary>listUserPlaylists</summary>

<div>

Returns a list of a user's playlists.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userUrn` | <code>string</code> | Yes | SoundCloud User id |
| `access` | <code>("playable"&#124;"preview"&#124;"blocked")[]</code> | No | Filters tracks within playlists by access level |
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |
| `showTracks` | <code>boolean</code> | No | Whether to include tracks in the response. Default is `true` |
| `linkedPartitioning` | <code>boolean</code> | No | Returns paginated collection of items (recommended) |

**Returns:** `PlaylistsResult|error`

**Sample code:**

```ballerina
soundcloud:PlaylistsResult userPlaylists = check soundcloudClient->listUserPlaylists("soundcloud:users:12345", showTracks = false, 'limit = 20, linkedPartitioning = true);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:playlists:1212781357",
      "title": "Late Night Sessions",
      "sharing": "public",
      "track_count": 12,
      "duration": 2880000
    }
  ],
  "next_href": null
}
```

</div>
</details>

<details>
<summary>listUserTracks</summary>

<div>

Returns a list of a given user's tracks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userUrn` | <code>string</code> | Yes | SoundCloud User id |
| `access` | <code>("playable"&#124;"preview"&#124;"blocked")[]</code> | No | Filters content by access level |
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |
| `sort` | <code>"asc"&#124;"desc"</code> | No | Sort order by upload date. Default is `"desc"` (newest first) |
| `linkedPartitioning` | <code>boolean</code> | No | Returns paginated collection of items (recommended) |

**Returns:** `TracksResult|error`

**Sample code:**

```ballerina
soundcloud:TracksResult userTracks = check soundcloudClient->listUserTracks("soundcloud:users:12345", access = ["playable"], 'limit = 30, sort = "asc", linkedPartitioning = true);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:tracks:98765",
      "title": "Night Drive",
      "duration": 240000,
      "genre": "Electronic",
      "access": "playable",
      "playback_count": 15000
    }
  ],
  "next_href": null
}
```

</div>
</details>

<details>
<summary>listUserWebProfiles</summary>

<div>

Returns a list of user's links added to their profile (website, Facebook, Instagram, etc.).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userUrn` | <code>string</code> | Yes | SoundCloud User id |
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |

**Returns:** `WebProfiles|error`

**Sample code:**

```ballerina
soundcloud:WebProfiles webProfiles = check soundcloudClient->listUserWebProfiles("soundcloud:users:12345", 'limit = 10);
```

**Sample response:**

```json
[
  {
    "urn": "soundcloud:web-profiles:11111",
    "service": "instagram",
    "title": "Instagram",
    "url": "https://instagram.com/producer_x",
    "username": "producer_x",
    "created_at": "2024-01-01T00:00:00Z",
    "kind": "web-profile"
  },
  {
    "urn": "soundcloud:web-profiles:22222",
    "service": "personal",
    "title": "Official Website",
    "url": "https://producerx.com",
    "created_at": "2024-01-01T00:00:00Z",
    "kind": "web-profile"
  }
]
```

</div>
</details>

<details>
<summary>listUserLikedTracks</summary>

<div>

Returns a list of a user's liked tracks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userUrn` | <code>string</code> | Yes | SoundCloud User id |
| `access` | <code>("playable"&#124;"preview"&#124;"blocked")[]</code> | No | Filters content by access level |
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |
| `linkedPartitioning` | <code>boolean</code> | No | Returns paginated collection of items (recommended) |

**Returns:** `TracksResult|error`

**Sample code:**

```ballerina
soundcloud:TracksResult likedTracks = check soundcloudClient->listUserLikedTracks("soundcloud:users:12345", access = ["playable"], 'limit = 20, linkedPartitioning = true);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:tracks:55555",
      "title": "Cosmic Journey",
      "duration": 300000,
      "genre": "Ambient",
      "access": "playable"
    }
  ],
  "next_href": null
}
```

</div>
</details>

<details>
<summary>listUserLikedPlaylists</summary>

<div>

Returns a list of a user's liked playlists.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userUrn` | <code>string</code> | Yes | SoundCloud User id |
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |
| `linkedPartitioning` | <code>boolean</code> | No | Returns paginated collection of items (recommended) |

**Returns:** `PlaylistsResult|error`

**Sample code:**

```ballerina
soundcloud:PlaylistsResult likedPlaylists = check soundcloudClient->listUserLikedPlaylists("soundcloud:users:12345", 'limit = 20, linkedPartitioning = true);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:playlists:9988776",
      "title": "Deep House Essentials",
      "sharing": "public",
      "track_count": 20,
      "duration": 4800000
    }
  ],
  "next_href": null
}
```

</div>
</details>

<details>
<summary>listUserLikedSystemPlaylists</summary>

<div>

Returns a list of a user's liked system playlists (stations).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userUrn` | <code>string</code> | Yes | SoundCloud User id |
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |
| `linkedPartitioning` | <code>boolean</code> | No | Returns paginated collection of items (recommended) |

**Returns:** `SystemPlaylistsResult|error`

**Sample code:**

```ballerina
soundcloud:SystemPlaylistsResult likedStations = check soundcloudClient->listUserLikedSystemPlaylists("soundcloud:users:12345", 'limit = 10, linkedPartitioning = true);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:system-playlists:artist-stations:12345",
      "title": "Producer X Station",
      "playlist_type": "artist-station",
      "track_count": 30,
      "kind": "system-playlist"
    }
  ],
  "next_href": null
}
```

</div>
</details>

<details>
<summary>listUserTrackReposts</summary>

<div>

Returns a list of a user's track reposts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userUrn` | <code>string</code> | Yes | SoundCloud User id |
| `access` | <code>("playable"&#124;"preview"&#124;"blocked")[]</code> | No | Filters content by access level |
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |
| `linkedPartitioning` | <code>boolean</code> | No | Returns paginated collection of items (recommended) |

**Returns:** `TracksResult|error`

**Sample code:**

```ballerina
soundcloud:TracksResult userTrackReposts = check soundcloudClient->listUserTrackReposts("soundcloud:users:12345", access = ["playable"], 'limit = 20, linkedPartitioning = true);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:tracks:44444",
      "title": "Deep Ocean",
      "duration": 360000,
      "genre": "Deep House",
      "access": "playable",
      "reposts_count": 85
    }
  ],
  "next_href": null
}
```

</div>
</details>

<details>
<summary>listUserPlaylistReposts</summary>

<div>

Returns a list of a user's playlist reposts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userUrn` | <code>string</code> | Yes | SoundCloud User id |
| `limit` | <code>int</code> | No | Number of results to return (1 to 200, default 50) |
| `linkedPartitioning` | <code>boolean</code> | No | Returns paginated collection of items (recommended) |

**Returns:** `PlaylistsResult|error`

**Sample code:**

```ballerina
soundcloud:PlaylistsResult userPlaylistReposts = check soundcloudClient->listUserPlaylistReposts("soundcloud:users:12345", 'limit = 20, linkedPartitioning = true);
```

**Sample response:**

```json
{
  "collection": [
    {
      "urn": "soundcloud:playlists:3344556",
      "title": "Friday Night Mix",
      "sharing": "public",
      "track_count": 18,
      "duration": 4320000
    }
  ],
  "next_href": null
}
```

</div>
</details>

#### Social Actions

<details>
<summary>likeTrack</summary>

<div>

Likes a track on behalf of the authenticated user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `trackUrn` | <code>string</code> | Yes | SoundCloud Track id |

**Returns:** `json|error`

**Sample code:**

```ballerina
json result = check soundcloudClient->likeTrack("soundcloud:tracks:98765");
```

**Sample response:**

```json
{}
```

</div>
</details>

<details>
<summary>unlikeTrack</summary>
<div>

Unlikes a track on behalf of the authenticated user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `trackUrn` | <code>string</code> | Yes | SoundCloud Track id |

**Returns:** `json|error`

**Sample code:**

```ballerina
json result = check soundcloudClient->unlikeTrack("soundcloud:tracks:98765");
```

**Sample response:**

```json
{}
```

</div>
</details>

<details>
<summary>likePlaylist</summary>

<div>

Likes a playlist or system playlist (station) on behalf of the authenticated user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `playlistUrn` | <code>string</code> | Yes | User playlist URN or system playlist (station) URN |

**Returns:** `json|error`

**Sample code:**

```ballerina
json result = check soundcloudClient->likePlaylist("soundcloud:playlists:1212781357");
```

**Sample response:**

```json
{}
```

</div>
</details>

<details>
<summary>unlikePlaylist</summary>

<div>

Unlikes a playlist or system playlist (station) on behalf of the authenticated user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `playlistUrn` | <code>string</code> | Yes | User playlist URN or system playlist (station) URN |

**Returns:** `json|error`

**Sample code:**

```ballerina
json result = check soundcloudClient->unlikePlaylist("soundcloud:playlists:1212781357");
```

**Sample response:**

```json
{}
```

</div>
</details>

<details>
<summary>repostTrack</summary>

<div>

Reposts a track as the authenticated user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `trackUrn` | <code>string</code> | Yes | SoundCloud Track id |

**Returns:** `error?`

**Sample code:**

```ballerina
check soundcloudClient->repostTrack("soundcloud:tracks:98765");
```

</div>
</details>

<details>
<summary>repostPlaylist</summary>

<div>

Reposts a playlist as the authenticated user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `playlistUrn` | <code>string</code> | Yes | SoundCloud playlist id |

**Returns:** `error?`

**Sample code:**

```ballerina
check soundcloudClient->repostPlaylist("soundcloud:playlists:1212781357");
```

</div>
</details>

<details>
<summary>removePlaylistRepost</summary>

<div>

Removes a repost on a playlist as the authenticated user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `playlistUrn` | <code>string</code> | Yes | SoundCloud playlist id |

**Returns:** `error?`

**Sample code:**

```ballerina
check soundcloudClient->removePlaylistRepost("soundcloud:playlists:1212781357");
```

</div>
</details>

#### Utility

<details>
<summary>resolveUrl</summary>

<div>

Resolves soundcloud.com and on.soundcloud.com URLs to Resource URLs for use with the API. Returns an HTTP redirect (302) to the API resource URL.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `url` | <code>string</code> | Yes | SoundCloud URL to resolve. Supports track, playlist, user, and system playlist permalinks |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response response = check soundcloudClient->resolveUrl(url = "https://soundcloud.com/producer-x/night-drive");
string? location = response.getHeader("Location");
```

**Sample response:**

```json
{
  "statusCode": 302,
  "headers": {
    "Location": "https://api.soundcloud.com/tracks/98765"
  }
}
```

</div>
</details>

<details>
<summary>disconnectApp</summary>

<div>

Revokes OAuth access for the calling application, invalidating all tokens issued to it.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check soundcloudClient->disconnectApp();
```

</div>
</details>

<details>
<summary>signOut</summary>

<div>

Invalidates the session associated with the current token without revoking all application access.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to send with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check soundcloudClient->signOut();
```

</div>
</details>