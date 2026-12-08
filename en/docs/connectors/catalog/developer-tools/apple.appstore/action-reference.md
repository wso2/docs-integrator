---
connector: true
connector_name: "apple.appstore"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Apple App Store connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Interact with the full breadth of the App Store Connect API to manage apps, builds, TestFlight beta testing, metadata, users, pricing, and customer reviews |

---

## Client

Provides access to the full App Store Connect API, enabling automation of app management, builds, TestFlight beta testing, metadata, pricing, users, customer reviews, CI/CD workflows, and reporting.

### Configuration

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:BearerTokenConfig</code> | Required | Bearer token authentication configuration (App Store Connect API JWT) |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | Maximum wait time in seconds for a response |
| `forwarded` | <code>string</code> | <code>"disable"</code> | Setting for `forwarded`/`x-forwarded` header |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Configurations associated with redirection |
| `poolConfig` | <code>http:PoolConfiguration</code> | Optional | Configurations associated with request pooling |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching related configurations |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Way of handling the `accept-encoding` header |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | Optional | Circuit breaker behaviour configuration |
| `retryConfig` | <code>http:RetryConfig</code> | Optional | Retry configuration |
| `cookieConfig` | <code>http:CookieConfig</code> | Optional | Cookie configuration |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | <code>&#123;&#125;</code> | Inbound response size limit configurations |
| `secureSocket` | <code>http:ClientSecureSocket</code> | Optional | SSL/TLS-related options |
| `proxy` | <code>http:ProxyConfig</code> | Optional | Proxy server related options |
| `socketConfig` | <code>http:ClientSocketConfig</code> | <code>&#123;&#125;</code> | Client socket configuration |
| `validation` | <code>boolean</code> | <code>true</code> | Enables inbound payload validation |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding; nil values treated as optional |

### Initializing the client

```ballerina
import ballerinax/apple.appstore;

appstore:ConnectionConfig config = {
    auth: {token: "<APP_STORE_CONNECT_JWT>"}
};
appstore:Client client = check new (config);
```

### Operations

#### Apps

<details>
<summary>listApps</summary>

<div>

Retrieves a list of apps available in the authenticated user's App Store Connect account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppsQueries</code> | No | Query parameters for filtering, sorting, and field selection |

**Returns:** `AppsResponse|error`

**Sample code:**

```ballerina
appstore:AppsResponse result = check client->listApps(filterBundleId = ["com.example.myapp"]);
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456789",
      "type": "apps",
      "attributes": {
        "name": "My App",
        "bundleId": "com.example.myapp",
        "sku": "MYAPP",
        "primaryLocale": "en-US",
        "isOrEverWasMadeForKids": false,
        "subscriptionStatusUrl": null,
        "contentRightsDeclaration": "DOES_NOT_USE_THIRD_PARTY_CONTENT"
      },
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456789"
      }
    }
  ],
  "meta": {"paging": {"total": 1, "limit": 20}},
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/apps"}
}
```

</div>
</details>

<details>
<summary>getApp</summary>

<div>

Retrieves the details of a specific app by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppQueries</code> | No | Query parameters for field selection and relationship includes |

**Returns:** `AppResponse|error`

**Sample code:**

```ballerina
appstore:AppResponse result = check client->getApp("123456789");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456789",
    "type": "apps",
    "attributes": {
      "name": "My App",
      "bundleId": "com.example.myapp",
      "sku": "MYAPP",
      "primaryLocale": "en-US",
      "isOrEverWasMadeForKids": false,
      "contentRightsDeclaration": "DOES_NOT_USE_THIRD_PARTY_CONTENT"
    },
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/apps/123456789"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/apps/123456789"}
}
```

</div>
</details>

<details>
<summary>updateApp</summary>

<div>

Updates the attributes and relationships of a specific app.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the app to update |
| `payload` | <code>AppUpdateRequest</code> | Yes | The updated app attributes |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppResponse|error`

**Sample code:**

```ballerina
appstore:AppUpdateRequest payload = {
    data: {'type: "apps", id: "123456789", attributes: {primaryLocale: "en-US"}}
};
appstore:AppResponse result = check client->updateApp("123456789", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456789",
    "type": "apps",
    "attributes": {"name": "My App", "primaryLocale": "en-US"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/apps/123456789"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/apps/123456789"}
}
```

</div>
</details>

#### App Categories

<details>
<summary>listAppCategories</summary>

<div>

Retrieves a list of App Store categories.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppCategoriesQueries</code> | No | Query parameters for filtering and field selection |

**Returns:** `AppCategoriesResponse|error`

**Sample code:**

```ballerina
appstore:AppCategoriesResponse result = check client->listAppCategories();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "DEVELOPER_TOOLS",
      "type": "appCategories",
      "attributes": {"platforms": ["IOS"]},
      "links": {"self": "https://api.appstoreconnect.apple.com/v1/appCategories/DEVELOPER_TOOLS"}
    }
  ],
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appCategories"}
}
```

</div>
</details>

<details>
<summary>getAppCategory</summary>

<div>

Retrieves a specific App Store category by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested category |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppCategoryQueries</code> | No | Query parameters |

**Returns:** `AppCategoryResponse|error`

**Sample code:**

```ballerina
appstore:AppCategoryResponse result = check client->getAppCategory("DEVELOPER_TOOLS");
```

**Sample response:**

```json
{
  "data": {
    "id": "DEVELOPER_TOOLS",
    "type": "appCategories",
    "attributes": {"platforms": ["IOS"]},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appCategories/DEVELOPER_TOOLS"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appCategories/DEVELOPER_TOOLS"}
}
```

</div>
</details>

#### App Info

<details>
<summary>getAppInfo</summary>

<div>

Retrieves the app info record for a specific app info ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app info |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppInfoQueries</code> | No | Query parameters |

**Returns:** `AppInfoResponse|error`

**Sample code:**

```ballerina
appstore:AppInfoResponse result = check client->getAppInfo("abc123");
```

**Sample response:**

```json
{
  "data": {
    "id": "abc123",
    "type": "appInfos",
    "attributes": {
      "appStoreState": "READY_FOR_SALE",
      "appStoreAgeRating": "FOUR_PLUS",
      "brazilAgeRating": "L",
      "kidsAgeBand": null
    },
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appInfos/abc123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appInfos/abc123"}
}
```

</div>
</details>

<details>
<summary>updateAppInfo</summary>

<div>

Updates the properties of a specific app info record.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the app info to update |
| `payload` | <code>AppInfoUpdateRequest</code> | Yes | The updated app info |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppInfoResponse|error`

**Sample code:**

```ballerina
appstore:AppInfoUpdateRequest payload = {
    data: {'type: "appInfos", id: "abc123", attributes: {kidsAgeBand: "SIX_AND_UNDER"}}
};
appstore:AppInfoResponse result = check client->updateAppInfo("abc123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "abc123",
    "type": "appInfos",
    "attributes": {"appStoreState": "READY_FOR_SALE", "kidsAgeBand": "SIX_AND_UNDER"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appInfos/abc123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appInfos/abc123"}
}
```

</div>
</details>

<details>
<summary>createAppInfoLocalization</summary>

<div>

Creates a localization record for an app info.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppInfoLocalizationCreateRequest</code> | Yes | The app info localization to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppInfoLocalizationResponse|error`

**Sample code:**

```ballerina
appstore:AppInfoLocalizationCreateRequest payload = {
    data: {
        'type: "appInfoLocalizations",
        attributes: {locale: "en-US", name: "My App", subtitle: "A great app"},
        relationships: {appInfo: {data: {id: "abc123", 'type: "appInfos"}}}
    }
};
appstore:AppInfoLocalizationResponse result = check client->createAppInfoLocalization(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "loc123",
    "type": "appInfoLocalizations",
    "attributes": {"locale": "en-US", "name": "My App", "subtitle": "A great app"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appInfoLocalizations/loc123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appInfoLocalizations/loc123"}
}
```

</div>
</details>

<details>
<summary>getAppInfoLocalization</summary>

<div>

Retrieves the localization metadata for a specific app info localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app info localization |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppInfoLocalizationQueries</code> | No | Query parameters |

**Returns:** `AppInfoLocalizationResponse|error`

**Sample code:**

```ballerina
appstore:AppInfoLocalizationResponse result = check client->getAppInfoLocalization("loc123");
```

**Sample response:**

```json
{
  "data": {
    "id": "loc123",
    "type": "appInfoLocalizations",
    "attributes": {"locale": "en-US", "name": "My App", "subtitle": "A great app"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appInfoLocalizations/loc123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appInfoLocalizations/loc123"}
}
```

</div>
</details>

<details>
<summary>deleteAppInfoLocalization</summary>

<div>

Deletes a specific app info localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the app info localization to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAppInfoLocalization("loc123");
```

</div>
</details>

<details>
<summary>updateAppInfoLocalization</summary>

<div>

Updates the localization metadata for a specific app info localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the app info localization to update |
| `payload` | <code>AppInfoLocalizationUpdateRequest</code> | Yes | The updated localization data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppInfoLocalizationResponse|error`

**Sample code:**

```ballerina
appstore:AppInfoLocalizationUpdateRequest payload = {
    data: {'type: "appInfoLocalizations", id: "loc123", attributes: {privacyPolicyUrl: "https://example.com/privacy"}}
};
appstore:AppInfoLocalizationResponse result = check client->updateAppInfoLocalization("loc123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "loc123",
    "type": "appInfoLocalizations",
    "attributes": {"locale": "en-US", "name": "My App", "privacyPolicyUrl": "https://example.com/privacy"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appInfoLocalizations/loc123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appInfoLocalizations/loc123"}
}
```

</div>
</details>

#### App Store Versions

<details>
<summary>createAppStoreVersion</summary>

<div>

Creates a new App Store version for a specific app.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppStoreVersionCreateRequest</code> | Yes | The App Store version to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppStoreVersionResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionCreateRequest payload = {
    data: {
        'type: "appStoreVersions",
        attributes: {platform: "IOS", versionString: "2.0.0", releaseType: "MANUAL"},
        relationships: {app: {data: {id: "123456789", 'type: "apps"}}}
    }
};
appstore:AppStoreVersionResponse result = check client->createAppStoreVersion(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "ver123",
    "type": "appStoreVersions",
    "attributes": {
      "platform": "IOS",
      "versionString": "2.0.0",
      "appStoreState": "PREPARE_FOR_SUBMISSION",
      "releaseType": "MANUAL"
    },
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/ver123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/ver123"}
}
```

</div>
</details>

<details>
<summary>getAppStoreVersion</summary>

<div>

Retrieves the details of a specific App Store version.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested App Store version |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppStoreVersionQueries</code> | No | Query parameters |

**Returns:** `AppStoreVersionResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionResponse result = check client->getAppStoreVersion("ver123");
```

**Sample response:**

```json
{
  "data": {
    "id": "ver123",
    "type": "appStoreVersions",
    "attributes": {
      "platform": "IOS",
      "versionString": "2.0.0",
      "appStoreState": "READY_FOR_SALE",
      "releaseType": "MANUAL"
    },
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/ver123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/ver123"}
}
```

</div>
</details>

<details>
<summary>deleteAppStoreVersion</summary>

<div>

Deletes a specific App Store version.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the App Store version to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAppStoreVersion("ver123");
```

</div>
</details>

<details>
<summary>updateAppStoreVersion</summary>

<div>

Updates the attributes and relationships of a specific App Store version.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the App Store version to update |
| `payload` | <code>AppStoreVersionUpdateRequest</code> | Yes | The updated App Store version data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppStoreVersionResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionUpdateRequest payload = {
    data: {'type: "appStoreVersions", id: "ver123", attributes: {releaseType: "AFTER_APPROVAL"}}
};
appstore:AppStoreVersionResponse result = check client->updateAppStoreVersion("ver123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "ver123",
    "type": "appStoreVersions",
    "attributes": {"platform": "IOS", "versionString": "2.0.0", "releaseType": "AFTER_APPROVAL"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/ver123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/ver123"}
}
```

</div>
</details>

<details>
<summary>createAppStoreVersionLocalization</summary>

<div>

Creates a new localization for an App Store version.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppStoreVersionLocalizationCreateRequest</code> | Yes | The App Store version localization to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppStoreVersionLocalizationResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionLocalizationCreateRequest payload = {
    data: {
        'type: "appStoreVersionLocalizations",
        attributes: {locale: "en-US", whatsNew: "Bug fixes and performance improvements."},
        relationships: {appStoreVersion: {data: {id: "ver123", 'type: "appStoreVersions"}}}
    }
};
appstore:AppStoreVersionLocalizationResponse result = check client->createAppStoreVersionLocalization(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "verl123",
    "type": "appStoreVersionLocalizations",
    "attributes": {"locale": "en-US", "whatsNew": "Bug fixes and performance improvements.", "description": null, "keywords": null},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionLocalizations/verl123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionLocalizations/verl123"}
}
```

</div>
</details>

<details>
<summary>getAppStoreVersionLocalization</summary>

<div>

Retrieves the localization metadata for a specific App Store version localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested App Store version localization |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppStoreVersionLocalizationQueries</code> | No | Query parameters |

**Returns:** `AppStoreVersionLocalizationResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionLocalizationResponse result = check client->getAppStoreVersionLocalization("verl123");
```

**Sample response:**

```json
{
  "data": {
    "id": "verl123",
    "type": "appStoreVersionLocalizations",
    "attributes": {"locale": "en-US", "whatsNew": "Bug fixes.", "description": "An amazing app.", "keywords": "productivity"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionLocalizations/verl123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionLocalizations/verl123"}
}
```

</div>
</details>

<details>
<summary>deleteAppStoreVersionLocalization</summary>

<div>

Deletes a specific App Store version localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the localization to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAppStoreVersionLocalization("verl123");
```

</div>
</details>

<details>
<summary>updateAppStoreVersionLocalization</summary>

<div>

Updates the metadata for a specific App Store version localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the App Store version localization to update |
| `payload` | <code>AppStoreVersionLocalizationUpdateRequest</code> | Yes | The updated localization data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppStoreVersionLocalizationResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionLocalizationUpdateRequest payload = {
    data: {'type: "appStoreVersionLocalizations", id: "verl123", attributes: {whatsNew: "New features added."}}
};
appstore:AppStoreVersionLocalizationResponse result = check client->updateAppStoreVersionLocalization("verl123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "verl123",
    "type": "appStoreVersionLocalizations",
    "attributes": {"locale": "en-US", "whatsNew": "New features added."},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionLocalizations/verl123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionLocalizations/verl123"}
}
```

</div>
</details>

<details>
<summary>createAppStoreVersionPhasedRelease</summary>

<div>

Creates a phased release schedule for an App Store version.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppStoreVersionPhasedReleaseCreateRequest</code> | Yes | The phased release configuration to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppStoreVersionPhasedReleaseResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionPhasedReleaseCreateRequest payload = {
    data: {
        'type: "appStoreVersionPhasedReleases",
        attributes: {phasedReleaseState: "ACTIVE"},
        relationships: {appStoreVersion: {data: {id: "ver123", 'type: "appStoreVersions"}}}
    }
};
appstore:AppStoreVersionPhasedReleaseResponse result = check client->createAppStoreVersionPhasedRelease(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "pr123",
    "type": "appStoreVersionPhasedReleases",
    "attributes": {"phasedReleaseState": "ACTIVE", "currentDayNumber": 1},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionPhasedReleases/pr123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionPhasedReleases/pr123"}
}
```

</div>
</details>

<details>
<summary>deleteAppStoreVersionPhasedRelease</summary>

<div>

Deletes a specific App Store version phased release schedule.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the phased release to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAppStoreVersionPhasedRelease("pr123");
```

</div>
</details>

<details>
<summary>updateAppStoreVersionPhasedRelease</summary>

<div>

Updates the state of a specific App Store version phased release.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the phased release to update |
| `payload` | <code>AppStoreVersionPhasedReleaseUpdateRequest</code> | Yes | The updated phased release data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppStoreVersionPhasedReleaseResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionPhasedReleaseUpdateRequest payload = {
    data: {'type: "appStoreVersionPhasedReleases", id: "pr123", attributes: {phasedReleaseState: "COMPLETE"}}
};
appstore:AppStoreVersionPhasedReleaseResponse result = check client->updateAppStoreVersionPhasedRelease("pr123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "pr123",
    "type": "appStoreVersionPhasedReleases",
    "attributes": {"phasedReleaseState": "COMPLETE", "currentDayNumber": 7},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionPhasedReleases/pr123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionPhasedReleases/pr123"}
}
```

</div>
</details>

<details>
<summary>createAppStoreVersionPromotion</summary>

<div>

Creates an App Store version promotion to promote a version to the App Store.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppStoreVersionPromotionCreateRequest</code> | Yes | The promotion to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppStoreVersionPromotionResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionPromotionCreateRequest payload = {
    data: {
        'type: "appStoreVersionPromotions",
        relationships: {appStoreVersion: {data: {id: "ver123", 'type: "appStoreVersions"}}}
    }
};
appstore:AppStoreVersionPromotionResponse result = check client->createAppStoreVersionPromotion(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "promo123",
    "type": "appStoreVersionPromotions",
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionPromotions/promo123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionPromotions/promo123"}
}
```

</div>
</details>

<details>
<summary>createAppStoreVersionReleaseRequest</summary>

<div>

Creates a release request to manually release an App Store version that is ready for sale.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppStoreVersionReleaseRequestCreateRequest</code> | Yes | The release request to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppStoreVersionReleaseRequestResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionReleaseRequestCreateRequest payload = {
    data: {
        'type: "appStoreVersionReleaseRequests",
        relationships: {appStoreVersion: {data: {id: "ver123", 'type: "appStoreVersions"}}}
    }
};
appstore:AppStoreVersionReleaseRequestResponse result = check client->createAppStoreVersionReleaseRequest(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "rr123",
    "type": "appStoreVersionReleaseRequests",
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionReleaseRequests/rr123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionReleaseRequests/rr123"}
}
```

</div>
</details>

#### App Store Review

<details>
<summary>createAppStoreReviewDetail</summary>

<div>

Creates review detail information for an App Store version.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppStoreReviewDetailCreateRequest</code> | Yes | The review detail to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppStoreReviewDetailResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreReviewDetailCreateRequest payload = {
    data: {
        'type: "appStoreReviewDetails",
        attributes: {contactFirstName: "John", contactLastName: "Doe", contactPhone: "+1-555-0100", contactEmail: "john.doe@example.com", demoAccountName: "demo", demoAccountPassword: "pass123", demoAccountRequired: true},
        relationships: {appStoreVersion: {data: {id: "ver123", 'type: "appStoreVersions"}}}
    }
};
appstore:AppStoreReviewDetailResponse result = check client->createAppStoreReviewDetail(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "ard123",
    "type": "appStoreReviewDetails",
    "attributes": {
      "contactFirstName": "John",
      "contactLastName": "Doe",
      "contactPhone": "+1-555-0100",
      "contactEmail": "john.doe@example.com",
      "demoAccountRequired": true
    },
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreReviewDetails/ard123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreReviewDetails/ard123"}
}
```

</div>
</details>

<details>
<summary>getAppStoreReviewDetail</summary>

<div>

Retrieves the review detail information for a specific App Store version.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested review detail |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppStoreReviewDetailQueries</code> | No | Query parameters |

**Returns:** `AppStoreReviewDetailResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreReviewDetailResponse result = check client->getAppStoreReviewDetail("ard123");
```

**Sample response:**

```json
{
  "data": {
    "id": "ard123",
    "type": "appStoreReviewDetails",
    "attributes": {"contactFirstName": "John", "contactLastName": "Doe", "demoAccountRequired": true},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreReviewDetails/ard123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreReviewDetails/ard123"}
}
```

</div>
</details>

<details>
<summary>updateAppStoreReviewDetail</summary>

<div>

Updates the review detail information for an App Store version.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the review detail to update |
| `payload` | <code>AppStoreReviewDetailUpdateRequest</code> | Yes | The updated review detail |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppStoreReviewDetailResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreReviewDetailUpdateRequest payload = {
    data: {'type: "appStoreReviewDetails", id: "ard123", attributes: {notes: "Please review the demo account."}}
};
appstore:AppStoreReviewDetailResponse result = check client->updateAppStoreReviewDetail("ard123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "ard123",
    "type": "appStoreReviewDetails",
    "attributes": {"contactFirstName": "John", "notes": "Please review the demo account."},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreReviewDetails/ard123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreReviewDetails/ard123"}
}
```

</div>
</details>

<details>
<summary>createAppStoreReviewAttachment</summary>

<div>

Creates an attachment to include with an App Store review submission.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppStoreReviewAttachmentCreateRequest</code> | Yes | The review attachment to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppStoreReviewAttachmentResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreReviewAttachmentCreateRequest payload = {
    data: {
        'type: "appStoreReviewAttachments",
        attributes: {fileName: "demo.mp4", fileSize: 102400},
        relationships: {appStoreReviewDetail: {data: {id: "ard123", 'type: "appStoreReviewDetails"}}}
    }
};
appstore:AppStoreReviewAttachmentResponse result = check client->createAppStoreReviewAttachment(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "ara123",
    "type": "appStoreReviewAttachments",
    "attributes": {"fileName": "demo.mp4", "fileSize": 102400, "uploadOperations": [], "assetDeliveryState": {"state": "AWAITING_UPLOAD"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreReviewAttachments/ara123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreReviewAttachments/ara123"}
}
```

</div>
</details>

<details>
<summary>getAppStoreReviewAttachment</summary>

<div>

Retrieves a specific App Store review attachment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested review attachment |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppStoreReviewAttachmentQueries</code> | No | Query parameters |

**Returns:** `AppStoreReviewAttachmentResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreReviewAttachmentResponse result = check client->getAppStoreReviewAttachment("ara123");
```

**Sample response:**

```json
{
  "data": {
    "id": "ara123",
    "type": "appStoreReviewAttachments",
    "attributes": {"fileName": "demo.mp4", "fileSize": 102400, "assetDeliveryState": {"state": "COMPLETE"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreReviewAttachments/ara123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreReviewAttachments/ara123"}
}
```

</div>
</details>

<details>
<summary>deleteAppStoreReviewAttachment</summary>

<div>

Deletes a specific App Store review attachment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the review attachment to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAppStoreReviewAttachment("ara123");
```

</div>
</details>

<details>
<summary>updateAppStoreReviewAttachment</summary>

<div>

Updates a specific App Store review attachment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the review attachment to update |
| `payload` | <code>AppStoreReviewAttachmentUpdateRequest</code> | Yes | The updated attachment data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppStoreReviewAttachmentResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreReviewAttachmentUpdateRequest payload = {
    data: {'type: "appStoreReviewAttachments", id: "ara123", attributes: {uploaded: true}}
};
appstore:AppStoreReviewAttachmentResponse result = check client->updateAppStoreReviewAttachment("ara123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "ara123",
    "type": "appStoreReviewAttachments",
    "attributes": {"fileName": "demo.mp4", "assetDeliveryState": {"state": "COMPLETE"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreReviewAttachments/ara123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreReviewAttachments/ara123"}
}
```

</div>
</details>

#### App Store Version Experiments

<details>
<summary>createAppStoreVersionExperimentV2</summary>

<div>

Creates a new App Store version product page experiment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppStoreVersionExperimentV2CreateRequest</code> | Yes | The experiment to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppStoreVersionExperimentV2Response|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionExperimentV2CreateRequest payload = {
    data: {
        'type: "appStoreVersionExperiments",
        attributes: {name: "Button Color Test", trafficProportion: 50},
        relationships: {app: {data: {id: "123456789", 'type: "apps"}}}
    }
};
appstore:AppStoreVersionExperimentV2Response result = check client->createAppStoreVersionExperimentV2(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "exp123",
    "type": "appStoreVersionExperiments",
    "attributes": {"name": "Button Color Test", "state": "PREPARE_FOR_SUBMISSION", "trafficProportion": 50},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperiments/exp123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperiments/exp123"}
}
```

</div>
</details>

<details>
<summary>getAppStoreVersionExperimentV2</summary>

<div>

Retrieves a specific App Store version product page experiment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested experiment |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppStoreVersionExperimentV2Queries</code> | No | Query parameters |

**Returns:** `AppStoreVersionExperimentV2Response|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionExperimentV2Response result = check client->getAppStoreVersionExperimentV2("exp123");
```

**Sample response:**

```json
{
  "data": {
    "id": "exp123",
    "type": "appStoreVersionExperiments",
    "attributes": {"name": "Button Color Test", "state": "RUNNING", "trafficProportion": 50},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperiments/exp123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperiments/exp123"}
}
```

</div>
</details>

<details>
<summary>deleteAppStoreVersionExperimentV2</summary>

<div>

Deletes a specific App Store version product page experiment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the experiment to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAppStoreVersionExperimentV2("exp123");
```

</div>
</details>

<details>
<summary>updateAppStoreVersionExperimentV2</summary>

<div>

Updates a specific App Store version product page experiment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the experiment to update |
| `payload` | <code>AppStoreVersionExperimentV2UpdateRequest</code> | Yes | The updated experiment data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppStoreVersionExperimentV2Response|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionExperimentV2UpdateRequest payload = {
    data: {'type: "appStoreVersionExperiments", id: "exp123", attributes: {state: "RUNNING"}}
};
appstore:AppStoreVersionExperimentV2Response result = check client->updateAppStoreVersionExperimentV2("exp123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "exp123",
    "type": "appStoreVersionExperiments",
    "attributes": {"name": "Button Color Test", "state": "RUNNING", "trafficProportion": 50},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperiments/exp123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperiments/exp123"}
}
```

</div>
</details>

<details>
<summary>createAppStoreVersionExperTreatment</summary>

<div>

Creates a treatment for an App Store version experiment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppStoreVersionExperimentTreatmentCreateRequest</code> | Yes | The experiment treatment to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppStoreVersionExperimentTreatmentResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionExperimentTreatmentCreateRequest payload = {
    data: {
        'type: "appStoreVersionExperimentTreatments",
        attributes: {name: "Red Button", trafficProportion: 50},
        relationships: {appStoreVersionExperiment: {data: {id: "exp123", 'type: "appStoreVersionExperiments"}}}
    }
};
appstore:AppStoreVersionExperimentTreatmentResponse result = check client->createAppStoreVersionExperTreatment(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "treat123",
    "type": "appStoreVersionExperimentTreatments",
    "attributes": {"name": "Red Button", "trafficProportion": 50},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperimentTreatments/treat123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperimentTreatments/treat123"}
}
```

</div>
</details>

<details>
<summary>getAppStoreVersionExperimentTreatment</summary>

<div>

Retrieves a specific App Store version experiment treatment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested treatment |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppStoreVersionExperimentTreatmentQueries</code> | No | Query parameters |

**Returns:** `AppStoreVersionExperimentTreatmentResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionExperimentTreatmentResponse result = check client->getAppStoreVersionExperimentTreatment("treat123");
```

**Sample response:**

```json
{
  "data": {
    "id": "treat123",
    "type": "appStoreVersionExperimentTreatments",
    "attributes": {"name": "Red Button", "trafficProportion": 50},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperimentTreatments/treat123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperimentTreatments/treat123"}
}
```

</div>
</details>

<details>
<summary>deleteAppStoreVersionExperTreatment</summary>

<div>

Deletes a specific App Store version experiment treatment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the treatment to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAppStoreVersionExperTreatment("treat123");
```

</div>
</details>

<details>
<summary>updateAppStoreVersionExperTreatment</summary>

<div>

Updates a specific App Store version experiment treatment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the treatment to update |
| `payload` | <code>AppStoreVersionExperimentTreatmentUpdateRequest</code> | Yes | The updated treatment data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppStoreVersionExperimentTreatmentResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionExperimentTreatmentUpdateRequest payload = {
    data: {'type: "appStoreVersionExperimentTreatments", id: "treat123", attributes: {trafficProportion: 60}}
};
appstore:AppStoreVersionExperimentTreatmentResponse result = check client->updateAppStoreVersionExperTreatment("treat123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "treat123",
    "type": "appStoreVersionExperimentTreatments",
    "attributes": {"name": "Red Button", "trafficProportion": 60},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperimentTreatments/treat123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperimentTreatments/treat123"}
}
```

</div>
</details>

<details>
<summary>createAppStoreVersionExperTreatLoc</summary>

<div>

Creates a localization for an App Store version experiment treatment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppStoreVersionExperimentTreatmentLocalizationCreateRequest</code> | Yes | The treatment localization to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppStoreVersionExperimentTreatmentLocalizationResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionExperimentTreatmentLocalizationCreateRequest payload = {
    data: {
        'type: "appStoreVersionExperimentTreatmentLocalizations",
        attributes: {locale: "en-US"},
        relationships: {appStoreVersionExperimentTreatment: {data: {id: "treat123", 'type: "appStoreVersionExperimentTreatments"}}}
    }
};
appstore:AppStoreVersionExperimentTreatmentLocalizationResponse result = check client->createAppStoreVersionExperTreatLoc(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "treatl123",
    "type": "appStoreVersionExperimentTreatmentLocalizations",
    "attributes": {"locale": "en-US"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperimentTreatmentLocalizations/treatl123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperimentTreatmentLocalizations/treatl123"}
}
```

</div>
</details>

<details>
<summary>getAppStoreVersionExperTreatmentLoc</summary>

<div>

Retrieves a specific App Store version experiment treatment localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested treatment localization |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppStoreVersionExperTreatmentLocQueries</code> | No | Query parameters |

**Returns:** `AppStoreVersionExperimentTreatmentLocalizationResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionExperimentTreatmentLocalizationResponse result = check client->getAppStoreVersionExperTreatmentLoc("treatl123");
```

**Sample response:**

```json
{
  "data": {
    "id": "treatl123",
    "type": "appStoreVersionExperimentTreatmentLocalizations",
    "attributes": {"locale": "en-US"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperimentTreatmentLocalizations/treatl123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperimentTreatmentLocalizations/treatl123"}
}
```

</div>
</details>

<details>
<summary>deleteAppStoreVersionExperTreatLoc</summary>

<div>

Deletes a specific App Store version experiment treatment localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the treatment localization to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAppStoreVersionExperTreatLoc("treatl123");
```

</div>
</details>

#### App Clips

<details>
<summary>getAppClip</summary>

<div>

Retrieves the details of a specific App Clip.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested App Clip |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppClipQueries</code> | No | Query parameters |

**Returns:** `AppClipResponse|error`

**Sample code:**

```ballerina
appstore:AppClipResponse result = check client->getAppClip("clip123");
```

**Sample response:**

```json
{
  "data": {
    "id": "clip123",
    "type": "appClips",
    "attributes": {"bundleId": "com.example.myapp.Clip"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClips/clip123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClips/clip123"}
}
```

</div>
</details>

<details>
<summary>createAppClipAdvancedExperience</summary>

<div>

Creates an advanced App Clip experience.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppClipAdvancedExperienceCreateRequest</code> | Yes | The advanced experience to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppClipAdvancedExperienceResponse|error`

**Sample code:**

```ballerina
appstore:AppClipAdvancedExperienceCreateRequest payload = {
    data: {
        'type: "appClipAdvancedExperiences",
        attributes: {link: "https://example.com/product/123", place: {placeId: "place123"}},
        relationships: {appClip: {data: {id: "clip123", 'type: "appClips"}}}
    }
};
appstore:AppClipAdvancedExperienceResponse result = check client->createAppClipAdvancedExperience(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "ace123",
    "type": "appClipAdvancedExperiences",
    "attributes": {"link": "https://example.com/product/123", "status": "ACTIVE"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipAdvancedExperiences/ace123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipAdvancedExperiences/ace123"}
}
```

</div>
</details>

<details>
<summary>getAppClipAdvancedExperience</summary>

<div>

Retrieves a specific advanced App Clip experience.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested advanced experience |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppClipAdvancedExperienceQueries</code> | No | Query parameters |

**Returns:** `AppClipAdvancedExperienceResponse|error`

**Sample code:**

```ballerina
appstore:AppClipAdvancedExperienceResponse result = check client->getAppClipAdvancedExperience("ace123");
```

**Sample response:**

```json
{
  "data": {
    "id": "ace123",
    "type": "appClipAdvancedExperiences",
    "attributes": {"link": "https://example.com/product/123", "status": "ACTIVE"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipAdvancedExperiences/ace123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipAdvancedExperiences/ace123"}
}
```

</div>
</details>

<details>
<summary>updateAppClipAdvancedExperience</summary>

<div>

Updates a specific advanced App Clip experience.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the advanced experience to update |
| `payload` | <code>AppClipAdvancedExperienceUpdateRequest</code> | Yes | The updated advanced experience data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppClipAdvancedExperienceResponse|error`

**Sample code:**

```ballerina
appstore:AppClipAdvancedExperienceUpdateRequest payload = {
    data: {'type: "appClipAdvancedExperiences", id: "ace123", attributes: {status: "INACTIVE"}}
};
appstore:AppClipAdvancedExperienceResponse result = check client->updateAppClipAdvancedExperience("ace123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "ace123",
    "type": "appClipAdvancedExperiences",
    "attributes": {"link": "https://example.com/product/123", "status": "INACTIVE"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipAdvancedExperiences/ace123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipAdvancedExperiences/ace123"}
}
```

</div>
</details>

<details>
<summary>createAppClipAdvancedExperienceImage</summary>

<div>

Creates an image asset for an advanced App Clip experience.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppClipAdvancedExperienceImageCreateRequest</code> | Yes | The image asset to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppClipAdvancedExperienceImageResponse|error`

**Sample code:**

```ballerina
appstore:AppClipAdvancedExperienceImageCreateRequest payload = {
    data: {
        'type: "appClipAdvancedExperienceImages",
        attributes: {fileName: "header.png", fileSize: 51200},
        relationships: {appClipAdvancedExperience: {data: {id: "ace123", 'type: "appClipAdvancedExperiences"}}}
    }
};
appstore:AppClipAdvancedExperienceImageResponse result = check client->createAppClipAdvancedExperienceImage(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "acei123",
    "type": "appClipAdvancedExperienceImages",
    "attributes": {"fileName": "header.png", "fileSize": 51200, "uploadOperations": [], "assetDeliveryState": {"state": "AWAITING_UPLOAD"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipAdvancedExperienceImages/acei123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipAdvancedExperienceImages/acei123"}
}
```

</div>
</details>

<details>
<summary>getAppClipAdvancedExperienceImage</summary>

<div>

Retrieves a specific advanced App Clip experience image.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested image |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppClipAdvancedExperienceImageQueries</code> | No | Query parameters |

**Returns:** `AppClipAdvancedExperienceImageResponse|error`

**Sample code:**

```ballerina
appstore:AppClipAdvancedExperienceImageResponse result = check client->getAppClipAdvancedExperienceImage("acei123");
```

**Sample response:**

```json
{
  "data": {
    "id": "acei123",
    "type": "appClipAdvancedExperienceImages",
    "attributes": {"fileName": "header.png", "assetDeliveryState": {"state": "COMPLETE"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipAdvancedExperienceImages/acei123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipAdvancedExperienceImages/acei123"}
}
```

</div>
</details>

<details>
<summary>updateAppClipAdvancedExperienceImage</summary>

<div>

Updates a specific advanced App Clip experience image.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the image to update |
| `payload` | <code>AppClipAdvancedExperienceImageUpdateRequest</code> | Yes | The updated image data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppClipAdvancedExperienceImageResponse|error`

**Sample code:**

```ballerina
appstore:AppClipAdvancedExperienceImageUpdateRequest payload = {
    data: {'type: "appClipAdvancedExperienceImages", id: "acei123", attributes: {uploaded: true}}
};
appstore:AppClipAdvancedExperienceImageResponse result = check client->updateAppClipAdvancedExperienceImage("acei123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "acei123",
    "type": "appClipAdvancedExperienceImages",
    "attributes": {"fileName": "header.png", "assetDeliveryState": {"state": "COMPLETE"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipAdvancedExperienceImages/acei123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipAdvancedExperienceImages/acei123"}
}
```

</div>
</details>

<details>
<summary>createAppClipAppStoreReviewDetail</summary>

<div>

Creates review detail information for an App Clip default experience.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppClipAppStoreReviewDetailCreateRequest</code> | Yes | The review detail to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppClipAppStoreReviewDetailResponse|error`

**Sample code:**

```ballerina
appstore:AppClipAppStoreReviewDetailCreateRequest payload = {
    data: {
        'type: "appClipAppStoreReviewDetails",
        attributes: {invocationUrls: ["https://example.com/product/123"]},
        relationships: {appClipDefaultExperience: {data: {id: "acde123", 'type: "appClipDefaultExperiences"}}}
    }
};
appstore:AppClipAppStoreReviewDetailResponse result = check client->createAppClipAppStoreReviewDetail(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "acard123",
    "type": "appClipAppStoreReviewDetails",
    "attributes": {"invocationUrls": ["https://example.com/product/123"]},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipAppStoreReviewDetails/acard123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipAppStoreReviewDetails/acard123"}
}
```

</div>
</details>

<details>
<summary>getAppClipAppStoreReviewDetail</summary>

<div>

Retrieves the review detail information for a specific App Clip default experience.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested review detail |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppClipAppStoreReviewDetailQueries</code> | No | Query parameters |

**Returns:** `AppClipAppStoreReviewDetailResponse|error`

**Sample code:**

```ballerina
appstore:AppClipAppStoreReviewDetailResponse result = check client->getAppClipAppStoreReviewDetail("acard123");
```

**Sample response:**

```json
{
  "data": {
    "id": "acard123",
    "type": "appClipAppStoreReviewDetails",
    "attributes": {"invocationUrls": ["https://example.com/product/123"]},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipAppStoreReviewDetails/acard123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipAppStoreReviewDetails/acard123"}
}
```

</div>
</details>

<details>
<summary>updateAppClipAppStoreReviewDetail</summary>

<div>

Updates the review detail for a specific App Clip default experience.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the review detail to update |
| `payload` | <code>AppClipAppStoreReviewDetailUpdateRequest</code> | Yes | The updated review detail |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppClipAppStoreReviewDetailResponse|error`

**Sample code:**

```ballerina
appstore:AppClipAppStoreReviewDetailUpdateRequest payload = {
    data: {'type: "appClipAppStoreReviewDetails", id: "acard123", attributes: {invocationUrls: ["https://example.com/product/456"]}}
};
appstore:AppClipAppStoreReviewDetailResponse result = check client->updateAppClipAppStoreReviewDetail("acard123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "acard123",
    "type": "appClipAppStoreReviewDetails",
    "attributes": {"invocationUrls": ["https://example.com/product/456"]},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipAppStoreReviewDetails/acard123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipAppStoreReviewDetails/acard123"}
}
```

</div>
</details>

<details>
<summary>createAppClipDefaultExperience</summary>

<div>

Creates a default App Clip experience.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppClipDefaultExperienceCreateRequest</code> | Yes | The default experience to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppClipDefaultExperienceResponse|error`

**Sample code:**

```ballerina
appstore:AppClipDefaultExperienceCreateRequest payload = {
    data: {
        'type: "appClipDefaultExperiences",
        attributes: {action: "OPEN"},
        relationships: {appClip: {data: {id: "clip123", 'type: "appClips"}}}
    }
};
appstore:AppClipDefaultExperienceResponse result = check client->createAppClipDefaultExperience(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "acde123",
    "type": "appClipDefaultExperiences",
    "attributes": {"action": "OPEN"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperiences/acde123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperiences/acde123"}
}
```

</div>
</details>

<details>
<summary>getAppClipDefaultExperience</summary>

<div>

Retrieves a specific default App Clip experience.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested default experience |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppClipDefaultExperienceQueries</code> | No | Query parameters |

**Returns:** `AppClipDefaultExperienceResponse|error`

**Sample code:**

```ballerina
appstore:AppClipDefaultExperienceResponse result = check client->getAppClipDefaultExperience("acde123");
```

**Sample response:**

```json
{
  "data": {
    "id": "acde123",
    "type": "appClipDefaultExperiences",
    "attributes": {"action": "OPEN"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperiences/acde123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperiences/acde123"}
}
```

</div>
</details>

<details>
<summary>deleteAppClipDefaultExperience</summary>

<div>

Deletes a specific default App Clip experience.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the default experience to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAppClipDefaultExperience("acde123");
```

</div>
</details>

<details>
<summary>updateAppClipDefaultExperience</summary>

<div>

Updates a specific default App Clip experience.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the default experience to update |
| `payload` | <code>AppClipDefaultExperienceUpdateRequest</code> | Yes | The updated default experience data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppClipDefaultExperienceResponse|error`

**Sample code:**

```ballerina
appstore:AppClipDefaultExperienceUpdateRequest payload = {
    data: {'type: "appClipDefaultExperiences", id: "acde123", attributes: {action: "MESSAGE"}}
};
appstore:AppClipDefaultExperienceResponse result = check client->updateAppClipDefaultExperience("acde123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "acde123",
    "type": "appClipDefaultExperiences",
    "attributes": {"action": "MESSAGE"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperiences/acde123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperiences/acde123"}
}
```

</div>
</details>

<details>
<summary>createAppClipDefaultExperienceLoc</summary>

<div>

Creates a localization for a default App Clip experience.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppClipDefaultExperienceLocalizationCreateRequest</code> | Yes | The localization to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppClipDefaultExperienceLocalizationResponse|error`

**Sample code:**

```ballerina
appstore:AppClipDefaultExperienceLocalizationCreateRequest payload = {
    data: {
        'type: "appClipDefaultExperienceLocalizations",
        attributes: {locale: "en-US", subtitle: "Tap to open"},
        relationships: {appClipDefaultExperience: {data: {id: "acde123", 'type: "appClipDefaultExperiences"}}}
    }
};
appstore:AppClipDefaultExperienceLocalizationResponse result = check client->createAppClipDefaultExperienceLoc(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "acdel123",
    "type": "appClipDefaultExperienceLocalizations",
    "attributes": {"locale": "en-US", "subtitle": "Tap to open"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperienceLocalizations/acdel123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperienceLocalizations/acdel123"}
}
```

</div>
</details>

<details>
<summary>getAppClipDefaultExperienceLoc</summary>

<div>

Retrieves a specific default App Clip experience localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested localization |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppClipDefaultExperienceLocQueries</code> | No | Query parameters |

**Returns:** `AppClipDefaultExperienceLocalizationResponse|error`

**Sample code:**

```ballerina
appstore:AppClipDefaultExperienceLocalizationResponse result = check client->getAppClipDefaultExperienceLoc("acdel123");
```

**Sample response:**

```json
{
  "data": {
    "id": "acdel123",
    "type": "appClipDefaultExperienceLocalizations",
    "attributes": {"locale": "en-US", "subtitle": "Tap to open"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperienceLocalizations/acdel123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperienceLocalizations/acdel123"}
}
```

</div>
</details>

<details>
<summary>deleteAppClipDefaultExperienceLoc</summary>

<div>

Deletes a specific default App Clip experience localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the localization to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAppClipDefaultExperienceLoc("acdel123");
```

</div>
</details>

<details>
<summary>updateAppClipDefaultExperienceLoc</summary>

<div>

Updates a specific default App Clip experience localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the localization to update |
| `payload` | <code>AppClipDefaultExperienceLocalizationUpdateRequest</code> | Yes | The updated localization data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppClipDefaultExperienceLocalizationResponse|error`

**Sample code:**

```ballerina
appstore:AppClipDefaultExperienceLocalizationUpdateRequest payload = {
    data: {'type: "appClipDefaultExperienceLocalizations", id: "acdel123", attributes: {subtitle: "Open in app"}}
};
appstore:AppClipDefaultExperienceLocalizationResponse result = check client->updateAppClipDefaultExperienceLoc("acdel123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "acdel123",
    "type": "appClipDefaultExperienceLocalizations",
    "attributes": {"locale": "en-US", "subtitle": "Open in app"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperienceLocalizations/acdel123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperienceLocalizations/acdel123"}
}
```

</div>
</details>

<details>
<summary>createAppClipHeaderImage</summary>

<div>

Creates a header image for a default App Clip experience localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppClipHeaderImageCreateRequest</code> | Yes | The header image to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppClipHeaderImageResponse|error`

**Sample code:**

```ballerina
appstore:AppClipHeaderImageCreateRequest payload = {
    data: {
        'type: "appClipHeaderImages",
        attributes: {fileName: "header.png", fileSize: 102400},
        relationships: {appClipDefaultExperienceLocalization: {data: {id: "acdel123", 'type: "appClipDefaultExperienceLocalizations"}}}
    }
};
appstore:AppClipHeaderImageResponse result = check client->createAppClipHeaderImage(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "achi123",
    "type": "appClipHeaderImages",
    "attributes": {"fileName": "header.png", "fileSize": 102400, "uploadOperations": [], "assetDeliveryState": {"state": "AWAITING_UPLOAD"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipHeaderImages/achi123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipHeaderImages/achi123"}
}
```

</div>
</details>

<details>
<summary>getAppClipHeaderImage</summary>

<div>

Retrieves a specific App Clip header image.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested header image |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppClipHeaderImageQueries</code> | No | Query parameters |

**Returns:** `AppClipHeaderImageResponse|error`

**Sample code:**

```ballerina
appstore:AppClipHeaderImageResponse result = check client->getAppClipHeaderImage("achi123");
```

**Sample response:**

```json
{
  "data": {
    "id": "achi123",
    "type": "appClipHeaderImages",
    "attributes": {"fileName": "header.png", "assetDeliveryState": {"state": "COMPLETE"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipHeaderImages/achi123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipHeaderImages/achi123"}
}
```

</div>
</details>

<details>
<summary>deleteAppClipHeaderImage</summary>

<div>

Deletes a specific App Clip header image.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the header image to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAppClipHeaderImage("achi123");
```

</div>
</details>

<details>
<summary>updateAppClipHeaderImage</summary>

<div>

Updates a specific App Clip header image.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the header image to update |
| `payload` | <code>AppClipHeaderImageUpdateRequest</code> | Yes | The updated header image data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppClipHeaderImageResponse|error`

**Sample code:**

```ballerina
appstore:AppClipHeaderImageUpdateRequest payload = {
    data: {'type: "appClipHeaderImages", id: "achi123", attributes: {uploaded: true}}
};
appstore:AppClipHeaderImageResponse result = check client->updateAppClipHeaderImage("achi123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "achi123",
    "type": "appClipHeaderImages",
    "attributes": {"fileName": "header.png", "assetDeliveryState": {"state": "COMPLETE"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipHeaderImages/achi123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appClipHeaderImages/achi123"}
}
```

</div>
</details>

#### App Custom Product Pages

<details>
<summary>createAppCustomProductPage</summary>

<div>

Creates a custom product page for an app.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppCustomProductPageCreateRequest</code> | Yes | The custom product page to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppCustomProductPageResponse|error`

**Sample code:**

```ballerina
appstore:AppCustomProductPageCreateRequest payload = {
    data: {
        'type: "appCustomProductPages",
        attributes: {name: "Holiday Campaign"},
        relationships: {app: {data: {id: "123456789", 'type: "apps"}}}
    }
};
appstore:AppCustomProductPageResponse result = check client->createAppCustomProductPage(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "cpp123",
    "type": "appCustomProductPages",
    "attributes": {"name": "Holiday Campaign", "url": "https://apps.apple.com/app/id123456789", "visible": false},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPages/cpp123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPages/cpp123"}
}
```

</div>
</details>

<details>
<summary>getAppCustomProductPage</summary>

<div>

Retrieves a specific custom product page.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested custom product page |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppCustomProductPageQueries</code> | No | Query parameters |

**Returns:** `AppCustomProductPageResponse|error`

**Sample code:**

```ballerina
appstore:AppCustomProductPageResponse result = check client->getAppCustomProductPage("cpp123");
```

**Sample response:**

```json
{
  "data": {
    "id": "cpp123",
    "type": "appCustomProductPages",
    "attributes": {"name": "Holiday Campaign", "visible": true},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPages/cpp123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPages/cpp123"}
}
```

</div>
</details>

<details>
<summary>deleteAppCustomProductPage</summary>

<div>

Deletes a specific custom product page.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the custom product page to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAppCustomProductPage("cpp123");
```

</div>
</details>

<details>
<summary>updateAppCustomProductPage</summary>

<div>

Updates a specific custom product page.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the custom product page to update |
| `payload` | <code>AppCustomProductPageUpdateRequest</code> | Yes | The updated custom product page data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppCustomProductPageResponse|error`

**Sample code:**

```ballerina
appstore:AppCustomProductPageUpdateRequest payload = {
    data: {'type: "appCustomProductPages", id: "cpp123", attributes: {visible: true}}
};
appstore:AppCustomProductPageResponse result = check client->updateAppCustomProductPage("cpp123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "cpp123",
    "type": "appCustomProductPages",
    "attributes": {"name": "Holiday Campaign", "visible": true},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPages/cpp123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPages/cpp123"}
}
```

</div>
</details>

<details>
<summary>createAppCustomProductPageVersion</summary>

<div>

Creates a new version of a custom product page.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppCustomProductPageVersionCreateRequest</code> | Yes | The custom product page version to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppCustomProductPageVersionResponse|error`

**Sample code:**

```ballerina
appstore:AppCustomProductPageVersionCreateRequest payload = {
    data: {
        'type: "appCustomProductPageVersions",
        attributes: {},
        relationships: {appCustomProductPage: {data: {id: "cpp123", 'type: "appCustomProductPages"}}}
    }
};
appstore:AppCustomProductPageVersionResponse result = check client->createAppCustomProductPageVersion(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "cppv123",
    "type": "appCustomProductPageVersions",
    "attributes": {"state": "PREPARE_FOR_SUBMISSION"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageVersions/cppv123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageVersions/cppv123"}
}
```

</div>
</details>

<details>
<summary>getAppCustomProductPageVersion</summary>

<div>

Retrieves a specific version of a custom product page.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested custom product page version |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppCustomProductPageVersionQueries</code> | No | Query parameters |

**Returns:** `AppCustomProductPageVersionResponse|error`

**Sample code:**

```ballerina
appstore:AppCustomProductPageVersionResponse result = check client->getAppCustomProductPageVersion("cppv123");
```

**Sample response:**

```json
{
  "data": {
    "id": "cppv123",
    "type": "appCustomProductPageVersions",
    "attributes": {"state": "READY_FOR_REVIEW"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageVersions/cppv123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageVersions/cppv123"}
}
```

</div>
</details>

<details>
<summary>updateAppCustomProductPageVersion</summary>

<div>

Updates a specific version of a custom product page.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the version to update |
| `payload` | <code>AppCustomProductPageVersionUpdateRequest</code> | Yes | The updated version data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppCustomProductPageVersionResponse|error`

**Sample code:**

```ballerina
appstore:AppCustomProductPageVersionUpdateRequest payload = {
    data: {'type: "appCustomProductPageVersions", id: "cppv123", attributes: {state: "READY_FOR_REVIEW"}}
};
appstore:AppCustomProductPageVersionResponse result = check client->updateAppCustomProductPageVersion("cppv123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "cppv123",
    "type": "appCustomProductPageVersions",
    "attributes": {"state": "READY_FOR_REVIEW"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageVersions/cppv123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageVersions/cppv123"}
}
```

</div>
</details>

<details>
<summary>createAppCustomProductPageLoc</summary>

<div>

Creates a localization for a custom product page version.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppCustomProductPageLocalizationCreateRequest</code> | Yes | The localization to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppCustomProductPageLocalizationResponse|error`

**Sample code:**

```ballerina
appstore:AppCustomProductPageLocalizationCreateRequest payload = {
    data: {
        'type: "appCustomProductPageLocalizations",
        attributes: {locale: "en-US", promotionalText: "Limited time offer!"},
        relationships: {appCustomProductPageVersion: {data: {id: "cppv123", 'type: "appCustomProductPageVersions"}}}
    }
};
appstore:AppCustomProductPageLocalizationResponse result = check client->createAppCustomProductPageLoc(payload);
```

**Sample response:**

```
```json
{
  "data": {
    "id": "cppl123",
    "type": "appCustomProductPageLocalizations",
    "attributes": {"locale": "en-US", "promotionalText": "Limited time offer!"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageLocalizations/cppl123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageLocalizations/cppl123"}
}
```

</div>
</details>

<details>
<summary>getAppCustomProductPageLocalization</summary>

<div>

Retrieves a specific custom product page localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested localization |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppCustomProductPageLocalizationQueries</code> | No | Query parameters |

**Returns:** `AppCustomProductPageLocalizationResponse|error`

**Sample code:**

```ballerina
appstore:AppCustomProductPageLocalizationResponse result = check client->getAppCustomProductPageLocalization("cppl123");
```

**Sample response:**

```json
{
  "data": {
    "id": "cppl123",
    "type": "appCustomProductPageLocalizations",
    "attributes": {"locale": "en-US", "promotionalText": "Limited time offer!"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageLocalizations/cppl123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageLocalizations/cppl123"}
}
```

</div>
</details>

<details>
<summary>deleteAppCustomProductPageLoc</summary>

<div>

Deletes a specific custom product page localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the localization to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAppCustomProductPageLoc("cppl123");
```

</div>
</details>

<details>
<summary>updateAppCustomProductPageLoc</summary>

<div>

Updates a specific custom product page localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the localization to update |
| `payload` | <code>AppCustomProductPageLocalizationUpdateRequest</code> | Yes | The updated localization data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppCustomProductPageLocalizationResponse|error`

**Sample code:**

```ballerina
appstore:AppCustomProductPageLocalizationUpdateRequest payload = {
    data: {'type: "appCustomProductPageLocalizations", id: "cppl123", attributes: {promotionalText: "New year sale!"}}
};
appstore:AppCustomProductPageLocalizationResponse result = check client->updateAppCustomProductPageLoc("cppl123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "cppl123",
    "type": "appCustomProductPageLocalizations",
    "attributes": {"locale": "en-US", "promotionalText": "New year sale!"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageLocalizations/cppl123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageLocalizations/cppl123"}
}
```

</div>
</details>

#### App Events

<details>
<summary>createAppEvent</summary>

<div>

Creates an in-app event for an app.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppEventCreateRequest</code> | Yes | The app event to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppEventResponse|error`

**Sample code:**

```ballerina
appstore:AppEventCreateRequest payload = {
    data: {
        'type: "appEvents",
        attributes: {referenceName: "spring-sale", badge: "SALE", eventState: "DRAFT", primaryLocale: "en-US"},
        relationships: {app: {data: {id: "123456789", 'type: "apps"}}}
    }
};
appstore:AppEventResponse result = check client->createAppEvent(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "ae123",
    "type": "appEvents",
    "attributes": {"referenceName": "spring-sale", "badge": "SALE", "eventState": "DRAFT"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEvents/ae123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEvents/ae123"}
}
```

</div>
</details>

<details>
<summary>getAppEvent</summary>

<div>

Retrieves a specific in-app event.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app event |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppEventQueries</code> | No | Query parameters |

**Returns:** `AppEventResponse|error`

**Sample code:**

```ballerina
appstore:AppEventResponse result = check client->getAppEvent("ae123");
```

**Sample response:**

```json
{
  "data": {
    "id": "ae123",
    "type": "appEvents",
    "attributes": {"referenceName": "spring-sale", "badge": "SALE", "eventState": "PUBLISHED"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEvents/ae123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEvents/ae123"}
}
```

</div>
</details>

<details>
<summary>deleteAppEvent</summary>

<div>

Deletes a specific in-app event.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the app event to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAppEvent("ae123");
```

</div>
</details>

<details>
<summary>updateAppEvent</summary>

<div>

Updates a specific in-app event.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the app event to update |
| `payload` | <code>AppEventUpdateRequest</code> | Yes | The updated app event data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppEventResponse|error`

**Sample code:**

```ballerina
appstore:AppEventUpdateRequest payload = {
    data: {'type: "appEvents", id: "ae123", attributes: {eventState: "READY_FOR_REVIEW"}}
};
appstore:AppEventResponse result = check client->updateAppEvent("ae123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "ae123",
    "type": "appEvents",
    "attributes": {"referenceName": "spring-sale", "eventState": "READY_FOR_REVIEW"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEvents/ae123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEvents/ae123"}
}
```

</div>
</details>

<details>
<summary>createAppEventLocalization</summary>

<div>

Creates a localization for an in-app event.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppEventLocalizationCreateRequest</code> | Yes | The event localization to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppEventLocalizationResponse|error`

**Sample code:**

```ballerina
appstore:AppEventLocalizationCreateRequest payload = {
    data: {
        'type: "appEventLocalizations",
        attributes: {locale: "en-US", name: "Spring Sale", shortDescription: "Save up to 50%"},
        relationships: {appEvent: {data: {id: "ae123", 'type: "appEvents"}}}
    }
};
appstore:AppEventLocalizationResponse result = check client->createAppEventLocalization(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "ael123",
    "type": "appEventLocalizations",
    "attributes": {"locale": "en-US", "name": "Spring Sale", "shortDescription": "Save up to 50%"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEventLocalizations/ael123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEventLocalizations/ael123"}
}
```

</div>
</details>

<details>
<summary>getAppEventLocalization</summary>

<div>

Retrieves a specific in-app event localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested event localization |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppEventLocalizationQueries</code> | No | Query parameters |

**Returns:** `AppEventLocalizationResponse|error`

**Sample code:**

```ballerina
appstore:AppEventLocalizationResponse result = check client->getAppEventLocalization("ael123");
```

**Sample response:**

```json
{
  "data": {
    "id": "ael123",
    "type": "appEventLocalizations",
    "attributes": {"locale": "en-US", "name": "Spring Sale", "shortDescription": "Save up to 50%"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEventLocalizations/ael123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEventLocalizations/ael123"}
}
```

</div>
</details>

<details>
<summary>deleteAppEventLocalization</summary>

<div>

Deletes a specific in-app event localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the event localization to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAppEventLocalization("ael123");
```

</div>
</details>

<details>
<summary>updateAppEventLocalization</summary>

<div>

Updates a specific in-app event localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the event localization to update |
| `payload` | <code>AppEventLocalizationUpdateRequest</code> | Yes | The updated event localization data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppEventLocalizationResponse|error`

**Sample code:**

```ballerina
appstore:AppEventLocalizationUpdateRequest payload = {
    data: {'type: "appEventLocalizations", id: "ael123", attributes: {longDescription: "Full details about the sale."}}
};
appstore:AppEventLocalizationResponse result = check client->updateAppEventLocalization("ael123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "ael123",
    "type": "appEventLocalizations",
    "attributes": {"locale": "en-US", "name": "Spring Sale", "longDescription": "Full details about the sale."},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEventLocalizations/ael123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEventLocalizations/ael123"}
}
```

</div>
</details>

<details>
<summary>createAppEventScreenshot</summary>

<div>

Creates a screenshot for an in-app event localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppEventScreenshotCreateRequest</code> | Yes | The event screenshot to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppEventScreenshotResponse|error`

**Sample code:**

```ballerina
appstore:AppEventScreenshotCreateRequest payload = {
    data: {
        'type: "appEventScreenshots",
        attributes: {fileName: "screenshot.png", fileSize: 204800, imageAsset: {templateUrl: "", width: 1290, height: 2796, pixelWidth: 1290, pixelHeight: 2796}},
        relationships: {appEventLocalization: {data: {id: "ael123", 'type: "appEventLocalizations"}}}
    }
};
appstore:AppEventScreenshotResponse result = check client->createAppEventScreenshot(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "aes123",
    "type": "appEventScreenshots",
    "attributes": {"fileName": "screenshot.png", "fileSize": 204800, "assetDeliveryState": {"state": "AWAITING_UPLOAD"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEventScreenshots/aes123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEventScreenshots/aes123"}
}
```

</div>
</details>

<details>
<summary>getAppEventScreenshot</summary>

<div>

Retrieves a specific in-app event screenshot.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested event screenshot |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppEventScreenshotQueries</code> | No | Query parameters |

**Returns:** `AppEventScreenshotResponse|error`

**Sample code:**

```ballerina
appstore:AppEventScreenshotResponse result = check client->getAppEventScreenshot("aes123");
```

**Sample response:**

```json
{
  "data": {
    "id": "aes123",
    "type": "appEventScreenshots",
    "attributes": {"fileName": "screenshot.png", "assetDeliveryState": {"state": "COMPLETE"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEventScreenshots/aes123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEventScreenshots/aes123"}
}
```

</div>
</details>

<details>
<summary>deleteAppEventScreenshot</summary>

<div>

Deletes a specific in-app event screenshot.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the event screenshot to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAppEventScreenshot("aes123");
```

</div>
</details>

<details>
<summary>updateAppEventScreenshot</summary>

<div>

Updates a specific in-app event screenshot.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the event screenshot to update |
| `payload` | <code>AppEventScreenshotUpdateRequest</code> | Yes | The updated screenshot data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppEventScreenshotResponse|error`

**Sample code:**

```ballerina
appstore:AppEventScreenshotUpdateRequest payload = {
    data: {'type: "appEventScreenshots", id: "aes123", attributes: {uploaded: true}}
};
appstore:AppEventScreenshotResponse result = check client->updateAppEventScreenshot("aes123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "aes123",
    "type": "appEventScreenshots",
    "attributes": {"fileName": "screenshot.png", "assetDeliveryState": {"state": "COMPLETE"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEventScreenshots/aes123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEventScreenshots/aes123"}
}
```

</div>
</details>

<details>
<summary>createAppEventVideoClip</summary>

<div>

Creates a video clip for an in-app event localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppEventVideoClipCreateRequest</code> | Yes | The event video clip to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppEventVideoClipResponse|error`

**Sample code:**

```ballerina
appstore:AppEventVideoClipCreateRequest payload = {
    data: {
        'type: "appEventVideoClips",
        attributes: {fileName: "clip.mp4", fileSize: 5242880},
        relationships: {appEventLocalization: {data: {id: "ael123", 'type: "appEventLocalizations"}}}
    }
};
appstore:AppEventVideoClipResponse result = check client->createAppEventVideoClip(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "aevc123",
    "type": "appEventVideoClips",
    "attributes": {"fileName": "clip.mp4", "fileSize": 5242880, "assetDeliveryState": {"state": "AWAITING_UPLOAD"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEventVideoClips/aevc123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEventVideoClips/aevc123"}
}
```

</div>
</details>

<details>
<summary>getAppEventVideoClip</summary>

<div>

Retrieves a specific in-app event video clip.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested event video clip |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppEventVideoClipQueries</code> | No | Query parameters |

**Returns:** `AppEventVideoClipResponse|error`

**Sample code:**

```ballerina
appstore:AppEventVideoClipResponse result = check client->getAppEventVideoClip("aevc123");
```

**Sample response:**

```json
{
  "data": {
    "id": "aevc123",
    "type": "appEventVideoClips",
    "attributes": {"fileName": "clip.mp4", "assetDeliveryState": {"state": "COMPLETE"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEventVideoClips/aevc123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEventVideoClips/aevc123"}
}
```

</div>
</details>

<details>
<summary>deleteAppEventVideoClip</summary>

<div>

Deletes a specific in-app event video clip.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the video clip to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAppEventVideoClip("aevc123");
```

</div>
</details>

<details>
<summary>updateAppEventVideoClip</summary>

<div>

Updates a specific in-app event video clip.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the video clip to update |
| `payload` | <code>AppEventVideoClipUpdateRequest</code> | Yes | The updated video clip data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppEventVideoClipResponse|error`

**Sample code:**

```ballerina
appstore:AppEventVideoClipUpdateRequest payload = {
    data: {'type: "appEventVideoClips", id: "aevc123", attributes: {uploaded: true}}
};
appstore:AppEventVideoClipResponse result = check client->updateAppEventVideoClip("aevc123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "aevc123",
    "type": "appEventVideoClips",
    "attributes": {"fileName": "clip.mp4", "assetDeliveryState": {"state": "COMPLETE"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEventVideoClips/aevc123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEventVideoClips/aevc123"}
}
```

</div>
</details>

#### App Encryption Declarations

<details>
<summary>listAppEncryptionDeclarations</summary>

<div>

Retrieves a list of app encryption declarations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppEncryptionDeclarationsQueries</code> | No | Query parameters |

**Returns:** `AppEncryptionDeclarationsResponse|error`

**Sample code:**

```ballerina
appstore:AppEncryptionDeclarationsResponse result = check client->listAppEncryptionDeclarations();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "aed123",
      "type": "appEncryptionDeclarations",
      "attributes": {"usesEncryption": true, "exempt": false, "containsProprietaryCryptography": false},
      "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEncryptionDeclarations/aed123"}
    }
  ],
  "meta": {"paging": {"total": 1, "limit": 20}},
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEncryptionDeclarations"}
}
```

</div>
</details>

<details>
<summary>createAppEncryptionDeclaration</summary>

<div>

Creates an app encryption declaration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppEncryptionDeclarationCreateRequest</code> | Yes | The app encryption declaration to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppEncryptionDeclarationResponse|error`

**Sample code:**

```ballerina
appstore:AppEncryptionDeclarationCreateRequest payload = {
    data: {
        'type: "appEncryptionDeclarations",
        attributes: {usesEncryption: true, exempt: false, containsProprietaryCryptography: false},
        relationships: {app: {data: {id: "123456789", 'type: "apps"}}}
    }
};
appstore:AppEncryptionDeclarationResponse result = check client->createAppEncryptionDeclaration(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "aed123",
    "type": "appEncryptionDeclarations",
    "attributes": {"usesEncryption": true, "exempt": false, "containsProprietaryCryptography": false},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEncryptionDeclarations/aed123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEncryptionDeclarations/aed123"}
}
```

</div>
</details>

<details>
<summary>getAppEncryptionDeclaration</summary>

<div>

Retrieves a specific app encryption declaration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested encryption declaration |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppEncryptionDeclarationQueries</code> | No | Query parameters |

**Returns:** `AppEncryptionDeclarationResponse|error`

**Sample code:**

```ballerina
appstore:AppEncryptionDeclarationResponse result = check client->getAppEncryptionDeclaration("aed123");
```

**Sample response:**

```json
{
  "data": {
    "id": "aed123",
    "type": "appEncryptionDeclarations",
    "attributes": {"usesEncryption": true, "exempt": false},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEncryptionDeclarations/aed123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEncryptionDeclarations/aed123"}
}
```

</div>
</details>

<details>
<summary>createAppEncryptionDeclDocument</summary>

<div>

Creates an encryption declaration document for an app encryption declaration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppEncryptionDeclarationDocumentCreateRequest</code> | Yes | The document to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppEncryptionDeclarationDocumentResponse|error`

**Sample code:**

```ballerina
appstore:AppEncryptionDeclarationDocumentCreateRequest payload = {
    data: {
        'type: "appEncryptionDeclarationDocuments",
        attributes: {fileName: "encryption.pdf", fileSize: 51200},
        relationships: {appEncryptionDeclaration: {data: {id: "aed123", 'type: "appEncryptionDeclarations"}}}
    }
};
appstore:AppEncryptionDeclarationDocumentResponse result = check client->createAppEncryptionDeclDocument(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "aedd123",
    "type": "appEncryptionDeclarationDocuments",
    "attributes": {"fileName": "encryption.pdf", "fileSize": 51200, "assetDeliveryState": {"state": "AWAITING_UPLOAD"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEncryptionDeclarationDocuments/aedd123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEncryptionDeclarationDocuments/aedd123"}
}
```

</div>
</details>

<details>
<summary>getAppEncryptionDeclarationDocument</summary>

<div>

Retrieves a specific app encryption declaration document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested document |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppEncryptionDeclarationDocumentQueries</code> | No | Query parameters |

**Returns:** `AppEncryptionDeclarationDocumentResponse|error`

**Sample code:**

```ballerina
appstore:AppEncryptionDeclarationDocumentResponse result = check client->getAppEncryptionDeclarationDocument("aedd123");
```

**Sample response:**

```json
{
  "data": {
    "id": "aedd123",
    "type": "appEncryptionDeclarationDocuments",
    "attributes": {"fileName": "encryption.pdf", "assetDeliveryState": {"state": "COMPLETE"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEncryptionDeclarationDocuments/aedd123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEncryptionDeclarationDocuments/aedd123"}
}
```

</div>
</details>

<details>
<summary>updateAppEncryptionDeclDocument</summary>

<div>

Updates a specific app encryption declaration document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the document to update |
| `payload` | <code>AppEncryptionDeclarationDocumentUpdateRequest</code> | Yes | The updated document data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppEncryptionDeclarationDocumentResponse|error`

**Sample code:**

```ballerina
appstore:AppEncryptionDeclarationDocumentUpdateRequest payload = {
    data: {'type: "appEncryptionDeclarationDocuments", id: "aedd123", attributes: {uploaded: true}}
};
appstore:AppEncryptionDeclarationDocumentResponse result = check client->updateAppEncryptionDeclDocument("aedd123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "aedd123",
    "type": "appEncryptionDeclarationDocuments",
    "attributes": {"fileName": "encryption.pdf", "assetDeliveryState": {"state": "COMPLETE"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEncryptionDeclarationDocuments/aedd123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appEncryptionDeclarationDocuments/aedd123"}
}
```

</div>
</details>

#### App Media (Previews and Screenshots)

<details>
<summary>createAppPreviewSet</summary>

<div>

Creates a preview set that groups app previews for a specific screen size and locale.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppPreviewSetCreateRequest</code> | Yes | The app preview set to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppPreviewSetResponse|error`

**Sample code:**

```ballerina
appstore:AppPreviewSetCreateRequest payload = {
    data: {
        'type: "appPreviewSets",
        attributes: {previewType: "IPHONE_67"},
        relationships: {appStoreVersionLocalization: {data: {id: "verl123", 'type: "appStoreVersionLocalizations"}}}
    }
};
appstore:AppPreviewSetResponse result = check client->createAppPreviewSet(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "aps123",
    "type": "appPreviewSets",
    "attributes": {"previewType": "IPHONE_67"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appPreviewSets/aps123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appPreviewSets/aps123"}
}
```

</div>
</details>

<details>
<summary>getAppPreviewSet</summary>

<div>

Retrieves a specific app preview set.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested preview set |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppPreviewSetQueries</code> | No | Query parameters |

**Returns:** `AppPreviewSetResponse|error`

**Sample code:**

```ballerina
appstore:AppPreviewSetResponse result = check client->getAppPreviewSet("aps123");
```

**Sample response:**

```json
{
  "data": {
    "id": "aps123",
    "type": "appPreviewSets",
    "attributes": {"previewType": "IPHONE_67"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appPreviewSets/aps123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appPreviewSets/aps123"}
}
```

</div>
</details>

<details>
<summary>deleteAppPreviewSet</summary>

<div>

Deletes a specific app preview set.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the preview set to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAppPreviewSet("aps123");
```

</div>
</details>

<details>
<summary>createAppPreview</summary>

<div>

Creates an app preview within a preview set.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppPreviewCreateRequest</code> | Yes | The app preview to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppPreviewResponse|error`

**Sample code:**

```ballerina
appstore:AppPreviewCreateRequest payload = {
    data: {
        'type: "appPreviews",
        attributes: {fileName: "preview.mp4", fileSize: 10485760},
        relationships: {appPreviewSet: {data: {id: "aps123", 'type: "appPreviewSets"}}}
    }
};
appstore:AppPreviewResponse result = check client->createAppPreview(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "ap123",
    "type": "appPreviews",
    "attributes": {"fileName": "preview.mp4", "fileSize": 10485760, "assetDeliveryState": {"state": "AWAITING_UPLOAD"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appPreviews/ap123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appPreviews/ap123"}
}
```

</div>
</details>

<details>
<summary>getAppPreview</summary>

<div>

Retrieves a specific app preview.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app preview |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppPreviewQueries</code> | No | Query parameters |

**Returns:** `AppPreviewResponse|error`

**Sample code:**

```ballerina
appstore:AppPreviewResponse result = check client->getAppPreview("ap123");
```

**Sample response:**

```json
{
  "data": {
    "id": "ap123",
    "type": "appPreviews",
    "attributes": {"fileName": "preview.mp4", "assetDeliveryState": {"state": "COMPLETE"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appPreviews/ap123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appPreviews/ap123"}
}
```

</div>
</details>

<details>
<summary>deleteAppPreview</summary>

<div>

Deletes a specific app preview.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the app preview to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAppPreview("ap123");
```

</div>
</details>

<details>
<summary>updateAppPreview</summary>

<div>

Updates a specific app preview.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the app preview to update |
| `payload` | <code>AppPreviewUpdateRequest</code> | Yes | The updated app preview data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppPreviewResponse|error`

**Sample code:**

```ballerina
appstore:AppPreviewUpdateRequest payload = {
    data: {'type: "appPreviews", id: "ap123", attributes: {uploaded: true, previewFrameTimeCode: "00:00:03"}}
};
appstore:AppPreviewResponse result = check client->updateAppPreview("ap123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "ap123",
    "type": "appPreviews",
    "attributes": {"fileName": "preview.mp4", "previewFrameTimeCode": "00:00:03", "assetDeliveryState": {"state": "COMPLETE"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appPreviews/ap123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appPreviews/ap123"}
}
```

</div>
</details>

<details>
<summary>createAppScreenshotSet</summary>

<div>

Creates a screenshot set that groups screenshots for a specific screen size and locale.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppScreenshotSetCreateRequest</code> | Yes | The screenshot set to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppScreenshotSetResponse|error`

**Sample code:**

```ballerina
appstore:AppScreenshotSetCreateRequest payload = {
    data: {
        'type: "appScreenshotSets",
        attributes: {screenshotDisplayType: "APP_IPHONE_67"},
        relationships: {appStoreVersionLocalization: {data: {id: "verl123", 'type: "appStoreVersionLocalizations"}}}
    }
};
appstore:AppScreenshotSetResponse result = check client->createAppScreenshotSet(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "ass123",
    "type": "appScreenshotSets",
    "attributes": {"screenshotDisplayType": "APP_IPHONE_67"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appScreenshotSets/ass123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appScreenshotSets/ass123"}
}
```

</div>
</details>

<details>
<summary>getAppScreenshotSet</summary>

<div>

Retrieves a specific screenshot set.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested screenshot set |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppScreenshotSetQueries</code> | No | Query parameters |

**Returns:** `AppScreenshotSetResponse|error`

**Sample code:**

```ballerina
appstore:AppScreenshotSetResponse result = check client->getAppScreenshotSet("ass123");
```

**Sample response:**

```json
{
  "data": {
    "id": "ass123",
    "type": "appScreenshotSets",
    "attributes": {"screenshotDisplayType": "APP_IPHONE_67"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appScreenshotSets/ass123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appScreenshotSets/ass123"}
}
```

</div>
</details>

<details>
<summary>deleteAppScreenshotSet</summary>

<div>

Deletes a specific screenshot set.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the screenshot set to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAppScreenshotSet("ass123");
```

</div>
</details>

<details>
<summary>createAppScreenshot</summary>

<div>

Creates an app screenshot within a screenshot set.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppScreenshotCreateRequest</code> | Yes | The app screenshot to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppScreenshotResponse|error`

**Sample code:**

```ballerina
appstore:AppScreenshotCreateRequest payload = {
    data: {
        'type: "appScreenshots",
        attributes: {fileName: "screen1.png", fileSize: 512000},
        relationships: {appScreenshotSet: {data: {id: "ass123", 'type: "appScreenshotSets"}}}
    }
};
appstore:AppScreenshotResponse result = check client->createAppScreenshot(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "ascr123",
    "type": "appScreenshots",
    "attributes": {"fileName": "screen1.png", "fileSize": 512000, "assetDeliveryState": {"state": "AWAITING_UPLOAD"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appScreenshots/ascr123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appScreenshots/ascr123"}
}
```

</div>
</details>

<details>
<summary>getAppScreenshot</summary>

<div>

Retrieves a specific app screenshot.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested screenshot |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppScreenshotQueries</code> | No | Query parameters |

**Returns:** `AppScreenshotResponse|error`

**Sample code:**

```ballerina
appstore:AppScreenshotResponse result = check client->getAppScreenshot("ascr123");
```

**Sample response:**

```json
{
  "data": {
    "id": "ascr123",
    "type": "appScreenshots",
    "attributes": {"fileName": "screen1.png", "assetDeliveryState": {"state": "COMPLETE"}, "imageAsset": {"width": 1290, "height": 2796}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appScreenshots/ascr123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appScreenshots/ascr123"}
}
```

</div>
</details>

<details>
<summary>deleteAppScreenshot</summary>

<div>

Deletes a specific app screenshot.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the screenshot to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAppScreenshot("ascr123");
```

</div>
</details>

<details>
<summary>updateAppScreenshot</summary>

<div>

Updates a specific app screenshot.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the screenshot to update |
| `payload` | <code>AppScreenshotUpdateRequest</code> | Yes | The updated screenshot data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppScreenshotResponse|error`

**Sample code:**

```ballerina
appstore:AppScreenshotUpdateRequest payload = {
    data: {'type: "appScreenshots", id: "ascr123", attributes: {uploaded: true}}
};
appstore:AppScreenshotResponse result = check client->updateAppScreenshot("ascr123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "ascr123",
    "type": "appScreenshots",
    "attributes": {"fileName": "screen1.png", "assetDeliveryState": {"state": "COMPLETE"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appScreenshots/ascr123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appScreenshots/ascr123"}
}
```

</div>
</details>

#### App Pricing and Availability

<details>
<summary>createAppAvailabilityV2</summary>

<div>

Creates an app availability record specifying where an app is available for purchase.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppAvailabilityV2CreateRequest</code> | Yes | The availability record to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppAvailabilityV2Response|error`

**Sample code:**

```ballerina
appstore:AppAvailabilityV2CreateRequest payload = {
    data: {
        'type: "appAvailabilities",
        attributes: {availableInNewTerritories: true},
        relationships: {app: {data: {id: "123456789", 'type: "apps"}}}
    }
};
appstore:AppAvailabilityV2Response result = check client->createAppAvailabilityV2(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "avail123",
    "type": "appAvailabilities",
    "attributes": {"availableInNewTerritories": true},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAvailabilities/avail123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAvailabilities/avail123"}
}
```

</div>
</details>

<details>
<summary>getAppAvailabilityV2</summary>

<div>

Retrieves the availability record for a specific app.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested availability record |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppAvailabilityV2Queries</code> | No | Query parameters |

**Returns:** `AppAvailabilityV2Response|error`

**Sample code:**

```ballerina
appstore:AppAvailabilityV2Response result = check client->getAppAvailabilityV2("avail123");
```

**Sample response:**

```json
{
  "data": {
    "id": "avail123",
    "type": "appAvailabilities",
    "attributes": {"availableInNewTerritories": true},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAvailabilities/avail123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAvailabilities/avail123"}
}
```

</div>
</details>

<details>
<summary>getAppPricePointV3</summary>

<div>

Retrieves a specific app price point.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested price point |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppPricePointV3Queries</code> | No | Query parameters |

**Returns:** `AppPricePointV3Response|error`

**Sample code:**

```ballerina
appstore:AppPricePointV3Response result = check client->getAppPricePointV3("pp123");
```

**Sample response:**

```json
{
  "data": {
    "id": "pp123",
    "type": "appPricePoints",
    "attributes": {"customerPrice": "0.99", "proceeds": "0.70"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appPricePoints/pp123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appPricePoints/pp123"}
}
```

</div>
</details>

<details>
<summary>createAppPriceSchedule</summary>

<div>

Creates a price schedule for an app.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppPriceScheduleCreateRequest</code> | Yes | The price schedule to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppPriceScheduleResponse|error`

**Sample code:**

```ballerina
appstore:AppPriceScheduleCreateRequest payload = {
    data: {
        'type: "appPriceSchedules",
        relationships: {
            app: {data: {id: "123456789", 'type: "apps"}},
            baseTerritory: {data: {id: "USA", 'type: "territories"}}
        }
    }
};
appstore:AppPriceScheduleResponse result = check client->createAppPriceSchedule(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "ps123",
    "type": "appPriceSchedules",
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appPriceSchedules/ps123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appPriceSchedules/ps123"}
}
```

</div>
</details>

<details>
<summary>getAppPriceSchedule</summary>

<div>

Retrieves a specific app price schedule.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested price schedule |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppPriceScheduleQueries</code> | No | Query parameters |

**Returns:** `AppPriceScheduleResponse|error`

**Sample code:**

```ballerina
appstore:AppPriceScheduleResponse result = check client->getAppPriceSchedule("ps123");
```

**Sample response:**

```json
{
  "data": {
    "id": "ps123",
    "type": "appPriceSchedules",
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appPriceSchedules/ps123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appPriceSchedules/ps123"}
}
```

</div>
</details>

<details>
<summary>updateAppTag</summary>

<div>

Updates an app tag's territory relationships.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the app tag to update |
| `payload` | <code>AppTagUpdateRequest</code> | Yes | The updated app tag data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppTagResponse|error`

**Sample code:**

```ballerina
appstore:AppTagUpdateRequest payload = {
    data: {'type: "appTags", id: "tag123", attributes: {}}
};
appstore:AppTagResponse result = check client->updateAppTag("tag123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "tag123",
    "type": "appTags",
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appTags/tag123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appTags/tag123"}
}
```

</div>
</details>

#### App Asset Library

<details>
<summary>getAppAssetLibrary</summary>

<div>

Retrieves the asset library for a specific app.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app asset library |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppAssetLibraryQueries</code> | No | Query parameters |

**Returns:** `AppAssetLibraryResponse|error`

**Sample code:**

```ballerina
appstore:AppAssetLibraryResponse result = check client->getAppAssetLibrary("aal123");
```

**Sample response:**

```json
{
  "data": {
    "id": "aal123",
    "type": "appAssetLibraries",
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraries/aal123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraries/aal123"}
}
```

</div>
</details>

<details>
<summary>createAppAssetLibraryImage</summary>

<div>

Creates an image asset in an app's asset library.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppAssetLibraryImageCreateRequest</code> | Yes | The image to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppAssetLibraryImageResponse|error`

**Sample code:**

```ballerina
appstore:AppAssetLibraryImageCreateRequest payload = {
    data: {
        'type: "appAssetLibraryImages",
        attributes: {fileName: "hero.png", fileSize: 204800},
        relationships: {appAssetLibrary: {data: {id: "aal123", 'type: "appAssetLibraries"}}}
    }
};
appstore:AppAssetLibraryImageResponse result = check client->createAppAssetLibraryImage(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "aali123",
    "type": "appAssetLibraryImages",
    "attributes": {"fileName": "hero.png", "assetDeliveryState": {"state": "AWAITING_UPLOAD"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryImages/aali123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryImages/aali123"}
}
```

</div>
</details>

<details>
<summary>getAppAssetLibraryImage</summary>

<div>

Retrieves a specific app asset library image.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested image |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppAssetLibraryImageQueries</code> | No | Query parameters |

**Returns:** `AppAssetLibraryImageResponse|error`

**Sample code:**

```ballerina
appstore:AppAssetLibraryImageResponse result = check client->getAppAssetLibraryImage("aali123");
```

**Sample response:**

```json
{
  "data": {
    "id": "aali123",
    "type": "appAssetLibraryImages",
    "attributes": {"fileName": "hero.png", "assetDeliveryState": {"state": "COMPLETE"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryImages/aali123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryImages/aali123"}
}
```

</div>
</details>

<details>
<summary>deleteAppAssetLibraryImage</summary>

<div>

Deletes a specific app asset library image.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the image to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAppAssetLibraryImage("aali123");
```

</div>
</details>

<details>
<summary>updateAppAssetLibraryImage</summary>

<div>

Updates a specific app asset library image.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the image to update |
| `payload` | <code>AppAssetLibraryImageUpdateRequest</code> | Yes | The updated image data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppAssetLibraryImageResponse|error`

**Sample code:**

```ballerina
appstore:AppAssetLibraryImageUpdateRequest payload = {
    data: {'type: "appAssetLibraryImages", id: "aali123", attributes: {uploaded: true}}
};
appstore:AppAssetLibraryImageResponse result = check client->updateAppAssetLibraryImage("aali123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "aali123",
    "type": "appAssetLibraryImages",
    "attributes": {"fileName": "hero.png", "assetDeliveryState": {"state": "COMPLETE"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryImages/aali123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryImages/aali123"}
}
```

</div>
</details>

<details>
<summary>createAppAssetLibraryPlacement</summary>

<div>

Creates a placement for an app asset library image or video.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppAssetLibraryPlacementCreateRequest</code> | Yes | The placement to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppAssetLibraryPlacementResponse|error`

**Sample code:**

```ballerina
appstore:AppAssetLibraryPlacementCreateRequest payload = {
    data: {
        'type: "appAssetLibraryPlacements",
        attributes: {placementType: "PRODUCT_PAGE_HEADER"},
        relationships: {appAssetLibraryImage: {data: {id: "aali123", 'type: "appAssetLibraryImages"}}}
    }
};
appstore:AppAssetLibraryPlacementResponse result = check client->createAppAssetLibraryPlacement(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "aalp123",
    "type": "appAssetLibraryPlacements",
    "attributes": {"placementType": "PRODUCT_PAGE_HEADER"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryPlacements/aalp123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryPlacements/aalp123"}
}
```

</div>
</details>

<details>
<summary>getAppAssetLibraryPlacement</summary>

<div>

Retrieves a specific app asset library placement.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested placement |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppAssetLibraryPlacementQueries</code> | No | Query parameters |

**Returns:** `AppAssetLibraryPlacementResponse|error`

**Sample code:**

```ballerina
appstore:AppAssetLibraryPlacementResponse result = check client->getAppAssetLibraryPlacement("aalp123");
```

**Sample response:**

```json
{
  "data": {
    "id": "aalp123",
    "type": "appAssetLibraryPlacements",
    "attributes": {"placementType": "PRODUCT_PAGE_HEADER"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryPlacements/aalp123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryPlacements/aalp123"}
}
```

</div>
</details>

<details>
<summary>deleteAppAssetLibraryPlacement</summary>

<div>

Deletes a specific app asset library placement.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the placement to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAppAssetLibraryPlacement("aalp123");
```

</div>
</details>

<details>
<summary>createPlacementOrderingRequest</summary>

<div>

Creates a request to reorder placements in an app asset library.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppAssetLibraryPlacementOrderingRequestCreateRequest</code> | Yes | The ordering request to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>CreatePlacementOrderingRequestQueries</code> | No | Query parameters |

**Returns:** `AppAssetLibraryPlacementOrderingRequestResponse|error`

**Sample code:**

```ballerina
appstore:AppAssetLibraryPlacementOrderingRequestCreateRequest payload = {
    data: {
        'type: "appAssetLibraryPlacementOrderingRequests",
        relationships: {placements: {data: [{id: "aalp123", 'type: "appAssetLibraryPlacements"}]}}
    }
};
appstore:AppAssetLibraryPlacementOrderingRequestResponse result = check client->createPlacementOrderingRequest(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "aalor123",
    "type": "appAssetLibraryPlacementOrderingRequests",
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryPlacementOrderingRequests/aalor123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryPlacementOrderingRequests/aalor123"}
}
```

</div>
</details>

<details>
<summary>listAppAssetLibraryRefData</summary>

<div>

Retrieves a list of reference data entries for app asset libraries.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppAssetLibraryRefDataQueries</code> | No | Query parameters |

**Returns:** `AppAssetLibraryRefDataResponse|error`

**Sample code:**

```ballerina
appstore:AppAssetLibraryRefDataResponse result = check client->listAppAssetLibraryRefData();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "refdata123",
      "type": "appAssetLibraryRefData",
      "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryRefData/refdata123"}
    }
  ],
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryRefData"}
}
```

</div>
</details>

<details>
<summary>getAppAssetLibraryRefData</summary>

<div>

Retrieves a specific app asset library reference data entry.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested reference data entry |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppAssetLibraryRefDataQueries</code> | No | Query parameters |

**Returns:** `AppAssetLibraryRefDatumResponse|error`

**Sample code:**

```ballerina
appstore:AppAssetLibraryRefDatumResponse result = check client->getAppAssetLibraryRefData("refdata123");
```

**Sample response:**

```json
{
  "data": {
    "id": "refdata123",
    "type": "appAssetLibraryRefData",
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryRefData/refdata123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryRefData/refdata123"}
}
```

</div>
</details>

<details>
<summary>createAppAssetLibraryVideo</summary>

<div>

Creates a video asset in an app's asset library.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AppAssetLibraryVideoCreateRequest</code> | Yes | The video to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppAssetLibraryVideoResponse|error`

**Sample code:**

```ballerina
appstore:AppAssetLibraryVideoCreateRequest payload = {
    data: {
        'type: "appAssetLibraryVideos",
        attributes: {fileName: "promo.mp4", fileSize: 20971520},
        relationships: {appAssetLibrary: {data: {id: "aal123", 'type: "appAssetLibraries"}}}
    }
};
appstore:AppAssetLibraryVideoResponse result = check client->createAppAssetLibraryVideo(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "aalv123",
    "type": "appAssetLibraryVideos",
    "attributes": {"fileName": "promo.mp4", "assetDeliveryState": {"state": "AWAITING_UPLOAD"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryVideos/aalv123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryVideos/aalv123"}
}
```

</div>
</details>

<details>
<summary>getAppAssetLibraryVideo</summary>

<div>

Retrieves a specific app asset library video.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested video |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppAssetLibraryVideoQueries</code> | No | Query parameters |

**Returns:** `AppAssetLibraryVideoResponse|error`

**Sample code:**

```ballerina
appstore:AppAssetLibraryVideoResponse result = check client->getAppAssetLibraryVideo("aalv123");
```

**Sample response:**

```json
{
  "data": {
    "id": "aalv123",
    "type": "appAssetLibraryVideos",
    "attributes": {"fileName": "promo.mp4", "assetDeliveryState": {"state": "COMPLETE"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryVideos/aalv123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryVideos/aalv123"}
}
```

</div>
</details>

<details>
<summary>deleteAppAssetLibraryVideo</summary>

<div>

Deletes a specific app asset library video.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the video to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAppAssetLibraryVideo("aalv123");
```

</div>
</details>

<details>
<summary>updateAppAssetLibraryVideo</summary>

<div>

Updates a specific app asset library video.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the video to update |
| `payload` | <code>AppAssetLibraryVideoUpdateRequest</code> | Yes | The updated video data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppAssetLibraryVideoResponse|error`

**Sample code:**

```ballerina
appstore:AppAssetLibraryVideoUpdateRequest payload = {
    data: {'type: "appAssetLibraryVideos", id: "aalv123", attributes: {uploaded: true}}
};
appstore:AppAssetLibraryVideoResponse result = check client->updateAppAssetLibraryVideo("aalv123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "aalv123",
    "type": "appAssetLibraryVideos",
    "attributes": {"fileName": "promo.mp4", "assetDeliveryState": {"state": "COMPLETE"}},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryVideos/aalv123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryVideos/aalv123"}
}
```

</div>
</details>

#### TestFlight / Beta Testing

<details>
<summary>listBetaAppLocalizations</summary>

<div>

Retrieves a list of beta app localizations across all apps.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBetaAppLocalizationsQueries</code> | No | Query parameters |

**Returns:** `BetaAppLocalizationsResponse|error`

**Sample code:**

```ballerina
appstore:BetaAppLocalizationsResponse result = check client->listBetaAppLocalizations();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "bal123",
      "type": "betaAppLocalizations",
      "attributes": {"feedbackEmail": "beta@example.com", "marketingUrl": "https://example.com", "privacyPolicyUrl": "https://example.com/privacy", "tvOsPrivacyPolicy": null, "description": "Beta test description", "locale": "en-US"},
      "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaAppLocalizations/bal123"}
    }
  ],
  "meta": {"paging": {"total": 1, "limit": 20}},
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaAppLocalizations"}
}
```

</div>
</details>

<details>
<summary>createBetaAppLocalization</summary>

<div>

Creates a beta app localization for a specific app.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BetaAppLocalizationCreateRequest</code> | Yes | The beta app localization to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BetaAppLocalizationResponse|error`

**Sample code:**

```ballerina
appstore:BetaAppLocalizationCreateRequest payload = {
    data: {
        'type: "betaAppLocalizations",
        attributes: {locale: "en-US", feedbackEmail: "beta@example.com", description: "Beta test description"},
        relationships: {app: {data: {id: "123456789", 'type: "apps"}}}
    }
};
appstore:BetaAppLocalizationResponse result = check client->createBetaAppLocalization(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "bal123",
    "type": "betaAppLocalizations",
    "attributes": {"locale": "en-US", "feedbackEmail": "beta@example.com", "description": "Beta test description"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaAppLocalizations/bal123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaAppLocalizations/bal123"}
}
```

</div>
</details>

<details>
<summary>getBetaAppLocalization</summary>

<div>

Retrieves a specific beta app localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta app localization |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBetaAppLocalizationQueries</code> | No | Query parameters |

**Returns:** `BetaAppLocalizationResponse|error`

**Sample code:**

```ballerina
appstore:BetaAppLocalizationResponse result = check client->getBetaAppLocalization("bal123");
```

**Sample response:**

```json
{
  "data": {
    "id": "bal123",
    "type": "betaAppLocalizations",
    "attributes": {"locale": "en-US", "feedbackEmail": "beta@example.com", "description": "Beta test description"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaAppLocalizations/bal123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaAppLocalizations/bal123"}
}
```

</div>
</details>

<details>
<summary>deleteBetaAppLocalization</summary>

<div>

Deletes a specific beta app localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the beta app localization to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteBetaAppLocalization("bal123");
```

</div>
</details>

<details>
<summary>updateBetaAppLocalization</summary>

<div>

Updates a specific beta app localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the beta app localization to update |
| `payload` | <code>BetaAppLocalizationUpdateRequest</code> | Yes | The updated localization data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BetaAppLocalizationResponse|error`

**Sample code:**

```ballerina
appstore:BetaAppLocalizationUpdateRequest payload = {
    data: {'type: "betaAppLocalizations", id: "bal123", attributes: {feedbackEmail: "newfeedback@example.com"}}
};
appstore:BetaAppLocalizationResponse result = check client->updateBetaAppLocalization("bal123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "bal123",
    "type": "betaAppLocalizations",
    "attributes": {"locale": "en-US", "feedbackEmail": "newfeedback@example.com"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaAppLocalizations/bal123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaAppLocalizations/bal123"}
}
```

</div>
</details>

<details>
<summary>listBetaAppReviewDetails</summary>

<div>

Retrieves a list of beta app review details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBetaAppReviewDetailsQueries</code> | No | Query parameters |

**Returns:** `BetaAppReviewDetailsResponse|error`

**Sample code:**

```ballerina
appstore:BetaAppReviewDetailsResponse result = check client->listBetaAppReviewDetails();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "bard123",
      "type": "betaAppReviewDetails",
      "attributes": {"contactFirstName": "John", "contactLastName": "Doe", "demoAccountRequired": false},
      "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaAppReviewDetails/bard123"}
    }
  ],
  "meta": {"paging": {"total": 1, "limit": 20}},
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaAppReviewDetails"}
}
```

</div>
</details>

<details>
<summary>getBetaAppReviewDetail</summary>

<div>

Retrieves a specific beta app review detail.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested review detail |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBetaAppReviewDetailQueries</code> | No | Query parameters |

**Returns:** `BetaAppReviewDetailResponse|error`

**Sample code:**

```ballerina
appstore:BetaAppReviewDetailResponse result = check client->getBetaAppReviewDetail("bard123");
```

**Sample response:**

```json
{
  "data": {
    "id": "bard123",
    "type": "betaAppReviewDetails",
    "attributes": {"contactFirstName": "John", "contactLastName": "Doe", "demoAccountRequired": false},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaAppReviewDetails/bard123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaAppReviewDetails/bard123"}
}
```

</div>
</details>

<details>
<summary>updateBetaAppReviewDetail</summary>

<div>

Updates the beta review contact and demo information for an app.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the review detail to update |
| `payload` | <code>BetaAppReviewDetailUpdateRequest</code> | Yes | The updated review detail |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BetaAppReviewDetailResponse|error`

**Sample code:**

```ballerina
appstore:BetaAppReviewDetailUpdateRequest payload = {
    data: {'type: "betaAppReviewDetails", id: "bard123", attributes: {contactEmail: "review@example.com", demoAccountRequired: true, demoAccountName: "demo", demoAccountPassword: "pass123"}}
};
appstore:BetaAppReviewDetailResponse result = check client->updateBetaAppReviewDetail("bard123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "bard123",
    "type": "betaAppReviewDetails",
    "attributes": {"contactEmail": "review@example.com", "demoAccountRequired": true},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaAppReviewDetails/bard123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaAppReviewDetails/bard123"}
}
```

</div>
</details>

<details>
<summary>listBetaAppReviewSubmissions</summary>

<div>

Retrieves a list of beta app review submissions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBetaAppReviewSubmissionsQueries</code> | No | Query parameters |

**Returns:** `BetaAppReviewSubmissionsResponse|error`

**Sample code:**

```ballerina
appstore:BetaAppReviewSubmissionsResponse result = check client->listBetaAppReviewSubmissions();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "bars123",
      "type": "betaAppReviewSubmissions",
      "attributes": {"betaReviewState": "APPROVED"},
      "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaAppReviewSubmissions/bars123"}
    }
  ],
  "meta": {"paging": {"total": 1, "limit": 20}},
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaAppReviewSubmissions"}
}
```

</div>
</details>

<details>
<summary>createBetaAppReviewSubmission</summary>

<div>

Submits a build to beta app review.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BetaAppReviewSubmissionCreateRequest</code> | Yes | The review submission to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BetaAppReviewSubmissionResponse|error`

**Sample code:**

```ballerina
appstore:BetaAppReviewSubmissionCreateRequest payload = {
    data: {
        'type: "betaAppReviewSubmissions",
        relationships: {build: {data: {id: "build123", 'type: "builds"}}}
    }
};
appstore:BetaAppReviewSubmissionResponse result = check client->createBetaAppReviewSubmission(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "bars123",
    "type": "betaAppReviewSubmissions",
    "attributes": {"betaReviewState": "WAITING_FOR_REVIEW"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaAppReviewSubmissions/bars123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaAppReviewSubmissions/bars123"}
}
```

</div>
</details>

<details>
<summary>getBetaAppReviewSubmission</summary>

<div>

Retrieves a specific beta app review submission.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested review submission |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBetaAppReviewSubmissionQueries</code> | No | Query parameters |

**Returns:** `BetaAppReviewSubmissionResponse|error`

**Sample code:**

```ballerina
appstore:BetaAppReviewSubmissionResponse result = check client->getBetaAppReviewSubmission("bars123");
```

**Sample response:**

```json
{
  "data": {
    "id": "bars123",
    "type": "betaAppReviewSubmissions",
    "attributes": {"betaReviewState": "APPROVED"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaAppReviewSubmissions/bars123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaAppReviewSubmissions/bars123"}
}
```

</div>
</details>

<details>
<summary>listBetaBuildLocalizations</summary>

<div>

Retrieves a list of beta build localizations across all builds.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBetaBuildLocalizationsQueries</code> | No | Query parameters |

**Returns:** `BetaBuildLocalizationsResponse|error`

**Sample code:**

```ballerina
appstore:BetaBuildLocalizationsResponse result = check client->listBetaBuildLocalizations();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "bbl123",
      "type": "betaBuildLocalizations",
      "attributes": {"whatsNew": "Bug fixes and performance improvements.", "locale": "en-US"},
      "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaBuildLocalizations/bbl123"}
    }
  ],
  "meta": {"paging": {"total": 1, "limit": 20}},
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaBuildLocalizations"}
}
```

</div>
</details>

<details>
<summary>createBetaBuildLocalization</summary>

<div>

Creates a beta build localization for a specific build.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BetaBuildLocalizationCreateRequest</code> | Yes | The beta build localization to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BetaBuildLocalizationResponse|error`

**Sample code:**

```ballerina
appstore:BetaBuildLocalizationCreateRequest payload = {
    data: {
        'type: "betaBuildLocalizations",
        attributes: {locale: "en-US", whatsNew: "Bug fixes."},
        relationships: {build: {data: {id: "build123", 'type: "builds"}}}
    }
};
appstore:BetaBuildLocalizationResponse result = check client->createBetaBuildLocalization(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "bbl123",
    "type": "betaBuildLocalizations",
    "attributes": {"locale": "en-US", "whatsNew": "Bug fixes."},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaBuildLocalizations/bbl123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaBuildLocalizations/bbl123"}
}
```

</div>
</details>

<details>
<summary>getBetaBuildLocalization</summary>

<div>

Retrieves a specific beta build localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta build localization |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBetaBuildLocalizationQueries</code> | No | Query parameters |

**Returns:** `BetaBuildLocalizationResponse|error`

**Sample code:**

```ballerina
appstore:BetaBuildLocalizationResponse result = check client->getBetaBuildLocalization("bbl123");
```

**Sample response:**

```json
{
  "data": {
    "id": "bbl123",
    "type": "betaBuildLocalizations",
    "attributes": {"locale": "en-US", "whatsNew": "Bug fixes."},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaBuildLocalizations/bbl123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaBuildLocalizations/bbl123"}
}
```

</div>
</details>

<details>
<summary>deleteBetaBuildLocalization</summary>

<div>

Deletes a specific beta build localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the beta build localization to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteBetaBuildLocalization("bbl123");
```

</div>
</details>

<details>
<summary>updateBetaBuildLocalization</summary>

<div>

Updates a specific beta build localization's what's new text.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the beta build localization to update |
| `payload` | <code>BetaBuildLocalizationUpdateRequest</code> | Yes | The updated localization data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BetaBuildLocalizationResponse|error`

**Sample code:**

```ballerina
appstore:BetaBuildLocalizationUpdateRequest payload = {
    data: {'type: "betaBuildLocalizations", id: "bbl123", attributes: {whatsNew: "New features and bug fixes."}}
};
appstore:BetaBuildLocalizationResponse result = check client->updateBetaBuildLocalization("bbl123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "bbl123",
    "type": "betaBuildLocalizations",
    "attributes": {"locale": "en-US", "whatsNew": "New features and bug fixes."},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaBuildLocalizations/bbl123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaBuildLocalizations/bbl123"}
}
```

</div>
</details>

<details>
<summary>getBetaCrashLog</summary>

<div>

Retrieves a specific beta crash log.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested crash log |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBetaCrashLogQueries</code> | No | Query parameters |

**Returns:** `BetaCrashLogResponse|error`

**Sample code:**

```ballerina
appstore:BetaCrashLogResponse result = check client->getBetaCrashLog("bcl123");
```

**Sample response:**

```json
{
  "data": {
    "id": "bcl123",
    "type": "betaCrashLogs",
    "attributes": {"content": "Thread 0 Crashed: ...", "isSymbolicated": true},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaCrashLogs/bcl123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaCrashLogs/bcl123"}
}
```

</div>
</details>

<details>
<summary>getBetaFeedbackCrashSubmission</summary>

<div>

Retrieves a specific beta feedback crash submission.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested crash submission |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBetaFeedbackCrashSubmissionQueries</code> | No | Query parameters |

**Returns:** `BetaFeedbackCrashSubmissionResponse|error`

**Sample code:**

```ballerina
appstore:BetaFeedbackCrashSubmissionResponse result = check client->getBetaFeedbackCrashSubmission("bfcs123");
```

**Sample response:**

```json
{
  "data": {
    "id": "bfcs123",
    "type": "betaFeedbackCrashSubmissions",
    "attributes": {"deviceModel": "iPhone 16 Pro", "osVersion": "18.1", "appVersion": "2.0"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaFeedbackCrashSubmissions/bfcs123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaFeedbackCrashSubmissions/bfcs123"}
}
```

</div>
</details>

<details>
<summary>deleteBetaFeedbackCrashSubmission</summary>

<div>

Deletes a specific beta feedback crash submission.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the crash submission to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteBetaFeedbackCrashSubmission("bfcs123");
```

</div>
</details>

<details>
<summary>getBetaFeedbackScreenshotSubmission</summary>

<div>

Retrieves a specific beta feedback screenshot submission.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested screenshot submission |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBetaFeedbackScreenshotSubmissionQueries</code> | No | Query parameters |

**Returns:** `BetaFeedbackScreenshotSubmissionResponse|error`

**Sample code:**

```ballerina
appstore:BetaFeedbackScreenshotSubmissionResponse result = check client->getBetaFeedbackScreenshotSubmission("bfss123");
```

**Sample response:**

```json
{
  "data": {
    "id": "bfss123",
    "type": "betaFeedbackScreenshotSubmissions",
    "attributes": {"deviceModel": "iPhone 16 Pro", "osVersion": "18.1", "comment": "Button is hard to see"},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaFeedbackScreenshotSubmissions/bfss123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaFeedbackScreenshotSubmissions/bfss123"}
}
```

</div>
</details>

<details>
<summary>deleteBetaFeedbackScreenshotSub</summary>

<div>

Deletes a specific beta feedback screenshot submission.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the screenshot submission to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteBetaFeedbackScreenshotSub("bfss123");
```

</div>
</details>

<details>
<summary>listBetaGroups</summary>

<div>

Retrieves a list of beta groups across all apps.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBetaGroupsQueries</code> | No | Query parameters for filtering, sorting, and field selection |

**Returns:** `BetaGroupsResponse|error`

**Sample code:**

```ballerina
appstore:BetaGroupsResponse result = check client->listBetaGroups(filterApp = ["123456789"]);
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "bg123",
      "type": "betaGroups",
      "attributes": {"name": "External Testers", "isInternalGroup": false, "publicLink": null, "publicLinkEnabled": false, "publicLinkLimitEnabled": false, "publicLinkLimit": null},
      "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaGroups/bg123"}
    }
  ],
  "meta": {"paging": {"total": 1, "limit": 20}},
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaGroups"}
}
```

</div>
</details>

<details>
<summary>createBetaGroup</summary>

<div>

Creates a beta group for a specific app to distribute builds to testers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BetaGroupCreateRequest</code> | Yes | The beta group to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BetaGroupResponse|error`

**Sample code:**

```ballerina
appstore:BetaGroupCreateRequest payload = {
    data: {
        'type: "betaGroups",
        attributes: {name: "External Testers"},
        relationships: {app: {data: {id: "123456789", 'type: "apps"}}}
    }
};
appstore:BetaGroupResponse result = check client->createBetaGroup(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "bg123",
    "type": "betaGroups",
    "attributes": {"name": "External Testers", "isInternalGroup": false, "publicLinkEnabled": false},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaGroups/bg123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaGroups/bg123"}
}
```

</div>
</details>

<details>
<summary>getBetaGroup</summary>

<div>

Retrieves a specific beta group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta group |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBetaGroupQueries</code> | No | Query parameters |

**Returns:** `BetaGroupResponse|error`

**Sample code:**

```ballerina
appstore:BetaGroupResponse result = check client->getBetaGroup("bg123");
```

**Sample response:**

```json
{
  "data": {
    "id": "bg123",
    "type": "betaGroups",
    "attributes": {"name": "External Testers", "isInternalGroup": false, "publicLinkEnabled": false},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaGroups/bg123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaGroups/bg123"}
}
```

</div>
</details>

<details>
<summary>deleteBetaGroup</summary>

<div>

Deletes a specific beta group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the beta group to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteBetaGroup("bg123");
```

</div>
</details>

<details>
<summary>updateBetaGroup</summary>

<div>

Updates the properties of a specific beta group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the beta group to update |
| `payload` | <code>BetaGroupUpdateRequest</code> | Yes | The updated beta group data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BetaGroupResponse|error`

**Sample code:**

```ballerina
appstore:BetaGroupUpdateRequest payload = {
    data: {'type: "betaGroups", id: "bg123", attributes: {publicLinkEnabled: true, publicLinkLimit: 100, publicLinkLimitEnabled: true}}
};
appstore:BetaGroupResponse result = check client->updateBetaGroup("bg123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "bg123",
    "type": "betaGroups",
    "attributes": {"name": "External Testers", "publicLinkEnabled": true, "publicLinkLimit": 100},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaGroups/bg123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaGroups/bg123"}
}
```

</div>
</details>

<details>
<summary>listBetaLicenseAgreements</summary>

<div>

Retrieves a list of beta license agreements across all apps.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBetaLicenseAgreementsQueries</code> | No | Query parameters |

**Returns:** `BetaLicenseAgreementsResponse|error`

**Sample code:**

```ballerina
appstore:BetaLicenseAgreementsResponse result = check client->listBetaLicenseAgreements();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "bla123",
      "type": "betaLicenseAgreements",
      "attributes": {"agreementText": "By installing this beta application..."},
      "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaLicenseAgreements/bla123"}
    }
  ],
  "meta": {"paging": {"total": 1, "limit": 20}},
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaLicenseAgreements"}
}
```

</div>
</details>

<details>
<summary>getBetaLicenseAgreement</summary>

<div>

Retrieves a specific beta license agreement.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested license agreement |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBetaLicenseAgreementQueries</code> | No | Query parameters |

**Returns:** `BetaLicenseAgreementResponse|error`

**Sample code:**

```ballerina
appstore:BetaLicenseAgreementResponse result = check client->getBetaLicenseAgreement("bla123");
```

**Sample response:**

```json
{
  "data": {
    "id": "bla123",
    "type": "betaLicenseAgreements",
    "attributes": {"agreementText": "By installing this beta application..."},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaLicenseAgreements/bla123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaLicenseAgreements/bla123"}
}
```

</div>
</details>

<details>
<summary>updateBetaLicenseAgreement</summary>

<div>

Updates the license agreement text for a specific beta license agreement.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the license agreement to update |
| `payload` | <code>BetaLicenseAgreementUpdateRequest</code> | Yes | The updated license agreement data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BetaLicenseAgreementResponse|error`

**Sample code:**

```ballerina
appstore:BetaLicenseAgreementUpdateRequest payload = {
    data: {'type: "betaLicenseAgreements", id: "bla123", attributes: {agreementText: "Updated agreement text."}}
};
appstore:BetaLicenseAgreementResponse result = check client->updateBetaLicenseAgreement("bla123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "bla123",
    "type": "betaLicenseAgreements",
    "attributes": {"agreementText": "Updated agreement text."},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaLicenseAgreements/bla123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaLicenseAgreements/bla123"}
}
```

</div>
</details>

<details>
<summary>createBetaRecruitmentCriteria</summary>

<div>

Creates recruitment criteria for a beta group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BetaRecruitmentCriterionCreateRequest</code> | Yes | The recruitment criterion to create |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BetaRecruitmentCriterionResponse|error`

**Sample code:**

```ballerina
appstore:BetaRecruitmentCriterionCreateRequest payload = {
    data: {
        'type: "betaRecruitmentCriteria",
        attributes: {deviceTypes: ["IPHONE"], osVersions: ["18"]},
        relationships: {betaGroup: {data: {id: "bg123", 'type: "betaGroups"}}}
    }
};
appstore:BetaRecruitmentCriterionResponse result = check client->createBetaRecruitmentCriteria(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "brc123",
    "type": "betaRecruitmentCriteria",
    "attributes": {"deviceTypes": ["IPHONE"], "osVersions": ["18"]},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaRecruitmentCriteria/brc123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaRecruitmentCriteria/brc123"}
}
```

</div>
</details>

<details>
<summary>deleteBetaRecruitmentCriteria</summary>

<div>

Deletes a specific beta recruitment criterion.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the recruitment criterion to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteBetaRecruitmentCriteria("brc123");
```

</div>
</details>

<details>
<summary>updateBetaRecruitmentCriteria</summary>

<div>

Updates a specific beta recruitment criterion.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the recruitment criterion to update |
| `payload` | <code>BetaRecruitmentCriterionUpdateRequest</code> | Yes | The updated recruitment criterion data |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BetaRecruitmentCriterionResponse|error`

**Sample code:**

```ballerina
appstore:BetaRecruitmentCriterionUpdateRequest payload = {
    data: {'type: "betaRecruitmentCriteria", id: "brc123", attributes: {deviceTypes: ["IPHONE", "IPAD"]}}
};
appstore:BetaRecruitmentCriterionResponse result = check client->updateBetaRecruitmentCriteria("brc123", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "brc123",
    "type": "betaRecruitmentCriteria",
    "attributes": {"deviceTypes": ["IPHONE", "IPAD"]},
    "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaRecruitmentCriteria/brc123"}
  },
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaRecruitmentCriteria/brc123"}
}
```

</div>
</details>

<details>
<summary>listBetaRecruitmentCriterionOptions</summary>

<div>

Retrieves the available options for beta recruitment criteria.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBetaRecruitmentCriterionOptionsQueries</code> | No | Query parameters |

**Returns:** `BetaRecruitmentCriterionOptionsResponse|error`

**Sample code:**

```ballerina
appstore:BetaRecruitmentCriterionOptionsResponse result = check client->listBetaRecruitmentCriterionOptions();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "brco123",
      "type": "betaRecruitmentCriterionOptions",
      "attributes": {"deviceTypes": ["IPHONE", "IPAD", "MAC"], "osVersions": ["16", "17", "18"]},
      "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaRecruitmentCriterionOptions/brco123"}
    }
  ],
  "links": {"self": "https://api.appstoreconnect.apple.com/v1/betaRecruitmentCriterionOptions"}
}
```

</div>
</details>

#### Accessibility Declarations

<details>
<summary>createAccessibilityDeclaration</summary>

<div>

Creates a new accessibility declaration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AccessibilityDeclarationCreateRequest</code> | Yes | The accessibility declaration representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AccessibilityDeclarationResponse|error`

**Sample code:**

```ballerina
appstore:AccessibilityDeclarationCreateRequest payload = {data: {attributes: {deviceFamily: "IPHONE"}, 'type: "accessibilityDeclarations"}};
appstore:AccessibilityDeclarationResponse result = check client->createAccessibilityDeclaration(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "accessibilityDeclarations",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/accessibilityDeclarations"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/accessibilityDeclarations"
  }
}
```

</div>
</details>

<details>
<summary>deleteAccessibilityDeclaration</summary>

<div>

Deletes a specific accessibility declaration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the accessibility declaration to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAccessibilityDeclaration("123456");
```

</div>
</details>

<details>
<summary>getAccessibilityDeclaration</summary>

<div>

Retrieves the details of a specific accessibility declaration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested accessibility declaration |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAccessibilityDeclarationQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AccessibilityDeclarationResponse|error`

**Sample code:**

```ballerina
appstore:AccessibilityDeclarationResponse result = check client->getAccessibilityDeclaration("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "accessibilityDeclarations",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/accessibilityDeclarations/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/accessibilityDeclarations/123456"
  }
}
```

</div>
</details>

<details>
<summary>updateAccessibilityDeclaration</summary>

<div>

Updates the attributes of a specific accessibility declaration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the accessibility declaration to update |
| `payload` | <code>AccessibilityDeclarationUpdateRequest</code> | Yes | The accessibility declaration representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AccessibilityDeclarationResponse|error`

**Sample code:**

```ballerina
appstore:AccessibilityDeclarationUpdateRequest payload = {data: {id: "123456", 'type: "accessibilityDeclarations"}};
appstore:AccessibilityDeclarationResponse result = check client->updateAccessibilityDeclaration("123456", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "accessibilityDeclarations",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/accessibilityDeclarations/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/accessibilityDeclarations/123456"
  }
}
```

</div>
</details>

#### Actors

<details>
<summary>getActor</summary>

<div>

Retrieves the details of a specific actor.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested actor |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetActorQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `ActorResponse|error`

**Sample code:**

```ballerina
appstore:ActorResponse result = check client->getActor("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "actors",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/actors/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/actors/123456"
  }
}
```

</div>
</details>

<details>
<summary>listActors</summary>

<div>

Retrieves a list of actors.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListActorsQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `ActorsResponse|error`

**Sample code:**

```ballerina
appstore:ActorsResponse result = check client->listActors();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "actors",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/actors"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/actors"
  }
}
```

</div>
</details>

#### Age Rating Declarations

<details>
<summary>updateAgeRatingDeclaration</summary>

<div>

Updates the attributes of a specific age rating declaration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the age rating declaration to update |
| `payload` | <code>AgeRatingDeclarationUpdateRequest</code> | Yes | The age rating declaration representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AgeRatingDeclarationResponse|error`

**Sample code:**

```ballerina
appstore:AgeRatingDeclarationUpdateRequest payload = {data: {id: "123456", 'type: "ageRatingDeclarations"}};
appstore:AgeRatingDeclarationResponse result = check client->updateAgeRatingDeclaration("123456", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "ageRatingDeclarations",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/ageRatingDeclarations/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ageRatingDeclarations/123456"
  }
}
```

</div>
</details>

#### Alternative Distribution Domains

<details>
<summary>createAlternativeDistributionDomain</summary>

<div>

Creates a new alternative distribution domain.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AlternativeDistributionDomainCreateRequest</code> | Yes | The alternative distribution domain representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AlternativeDistributionDomainResponse|error`

**Sample code:**

```ballerina
appstore:AlternativeDistributionDomainCreateRequest payload = {data: {attributes: {domain: "domain", referenceName: "referenceName"}, 'type: "alternativeDistributionDomains"}};
appstore:AlternativeDistributionDomainResponse result = check client->createAlternativeDistributionDomain(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "alternativeDistributionDomains",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionDomains"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionDomains"
  }
}
```

</div>
</details>

<details>
<summary>deleteAlternativeDistributionDomain</summary>

<div>

Deletes a specific alternative distribution domain.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the alternative distribution domain to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAlternativeDistributionDomain("123456");
```

</div>
</details>

<details>
<summary>getAlternativeDistributionDomain</summary>

<div>

Retrieves the details of a specific alternative distribution domain.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested alternative distribution domain |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAlternativeDistributionDomainQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AlternativeDistributionDomainResponse|error`

**Sample code:**

```ballerina
appstore:AlternativeDistributionDomainResponse result = check client->getAlternativeDistributionDomain("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "alternativeDistributionDomains",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionDomains/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionDomains/123456"
  }
}
```

</div>
</details>

<details>
<summary>listAlternativeDistributionDomains</summary>

<div>

Retrieves a list of alternative distribution domains.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAlternativeDistributionDomainsQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AlternativeDistributionDomainsResponse|error`

**Sample code:**

```ballerina
appstore:AlternativeDistributionDomainsResponse result = check client->listAlternativeDistributionDomains();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "alternativeDistributionDomains",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionDomains"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionDomains"
  }
}
```

</div>
</details>

#### Alternative Distribution Keys

<details>
<summary>createAlternativeDistributionKey</summary>

<div>

Creates a new alternative distribution key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AlternativeDistributionKeyCreateRequest</code> | Yes | The alternative distribution key representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AlternativeDistributionKeyResponse|error`

**Sample code:**

```ballerina
appstore:AlternativeDistributionKeyCreateRequest payload = {data: {attributes: {publicKey: "publicKey"}, 'type: "alternativeDistributionKeys"}};
appstore:AlternativeDistributionKeyResponse result = check client->createAlternativeDistributionKey(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "alternativeDistributionKeys",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionKeys"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionKeys"
  }
}
```

</div>
</details>

<details>
<summary>deleteAlternativeDistributionKey</summary>

<div>

Deletes a specific alternative distribution key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the alternative distribution key to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAlternativeDistributionKey("123456");
```

</div>
</details>

<details>
<summary>getAlternativeDistributionKey</summary>

<div>

Retrieves the details of a specific alternative distribution key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested alternative distribution key |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAlternativeDistributionKeyQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AlternativeDistributionKeyResponse|error`

**Sample code:**

```ballerina
appstore:AlternativeDistributionKeyResponse result = check client->getAlternativeDistributionKey("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "alternativeDistributionKeys",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionKeys/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionKeys/123456"
  }
}
```

</div>
</details>

<details>
<summary>listAlternativeDistributionKeys</summary>

<div>

Retrieves a list of alternative distribution keys.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAlternativeDistributionKeysQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AlternativeDistributionKeysResponse|error`

**Sample code:**

```ballerina
appstore:AlternativeDistributionKeysResponse result = check client->listAlternativeDistributionKeys();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "alternativeDistributionKeys",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionKeys"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionKeys"
  }
}
```

</div>
</details>

#### Alternative Distribution Package Deltas

<details>
<summary>getAlternativeDistPackageDelta</summary>

<div>

Retrieves the details of a specific alternative distribution package delta.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested alternative distribution package delta |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAlternativeDistPackageDeltaQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AlternativeDistributionPackageDeltaResponse|error`

**Sample code:**

```ballerina
appstore:AlternativeDistributionPackageDeltaResponse result = check client->getAlternativeDistPackageDelta("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "alternativeDistributionPackageDeltas",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionPackageDeltas/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionPackageDeltas/123456"
  }
}
```

</div>
</details>

#### Alternative Distribution Package Variants

<details>
<summary>getAlternativeDistPackageVariant</summary>

<div>

Retrieves the details of a specific alternative distribution package variant.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested alternative distribution package variant |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAlternativeDistPackageVariantQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AlternativeDistributionPackageVariantResponse|error`

**Sample code:**

```ballerina
appstore:AlternativeDistributionPackageVariantResponse result = check client->getAlternativeDistPackageVariant("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "alternativeDistributionPackageVariants",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionPackageVariants/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionPackageVariants/123456"
  }
}
```

</div>
</details>

#### Alternative Distribution Package Versions

<details>
<summary>getAlternativeDistPackageVersion</summary>

<div>

Retrieves the details of a specific alternative distribution package version.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested alternative distribution package version |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAlternativeDistPackageVersionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AlternativeDistributionPackageVersionResponse|error`

**Sample code:**

```ballerina
appstore:AlternativeDistributionPackageVersionResponse result = check client->getAlternativeDistPackageVersion("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "alternativeDistributionPackageVersions",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionPackageVersions/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionPackageVersions/123456"
  }
}
```

</div>
</details>

<details>
<summary>getDeltasRelForDistPackageVersion</summary>

<div>

Retrieves the related alternative distribution package version deltas linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested alternative distribution package version deltas linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetDeltasRelForDistPackageVersionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AlternativeDistributionPackageVersionDeltasLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AlternativeDistributionPackageVersionDeltasLinkagesResponse result = check client->getDeltasRelForDistPackageVersion("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "alternativeDistributionPackageDeltas",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionPackageVersions/123456/relationships/deltas"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionPackageVersions/123456/relationships/deltas"
  }
}
```

</div>
</details>

<details>
<summary>getVariantsRelForDistPackageVersion</summary>

<div>

Retrieves the related alternative distribution package version variants linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested alternative distribution package version variants linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetVariantsRelForDistPackageVersionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AlternativeDistributionPackageVersionVariantsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AlternativeDistributionPackageVersionVariantsLinkagesResponse result = check client->getVariantsRelForDistPackageVersion("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "alternativeDistributionPackageVariants",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionPackageVersions/123456/relationships/variants"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionPackageVersions/123456/relationships/variants"
  }
}
```

</div>
</details>

<details>
<summary>listDeltasForDistPackageVersion</summary>

<div>

Retrieves a list of alternative distribution package deltas.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested alternative distribution package delta |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListDeltasForDistPackageVersionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AlternativeDistributionPackageDeltasResponse|error`

**Sample code:**

```ballerina
appstore:AlternativeDistributionPackageDeltasResponse result = check client->listDeltasForDistPackageVersion("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "alternativeDistributionPackageDeltas",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionPackageVersions/123456/deltas"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionPackageVersions/123456/deltas"
  }
}
```

</div>
</details>

<details>
<summary>listVariantsForDistPackageVersion</summary>

<div>

Retrieves a list of alternative distribution package variants.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested alternative distribution package variant |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListVariantsForDistPackageVersionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AlternativeDistributionPackageVariantsResponse|error`

**Sample code:**

```ballerina
appstore:AlternativeDistributionPackageVariantsResponse result = check client->listVariantsForDistPackageVersion("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "alternativeDistributionPackageVariants",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionPackageVersions/123456/variants"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionPackageVersions/123456/variants"
  }
}
```

</div>
</details>

#### Alternative Distribution Packages

<details>
<summary>createAlternativeDistributionPackage</summary>

<div>

Creates a new alternative distribution package.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AlternativeDistributionPackageCreateRequest</code> | Yes | The alternative distribution package representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AlternativeDistributionPackageResponse|error`

**Sample code:**

```ballerina
appstore:AlternativeDistributionPackageCreateRequest payload = {data: {'type: "alternativeDistributionPackages"}};
appstore:AlternativeDistributionPackageResponse result = check client->createAlternativeDistributionPackage(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "alternativeDistributionPackages",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionPackages"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionPackages"
  }
}
```

</div>
</details>

<details>
<summary>getAlternativeDistributionPackage</summary>

<div>

Retrieves the details of a specific alternative distribution package.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested alternative distribution package |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAlternativeDistributionPackageQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AlternativeDistributionPackageResponse|error`

**Sample code:**

```ballerina
appstore:AlternativeDistributionPackageResponse result = check client->getAlternativeDistributionPackage("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "alternativeDistributionPackages",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionPackages/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionPackages/123456"
  }
}
```

</div>
</details>

<details>
<summary>getVersRelForAlternativeDistPackage</summary>

<div>

Retrieves the related alternative distribution package versions linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested alternative distribution package versions linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetVersRelForAlternativeDistPackageQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AlternativeDistributionPackageVersionsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AlternativeDistributionPackageVersionsLinkagesResponse result = check client->getVersRelForAlternativeDistPackage("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "alternativeDistributionPackageVersions",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionPackages/123456/relationships/versions"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionPackages/123456/relationships/versions"
  }
}
```

</div>
</details>

<details>
<summary>listVersionsForAlternativeDistPackage</summary>

<div>

Retrieves a list of alternative distribution package versions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested alternative distribution package version |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListVersionsForAlternativeDistPackageQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AlternativeDistributionPackageVersionsResponse|error`

**Sample code:**

```ballerina
appstore:AlternativeDistributionPackageVersionsResponse result = check client->listVersionsForAlternativeDistPackage("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "alternativeDistributionPackageVersions",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionPackages/123456/versions"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/alternativeDistributionPackages/123456/versions"
  }
}
```

</div>
</details>

#### Analytics Report Instances

<details>
<summary>getAnalyticsReportInstance</summary>

<div>

Retrieves the details of a specific analytics report instance.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested analytics report instance |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAnalyticsReportInstanceQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AnalyticsReportInstanceResponse|error`

**Sample code:**

```ballerina
appstore:AnalyticsReportInstanceResponse result = check client->getAnalyticsReportInstance("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "analyticsReportInstances",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/analyticsReportInstances/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/analyticsReportInstances/123456"
  }
}
```

</div>
</details>

<details>
<summary>getSegmentsRelForReportInstance</summary>

<div>

Retrieves the related analytics report instance segments linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested analytics report instance segments linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetSegmentsRelForReportInstanceQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AnalyticsReportInstanceSegmentsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AnalyticsReportInstanceSegmentsLinkagesResponse result = check client->getSegmentsRelForReportInstance("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "analyticsReportSegments",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/analyticsReportInstances/123456/relationships/segments"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/analyticsReportInstances/123456/relationships/segments"
  }
}
```

</div>
</details>

<details>
<summary>listSegmentsForReportInstance</summary>

<div>

Retrieves a list of analytics report segments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested analytics report segment |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListSegmentsForReportInstanceQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AnalyticsReportSegmentsResponse|error`

**Sample code:**

```ballerina
appstore:AnalyticsReportSegmentsResponse result = check client->listSegmentsForReportInstance("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "analyticsReportSegments",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/analyticsReportInstances/123456/segments"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/analyticsReportInstances/123456/segments"
  }
}
```

</div>
</details>

#### Analytics Report Requests

<details>
<summary>createAnalyticsReportRequest</summary>

<div>

Creates a new analytics report request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AnalyticsReportRequestCreateRequest</code> | Yes | The analytics report request representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AnalyticsReportRequestResponse|error`

**Sample code:**

```ballerina
appstore:AnalyticsReportRequestCreateRequest payload = {data: {attributes: {accessType: "ONE_TIME_SNAPSHOT"}, 'type: "analyticsReportRequests"}};
appstore:AnalyticsReportRequestResponse result = check client->createAnalyticsReportRequest(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "analyticsReportRequests",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/analyticsReportRequests"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/analyticsReportRequests"
  }
}
```

</div>
</details>

<details>
<summary>deleteAnalyticsReportRequest</summary>

<div>

Deletes a specific analytics report request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the analytics report request to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAnalyticsReportRequest("123456");
```

</div>
</details>

<details>
<summary>getAnalyticsReportRequest</summary>

<div>

Retrieves the details of a specific analytics report request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested analytics report request |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAnalyticsReportRequestQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AnalyticsReportRequestResponse|error`

**Sample code:**

```ballerina
appstore:AnalyticsReportRequestResponse result = check client->getAnalyticsReportRequest("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "analyticsReportRequests",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/analyticsReportRequests/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/analyticsReportRequests/123456"
  }
}
```

</div>
</details>

<details>
<summary>getReportsRelForReportRequest</summary>

<div>

Retrieves the related analytics report request reports linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested analytics report request reports linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetReportsRelForReportRequestQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AnalyticsReportRequestReportsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AnalyticsReportRequestReportsLinkagesResponse result = check client->getReportsRelForReportRequest("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "analyticsReports",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/analyticsReportRequests/123456/relationships/reports"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/analyticsReportRequests/123456/relationships/reports"
  }
}
```

</div>
</details>

<details>
<summary>listReportsForAnalyticsReportRequest</summary>

<div>

Retrieves a list of analytics reports.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested analytics report |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListReportsForAnalyticsReportRequestQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AnalyticsReportsResponse|error`

**Sample code:**

```ballerina
appstore:AnalyticsReportsResponse result = check client->listReportsForAnalyticsReportRequest("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "analyticsReports",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/analyticsReportRequests/123456/reports"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/analyticsReportRequests/123456/reports"
  }
}
```

</div>
</details>

#### Analytics Report Segments

<details>
<summary>getAnalyticsReportSegment</summary>

<div>

Retrieves the details of a specific analytics report segment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested analytics report segment |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAnalyticsReportSegmentQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AnalyticsReportSegmentResponse|error`

**Sample code:**

```ballerina
appstore:AnalyticsReportSegmentResponse result = check client->getAnalyticsReportSegment("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "analyticsReportSegments",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/analyticsReportSegments/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/analyticsReportSegments/123456"
  }
}
```

</div>
</details>

#### Analytics Reports

<details>
<summary>getAnalyticsReport</summary>

<div>

Retrieves the details of a specific analytics report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested analytics report |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAnalyticsReportQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AnalyticsReportResponse|error`

**Sample code:**

```ballerina
appstore:AnalyticsReportResponse result = check client->getAnalyticsReport("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "analyticsReports",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/analyticsReports/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/analyticsReports/123456"
  }
}
```

</div>
</details>

<details>
<summary>getInstancesRelForAnalyticsReport</summary>

<div>

Retrieves the related analytics report instances linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested analytics report instances linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetInstancesRelForAnalyticsReportQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AnalyticsReportInstancesLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AnalyticsReportInstancesLinkagesResponse result = check client->getInstancesRelForAnalyticsReport("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "analyticsReportInstances",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/analyticsReports/123456/relationships/instances"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/analyticsReports/123456/relationships/instances"
  }
}
```

</div>
</details>

<details>
<summary>listInstancesForAnalyticsReport</summary>

<div>

Retrieves a list of analytics report instances.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested analytics report instance |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListInstancesForAnalyticsReportQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AnalyticsReportInstancesResponse|error`

**Sample code:**

```ballerina
appstore:AnalyticsReportInstancesResponse result = check client->listInstancesForAnalyticsReport("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "analyticsReportInstances",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/analyticsReports/123456/instances"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/analyticsReports/123456/instances"
  }
}
```

</div>
</details>

#### Android To iOS App Mapping Details

<details>
<summary>createAndroidToIosAppMappingDetail</summary>

<div>

Creates a new android to iOS app mapping detail.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AndroidToIosAppMappingDetailCreateRequest</code> | Yes | The android to iOS app mapping detail representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AndroidToIosAppMappingDetailResponse|error`

**Sample code:**

```ballerina
appstore:AndroidToIosAppMappingDetailCreateRequest payload = {data: {attributes: {appSigningKeyPublicCertificateSha256Fingerprints: ["appSigningKeyPublicCertificateSha256Fingerprints"], packageName: "packageName"}, 'type: "androidToIosAppMappingDetails"}};
appstore:AndroidToIosAppMappingDetailResponse result = check client->createAndroidToIosAppMappingDetail(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "androidToIosAppMappingDetails",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/androidToIosAppMappingDetails"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/androidToIosAppMappingDetails"
  }
}
```

</div>
</details>

<details>
<summary>deleteAndroidToIosAppMappingDetail</summary>

<div>

Deletes a specific android to ios app mapping detail.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the android to ios app mapping detail to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteAndroidToIosAppMappingDetail("123456");
```

</div>
</details>

<details>
<summary>getAndroidToIosAppMappingDetail</summary>

<div>

Retrieves the details of a specific android to iOS app mapping detail.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested android to iOS app mapping detail |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAndroidToIosAppMappingDetailQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AndroidToIosAppMappingDetailResponse|error`

**Sample code:**

```ballerina
appstore:AndroidToIosAppMappingDetailResponse result = check client->getAndroidToIosAppMappingDetail("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "androidToIosAppMappingDetails",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/androidToIosAppMappingDetails/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/androidToIosAppMappingDetails/123456"
  }
}
```

</div>
</details>

<details>
<summary>updateAndroidToIosAppMappingDetail</summary>

<div>

Updates the attributes of a specific android to iOS app mapping detail.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the android to iOS app mapping detail to update |
| `payload` | <code>AndroidToIosAppMappingDetailUpdateRequest</code> | Yes | The android to iOS app mapping detail representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AndroidToIosAppMappingDetailResponse|error`

**Sample code:**

```ballerina
appstore:AndroidToIosAppMappingDetailUpdateRequest payload = {data: {id: "123456", 'type: "androidToIosAppMappingDetails"}};
appstore:AndroidToIosAppMappingDetailResponse result = check client->updateAndroidToIosAppMappingDetail("123456", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "androidToIosAppMappingDetails",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/androidToIosAppMappingDetails/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/androidToIosAppMappingDetails/123456"
  }
}
```

</div>
</details>

#### App Asset Libraries

<details>
<summary>getImagesRelForAppAssetLibrary</summary>

<div>

Retrieves the related app asset library images linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app asset library images linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetImagesRelForAppAssetLibraryQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppAssetLibraryImagesLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppAssetLibraryImagesLinkagesResponse result = check client->getImagesRelForAppAssetLibrary("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appAssetLibraryImages",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraries/123456/relationships/images"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraries/123456/relationships/images"
  }
}
```

</div>
</details>

<details>
<summary>getVideosRelForAppAssetLibrary</summary>

<div>

Retrieves the related app asset library videos linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app asset library videos linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetVideosRelForAppAssetLibraryQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppAssetLibraryVideosLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppAssetLibraryVideosLinkagesResponse result = check client->getVideosRelForAppAssetLibrary("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appAssetLibraryVideos",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraries/123456/relationships/videos"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraries/123456/relationships/videos"
  }
}
```

</div>
</details>

<details>
<summary>listImagesForAppAssetLibrary</summary>

<div>

Retrieves a list of app asset library images.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app asset library image |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListImagesForAppAssetLibraryQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppAssetLibraryImagesResponse|error`

**Sample code:**

```ballerina
appstore:AppAssetLibraryImagesResponse result = check client->listImagesForAppAssetLibrary("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appAssetLibraryImages",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraries/123456/images"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraries/123456/images"
  }
}
```

</div>
</details>

<details>
<summary>listVideosForAppAssetLibrary</summary>

<div>

Retrieves a list of app asset library videos.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app asset library video |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListVideosForAppAssetLibraryQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppAssetLibraryVideosResponse|error`

**Sample code:**

```ballerina
appstore:AppAssetLibraryVideosResponse result = check client->listVideosForAppAssetLibrary("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appAssetLibraryVideos",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraries/123456/videos"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraries/123456/videos"
  }
}
```

</div>
</details>

#### App Asset Library Images

<details>
<summary>getPlacementsRelForAssetLibraryImage</summary>

<div>

Retrieves the related app asset library image placements linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app asset library image placements linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetPlacementsRelForAssetLibraryImageQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppAssetLibraryImagePlacementsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppAssetLibraryImagePlacementsLinkagesResponse result = check client->getPlacementsRelForAssetLibraryImage("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appAssetLibraryPlacements",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryImages/123456/relationships/placements"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryImages/123456/relationships/placements"
  }
}
```

</div>
</details>

<details>
<summary>listPlacementsForAppAssetLibraryImage</summary>

<div>

Retrieves a list of app asset library placements.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app asset library placement |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListPlacementsForAppAssetLibraryImageQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppAssetLibraryPlacementsResponse|error`

**Sample code:**

```ballerina
appstore:AppAssetLibraryPlacementsResponse result = check client->listPlacementsForAppAssetLibraryImage("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appAssetLibraryPlacements",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryImages/123456/placements"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryImages/123456/placements"
  }
}
```

</div>
</details>

#### App Asset Library Videos

<details>
<summary>getPlacementsRelForAssetLibraryVideo</summary>

<div>

Retrieves the related app asset library video placements linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app asset library video placements linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetPlacementsRelForAssetLibraryVideoQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppAssetLibraryVideoPlacementsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppAssetLibraryVideoPlacementsLinkagesResponse result = check client->getPlacementsRelForAssetLibraryVideo("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appAssetLibraryPlacements",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryVideos/123456/relationships/placements"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryVideos/123456/relationships/placements"
  }
}
```

</div>
</details>

<details>
<summary>listPlacementsForAppAssetLibraryVideo</summary>

<div>

Retrieves a list of app asset library placements.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app asset library placement |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListPlacementsForAppAssetLibraryVideoQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppAssetLibraryPlacementsResponse|error`

**Sample code:**

```ballerina
appstore:AppAssetLibraryPlacementsResponse result = check client->listPlacementsForAppAssetLibraryVideo("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appAssetLibraryPlacements",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryVideos/123456/placements"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appAssetLibraryVideos/123456/placements"
  }
}
```

</div>
</details>

#### App Availabilities

<details>
<summary>getTerritoryAvailabilitiesRelV2</summary>

<div>

Retrieves the related app availability v2 territory availabilities linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app availability v2 territory availabilities linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetTerritoryAvailabilitiesRelV2Queries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppAvailabilityV2TerritoryAvailabilitiesLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppAvailabilityV2TerritoryAvailabilitiesLinkagesResponse result = check client->getTerritoryAvailabilitiesRelV2("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "territoryAvailabilities",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v2/appAvailabilities/123456/relationships/territoryAvailabilities"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v2/appAvailabilities/123456/relationships/territoryAvailabilities"
  }
}
```

</div>
</details>

<details>
<summary>listTerritoryAvailabilitiesV2</summary>

<div>

Retrieves a list of territory availabilities.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested territory availability |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListTerritoryAvailabilitiesV2Queries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `TerritoryAvailabilitiesResponse|error`

**Sample code:**

```ballerina
appstore:TerritoryAvailabilitiesResponse result = check client->listTerritoryAvailabilitiesV2("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "territoryAvailabilities",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v2/appAvailabilities/123456/territoryAvailabilities"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v2/appAvailabilities/123456/territoryAvailabilities"
  }
}
```

</div>
</details>

#### App Categories

<details>
<summary>getParentRelationshipForAppCategory</summary>

<div>

Retrieves the details of a specific app category parent linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app category parent linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppCategoryParentLinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppCategoryParentLinkageResponse result = check client->getParentRelationshipForAppCategory("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appCategories",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appCategories/123456/relationships/parent"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appCategories/123456/relationships/parent"
  }
}
```

</div>
</details>

<details>
<summary>getSubcategoriesRelForAppCategory</summary>

<div>

Retrieves the related app category subcategories linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app category subcategories linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetSubcategoriesRelForAppCategoryQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppCategorySubcategoriesLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppCategorySubcategoriesLinkagesResponse result = check client->getSubcategoriesRelForAppCategory("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appCategories",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appCategories/123456/relationships/subcategories"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appCategories/123456/relationships/subcategories"
  }
}
```

</div>
</details>

<details>
<summary>listParentForAppCategory</summary>

<div>

Retrieves the related app category.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app category |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListParentForAppCategoryQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppCategoryWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:AppCategoryWithoutIncludesResponse result = check client->listParentForAppCategory("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appCategories",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appCategories/123456/parent"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appCategories/123456/parent"
  }
}
```

</div>
</details>

<details>
<summary>listSubcategoriesForAppCategory</summary>

<div>

Retrieves a list of app categories.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app category |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListSubcategoriesForAppCategoryQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppCategoriesWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:AppCategoriesWithoutIncludesResponse result = check client->listSubcategoriesForAppCategory("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appCategories",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appCategories/123456/subcategories"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appCategories/123456/subcategories"
  }
}
```

</div>
</details>

#### App Clip Default Experience Localizations

<details>
<summary>getAppClipHeaderImageRelForExpLoc</summary>

<div>

Retrieves the details of a specific app clip default experience localization app clip header image linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app clip default experience localization app clip header image linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppClipDefaultExperienceLocalizationAppClipHeaderImageLinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppClipDefaultExperienceLocalizationAppClipHeaderImageLinkageResponse result = check client->getAppClipHeaderImageRelForExpLoc("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appClipHeaderImages",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperienceLocalizations/123456/relationships/appClipHeaderImage"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperienceLocalizations/123456/relationships/appClipHeaderImage"
  }
}
```

</div>
</details>

<details>
<summary>listAppClipHeaderImageForExpLoc</summary>

<div>

Retrieves the related app clip header image.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app clip header image |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppClipHeaderImageForExpLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppClipHeaderImageResponse|error`

**Sample code:**

```ballerina
appstore:AppClipHeaderImageResponse result = check client->listAppClipHeaderImageForExpLoc("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appClipHeaderImages",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperienceLocalizations/123456/appClipHeaderImage"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperienceLocalizations/123456/appClipHeaderImage"
  }
}
```

</div>
</details>

#### App Clip Default Experiences

<details>
<summary>getAppClipAppStoreReviewDetailRel</summary>

<div>

Retrieves the details of a specific app clip default experience app clip app store review detail linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app clip default experience app clip app store review detail linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppClipDefaultExperienceAppClipAppStoreReviewDetailLinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppClipDefaultExperienceAppClipAppStoreReviewDetailLinkageResponse result = check client->getAppClipAppStoreReviewDetailRel("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appClipAppStoreReviewDetails",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperiences/123456/relationships/appClipAppStoreReviewDetail"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperiences/123456/relationships/appClipAppStoreReviewDetail"
  }
}
```

</div>
</details>

<details>
<summary>getAppClipDefaultExpLocsRelForExp</summary>

<div>

Retrieves the related app clip default experience app clip default experience localizations linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app clip default experience app clip default experience localizations linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppClipDefaultExpLocsRelForExpQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppClipDefaultExperienceAppClipDefaultExperienceLocalizationsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppClipDefaultExperienceAppClipDefaultExperienceLocalizationsLinkagesResponse result = check client->getAppClipDefaultExpLocsRelForExp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appClipDefaultExperienceLocalizations",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperiences/123456/relationships/appClipDefaultExperienceLocalizations"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperiences/123456/relationships/appClipDefaultExperienceLocalizations"
  }
}
```

</div>
</details>

<details>
<summary>getReleaseWithAppStoreVerRelForExp</summary>

<div>

Retrieves the details of a specific app clip default experience release with app store version linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app clip default experience release with app store version linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppClipDefaultExperienceReleaseWithAppStoreVersionLinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppClipDefaultExperienceReleaseWithAppStoreVersionLinkageResponse result = check client->getReleaseWithAppStoreVerRelForExp("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appStoreVersions",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperiences/123456/relationships/releaseWithAppStoreVersion"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperiences/123456/relationships/releaseWithAppStoreVersion"
  }
}
```

</div>
</details>

<details>
<summary>listAppClipAppStoreReviewDetailForExp</summary>

<div>

Retrieves the related app clip app store review detail.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app clip app store review detail |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppClipAppStoreReviewDetailForExpQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppClipAppStoreReviewDetailResponse|error`

**Sample code:**

```ballerina
appstore:AppClipAppStoreReviewDetailResponse result = check client->listAppClipAppStoreReviewDetailForExp("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appClipAppStoreReviewDetails",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperiences/123456/appClipAppStoreReviewDetail"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperiences/123456/appClipAppStoreReviewDetail"
  }
}
```

</div>
</details>

<details>
<summary>listAppClipDefaultExpLocsForExp</summary>

<div>

Retrieves a list of app clip default experience localizations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app clip default experience localization |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppClipDefaultExpLocsForExpQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppClipDefaultExperienceLocalizationsResponse|error`

**Sample code:**

```ballerina
appstore:AppClipDefaultExperienceLocalizationsResponse result = check client->listAppClipDefaultExpLocsForExp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appClipDefaultExperienceLocalizations",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperiences/123456/appClipDefaultExperienceLocalizations"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperiences/123456/appClipDefaultExperienceLocalizations"
  }
}
```

</div>
</details>

<details>
<summary>listReleaseWithAppStoreVersionForExp</summary>

<div>

Retrieves the related app store version.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListReleaseWithAppStoreVersionForExpQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppStoreVersionResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionResponse result = check client->listReleaseWithAppStoreVersionForExp("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appStoreVersions",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperiences/123456/releaseWithAppStoreVersion"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appClipDefaultExperiences/123456/releaseWithAppStoreVersion"
  }
}
```

</div>
</details>

<details>
<summary>replaceReleaseWithAppStoreVersionRel</summary>

<div>

Performs the replaceReleaseWithAppStoreVersionRel operation on app clip default experiences.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app clip default experience |
| `payload` | <code>AppClipDefaultExperienceReleaseWithAppStoreVersionLinkageRequest</code> | Yes | The app clip default experience representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
appstore:AppClipDefaultExperienceReleaseWithAppStoreVersionLinkageRequest payload = {data: {id: "123456", 'type: "appStoreVersions"}};
check client->replaceReleaseWithAppStoreVersionRel("123456", payload);
```

</div>
</details>

#### App Clips

<details>
<summary>getAppClipAdvancedExpsRelForAppClip</summary>

<div>

Retrieves the related app clip app clip advanced experiences linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app clip app clip advanced experiences linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppClipAdvancedExpsRelForAppClipQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppClipAppClipAdvancedExperiencesLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppClipAppClipAdvancedExperiencesLinkagesResponse result = check client->getAppClipAdvancedExpsRelForAppClip("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appClipAdvancedExperiences",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appClips/123456/relationships/appClipAdvancedExperiences"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appClips/123456/relationships/appClipAdvancedExperiences"
  }
}
```

</div>
</details>

<details>
<summary>getAppClipDefaultExpsRelForAppClip</summary>

<div>

Retrieves the related app clip app clip default experiences linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app clip app clip default experiences linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppClipDefaultExpsRelForAppClipQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppClipAppClipDefaultExperiencesLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppClipAppClipDefaultExperiencesLinkagesResponse result = check client->getAppClipDefaultExpsRelForAppClip("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appClipDefaultExperiences",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appClips/123456/relationships/appClipDefaultExperiences"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appClips/123456/relationships/appClipDefaultExperiences"
  }
}
```

</div>
</details>

<details>
<summary>listAppClipAdvancedExpsForAppClip</summary>

<div>

Retrieves a list of app clip advanced experiences.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app clip advanced experience |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppClipAdvancedExpsForAppClipQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppClipAdvancedExperiencesResponse|error`

**Sample code:**

```ballerina
appstore:AppClipAdvancedExperiencesResponse result = check client->listAppClipAdvancedExpsForAppClip("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appClipAdvancedExperiences",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appClips/123456/appClipAdvancedExperiences"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appClips/123456/appClipAdvancedExperiences"
  }
}
```

</div>
</details>

<details>
<summary>listAppClipDefaultExpsForAppClip</summary>

<div>

Retrieves a list of app clip default experiences.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app clip default experience |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppClipDefaultExpsForAppClipQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppClipDefaultExperiencesResponse|error`

**Sample code:**

```ballerina
appstore:AppClipDefaultExperiencesResponse result = check client->listAppClipDefaultExpsForAppClip("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appClipDefaultExperiences",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appClips/123456/appClipDefaultExperiences"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appClips/123456/appClipDefaultExperiences"
  }
}
```

</div>
</details>

#### App Custom Product Page Localizations

<details>
<summary>addSearchKeywordsRelForProductPageLoc</summary>

<div>

Adds one or more related resources to a app custom product page localization relationship.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app custom product page localization |
| `payload` | <code>AppCustomProductPageLocalizationSearchKeywordsLinkagesRequest</code> | Yes | The app custom product page localization representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
appstore:AppCustomProductPageLocalizationSearchKeywordsLinkagesRequest payload = {data: [{id: "123456", 'type: "appKeywords"}]};
check client->addSearchKeywordsRelForProductPageLoc("123456", payload);
```

</div>
</details>

<details>
<summary>getAppPreviewSetsRelForProductPageLoc</summary>

<div>

Retrieves the related app custom product page localization app preview sets linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app custom product page localization app preview sets linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppPreviewSetsRelForProductPageLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppCustomProductPageLocalizationAppPreviewSetsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppCustomProductPageLocalizationAppPreviewSetsLinkagesResponse result = check client->getAppPreviewSetsRelForProductPageLoc("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appPreviewSets",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageLocalizations/123456/relationships/appPreviewSets"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageLocalizations/123456/relationships/appPreviewSets"
  }
}
```

</div>
</details>

<details>
<summary>getAppScreenshotSetsRelForPageLoc</summary>

<div>

Retrieves the related app custom product page localization app screenshot sets linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app custom product page localization app screenshot sets linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppScreenshotSetsRelForPageLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppCustomProductPageLocalizationAppScreenshotSetsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppCustomProductPageLocalizationAppScreenshotSetsLinkagesResponse result = check client->getAppScreenshotSetsRelForPageLoc("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appScreenshotSets",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageLocalizations/123456/relationships/appScreenshotSets"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageLocalizations/123456/relationships/appScreenshotSets"
  }
}
```

</div>
</details>

<details>
<summary>getPlacementsRelForProductPageLoc</summary>

<div>

Retrieves the related app custom product page localization placements linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app custom product page localization placements linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetPlacementsRelForProductPageLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppCustomProductPageLocalizationPlacementsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppCustomProductPageLocalizationPlacementsLinkagesResponse result = check client->getPlacementsRelForProductPageLoc("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appAssetLibraryPlacements",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageLocalizations/123456/relationships/placements"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageLocalizations/123456/relationships/placements"
  }
}
```

</div>
</details>

<details>
<summary>getSearchKeywordsRelForProductPageLoc</summary>

<div>

Retrieves the related app custom product page localization search keywords linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app custom product page localization search keywords linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetSearchKeywordsRelForProductPageLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppCustomProductPageLocalizationSearchKeywordsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppCustomProductPageLocalizationSearchKeywordsLinkagesResponse result = check client->getSearchKeywordsRelForProductPageLoc("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appKeywords",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageLocalizations/123456/relationships/searchKeywords"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageLocalizations/123456/relationships/searchKeywords"
  }
}
```

</div>
</details>

<details>
<summary>listAppPreviewSetsForProductPageLoc</summary>

<div>

Retrieves a list of app preview sets.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app preview set |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppPreviewSetsForProductPageLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppPreviewSetsResponse|error`

**Sample code:**

```ballerina
appstore:AppPreviewSetsResponse result = check client->listAppPreviewSetsForProductPageLoc("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appPreviewSets",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageLocalizations/123456/appPreviewSets"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageLocalizations/123456/appPreviewSets"
  }
}
```

</div>
</details>

<details>
<summary>listAppScreenshotSetsForPageLoc</summary>

<div>

Retrieves a list of app screenshot sets.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app screenshot set |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppScreenshotSetsForPageLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppScreenshotSetsResponse|error`

**Sample code:**

```ballerina
appstore:AppScreenshotSetsResponse result = check client->listAppScreenshotSetsForPageLoc("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appScreenshotSets",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageLocalizations/123456/appScreenshotSets"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageLocalizations/123456/appScreenshotSets"
  }
}
```

</div>
</details>

<details>
<summary>listPlacementsForProductPageLoc</summary>

<div>

Retrieves a list of app asset library placements.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app asset library placement |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListPlacementsForProductPageLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppAssetLibraryPlacementsResponse|error`

**Sample code:**

```ballerina
appstore:AppAssetLibraryPlacementsResponse result = check client->listPlacementsForProductPageLoc("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appAssetLibraryPlacements",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageLocalizations/123456/placements"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageLocalizations/123456/placements"
  }
}
```

</div>
</details>

<details>
<summary>listSearchKeywordsForProductPageLoc</summary>

<div>

Retrieves a list of app keywords.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app keyword |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListSearchKeywordsForProductPageLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppKeywordsResponse|error`

**Sample code:**

```ballerina
appstore:AppKeywordsResponse result = check client->listSearchKeywordsForProductPageLoc("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appKeywords",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageLocalizations/123456/searchKeywords"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageLocalizations/123456/searchKeywords"
  }
}
```

</div>
</details>

<details>
<summary>removeSearchKeywordsRelForPageLoc</summary>

<div>

Removes one or more related resources from a app custom product page localization relationship.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app custom product page localization |
| `payload` | <code>AppCustomProductPageLocalizationSearchKeywordsLinkagesRequest</code> | Yes | The app custom product page localization representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
appstore:AppCustomProductPageLocalizationSearchKeywordsLinkagesRequest payload = {data: [{id: "123456", 'type: "appKeywords"}]};
check client->removeSearchKeywordsRelForPageLoc("123456", payload);
```

</div>
</details>

#### App Custom Product Page Versions

<details>
<summary>getAppCustomProductPageLocsRelForVer</summary>

<div>

Retrieves the related app custom product page version app custom product page localizations linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app custom product page version app custom product page localizations linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppCustomProductPageLocsRelForVerQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppCustomProductPageVersionAppCustomProductPageLocalizationsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppCustomProductPageVersionAppCustomProductPageLocalizationsLinkagesResponse result = check client->getAppCustomProductPageLocsRelForVer("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appCustomProductPageLocalizations",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageVersions/123456/relationships/appCustomProductPageLocalizations"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageVersions/123456/relationships/appCustomProductPageLocalizations"
  }
}
```

</div>
</details>

<details>
<summary>listAppCustomProductPageLocsForVer</summary>

<div>

Retrieves a list of app custom product page localizations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app custom product page localization |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppCustomProductPageLocsForVerQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppCustomProductPageLocalizationsResponse|error`

**Sample code:**

```ballerina
appstore:AppCustomProductPageLocalizationsResponse result = check client->listAppCustomProductPageLocsForVer("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appCustomProductPageLocalizations",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageVersions/123456/appCustomProductPageLocalizations"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPageVersions/123456/appCustomProductPageLocalizations"
  }
}
```

</div>
</details>

#### App Custom Product Pages

<details>
<summary>getAppCustomProductPageVersRelForPage</summary>

<div>

Retrieves the related app custom product page app custom product page versions linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app custom product page app custom product page versions linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppCustomProductPageVersRelForPageQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppCustomProductPageAppCustomProductPageVersionsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppCustomProductPageAppCustomProductPageVersionsLinkagesResponse result = check client->getAppCustomProductPageVersRelForPage("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appCustomProductPageVersions",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPages/123456/relationships/appCustomProductPageVersions"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPages/123456/relationships/appCustomProductPageVersions"
  }
}
```

</div>
</details>

<details>
<summary>listAppCustomProductPageVersForPage</summary>

<div>

Retrieves a list of app custom product page versions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app custom product page version |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppCustomProductPageVersForPageQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppCustomProductPageVersionsResponse|error`

**Sample code:**

```ballerina
appstore:AppCustomProductPageVersionsResponse result = check client->listAppCustomProductPageVersForPage("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appCustomProductPageVersions",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPages/123456/appCustomProductPageVersions"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appCustomProductPages/123456/appCustomProductPageVersions"
  }
}
```

</div>
</details>

#### App Encryption Declarations

<details>
<summary>getAppEncryptionDeclDocumentRel</summary>

<div>

Retrieves the details of a specific app encryption declaration app encryption declaration document linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app encryption declaration app encryption declaration document linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppEncryptionDeclarationAppEncryptionDeclarationDocumentLinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppEncryptionDeclarationAppEncryptionDeclarationDocumentLinkageResponse result = check client->getAppEncryptionDeclDocumentRel("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appEncryptionDeclarationDocuments",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appEncryptionDeclarations/123456/relationships/appEncryptionDeclarationDocument"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appEncryptionDeclarations/123456/relationships/appEncryptionDeclarationDocument"
  }
}
```

</div>
</details>

<details>
<summary>listAppEncryptionDeclDocumentForDecl</summary>

<div>

Retrieves the related app encryption declaration document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app encryption declaration document |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppEncryptionDeclDocumentForDeclQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppEncryptionDeclarationDocumentResponse|error`

**Sample code:**

```ballerina
appstore:AppEncryptionDeclarationDocumentResponse result = check client->listAppEncryptionDeclDocumentForDecl("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appEncryptionDeclarationDocuments",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appEncryptionDeclarations/123456/appEncryptionDeclarationDocument"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appEncryptionDeclarations/123456/appEncryptionDeclarationDocument"
  }
}
```

</div>
</details>

#### App Event Localizations

<details>
<summary>getAppEventScreenshotsRelForEventLoc</summary>

<div>

Retrieves the related app event localization app event screenshots linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app event localization app event screenshots linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppEventScreenshotsRelForEventLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppEventLocalizationAppEventScreenshotsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppEventLocalizationAppEventScreenshotsLinkagesResponse result = check client->getAppEventScreenshotsRelForEventLoc("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appEventScreenshots",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appEventLocalizations/123456/relationships/appEventScreenshots"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appEventLocalizations/123456/relationships/appEventScreenshots"
  }
}
```

</div>
</details>

<details>
<summary>getAppEventVideoClipsRelForEventLoc</summary>

<div>

Retrieves the related app event localization app event video clips linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app event localization app event video clips linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppEventVideoClipsRelForEventLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppEventLocalizationAppEventVideoClipsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppEventLocalizationAppEventVideoClipsLinkagesResponse result = check client->getAppEventVideoClipsRelForEventLoc("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appEventVideoClips",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appEventLocalizations/123456/relationships/appEventVideoClips"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appEventLocalizations/123456/relationships/appEventVideoClips"
  }
}
```

</div>
</details>

<details>
<summary>getPlacementsRelForAppEventLoc</summary>

<div>

Retrieves the related app event localization placements linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app event localization placements linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetPlacementsRelForAppEventLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppEventLocalizationPlacementsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppEventLocalizationPlacementsLinkagesResponse result = check client->getPlacementsRelForAppEventLoc("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appAssetLibraryPlacements",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appEventLocalizations/123456/relationships/placements"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appEventLocalizations/123456/relationships/placements"
  }
}
```

</div>
</details>

<details>
<summary>listAppEventScreenshotsForAppEventLoc</summary>

<div>

Retrieves a list of app event screenshots.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app event screenshot |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppEventScreenshotsForAppEventLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppEventScreenshotsResponse|error`

**Sample code:**

```ballerina
appstore:AppEventScreenshotsResponse result = check client->listAppEventScreenshotsForAppEventLoc("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appEventScreenshots",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appEventLocalizations/123456/appEventScreenshots"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appEventLocalizations/123456/appEventScreenshots"
  }
}
```

</div>
</details>

<details>
<summary>listAppEventVideoClipsForAppEventLoc</summary>

<div>

Retrieves a list of app event video clips.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app event video clip |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppEventVideoClipsForAppEventLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppEventVideoClipsResponse|error`

**Sample code:**

```ballerina
appstore:AppEventVideoClipsResponse result = check client->listAppEventVideoClipsForAppEventLoc("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appEventVideoClips",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appEventLocalizations/123456/appEventVideoClips"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appEventLocalizations/123456/appEventVideoClips"
  }
}
```

</div>
</details>

<details>
<summary>listPlacementsForAppEventLocalization</summary>

<div>

Retrieves a list of app asset library placements.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app asset library placement |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListPlacementsForAppEventLocalizationQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppAssetLibraryPlacementsResponse|error`

**Sample code:**

```ballerina
appstore:AppAssetLibraryPlacementsResponse result = check client->listPlacementsForAppEventLocalization("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appAssetLibraryPlacements",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appEventLocalizations/123456/placements"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appEventLocalizations/123456/placements"
  }
}
```

</div>
</details>

#### App Events

<details>
<summary>getLocalizationsRelForAppEvent</summary>

<div>

Retrieves the related app event localizations linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app event localizations linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetLocalizationsRelForAppEventQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppEventLocalizationsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppEventLocalizationsLinkagesResponse result = check client->getLocalizationsRelForAppEvent("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appEventLocalizations",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appEvents/123456/relationships/localizations"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appEvents/123456/relationships/localizations"
  }
}
```

</div>
</details>

<details>
<summary>listLocalizationsForAppEvent</summary>

<div>

Retrieves a list of app event localizations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app event localization |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListLocalizationsForAppEventQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppEventLocalizationsResponse|error`

**Sample code:**

```ballerina
appstore:AppEventLocalizationsResponse result = check client->listLocalizationsForAppEvent("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appEventLocalizations",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appEvents/123456/localizations"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appEvents/123456/localizations"
  }
}
```

</div>
</details>

#### App Infos

<details>
<summary>getAgeRatingDeclarationRelForAppInfo</summary>

<div>

Retrieves the details of a specific app info age rating declaration linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app info age rating declaration linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppInfoAgeRatingDeclarationLinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppInfoAgeRatingDeclarationLinkageResponse result = check client->getAgeRatingDeclarationRelForAppInfo("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "ageRatingDeclarations",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/relationships/ageRatingDeclaration"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/relationships/ageRatingDeclaration"
  }
}
```

</div>
</details>

<details>
<summary>getAppInfoLocalizationsRelForAppInfo</summary>

<div>

Retrieves the related app info app info localizations linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app info app info localizations linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppInfoLocalizationsRelForAppInfoQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppInfoAppInfoLocalizationsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppInfoAppInfoLocalizationsLinkagesResponse result = check client->getAppInfoLocalizationsRelForAppInfo("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appInfoLocalizations",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/relationships/appInfoLocalizations"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/relationships/appInfoLocalizations"
  }
}
```

</div>
</details>

<details>
<summary>getPrimaryCategoryRelForAppInfo</summary>

<div>

Retrieves the details of a specific app info primary category linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app info primary category linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppInfoPrimaryCategoryLinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppInfoPrimaryCategoryLinkageResponse result = check client->getPrimaryCategoryRelForAppInfo("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appCategories",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/relationships/primaryCategory"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/relationships/primaryCategory"
  }
}
```

</div>
</details>

<details>
<summary>getPrimarySubcategoryOneRelForAppInfo</summary>

<div>

Retrieves the details of a specific app info primary subcategory one linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app info primary subcategory one linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppInfoPrimarySubcategoryOneLinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppInfoPrimarySubcategoryOneLinkageResponse result = check client->getPrimarySubcategoryOneRelForAppInfo("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appCategories",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/relationships/primarySubcategoryOne"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/relationships/primarySubcategoryOne"
  }
}
```

</div>
</details>

<details>
<summary>getPrimarySubcategoryTwoRelForAppInfo</summary>

<div>

Retrieves the details of a specific app info primary subcategory two linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app info primary subcategory two linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppInfoPrimarySubcategoryTwoLinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppInfoPrimarySubcategoryTwoLinkageResponse result = check client->getPrimarySubcategoryTwoRelForAppInfo("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appCategories",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/relationships/primarySubcategoryTwo"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/relationships/primarySubcategoryTwo"
  }
}
```

</div>
</details>

<details>
<summary>getSecondaryCategoryRelForAppInfo</summary>

<div>

Retrieves the details of a specific app info secondary category linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app info secondary category linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppInfoSecondaryCategoryLinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppInfoSecondaryCategoryLinkageResponse result = check client->getSecondaryCategoryRelForAppInfo("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appCategories",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/relationships/secondaryCategory"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/relationships/secondaryCategory"
  }
}
```

</div>
</details>

<details>
<summary>getSecondarySubcategoryOneRelForInfo</summary>

<div>

Retrieves the details of a specific app info secondary subcategory one linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app info secondary subcategory one linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppInfoSecondarySubcategoryOneLinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppInfoSecondarySubcategoryOneLinkageResponse result = check client->getSecondarySubcategoryOneRelForInfo("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appCategories",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/relationships/secondarySubcategoryOne"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/relationships/secondarySubcategoryOne"
  }
}
```

</div>
</details>

<details>
<summary>getSecondarySubcategoryTwoRelForInfo</summary>

<div>

Retrieves the details of a specific app info secondary subcategory two linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app info secondary subcategory two linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppInfoSecondarySubcategoryTwoLinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppInfoSecondarySubcategoryTwoLinkageResponse result = check client->getSecondarySubcategoryTwoRelForInfo("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appCategories",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/relationships/secondarySubcategoryTwo"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/relationships/secondarySubcategoryTwo"
  }
}
```

</div>
</details>

<details>
<summary>getTerritoryAgeRatingsRelForAppInfo</summary>

<div>

Retrieves the related app info territory age ratings linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app info territory age ratings linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetTerritoryAgeRatingsRelForAppInfoQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppInfoTerritoryAgeRatingsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppInfoTerritoryAgeRatingsLinkagesResponse result = check client->getTerritoryAgeRatingsRelForAppInfo("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "territoryAgeRatings",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/relationships/territoryAgeRatings"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/relationships/territoryAgeRatings"
  }
}
```

</div>
</details>

<details>
<summary>listAgeRatingDeclarationForAppInfo</summary>

<div>

Retrieves the related age rating declaration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested age rating declaration |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAgeRatingDeclarationForAppInfoQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AgeRatingDeclarationResponse|error`

**Sample code:**

```ballerina
appstore:AgeRatingDeclarationResponse result = check client->listAgeRatingDeclarationForAppInfo("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "ageRatingDeclarations",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/ageRatingDeclaration"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/ageRatingDeclaration"
  }
}
```

</div>
</details>

<details>
<summary>listAppInfoLocalizationsForAppInfo</summary>

<div>

Retrieves a list of app info localizations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app info localization |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppInfoLocalizationsForAppInfoQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppInfoLocalizationsResponse|error`

**Sample code:**

```ballerina
appstore:AppInfoLocalizationsResponse result = check client->listAppInfoLocalizationsForAppInfo("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appInfoLocalizations",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/appInfoLocalizations"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/appInfoLocalizations"
  }
}
```

</div>
</details>

<details>
<summary>listPrimaryCategoryForAppInfo</summary>

<div>

Retrieves the related app category.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app category |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListPrimaryCategoryForAppInfoQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppCategoryResponse|error`

**Sample code:**

```ballerina
appstore:AppCategoryResponse result = check client->listPrimaryCategoryForAppInfo("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appCategories",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/primaryCategory"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/primaryCategory"
  }
}
```

</div>
</details>

<details>
<summary>listPrimarySubcategoryOneForAppInfo</summary>

<div>

Retrieves the related app category.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app category |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListPrimarySubcategoryOneForAppInfoQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppCategoryResponse|error`

**Sample code:**

```ballerina
appstore:AppCategoryResponse result = check client->listPrimarySubcategoryOneForAppInfo("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appCategories",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/primarySubcategoryOne"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/primarySubcategoryOne"
  }
}
```

</div>
</details>

<details>
<summary>listPrimarySubcategoryTwoForAppInfo</summary>

<div>

Retrieves the related app category.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app category |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListPrimarySubcategoryTwoForAppInfoQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppCategoryResponse|error`

**Sample code:**

```ballerina
appstore:AppCategoryResponse result = check client->listPrimarySubcategoryTwoForAppInfo("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appCategories",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/primarySubcategoryTwo"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/primarySubcategoryTwo"
  }
}
```

</div>
</details>

<details>
<summary>listSecondaryCategoryForAppInfo</summary>

<div>

Retrieves the related app category.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app category |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListSecondaryCategoryForAppInfoQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppCategoryResponse|error`

**Sample code:**

```ballerina
appstore:AppCategoryResponse result = check client->listSecondaryCategoryForAppInfo("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appCategories",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/secondaryCategory"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/secondaryCategory"
  }
}
```

</div>
</details>

<details>
<summary>listSecondarySubcategoryOneForAppInfo</summary>

<div>

Retrieves the related app category.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app category |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListSecondarySubcategoryOneForAppInfoQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppCategoryResponse|error`

**Sample code:**

```ballerina
appstore:AppCategoryResponse result = check client->listSecondarySubcategoryOneForAppInfo("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appCategories",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/secondarySubcategoryOne"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/secondarySubcategoryOne"
  }
}
```

</div>
</details>

<details>
<summary>listSecondarySubcategoryTwoForAppInfo</summary>

<div>

Retrieves the related app category.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app category |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListSecondarySubcategoryTwoForAppInfoQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppCategoryResponse|error`

**Sample code:**

```ballerina
appstore:AppCategoryResponse result = check client->listSecondarySubcategoryTwoForAppInfo("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appCategories",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/secondarySubcategoryTwo"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/secondarySubcategoryTwo"
  }
}
```

</div>
</details>

<details>
<summary>listTerritoryAgeRatingsForAppInfo</summary>

<div>

Retrieves a list of territory age ratings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested territory age rating |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListTerritoryAgeRatingsForAppInfoQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `TerritoryAgeRatingsResponse|error`

**Sample code:**

```ballerina
appstore:TerritoryAgeRatingsResponse result = check client->listTerritoryAgeRatingsForAppInfo("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "territoryAgeRatings",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/territoryAgeRatings"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appInfos/123456/territoryAgeRatings"
  }
}
```

</div>
</details>

#### App Preview Sets

<details>
<summary>getAppPreviewsRelForAppPreviewSet</summary>

<div>

Retrieves the related app preview set app previews linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app preview set app previews linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppPreviewsRelForAppPreviewSetQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppPreviewSetAppPreviewsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppPreviewSetAppPreviewsLinkagesResponse result = check client->getAppPreviewsRelForAppPreviewSet("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appPreviews",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appPreviewSets/123456/relationships/appPreviews"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appPreviewSets/123456/relationships/appPreviews"
  }
}
```

</div>
</details>

<details>
<summary>listAppPreviewsForAppPreviewSet</summary>

<div>

Retrieves a list of app previews.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app preview |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppPreviewsForAppPreviewSetQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppPreviewsResponse|error`

**Sample code:**

```ballerina
appstore:AppPreviewsResponse result = check client->listAppPreviewsForAppPreviewSet("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appPreviews",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appPreviewSets/123456/appPreviews"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appPreviewSets/123456/appPreviews"
  }
}
```

</div>
</details>

<details>
<summary>replaceAppPreviewsRelForAppPreviewSet</summary>

<div>

Performs the replaceAppPreviewsRelForAppPreviewSet operation on app preview sets.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app preview set |
| `payload` | <code>AppPreviewSetAppPreviewsLinkagesRequest</code> | Yes | The app preview set representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
appstore:AppPreviewSetAppPreviewsLinkagesRequest payload = {data: [{id: "123456", 'type: "appPreviews"}]};
check client->replaceAppPreviewsRelForAppPreviewSet("123456", payload);
```

</div>
</details>

#### App Price Points

<details>
<summary>getEqualizationsRelForAppPricePointV3</summary>

<div>

Retrieves the related app price point v3 equalizations linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app price point v3 equalizations linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetEqualizationsRelForAppPricePointV3Queries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppPricePointV3EqualizationsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppPricePointV3EqualizationsLinkagesResponse result = check client->getEqualizationsRelForAppPricePointV3("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appPricePoints",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v3/appPricePoints/123456/relationships/equalizations"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v3/appPricePoints/123456/relationships/equalizations"
  }
}
```

</div>
</details>

<details>
<summary>listEqualizationsForAppPricePointV3</summary>

<div>

Retrieves a list of app price points v3.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app price points v3 |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListEqualizationsForAppPricePointV3Queries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppPricePointsV3Response|error`

**Sample code:**

```ballerina
appstore:AppPricePointsV3Response result = check client->listEqualizationsForAppPricePointV3("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appPricePoints",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v3/appPricePoints/123456/equalizations"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v3/appPricePoints/123456/equalizations"
  }
}
```

</div>
</details>

#### App Price Schedules

<details>
<summary>getAutomaticPricesRelForPriceSchedule</summary>

<div>

Retrieves the related app price schedule automatic prices linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app price schedule automatic prices linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAutomaticPricesRelForPriceScheduleQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppPriceScheduleAutomaticPricesLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppPriceScheduleAutomaticPricesLinkagesResponse result = check client->getAutomaticPricesRelForPriceSchedule("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appPrices",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appPriceSchedules/123456/relationships/automaticPrices"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appPriceSchedules/123456/relationships/automaticPrices"
  }
}
```

</div>
</details>

<details>
<summary>getBaseTerritoryRelForPriceSchedule</summary>

<div>

Retrieves the details of a specific app price schedule base territory linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app price schedule base territory linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppPriceScheduleBaseTerritoryLinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppPriceScheduleBaseTerritoryLinkageResponse result = check client->getBaseTerritoryRelForPriceSchedule("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "territories",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appPriceSchedules/123456/relationships/baseTerritory"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appPriceSchedules/123456/relationships/baseTerritory"
  }
}
```

</div>
</details>

<details>
<summary>getManualPricesRelForAppPriceSchedule</summary>

<div>

Retrieves the related app price schedule manual prices linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app price schedule manual prices linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetManualPricesRelForAppPriceScheduleQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppPriceScheduleManualPricesLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppPriceScheduleManualPricesLinkagesResponse result = check client->getManualPricesRelForAppPriceSchedule("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appPrices",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appPriceSchedules/123456/relationships/manualPrices"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appPriceSchedules/123456/relationships/manualPrices"
  }
}
```

</div>
</details>

<details>
<summary>listAutomaticPricesForPriceSchedule</summary>

<div>

Retrieves a list of app prices v2.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app prices v2 |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAutomaticPricesForPriceScheduleQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppPricesV2Response|error`

**Sample code:**

```ballerina
appstore:AppPricesV2Response result = check client->listAutomaticPricesForPriceSchedule("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appPrices",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appPriceSchedules/123456/automaticPrices"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appPriceSchedules/123456/automaticPrices"
  }
}
```

</div>
</details>

<details>
<summary>listBaseTerritoryForAppPriceSchedule</summary>

<div>

Retrieves the related territory.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested territory |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBaseTerritoryForAppPriceScheduleQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `TerritoryResponse|error`

**Sample code:**

```ballerina
appstore:TerritoryResponse result = check client->listBaseTerritoryForAppPriceSchedule("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "territories",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appPriceSchedules/123456/baseTerritory"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appPriceSchedules/123456/baseTerritory"
  }
}
```

</div>
</details>

<details>
<summary>listManualPricesForAppPriceSchedule</summary>

<div>

Retrieves a list of app prices v2.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app prices v2 |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListManualPricesForAppPriceScheduleQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppPricesV2Response|error`

**Sample code:**

```ballerina
appstore:AppPricesV2Response result = check client->listManualPricesForAppPriceSchedule("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appPrices",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appPriceSchedules/123456/manualPrices"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appPriceSchedules/123456/manualPrices"
  }
}
```

</div>
</details>

#### App Screenshot Sets

<details>
<summary>getAppScreenshotsRelForScreenshotSet</summary>

<div>

Retrieves the related app screenshot set app screenshots linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app screenshot set app screenshots linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppScreenshotsRelForScreenshotSetQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppScreenshotSetAppScreenshotsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppScreenshotSetAppScreenshotsLinkagesResponse result = check client->getAppScreenshotsRelForScreenshotSet("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appScreenshots",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appScreenshotSets/123456/relationships/appScreenshots"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appScreenshotSets/123456/relationships/appScreenshots"
  }
}
```

</div>
</details>

<details>
<summary>listAppScreenshotsForAppScreenshotSet</summary>

<div>

Retrieves a list of app screenshots.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app screenshot |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppScreenshotsForAppScreenshotSetQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppScreenshotsResponse|error`

**Sample code:**

```ballerina
appstore:AppScreenshotsResponse result = check client->listAppScreenshotsForAppScreenshotSet("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appScreenshots",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appScreenshotSets/123456/appScreenshots"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appScreenshotSets/123456/appScreenshots"
  }
}
```

</div>
</details>

<details>
<summary>replaceAppScreenshotsRelForSet</summary>

<div>

Performs the replaceAppScreenshotsRelForSet operation on app screenshot sets.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app screenshot set |
| `payload` | <code>AppScreenshotSetAppScreenshotsLinkagesRequest</code> | Yes | The app screenshot set representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
appstore:AppScreenshotSetAppScreenshotsLinkagesRequest payload = {data: [{id: "123456", 'type: "appScreenshots"}]};
check client->replaceAppScreenshotsRelForSet("123456", payload);
```

</div>
</details>

#### App Store Review Details

<details>
<summary>getAppStoreReviewAttachmentsRel</summary>

<div>

Retrieves the related app store review detail app store review attachments linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store review detail app store review attachments linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppStoreReviewAttachmentsRelQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppStoreReviewDetailAppStoreReviewAttachmentsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreReviewDetailAppStoreReviewAttachmentsLinkagesResponse result = check client->getAppStoreReviewAttachmentsRel("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appStoreReviewAttachments",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appStoreReviewDetails/123456/relationships/appStoreReviewAttachments"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreReviewDetails/123456/relationships/appStoreReviewAttachments"
  }
}
```

</div>
</details>

<details>
<summary>listAppStoreReviewAttachments</summary>

<div>

Retrieves a list of app store review attachments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store review attachment |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppStoreReviewAttachmentsQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppStoreReviewAttachmentsResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreReviewAttachmentsResponse result = check client->listAppStoreReviewAttachments("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appStoreReviewAttachments",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appStoreReviewDetails/123456/appStoreReviewAttachments"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreReviewDetails/123456/appStoreReviewAttachments"
  }
}
```

</div>
</details>

#### App Store Version Experiment Treatment Localizations

<details>
<summary>getAppPreviewSetsRelForExperTreatLoc</summary>

<div>

Retrieves the related app store version experiment treatment localization app preview sets linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version experiment treatment localization app preview sets linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppPreviewSetsRelForExperTreatLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppStoreVersionExperimentTreatmentLocalizationAppPreviewSetsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionExperimentTreatmentLocalizationAppPreviewSetsLinkagesResponse result = check client->getAppPreviewSetsRelForExperTreatLoc("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appPreviewSets",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperimentTreatmentLocalizations/123456/relationships/appPreviewSets"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperimentTreatmentLocalizations/123456/relationships/appPreviewSets"
  }
}
```

</div>
</details>

<details>
<summary>getAppScreenshotSetsRelForTreatLoc</summary>

<div>

Retrieves the related app store version experiment treatment localization app screenshot sets linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version experiment treatment localization app screenshot sets linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppScreenshotSetsRelForTreatLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppStoreVersionExperimentTreatmentLocalizationAppScreenshotSetsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionExperimentTreatmentLocalizationAppScreenshotSetsLinkagesResponse result = check client->getAppScreenshotSetsRelForTreatLoc("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appScreenshotSets",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperimentTreatmentLocalizations/123456/relationships/appScreenshotSets"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperimentTreatmentLocalizations/123456/relationships/appScreenshotSets"
  }
}
```

</div>
</details>

<details>
<summary>getPlacementsRelForExperTreatmentLoc</summary>

<div>

Retrieves the related app store version experiment treatment localization placements linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version experiment treatment localization placements linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetPlacementsRelForExperTreatmentLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppStoreVersionExperimentTreatmentLocalizationPlacementsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionExperimentTreatmentLocalizationPlacementsLinkagesResponse result = check client->getPlacementsRelForExperTreatmentLoc("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appAssetLibraryPlacements",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperimentTreatmentLocalizations/123456/relationships/placements"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperimentTreatmentLocalizations/123456/relationships/placements"
  }
}
```

</div>
</details>

<details>
<summary>listAppPreviewSetsForExperTreatLoc</summary>

<div>

Retrieves a list of app preview sets.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app preview set |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppPreviewSetsForExperTreatLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppPreviewSetsResponse|error`

**Sample code:**

```ballerina
appstore:AppPreviewSetsResponse result = check client->listAppPreviewSetsForExperTreatLoc("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appPreviewSets",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperimentTreatmentLocalizations/123456/appPreviewSets"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperimentTreatmentLocalizations/123456/appPreviewSets"
  }
}
```

</div>
</details>

<details>
<summary>listAppScreenshotSetsForExperTreatLoc</summary>

<div>

Retrieves a list of app screenshot sets.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app screenshot set |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppScreenshotSetsForExperTreatLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppScreenshotSetsResponse|error`

**Sample code:**

```ballerina
appstore:AppScreenshotSetsResponse result = check client->listAppScreenshotSetsForExperTreatLoc("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appScreenshotSets",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperimentTreatmentLocalizations/123456/appScreenshotSets"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperimentTreatmentLocalizations/123456/appScreenshotSets"
  }
}
```

</div>
</details>

<details>
<summary>listPlacementsForExperTreatmentLoc</summary>

<div>

Retrieves a list of app asset library placements.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app asset library placement |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListPlacementsForExperTreatmentLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppAssetLibraryPlacementsResponse|error`

**Sample code:**

```ballerina
appstore:AppAssetLibraryPlacementsResponse result = check client->listPlacementsForExperTreatmentLoc("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appAssetLibraryPlacements",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperimentTreatmentLocalizations/123456/placements"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperimentTreatmentLocalizations/123456/placements"
  }
}
```

</div>
</details>

#### App Store Version Experiment Treatments

<details>
<summary>getAppStoreVersionExperTreatLocsRel</summary>

<div>

Retrieves the related app store version experiment treatment app store version experiment treatment localizations linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version experiment treatment app store version experiment treatment localizations linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppStoreVersionExperTreatLocsRelQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppStoreVersionExperimentTreatmentAppStoreVersionExperimentTreatmentLocalizationsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionExperimentTreatmentAppStoreVersionExperimentTreatmentLocalizationsLinkagesResponse result = check client->getAppStoreVersionExperTreatLocsRel("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appStoreVersionExperimentTreatmentLocalizations",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperimentTreatments/123456/relationships/appStoreVersionExperimentTreatmentLocalizations"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperimentTreatments/123456/relationships/appStoreVersionExperimentTreatmentLocalizations"
  }
}
```

</div>
</details>

<details>
<summary>listAppStoreVerExperTreatLocsForTreat</summary>

<div>

Retrieves a list of app store version experiment treatment localizations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version experiment treatment localization |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppStoreVerExperTreatLocsForTreatQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppStoreVersionExperimentTreatmentLocalizationsResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionExperimentTreatmentLocalizationsResponse result = check client->listAppStoreVerExperTreatLocsForTreat("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appStoreVersionExperimentTreatmentLocalizations",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperimentTreatments/123456/appStoreVersionExperimentTreatmentLocalizations"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionExperimentTreatments/123456/appStoreVersionExperimentTreatmentLocalizations"
  }
}
```

</div>
</details>

#### App Store Version Experiments

<details>
<summary>getAppStoreVersionExperTreatsRelV2</summary>

<div>

Retrieves the related app store version experiment v2 app store version experiment treatments linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version experiment v2 app store version experiment treatments linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppStoreVersionExperTreatsRelV2Queries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppStoreVersionExperimentV2AppStoreVersionExperimentTreatmentsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionExperimentV2AppStoreVersionExperimentTreatmentsLinkagesResponse result = check client->getAppStoreVersionExperTreatsRelV2("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appStoreVersionExperimentTreatments",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v2/appStoreVersionExperiments/123456/relationships/appStoreVersionExperimentTreatments"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v2/appStoreVersionExperiments/123456/relationships/appStoreVersionExperimentTreatments"
  }
}
```

</div>
</details>

<details>
<summary>listAppStoreVerExperTreatsForExperV2</summary>

<div>

Retrieves a list of app store version experiment treatments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version experiment treatment |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppStoreVerExperTreatsForExperV2Queries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppStoreVersionExperimentTreatmentsResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionExperimentTreatmentsResponse result = check client->listAppStoreVerExperTreatsForExperV2("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appStoreVersionExperimentTreatments",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v2/appStoreVersionExperiments/123456/appStoreVersionExperimentTreatments"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v2/appStoreVersionExperiments/123456/appStoreVersionExperimentTreatments"
  }
}
```

</div>
</details>

#### App Store Version Localizations

<details>
<summary>addSearchKeywordsRelForAppStoreVerLoc</summary>

<div>

Adds one or more related resources to a app store version localization relationship.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version localization |
| `payload` | <code>AppStoreVersionLocalizationSearchKeywordsLinkagesRequest</code> | Yes | The app store version localization representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
appstore:AppStoreVersionLocalizationSearchKeywordsLinkagesRequest payload = {data: [{id: "123456", 'type: "appKeywords"}]};
check client->addSearchKeywordsRelForAppStoreVerLoc("123456", payload);
```

</div>
</details>

<details>
<summary>getAppPreviewSetsRelForAppStoreVerLoc</summary>

<div>

Retrieves the related app store version localization app preview sets linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version localization app preview sets linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppPreviewSetsRelForAppStoreVerLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppStoreVersionLocalizationAppPreviewSetsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionLocalizationAppPreviewSetsLinkagesResponse result = check client->getAppPreviewSetsRelForAppStoreVerLoc("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appPreviewSets",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionLocalizations/123456/relationships/appPreviewSets"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionLocalizations/123456/relationships/appPreviewSets"
  }
}
```

</div>
</details>

<details>
<summary>getAppScreenshotSetsRelForStoreVerLoc</summary>

<div>

Retrieves the related app store version localization app screenshot sets linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version localization app screenshot sets linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppScreenshotSetsRelForStoreVerLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppStoreVersionLocalizationAppScreenshotSetsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionLocalizationAppScreenshotSetsLinkagesResponse result = check client->getAppScreenshotSetsRelForStoreVerLoc("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appScreenshotSets",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionLocalizations/123456/relationships/appScreenshotSets"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionLocalizations/123456/relationships/appScreenshotSets"
  }
}
```

</div>
</details>

<details>
<summary>getPlacementsRelForAppStoreVersionLoc</summary>

<div>

Retrieves the related app store version localization placements linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version localization placements linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetPlacementsRelForAppStoreVersionLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppStoreVersionLocalizationPlacementsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionLocalizationPlacementsLinkagesResponse result = check client->getPlacementsRelForAppStoreVersionLoc("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appAssetLibraryPlacements",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionLocalizations/123456/relationships/placements"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionLocalizations/123456/relationships/placements"
  }
}
```

</div>
</details>

<details>
<summary>getSearchKeywordsRelForAppStoreVerLoc</summary>

<div>

Retrieves the related app store version localization search keywords linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version localization search keywords linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetSearchKeywordsRelForAppStoreVerLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppStoreVersionLocalizationSearchKeywordsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionLocalizationSearchKeywordsLinkagesResponse result = check client->getSearchKeywordsRelForAppStoreVerLoc("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appKeywords",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionLocalizations/123456/relationships/searchKeywords"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionLocalizations/123456/relationships/searchKeywords"
  }
}
```

</div>
</details>

<details>
<summary>listAppPreviewSetsForAppStoreVerLoc</summary>

<div>

Retrieves a list of app preview sets.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app preview set |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppPreviewSetsForAppStoreVerLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppPreviewSetsResponse|error`

**Sample code:**

```ballerina
appstore:AppPreviewSetsResponse result = check client->listAppPreviewSetsForAppStoreVerLoc("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appPreviewSets",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionLocalizations/123456/appPreviewSets"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionLocalizations/123456/appPreviewSets"
  }
}
```

</div>
</details>

<details>
<summary>listAppScreenshotSetsForStoreVerLoc</summary>

<div>

Retrieves a list of app screenshot sets.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app screenshot set |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppScreenshotSetsForStoreVerLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppScreenshotSetsResponse|error`

**Sample code:**

```ballerina
appstore:AppScreenshotSetsResponse result = check client->listAppScreenshotSetsForStoreVerLoc("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appScreenshotSets",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionLocalizations/123456/appScreenshotSets"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionLocalizations/123456/appScreenshotSets"
  }
}
```

</div>
</details>

<details>
<summary>listPlacementsForAppStoreVersionLoc</summary>

<div>

Retrieves a list of app asset library placements.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app asset library placement |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListPlacementsForAppStoreVersionLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppAssetLibraryPlacementsResponse|error`

**Sample code:**

```ballerina
appstore:AppAssetLibraryPlacementsResponse result = check client->listPlacementsForAppStoreVersionLoc("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appAssetLibraryPlacements",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionLocalizations/123456/placements"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionLocalizations/123456/placements"
  }
}
```

</div>
</details>

<details>
<summary>listSearchKeywordsForAppStoreVerLoc</summary>

<div>

Retrieves a list of app keywords.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app keyword |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListSearchKeywordsForAppStoreVerLocQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppKeywordsResponse|error`

**Sample code:**

```ballerina
appstore:AppKeywordsResponse result = check client->listSearchKeywordsForAppStoreVerLoc("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appKeywords",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionLocalizations/123456/searchKeywords"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersionLocalizations/123456/searchKeywords"
  }
}
```

</div>
</details>

<details>
<summary>removeSearchKeywordsRelForStoreVerLoc</summary>

<div>

Removes one or more related resources from a app store version localization relationship.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version localization |
| `payload` | <code>AppStoreVersionLocalizationSearchKeywordsLinkagesRequest</code> | Yes | The app store version localization representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
appstore:AppStoreVersionLocalizationSearchKeywordsLinkagesRequest payload = {data: [{id: "123456", 'type: "appKeywords"}]};
check client->removeSearchKeywordsRelForStoreVerLoc("123456", payload);
```

</div>
</details>

#### App Store Versions

<details>
<summary>getAlternativeDistPackageRelForVer</summary>

<div>

Retrieves the details of a specific app store version alternative distribution package linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version alternative distribution package linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppStoreVersionAlternativeDistributionPackageLinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionAlternativeDistributionPackageLinkageResponse result = check client->getAlternativeDistPackageRelForVer("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "alternativeDistributionPackages",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/relationships/alternativeDistributionPackage"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/relationships/alternativeDistributionPackage"
  }
}
```

</div>
</details>

<details>
<summary>getAppClipDefaultExpRelForAppStoreVer</summary>

<div>

Retrieves the details of a specific app store version app clip default experience linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version app clip default experience linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppStoreVersionAppClipDefaultExperienceLinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionAppClipDefaultExperienceLinkageResponse result = check client->getAppClipDefaultExpRelForAppStoreVer("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appClipDefaultExperiences",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/relationships/appClipDefaultExperience"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/relationships/appClipDefaultExperience"
  }
}
```

</div>
</details>

<details>
<summary>getAppStoreReviewDetailRelForStoreVer</summary>

<div>

Retrieves the details of a specific app store version app store review detail linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version app store review detail linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppStoreVersionAppStoreReviewDetailLinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionAppStoreReviewDetailLinkageResponse result = check client->getAppStoreReviewDetailRelForStoreVer("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appStoreReviewDetails",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/relationships/appStoreReviewDetail"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/relationships/appStoreReviewDetail"
  }
}
```

</div>
</details>

<details>
<summary>getAppStoreVerExpersV2RelForStoreVer</summary>

<div>

Retrieves the related app store version app store version experiments v2 linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version app store version experiments v2 linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppStoreVerExpersV2RelForStoreVerQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppStoreVersionAppStoreVersionExperimentsV2LinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionAppStoreVersionExperimentsV2LinkagesResponse result = check client->getAppStoreVerExpersV2RelForStoreVer("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appStoreVersionExperiments",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/relationships/appStoreVersionExperimentsV2"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/relationships/appStoreVersionExperimentsV2"
  }
}
```

</div>
</details>

<details>
<summary>getAppStoreVerLocsRelForAppStoreVer</summary>

<div>

Retrieves the related app store version app store version localizations linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version app store version localizations linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppStoreVerLocsRelForAppStoreVerQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppStoreVersionAppStoreVersionLocalizationsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionAppStoreVersionLocalizationsLinkagesResponse result = check client->getAppStoreVerLocsRelForAppStoreVer("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appStoreVersionLocalizations",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/relationships/appStoreVersionLocalizations"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/relationships/appStoreVersionLocalizations"
  }
}
```

</div>
</details>

<details>
<summary>getAppStoreVerPhasedReleaseRelForVer</summary>

<div>

Retrieves the details of a specific app store version app store version phased release linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version app store version phased release linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppStoreVersionAppStoreVersionPhasedReleaseLinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionAppStoreVersionPhasedReleaseLinkageResponse result = check client->getAppStoreVerPhasedReleaseRelForVer("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appStoreVersionPhasedReleases",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/relationships/appStoreVersionPhasedRelease"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/relationships/appStoreVersionPhasedRelease"
  }
}
```

</div>
</details>

<details>
<summary>getBuildRelForAppStoreVersion</summary>

<div>

Retrieves the details of a specific app store version build linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version build linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppStoreVersionBuildLinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionBuildLinkageResponse result = check client->getBuildRelForAppStoreVersion("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "builds",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/relationships/build"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/relationships/build"
  }
}
```

</div>
</details>

<details>
<summary>getCustomerReviewsRelForAppStoreVer</summary>

<div>

Retrieves the related app store version customer reviews linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version customer reviews linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetCustomerReviewsRelForAppStoreVerQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppStoreVersionCustomerReviewsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionCustomerReviewsLinkagesResponse result = check client->getCustomerReviewsRelForAppStoreVer("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "customerReviews",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/relationships/customerReviews"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/relationships/customerReviews"
  }
}
```

</div>
</details>

<details>
<summary>getRoutingAppCoverageRelForStoreVer</summary>

<div>

Retrieves the details of a specific app store version routing app coverage linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version routing app coverage linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppStoreVersionRoutingAppCoverageLinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionRoutingAppCoverageLinkageResponse result = check client->getRoutingAppCoverageRelForStoreVer("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "routingAppCoverages",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/relationships/routingAppCoverage"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/relationships/routingAppCoverage"
  }
}
```

</div>
</details>

<details>
<summary>listAlternativeDistPackageForStoreVer</summary>

<div>

Retrieves the related alternative distribution package.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested alternative distribution package |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAlternativeDistPackageForStoreVerQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AlternativeDistributionPackageResponse|error`

**Sample code:**

```ballerina
appstore:AlternativeDistributionPackageResponse result = check client->listAlternativeDistPackageForStoreVer("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "alternativeDistributionPackages",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/alternativeDistributionPackage"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/alternativeDistributionPackage"
  }
}
```

</div>
</details>

<details>
<summary>listAppClipDefaultExpForAppStoreVer</summary>

<div>

Retrieves the related app clip default experience.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app clip default experience |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppClipDefaultExpForAppStoreVerQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppClipDefaultExperienceResponse|error`

**Sample code:**

```ballerina
appstore:AppClipDefaultExperienceResponse result = check client->listAppClipDefaultExpForAppStoreVer("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appClipDefaultExperiences",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/appClipDefaultExperience"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/appClipDefaultExperience"
  }
}
```

</div>
</details>

<details>
<summary>listAppStoreReviewDetailForStoreVer</summary>

<div>

Retrieves the related app store review detail.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store review detail |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppStoreReviewDetailForStoreVerQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppStoreReviewDetailResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreReviewDetailResponse result = check client->listAppStoreReviewDetailForStoreVer("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appStoreReviewDetails",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/appStoreReviewDetail"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/appStoreReviewDetail"
  }
}
```

</div>
</details>

<details>
<summary>listAppStoreVerExpersV2ForAppStoreVer</summary>

<div>

Retrieves a list of app store version experiments v2.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version experiments v2 |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppStoreVerExpersV2ForAppStoreVerQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppStoreVersionExperimentsV2Response|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionExperimentsV2Response result = check client->listAppStoreVerExpersV2ForAppStoreVer("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appStoreVersionExperiments",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/appStoreVersionExperimentsV2"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/appStoreVersionExperimentsV2"
  }
}
```

</div>
</details>

<details>
<summary>listAppStoreVerLocsForAppStoreVer</summary>

<div>

Retrieves a list of app store version localizations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version localization |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppStoreVerLocsForAppStoreVerQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppStoreVersionLocalizationsResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionLocalizationsResponse result = check client->listAppStoreVerLocsForAppStoreVer("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appStoreVersionLocalizations",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/appStoreVersionLocalizations"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/appStoreVersionLocalizations"
  }
}
```

</div>
</details>

<details>
<summary>listAppStoreVerPhasedReleaseForVer</summary>

<div>

Retrieves the related app store version phased release.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version phased release |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppStoreVerPhasedReleaseForVerQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppStoreVersionPhasedReleaseWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionPhasedReleaseWithoutIncludesResponse result = check client->listAppStoreVerPhasedReleaseForVer("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appStoreVersionPhasedReleases",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/appStoreVersionPhasedRelease"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/appStoreVersionPhasedRelease"
  }
}
```

</div>
</details>

<details>
<summary>listBuildForAppStoreVersion</summary>

<div>

Retrieves the related build.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBuildForAppStoreVersionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BuildWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:BuildWithoutIncludesResponse result = check client->listBuildForAppStoreVersion("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "builds",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/build"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/build"
  }
}
```

</div>
</details>

<details>
<summary>listCustomerReviewsForAppStoreVersion</summary>

<div>

Retrieves a list of customer reviews.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested customer review |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListCustomerReviewsForAppStoreVersionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CustomerReviewsResponse|error`

**Sample code:**

```ballerina
appstore:CustomerReviewsResponse result = check client->listCustomerReviewsForAppStoreVersion("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "customerReviews",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/customerReviews"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/customerReviews"
  }
}
```

</div>
</details>

<details>
<summary>listRoutingAppCoverageForAppStoreVer</summary>

<div>

Retrieves the related routing app coverage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested routing app coverage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListRoutingAppCoverageForAppStoreVerQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `RoutingAppCoverageResponse|error`

**Sample code:**

```ballerina
appstore:RoutingAppCoverageResponse result = check client->listRoutingAppCoverageForAppStoreVer("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "routingAppCoverages",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/routingAppCoverage"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appStoreVersions/123456/routingAppCoverage"
  }
}
```

</div>
</details>

<details>
<summary>replaceAppClipDefaultExpRelForVersion</summary>

<div>

Performs the replaceAppClipDefaultExpRelForVersion operation on app store versions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version |
| `payload` | <code>AppStoreVersionAppClipDefaultExperienceLinkageRequest</code> | Yes | The app store version representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
appstore:AppStoreVersionAppClipDefaultExperienceLinkageRequest payload = {data: {id: "123456", 'type: "appClipDefaultExperiences"}};
check client->replaceAppClipDefaultExpRelForVersion("123456", payload);
```

</div>
</details>

<details>
<summary>replaceBuildRelForAppStoreVersion</summary>

<div>

Performs the replaceBuildRelForAppStoreVersion operation on app store versions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version |
| `payload` | <code>AppStoreVersionBuildLinkageRequest</code> | Yes | The app store version representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
appstore:AppStoreVersionBuildLinkageRequest payload = {data: {id: "123456", 'type: "builds"}};
check client->replaceBuildRelForAppStoreVersion("123456", payload);
```

</div>
</details>

#### App Tags

<details>
<summary>getTerritoriesRelationshipForAppTag</summary>

<div>

Retrieves the related app tag territories linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app tag territories linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetTerritoriesRelationshipForAppTagQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppTagTerritoriesLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppTagTerritoriesLinkagesResponse result = check client->getTerritoriesRelationshipForAppTag("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "territories",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appTags/123456/relationships/territories"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appTags/123456/relationships/territories"
  }
}
```

</div>
</details>

<details>
<summary>listTerritoriesForAppTag</summary>

<div>

Retrieves a list of territories.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested territory |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListTerritoriesForAppTagQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `TerritoriesResponse|error`

**Sample code:**

```ballerina
appstore:TerritoriesResponse result = check client->listTerritoriesForAppTag("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "territories",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/appTags/123456/territories"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/appTags/123456/territories"
  }
}
```

</div>
</details>

#### Apps

<details>
<summary>getAccessibilityDeclarationsRelForApp</summary>

<div>

Retrieves the related app accessibility declarations linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app accessibility declarations linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAccessibilityDeclarationsRelForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppAccessibilityDeclarationsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppAccessibilityDeclarationsLinkagesResponse result = check client->getAccessibilityDeclarationsRelForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "accessibilityDeclarations",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/accessibilityDeclarations"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/accessibilityDeclarations"
  }
}
```

</div>
</details>

<details>
<summary>getAlternativeDistKeyRelForApp</summary>

<div>

Retrieves the details of a specific app alternative distribution key linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app alternative distribution key linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppAlternativeDistributionKeyLinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppAlternativeDistributionKeyLinkageResponse result = check client->getAlternativeDistKeyRelForApp("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "alternativeDistributionKeys",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/alternativeDistributionKey"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/alternativeDistributionKey"
  }
}
```

</div>
</details>

<details>
<summary>getAnalyticsReportRequestsRelForApp</summary>

<div>

Retrieves the related app analytics report requests linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app analytics report requests linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAnalyticsReportRequestsRelForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppAnalyticsReportRequestsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppAnalyticsReportRequestsLinkagesResponse result = check client->getAnalyticsReportRequestsRelForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "analyticsReportRequests",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/analyticsReportRequests"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/analyticsReportRequests"
  }
}
```

</div>
</details>

<details>
<summary>getAndroidToIosAppMappingDetailsRel</summary>

<div>

Retrieves the related app android to iOS app mapping details linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app android to iOS app mapping details linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAndroidToIosAppMappingDetailsRelQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppAndroidToIosAppMappingDetailsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppAndroidToIosAppMappingDetailsLinkagesResponse result = check client->getAndroidToIosAppMappingDetailsRel("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "androidToIosAppMappingDetails",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/androidToIosAppMappingDetails"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/androidToIosAppMappingDetails"
  }
}
```

</div>
</details>

<details>
<summary>getAppAvailabilityV2RelForApp</summary>

<div>

Retrieves the details of a specific app app availability v2 linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app app availability v2 linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppAppAvailabilityV2LinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppAppAvailabilityV2LinkageResponse result = check client->getAppAvailabilityV2RelForApp("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appAvailabilities",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/appAvailabilityV2"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/appAvailabilityV2"
  }
}
```

</div>
</details>

<details>
<summary>getAppClipsRelationshipForApp</summary>

<div>

Retrieves the related app app clips linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app app clips linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppClipsRelationshipForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppAppClipsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppAppClipsLinkagesResponse result = check client->getAppClipsRelationshipForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appClips",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/appClips"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/appClips"
  }
}
```

</div>
</details>

<details>
<summary>getAppCustomProductPagesRelForApp</summary>

<div>

Retrieves the related app app custom product pages linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app app custom product pages linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppCustomProductPagesRelForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppAppCustomProductPagesLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppAppCustomProductPagesLinkagesResponse result = check client->getAppCustomProductPagesRelForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appCustomProductPages",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/appCustomProductPages"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/appCustomProductPages"
  }
}
```

</div>
</details>

<details>
<summary>getAppEncryptionDeclarationsRelForApp</summary>

<div>

Retrieves the related app app encryption declarations linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app app encryption declarations linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppEncryptionDeclarationsRelForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppAppEncryptionDeclarationsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppAppEncryptionDeclarationsLinkagesResponse result = check client->getAppEncryptionDeclarationsRelForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appEncryptionDeclarations",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/appEncryptionDeclarations"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/appEncryptionDeclarations"
  }
}
```

</div>
</details>

<details>
<summary>getAppEventsRelationshipForApp</summary>

<div>

Retrieves the related app app events linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app app events linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppEventsRelationshipForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppAppEventsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppAppEventsLinkagesResponse result = check client->getAppEventsRelationshipForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appEvents",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/appEvents"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/appEvents"
  }
}
```

</div>
</details>

<details>
<summary>getAppInfosRelationshipForApp</summary>

<div>

Retrieves the related app app infos linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app app infos linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppInfosRelationshipForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppAppInfosLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppAppInfosLinkagesResponse result = check client->getAppInfosRelationshipForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appInfos",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/appInfos"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/appInfos"
  }
}
```

</div>
</details>

<details>
<summary>getAppPricePointsRelationshipForApp</summary>

<div>

Retrieves the related app app price points linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app app price points linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppPricePointsRelationshipForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppAppPricePointsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppAppPricePointsLinkagesResponse result = check client->getAppPricePointsRelationshipForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appPricePoints",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/appPricePoints"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/appPricePoints"
  }
}
```

</div>
</details>

<details>
<summary>getAppPriceScheduleRelationshipForApp</summary>

<div>

Retrieves the details of a specific app app price schedule linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app app price schedule linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppAppPriceScheduleLinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppAppPriceScheduleLinkageResponse result = check client->getAppPriceScheduleRelationshipForApp("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appPriceSchedules",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/appPriceSchedule"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/appPriceSchedule"
  }
}
```

</div>
</details>

<details>
<summary>getAppStoreVersionExpersV2RelForApp</summary>

<div>

Retrieves the related app app store version experiments v2 linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app app store version experiments v2 linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppStoreVersionExpersV2RelForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppAppStoreVersionExperimentsV2LinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppAppStoreVersionExperimentsV2LinkagesResponse result = check client->getAppStoreVersionExpersV2RelForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appStoreVersionExperiments",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/appStoreVersionExperimentsV2"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/appStoreVersionExperimentsV2"
  }
}
```

</div>
</details>

<details>
<summary>getAppStoreVersionsRelationshipForApp</summary>

<div>

Retrieves the related app app store versions linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app app store versions linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppStoreVersionsRelationshipForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppAppStoreVersionsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppAppStoreVersionsLinkagesResponse result = check client->getAppStoreVersionsRelationshipForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appStoreVersions",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/appStoreVersions"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/appStoreVersions"
  }
}
```

</div>
</details>

<details>
<summary>getAppTagsRelationshipForApp</summary>

<div>

Retrieves the related app app tags linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app app tags linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppTagsRelationshipForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppAppTagsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppAppTagsLinkagesResponse result = check client->getAppTagsRelationshipForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appTags",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/appTags"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/appTags"
  }
}
```

</div>
</details>

<details>
<summary>getAssetLibraryRelationshipForApp</summary>

<div>

Retrieves the details of a specific app asset library linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app asset library linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppAssetLibraryLinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppAssetLibraryLinkageResponse result = check client->getAssetLibraryRelationshipForApp("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appAssetLibraries",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/assetLibrary"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/assetLibrary"
  }
}
```

</div>
</details>

<details>
<summary>getBackgroundAssetsRelationshipForApp</summary>

<div>

Retrieves the related app background assets linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app background assets linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBackgroundAssetsRelationshipForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppBackgroundAssetsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppBackgroundAssetsLinkagesResponse result = check client->getBackgroundAssetsRelationshipForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "backgroundAssets",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/backgroundAssets"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/backgroundAssets"
  }
}
```

</div>
</details>

<details>
<summary>getBetaAppLocalizationsRelForApp</summary>

<div>

Retrieves the related app beta app localizations linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app beta app localizations linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBetaAppLocalizationsRelForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppBetaAppLocalizationsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppBetaAppLocalizationsLinkagesResponse result = check client->getBetaAppLocalizationsRelForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "betaAppLocalizations",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/betaAppLocalizations"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/betaAppLocalizations"
  }
}
```

</div>
</details>

<details>
<summary>getBetaAppReviewDetailRelForApp</summary>

<div>

Retrieves the details of a specific app beta app review detail linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app beta app review detail linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppBetaAppReviewDetailLinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppBetaAppReviewDetailLinkageResponse result = check client->getBetaAppReviewDetailRelForApp("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "betaAppReviewDetails",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/betaAppReviewDetail"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/betaAppReviewDetail"
  }
}
```

</div>
</details>

<details>
<summary>getBetaFeedbackCrashSubsRelForApp</summary>

<div>

Retrieves the related app beta feedback crash submissions linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app beta feedback crash submissions linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBetaFeedbackCrashSubsRelForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppBetaFeedbackCrashSubmissionsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppBetaFeedbackCrashSubmissionsLinkagesResponse result = check client->getBetaFeedbackCrashSubsRelForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "betaFeedbackCrashSubmissions",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/betaFeedbackCrashSubmissions"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/betaFeedbackCrashSubmissions"
  }
}
```

</div>
</details>

<details>
<summary>getBetaFeedbackScreenshotSubsRel</summary>

<div>

Retrieves the related app beta feedback screenshot submissions linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app beta feedback screenshot submissions linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBetaFeedbackScreenshotSubsRelQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppBetaFeedbackScreenshotSubmissionsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppBetaFeedbackScreenshotSubmissionsLinkagesResponse result = check client->getBetaFeedbackScreenshotSubsRel("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "betaFeedbackScreenshotSubmissions",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/betaFeedbackScreenshotSubmissions"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/betaFeedbackScreenshotSubmissions"
  }
}
```

</div>
</details>

<details>
<summary>getBetaGroupsRelationshipForApp</summary>

<div>

Retrieves the related app beta groups linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app beta groups linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBetaGroupsRelationshipForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppBetaGroupsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppBetaGroupsLinkagesResponse result = check client->getBetaGroupsRelationshipForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "betaGroups",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/betaGroups"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/betaGroups"
  }
}
```

</div>
</details>

<details>
<summary>getBetaLicenseAgreementRelForApp</summary>

<div>

Retrieves the details of a specific app beta license agreement linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app beta license agreement linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppBetaLicenseAgreementLinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppBetaLicenseAgreementLinkageResponse result = check client->getBetaLicenseAgreementRelForApp("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "betaLicenseAgreements",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/betaLicenseAgreement"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/betaLicenseAgreement"
  }
}
```

</div>
</details>

<details>
<summary>getBuildUploadsRelationshipForApp</summary>

<div>

Retrieves the related app build uploads linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app build uploads linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBuildUploadsRelationshipForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppBuildUploadsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppBuildUploadsLinkagesResponse result = check client->getBuildUploadsRelationshipForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "buildUploads",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/buildUploads"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/buildUploads"
  }
}
```

</div>
</details>

<details>
<summary>getBuildsRelationshipForApp</summary>

<div>

Retrieves the related app builds linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app builds linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBuildsRelationshipForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppBuildsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppBuildsLinkagesResponse result = check client->getBuildsRelationshipForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "builds",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/builds"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/builds"
  }
}
```

</div>
</details>

<details>
<summary>getCiProductRelationshipForApp</summary>

<div>

Retrieves the details of a specific app CI product linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app CI product linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppCiProductLinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppCiProductLinkageResponse result = check client->getCiProductRelationshipForApp("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "ciProducts",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/ciProduct"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/ciProduct"
  }
}
```

</div>
</details>

<details>
<summary>getCustomerReviewsRelationshipForApp</summary>

<div>

Retrieves the related app customer reviews linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app customer reviews linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetCustomerReviewsRelationshipForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppCustomerReviewsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppCustomerReviewsLinkagesResponse result = check client->getCustomerReviewsRelationshipForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "customerReviews",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/customerReviews"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/customerReviews"
  }
}
```

</div>
</details>

<details>
<summary>getEndUserLicenseAgreementRelForApp</summary>

<div>

Retrieves the details of a specific app end user license agreement linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app end user license agreement linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppEndUserLicenseAgreementLinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppEndUserLicenseAgreementLinkageResponse result = check client->getEndUserLicenseAgreementRelForApp("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "endUserLicenseAgreements",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/endUserLicenseAgreement"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/endUserLicenseAgreement"
  }
}
```

</div>
</details>

<details>
<summary>getMarketplaceSearchDetailRelForApp</summary>

<div>

Retrieves the details of a specific app marketplace search detail linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app marketplace search detail linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `AppMarketplaceSearchDetailLinkageResponse|error`

**Sample code:**

```ballerina
appstore:AppMarketplaceSearchDetailLinkageResponse result = check client->getMarketplaceSearchDetailRelForApp("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "marketplaceSearchDetails",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/marketplaceSearchDetail"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/marketplaceSearchDetail"
  }
}
```

</div>
</details>

<details>
<summary>getPreReleaseVersionsRelForApp</summary>

<div>

Retrieves the related app pre release versions linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app pre release versions linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetPreReleaseVersionsRelForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppPreReleaseVersionsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppPreReleaseVersionsLinkagesResponse result = check client->getPreReleaseVersionsRelForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "preReleaseVersions",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/preReleaseVersions"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/preReleaseVersions"
  }
}
```

</div>
</details>

<details>
<summary>getReviewSubmissionsRelForApp</summary>

<div>

Retrieves the related app review submissions linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app review submissions linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetReviewSubmissionsRelForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppReviewSubmissionsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppReviewSubmissionsLinkagesResponse result = check client->getReviewSubmissionsRelForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "reviewSubmissions",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/reviewSubmissions"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/reviewSubmissions"
  }
}
```

</div>
</details>

<details>
<summary>getSearchKeywordsRelationshipForApp</summary>

<div>

Retrieves the related app search keywords linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app search keywords linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetSearchKeywordsRelationshipForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppSearchKeywordsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppSearchKeywordsLinkagesResponse result = check client->getSearchKeywordsRelationshipForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appKeywords",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/searchKeywords"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/searchKeywords"
  }
}
```

</div>
</details>

<details>
<summary>getWebhooksRelationshipForApp</summary>

<div>

Retrieves the related app webhooks linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app webhooks linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetWebhooksRelationshipForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppWebhooksLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:AppWebhooksLinkagesResponse result = check client->getWebhooksRelationshipForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "webhooks",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/webhooks"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/relationships/webhooks"
  }
}
```

</div>
</details>

<details>
<summary>listAccessibilityDeclarationsForApp</summary>

<div>

Retrieves a list of accessibility declarations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested accessibility declaration |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAccessibilityDeclarationsForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AccessibilityDeclarationsResponse|error`

**Sample code:**

```ballerina
appstore:AccessibilityDeclarationsResponse result = check client->listAccessibilityDeclarationsForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "accessibilityDeclarations",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/accessibilityDeclarations"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/accessibilityDeclarations"
  }
}
```

</div>
</details>

<details>
<summary>listAlternativeDistributionKeyForApp</summary>

<div>

Retrieves the related alternative distribution key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested alternative distribution key |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAlternativeDistributionKeyForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AlternativeDistributionKeyResponse|error`

**Sample code:**

```ballerina
appstore:AlternativeDistributionKeyResponse result = check client->listAlternativeDistributionKeyForApp("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "alternativeDistributionKeys",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/alternativeDistributionKey"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/alternativeDistributionKey"
  }
}
```

</div>
</details>

<details>
<summary>listAnalyticsReportRequestsForApp</summary>

<div>

Retrieves a list of analytics report requests.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested analytics report request |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAnalyticsReportRequestsForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AnalyticsReportRequestsResponse|error`

**Sample code:**

```ballerina
appstore:AnalyticsReportRequestsResponse result = check client->listAnalyticsReportRequestsForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "analyticsReportRequests",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/analyticsReportRequests"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/analyticsReportRequests"
  }
}
```

</div>
</details>

<details>
<summary>listAndroidToIosAppMappingDetails</summary>

<div>

Retrieves a list of android to iOS app mapping details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested android to iOS app mapping detail |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAndroidToIosAppMappingDetailsQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AndroidToIosAppMappingDetailsResponse|error`

**Sample code:**

```ballerina
appstore:AndroidToIosAppMappingDetailsResponse result = check client->listAndroidToIosAppMappingDetails("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "androidToIosAppMappingDetails",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/androidToIosAppMappingDetails"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/androidToIosAppMappingDetails"
  }
}
```

</div>
</details>

<details>
<summary>listAppAvailabilityV2ForApp</summary>

<div>

Retrieves the related app availability v2.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app availability v2 |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppAvailabilityV2ForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppAvailabilityV2Response|error`

**Sample code:**

```ballerina
appstore:AppAvailabilityV2Response result = check client->listAppAvailabilityV2ForApp("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appAvailabilities",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/appAvailabilityV2"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/appAvailabilityV2"
  }
}
```

</div>
</details>

<details>
<summary>listAppClipsForApp</summary>

<div>

Retrieves a list of app clips.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app clip |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppClipsForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppClipsResponse|error`

**Sample code:**

```ballerina
appstore:AppClipsResponse result = check client->listAppClipsForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appClips",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/appClips"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/appClips"
  }
}
```

</div>
</details>

<details>
<summary>listAppCustomProductPagesForApp</summary>

<div>

Retrieves a list of app custom product pages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app custom product page |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppCustomProductPagesForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppCustomProductPagesResponse|error`

**Sample code:**

```ballerina
appstore:AppCustomProductPagesResponse result = check client->listAppCustomProductPagesForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appCustomProductPages",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/appCustomProductPages"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/appCustomProductPages"
  }
}
```

</div>
</details>

<details>
<summary>listAppEncryptionDeclarationsForApp</summary>

<div>

Retrieves a list of app encryption declarations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app encryption declaration |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppEncryptionDeclarationsForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppEncryptionDeclarationsResponse|error`

**Sample code:**

```ballerina
appstore:AppEncryptionDeclarationsResponse result = check client->listAppEncryptionDeclarationsForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appEncryptionDeclarations",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/appEncryptionDeclarations"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/appEncryptionDeclarations"
  }
}
```

</div>
</details>

<details>
<summary>listAppEventsForApp</summary>

<div>

Retrieves a list of app events.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app event |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppEventsForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppEventsResponse|error`

**Sample code:**

```ballerina
appstore:AppEventsResponse result = check client->listAppEventsForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appEvents",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/appEvents"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/appEvents"
  }
}
```

</div>
</details>

<details>
<summary>listAppInfosForApp</summary>

<div>

Retrieves a list of app infos.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app info |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppInfosForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppInfosResponse|error`

**Sample code:**

```ballerina
appstore:AppInfosResponse result = check client->listAppInfosForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appInfos",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/appInfos"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/appInfos"
  }
}
```

</div>
</details>

<details>
<summary>listAppPricePointsForApp</summary>

<div>

Retrieves a list of app price points v3.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app price points v3 |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppPricePointsForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppPricePointsV3Response|error`

**Sample code:**

```ballerina
appstore:AppPricePointsV3Response result = check client->listAppPricePointsForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appPricePoints",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/appPricePoints"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/appPricePoints"
  }
}
```

</div>
</details>

<details>
<summary>listAppPriceScheduleForApp</summary>

<div>

Retrieves the related app price schedule.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app price schedule |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppPriceScheduleForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppPriceScheduleResponse|error`

**Sample code:**

```ballerina
appstore:AppPriceScheduleResponse result = check client->listAppPriceScheduleForApp("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appPriceSchedules",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/appPriceSchedule"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/appPriceSchedule"
  }
}
```

</div>
</details>

<details>
<summary>listAppStoreVersionExpersV2ForApp</summary>

<div>

Retrieves a list of app store version experiments v2.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version experiments v2 |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppStoreVersionExpersV2ForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppStoreVersionExperimentsV2Response|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionExperimentsV2Response result = check client->listAppStoreVersionExpersV2ForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appStoreVersionExperiments",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/appStoreVersionExperimentsV2"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/appStoreVersionExperimentsV2"
  }
}
```

</div>
</details>

<details>
<summary>listAppStoreVersionsForApp</summary>

<div>

Retrieves a list of app store versions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppStoreVersionsForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppStoreVersionsResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionsResponse result = check client->listAppStoreVersionsForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appStoreVersions",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/appStoreVersions"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/appStoreVersions"
  }
}
```

</div>
</details>

<details>
<summary>listAppTagsForApp</summary>

<div>

Retrieves a list of app tags.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app tag |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppTagsForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppTagsResponse|error`

**Sample code:**

```ballerina
appstore:AppTagsResponse result = check client->listAppTagsForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appTags",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/appTags"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/appTags"
  }
}
```

</div>
</details>

<details>
<summary>listAssetLibraryForApp</summary>

<div>

Retrieves the related app asset library.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app asset library |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAssetLibraryForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppAssetLibraryResponse|error`

**Sample code:**

```ballerina
appstore:AppAssetLibraryResponse result = check client->listAssetLibraryForApp("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appAssetLibraries",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/assetLibrary"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/assetLibrary"
  }
}
```

</div>
</details>

<details>
<summary>listBackgroundAssetsForApp</summary>

<div>

Retrieves a list of background assets.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested background asset |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBackgroundAssetsForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BackgroundAssetsResponse|error`

**Sample code:**

```ballerina
appstore:BackgroundAssetsResponse result = check client->listBackgroundAssetsForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "backgroundAssets",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/backgroundAssets"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/backgroundAssets"
  }
}
```

</div>
</details>

<details>
<summary>listBetaAppLocalizationsForApp</summary>

<div>

Retrieves a list of beta app localizations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta app localization |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBetaAppLocalizationsForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BetaAppLocalizationsWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:BetaAppLocalizationsWithoutIncludesResponse result = check client->listBetaAppLocalizationsForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "betaAppLocalizations",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/betaAppLocalizations"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/betaAppLocalizations"
  }
}
```

</div>
</details>

<details>
<summary>listBetaAppReviewDetailForApp</summary>

<div>

Retrieves the related beta app review detail.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta app review detail |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBetaAppReviewDetailForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BetaAppReviewDetailWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:BetaAppReviewDetailWithoutIncludesResponse result = check client->listBetaAppReviewDetailForApp("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "betaAppReviewDetails",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/betaAppReviewDetail"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/betaAppReviewDetail"
  }
}
```

</div>
</details>

<details>
<summary>listBetaFeedbackCrashSubsForApp</summary>

<div>

Retrieves a list of beta feedback crash submissions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta feedback crash submission |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBetaFeedbackCrashSubsForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BetaFeedbackCrashSubmissionsResponse|error`

**Sample code:**

```ballerina
appstore:BetaFeedbackCrashSubmissionsResponse result = check client->listBetaFeedbackCrashSubsForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "betaFeedbackCrashSubmissions",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/betaFeedbackCrashSubmissions"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/betaFeedbackCrashSubmissions"
  }
}
```

</div>
</details>

<details>
<summary>listBetaFeedbackScreenshotSubsForApp</summary>

<div>

Retrieves a list of beta feedback screenshot submissions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta feedback screenshot submission |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBetaFeedbackScreenshotSubsForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BetaFeedbackScreenshotSubmissionsResponse|error`

**Sample code:**

```ballerina
appstore:BetaFeedbackScreenshotSubmissionsResponse result = check client->listBetaFeedbackScreenshotSubsForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "betaFeedbackScreenshotSubmissions",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/betaFeedbackScreenshotSubmissions"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/betaFeedbackScreenshotSubmissions"
  }
}
```

</div>
</details>

<details>
<summary>listBetaGroupsForApp</summary>

<div>

Retrieves a list of beta groups.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta group |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBetaGroupsForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BetaGroupsWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:BetaGroupsWithoutIncludesResponse result = check client->listBetaGroupsForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "betaGroups",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/betaGroups"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/betaGroups"
  }
}
```

</div>
</details>

<details>
<summary>listBetaLicenseAgreementForApp</summary>

<div>

Retrieves the related beta license agreement.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta license agreement |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBetaLicenseAgreementForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BetaLicenseAgreementWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:BetaLicenseAgreementWithoutIncludesResponse result = check client->listBetaLicenseAgreementForApp("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "betaLicenseAgreements",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/betaLicenseAgreement"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/betaLicenseAgreement"
  }
}
```

</div>
</details>

<details>
<summary>listBetaTesterUsagesForAppMetric</summary>

<div>

Retrieves a list of apps beta tester usages v1 metric.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested apps beta tester usages v1 metric |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBetaTesterUsagesForAppMetricQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppsBetaTesterUsagesV1MetricResponse|error`

**Sample code:**

```ballerina
appstore:AppsBetaTesterUsagesV1MetricResponse result = check client->listBetaTesterUsagesForAppMetric("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/metrics/betaTesterUsages"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/metrics/betaTesterUsages"
  }
}
```

</div>
</details>

<details>
<summary>listBuildUploadsForApp</summary>

<div>

Retrieves a list of build uploads.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build upload |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBuildUploadsForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BuildUploadsResponse|error`

**Sample code:**

```ballerina
appstore:BuildUploadsResponse result = check client->listBuildUploadsForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "buildUploads",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/buildUploads"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/buildUploads"
  }
}
```

</div>
</details>

<details>
<summary>listBuildsForApp</summary>

<div>

Retrieves a list of builds.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBuildsForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BuildsWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:BuildsWithoutIncludesResponse result = check client->listBuildsForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "builds",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/builds"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/builds"
  }
}
```

</div>
</details>

<details>
<summary>listCiProductForApp</summary>

<div>

Retrieves the related CI product.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI product |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListCiProductForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiProductResponse|error`

**Sample code:**

```ballerina
appstore:CiProductResponse result = check client->listCiProductForApp("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "ciProducts",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/ciProduct"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/ciProduct"
  }
}
```

</div>
</details>

<details>
<summary>listCustomerReviewSummarizations</summary>

<div>

Retrieves a list of customer review summarizations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested customer review summarization |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListCustomerReviewSummarizationsQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CustomerReviewSummarizationsResponse|error`

**Sample code:**

```ballerina
appstore:CustomerReviewSummarizationsResponse result = check client->listCustomerReviewSummarizations("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "customerReviewSummarizations",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/customerReviewSummarizations"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/customerReviewSummarizations"
  }
}
```

</div>
</details>

<details>
<summary>listCustomerReviewsForApp</summary>

<div>

Retrieves a list of customer reviews.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested customer review |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListCustomerReviewsForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CustomerReviewsResponse|error`

**Sample code:**

```ballerina
appstore:CustomerReviewsResponse result = check client->listCustomerReviewsForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "customerReviews",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/customerReviews"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/customerReviews"
  }
}
```

</div>
</details>

<details>
<summary>listEndUserLicenseAgreementForApp</summary>

<div>

Retrieves the related end user license agreement.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested end user license agreement |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListEndUserLicenseAgreementForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `EndUserLicenseAgreementWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:EndUserLicenseAgreementWithoutIncludesResponse result = check client->listEndUserLicenseAgreementForApp("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "endUserLicenseAgreements",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/endUserLicenseAgreement"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/endUserLicenseAgreement"
  }
}
```

</div>
</details>

<details>
<summary>listMarketplaceSearchDetailForApp</summary>

<div>

Retrieves the related marketplace search detail.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested marketplace search detail |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListMarketplaceSearchDetailForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `MarketplaceSearchDetailResponse|error`

**Sample code:**

```ballerina
appstore:MarketplaceSearchDetailResponse result = check client->listMarketplaceSearchDetailForApp("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "marketplaceSearchDetails",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/marketplaceSearchDetail"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/marketplaceSearchDetail"
  }
}
```

</div>
</details>

<details>
<summary>listPerfPowerMetricsForApp</summary>

<div>

Retrieves the related xcode metric.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested xcode metric |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListPerfPowerMetricsForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `XcodeMetrics|error`

**Sample code:**

```ballerina
appstore:XcodeMetrics result = check client->listPerfPowerMetricsForApp("123456");
```

**Sample response:**

```json
{}
```

</div>
</details>

<details>
<summary>listPerformanceOverviewsForApp</summary>

<div>

Retrieves the related xcode overview.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested xcode overview |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListPerformanceOverviewsForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `XcodeOverview|error`

**Sample code:**

```ballerina
appstore:XcodeOverview result = check client->listPerformanceOverviewsForApp("123456");
```

**Sample response:**

```json
{}
```

</div>
</details>

<details>
<summary>listPreReleaseVersionsForApp</summary>

<div>

Retrieves a list of pre release versions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested pre release version |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListPreReleaseVersionsForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `PreReleaseVersionsWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:PreReleaseVersionsWithoutIncludesResponse result = check client->listPreReleaseVersionsForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "preReleaseVersions",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/preReleaseVersions"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/preReleaseVersions"
  }
}
```

</div>
</details>

<details>
<summary>listReviewSubmissionsForApp</summary>

<div>

Retrieves a list of review submissions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested review submission |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListReviewSubmissionsForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `ReviewSubmissionsResponse|error`

**Sample code:**

```ballerina
appstore:ReviewSubmissionsResponse result = check client->listReviewSubmissionsForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "reviewSubmissions",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/reviewSubmissions"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/reviewSubmissions"
  }
}
```

</div>
</details>

<details>
<summary>listSearchKeywordsForApp</summary>

<div>

Retrieves a list of app keywords.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app keyword |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListSearchKeywordsForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppKeywordsResponse|error`

**Sample code:**

```ballerina
appstore:AppKeywordsResponse result = check client->listSearchKeywordsForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "appKeywords",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/searchKeywords"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/searchKeywords"
  }
}
```

</div>
</details>

<details>
<summary>listWebhooksForApp</summary>

<div>

Retrieves a list of webhooks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested webhook |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListWebhooksForAppQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `WebhooksResponse|error`

**Sample code:**

```ballerina
appstore:WebhooksResponse result = check client->listWebhooksForApp("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "webhooks",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/webhooks"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/apps/123456/webhooks"
  }
}
```

</div>
</details>

<details>
<summary>removeBetaTestersRelationshipForApp</summary>

<div>

Removes one or more related resources from a app relationship.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app |
| `payload` | <code>AppBetaTestersLinkagesRequest</code> | Yes | The app representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
appstore:AppBetaTestersLinkagesRequest payload = {data: [{id: "123456", 'type: "betaTesters"}]};
check client->removeBetaTestersRelationshipForApp("123456", payload);
```

</div>
</details>

#### Background Asset Upload Files

<details>
<summary>createBackgroundAssetUploadFile</summary>

<div>

Creates a new background asset upload file.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BackgroundAssetUploadFileCreateRequest</code> | Yes | The background asset upload file representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BackgroundAssetUploadFileResponse|error`

**Sample code:**

```ballerina
appstore:BackgroundAssetUploadFileCreateRequest payload = {data: {attributes: {fileName: "fileName", fileSize: 0, assetType: "ASSET"}, 'type: "backgroundAssetUploadFiles"}};
appstore:BackgroundAssetUploadFileResponse result = check client->createBackgroundAssetUploadFile(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "backgroundAssetUploadFiles",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssetUploadFiles"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssetUploadFiles"
  }
}
```

</div>
</details>

<details>
<summary>getBackgroundAssetUploadFile</summary>

<div>

Retrieves the details of a specific background asset upload file.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested background asset upload file |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBackgroundAssetUploadFileQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BackgroundAssetUploadFileResponse|error`

**Sample code:**

```ballerina
appstore:BackgroundAssetUploadFileResponse result = check client->getBackgroundAssetUploadFile("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "backgroundAssetUploadFiles",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssetUploadFiles/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssetUploadFiles/123456"
  }
}
```

</div>
</details>

<details>
<summary>updateBackgroundAssetUploadFile</summary>

<div>

Updates the attributes of a specific background asset upload file.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the background asset upload file to update |
| `payload` | <code>BackgroundAssetUploadFileUpdateRequest</code> | Yes | The background asset upload file representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BackgroundAssetUploadFileResponse|error`

**Sample code:**

```ballerina
appstore:BackgroundAssetUploadFileUpdateRequest payload = {data: {id: "123456", 'type: "backgroundAssetUploadFiles"}};
appstore:BackgroundAssetUploadFileResponse result = check client->updateBackgroundAssetUploadFile("123456", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "backgroundAssetUploadFiles",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssetUploadFiles/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssetUploadFiles/123456"
  }
}
```

</div>
</details>

#### Background Asset Version App Store Releases

<details>
<summary>getBackgroundAssetVerAppStoreRelease</summary>

<div>

Retrieves the details of a specific background asset version app store release.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested background asset version app store release |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBackgroundAssetVerAppStoreReleaseQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BackgroundAssetVersionAppStoreReleaseResponse|error`

**Sample code:**

```ballerina
appstore:BackgroundAssetVersionAppStoreReleaseResponse result = check client->getBackgroundAssetVerAppStoreRelease("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "backgroundAssetVersionAppStoreReleases",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssetVersionAppStoreReleases/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssetVersionAppStoreReleases/123456"
  }
}
```

</div>
</details>

#### Background Asset Version External Beta Releases

<details>
<summary>getBgAssetVerExternalBetaRelease</summary>

<div>

Retrieves the details of a specific background asset version external beta release.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested background asset version external beta release |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBgAssetVerExternalBetaReleaseQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BackgroundAssetVersionExternalBetaReleaseResponse|error`

**Sample code:**

```ballerina
appstore:BackgroundAssetVersionExternalBetaReleaseResponse result = check client->getBgAssetVerExternalBetaRelease("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "backgroundAssetVersionExternalBetaReleases",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssetVersionExternalBetaReleases/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssetVersionExternalBetaReleases/123456"
  }
}
```

</div>
</details>

#### Background Asset Version Internal Beta Releases

<details>
<summary>getBgAssetVerInternalBetaRelease</summary>

<div>

Retrieves the details of a specific background asset version internal beta release.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested background asset version internal beta release |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBgAssetVerInternalBetaReleaseQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BackgroundAssetVersionInternalBetaReleaseResponse|error`

**Sample code:**

```ballerina
appstore:BackgroundAssetVersionInternalBetaReleaseResponse result = check client->getBgAssetVerInternalBetaRelease("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "backgroundAssetVersionInternalBetaReleases",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssetVersionInternalBetaReleases/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssetVersionInternalBetaReleases/123456"
  }
}
```

</div>
</details>

#### Background Asset Versions

<details>
<summary>createBackgroundAssetVersion</summary>

<div>

Creates a new background asset version.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BackgroundAssetVersionCreateRequest</code> | Yes | The background asset version representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BackgroundAssetVersionResponse|error`

**Sample code:**

```ballerina
appstore:BackgroundAssetVersionCreateRequest payload = {data: {'type: "backgroundAssetVersions"}};
appstore:BackgroundAssetVersionResponse result = check client->createBackgroundAssetVersion(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "backgroundAssetVersions",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssetVersions"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssetVersions"
  }
}
```

</div>
</details>

<details>
<summary>getBackgroundAssetUploadFilesRel</summary>

<div>

Retrieves the related background asset version background asset upload files linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested background asset version background asset upload files linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBackgroundAssetUploadFilesRelQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BackgroundAssetVersionBackgroundAssetUploadFilesLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:BackgroundAssetVersionBackgroundAssetUploadFilesLinkagesResponse result = check client->getBackgroundAssetUploadFilesRel("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "backgroundAssetUploadFiles",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssetVersions/123456/relationships/backgroundAssetUploadFiles"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssetVersions/123456/relationships/backgroundAssetUploadFiles"
  }
}
```

</div>
</details>

<details>
<summary>getBackgroundAssetVersion</summary>

<div>

Retrieves the details of a specific background asset version.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested background asset version |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBackgroundAssetVersionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BackgroundAssetVersionResponse|error`

**Sample code:**

```ballerina
appstore:BackgroundAssetVersionResponse result = check client->getBackgroundAssetVersion("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "backgroundAssetVersions",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssetVersions/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssetVersions/123456"
  }
}
```

</div>
</details>

<details>
<summary>listBackgroundAssetUploadFilesForVer</summary>

<div>

Retrieves a list of background asset upload files.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested background asset upload file |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBackgroundAssetUploadFilesForVerQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BackgroundAssetUploadFilesResponse|error`

**Sample code:**

```ballerina
appstore:BackgroundAssetUploadFilesResponse result = check client->listBackgroundAssetUploadFilesForVer("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "backgroundAssetUploadFiles",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssetVersions/123456/backgroundAssetUploadFiles"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssetVersions/123456/backgroundAssetUploadFiles"
  }
}
```

</div>
</details>

#### Background Assets

<details>
<summary>createBackgroundAsset</summary>

<div>

Creates a new background asset.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BackgroundAssetCreateRequest</code> | Yes | The background asset representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BackgroundAssetResponse|error`

**Sample code:**

```ballerina
appstore:BackgroundAssetCreateRequest payload = {data: {attributes: {assetPackIdentifier: "assetPackIdentifier"}, 'type: "backgroundAssets"}};
appstore:BackgroundAssetResponse result = check client->createBackgroundAsset(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "backgroundAssets",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssets"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssets"
  }
}
```

</div>
</details>

<details>
<summary>getBackgroundAsset</summary>

<div>

Retrieves the details of a specific background asset.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested background asset |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBackgroundAssetQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BackgroundAssetResponse|error`

**Sample code:**

```ballerina
appstore:BackgroundAssetResponse result = check client->getBackgroundAsset("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "backgroundAssets",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssets/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssets/123456"
  }
}
```

</div>
</details>

<details>
<summary>getVersionsRelForBackgroundAsset</summary>

<div>

Retrieves the related background asset versions linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested background asset versions linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetVersionsRelForBackgroundAssetQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BackgroundAssetVersionsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:BackgroundAssetVersionsLinkagesResponse result = check client->getVersionsRelForBackgroundAsset("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "backgroundAssetVersions",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssets/123456/relationships/versions"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssets/123456/relationships/versions"
  }
}
```

</div>
</details>

<details>
<summary>listVersionsForBackgroundAsset</summary>

<div>

Retrieves a list of background asset versions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested background asset version |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListVersionsForBackgroundAssetQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BackgroundAssetVersionsResponse|error`

**Sample code:**

```ballerina
appstore:BackgroundAssetVersionsResponse result = check client->listVersionsForBackgroundAsset("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "backgroundAssetVersions",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssets/123456/versions"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssets/123456/versions"
  }
}
```

</div>
</details>

<details>
<summary>updateBackgroundAsset</summary>

<div>

Updates the attributes of a specific background asset.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the background asset to update |
| `payload` | <code>BackgroundAssetUpdateRequest</code> | Yes | The background asset representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BackgroundAssetResponse|error`

**Sample code:**

```ballerina
appstore:BackgroundAssetUpdateRequest payload = {data: {id: "123456", 'type: "backgroundAssets"}};
appstore:BackgroundAssetResponse result = check client->updateBackgroundAsset("123456", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "backgroundAssets",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssets/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/backgroundAssets/123456"
  }
}
```

</div>
</details>

#### Beta App Clip Invocation Localizations

<details>
<summary>createBetaAppClipInvocationLoc</summary>

<div>

Creates a new beta app clip invocation localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BetaAppClipInvocationLocalizationCreateRequest</code> | Yes | The beta app clip invocation localization representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BetaAppClipInvocationLocalizationResponse|error`

**Sample code:**

```ballerina
appstore:BetaAppClipInvocationLocalizationCreateRequest payload = {data: {attributes: {title: "title", locale: "locale"}, 'type: "betaAppClipInvocationLocalizations"}};
appstore:BetaAppClipInvocationLocalizationResponse result = check client->createBetaAppClipInvocationLoc(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "betaAppClipInvocationLocalizations",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/betaAppClipInvocationLocalizations"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaAppClipInvocationLocalizations"
  }
}
```

</div>
</details>

<details>
<summary>deleteBetaAppClipInvocationLoc</summary>

<div>

Deletes a specific beta app clip invocation localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the beta app clip invocation localization to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteBetaAppClipInvocationLoc("123456");
```

</div>
</details>

<details>
<summary>updateBetaAppClipInvocationLoc</summary>

<div>

Updates the attributes of a specific beta app clip invocation localization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the beta app clip invocation localization to update |
| `payload` | <code>BetaAppClipInvocationLocalizationUpdateRequest</code> | Yes | The beta app clip invocation localization representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BetaAppClipInvocationLocalizationResponse|error`

**Sample code:**

```ballerina
appstore:BetaAppClipInvocationLocalizationUpdateRequest payload = {data: {id: "123456", 'type: "betaAppClipInvocationLocalizations"}};
appstore:BetaAppClipInvocationLocalizationResponse result = check client->updateBetaAppClipInvocationLoc("123456", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "betaAppClipInvocationLocalizations",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/betaAppClipInvocationLocalizations/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaAppClipInvocationLocalizations/123456"
  }
}
```

</div>
</details>

#### Beta App Clip Invocations

<details>
<summary>createBetaAppClipInvocation</summary>

<div>

Creates a new beta app clip invocation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BetaAppClipInvocationCreateRequest</code> | Yes | The beta app clip invocation representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BetaAppClipInvocationResponse|error`

**Sample code:**

```ballerina
appstore:BetaAppClipInvocationCreateRequest payload = {data: {attributes: {url: "url"}, 'type: "betaAppClipInvocations"}, included: [{attributes: {title: "title", locale: "locale"}, 'type: "betaAppClipInvocationLocalizations"}]};
appstore:BetaAppClipInvocationResponse result = check client->createBetaAppClipInvocation(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "betaAppClipInvocations",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/betaAppClipInvocations"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaAppClipInvocations"
  }
}
```

</div>
</details>

<details>
<summary>deleteBetaAppClipInvocation</summary>

<div>

Deletes a specific beta app clip invocation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the beta app clip invocation to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteBetaAppClipInvocation("123456");
```

</div>
</details>

<details>
<summary>getBetaAppClipInvocation</summary>

<div>

Retrieves the details of a specific beta app clip invocation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta app clip invocation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBetaAppClipInvocationQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BetaAppClipInvocationResponse|error`

**Sample code:**

```ballerina
appstore:BetaAppClipInvocationResponse result = check client->getBetaAppClipInvocation("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "betaAppClipInvocations",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/betaAppClipInvocations/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaAppClipInvocations/123456"
  }
}
```

</div>
</details>

<details>
<summary>updateBetaAppClipInvocation</summary>

<div>

Updates the attributes of a specific beta app clip invocation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the beta app clip invocation to update |
| `payload` | <code>BetaAppClipInvocationUpdateRequest</code> | Yes | The beta app clip invocation representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BetaAppClipInvocationResponse|error`

**Sample code:**

```ballerina
appstore:BetaAppClipInvocationUpdateRequest payload = {data: {id: "123456", 'type: "betaAppClipInvocations"}};
appstore:BetaAppClipInvocationResponse result = check client->updateBetaAppClipInvocation("123456", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "betaAppClipInvocations",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/betaAppClipInvocations/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaAppClipInvocations/123456"
  }
}
```

</div>
</details>

#### Beta App Localizations

<details>
<summary>getAppRelForBetaAppLocalization</summary>

<div>

Retrieves the details of a specific beta app localization app linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta app localization app linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BetaAppLocalizationAppLinkageResponse|error`

**Sample code:**

```ballerina
appstore:BetaAppLocalizationAppLinkageResponse result = check client->getAppRelForBetaAppLocalization("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "apps",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/betaAppLocalizations/123456/relationships/app"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaAppLocalizations/123456/relationships/app"
  }
}
```

</div>
</details>

<details>
<summary>listAppForBetaAppLocalization</summary>

<div>

Retrieves the related app.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppForBetaAppLocalizationQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:AppWithoutIncludesResponse result = check client->listAppForBetaAppLocalization("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "apps",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/betaAppLocalizations/123456/app"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaAppLocalizations/123456/app"
  }
}
```

</div>
</details>

#### Beta App Review Details

<details>
<summary>getAppRelForBetaAppReviewDetail</summary>

<div>

Retrieves the details of a specific beta app review detail app linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta app review detail app linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BetaAppReviewDetailAppLinkageResponse|error`

**Sample code:**

```ballerina
appstore:BetaAppReviewDetailAppLinkageResponse result = check client->getAppRelForBetaAppReviewDetail("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "apps",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/betaAppReviewDetails/123456/relationships/app"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaAppReviewDetails/123456/relationships/app"
  }
}
```

</div>
</details>

<details>
<summary>listAppForBetaAppReviewDetail</summary>

<div>

Retrieves the related app.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppForBetaAppReviewDetailQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:AppWithoutIncludesResponse result = check client->listAppForBetaAppReviewDetail("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "apps",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/betaAppReviewDetails/123456/app"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaAppReviewDetails/123456/app"
  }
}
```

</div>
</details>

#### Beta App Review Submissions

<details>
<summary>getBuildRelForBetaAppReviewSubmission</summary>

<div>

Retrieves the details of a specific beta app review submission build linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta app review submission build linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BetaAppReviewSubmissionBuildLinkageResponse|error`

**Sample code:**

```ballerina
appstore:BetaAppReviewSubmissionBuildLinkageResponse result = check client->getBuildRelForBetaAppReviewSubmission("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "builds",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/betaAppReviewSubmissions/123456/relationships/build"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaAppReviewSubmissions/123456/relationships/build"
  }
}
```

</div>
</details>

<details>
<summary>listBuildForBetaAppReviewSubmission</summary>

<div>

Retrieves the related build.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBuildForBetaAppReviewSubmissionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BuildWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:BuildWithoutIncludesResponse result = check client->listBuildForBetaAppReviewSubmission("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "builds",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/betaAppReviewSubmissions/123456/build"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaAppReviewSubmissions/123456/build"
  }
}
```

</div>
</details>

#### Beta Build Localizations

<details>
<summary>getBuildRelForBetaBuildLocalization</summary>

<div>

Retrieves the details of a specific beta build localization build linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta build localization build linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BetaBuildLocalizationBuildLinkageResponse|error`

**Sample code:**

```ballerina
appstore:BetaBuildLocalizationBuildLinkageResponse result = check client->getBuildRelForBetaBuildLocalization("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "builds",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/betaBuildLocalizations/123456/relationships/build"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaBuildLocalizations/123456/relationships/build"
  }
}
```

</div>
</details>

<details>
<summary>listBuildForBetaBuildLocalization</summary>

<div>

Retrieves the related build.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBuildForBetaBuildLocalizationQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BuildWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:BuildWithoutIncludesResponse result = check client->listBuildForBetaBuildLocalization("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "builds",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/betaBuildLocalizations/123456/build"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaBuildLocalizations/123456/build"
  }
}
```

</div>
</details>

#### Beta Feedback Crash Submissions

<details>
<summary>getCrashLogRelForBetaFeedbackCrashSub</summary>

<div>

Retrieves the details of a specific beta feedback crash submission crash log linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta feedback crash submission crash log linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BetaFeedbackCrashSubmissionCrashLogLinkageResponse|error`

**Sample code:**

```ballerina
appstore:BetaFeedbackCrashSubmissionCrashLogLinkageResponse result = check client->getCrashLogRelForBetaFeedbackCrashSub("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "betaCrashLogs",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/betaFeedbackCrashSubmissions/123456/relationships/crashLog"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaFeedbackCrashSubmissions/123456/relationships/crashLog"
  }
}
```

</div>
</details>

<details>
<summary>listCrashLogForBetaFeedbackCrashSub</summary>

<div>

Retrieves the related beta crash log.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta crash log |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListCrashLogForBetaFeedbackCrashSubQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BetaCrashLogResponse|error`

**Sample code:**

```ballerina
appstore:BetaCrashLogResponse result = check client->listCrashLogForBetaFeedbackCrashSub("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "betaCrashLogs",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/betaFeedbackCrashSubmissions/123456/crashLog"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaFeedbackCrashSubmissions/123456/crashLog"
  }
}
```

</div>
</details>

#### Beta Groups

<details>
<summary>addBetaTestersRelForBetaGroup</summary>

<div>

Adds one or more related resources to a beta group relationship.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta group |
| `payload` | <code>BetaGroupBetaTestersLinkagesRequest</code> | Yes | The beta group representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
appstore:BetaGroupBetaTestersLinkagesRequest payload = {data: [{id: "123456", 'type: "betaTesters"}]};
check client->addBetaTestersRelForBetaGroup("123456", payload);
```

</div>
</details>

<details>
<summary>addBuildsRelationshipForBetaGroup</summary>

<div>

Adds one or more related resources to a beta group relationship.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta group |
| `payload` | <code>BetaGroupBuildsLinkagesRequest</code> | Yes | The beta group representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
appstore:BetaGroupBuildsLinkagesRequest payload = {data: [{id: "123456", 'type: "builds"}]};
check client->addBuildsRelationshipForBetaGroup("123456", payload);
```

</div>
</details>

<details>
<summary>getAppRelationshipForBetaGroup</summary>

<div>

Retrieves the details of a specific beta group app linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta group app linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BetaGroupAppLinkageResponse|error`

**Sample code:**

```ballerina
appstore:BetaGroupAppLinkageResponse result = check client->getAppRelationshipForBetaGroup("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "apps",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/betaGroups/123456/relationships/app"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaGroups/123456/relationships/app"
  }
}
```

</div>
</details>

<details>
<summary>getBetaRecruitCritCompatBuildCheckRel</summary>

<div>

Retrieves the details of a specific beta group beta recruitment criterion compatible build check linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta group beta recruitment criterion compatible build check linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BetaGroupBetaRecruitmentCriterionCompatibleBuildCheckLinkageResponse|error`

**Sample code:**

```ballerina
appstore:BetaGroupBetaRecruitmentCriterionCompatibleBuildCheckLinkageResponse result = check client->getBetaRecruitCritCompatBuildCheckRel("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "betaRecruitmentCriterionCompatibleBuildChecks",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/betaGroups/123456/relationships/betaRecruitmentCriterionCompatibleBuildCheck"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaGroups/123456/relationships/betaRecruitmentCriterionCompatibleBuildCheck"
  }
}
```

</div>
</details>

<details>
<summary>getBetaRecruitCriteriaRelForBetaGroup</summary>

<div>

Retrieves the details of a specific beta group beta recruitment criteria linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta group beta recruitment criteria linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BetaGroupBetaRecruitmentCriteriaLinkageResponse|error`

**Sample code:**

```ballerina
appstore:BetaGroupBetaRecruitmentCriteriaLinkageResponse result = check client->getBetaRecruitCriteriaRelForBetaGroup("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "betaRecruitmentCriteria",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/betaGroups/123456/relationships/betaRecruitmentCriteria"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaGroups/123456/relationships/betaRecruitmentCriteria"
  }
}
```

</div>
</details>

<details>
<summary>getBetaTestersRelForBetaGroup</summary>

<div>

Retrieves the related beta group beta testers linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta group beta testers linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBetaTestersRelForBetaGroupQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BetaGroupBetaTestersLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:BetaGroupBetaTestersLinkagesResponse result = check client->getBetaTestersRelForBetaGroup("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "betaTesters",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/betaGroups/123456/relationships/betaTesters"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaGroups/123456/relationships/betaTesters"
  }
}
```

</div>
</details>

<details>
<summary>getBuildsRelationshipForBetaGroup</summary>

<div>

Retrieves the related beta group builds linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta group builds linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBuildsRelationshipForBetaGroupQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BetaGroupBuildsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:BetaGroupBuildsLinkagesResponse result = check client->getBuildsRelationshipForBetaGroup("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "builds",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/betaGroups/123456/relationships/builds"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaGroups/123456/relationships/builds"
  }
}
```

</div>
</details>

<details>
<summary>listAppForBetaGroup</summary>

<div>

Retrieves the related app.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppForBetaGroupQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:AppWithoutIncludesResponse result = check client->listAppForBetaGroup("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "apps",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/betaGroups/123456/app"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaGroups/123456/app"
  }
}
```

</div>
</details>

<details>
<summary>listBetaRecruitCritCompatBuildCheck</summary>

<div>

Retrieves the related beta recruitment criterion compatible build check.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta recruitment criterion compatible build check |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBetaRecruitCritCompatBuildCheckQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BetaRecruitmentCriterionCompatibleBuildCheckResponse|error`

**Sample code:**

```ballerina
appstore:BetaRecruitmentCriterionCompatibleBuildCheckResponse result = check client->listBetaRecruitCritCompatBuildCheck("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "betaRecruitmentCriterionCompatibleBuildChecks",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/betaGroups/123456/betaRecruitmentCriterionCompatibleBuildCheck"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaGroups/123456/betaRecruitmentCriterionCompatibleBuildCheck"
  }
}
```

</div>
</details>

<details>
<summary>listBetaRecruitCriteriaForBetaGroup</summary>

<div>

Retrieves the related beta recruitment criterion.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta recruitment criterion |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBetaRecruitCriteriaForBetaGroupQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BetaRecruitmentCriterionResponse|error`

**Sample code:**

```ballerina
appstore:BetaRecruitmentCriterionResponse result = check client->listBetaRecruitCriteriaForBetaGroup("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "betaRecruitmentCriteria",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/betaGroups/123456/betaRecruitmentCriteria"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaGroups/123456/betaRecruitmentCriteria"
  }
}
```

</div>
</details>

<details>
<summary>listBetaTesterUsagesForGroupMetric</summary>

<div>

Retrieves a list of apps beta tester usages v1 metric.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested apps beta tester usages v1 metric |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBetaTesterUsagesForGroupMetricQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppsBetaTesterUsagesV1MetricResponse|error`

**Sample code:**

```ballerina
appstore:AppsBetaTesterUsagesV1MetricResponse result = check client->listBetaTesterUsagesForGroupMetric("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/betaGroups/123456/metrics/betaTesterUsages"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaGroups/123456/metrics/betaTesterUsages"
  }
}
```

</div>
</details>

<details>
<summary>listBetaTestersForBetaGroup</summary>

<div>

Retrieves a list of beta testers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta tester |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBetaTestersForBetaGroupQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BetaTestersWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:BetaTestersWithoutIncludesResponse result = check client->listBetaTestersForBetaGroup("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "betaTesters",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/betaGroups/123456/betaTesters"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaGroups/123456/betaTesters"
  }
}
```

</div>
</details>

<details>
<summary>listBuildsForBetaGroup</summary>

<div>

Retrieves a list of builds.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBuildsForBetaGroupQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BuildsWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:BuildsWithoutIncludesResponse result = check client->listBuildsForBetaGroup("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "builds",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/betaGroups/123456/builds"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaGroups/123456/builds"
  }
}
```

</div>
</details>

<details>
<summary>listPublicLinkUsagesForGroupMetric</summary>

<div>

Retrieves a list of beta public link usages v1 metric.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta public link usages v1 metric |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListPublicLinkUsagesForGroupMetricQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BetaPublicLinkUsagesV1MetricResponse|error`

**Sample code:**

```ballerina
appstore:BetaPublicLinkUsagesV1MetricResponse result = check client->listPublicLinkUsagesForGroupMetric("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/betaGroups/123456/metrics/publicLinkUsages"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaGroups/123456/metrics/publicLinkUsages"
  }
}
```

</div>
</details>

<details>
<summary>removeBetaTestersRelForBetaGroup</summary>

<div>

Removes one or more related resources from a beta group relationship.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta group |
| `payload` | <code>BetaGroupBetaTestersLinkagesRequest</code> | Yes | The beta group representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
appstore:BetaGroupBetaTestersLinkagesRequest payload = {data: [{id: "123456", 'type: "betaTesters"}]};
check client->removeBetaTestersRelForBetaGroup("123456", payload);
```

</div>
</details>

<details>
<summary>removeBuildsRelationshipForBetaGroup</summary>

<div>

Removes one or more related resources from a beta group relationship.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta group |
| `payload` | <code>BetaGroupBuildsLinkagesRequest</code> | Yes | The beta group representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
appstore:BetaGroupBuildsLinkagesRequest payload = {data: [{id: "123456", 'type: "builds"}]};
check client->removeBuildsRelationshipForBetaGroup("123456", payload);
```

</div>
</details>

#### Beta License Agreements

<details>
<summary>getAppRelForBetaLicenseAgreement</summary>

<div>

Retrieves the details of a specific beta license agreement app linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta license agreement app linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BetaLicenseAgreementAppLinkageResponse|error`

**Sample code:**

```ballerina
appstore:BetaLicenseAgreementAppLinkageResponse result = check client->getAppRelForBetaLicenseAgreement("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "apps",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/betaLicenseAgreements/123456/relationships/app"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaLicenseAgreements/123456/relationships/app"
  }
}
```

</div>
</details>

<details>
<summary>listAppForBetaLicenseAgreement</summary>

<div>

Retrieves the related app.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppForBetaLicenseAgreementQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:AppWithoutIncludesResponse result = check client->listAppForBetaLicenseAgreement("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "apps",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/betaLicenseAgreements/123456/app"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaLicenseAgreements/123456/app"
  }
}
```

</div>
</details>

#### Beta Tester Invitations

<details>
<summary>createBetaTesterInvitation</summary>

<div>

Creates a new beta tester invitation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BetaTesterInvitationCreateRequest</code> | Yes | The beta tester invitation representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BetaTesterInvitationResponse|error`

**Sample code:**

```ballerina
appstore:BetaTesterInvitationCreateRequest payload = {data: {'type: "betaTesterInvitations"}};
appstore:BetaTesterInvitationResponse result = check client->createBetaTesterInvitation(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "betaTesterInvitations",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/betaTesterInvitations"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaTesterInvitations"
  }
}
```

</div>
</details>

#### Beta Testers

<details>
<summary>addBetaGroupsRelForBetaTester</summary>

<div>

Adds one or more related resources to a beta tester relationship.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta tester |
| `payload` | <code>BetaTesterBetaGroupsLinkagesRequest</code> | Yes | The beta tester representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
appstore:BetaTesterBetaGroupsLinkagesRequest payload = {data: [{id: "123456", 'type: "betaGroups"}]};
check client->addBetaGroupsRelForBetaTester("123456", payload);
```

</div>
</details>

<details>
<summary>addBuildsRelationshipForBetaTester</summary>

<div>

Adds one or more related resources to a beta tester relationship.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta tester |
| `payload` | <code>BetaTesterBuildsLinkagesRequest</code> | Yes | The beta tester representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
appstore:BetaTesterBuildsLinkagesRequest payload = {data: [{id: "123456", 'type: "builds"}]};
check client->addBuildsRelationshipForBetaTester("123456", payload);
```

</div>
</details>

<details>
<summary>createBetaTester</summary>

<div>

Creates a new beta tester.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BetaTesterCreateRequest</code> | Yes | The beta tester representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BetaTesterResponse|error`

**Sample code:**

```ballerina
appstore:BetaTesterCreateRequest payload = {data: {attributes: {email: "email"}, 'type: "betaTesters"}};
appstore:BetaTesterResponse result = check client->createBetaTester(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "betaTesters",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/betaTesters"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaTesters"
  }
}
```

</div>
</details>

<details>
<summary>deleteBetaTester</summary>

<div>

Deletes a specific beta tester.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the beta tester to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteBetaTester("123456");
```

</div>
</details>

<details>
<summary>getAppsRelationshipForBetaTester</summary>

<div>

Retrieves the related beta tester apps linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta tester apps linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAppsRelationshipForBetaTesterQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BetaTesterAppsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:BetaTesterAppsLinkagesResponse result = check client->getAppsRelationshipForBetaTester("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "apps",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/betaTesters/123456/relationships/apps"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaTesters/123456/relationships/apps"
  }
}
```

</div>
</details>

<details>
<summary>getBetaGroupsRelForBetaTester</summary>

<div>

Retrieves the related beta tester beta groups linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta tester beta groups linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBetaGroupsRelForBetaTesterQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BetaTesterBetaGroupsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:BetaTesterBetaGroupsLinkagesResponse result = check client->getBetaGroupsRelForBetaTester("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "betaGroups",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/betaTesters/123456/relationships/betaGroups"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaTesters/123456/relationships/betaGroups"
  }
}
```

</div>
</details>

<details>
<summary>getBetaTester</summary>

<div>

Retrieves the details of a specific beta tester.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta tester |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBetaTesterQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BetaTesterResponse|error`

**Sample code:**

```ballerina
appstore:BetaTesterResponse result = check client->getBetaTester("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "betaTesters",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/betaTesters/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaTesters/123456"
  }
}
```

</div>
</details>

<details>
<summary>getBuildsRelationshipForBetaTester</summary>

<div>

Retrieves the related beta tester builds linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta tester builds linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBuildsRelationshipForBetaTesterQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BetaTesterBuildsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:BetaTesterBuildsLinkagesResponse result = check client->getBuildsRelationshipForBetaTester("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "builds",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/betaTesters/123456/relationships/builds"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaTesters/123456/relationships/builds"
  }
}
```

</div>
</details>

<details>
<summary>listAppsForBetaTester</summary>

<div>

Retrieves a list of apps.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppsForBetaTesterQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppsWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:AppsWithoutIncludesResponse result = check client->listAppsForBetaTester("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "apps",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/betaTesters/123456/apps"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaTesters/123456/apps"
  }
}
```

</div>
</details>

<details>
<summary>listBetaGroupsForBetaTester</summary>

<div>

Retrieves a list of beta groups.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta group |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBetaGroupsForBetaTesterQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BetaGroupsWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:BetaGroupsWithoutIncludesResponse result = check client->listBetaGroupsForBetaTester("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "betaGroups",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/betaTesters/123456/betaGroups"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaTesters/123456/betaGroups"
  }
}
```

</div>
</details>

<details>
<summary>listBetaTesterUsagesForTesterMetric</summary>

<div>

Retrieves a list of beta tester usages v1 metric.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta tester usages v1 metric |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBetaTesterUsagesForTesterMetricQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BetaTesterUsagesV1MetricResponse|error`

**Sample code:**

```ballerina
appstore:BetaTesterUsagesV1MetricResponse result = check client->listBetaTesterUsagesForTesterMetric("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/betaTesters/123456/metrics/betaTesterUsages"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaTesters/123456/metrics/betaTesterUsages"
  }
}
```

</div>
</details>

<details>
<summary>listBetaTesters</summary>

<div>

Retrieves a list of beta testers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBetaTestersQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BetaTestersResponse|error`

**Sample code:**

```ballerina
appstore:BetaTestersResponse result = check client->listBetaTesters();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "betaTesters",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/betaTesters"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaTesters"
  }
}
```

</div>
</details>

<details>
<summary>listBuildsForBetaTester</summary>

<div>

Retrieves a list of builds.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBuildsForBetaTesterQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BuildsWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:BuildsWithoutIncludesResponse result = check client->listBuildsForBetaTester("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "builds",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/betaTesters/123456/builds"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/betaTesters/123456/builds"
  }
}
```

</div>
</details>

<details>
<summary>removeAppsRelationshipForBetaTester</summary>

<div>

Removes one or more related resources from a beta tester relationship.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta tester |
| `payload` | <code>BetaTesterAppsLinkagesRequest</code> | Yes | The beta tester representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
appstore:BetaTesterAppsLinkagesRequest payload = {data: [{id: "123456", 'type: "apps"}]};
check client->removeAppsRelationshipForBetaTester("123456", payload);
```

</div>
</details>

<details>
<summary>removeBetaGroupsRelForBetaTester</summary>

<div>

Removes one or more related resources from a beta tester relationship.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta tester |
| `payload` | <code>BetaTesterBetaGroupsLinkagesRequest</code> | Yes | The beta tester representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
appstore:BetaTesterBetaGroupsLinkagesRequest payload = {data: [{id: "123456", 'type: "betaGroups"}]};
check client->removeBetaGroupsRelForBetaTester("123456", payload);
```

</div>
</details>

<details>
<summary>removeBuildsRelationshipForBetaTester</summary>

<div>

Removes one or more related resources from a beta tester relationship.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta tester |
| `payload` | <code>BetaTesterBuildsLinkagesRequest</code> | Yes | The beta tester representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
appstore:BetaTesterBuildsLinkagesRequest payload = {data: [{id: "123456", 'type: "builds"}]};
check client->removeBuildsRelationshipForBetaTester("123456", payload);
```

</div>
</details>

#### Build Beta Details

<details>
<summary>getBuildBetaDetail</summary>

<div>

Retrieves the details of a specific build beta detail.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build beta detail |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBuildBetaDetailQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BuildBetaDetailResponse|error`

**Sample code:**

```ballerina
appstore:BuildBetaDetailResponse result = check client->getBuildBetaDetail("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "buildBetaDetails",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/buildBetaDetails/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/buildBetaDetails/123456"
  }
}
```

</div>
</details>

<details>
<summary>getBuildRelForBuildBetaDetail</summary>

<div>

Retrieves the details of a specific build beta detail build linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build beta detail build linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BuildBetaDetailBuildLinkageResponse|error`

**Sample code:**

```ballerina
appstore:BuildBetaDetailBuildLinkageResponse result = check client->getBuildRelForBuildBetaDetail("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "builds",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/buildBetaDetails/123456/relationships/build"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/buildBetaDetails/123456/relationships/build"
  }
}
```

</div>
</details>

<details>
<summary>listBuildBetaDetails</summary>

<div>

Retrieves a list of build beta details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBuildBetaDetailsQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BuildBetaDetailsResponse|error`

**Sample code:**

```ballerina
appstore:BuildBetaDetailsResponse result = check client->listBuildBetaDetails();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "buildBetaDetails",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/buildBetaDetails"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/buildBetaDetails"
  }
}
```

</div>
</details>

<details>
<summary>listBuildForBuildBetaDetail</summary>

<div>

Retrieves the related build.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBuildForBuildBetaDetailQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BuildResponse|error`

**Sample code:**

```ballerina
appstore:BuildResponse result = check client->listBuildForBuildBetaDetail("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "builds",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/buildBetaDetails/123456/build"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/buildBetaDetails/123456/build"
  }
}
```

</div>
</details>

<details>
<summary>updateBuildBetaDetail</summary>

<div>

Updates the attributes of a specific build beta detail.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the build beta detail to update |
| `payload` | <code>BuildBetaDetailUpdateRequest</code> | Yes | The build beta detail representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BuildBetaDetailResponse|error`

**Sample code:**

```ballerina
appstore:BuildBetaDetailUpdateRequest payload = {data: {id: "123456", 'type: "buildBetaDetails"}};
appstore:BuildBetaDetailResponse result = check client->updateBuildBetaDetail("123456", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "buildBetaDetails",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/buildBetaDetails/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/buildBetaDetails/123456"
  }
}
```

</div>
</details>

#### Build Beta Notifications

<details>
<summary>createBuildBetaNotification</summary>

<div>

Creates a new build beta notification.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BuildBetaNotificationCreateRequest</code> | Yes | The build beta notification representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BuildBetaNotificationResponse|error`

**Sample code:**

```ballerina
appstore:BuildBetaNotificationCreateRequest payload = {data: {'type: "buildBetaNotifications"}};
appstore:BuildBetaNotificationResponse result = check client->createBuildBetaNotification(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "buildBetaNotifications",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/buildBetaNotifications"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/buildBetaNotifications"
  }
}
```

</div>
</details>

#### Build Bundles

<details>
<summary>getAppClipDomainCacheStatusRel</summary>

<div>

Retrieves the details of a specific build bundle app clip domain cache status linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build bundle app clip domain cache status linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BuildBundleAppClipDomainCacheStatusLinkageResponse|error`

**Sample code:**

```ballerina
appstore:BuildBundleAppClipDomainCacheStatusLinkageResponse result = check client->getAppClipDomainCacheStatusRel("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appClipDomainStatuses",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/buildBundles/123456/relationships/appClipDomainCacheStatus"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/buildBundles/123456/relationships/appClipDomainCacheStatus"
  }
}
```

</div>
</details>

<details>
<summary>getAppClipDomainDebugStatusRel</summary>

<div>

Retrieves the details of a specific build bundle app clip domain debug status linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build bundle app clip domain debug status linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BuildBundleAppClipDomainDebugStatusLinkageResponse|error`

**Sample code:**

```ballerina
appstore:BuildBundleAppClipDomainDebugStatusLinkageResponse result = check client->getAppClipDomainDebugStatusRel("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appClipDomainStatuses",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/buildBundles/123456/relationships/appClipDomainDebugStatus"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/buildBundles/123456/relationships/appClipDomainDebugStatus"
  }
}
```

</div>
</details>

<details>
<summary>getBetaAppClipInvocationsRelForBundle</summary>

<div>

Retrieves the related build bundle beta app clip invocations linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build bundle beta app clip invocations linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBetaAppClipInvocationsRelForBundleQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BuildBundleBetaAppClipInvocationsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:BuildBundleBetaAppClipInvocationsLinkagesResponse result = check client->getBetaAppClipInvocationsRelForBundle("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "betaAppClipInvocations",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/buildBundles/123456/relationships/betaAppClipInvocations"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/buildBundles/123456/relationships/betaAppClipInvocations"
  }
}
```

</div>
</details>

<details>
<summary>getBuildBundleFileSizesRelForBundle</summary>

<div>

Retrieves the related build bundle build bundle file sizes linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build bundle build bundle file sizes linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBuildBundleFileSizesRelForBundleQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BuildBundleBuildBundleFileSizesLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:BuildBundleBuildBundleFileSizesLinkagesResponse result = check client->getBuildBundleFileSizesRelForBundle("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "buildBundleFileSizes",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/buildBundles/123456/relationships/buildBundleFileSizes"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/buildBundles/123456/relationships/buildBundleFileSizes"
  }
}
```

</div>
</details>

<details>
<summary>listAppClipDomainCacheStatusForBundle</summary>

<div>

Retrieves the related app clip domain statu.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app clip domain statu |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppClipDomainCacheStatusForBundleQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppClipDomainStatusResponse|error`

**Sample code:**

```ballerina
appstore:AppClipDomainStatusResponse result = check client->listAppClipDomainCacheStatusForBundle("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appClipDomainStatuses",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/buildBundles/123456/appClipDomainCacheStatus"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/buildBundles/123456/appClipDomainCacheStatus"
  }
}
```

</div>
</details>

<details>
<summary>listAppClipDomainDebugStatusForBundle</summary>

<div>

Retrieves the related app clip domain statu.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app clip domain statu |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppClipDomainDebugStatusForBundleQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppClipDomainStatusResponse|error`

**Sample code:**

```ballerina
appstore:AppClipDomainStatusResponse result = check client->listAppClipDomainDebugStatusForBundle("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appClipDomainStatuses",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/buildBundles/123456/appClipDomainDebugStatus"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/buildBundles/123456/appClipDomainDebugStatus"
  }
}
```

</div>
</details>

<details>
<summary>listBetaAppClipInvocationsForBundle</summary>

<div>

Retrieves a list of beta app clip invocations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta app clip invocation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBetaAppClipInvocationsForBundleQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BetaAppClipInvocationsResponse|error`

**Sample code:**

```ballerina
appstore:BetaAppClipInvocationsResponse result = check client->listBetaAppClipInvocationsForBundle("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "betaAppClipInvocations",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/buildBundles/123456/betaAppClipInvocations"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/buildBundles/123456/betaAppClipInvocations"
  }
}
```

</div>
</details>

<details>
<summary>listBuildBundleFileSizesForBundle</summary>

<div>

Retrieves a list of build bundle file sizes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build bundle file size |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBuildBundleFileSizesForBundleQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BuildBundleFileSizesResponse|error`

**Sample code:**

```ballerina
appstore:BuildBundleFileSizesResponse result = check client->listBuildBundleFileSizesForBundle("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "buildBundleFileSizes",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/buildBundles/123456/buildBundleFileSizes"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/buildBundles/123456/buildBundleFileSizes"
  }
}
```

</div>
</details>

#### Build Upload Files

<details>
<summary>createBuildUploadFile</summary>

<div>

Creates a new build upload file.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BuildUploadFileCreateRequest</code> | Yes | The build upload file representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BuildUploadFileResponse|error`

**Sample code:**

```ballerina
appstore:BuildUploadFileCreateRequest payload = {data: {attributes: {fileName: "fileName", fileSize: 0, uti: "com.apple.binary-property-list", assetType: "ASSET"}, 'type: "buildUploadFiles"}};
appstore:BuildUploadFileResponse result = check client->createBuildUploadFile(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "buildUploadFiles",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/buildUploadFiles"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/buildUploadFiles"
  }
}
```

</div>
</details>

<details>
<summary>getBuildUploadFile</summary>

<div>

Retrieves the details of a specific build upload file.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build upload file |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBuildUploadFileQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BuildUploadFileResponse|error`

**Sample code:**

```ballerina
appstore:BuildUploadFileResponse result = check client->getBuildUploadFile("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "buildUploadFiles",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/buildUploadFiles/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/buildUploadFiles/123456"
  }
}
```

</div>
</details>

<details>
<summary>updateBuildUploadFile</summary>

<div>

Updates the attributes of a specific build upload file.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the build upload file to update |
| `payload` | <code>BuildUploadFileUpdateRequest</code> | Yes | The build upload file representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BuildUploadFileResponse|error`

**Sample code:**

```ballerina
appstore:BuildUploadFileUpdateRequest payload = {data: {id: "123456", 'type: "buildUploadFiles"}};
appstore:BuildUploadFileResponse result = check client->updateBuildUploadFile("123456", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "buildUploadFiles",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/buildUploadFiles/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/buildUploadFiles/123456"
  }
}
```

</div>
</details>

#### Build Uploads

<details>
<summary>createBuildUpload</summary>

<div>

Creates a new build upload.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BuildUploadCreateRequest</code> | Yes | The build upload representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BuildUploadResponse|error`

**Sample code:**

```ballerina
appstore:BuildUploadCreateRequest payload = {data: {attributes: {cfBundleVersion: "cfBundleVersion", cfBundleShortVersionString: "cfBundleShortVersionString", platform: "IOS"}, 'type: "buildUploads"}};
appstore:BuildUploadResponse result = check client->createBuildUpload(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "buildUploads",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/buildUploads"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/buildUploads"
  }
}
```

</div>
</details>

<details>
<summary>deleteBuildUpload</summary>

<div>

Deletes a specific build upload.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the build upload to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteBuildUpload("123456");
```

</div>
</details>

<details>
<summary>getBuildUpload</summary>

<div>

Retrieves the details of a specific build upload.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build upload |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBuildUploadQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BuildUploadResponse|error`

**Sample code:**

```ballerina
appstore:BuildUploadResponse result = check client->getBuildUpload("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "buildUploads",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/buildUploads/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/buildUploads/123456"
  }
}
```

</div>
</details>

<details>
<summary>getBuildUploadFilesRelForBuildUpload</summary>

<div>

Retrieves the related build upload build upload files linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build upload build upload files linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBuildUploadFilesRelForBuildUploadQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BuildUploadBuildUploadFilesLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:BuildUploadBuildUploadFilesLinkagesResponse result = check client->getBuildUploadFilesRelForBuildUpload("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "buildUploadFiles",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/buildUploads/123456/relationships/buildUploadFiles"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/buildUploads/123456/relationships/buildUploadFiles"
  }
}
```

</div>
</details>

<details>
<summary>listBuildUploadFilesForBuildUpload</summary>

<div>

Retrieves a list of build upload files.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build upload file |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBuildUploadFilesForBuildUploadQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BuildUploadFilesResponse|error`

**Sample code:**

```ballerina
appstore:BuildUploadFilesResponse result = check client->listBuildUploadFilesForBuildUpload("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "buildUploadFiles",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/buildUploads/123456/buildUploadFiles"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/buildUploads/123456/buildUploadFiles"
  }
}
```

</div>
</details>

#### Builds

<details>
<summary>addBetaGroupsRelationshipForBuild</summary>

<div>

Adds one or more related resources to a build relationship.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build |
| `payload` | <code>BuildBetaGroupsLinkagesRequest</code> | Yes | The build representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
appstore:BuildBetaGroupsLinkagesRequest payload = {data: [{id: "123456", 'type: "betaGroups"}]};
check client->addBetaGroupsRelationshipForBuild("123456", payload);
```

</div>
</details>

<details>
<summary>addIndividualTestersRelForBuild</summary>

<div>

Adds one or more related resources to a build relationship.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build |
| `payload` | <code>BuildIndividualTestersLinkagesRequest</code> | Yes | The build representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
appstore:BuildIndividualTestersLinkagesRequest payload = {data: [{id: "123456", 'type: "betaTesters"}]};
check client->addIndividualTestersRelForBuild("123456", payload);
```

</div>
</details>

<details>
<summary>getAppEncryptionDeclRelForBuild</summary>

<div>

Retrieves the details of a specific build app encryption declaration linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build app encryption declaration linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BuildAppEncryptionDeclarationLinkageResponse|error`

**Sample code:**

```ballerina
appstore:BuildAppEncryptionDeclarationLinkageResponse result = check client->getAppEncryptionDeclRelForBuild("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appEncryptionDeclarations",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/relationships/appEncryptionDeclaration"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/relationships/appEncryptionDeclaration"
  }
}
```

</div>
</details>

<details>
<summary>getAppRelationshipForBuild</summary>

<div>

Retrieves the details of a specific build app linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build app linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BuildAppLinkageResponse|error`

**Sample code:**

```ballerina
appstore:BuildAppLinkageResponse result = check client->getAppRelationshipForBuild("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "apps",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/relationships/app"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/relationships/app"
  }
}
```

</div>
</details>

<details>
<summary>getAppStoreVersionRelForBuild</summary>

<div>

Retrieves the details of a specific build app store version linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build app store version linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BuildAppStoreVersionLinkageResponse|error`

**Sample code:**

```ballerina
appstore:BuildAppStoreVersionLinkageResponse result = check client->getAppStoreVersionRelForBuild("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appStoreVersions",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/relationships/appStoreVersion"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/relationships/appStoreVersion"
  }
}
```

</div>
</details>

<details>
<summary>getBetaAppReviewSubmissionRelForBuild</summary>

<div>

Retrieves the details of a specific build beta app review submission linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build beta app review submission linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BuildBetaAppReviewSubmissionLinkageResponse|error`

**Sample code:**

```ballerina
appstore:BuildBetaAppReviewSubmissionLinkageResponse result = check client->getBetaAppReviewSubmissionRelForBuild("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "betaAppReviewSubmissions",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/relationships/betaAppReviewSubmission"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/relationships/betaAppReviewSubmission"
  }
}
```

</div>
</details>

<details>
<summary>getBetaBuildLocalizationsRelForBuild</summary>

<div>

Retrieves the related build beta build localizations linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build beta build localizations linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBetaBuildLocalizationsRelForBuildQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BuildBetaBuildLocalizationsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:BuildBetaBuildLocalizationsLinkagesResponse result = check client->getBetaBuildLocalizationsRelForBuild("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "betaBuildLocalizations",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/relationships/betaBuildLocalizations"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/relationships/betaBuildLocalizations"
  }
}
```

</div>
</details>

<details>
<summary>getBuild</summary>

<div>

Retrieves the details of a specific build.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBuildQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BuildResponse|error`

**Sample code:**

```ballerina
appstore:BuildResponse result = check client->getBuild("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "builds",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/builds/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/builds/123456"
  }
}
```

</div>
</details>

<details>
<summary>getBuildBetaDetailRelForBuild</summary>

<div>

Retrieves the details of a specific build build beta detail linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build build beta detail linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BuildBuildBetaDetailLinkageResponse|error`

**Sample code:**

```ballerina
appstore:BuildBuildBetaDetailLinkageResponse result = check client->getBuildBetaDetailRelForBuild("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "buildBetaDetails",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/relationships/buildBetaDetail"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/relationships/buildBetaDetail"
  }
}
```

</div>
</details>

<details>
<summary>getDiagnosticSignaturesRelForBuild</summary>

<div>

Retrieves the related build diagnostic signatures linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build diagnostic signatures linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetDiagnosticSignaturesRelForBuildQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BuildDiagnosticSignaturesLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:BuildDiagnosticSignaturesLinkagesResponse result = check client->getDiagnosticSignaturesRelForBuild("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "diagnosticSignatures",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/relationships/diagnosticSignatures"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/relationships/diagnosticSignatures"
  }
}
```

</div>
</details>

<details>
<summary>getIconsRelationshipForBuild</summary>

<div>

Retrieves the related build icons linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build icons linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetIconsRelationshipForBuildQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BuildIconsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:BuildIconsLinkagesResponse result = check client->getIconsRelationshipForBuild("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "buildIcons",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/relationships/icons"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/relationships/icons"
  }
}
```

</div>
</details>

<details>
<summary>getIndividualTestersRelForBuild</summary>

<div>

Retrieves the related build individual testers linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build individual testers linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetIndividualTestersRelForBuildQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BuildIndividualTestersLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:BuildIndividualTestersLinkagesResponse result = check client->getIndividualTestersRelForBuild("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "betaTesters",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/relationships/individualTesters"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/relationships/individualTesters"
  }
}
```

</div>
</details>

<details>
<summary>getPreReleaseVersionRelForBuild</summary>

<div>

Retrieves the details of a specific build pre release version linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build pre release version linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BuildPreReleaseVersionLinkageResponse|error`

**Sample code:**

```ballerina
appstore:BuildPreReleaseVersionLinkageResponse result = check client->getPreReleaseVersionRelForBuild("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "preReleaseVersions",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/relationships/preReleaseVersion"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/relationships/preReleaseVersion"
  }
}
```

</div>
</details>

<details>
<summary>listAppEncryptionDeclarationForBuild</summary>

<div>

Retrieves the related app encryption declaration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app encryption declaration |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppEncryptionDeclarationForBuildQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppEncryptionDeclarationWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:AppEncryptionDeclarationWithoutIncludesResponse result = check client->listAppEncryptionDeclarationForBuild("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appEncryptionDeclarations",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/appEncryptionDeclaration"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/appEncryptionDeclaration"
  }
}
```

</div>
</details>

<details>
<summary>listAppForBuild</summary>

<div>

Retrieves the related app.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppForBuildQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:AppWithoutIncludesResponse result = check client->listAppForBuild("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "apps",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/app"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/app"
  }
}
```

</div>
</details>

<details>
<summary>listAppStoreVersionForBuild</summary>

<div>

Retrieves the related app store version.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app store version |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppStoreVersionForBuildQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppStoreVersionResponse|error`

**Sample code:**

```ballerina
appstore:AppStoreVersionResponse result = check client->listAppStoreVersionForBuild("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "appStoreVersions",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/appStoreVersion"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/appStoreVersion"
  }
}
```

</div>
</details>

<details>
<summary>listBetaAppReviewSubmissionForBuild</summary>

<div>

Retrieves the related beta app review submission.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta app review submission |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBetaAppReviewSubmissionForBuildQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BetaAppReviewSubmissionWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:BetaAppReviewSubmissionWithoutIncludesResponse result = check client->listBetaAppReviewSubmissionForBuild("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "betaAppReviewSubmissions",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/betaAppReviewSubmission"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/betaAppReviewSubmission"
  }
}
```

</div>
</details>

<details>
<summary>listBetaBuildLocalizationsForBuild</summary>

<div>

Retrieves a list of beta build localizations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta build localization |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBetaBuildLocalizationsForBuildQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BetaBuildLocalizationsWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:BetaBuildLocalizationsWithoutIncludesResponse result = check client->listBetaBuildLocalizationsForBuild("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "betaBuildLocalizations",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/betaBuildLocalizations"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/betaBuildLocalizations"
  }
}
```

</div>
</details>

<details>
<summary>listBetaBuildUsagesForBuildMetric</summary>

<div>

Retrieves a list of beta build usages v1 metric.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta build usages v1 metric |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBetaBuildUsagesForBuildMetricQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BetaBuildUsagesV1MetricResponse|error`

**Sample code:**

```ballerina
appstore:BetaBuildUsagesV1MetricResponse result = check client->listBetaBuildUsagesForBuildMetric("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/metrics/betaBuildUsages"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/metrics/betaBuildUsages"
  }
}
```

</div>
</details>

<details>
<summary>listBuildBetaDetailForBuild</summary>

<div>

Retrieves the related build beta detail.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build beta detail |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBuildBetaDetailForBuildQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BuildBetaDetailResponse|error`

**Sample code:**

```ballerina
appstore:BuildBetaDetailResponse result = check client->listBuildBetaDetailForBuild("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "buildBetaDetails",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/buildBetaDetail"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/buildBetaDetail"
  }
}
```

</div>
</details>

<details>
<summary>listBuilds</summary>

<div>

Retrieves a list of builds.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBuildsQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BuildsResponse|error`

**Sample code:**

```ballerina
appstore:BuildsResponse result = check client->listBuilds();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "builds",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/builds"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/builds"
  }
}
```

</div>
</details>

<details>
<summary>listDiagnosticSignaturesForBuild</summary>

<div>

Retrieves a list of diagnostic signatures.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested diagnostic signature |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListDiagnosticSignaturesForBuildQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `DiagnosticSignaturesResponse|error`

**Sample code:**

```ballerina
appstore:DiagnosticSignaturesResponse result = check client->listDiagnosticSignaturesForBuild("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "diagnosticSignatures",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/diagnosticSignatures"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/diagnosticSignatures"
  }
}
```

</div>
</details>

<details>
<summary>listIconsForBuild</summary>

<div>

Retrieves a list of build icons.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build icon |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListIconsForBuildQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BuildIconsWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:BuildIconsWithoutIncludesResponse result = check client->listIconsForBuild("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "buildIcons",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/icons"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/icons"
  }
}
```

</div>
</details>

<details>
<summary>listIndividualTestersForBuild</summary>

<div>

Retrieves a list of beta testers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested beta tester |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListIndividualTestersForBuildQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BetaTestersWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:BetaTestersWithoutIncludesResponse result = check client->listIndividualTestersForBuild("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "betaTesters",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/individualTesters"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/individualTesters"
  }
}
```

</div>
</details>

<details>
<summary>listPerfPowerMetricsForBuild</summary>

<div>

Retrieves the related xcode metric.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested xcode metric |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListPerfPowerMetricsForBuildQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `XcodeMetrics|error`

**Sample code:**

```ballerina
appstore:XcodeMetrics result = check client->listPerfPowerMetricsForBuild("123456");
```

**Sample response:**

```json
{}
```

</div>
</details>

<details>
<summary>listPreReleaseVersionForBuild</summary>

<div>

Retrieves the related prerelease version.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested prerelease version |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListPreReleaseVersionForBuildQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `PrereleaseVersionWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:PrereleaseVersionWithoutIncludesResponse result = check client->listPreReleaseVersionForBuild("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "preReleaseVersions",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/preReleaseVersion"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/builds/123456/preReleaseVersion"
  }
}
```

</div>
</details>

<details>
<summary>removeBetaGroupsRelationshipForBuild</summary>

<div>

Removes one or more related resources from a build relationship.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build |
| `payload` | <code>BuildBetaGroupsLinkagesRequest</code> | Yes | The build representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
appstore:BuildBetaGroupsLinkagesRequest payload = {data: [{id: "123456", 'type: "betaGroups"}]};
check client->removeBetaGroupsRelationshipForBuild("123456", payload);
```

</div>
</details>

<details>
<summary>removeIndividualTestersRelForBuild</summary>

<div>

Removes one or more related resources from a build relationship.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build |
| `payload` | <code>BuildIndividualTestersLinkagesRequest</code> | Yes | The build representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
appstore:BuildIndividualTestersLinkagesRequest payload = {data: [{id: "123456", 'type: "betaTesters"}]};
check client->removeIndividualTestersRelForBuild("123456", payload);
```

</div>
</details>

<details>
<summary>replaceAppEncryptionDeclRelForBuild</summary>

<div>

Performs the replaceAppEncryptionDeclRelForBuild operation on builds.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build |
| `payload` | <code>BuildAppEncryptionDeclarationLinkageRequest</code> | Yes | The build representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
appstore:BuildAppEncryptionDeclarationLinkageRequest payload = {data: {id: "123456", 'type: "appEncryptionDeclarations"}};
check client->replaceAppEncryptionDeclRelForBuild("123456", payload);
```

</div>
</details>

<details>
<summary>updateBuild</summary>

<div>

Updates the attributes of a specific build.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the build to update |
| `payload` | <code>BuildUpdateRequest</code> | Yes | The build representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BuildResponse|error`

**Sample code:**

```ballerina
appstore:BuildUpdateRequest payload = {data: {id: "123456", 'type: "builds"}};
appstore:BuildResponse result = check client->updateBuild("123456", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "builds",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/builds/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/builds/123456"
  }
}
```

</div>
</details>

#### Bundle ID Capabilities

<details>
<summary>createBundleIdCapability</summary>

<div>

Creates a new bundle ID capability.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BundleIdCapabilityCreateRequest</code> | Yes | The bundle ID capability representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BundleIdCapabilityResponse|error`

**Sample code:**

```ballerina
appstore:BundleIdCapabilityCreateRequest payload = {data: {attributes: {capabilityType: "ICLOUD"}, 'type: "bundleIdCapabilities"}};
appstore:BundleIdCapabilityResponse result = check client->createBundleIdCapability(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "bundleIdCapabilities",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/bundleIdCapabilities"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/bundleIdCapabilities"
  }
}
```

</div>
</details>

<details>
<summary>deleteBundleIdCapability</summary>

<div>

Deletes a specific bundle id capability.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the bundle id capability to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteBundleIdCapability("123456");
```

</div>
</details>

<details>
<summary>updateBundleIdCapability</summary>

<div>

Updates the attributes of a specific bundle ID capability.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the bundle ID capability to update |
| `payload` | <code>BundleIdCapabilityUpdateRequest</code> | Yes | The bundle ID capability representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BundleIdCapabilityResponse|error`

**Sample code:**

```ballerina
appstore:BundleIdCapabilityUpdateRequest payload = {data: {id: "123456", 'type: "bundleIdCapabilities"}};
appstore:BundleIdCapabilityResponse result = check client->updateBundleIdCapability("123456", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "bundleIdCapabilities",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/bundleIdCapabilities/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/bundleIdCapabilities/123456"
  }
}
```

</div>
</details>

#### Bundle IDs

<details>
<summary>createBundleId</summary>

<div>

Creates a new bundle ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BundleIdCreateRequest</code> | Yes | The bundle ID representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BundleIdResponse|error`

**Sample code:**

```ballerina
appstore:BundleIdCreateRequest payload = {data: {attributes: {identifier: "identifier", name: "name", platform: "IOS"}, 'type: "bundleIds"}};
appstore:BundleIdResponse result = check client->createBundleId(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "bundleIds",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/bundleIds"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/bundleIds"
  }
}
```

</div>
</details>

<details>
<summary>deleteBundleId</summary>

<div>

Deletes a specific bundle id.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the bundle id to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteBundleId("123456");
```

</div>
</details>

<details>
<summary>getAppRelationshipForBundleId</summary>

<div>

Retrieves the details of a specific bundle ID app linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested bundle ID app linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BundleIdAppLinkageResponse|error`

**Sample code:**

```ballerina
appstore:BundleIdAppLinkageResponse result = check client->getAppRelationshipForBundleId("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "apps",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/bundleIds/123456/relationships/app"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/bundleIds/123456/relationships/app"
  }
}
```

</div>
</details>

<details>
<summary>getBundleId</summary>

<div>

Retrieves the details of a specific bundle ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested bundle ID |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBundleIdQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BundleIdResponse|error`

**Sample code:**

```ballerina
appstore:BundleIdResponse result = check client->getBundleId("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "bundleIds",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/bundleIds/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/bundleIds/123456"
  }
}
```

</div>
</details>

<details>
<summary>getBundleIdCapabilitiesRelForBundleId</summary>

<div>

Retrieves the related bundle ID bundle ID capabilities linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested bundle ID bundle ID capabilities linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBundleIdCapabilitiesRelForBundleIdQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BundleIdBundleIdCapabilitiesLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:BundleIdBundleIdCapabilitiesLinkagesResponse result = check client->getBundleIdCapabilitiesRelForBundleId("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "bundleIdCapabilities",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/bundleIds/123456/relationships/bundleIdCapabilities"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/bundleIds/123456/relationships/bundleIdCapabilities"
  }
}
```

</div>
</details>

<details>
<summary>getProfilesRelationshipForBundleId</summary>

<div>

Retrieves the related bundle ID profiles linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested bundle ID profiles linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetProfilesRelationshipForBundleIdQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BundleIdProfilesLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:BundleIdProfilesLinkagesResponse result = check client->getProfilesRelationshipForBundleId("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "profiles",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/bundleIds/123456/relationships/profiles"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/bundleIds/123456/relationships/profiles"
  }
}
```

</div>
</details>

<details>
<summary>listAppForBundleId</summary>

<div>

Retrieves the related app.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppForBundleIdQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:AppWithoutIncludesResponse result = check client->listAppForBundleId("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "apps",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/bundleIds/123456/app"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/bundleIds/123456/app"
  }
}
```

</div>
</details>

<details>
<summary>listBundleIdCapabilitiesForBundleId</summary>

<div>

Retrieves a list of bundle ID capabilities.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested bundle ID capability |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBundleIdCapabilitiesForBundleIdQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BundleIdCapabilitiesWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:BundleIdCapabilitiesWithoutIncludesResponse result = check client->listBundleIdCapabilitiesForBundleId("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "bundleIdCapabilities",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/bundleIds/123456/bundleIdCapabilities"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/bundleIds/123456/bundleIdCapabilities"
  }
}
```

</div>
</details>

<details>
<summary>listBundleIds</summary>

<div>

Retrieves a list of bundle ids.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBundleIdsQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BundleIdsResponse|error`

**Sample code:**

```ballerina
appstore:BundleIdsResponse result = check client->listBundleIds();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "bundleIds",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/bundleIds"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/bundleIds"
  }
}
```

</div>
</details>

<details>
<summary>listProfilesForBundleId</summary>

<div>

Retrieves a list of profiles.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested profile |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListProfilesForBundleIdQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `ProfilesWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:ProfilesWithoutIncludesResponse result = check client->listProfilesForBundleId("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "profiles",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/bundleIds/123456/profiles"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/bundleIds/123456/profiles"
  }
}
```

</div>
</details>

<details>
<summary>updateBundleId</summary>

<div>

Updates the attributes of a specific bundle ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the bundle ID to update |
| `payload` | <code>BundleIdUpdateRequest</code> | Yes | The bundle ID representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `BundleIdResponse|error`

**Sample code:**

```ballerina
appstore:BundleIdUpdateRequest payload = {data: {id: "123456", 'type: "bundleIds"}};
appstore:BundleIdResponse result = check client->updateBundleId("123456", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "bundleIds",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/bundleIds/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/bundleIds/123456"
  }
}
```

</div>
</details>

#### Certificates

<details>
<summary>createCertificate</summary>

<div>

Creates a new certificate.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CertificateCreateRequest</code> | Yes | The certificate representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `CertificateResponse|error`

**Sample code:**

```ballerina
appstore:CertificateCreateRequest payload = {data: {attributes: {csrContent: "csrContent", certificateType: "APPLE_PAY"}, 'type: "certificates"}};
appstore:CertificateResponse result = check client->createCertificate(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "certificates",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/certificates"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/certificates"
  }
}
```

</div>
</details>

<details>
<summary>deleteCertificate</summary>

<div>

Deletes a specific certificate.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the certificate to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteCertificate("123456");
```

</div>
</details>

<details>
<summary>getCertificate</summary>

<div>

Retrieves the details of a specific certificate.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested certificate |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetCertificateQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CertificateResponse|error`

**Sample code:**

```ballerina
appstore:CertificateResponse result = check client->getCertificate("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "certificates",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/certificates/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/certificates/123456"
  }
}
```

</div>
</details>

<details>
<summary>getPassTypeIdRelForCertificate</summary>

<div>

Retrieves the details of a specific certificate pass type ID linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested certificate pass type ID linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `CertificatePassTypeIdLinkageResponse|error`

**Sample code:**

```ballerina
appstore:CertificatePassTypeIdLinkageResponse result = check client->getPassTypeIdRelForCertificate("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "passTypeIds",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/certificates/123456/relationships/passTypeId"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/certificates/123456/relationships/passTypeId"
  }
}
```

</div>
</details>

<details>
<summary>listCertificates</summary>

<div>

Retrieves a list of certificates.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListCertificatesQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CertificatesResponse|error`

**Sample code:**

```ballerina
appstore:CertificatesResponse result = check client->listCertificates();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "certificates",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/certificates"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/certificates"
  }
}
```

</div>
</details>

<details>
<summary>listPassTypeIdForCertificate</summary>

<div>

Retrieves the related pass type ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested pass type ID |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListPassTypeIdForCertificateQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `PassTypeIdResponse|error`

**Sample code:**

```ballerina
appstore:PassTypeIdResponse result = check client->listPassTypeIdForCertificate("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "passTypeIds",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/certificates/123456/passTypeId"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/certificates/123456/passTypeId"
  }
}
```

</div>
</details>

<details>
<summary>updateCertificate</summary>

<div>

Updates the attributes of a specific certificate.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the certificate to update |
| `payload` | <code>CertificateUpdateRequest</code> | Yes | The certificate representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `CertificateResponse|error`

**Sample code:**

```ballerina
appstore:CertificateUpdateRequest payload = {data: {id: "123456", 'type: "certificates"}};
appstore:CertificateResponse result = check client->updateCertificate("123456", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "certificates",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/certificates/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/certificates/123456"
  }
}
```

</div>
</details>

#### CI Artifacts

<details>
<summary>getCiArtifact</summary>

<div>

Retrieves the details of a specific CI artifact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI artifact |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetCiArtifactQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiArtifactResponse|error`

**Sample code:**

```ballerina
appstore:CiArtifactResponse result = check client->getCiArtifact("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "ciArtifacts",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/ciArtifacts/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciArtifacts/123456"
  }
}
```

</div>
</details>

#### CI Build Actions

<details>
<summary>getArtifactsRelForCiBuildAction</summary>

<div>

Retrieves the related CI build action artifacts linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI build action artifacts linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetArtifactsRelForCiBuildActionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiBuildActionArtifactsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:CiBuildActionArtifactsLinkagesResponse result = check client->getArtifactsRelForCiBuildAction("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "ciArtifacts",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/ciBuildActions/123456/relationships/artifacts"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciBuildActions/123456/relationships/artifacts"
  }
}
```

</div>
</details>

<details>
<summary>getBuildRunRelForCiBuildAction</summary>

<div>

Retrieves the details of a specific CI build action build run linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI build action build run linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `CiBuildActionBuildRunLinkageResponse|error`

**Sample code:**

```ballerina
appstore:CiBuildActionBuildRunLinkageResponse result = check client->getBuildRunRelForCiBuildAction("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "ciBuildRuns",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/ciBuildActions/123456/relationships/buildRun"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciBuildActions/123456/relationships/buildRun"
  }
}
```

</div>
</details>

<details>
<summary>getCiBuildAction</summary>

<div>

Retrieves the details of a specific CI build action.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI build action |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetCiBuildActionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiBuildActionResponse|error`

**Sample code:**

```ballerina
appstore:CiBuildActionResponse result = check client->getCiBuildAction("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "ciBuildActions",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/ciBuildActions/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciBuildActions/123456"
  }
}
```

</div>
</details>

<details>
<summary>getIssuesRelationshipForCiBuildAction</summary>

<div>

Retrieves the related CI build action issues linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI build action issues linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetIssuesRelationshipForCiBuildActionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiBuildActionIssuesLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:CiBuildActionIssuesLinkagesResponse result = check client->getIssuesRelationshipForCiBuildAction("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "ciIssues",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/ciBuildActions/123456/relationships/issues"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciBuildActions/123456/relationships/issues"
  }
}
```

</div>
</details>

<details>
<summary>getTestResultsRelForCiBuildAction</summary>

<div>

Retrieves the related CI build action test results linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI build action test results linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetTestResultsRelForCiBuildActionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiBuildActionTestResultsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:CiBuildActionTestResultsLinkagesResponse result = check client->getTestResultsRelForCiBuildAction("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "ciTestResults",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/ciBuildActions/123456/relationships/testResults"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciBuildActions/123456/relationships/testResults"
  }
}
```

</div>
</details>

<details>
<summary>listArtifactsForCiBuildAction</summary>

<div>

Retrieves a list of CI artifacts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI artifact |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListArtifactsForCiBuildActionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiArtifactsResponse|error`

**Sample code:**

```ballerina
appstore:CiArtifactsResponse result = check client->listArtifactsForCiBuildAction("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "ciArtifacts",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/ciBuildActions/123456/artifacts"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciBuildActions/123456/artifacts"
  }
}
```

</div>
</details>

<details>
<summary>listBuildRunForCiBuildAction</summary>

<div>

Retrieves the related CI build run.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI build run |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBuildRunForCiBuildActionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiBuildRunResponse|error`

**Sample code:**

```ballerina
appstore:CiBuildRunResponse result = check client->listBuildRunForCiBuildAction("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "ciBuildRuns",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/ciBuildActions/123456/buildRun"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciBuildActions/123456/buildRun"
  }
}
```

</div>
</details>

<details>
<summary>listIssuesForCiBuildAction</summary>

<div>

Retrieves a list of CI issues.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI issue |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListIssuesForCiBuildActionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiIssuesResponse|error`

**Sample code:**

```ballerina
appstore:CiIssuesResponse result = check client->listIssuesForCiBuildAction("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "ciIssues",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/ciBuildActions/123456/issues"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciBuildActions/123456/issues"
  }
}
```

</div>
</details>

<details>
<summary>listTestResultsForCiBuildAction</summary>

<div>

Retrieves a list of CI test results.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI test result |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListTestResultsForCiBuildActionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiTestResultsResponse|error`

**Sample code:**

```ballerina
appstore:CiTestResultsResponse result = check client->listTestResultsForCiBuildAction("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "ciTestResults",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/ciBuildActions/123456/testResults"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciBuildActions/123456/testResults"
  }
}
```

</div>
</details>

#### CI Build Runs

<details>
<summary>createCiBuildRun</summary>

<div>

Creates a new CI build run.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CiBuildRunCreateRequest</code> | Yes | The CI build run representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `CiBuildRunResponse|error`

**Sample code:**

```ballerina
appstore:CiBuildRunCreateRequest payload = {data: {'type: "ciBuildRuns"}};
appstore:CiBuildRunResponse result = check client->createCiBuildRun(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "ciBuildRuns",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/ciBuildRuns"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciBuildRuns"
  }
}
```

</div>
</details>

<details>
<summary>getActionsRelationshipForCiBuildRun</summary>

<div>

Retrieves the related CI build run actions linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI build run actions linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetActionsRelationshipForCiBuildRunQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiBuildRunActionsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:CiBuildRunActionsLinkagesResponse result = check client->getActionsRelationshipForCiBuildRun("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "ciBuildActions",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/ciBuildRuns/123456/relationships/actions"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciBuildRuns/123456/relationships/actions"
  }
}
```

</div>
</details>

<details>
<summary>getBuildsRelationshipForCiBuildRun</summary>

<div>

Retrieves the related CI build run builds linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI build run builds linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBuildsRelationshipForCiBuildRunQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiBuildRunBuildsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:CiBuildRunBuildsLinkagesResponse result = check client->getBuildsRelationshipForCiBuildRun("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "builds",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/ciBuildRuns/123456/relationships/builds"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciBuildRuns/123456/relationships/builds"
  }
}
```

</div>
</details>

<details>
<summary>getCiBuildRun</summary>

<div>

Retrieves the details of a specific CI build run.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI build run |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetCiBuildRunQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiBuildRunResponse|error`

**Sample code:**

```ballerina
appstore:CiBuildRunResponse result = check client->getCiBuildRun("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "ciBuildRuns",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/ciBuildRuns/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciBuildRuns/123456"
  }
}
```

</div>
</details>

<details>
<summary>listActionsForCiBuildRun</summary>

<div>

Retrieves a list of CI build actions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI build action |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListActionsForCiBuildRunQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiBuildActionsResponse|error`

**Sample code:**

```ballerina
appstore:CiBuildActionsResponse result = check client->listActionsForCiBuildRun("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "ciBuildActions",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/ciBuildRuns/123456/actions"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciBuildRuns/123456/actions"
  }
}
```

</div>
</details>

<details>
<summary>listBuildsForCiBuildRun</summary>

<div>

Retrieves a list of builds.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBuildsForCiBuildRunQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BuildsResponse|error`

**Sample code:**

```ballerina
appstore:BuildsResponse result = check client->listBuildsForCiBuildRun("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "builds",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/ciBuildRuns/123456/builds"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciBuildRuns/123456/builds"
  }
}
```

</div>
</details>

#### CI Issues

<details>
<summary>getCiIssue</summary>

<div>

Retrieves the details of a specific CI issue.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI issue |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetCiIssueQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiIssueResponse|error`

**Sample code:**

```ballerina
appstore:CiIssueResponse result = check client->getCiIssue("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "ciIssues",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/ciIssues/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciIssues/123456"
  }
}
```

</div>
</details>

#### CI Mac OS Versions

<details>
<summary>getCiMacOsVersion</summary>

<div>

Retrieves the details of a specific CI mac OS version.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI mac OS version |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetCiMacOsVersionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiMacOsVersionResponse|error`

**Sample code:**

```ballerina
appstore:CiMacOsVersionResponse result = check client->getCiMacOsVersion("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "ciMacOsVersions",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/ciMacOsVersions/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciMacOsVersions/123456"
  }
}
```

</div>
</details>

<details>
<summary>getXcodeVersionsRelForCiMacOsVersion</summary>

<div>

Retrieves the related CI mac OS version xcode versions linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI mac OS version xcode versions linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetXcodeVersionsRelForCiMacOsVersionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiMacOsVersionXcodeVersionsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:CiMacOsVersionXcodeVersionsLinkagesResponse result = check client->getXcodeVersionsRelForCiMacOsVersion("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "ciXcodeVersions",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/ciMacOsVersions/123456/relationships/xcodeVersions"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciMacOsVersions/123456/relationships/xcodeVersions"
  }
}
```

</div>
</details>

<details>
<summary>listCiMacOsVersions</summary>

<div>

Retrieves a list of CI mac OS versions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListCiMacOsVersionsQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiMacOsVersionsResponse|error`

**Sample code:**

```ballerina
appstore:CiMacOsVersionsResponse result = check client->listCiMacOsVersions();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "ciMacOsVersions",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/ciMacOsVersions"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciMacOsVersions"
  }
}
```

</div>
</details>

<details>
<summary>listXcodeVersionsForCiMacOsVersion</summary>

<div>

Retrieves a list of CI xcode versions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI xcode version |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListXcodeVersionsForCiMacOsVersionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiXcodeVersionsResponse|error`

**Sample code:**

```ballerina
appstore:CiXcodeVersionsResponse result = check client->listXcodeVersionsForCiMacOsVersion("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "ciXcodeVersions",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/ciMacOsVersions/123456/xcodeVersions"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciMacOsVersions/123456/xcodeVersions"
  }
}
```

</div>
</details>

#### CI Products

<details>
<summary>deleteCiProduct</summary>

<div>

Deletes a specific ci product.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the ci product to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteCiProduct("123456");
```

</div>
</details>

<details>
<summary>getAdditionalRepositoriesRelationship</summary>

<div>

Retrieves the related CI product additional repositories linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI product additional repositories linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetAdditionalRepositoriesRelationshipQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiProductAdditionalRepositoriesLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:CiProductAdditionalRepositoriesLinkagesResponse result = check client->getAdditionalRepositoriesRelationship("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "scmRepositories",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/ciProducts/123456/relationships/additionalRepositories"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciProducts/123456/relationships/additionalRepositories"
  }
}
```

</div>
</details>

<details>
<summary>getAppRelationshipForCiProduct</summary>

<div>

Retrieves the details of a specific CI product app linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI product app linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `CiProductAppLinkageResponse|error`

**Sample code:**

```ballerina
appstore:CiProductAppLinkageResponse result = check client->getAppRelationshipForCiProduct("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "apps",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/ciProducts/123456/relationships/app"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciProducts/123456/relationships/app"
  }
}
```

</div>
</details>

<details>
<summary>getBuildRunsRelationshipForCiProduct</summary>

<div>

Retrieves the related CI product build runs linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI product build runs linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBuildRunsRelationshipForCiProductQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiProductBuildRunsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:CiProductBuildRunsLinkagesResponse result = check client->getBuildRunsRelationshipForCiProduct("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "ciBuildRuns",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/ciProducts/123456/relationships/buildRuns"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciProducts/123456/relationships/buildRuns"
  }
}
```

</div>
</details>

<details>
<summary>getCiProduct</summary>

<div>

Retrieves the details of a specific CI product.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI product |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetCiProductQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiProductResponse|error`

**Sample code:**

```ballerina
appstore:CiProductResponse result = check client->getCiProduct("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "ciProducts",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/ciProducts/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciProducts/123456"
  }
}
```

</div>
</details>

<details>
<summary>getPrimaryRepositoriesRelForCiProduct</summary>

<div>

Retrieves the related CI product primary repositories linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI product primary repositories linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetPrimaryRepositoriesRelForCiProductQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiProductPrimaryRepositoriesLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:CiProductPrimaryRepositoriesLinkagesResponse result = check client->getPrimaryRepositoriesRelForCiProduct("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "scmRepositories",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/ciProducts/123456/relationships/primaryRepositories"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciProducts/123456/relationships/primaryRepositories"
  }
}
```

</div>
</details>

<details>
<summary>getWorkflowsRelationshipForCiProduct</summary>

<div>

Retrieves the related CI product workflows linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI product workflows linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetWorkflowsRelationshipForCiProductQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiProductWorkflowsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:CiProductWorkflowsLinkagesResponse result = check client->getWorkflowsRelationshipForCiProduct("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "ciWorkflows",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/ciProducts/123456/relationships/workflows"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciProducts/123456/relationships/workflows"
  }
}
```

</div>
</details>

<details>
<summary>listAdditionalRepositoriesForProduct</summary>

<div>

Retrieves a list of SCM repositories.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested SCM repository |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAdditionalRepositoriesForProductQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `ScmRepositoriesResponse|error`

**Sample code:**

```ballerina
appstore:ScmRepositoriesResponse result = check client->listAdditionalRepositoriesForProduct("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "scmRepositories",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/ciProducts/123456/additionalRepositories"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciProducts/123456/additionalRepositories"
  }
}
```

</div>
</details>

<details>
<summary>listAppForCiProduct</summary>

<div>

Retrieves the related app.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppForCiProductQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppResponse|error`

**Sample code:**

```ballerina
appstore:AppResponse result = check client->listAppForCiProduct("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "apps",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/ciProducts/123456/app"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciProducts/123456/app"
  }
}
```

</div>
</details>

<details>
<summary>listBuildRunsForCiProduct</summary>

<div>

Retrieves a list of CI build runs.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI build run |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBuildRunsForCiProductQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiBuildRunsResponse|error`

**Sample code:**

```ballerina
appstore:CiBuildRunsResponse result = check client->listBuildRunsForCiProduct("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "ciBuildRuns",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/ciProducts/123456/buildRuns"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciProducts/123456/buildRuns"
  }
}
```

</div>
</details>

<details>
<summary>listCiProducts</summary>

<div>

Retrieves a list of CI products.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListCiProductsQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiProductsResponse|error`

**Sample code:**

```ballerina
appstore:CiProductsResponse result = check client->listCiProducts();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "ciProducts",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/ciProducts"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciProducts"
  }
}
```

</div>
</details>

<details>
<summary>listPrimaryRepositoriesForCiProduct</summary>

<div>

Retrieves a list of SCM repositories.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested SCM repository |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListPrimaryRepositoriesForCiProductQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `ScmRepositoriesResponse|error`

**Sample code:**

```ballerina
appstore:ScmRepositoriesResponse result = check client->listPrimaryRepositoriesForCiProduct("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "scmRepositories",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/ciProducts/123456/primaryRepositories"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciProducts/123456/primaryRepositories"
  }
}
```

</div>
</details>

<details>
<summary>listWorkflowsForCiProduct</summary>

<div>

Retrieves a list of CI workflows.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI workflow |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListWorkflowsForCiProductQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiWorkflowsResponse|error`

**Sample code:**

```ballerina
appstore:CiWorkflowsResponse result = check client->listWorkflowsForCiProduct("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "ciWorkflows",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/ciProducts/123456/workflows"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciProducts/123456/workflows"
  }
}
```

</div>
</details>

#### CI Test Results

<details>
<summary>getCiTestResult</summary>

<div>

Retrieves the details of a specific CI test result.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI test result |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetCiTestResultQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiTestResultResponse|error`

**Sample code:**

```ballerina
appstore:CiTestResultResponse result = check client->getCiTestResult("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "ciTestResults",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/ciTestResults/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciTestResults/123456"
  }
}
```

</div>
</details>

#### CI Workflows

<details>
<summary>createCiWorkflow</summary>

<div>

Creates a new CI workflow.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CiWorkflowCreateRequest</code> | Yes | The CI workflow representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `CiWorkflowResponse|error`

**Sample code:**

```ballerina
appstore:CiWorkflowCreateRequest payload = {data: {attributes: {description: "description", clean: false, containerFilePath: "containerFilePath", isEnabled: false, name: "name", actions: ["actions"]}, 'type: "ciWorkflows"}};
appstore:CiWorkflowResponse result = check client->createCiWorkflow(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "ciWorkflows",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/ciWorkflows"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciWorkflows"
  }
}
```

</div>
</details>

<details>
<summary>deleteCiWorkflow</summary>

<div>

Deletes a specific ci workflow.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the ci workflow to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteCiWorkflow("123456");
```

</div>
</details>

<details>
<summary>getBuildRunsRelationshipForCiWorkflow</summary>

<div>

Retrieves the related CI workflow build runs linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI workflow build runs linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBuildRunsRelationshipForCiWorkflowQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiWorkflowBuildRunsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:CiWorkflowBuildRunsLinkagesResponse result = check client->getBuildRunsRelationshipForCiWorkflow("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "ciBuildRuns",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/ciWorkflows/123456/relationships/buildRuns"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciWorkflows/123456/relationships/buildRuns"
  }
}
```

</div>
</details>

<details>
<summary>getCiWorkflow</summary>

<div>

Retrieves the details of a specific CI workflow.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI workflow |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetCiWorkflowQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiWorkflowResponse|error`

**Sample code:**

```ballerina
appstore:CiWorkflowResponse result = check client->getCiWorkflow("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "ciWorkflows",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/ciWorkflows/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciWorkflows/123456"
  }
}
```

</div>
</details>

<details>
<summary>getRepositoryRelForCiWorkflow</summary>

<div>

Retrieves the details of a specific CI workflow repository linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI workflow repository linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `CiWorkflowRepositoryLinkageResponse|error`

**Sample code:**

```ballerina
appstore:CiWorkflowRepositoryLinkageResponse result = check client->getRepositoryRelForCiWorkflow("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "scmRepositories",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/ciWorkflows/123456/relationships/repository"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciWorkflows/123456/relationships/repository"
  }
}
```

</div>
</details>

<details>
<summary>listBuildRunsForCiWorkflow</summary>

<div>

Retrieves a list of CI build runs.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI build run |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBuildRunsForCiWorkflowQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiBuildRunsResponse|error`

**Sample code:**

```ballerina
appstore:CiBuildRunsResponse result = check client->listBuildRunsForCiWorkflow("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "ciBuildRuns",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/ciWorkflows/123456/buildRuns"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciWorkflows/123456/buildRuns"
  }
}
```

</div>
</details>

<details>
<summary>listRepositoryForCiWorkflow</summary>

<div>

Retrieves the related SCM repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested SCM repository |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListRepositoryForCiWorkflowQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `ScmRepositoryResponse|error`

**Sample code:**

```ballerina
appstore:ScmRepositoryResponse result = check client->listRepositoryForCiWorkflow("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "scmRepositories",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/ciWorkflows/123456/repository"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciWorkflows/123456/repository"
  }
}
```

</div>
</details>

<details>
<summary>updateCiWorkflow</summary>

<div>

Updates the attributes of a specific CI workflow.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the CI workflow to update |
| `payload` | <code>CiWorkflowUpdateRequest</code> | Yes | The CI workflow representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `CiWorkflowResponse|error`

**Sample code:**

```ballerina
appstore:CiWorkflowUpdateRequest payload = {data: {id: "123456", 'type: "ciWorkflows"}};
appstore:CiWorkflowResponse result = check client->updateCiWorkflow("123456", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "ciWorkflows",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/ciWorkflows/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciWorkflows/123456"
  }
}
```

</div>
</details>

#### CI Xcode Versions

<details>
<summary>getCiXcodeVersion</summary>

<div>

Retrieves the details of a specific CI xcode version.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI xcode version |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetCiXcodeVersionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiXcodeVersionResponse|error`

**Sample code:**

```ballerina
appstore:CiXcodeVersionResponse result = check client->getCiXcodeVersion("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "ciXcodeVersions",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/ciXcodeVersions/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciXcodeVersions/123456"
  }
}
```

</div>
</details>

<details>
<summary>getMacOsVersionsRelForCiXcodeVersion</summary>

<div>

Retrieves the related CI xcode version mac OS versions linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI xcode version mac OS versions linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetMacOsVersionsRelForCiXcodeVersionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiXcodeVersionMacOsVersionsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:CiXcodeVersionMacOsVersionsLinkagesResponse result = check client->getMacOsVersionsRelForCiXcodeVersion("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "ciMacOsVersions",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/ciXcodeVersions/123456/relationships/macOsVersions"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciXcodeVersions/123456/relationships/macOsVersions"
  }
}
```

</div>
</details>

<details>
<summary>listCiXcodeVersions</summary>

<div>

Retrieves a list of CI xcode versions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListCiXcodeVersionsQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiXcodeVersionsResponse|error`

**Sample code:**

```ballerina
appstore:CiXcodeVersionsResponse result = check client->listCiXcodeVersions();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "ciXcodeVersions",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/ciXcodeVersions"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciXcodeVersions"
  }
}
```

</div>
</details>

<details>
<summary>listMacOsVersionsForCiXcodeVersion</summary>

<div>

Retrieves a list of CI mac OS versions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested CI mac OS version |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListMacOsVersionsForCiXcodeVersionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CiMacOsVersionsResponse|error`

**Sample code:**

```ballerina
appstore:CiMacOsVersionsResponse result = check client->listMacOsVersionsForCiXcodeVersion("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "ciMacOsVersions",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/ciXcodeVersions/123456/macOsVersions"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/ciXcodeVersions/123456/macOsVersions"
  }
}
```

</div>
</details>

#### Customer Review Responses

<details>
<summary>createCustomerReviewResponse</summary>

<div>

Creates a new customer review response v1.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CustomerReviewResponseV1CreateRequest</code> | Yes | The customer review response v1 representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `CustomerReviewResponseV1Response|error`

**Sample code:**

```ballerina
appstore:CustomerReviewResponseV1CreateRequest payload = {data: {attributes: {responseBody: "responseBody"}, 'type: "customerReviewResponses"}};
appstore:CustomerReviewResponseV1Response result = check client->createCustomerReviewResponse(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "customerReviewResponses",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/customerReviewResponses"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/customerReviewResponses"
  }
}
```

</div>
</details>

<details>
<summary>deleteCustomerReviewResponse</summary>

<div>

Deletes a specific customer review response.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the customer review response to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteCustomerReviewResponse("123456");
```

</div>
</details>

<details>
<summary>getCustomerReviewResponse</summary>

<div>

Retrieves the details of a specific customer review response v1.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested customer review response v1 |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetCustomerReviewResponseQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CustomerReviewResponseV1Response|error`

**Sample code:**

```ballerina
appstore:CustomerReviewResponseV1Response result = check client->getCustomerReviewResponse("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "customerReviewResponses",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/customerReviewResponses/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/customerReviewResponses/123456"
  }
}
```

</div>
</details>

#### Customer Reviews

<details>
<summary>getCustomerReview</summary>

<div>

Retrieves the details of a specific customer review.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested customer review |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetCustomerReviewQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CustomerReviewResponse|error`

**Sample code:**

```ballerina
appstore:CustomerReviewResponse result = check client->getCustomerReview("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "customerReviews",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/customerReviews/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/customerReviews/123456"
  }
}
```

</div>
</details>

<details>
<summary>getResponseRelForCustomerReview</summary>

<div>

Retrieves the details of a specific customer review response linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested customer review response linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `CustomerReviewResponseLinkageResponse|error`

**Sample code:**

```ballerina
appstore:CustomerReviewResponseLinkageResponse result = check client->getResponseRelForCustomerReview("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "customerReviewResponses",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/customerReviews/123456/relationships/response"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/customerReviews/123456/relationships/response"
  }
}
```

</div>
</details>

<details>
<summary>listResponseForCustomerReview</summary>

<div>

Retrieves the related customer review response v1.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested customer review response v1 |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListResponseForCustomerReviewQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CustomerReviewResponseV1Response|error`

**Sample code:**

```ballerina
appstore:CustomerReviewResponseV1Response result = check client->listResponseForCustomerReview("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "customerReviewResponses",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/customerReviews/123456/response"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/customerReviews/123456/response"
  }
}
```

</div>
</details>

#### Devices

<details>
<summary>createDevice</summary>

<div>

Creates a new device.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>DeviceCreateRequest</code> | Yes | The device representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `DeviceResponse|error`

**Sample code:**

```ballerina
appstore:DeviceCreateRequest payload = {data: {attributes: {name: "name", udid: "udid", platform: "IOS"}, 'type: "devices"}};
appstore:DeviceResponse result = check client->createDevice(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "devices",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/devices"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/devices"
  }
}
```

</div>
</details>

<details>
<summary>getDevice</summary>

<div>

Retrieves the details of a specific device.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested device |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetDeviceQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `DeviceResponse|error`

**Sample code:**

```ballerina
appstore:DeviceResponse result = check client->getDevice("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "devices",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/devices/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/devices/123456"
  }
}
```

</div>
</details>

<details>
<summary>listDevices</summary>

<div>

Retrieves a list of devices.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListDevicesQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `DevicesResponse|error`

**Sample code:**

```ballerina
appstore:DevicesResponse result = check client->listDevices();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "devices",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/devices"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/devices"
  }
}
```

</div>
</details>

<details>
<summary>updateDevice</summary>

<div>

Updates the attributes of a specific device.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the device to update |
| `payload` | <code>DeviceUpdateRequest</code> | Yes | The device representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `DeviceResponse|error`

**Sample code:**

```ballerina
appstore:DeviceUpdateRequest payload = {data: {id: "123456", 'type: "devices"}};
appstore:DeviceResponse result = check client->updateDevice("123456", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "devices",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/devices/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/devices/123456"
  }
}
```

</div>
</details>

#### Diagnostic Signatures

<details>
<summary>listLogsForDiagnosticSignature</summary>

<div>

Retrieves the related diagnostic log.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested diagnostic log |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListLogsForDiagnosticSignatureQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `DiagnosticLogs|error`

**Sample code:**

```ballerina
appstore:DiagnosticLogs result = check client->listLogsForDiagnosticSignature("123456");
```

**Sample response:**

```json
{}
```

</div>
</details>

#### End App Availability Pre Orders

<details>
<summary>createEndAppAvailabilityPreOrder</summary>

<div>

Creates a new end app availability pre order.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>EndAppAvailabilityPreOrderCreateRequest</code> | Yes | The end app availability pre order representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `EndAppAvailabilityPreOrderResponse|error`

**Sample code:**

```ballerina
appstore:EndAppAvailabilityPreOrderCreateRequest payload = {data: {'type: "endAppAvailabilityPreOrders"}};
appstore:EndAppAvailabilityPreOrderResponse result = check client->createEndAppAvailabilityPreOrder(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "endAppAvailabilityPreOrders",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/endAppAvailabilityPreOrders"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/endAppAvailabilityPreOrders"
  }
}
```

</div>
</details>

#### End User License Agreements

<details>
<summary>createEndUserLicenseAgreement</summary>

<div>

Creates a new end user license agreement.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>EndUserLicenseAgreementCreateRequest</code> | Yes | The end user license agreement representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `EndUserLicenseAgreementResponse|error`

**Sample code:**

```ballerina
appstore:EndUserLicenseAgreementCreateRequest payload = {data: {attributes: {agreementText: "agreementText"}, 'type: "endUserLicenseAgreements"}};
appstore:EndUserLicenseAgreementResponse result = check client->createEndUserLicenseAgreement(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "endUserLicenseAgreements",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/endUserLicenseAgreements"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/endUserLicenseAgreements"
  }
}
```

</div>
</details>

<details>
<summary>deleteEndUserLicenseAgreement</summary>

<div>

Deletes a specific end user license agreement.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the end user license agreement to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteEndUserLicenseAgreement("123456");
```

</div>
</details>

<details>
<summary>getEndUserLicenseAgreement</summary>

<div>

Retrieves the details of a specific end user license agreement.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested end user license agreement |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetEndUserLicenseAgreementQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `EndUserLicenseAgreementResponse|error`

**Sample code:**

```ballerina
appstore:EndUserLicenseAgreementResponse result = check client->getEndUserLicenseAgreement("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "endUserLicenseAgreements",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/endUserLicenseAgreements/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/endUserLicenseAgreements/123456"
  }
}
```

</div>
</details>

<details>
<summary>getTerritoriesRelForLicenseAgreement</summary>

<div>

Retrieves the related end user license agreement territories linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested end user license agreement territories linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetTerritoriesRelForLicenseAgreementQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `EndUserLicenseAgreementTerritoriesLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:EndUserLicenseAgreementTerritoriesLinkagesResponse result = check client->getTerritoriesRelForLicenseAgreement("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "territories",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/endUserLicenseAgreements/123456/relationships/territories"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/endUserLicenseAgreements/123456/relationships/territories"
  }
}
```

</div>
</details>

<details>
<summary>listTerritoriesForLicenseAgreement</summary>

<div>

Retrieves a list of territories.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested territory |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListTerritoriesForLicenseAgreementQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `TerritoriesWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:TerritoriesWithoutIncludesResponse result = check client->listTerritoriesForLicenseAgreement("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "territories",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/endUserLicenseAgreements/123456/territories"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/endUserLicenseAgreements/123456/territories"
  }
}
```

</div>
</details>

<details>
<summary>updateEndUserLicenseAgreement</summary>

<div>

Updates the attributes of a specific end user license agreement.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the end user license agreement to update |
| `payload` | <code>EndUserLicenseAgreementUpdateRequest</code> | Yes | The end user license agreement representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `EndUserLicenseAgreementResponse|error`

**Sample code:**

```ballerina
appstore:EndUserLicenseAgreementUpdateRequest payload = {data: {id: "123456", 'type: "endUserLicenseAgreements"}};
appstore:EndUserLicenseAgreementResponse result = check client->updateEndUserLicenseAgreement("123456", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "endUserLicenseAgreements",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/endUserLicenseAgreements/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/endUserLicenseAgreements/123456"
  }
}
```

</div>
</details>

#### Finance Reports

<details>
<summary>listFinanceReports</summary>

<div>

Retrieves the related http.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListFinanceReportsQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
appstore:http:Response result = check client->listFinanceReports();
```

</div>
</details>

#### Marketplace Search Details

<details>
<summary>createMarketplaceSearchDetail</summary>

<div>

Creates a new marketplace search detail.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>MarketplaceSearchDetailCreateRequest</code> | Yes | The marketplace search detail representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `MarketplaceSearchDetailResponse|error`

**Sample code:**

```ballerina
appstore:MarketplaceSearchDetailCreateRequest payload = {data: {attributes: {catalogUrl: "catalogUrl"}, 'type: "marketplaceSearchDetails"}};
appstore:MarketplaceSearchDetailResponse result = check client->createMarketplaceSearchDetail(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "marketplaceSearchDetails",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/marketplaceSearchDetails"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/marketplaceSearchDetails"
  }
}
```

</div>
</details>

<details>
<summary>deleteMarketplaceSearchDetail</summary>

<div>

Deletes a specific marketplace search detail.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the marketplace search detail to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteMarketplaceSearchDetail("123456");
```

</div>
</details>

<details>
<summary>updateMarketplaceSearchDetail</summary>

<div>

Updates the attributes of a specific marketplace search detail.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the marketplace search detail to update |
| `payload` | <code>MarketplaceSearchDetailUpdateRequest</code> | Yes | The marketplace search detail representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `MarketplaceSearchDetailResponse|error`

**Sample code:**

```ballerina
appstore:MarketplaceSearchDetailUpdateRequest payload = {data: {id: "123456", 'type: "marketplaceSearchDetails"}};
appstore:MarketplaceSearchDetailResponse result = check client->updateMarketplaceSearchDetail("123456", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "marketplaceSearchDetails",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/marketplaceSearchDetails/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/marketplaceSearchDetails/123456"
  }
}
```

</div>
</details>

#### Merchant IDs

<details>
<summary>createMerchantId</summary>

<div>

Creates a new merchant ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>MerchantIdCreateRequest</code> | Yes | The merchant ID representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `MerchantIdResponse|error`

**Sample code:**

```ballerina
appstore:MerchantIdCreateRequest payload = {data: {attributes: {identifier: "identifier", name: "name"}, 'type: "merchantIds"}};
appstore:MerchantIdResponse result = check client->createMerchantId(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "merchantIds",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/merchantIds"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/merchantIds"
  }
}
```

</div>
</details>

<details>
<summary>deleteMerchantId</summary>

<div>

Deletes a specific merchant id.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the merchant id to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteMerchantId("123456");
```

</div>
</details>

<details>
<summary>getCertificatesRelForMerchantId</summary>

<div>

Retrieves the related merchant ID certificates linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested merchant ID certificates linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetCertificatesRelForMerchantIdQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `MerchantIdCertificatesLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:MerchantIdCertificatesLinkagesResponse result = check client->getCertificatesRelForMerchantId("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "certificates",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/merchantIds/123456/relationships/certificates"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/merchantIds/123456/relationships/certificates"
  }
}
```

</div>
</details>

<details>
<summary>getMerchantId</summary>

<div>

Retrieves the details of a specific merchant ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested merchant ID |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetMerchantIdQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `MerchantIdResponse|error`

**Sample code:**

```ballerina
appstore:MerchantIdResponse result = check client->getMerchantId("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "merchantIds",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/merchantIds/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/merchantIds/123456"
  }
}
```

</div>
</details>

<details>
<summary>listCertificatesForMerchantId</summary>

<div>

Retrieves a list of certificates.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested certificate |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListCertificatesForMerchantIdQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CertificatesResponse|error`

**Sample code:**

```ballerina
appstore:CertificatesResponse result = check client->listCertificatesForMerchantId("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "certificates",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/merchantIds/123456/certificates"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/merchantIds/123456/certificates"
  }
}
```

</div>
</details>

<details>
<summary>listMerchantIds</summary>

<div>

Retrieves a list of merchant ids.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListMerchantIdsQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `MerchantIdsResponse|error`

**Sample code:**

```ballerina
appstore:MerchantIdsResponse result = check client->listMerchantIds();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "merchantIds",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/merchantIds"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/merchantIds"
  }
}
```

</div>
</details>

<details>
<summary>updateMerchantId</summary>

<div>

Updates the attributes of a specific merchant ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the merchant ID to update |
| `payload` | <code>MerchantIdUpdateRequest</code> | Yes | The merchant ID representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `MerchantIdResponse|error`

**Sample code:**

```ballerina
appstore:MerchantIdUpdateRequest payload = {data: {id: "123456", 'type: "merchantIds"}};
appstore:MerchantIdResponse result = check client->updateMerchantId("123456", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "merchantIds",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/merchantIds/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/merchantIds/123456"
  }
}
```

</div>
</details>

#### Nominations

<details>
<summary>createNomination</summary>

<div>

Creates a new nomination.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>NominationCreateRequest</code> | Yes | The nomination representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `NominationResponse|error`

**Sample code:**

```ballerina
appstore:NominationCreateRequest payload = {data: {attributes: {description: "description", 'type: "APP_LAUNCH", submitted: false, publishStartDate: "publishStartDate", name: "name"}, 'type: "nominations"}};
appstore:NominationResponse result = check client->createNomination(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "nominations",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/nominations"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/nominations"
  }
}
```

</div>
</details>

<details>
<summary>deleteNomination</summary>

<div>

Deletes a specific nomination.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the nomination to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteNomination("123456");
```

</div>
</details>

<details>
<summary>getNomination</summary>

<div>

Retrieves the details of a specific nomination.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested nomination |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetNominationQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `NominationResponse|error`

**Sample code:**

```ballerina
appstore:NominationResponse result = check client->getNomination("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "nominations",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/nominations/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/nominations/123456"
  }
}
```

</div>
</details>

<details>
<summary>listNominations</summary>

<div>

Retrieves a list of nominations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListNominationsQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `NominationsResponse|error`

**Sample code:**

```ballerina
appstore:NominationsResponse result = check client->listNominations();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "nominations",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/nominations"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/nominations"
  }
}
```

</div>
</details>

<details>
<summary>updateNomination</summary>

<div>

Updates the attributes of a specific nomination.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the nomination to update |
| `payload` | <code>NominationUpdateRequest</code> | Yes | The nomination representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `NominationResponse|error`

**Sample code:**

```ballerina
appstore:NominationUpdateRequest payload = {data: {id: "123456", 'type: "nominations"}};
appstore:NominationResponse result = check client->updateNomination("123456", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "nominations",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/nominations/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/nominations/123456"
  }
}
```

</div>
</details>

#### Pass Type IDs

<details>
<summary>createPassTypeId</summary>

<div>

Creates a new pass type ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PassTypeIdCreateRequest</code> | Yes | The pass type ID representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `PassTypeIdResponse|error`

**Sample code:**

```ballerina
appstore:PassTypeIdCreateRequest payload = {data: {attributes: {identifier: "identifier", name: "name"}, 'type: "passTypeIds"}};
appstore:PassTypeIdResponse result = check client->createPassTypeId(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "passTypeIds",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/passTypeIds"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/passTypeIds"
  }
}
```

</div>
</details>

<details>
<summary>deletePassTypeId</summary>

<div>

Deletes a specific pass type id.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the pass type id to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deletePassTypeId("123456");
```

</div>
</details>

<details>
<summary>getCertificatesRelForPassTypeId</summary>

<div>

Retrieves the related pass type ID certificates linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested pass type ID certificates linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetCertificatesRelForPassTypeIdQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `PassTypeIdCertificatesLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:PassTypeIdCertificatesLinkagesResponse result = check client->getCertificatesRelForPassTypeId("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "certificates",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/passTypeIds/123456/relationships/certificates"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/passTypeIds/123456/relationships/certificates"
  }
}
```

</div>
</details>

<details>
<summary>getPassTypeId</summary>

<div>

Retrieves the details of a specific pass type ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested pass type ID |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetPassTypeIdQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `PassTypeIdResponse|error`

**Sample code:**

```ballerina
appstore:PassTypeIdResponse result = check client->getPassTypeId("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "passTypeIds",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/passTypeIds/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/passTypeIds/123456"
  }
}
```

</div>
</details>

<details>
<summary>listCertificatesForPassTypeId</summary>

<div>

Retrieves a list of certificates.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested certificate |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListCertificatesForPassTypeIdQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CertificatesResponse|error`

**Sample code:**

```ballerina
appstore:CertificatesResponse result = check client->listCertificatesForPassTypeId("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "certificates",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/passTypeIds/123456/certificates"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/passTypeIds/123456/certificates"
  }
}
```

</div>
</details>

<details>
<summary>listPassTypeIds</summary>

<div>

Retrieves a list of pass type ids.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListPassTypeIdsQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `PassTypeIdsResponse|error`

**Sample code:**

```ballerina
appstore:PassTypeIdsResponse result = check client->listPassTypeIds();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "passTypeIds",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/passTypeIds"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/passTypeIds"
  }
}
```

</div>
</details>

<details>
<summary>updatePassTypeId</summary>

<div>

Updates the attributes of a specific pass type ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the pass type ID to update |
| `payload` | <code>PassTypeIdUpdateRequest</code> | Yes | The pass type ID representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `PassTypeIdResponse|error`

**Sample code:**

```ballerina
appstore:PassTypeIdUpdateRequest payload = {data: {id: "123456", 'type: "passTypeIds"}};
appstore:PassTypeIdResponse result = check client->updatePassTypeId("123456", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "passTypeIds",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/passTypeIds/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/passTypeIds/123456"
  }
}
```

</div>
</details>

#### Pre Release Versions

<details>
<summary>getAppRelForPreReleaseVersion</summary>

<div>

Retrieves the details of a specific prerelease version app linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested prerelease version app linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `PrereleaseVersionAppLinkageResponse|error`

**Sample code:**

```ballerina
appstore:PrereleaseVersionAppLinkageResponse result = check client->getAppRelForPreReleaseVersion("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "apps",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/preReleaseVersions/123456/relationships/app"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/preReleaseVersions/123456/relationships/app"
  }
}
```

</div>
</details>

<details>
<summary>getBuildsRelForPreReleaseVersion</summary>

<div>

Retrieves the related prerelease version builds linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested prerelease version builds linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetBuildsRelForPreReleaseVersionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `PrereleaseVersionBuildsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:PrereleaseVersionBuildsLinkagesResponse result = check client->getBuildsRelForPreReleaseVersion("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "builds",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/preReleaseVersions/123456/relationships/builds"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/preReleaseVersions/123456/relationships/builds"
  }
}
```

</div>
</details>

<details>
<summary>getPreReleaseVersion</summary>

<div>

Retrieves the details of a specific prerelease version.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested prerelease version |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetPreReleaseVersionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `PrereleaseVersionResponse|error`

**Sample code:**

```ballerina
appstore:PrereleaseVersionResponse result = check client->getPreReleaseVersion("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "preReleaseVersions",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/preReleaseVersions/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/preReleaseVersions/123456"
  }
}
```

</div>
</details>

<details>
<summary>listAppForPreReleaseVersion</summary>

<div>

Retrieves the related app.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListAppForPreReleaseVersionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:AppWithoutIncludesResponse result = check client->listAppForPreReleaseVersion("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "apps",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/preReleaseVersions/123456/app"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/preReleaseVersions/123456/app"
  }
}
```

</div>
</details>

<details>
<summary>listBuildsForPreReleaseVersion</summary>

<div>

Retrieves a list of builds.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested build |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBuildsForPreReleaseVersionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BuildsWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:BuildsWithoutIncludesResponse result = check client->listBuildsForPreReleaseVersion("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "builds",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/preReleaseVersions/123456/builds"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/preReleaseVersions/123456/builds"
  }
}
```

</div>
</details>

<details>
<summary>listPreReleaseVersions</summary>

<div>

Retrieves a list of pre release versions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListPreReleaseVersionsQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `PreReleaseVersionsResponse|error`

**Sample code:**

```ballerina
appstore:PreReleaseVersionsResponse result = check client->listPreReleaseVersions();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "preReleaseVersions",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/preReleaseVersions"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/preReleaseVersions"
  }
}
```

</div>
</details>

#### Profiles

<details>
<summary>createProfile</summary>

<div>

Creates a new profile.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ProfileCreateRequest</code> | Yes | The profile representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `ProfileResponse|error`

**Sample code:**

```ballerina
appstore:ProfileCreateRequest payload = {data: {attributes: {profileType: "IOS_APP_DEVELOPMENT", name: "name"}, 'type: "profiles"}};
appstore:ProfileResponse result = check client->createProfile(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "profiles",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/profiles"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/profiles"
  }
}
```

</div>
</details>

<details>
<summary>deleteProfile</summary>

<div>

Deletes a specific profile.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the profile to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteProfile("123456");
```

</div>
</details>

<details>
<summary>getBundleIdRelationshipForProfile</summary>

<div>

Retrieves the details of a specific profile bundle ID linkage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested profile bundle ID linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `ProfileBundleIdLinkageResponse|error`

**Sample code:**

```ballerina
appstore:ProfileBundleIdLinkageResponse result = check client->getBundleIdRelationshipForProfile("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "bundleIds",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/profiles/123456/relationships/bundleId"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/profiles/123456/relationships/bundleId"
  }
}
```

</div>
</details>

<details>
<summary>getCertificatesRelationshipForProfile</summary>

<div>

Retrieves the related profile certificates linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested profile certificates linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetCertificatesRelationshipForProfileQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `ProfileCertificatesLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:ProfileCertificatesLinkagesResponse result = check client->getCertificatesRelationshipForProfile("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "certificates",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/profiles/123456/relationships/certificates"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/profiles/123456/relationships/certificates"
  }
}
```

</div>
</details>

<details>
<summary>getDevicesRelationshipForProfile</summary>

<div>

Retrieves the related profile devices linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested profile devices linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetDevicesRelationshipForProfileQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `ProfileDevicesLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:ProfileDevicesLinkagesResponse result = check client->getDevicesRelationshipForProfile("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "devices",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/profiles/123456/relationships/devices"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/profiles/123456/relationships/devices"
  }
}
```

</div>
</details>

<details>
<summary>getProfile</summary>

<div>

Retrieves the details of a specific profile.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested profile |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetProfileQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `ProfileResponse|error`

**Sample code:**

```ballerina
appstore:ProfileResponse result = check client->getProfile("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "profiles",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/profiles/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/profiles/123456"
  }
}
```

</div>
</details>

<details>
<summary>listBundleIdForProfile</summary>

<div>

Retrieves the related bundle ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested bundle ID |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListBundleIdForProfileQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `BundleIdWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:BundleIdWithoutIncludesResponse result = check client->listBundleIdForProfile("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "bundleIds",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/profiles/123456/bundleId"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/profiles/123456/bundleId"
  }
}
```

</div>
</details>

<details>
<summary>listCertificatesForProfile</summary>

<div>

Retrieves a list of certificates.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested certificate |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListCertificatesForProfileQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `CertificatesWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:CertificatesWithoutIncludesResponse result = check client->listCertificatesForProfile("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "certificates",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/profiles/123456/certificates"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/profiles/123456/certificates"
  }
}
```

</div>
</details>

<details>
<summary>listDevicesForProfile</summary>

<div>

Retrieves a list of devices.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested device |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListDevicesForProfileQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `DevicesWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:DevicesWithoutIncludesResponse result = check client->listDevicesForProfile("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "devices",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/profiles/123456/devices"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/profiles/123456/devices"
  }
}
```

</div>
</details>

<details>
<summary>listProfiles</summary>

<div>

Retrieves a list of profiles.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListProfilesQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `ProfilesResponse|error`

**Sample code:**

```ballerina
appstore:ProfilesResponse result = check client->listProfiles();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "profiles",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/profiles"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/profiles"
  }
}
```

</div>
</details>

#### Review Submission Items

<details>
<summary>createReviewSubmissionItem</summary>

<div>

Creates a new review submission item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ReviewSubmissionItemCreateRequest</code> | Yes | The review submission item representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `ReviewSubmissionItemResponse|error`

**Sample code:**

```ballerina
appstore:ReviewSubmissionItemCreateRequest payload = {data: {'type: "reviewSubmissionItems"}};
appstore:ReviewSubmissionItemResponse result = check client->createReviewSubmissionItem(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "reviewSubmissionItems",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/reviewSubmissionItems"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/reviewSubmissionItems"
  }
}
```

</div>
</details>

<details>
<summary>deleteReviewSubmissionItem</summary>

<div>

Deletes a specific review submission item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the review submission item to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteReviewSubmissionItem("123456");
```

</div>
</details>

<details>
<summary>updateReviewSubmissionItem</summary>

<div>

Updates the attributes of a specific review submission item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the review submission item to update |
| `payload` | <code>ReviewSubmissionItemUpdateRequest</code> | Yes | The review submission item representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `ReviewSubmissionItemResponse|error`

**Sample code:**

```ballerina
appstore:ReviewSubmissionItemUpdateRequest payload = {data: {id: "123456", 'type: "reviewSubmissionItems"}};
appstore:ReviewSubmissionItemResponse result = check client->updateReviewSubmissionItem("123456", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "reviewSubmissionItems",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/reviewSubmissionItems/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/reviewSubmissionItems/123456"
  }
}
```

</div>
</details>

#### Review Submissions

<details>
<summary>createReviewSubmission</summary>

<div>

Creates a new review submission.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ReviewSubmissionCreateRequest</code> | Yes | The review submission representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `ReviewSubmissionResponse|error`

**Sample code:**

```ballerina
appstore:ReviewSubmissionCreateRequest payload = {data: {'type: "reviewSubmissions"}};
appstore:ReviewSubmissionResponse result = check client->createReviewSubmission(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "reviewSubmissions",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/reviewSubmissions"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/reviewSubmissions"
  }
}
```

</div>
</details>

<details>
<summary>getItemsRelForReviewSubmission</summary>

<div>

Retrieves the related review submission items linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested review submission items linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetItemsRelForReviewSubmissionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `ReviewSubmissionItemsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:ReviewSubmissionItemsLinkagesResponse result = check client->getItemsRelForReviewSubmission("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "reviewSubmissionItems",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/reviewSubmissions/123456/relationships/items"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/reviewSubmissions/123456/relationships/items"
  }
}
```

</div>
</details>

<details>
<summary>getReviewSubmission</summary>

<div>

Retrieves the details of a specific review submission.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested review submission |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetReviewSubmissionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `ReviewSubmissionResponse|error`

**Sample code:**

```ballerina
appstore:ReviewSubmissionResponse result = check client->getReviewSubmission("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "reviewSubmissions",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/reviewSubmissions/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/reviewSubmissions/123456"
  }
}
```

</div>
</details>

<details>
<summary>listItemsForReviewSubmission</summary>

<div>

Retrieves a list of review submission items.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested review submission item |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListItemsForReviewSubmissionQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `ReviewSubmissionItemsResponse|error`

**Sample code:**

```ballerina
appstore:ReviewSubmissionItemsResponse result = check client->listItemsForReviewSubmission("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "reviewSubmissionItems",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/reviewSubmissions/123456/items"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/reviewSubmissions/123456/items"
  }
}
```

</div>
</details>

<details>
<summary>listReviewSubmissions</summary>

<div>

Retrieves a list of review submissions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListReviewSubmissionsQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `ReviewSubmissionsResponse|error`

**Sample code:**

```ballerina
appstore:ReviewSubmissionsResponse result = check client->listReviewSubmissions();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "reviewSubmissions",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/reviewSubmissions"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/reviewSubmissions"
  }
}
```

</div>
</details>

<details>
<summary>updateReviewSubmission</summary>

<div>

Updates the attributes of a specific review submission.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the review submission to update |
| `payload` | <code>ReviewSubmissionUpdateRequest</code> | Yes | The review submission representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `ReviewSubmissionResponse|error`

**Sample code:**

```ballerina
appstore:ReviewSubmissionUpdateRequest payload = {data: {id: "123456", 'type: "reviewSubmissions"}};
appstore:ReviewSubmissionResponse result = check client->updateReviewSubmission("123456", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "reviewSubmissions",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/reviewSubmissions/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/reviewSubmissions/123456"
  }
}
```

</div>
</details>

#### Routing App Coverages

<details>
<summary>createRoutingAppCoverage</summary>

<div>

Creates a new routing app coverage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>RoutingAppCoverageCreateRequest</code> | Yes | The routing app coverage representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `RoutingAppCoverageResponse|error`

**Sample code:**

```ballerina
appstore:RoutingAppCoverageCreateRequest payload = {data: {attributes: {fileName: "fileName", fileSize: 0}, 'type: "routingAppCoverages"}};
appstore:RoutingAppCoverageResponse result = check client->createRoutingAppCoverage(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "routingAppCoverages",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/routingAppCoverages"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/routingAppCoverages"
  }
}
```

</div>
</details>

<details>
<summary>deleteRoutingAppCoverage</summary>

<div>

Deletes a specific routing app coverage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the routing app coverage to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteRoutingAppCoverage("123456");
```

</div>
</details>

<details>
<summary>getRoutingAppCoverage</summary>

<div>

Retrieves the details of a specific routing app coverage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested routing app coverage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetRoutingAppCoverageQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `RoutingAppCoverageResponse|error`

**Sample code:**

```ballerina
appstore:RoutingAppCoverageResponse result = check client->getRoutingAppCoverage("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "routingAppCoverages",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/routingAppCoverages/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/routingAppCoverages/123456"
  }
}
```

</div>
</details>

<details>
<summary>updateRoutingAppCoverage</summary>

<div>

Updates the attributes of a specific routing app coverage.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the routing app coverage to update |
| `payload` | <code>RoutingAppCoverageUpdateRequest</code> | Yes | The routing app coverage representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `RoutingAppCoverageResponse|error`

**Sample code:**

```ballerina
appstore:RoutingAppCoverageUpdateRequest payload = {data: {id: "123456", 'type: "routingAppCoverages"}};
appstore:RoutingAppCoverageResponse result = check client->updateRoutingAppCoverage("123456", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "routingAppCoverages",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/routingAppCoverages/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/routingAppCoverages/123456"
  }
}
```

</div>
</details>

#### Sales Reports

<details>
<summary>listSalesReports</summary>

<div>

Retrieves the related http.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListSalesReportsQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
appstore:http:Response result = check client->listSalesReports();
```

</div>
</details>

#### Sandbox Testers

<details>
<summary>listSandboxTestersV2</summary>

<div>

Retrieves a list of sandbox testers v2.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListSandboxTestersV2Queries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `SandboxTestersV2Response|error`

**Sample code:**

```ballerina
appstore:SandboxTestersV2Response result = check client->listSandboxTestersV2();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "sandboxTesters",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v2/sandboxTesters"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v2/sandboxTesters"
  }
}
```

</div>
</details>

<details>
<summary>updateSandboxTesterV2</summary>

<div>

Updates the attributes of a specific sandbox tester v2.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the sandbox tester v2 to update |
| `payload` | <code>SandboxTesterV2UpdateRequest</code> | Yes | The sandbox tester v2 representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `SandboxTesterV2Response|error`

**Sample code:**

```ballerina
appstore:SandboxTesterV2UpdateRequest payload = {data: {id: "123456", 'type: "sandboxTesters"}};
appstore:SandboxTesterV2Response result = check client->updateSandboxTesterV2("123456", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "sandboxTesters",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v2/sandboxTesters/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v2/sandboxTesters/123456"
  }
}
```

</div>
</details>

#### Sandbox Testers Clear Purchase History Request

<details>
<summary>clearSandboxPurchaseHistoryV2</summary>

<div>

Performs the clearSandboxPurchaseHistoryV2 operation on sandbox testers clear purchase history request v2.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SandboxTestersClearPurchaseHistoryRequestV2CreateRequest</code> | Yes | The sandbox testers clear purchase history request v2 representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `SandboxTestersClearPurchaseHistoryRequestV2Response|error`

**Sample code:**

```ballerina
appstore:SandboxTestersClearPurchaseHistoryRequestV2CreateRequest payload = {data: {'type: "sandboxTestersClearPurchaseHistoryRequest"}};
appstore:SandboxTestersClearPurchaseHistoryRequestV2Response result = check client->clearSandboxPurchaseHistoryV2(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "sandboxTestersClearPurchaseHistoryRequest",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v2/sandboxTestersClearPurchaseHistoryRequest"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v2/sandboxTestersClearPurchaseHistoryRequest"
  }
}
```

</div>
</details>

#### SCM Git References

<details>
<summary>getScmGitReference</summary>

<div>

Retrieves the details of a specific SCM git reference.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested SCM git reference |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetScmGitReferenceQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `ScmGitReferenceResponse|error`

**Sample code:**

```ballerina
appstore:ScmGitReferenceResponse result = check client->getScmGitReference("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "scmGitReferences",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/scmGitReferences/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/scmGitReferences/123456"
  }
}
```

</div>
</details>

#### SCM Providers

<details>
<summary>getRepositoriesRelForScmProvider</summary>

<div>

Retrieves the related SCM provider repositories linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested SCM provider repositories linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetRepositoriesRelForScmProviderQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `ScmProviderRepositoriesLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:ScmProviderRepositoriesLinkagesResponse result = check client->getRepositoriesRelForScmProvider("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "scmRepositories",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/scmProviders/123456/relationships/repositories"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/scmProviders/123456/relationships/repositories"
  }
}
```

</div>
</details>

<details>
<summary>getScmProvider</summary>

<div>

Retrieves the details of a specific SCM provider.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested SCM provider |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetScmProviderQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `ScmProviderResponse|error`

**Sample code:**

```ballerina
appstore:ScmProviderResponse result = check client->getScmProvider("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "scmProviders",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/scmProviders/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/scmProviders/123456"
  }
}
```

</div>
</details>

<details>
<summary>listRepositoriesForScmProvider</summary>

<div>

Retrieves a list of SCM repositories.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested SCM repository |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListRepositoriesForScmProviderQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `ScmRepositoriesResponse|error`

**Sample code:**

```ballerina
appstore:ScmRepositoriesResponse result = check client->listRepositoriesForScmProvider("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "scmRepositories",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/scmProviders/123456/repositories"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/scmProviders/123456/repositories"
  }
}
```

</div>
</details>

<details>
<summary>listScmProviders</summary>

<div>

Retrieves a list of SCM providers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListScmProvidersQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `ScmProvidersResponse|error`

**Sample code:**

```ballerina
appstore:ScmProvidersResponse result = check client->listScmProviders();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "scmProviders",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/scmProviders"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/scmProviders"
  }
}
```

</div>
</details>

#### SCM Pull Requests

<details>
<summary>getScmPullRequest</summary>

<div>

Retrieves the details of a specific SCM pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested SCM pull request |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetScmPullRequestQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `ScmPullRequestResponse|error`

**Sample code:**

```ballerina
appstore:ScmPullRequestResponse result = check client->getScmPullRequest("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "scmPullRequests",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/scmPullRequests/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/scmPullRequests/123456"
  }
}
```

</div>
</details>

#### SCM Repositories

<details>
<summary>getGitReferencesRelForScmRepository</summary>

<div>

Retrieves the related SCM repository git references linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested SCM repository git references linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetGitReferencesRelForScmRepositoryQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `ScmRepositoryGitReferencesLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:ScmRepositoryGitReferencesLinkagesResponse result = check client->getGitReferencesRelForScmRepository("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "scmGitReferences",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/scmRepositories/123456/relationships/gitReferences"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/scmRepositories/123456/relationships/gitReferences"
  }
}
```

</div>
</details>

<details>
<summary>getPullRequestsRelForScmRepository</summary>

<div>

Retrieves the related SCM repository pull requests linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested SCM repository pull requests linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetPullRequestsRelForScmRepositoryQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `ScmRepositoryPullRequestsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:ScmRepositoryPullRequestsLinkagesResponse result = check client->getPullRequestsRelForScmRepository("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "scmPullRequests",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/scmRepositories/123456/relationships/pullRequests"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/scmRepositories/123456/relationships/pullRequests"
  }
}
```

</div>
</details>

<details>
<summary>getScmRepository</summary>

<div>

Retrieves the details of a specific SCM repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested SCM repository |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetScmRepositoryQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `ScmRepositoryResponse|error`

**Sample code:**

```ballerina
appstore:ScmRepositoryResponse result = check client->getScmRepository("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "scmRepositories",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/scmRepositories/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/scmRepositories/123456"
  }
}
```

</div>
</details>

<details>
<summary>listGitReferencesForScmRepository</summary>

<div>

Retrieves a list of SCM git references.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested SCM git reference |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListGitReferencesForScmRepositoryQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `ScmGitReferencesResponse|error`

**Sample code:**

```ballerina
appstore:ScmGitReferencesResponse result = check client->listGitReferencesForScmRepository("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "scmGitReferences",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/scmRepositories/123456/gitReferences"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/scmRepositories/123456/gitReferences"
  }
}
```

</div>
</details>

<details>
<summary>listPullRequestsForScmRepository</summary>

<div>

Retrieves a list of SCM pull requests.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested SCM pull request |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListPullRequestsForScmRepositoryQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `ScmPullRequestsResponse|error`

**Sample code:**

```ballerina
appstore:ScmPullRequestsResponse result = check client->listPullRequestsForScmRepository("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "scmPullRequests",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/scmRepositories/123456/pullRequests"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/scmRepositories/123456/pullRequests"
  }
}
```

</div>
</details>

<details>
<summary>listScmRepositories</summary>

<div>

Retrieves a list of SCM repositories.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListScmRepositoriesQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `ScmRepositoriesResponse|error`

**Sample code:**

```ballerina
appstore:ScmRepositoriesResponse result = check client->listScmRepositories();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "scmRepositories",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/scmRepositories"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/scmRepositories"
  }
}
```

</div>
</details>

#### Territories

<details>
<summary>listTerritories</summary>

<div>

Retrieves a list of territories.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListTerritoriesQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `TerritoriesResponse|error`

**Sample code:**

```ballerina
appstore:TerritoriesResponse result = check client->listTerritories();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "territories",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/territories"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/territories"
  }
}
```

</div>
</details>

#### Territory Availabilities

<details>
<summary>updateTerritoryAvailability</summary>

<div>

Updates the attributes of a specific territory availability.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the territory availability to update |
| `payload` | <code>TerritoryAvailabilityUpdateRequest</code> | Yes | The territory availability representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `TerritoryAvailabilityResponse|error`

**Sample code:**

```ballerina
appstore:TerritoryAvailabilityUpdateRequest payload = {data: {id: "123456", 'type: "territoryAvailabilities"}};
appstore:TerritoryAvailabilityResponse result = check client->updateTerritoryAvailability("123456", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "territoryAvailabilities",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/territoryAvailabilities/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/territoryAvailabilities/123456"
  }
}
```

</div>
</details>

#### User Invitations

<details>
<summary>createUserInvitation</summary>

<div>

Creates a new user invitation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UserInvitationCreateRequest</code> | Yes | The user invitation representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `UserInvitationResponse|error`

**Sample code:**

```ballerina
appstore:UserInvitationCreateRequest payload = {data: {attributes: {firstName: "firstName", lastName: "lastName", roles: ["ADMIN"], email: "email"}, 'type: "userInvitations"}};
appstore:UserInvitationResponse result = check client->createUserInvitation(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "userInvitations",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/userInvitations"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/userInvitations"
  }
}
```

</div>
</details>

<details>
<summary>deleteUserInvitation</summary>

<div>

Deletes a specific user invitation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the user invitation to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteUserInvitation("123456");
```

</div>
</details>

<details>
<summary>getUserInvitation</summary>

<div>

Retrieves the details of a specific user invitation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested user invitation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetUserInvitationQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `UserInvitationResponse|error`

**Sample code:**

```ballerina
appstore:UserInvitationResponse result = check client->getUserInvitation("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "userInvitations",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/userInvitations/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/userInvitations/123456"
  }
}
```

</div>
</details>

<details>
<summary>getVisibleAppsRelForUserInvitation</summary>

<div>

Retrieves the related user invitation visible apps linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested user invitation visible apps linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetVisibleAppsRelForUserInvitationQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `UserInvitationVisibleAppsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:UserInvitationVisibleAppsLinkagesResponse result = check client->getVisibleAppsRelForUserInvitation("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "apps",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/userInvitations/123456/relationships/visibleApps"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/userInvitations/123456/relationships/visibleApps"
  }
}
```

</div>
</details>

<details>
<summary>listUserInvitations</summary>

<div>

Retrieves a list of user invitations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListUserInvitationsQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `UserInvitationsResponse|error`

**Sample code:**

```ballerina
appstore:UserInvitationsResponse result = check client->listUserInvitations();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "userInvitations",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/userInvitations"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/userInvitations"
  }
}
```

</div>
</details>

<details>
<summary>listVisibleAppsForUserInvitation</summary>

<div>

Retrieves a list of apps.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListVisibleAppsForUserInvitationQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppsWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:AppsWithoutIncludesResponse result = check client->listVisibleAppsForUserInvitation("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "apps",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/userInvitations/123456/visibleApps"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/userInvitations/123456/visibleApps"
  }
}
```

</div>
</details>

#### Users

<details>
<summary>addVisibleAppsRelationshipForUser</summary>

<div>

Adds one or more related resources to a user relationship.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested user |
| `payload` | <code>UserVisibleAppsLinkagesRequest</code> | Yes | The user representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
appstore:UserVisibleAppsLinkagesRequest payload = {data: [{id: "123456", 'type: "apps"}]};
check client->addVisibleAppsRelationshipForUser("123456", payload);
```

</div>
</details>

<details>
<summary>deleteUser</summary>

<div>

Deletes a specific user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the user to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteUser("123456");
```

</div>
</details>

<details>
<summary>getUser</summary>

<div>

Retrieves the details of a specific user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested user |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetUserQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `UserResponse|error`

**Sample code:**

```ballerina
appstore:UserResponse result = check client->getUser("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "users",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/users/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/users/123456"
  }
}
```

</div>
</details>

<details>
<summary>getVisibleAppsRelationshipForUser</summary>

<div>

Retrieves the related user visible apps linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested user visible apps linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetVisibleAppsRelationshipForUserQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `UserVisibleAppsLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:UserVisibleAppsLinkagesResponse result = check client->getVisibleAppsRelationshipForUser("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "apps",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/users/123456/relationships/visibleApps"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/users/123456/relationships/visibleApps"
  }
}
```

</div>
</details>

<details>
<summary>listUsers</summary>

<div>

Retrieves a list of users.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListUsersQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `UsersResponse|error`

**Sample code:**

```ballerina
appstore:UsersResponse result = check client->listUsers();
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "users",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/users"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/users"
  }
}
```

</div>
</details>

<details>
<summary>listVisibleAppsForUser</summary>

<div>

Retrieves a list of apps.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested app |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListVisibleAppsForUserQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `AppsWithoutIncludesResponse|error`

**Sample code:**

```ballerina
appstore:AppsWithoutIncludesResponse result = check client->listVisibleAppsForUser("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "apps",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/users/123456/visibleApps"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/users/123456/visibleApps"
  }
}
```

</div>
</details>

<details>
<summary>removeVisibleAppsRelationshipForUser</summary>

<div>

Removes one or more related resources from a user relationship.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested user |
| `payload` | <code>UserVisibleAppsLinkagesRequest</code> | Yes | The user representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
appstore:UserVisibleAppsLinkagesRequest payload = {data: [{id: "123456", 'type: "apps"}]};
check client->removeVisibleAppsRelationshipForUser("123456", payload);
```

</div>
</details>

<details>
<summary>replaceVisibleAppsRelationshipForUser</summary>

<div>

Retrieves relationship information for a user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested user |
| `payload` | <code>UserVisibleAppsLinkagesRequest</code> | Yes | The user representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
appstore:UserVisibleAppsLinkagesRequest payload = {data: [{id: "123456", 'type: "apps"}]};
check client->replaceVisibleAppsRelationshipForUser("123456", payload);
```

</div>
</details>

<details>
<summary>updateUser</summary>

<div>

Updates the attributes of a specific user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the user to update |
| `payload` | <code>UserUpdateRequest</code> | Yes | The user representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `UserResponse|error`

**Sample code:**

```ballerina
appstore:UserUpdateRequest payload = {data: {id: "123456", 'type: "users"}};
appstore:UserResponse result = check client->updateUser("123456", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "users",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/users/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/users/123456"
  }
}
```

</div>
</details>

#### Webhook Deliveries

<details>
<summary>createWebhookDelivery</summary>

<div>

Creates a new webhook delivery.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>WebhookDeliveryCreateRequest</code> | Yes | The webhook delivery representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `WebhookDeliveryResponse|error`

**Sample code:**

```ballerina
appstore:WebhookDeliveryCreateRequest payload = {data: {'type: "webhookDeliveries"}};
appstore:WebhookDeliveryResponse result = check client->createWebhookDelivery(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "webhookDeliveries",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/webhookDeliveries"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/webhookDeliveries"
  }
}
```

</div>
</details>

#### Webhook Pings

<details>
<summary>createWebhookPing</summary>

<div>

Creates a new webhook ping.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>WebhookPingCreateRequest</code> | Yes | The webhook ping representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `WebhookPingResponse|error`

**Sample code:**

```ballerina
appstore:WebhookPingCreateRequest payload = {data: {'type: "webhookPings"}};
appstore:WebhookPingResponse result = check client->createWebhookPing(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "webhookPings",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/webhookPings"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/webhookPings"
  }
}
```

</div>
</details>

#### Webhooks

<details>
<summary>createWebhook</summary>

<div>

Creates a new webhook.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>WebhookCreateRequest</code> | Yes | The webhook representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `WebhookResponse|error`

**Sample code:**

```ballerina
appstore:WebhookCreateRequest payload = {data: {attributes: {name: "name", secret: "secret", eventTypes: ["ALTERNATIVE_DISTRIBUTION_PACKAGE_AVAILABLE_UPDATED"], enabled: false, url: "url"}, 'type: "webhooks"}};
appstore:WebhookResponse result = check client->createWebhook(payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "webhooks",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/webhooks"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/webhooks"
  }
}
```

</div>
</details>

<details>
<summary>deleteWebhook</summary>

<div>

Deletes a specific webhook.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the webhook to delete |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteWebhook("123456");
```

</div>
</details>

<details>
<summary>getDeliveriesRelationshipForWebhook</summary>

<div>

Retrieves the related webhook deliveries linkages.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested webhook deliveries linkage |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetDeliveriesRelationshipForWebhookQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `WebhookDeliveriesLinkagesResponse|error`

**Sample code:**

```ballerina
appstore:WebhookDeliveriesLinkagesResponse result = check client->getDeliveriesRelationshipForWebhook("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "webhookDeliveries",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/webhooks/123456/relationships/deliveries"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/webhooks/123456/relationships/deliveries"
  }
}
```

</div>
</details>

<details>
<summary>getWebhook</summary>

<div>

Retrieves the details of a specific webhook.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested webhook |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>GetWebhookQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `WebhookResponse|error`

**Sample code:**

```ballerina
appstore:WebhookResponse result = check client->getWebhook("123456");
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "webhooks",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/webhooks/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/webhooks/123456"
  }
}
```

</div>
</details>

<details>
<summary>listDeliveriesForWebhook</summary>

<div>

Retrieves a list of webhook deliveries.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the requested webhook delivery |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |
| `queries` | <code>ListDeliveriesForWebhookQueries</code> | No | Query parameters for filtering, sorting, field selection, and relationship includes |

**Returns:** `WebhookDeliveriesResponse|error`

**Sample code:**

```ballerina
appstore:WebhookDeliveriesResponse result = check client->listDeliveriesForWebhook("123456");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "123456",
      "type": "webhookDeliveries",
      "links": {
        "self": "https://api.appstoreconnect.apple.com/v1/webhooks/123456/deliveries"
      }
    }
  ],
  "meta": {
    "paging": {
      "total": 1,
      "limit": 20
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/webhooks/123456/deliveries"
  }
}
```

</div>
</details>

<details>
<summary>updateWebhook</summary>

<div>

Updates the attributes of a specific webhook.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The ID of the webhook to update |
| `payload` | <code>WebhookUpdateRequest</code> | Yes | The webhook representation |
| `headers` | <code>map&lt;string&#124;string[]&gt;</code> | No | Headers to be sent with the request |

**Returns:** `WebhookResponse|error`

**Sample code:**

```ballerina
appstore:WebhookUpdateRequest payload = {data: {id: "123456", 'type: "webhooks"}};
appstore:WebhookResponse result = check client->updateWebhook("123456", payload);
```

**Sample response:**

```json
{
  "data": {
    "id": "123456",
    "type": "webhooks",
    "links": {
      "self": "https://api.appstoreconnect.apple.com/v1/webhooks/123456"
    }
  },
  "links": {
    "self": "https://api.appstoreconnect.apple.com/v1/webhooks/123456"
  }
}
```

</div>
</details>