---
connector: true
connector_name: "runzero"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Runzero connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Manage runZero network asset discovery and inventory, including organizations, sites, assets, scans, tasks, users, and integrations through the runZero REST API. |

---

## Client

The `Client` provides access to the complete runZero REST API for managing network asset discovery, inventory, sites, tasks, explorers, and account administration.

### Configuration

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>OAuth2ClientCredentialsGrantConfig&#124;http:BearerTokenConfig</code> | Required | Authentication (OAuth2 client credentials or a bearer API token) |
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP_2_0</code> | HTTP version used by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>{}</code> | HTTP/1.x protocol settings |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>{}</code> | HTTP/2 protocol settings |
| `timeout` | <code>decimal</code> | <code>30</code> | Maximum wait time in seconds for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | Handling of the `forwarded`/`x-forwarded` header |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Redirect-following configuration |
| `poolConfig` | <code>http:PoolConfiguration</code> | Optional | Connection pool configuration |
| `cache` | <code>http:CacheConfig</code> | <code>{}</code> | HTTP caching configuration |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION_AUTO</code> | Accept-encoding compression behaviour |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | Optional | Circuit breaker configuration |
| `retryConfig` | <code>http:RetryConfig</code> | Optional | Retry configuration |
| `cookieConfig` | <code>http:CookieConfig</code> | Optional | Cookie handling configuration |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | <code>{}</code> | Inbound response size limits |
| `secureSocket` | <code>http:ClientSecureSocket</code> | Optional | SSL/TLS options |
| `proxy` | <code>http:ProxyConfig</code> | Optional | Proxy server configuration |
| `socketConfig` | <code>http:ClientSocketConfig</code> | <code>{}</code> | Client socket configuration |
| `validation` | <code>boolean</code> | <code>true</code> | Enables inbound payload validation using the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Treats nil values as optional and absent fields as nilable during data binding |

### Initializing the client

```ballerina
import ballerinax/runzero;

// Using a bearer token (API key)
runzero:ConnectionConfig config = {
    auth: {token: "<API_TOKEN>"}
};
runzero:Client runzeroClient = check new (config);

// Using OAuth2 client credentials
runzero:ConnectionConfig oauthConfig = {
    auth: {
        clientId: "<CLIENT_ID>",
        clientSecret: "<CLIENT_SECRET>"
    }
};
runzero:Client oauthClient = check new (oauthConfig);
```

### Operations

#### Platform Health & Versions

<details>
<summary>getLatestAgentVersion</summary>

<div>

Returns the latest available agent (explorer) version.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `ComponentVersion|error`

**Sample code:**

```ballerina
runzero:ComponentVersion version = check runzeroClient->getLatestAgentVersion();
```

**Sample response:**

```json
{
  "id": "agent",
  "version": "5.0.0"
}
```

</div>
</details>

<details>
<summary>getLatestScannerVersion</summary>

<div>

Returns the latest available scanner version.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `ComponentVersion|error`

**Sample code:**

```ballerina
runzero:ComponentVersion version = check runzeroClient->getLatestScannerVersion();
```

**Sample response:**

```json
{
  "id": "scanner",
  "version": "5.0.0"
}
```

</div>
</details>

<details>
<summary>getLatestPlatformVersion</summary>

<div>

Returns the latest available platform version.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `ComponentVersion|error`

**Sample code:**

```ballerina
runzero:ComponentVersion version = check runzeroClient->getLatestPlatformVersion();
```

**Sample response:**

```json
{
  "id": "platform",
  "version": "5.0.0"
}
```

</div>
</details>

<details>
<summary>getHealthCheck</summary>

<div>

Returns the health check status and current version of the runZero platform (cloud and self-hosted).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `HealthCheckResponse|error`

**Sample code:**

```ballerina
runzero:HealthCheckResponse health = check runzeroClient->getHealthCheck();
```

**Sample response:**

```json
{
  "status": "ok",
  "version": "5.0.0"
}
```

</div>
</details>

#### Organization Management

<details>
<summary>getOrganization</summary>

<div>

Returns details of the current organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Organization|error`

**Sample code:**

```ballerina
runzero:Organization org = check runzeroClient->getOrganization();
```

**Sample response:**

```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "name": "Acme Corp",
  "description": "Primary organization",
  "asset_count": 1250,
  "service_count": 4800,
  "created_at": 1700000000,
  "updated_at": 1700500000
}
```

</div>
</details>

<details>
<summary>updateOrganization</summary>

<div>

Updates details of the current organization such as name, description, or asset expiration settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>OrgOptions</code> | Yes | Organization options to update |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Organization|error`

**Sample code:**

```ballerina
runzero:OrgOptions opts = {name: "Acme Corp Updated", description: "Updated description"};
runzero:Organization org = check runzeroClient->updateOrganization(opts);
```

**Sample response:**

```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "name": "Acme Corp Updated",
  "description": "Updated description",
  "asset_count": 1250,
  "updated_at": 1700600000
}
```

</div>
</details>

<details>
<summary>getKey</summary>

<div>

Returns details of the current organization's API key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `APIKey|error`

**Sample code:**

```ballerina
runzero:APIKey key = check runzeroClient->getKey();
```

**Sample response:**

```json
{
  "id": "b2c3d4e5-f6a7-8901-bcde-f12345678901",
  "comment": "org default key",
  "type": "org",
  "created_at": 1700000000,
  "last_used_at": 1700500000
}
```

</div>
</details>

<details>
<summary>removeKey</summary>

<div>

Removes the current organization's API key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `error?`

**Sample code:**

```ballerina
check runzeroClient->removeKey();
```

</div>
</details>

<details>
<summary>rotateKey</summary>

<div>

Rotates the current organization's API key secret and returns the updated key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `APIKey|error`

**Sample code:**

```ballerina
runzero:APIKey key = check runzeroClient->rotateKey();
```

**Sample response:**

```json
{
  "id": "b2c3d4e5-f6a7-8901-bcde-f12345678901",
  "token": "rzk_new_secret_token_value",
  "comment": "org default key",
  "created_at": 1700000000,
  "updated_at": 1700600000
}
```

</div>
</details>

#### Explorers

<details>
<summary>getExplorers</summary>

<div>

Returns all explorers (network scanners) in the current organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Explorer[]|error`

**Sample code:**

```ballerina
runzero:Explorer[] explorers = check runzeroClient->getExplorers();
```

**Sample response:**

```json
[
  {
    "id": "c3d4e5f6-a7b8-9012-cdef-123456789012",
    "name": "explorer-prod-01",
    "version": "5.0.0",
    "connected": true,
    "os": "linux",
    "arch": "amd64",
    "site_id": "d4e5f6a7-b8c9-0123-def0-234567890123",
    "organization_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "last_checkin": 1700500000
  }
]
```

</div>
</details>

<details>
<summary>getExplorer</summary>

<div>

Returns details of a single explorer by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `explorerId` | <code>string</code> | Yes | UUID of the explorer |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Explorer|error`

**Sample code:**

```ballerina
runzero:Explorer explorer = check runzeroClient->getExplorer("c3d4e5f6-a7b8-9012-cdef-123456789012");
```

**Sample response:**

```json
{
  "id": "c3d4e5f6-a7b8-9012-cdef-123456789012",
  "name": "explorer-prod-01",
  "version": "5.0.0",
  "connected": true,
  "os": "linux",
  "arch": "amd64",
  "internal_ip": "10.0.0.5",
  "external_ip": "203.0.113.1",
  "site_id": "d4e5f6a7-b8c9-0123-def0-234567890123",
  "organization_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "last_checkin": 1700500000,
  "created_at": 1699000000
}
```

</div>
</details>

<details>
<summary>removeExplorer</summary>

<div>

Removes and uninstalls an explorer by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `explorerId` | <code>string</code> | Yes | UUID of the explorer to remove |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `error?`

**Sample code:**

```ballerina
check runzeroClient->removeExplorer("c3d4e5f6-a7b8-9012-cdef-123456789012");
```

</div>
</details>

<details>
<summary>updateExplorerSettings</summary>

<div>

Updates the settings associated with an explorer, such as site assignment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `explorerId` | <code>string</code> | Yes | UUID of the explorer to update |
| `payload` | <code>ExplorerPatchedSettings</code> | Yes | The updated settings to apply to the explorer |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Explorer|error`

**Sample code:**

```ballerina
runzero:ExplorerPatchedSettings settings = {siteId: "d4e5f6a7-b8c9-0123-def0-234567890123"};
runzero:Explorer explorer = check runzeroClient->updateExplorerSettings("c3d4e5f6-a7b8-9012-cdef-123456789012", settings);
```

**Sample response:**

```json
{
  "id": "c3d4e5f6-a7b8-9012-cdef-123456789012",
  "name": "explorer-prod-01",
  "site_id": "d4e5f6a7-b8c9-0123-def0-234567890123",
  "connected": true,
  "updated_at": 1700600000
}
```

</div>
</details>

<details>
<summary>upgradeExplorer</summary>

<div>

Forces an explorer to update its software and restart.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `explorerId` | <code>string</code> | Yes | UUID of the explorer to upgrade |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `error?`

**Sample code:**

```ballerina
check runzeroClient->upgradeExplorer("c3d4e5f6-a7b8-9012-cdef-123456789012");
```

</div>
</details>

#### Agents (Legacy)

<details>
<summary>getAgents</summary>

<div>

Returns all agents in the current organization. This is the legacy path for `/org/explorers`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Agent[]|error`

**Sample code:**

```ballerina
runzero:Agent[] agents = check runzeroClient->getAgents();
```

**Sample response:**

```json
[
  {
    "id": "c3d4e5f6-a7b8-9012-cdef-123456789012",
    "name": "explorer-prod-01",
    "version": "5.0.0",
    "connected": true,
    "os": "linux",
    "site_id": "d4e5f6a7-b8c9-0123-def0-234567890123"
  }
]
```

</div>
</details>

<details>
<summary>getAgent</summary>

<div>

Returns details of a single agent by ID. This is the legacy path for `/org/explorers/{explorer_id}`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `agentId` | <code>string</code> | Yes | UUID of the agent |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Agent|error`

**Sample code:**

```ballerina
runzero:Agent agent = check runzeroClient->getAgent("c3d4e5f6-a7b8-9012-cdef-123456789012");
```

**Sample response:**

```json
{
  "id": "c3d4e5f6-a7b8-9012-cdef-123456789012",
  "name": "explorer-prod-01",
  "version": "5.0.0",
  "connected": true,
  "os": "linux",
  "arch": "amd64",
  "site_id": "d4e5f6a7-b8c9-0123-def0-234567890123",
  "last_checkin": 1700500000
}
```

</div>
</details>

<details>
<summary>removeAgent</summary>

<div>

Removes and uninstalls an agent. This is the legacy path for `/org/explorers/{explorer_id}`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `agentId` | <code>string</code> | Yes | UUID of the agent to remove |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `error?`

**Sample code:**

```ballerina
check runzeroClient->removeAgent("c3d4e5f6-a7b8-9012-cdef-123456789012");
```

</div>
</details>

<details>
<summary>updateAgentSettings</summary>

<div>

Updates the settings associated with an agent. This is the legacy path for `/org/explorers/{explorer_id}`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `agentId` | <code>string</code> | Yes | UUID of the agent to update |
| `payload` | <code>AgentPatchedSettings</code> | Yes | The updated settings to apply to the agent |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Agent|error`

**Sample code:**

```ballerina
runzero:AgentPatchedSettings settings = {siteId: "d4e5f6a7-b8c9-0123-def0-234567890123"};
runzero:Agent agent = check runzeroClient->updateAgentSettings("c3d4e5f6-a7b8-9012-cdef-123456789012", settings);
```

**Sample response:**

```json
{
  "id": "c3d4e5f6-a7b8-9012-cdef-123456789012",
  "name": "explorer-prod-01",
  "site_id": "d4e5f6a7-b8c9-0123-def0-234567890123",
  "connected": true,
  "updated_at": 1700600000
}
```

</div>
</details>

<details>
<summary>upgradeAgent</summary>

<div>

Forces an agent to update its software and restart. This is the legacy path for `/org/explorers/{explorer_id}/update`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `agentId` | <code>string</code> | Yes | UUID of the agent to upgrade |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `error?`

**Sample code:**

```ballerina
check runzeroClient->upgradeAgent("c3d4e5f6-a7b8-9012-cdef-123456789012");
```

</div>
</details>

#### Hosted Zones

<details>
<summary>getHostedZones</summary>

<div>

Returns all hosted zones (cloud-managed scan execution environments, available to Enterprise customers) in the current organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `HostedZone[]|error`

**Sample code:**

```ballerina
runzero:HostedZone[] zones = check runzeroClient->getHostedZones();
```

**Sample response:**

```json
[
  {
    "id": "e5f6a7b8-c9d0-1234-ef01-345678901234",
    "name": "us-east-1",
    "enabled": true,
    "explorers_total": 3,
    "explorers_concurrency": 2,
    "tasks_active": 1,
    "tasks_waiting": 0,
    "organization_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
  }
]
```

</div>
</details>

<details>
<summary>getHostedZone</summary>

<div>

Returns details of a single hosted zone by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `hostedZoneId` | <code>string</code> | Yes | UUID of the hosted zone |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `HostedZone|error`

**Sample code:**

```ballerina
runzero:HostedZone zone = check runzeroClient->getHostedZone("e5f6a7b8-c9d0-1234-ef01-345678901234");
```

**Sample response:**

```json
{
  "id": "e5f6a7b8-c9d0-1234-ef01-345678901234",
  "name": "us-east-1",
  "enabled": true,
  "explorers_total": 3,
  "explorers_concurrency": 2,
  "tasks_active": 1,
  "tasks_waiting": 0,
  "organization_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "updated_at": "2024-11-15T10:00:00Z"
}
```

</div>
</details>

#### Sites

<details>
<summary>getSites</summary>

<div>

Returns all sites in the current organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Site[]|error`

**Sample code:**

```ballerina
runzero:Site[] sites = check runzeroClient->getSites();
```

**Sample response:**

```json
[
  {
    "id": "d4e5f6a7-b8c9-0123-def0-234567890123",
    "name": "HQ Network",
    "description": "Headquarters site",
    "scope": "10.0.0.0/8",
    "created_at": 1699000000,
    "updated_at": 1700000000
  }
]
```

</div>
</details>

<details>
<summary>createSite</summary>

<div>

Creates a new site in the current organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SiteOptions</code> | Yes | Site definition |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Site|error`

**Sample code:**

```ballerina
runzero:SiteOptions siteOpts = {name: "Branch Office", description: "Branch office network", scope: "192.168.1.0/24"};
runzero:Site site = check runzeroClient->createSite(siteOpts);
```

**Sample response:**

```json
{
  "id": "f6a7b8c9-d0e1-2345-f012-456789012345",
  "name": "Branch Office",
  "description": "Branch office network",
  "scope": "192.168.1.0/24",
  "created_at": 1700600000,
  "updated_at": 1700600000
}
```

</div>
</details>

<details>
<summary>getSite</summary>

<div>

Returns details of a single site by UUID or name.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | UUID or name of the site |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Site|error`

**Sample code:**

```ballerina
runzero:Site site = check runzeroClient->getSite("d4e5f6a7-b8c9-0123-def0-234567890123");
```

**Sample response:**

```json
{
  "id": "d4e5f6a7-b8c9-0123-def0-234567890123",
  "name": "HQ Network",
  "description": "Headquarters site",
  "scope": "10.0.0.0/8",
  "excludes": "10.0.100.0/24",
  "created_at": 1699000000,
  "updated_at": 1700000000
}
```

</div>
</details>

<details>
<summary>removeSite</summary>

<div>

Removes a site and all its associated assets.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | UUID or name of the site to remove |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `error?`

**Sample code:**

```ballerina
check runzeroClient->removeSite("d4e5f6a7-b8c9-0123-def0-234567890123");
```

</div>
</details>

<details>
<summary>updateSite</summary>

<div>

Updates a site's definition such as name, scope, or exclusion ranges.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | UUID or name of the site to update |
| `payload` | <code>SiteOptions</code> | Yes | Site object with updated values |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Site|error`

**Sample code:**

```ballerina
runzero:SiteOptions siteOpts = {name: "HQ Network Updated", scope: "10.0.0.0/8", excludes: "10.0.100.0/24"};
runzero:Site site = check runzeroClient->updateSite("d4e5f6a7-b8c9-0123-def0-234567890123", siteOpts);
```

**Sample response:**

```json
{
  "id": "d4e5f6a7-b8c9-0123-def0-234567890123",
  "name": "HQ Network Updated",
  "scope": "10.0.0.0/8",
  "excludes": "10.0.100.0/24",
  "updated_at": 1700700000
}
```

</div>
</details>

<details>
<summary>importScanData</summary>

<div>

Imports a runZero scan data file into a site, triggering asset creation or merge.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | UUID or name of the site to import scan data into |
| `payload` | <code>byte[]</code> | Yes | Scan data file contents |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Task|error`

**Sample code:**

```ballerina
byte[] scanData = check io:fileReadBytes("/path/to/scan.runzero");
runzero:Task task = check runzeroClient->importScanData("d4e5f6a7-b8c9-0123-def0-234567890123", scanData);
```

**Sample response:**

```json
{
  "id": "a7b8c9d0-e1f2-3456-0123-567890123456",
  "name": "import-scan",
  "type": "import",
  "status": "queued",
  "site_id": "d4e5f6a7-b8c9-0123-def0-234567890123",
  "created_at": 1700600000
}
```

</div>
</details>

<details>
<summary>importNessusScanData</summary>

<div>

Imports a Nessus scan data file into a site for asset enrichment with vulnerability data.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | UUID or name of the site to import Nessus scan data into |
| `payload` | <code>byte[]</code> | Yes | Nessus scan data file contents |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Task|error`

**Sample code:**

```ballerina
byte[] nessusData = check io:fileReadBytes("/path/to/scan.nessus");
runzero:Task task = check runzeroClient->importNessusScanData("d4e5f6a7-b8c9-0123-def0-234567890123", nessusData);
```

**Sample response:**

```json
{
  "id": "b8c9d0e1-f2a3-4567-1234-678901234567",
  "name": "import-nessus",
  "type": "import",
  "status": "queued",
  "site_id": "d4e5f6a7-b8c9-0123-def0-234567890123",
  "created_at": 1700600000
}
```

</div>
</details>

<details>
<summary>importPacketData</summary>

<div>

Imports a packet capture file into a site for passive asset discovery.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | UUID or name of the site to import packet capture into |
| `payload` | <code>byte[]</code> | Yes | Packet capture file contents |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Task|error`

**Sample code:**

```ballerina
byte[] pcapData = check io:fileReadBytes("/path/to/capture.pcap");
runzero:Task task = check runzeroClient->importPacketData("d4e5f6a7-b8c9-0123-def0-234567890123", pcapData);
```

**Sample response:**

```json
{
  "id": "c9d0e1f2-a3b4-5678-2345-789012345678",
  "name": "import-packet",
  "type": "import",
  "status": "queued",
  "site_id": "d4e5f6a7-b8c9-0123-def0-234567890123",
  "created_at": 1700600000
}
```

</div>
</details>

<details>
<summary>createScan</summary>

<div>

Creates and starts a new scan task for a given site.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | UUID or name of the site to scan |
| `payload` | <code>ScanOptions</code> | Yes | Scan task options, targets, and scan settings |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Task|error`

**Sample code:**

```ballerina
runzero:ScanOptions scanOpts = {
    targets: "10.0.0.0/24",
    scanName: "Weekly scan",
    scanFrequency: "weekly"
};
runzero:Task task = check runzeroClient->createScan("d4e5f6a7-b8c9-0123-def0-234567890123", scanOpts);
```

**Sample response:**

```json
{
  "id": "d0e1f2a3-b4c5-6789-3456-890123456789",
  "name": "Weekly scan",
  "type": "scan",
  "status": "queued",
  "site_id": "d4e5f6a7-b8c9-0123-def0-234567890123",
  "params": {"targets": "10.0.0.0/24"},
  "recur": true,
  "recur_frequency": "weekly",
  "created_at": 1700600000
}
```

</div>
</details>

<details>
<summary>createSample</summary>

<div>

Creates a traffic sampling task for a given site to passively discover assets from network traffic.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `siteId` | <code>string</code> | Yes | UUID or name of the site to sample |
| `payload` | <code>SampleOptions</code> | Yes | Traffic sampling task options |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Task|error`

**Sample code:**

```ballerina
runzero:SampleOptions sampleOpts = {interfaces: "eth0", targets: "10.0.0.0/24"};
runzero:Task task = check runzeroClient->createSample("d4e5f6a7-b8c9-0123-def0-234567890123", sampleOpts);
```

**Sample response:**

```json
{
  "id": "e1f2a3b4-c5d6-7890-4567-901234567890",
  "name": "traffic-sample",
  "type": "sample",
  "status": "queued",
  "site_id": "d4e5f6a7-b8c9-0123-def0-234567890123",
  "created_at": 1700600000
}
```

</div>
</details>

#### Assets

<details>
<summary>getAssets</summary>

<div>

Returns all assets in the current organization, optionally filtered by a search query.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | Search query in runZero search syntax |
| `oid` | <code>string</code> | No | The current organization ID |
| `fields` | <code>string</code> | No | Comma-separated list of fields to include |

**Returns:** `Asset[]|error`

**Sample code:**

```ballerina
runzero:Asset[] assets = check runzeroClient->getAssets(search = "alive:t os:windows");
```

**Sample response:**

```json
[
  {
    "id": "f2a3b4c5-d6e7-8901-5678-012345678901",
    "names": ["WORKSTATION-01"],
    "addresses": ["10.0.0.100"],
    "os": "Windows 11",
    "os_version": "22H2",
    "type": "endpoint",
    "alive": true,
    "site_id": "d4e5f6a7-b8c9-0123-def0-234567890123",
    "first_seen": 1699000000,
    "last_seen": 1700500000
  }
]
```

</div>
</details>

<details>
<summary>getAsset</summary>

<div>

Returns details of a single asset by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `assetId` | <code>string</code> | Yes | UUID of the asset to retrieve |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Asset|error`

**Sample code:**

```ballerina
runzero:Asset asset = check runzeroClient->getAsset("f2a3b4c5-d6e7-8901-5678-012345678901");
```

**Sample response:**

```json
{
  "id": "f2a3b4c5-d6e7-8901-5678-012345678901",
  "names": ["WORKSTATION-01"],
  "addresses": ["10.0.0.100"],
  "macs": ["aa:bb:cc:dd:ee:ff"],
  "os": "Windows 11",
  "os_version": "22H2",
  "hw": "Dell Inc. OptiPlex 7090",
  "type": "endpoint",
  "alive": true,
  "service_count": 12,
  "service_count_tcp": 10,
  "service_count_udp": 2,
  "risk": "medium",
  "risk_rank": 2,
  "site_id": "d4e5f6a7-b8c9-0123-def0-234567890123",
  "tags": {"environment": "production"},
  "first_seen": 1699000000,
  "last_seen": 1700500000
}
```

</div>
</details>

<details>
<summary>removeAsset</summary>

<div>

Removes a single asset by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `assetId` | <code>string</code> | Yes | UUID of the asset to remove |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `error?`

**Sample code:**

```ballerina
check runzeroClient->removeAsset("f2a3b4c5-d6e7-8901-5678-012345678901");
```

</div>
</details>

<details>
<summary>removeBulkAssets</summary>

<div>

Removes multiple assets by their IDs in a single request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AssetIDs</code> | Yes | List of asset IDs to remove |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `error?`

**Sample code:**

```ballerina
runzero:AssetIDs ids = {assetIds: ["f2a3b4c5-d6e7-8901-5678-012345678901", "a3b4c5d6-e7f8-9012-6789-123456789012"]};
check runzeroClient->removeBulkAssets(ids);
```

</div>
</details>

<details>
<summary>updateAssetComments</summary>

<div>

Updates the comments field for a single asset.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `assetId` | <code>string</code> | Yes | UUID of the asset to update |
| `payload` | <code>AssetComments</code> | Yes | Comments to apply to the asset |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Asset|error`

**Sample code:**

```ballerina
runzero:AssetComments comments = {comments: "Reviewed 2024-11-15, no action required"};
runzero:Asset asset = check runzeroClient->updateAssetComments("f2a3b4c5-d6e7-8901-5678-012345678901", comments);
```

**Sample response:**

```json
{
  "id": "f2a3b4c5-d6e7-8901-5678-012345678901",
  "names": ["WORKSTATION-01"],
  "comments": "Reviewed 2024-11-15, no action required",
  "updated_at": 1700600000
}
```

</div>
</details>

<details>
<summary>updateAssetTags</summary>

<div>

Updates the tags applied to a single asset.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `assetId` | <code>string</code> | Yes | UUID of the asset to update |
| `payload` | <code>AssetTags</code> | Yes | Tags to apply to the asset |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Asset|error`

**Sample code:**

```ballerina
runzero:AssetTags tags = {tags: "environment=production,team=infra"};
runzero:Asset asset = check runzeroClient->updateAssetTags("f2a3b4c5-d6e7-8901-5678-012345678901", tags);
```

**Sample response:**

```json
{
  "id": "f2a3b4c5-d6e7-8901-5678-012345678901",
  "names": ["WORKSTATION-01"],
  "tags": {"environment": "production", "team": "infra"},
  "updated_at": 1700600000
}
```

</div>
</details>

<details>
<summary>updateAssetCriticality</summary>

<div>

Updates the criticality rating of a single asset.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `assetId` | <code>string</code> | Yes | UUID of the asset to update |
| `payload` | <code>AssetCriticality</code> | Yes | Criticality value to apply to the asset |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Asset|error`

**Sample code:**

```ballerina
runzero:AssetCriticality criticality = {criticality: "high"};
runzero:Asset asset = check runzeroClient->updateAssetCriticality("f2a3b4c5-d6e7-8901-5678-012345678901", criticality);
```

**Sample response:**

```json
{
  "id": "f2a3b4c5-d6e7-8901-5678-012345678901",
  "names": ["WORKSTATION-01"],
  "risk": "high",
  "updated_at": 1700600000
}
```

</div>
</details>

<details>
<summary>updateAssetOwners</summary>

<div>

Updates the ownership assignments for a single asset.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `assetId` | <code>string</code> | Yes | UUID of the asset to update |
| `payload` | <code>AssetOwnerships</code> | Yes | List of ownerships to apply to the asset |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Asset|error`

**Sample code:**

```ballerina
runzero:AssetOwnerships ownerships = {ownerships: [{owner: "alice@example.com", ownershipTypeId: "type-uuid"}]};
runzero:Asset asset = check runzeroClient->updateAssetOwners("f2a3b4c5-d6e7-8901-5678-012345678901", ownerships);
```

**Sample response:**

```json
{
  "id": "f2a3b4c5-d6e7-8901-5678-012345678901",
  "names": ["WORKSTATION-01"],
  "updated_at": 1700600000
}
```

</div>
</details>

<details>
<summary>mergeAssets</summary>

<div>

Merges multiple assets into a single record by asset IDs.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AssetIDs</code> | Yes | List of asset IDs to merge |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `error?`

**Sample code:**

```ballerina
runzero:AssetIDs ids = {assetIds: ["f2a3b4c5-d6e7-8901-5678-012345678901", "a3b4c5d6-e7f8-9012-6789-123456789012"]};
check runzeroClient->mergeAssets(ids);
```

</div>
</details>

<details>
<summary>updateBulkAssetTags</summary>

<div>

Updates tags across multiple assets matching a search query in a single bulk operation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AssetTagsWithSearch</code> | Yes | Search query to filter assets and tags to apply |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `error?`

**Sample code:**

```ballerina
runzero:AssetTagsWithSearch bulk = {search: "os:windows alive:t", tags: "patching=required"};
check runzeroClient->updateBulkAssetTags(bulk);
```

</div>
</details>

<details>
<summary>clearBulkAssetTags</summary>

<div>

Removes all tags from multiple assets matching a search query.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Search</code> | Yes | Search query to filter assets |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `error?`

**Sample code:**

```ballerina
runzero:Search searchFilter = {search: "site:HQ type:printer"};
check runzeroClient->clearBulkAssetTags(searchFilter);
```

</div>
</details>

<details>
<summary>updateBulkAssetCriticality</summary>

<div>

Updates the criticality rating across multiple assets matching a search query.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AssetCriticalityWithSearch</code> | Yes | Search query to filter assets and criticality to apply |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `error?`

**Sample code:**

```ballerina
runzero:AssetCriticalityWithSearch bulk = {search: "type:server", criticality: "high"};
check runzeroClient->updateBulkAssetCriticality(bulk);
```

</div>
</details>

<details>
<summary>updateBulkAssetOwners</summary>

<div>

Updates ownership assignments across multiple assets matching a search query.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AssetOwnershipsWithSearch</code> | Yes | Search query to filter assets and ownerships to apply |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `UpdatedAssetCountResponse|error`

**Sample code:**

```ballerina
runzero:AssetOwnershipsWithSearch bulk = {
    search: "site:HQ type:server",
    ownerships: [{owner: "alice@example.com", ownershipTypeId: "type-uuid"}]
};
runzero:UpdatedAssetCountResponse result = check runzeroClient->updateBulkAssetOwners(bulk);
```

**Sample response:**

```json
{
  "updated_asset_count": 42
}
```

</div>
</details>

<details>
<summary>clearBulkAssetOwners</summary>

<div>

Removes all ownership assignments from multiple assets matching a search query.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Search</code> | Yes | Search query to filter assets |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `UpdatedAssetCountResponse|error`

**Sample code:**

```ballerina
runzero:Search searchFilter = {search: "site:Branch"};
runzero:UpdatedAssetCountResponse result = check runzeroClient->clearBulkAssetOwners(searchFilter);
```

**Sample response:**

```json
{
  "updated_asset_count": 15
}
```

</div>
</details>

#### Services

<details>
<summary>getServices</summary>

<div>

Returns all services discovered in the current organization, optionally filtered by a search query.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | Optional search string for filtering results |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Service[]|error`

**Sample code:**

```ballerina
runzero:Service[] services = check runzeroClient->getServices(search = "port:443 protocol:tls");
```

**Sample response:**

```json
[
  {
    "id": "b4c5d6e7-f8a9-0123-7890-234567890123",
    "asset_id": "f2a3b4c5-d6e7-8901-5678-012345678901",
    "transport": "tcp",
    "port": 443,
    "protocol": "tls",
    "service": "https",
    "site_id": "d4e5f6a7-b8c9-0123-def0-234567890123"
  }
]
```

</div>
</details>

<details>
<summary>getService</summary>

<div>

Returns details of a single service by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `serviceId` | <code>string</code> | Yes | UUID of the service to retrieve |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Service|error`

**Sample code:**

```ballerina
runzero:Service service = check runzeroClient->getService("b4c5d6e7-f8a9-0123-7890-234567890123");
```

**Sample response:**

```json
{
  "id": "b4c5d6e7-f8a9-0123-7890-234567890123",
  "asset_id": "f2a3b4c5-d6e7-8901-5678-012345678901",
  "transport": "tcp",
  "port": 443,
  "protocol": "tls",
  "service": "https",
  "product": "nginx",
  "version": "1.24.0",
  "site_id": "d4e5f6a7-b8c9-0123-def0-234567890123"
}
```

</div>
</details>

<details>
<summary>removeService</summary>

<div>

Removes a single service by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `serviceId` | <code>string</code> | Yes | UUID of the service to remove |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `error?`

**Sample code:**

```ballerina
check runzeroClient->removeService("b4c5d6e7-f8a9-0123-7890-234567890123");
```

</div>
</details>

#### Wireless LANs

<details>
<summary>getWirelessLANs</summary>

<div>

Returns all wireless LANs discovered in the current organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | Optional search string for filtering results |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Wireless[]|error`

**Sample code:**

```ballerina
runzero:Wireless[] lans = check runzeroClient->getWirelessLANs();
```

**Sample response:**

```json
[
  {
    "id": "c5d6e7f8-a9b0-1234-8901-345678901234",
    "essid": "CorpWiFi",
    "bssid": "aa:bb:cc:dd:ee:ff",
    "type": "wifi",
    "encryption": "WPA2",
    "authentication": "PSK",
    "signal": 75,
    "channels": "6",
    "site_id": "d4e5f6a7-b8c9-0123-def0-234567890123"
  }
]
```

</div>
</details>

<details>
<summary>getWirelessLAN</summary>

<div>

Returns details of a single wireless LAN by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `wirelessId` | <code>string</code> | Yes | UUID of the wireless LAN to retrieve |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Wireless|error`

**Sample code:**

```ballerina
runzero:Wireless lan = check runzeroClient->getWirelessLAN("c5d6e7f8-a9b0-1234-8901-345678901234");
```

**Sample response:**

```json
{
  "id": "c5d6e7f8-a9b0-1234-8901-345678901234",
  "essid": "CorpWiFi",
  "bssid": "aa:bb:cc:dd:ee:ff",
  "type": "wifi",
  "encryption": "WPA2",
  "authentication": "PSK",
  "signal": 75,
  "channels": "6",
  "vendor": "Cisco",
  "site_id": "d4e5f6a7-b8c9-0123-def0-234567890123",
  "last_seen": 1700500000
}
```

</div>
</details>

<details>
<summary>removeWirelessLAN</summary>

<div>

Removes a single wireless LAN record by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `wirelessId` | <code>string</code> | Yes | UUID of the wireless LAN to remove |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `error?`

**Sample code:**

```ballerina
check runzeroClient->removeWirelessLAN("c5d6e7f8-a9b0-1234-8901-345678901234");
```

</div>
</details>

#### Tasks

<details>
<summary>getTasks</summary>

<div>

Returns the last 1000 tasks in the current organization, optionally filtered by search query or status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | Optional search string for filtering results |
| `oid` | <code>string</code> | No | The current organization ID |
| `status` | <code>string</code> | No | Optional status string for filtering results (e.g. `"active"`, `"complete"`) |

**Returns:** `Task[]|error`

**Sample code:**

```ballerina
runzero:Task[] tasks = check runzeroClient->getTasks(status = "active");
```

**Sample response:**

```json
[
  {
    "id": "d0e1f2a3-b4c5-6789-3456-890123456789",
    "name": "Weekly scan",
    "type": "scan",
    "status": "active",
    "site_id": "d4e5f6a7-b8c9-0123-def0-234567890123",
    "created_by": "admin@example.com",
    "created_at": 1700600000,
    "updated_at": 1700601000
  }
]
```

</div>
</details>

<details>
<summary>getTask</summary>

<div>

Returns details of a single task by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `taskId` | <code>string</code> | Yes | UUID of the task to retrieve |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Task|error`

**Sample code:**

```ballerina
runzero:Task task = check runzeroClient->getTask("d0e1f2a3-b4c5-6789-3456-890123456789");
```

**Sample response:**

```json
{
  "id": "d0e1f2a3-b4c5-6789-3456-890123456789",
  "name": "Weekly scan",
  "type": "scan",
  "status": "active",
  "site_id": "d4e5f6a7-b8c9-0123-def0-234567890123",
  "params": {"targets": "10.0.0.0/24", "scan-name": "Weekly scan"},
  "stats": {"found": 128, "probes_sent": 45000},
  "recur": true,
  "recur_frequency": "weekly",
  "created_by": "admin@example.com",
  "created_at": 1700600000
}
```

</div>
</details>

<details>
<summary>updateTask</summary>

<div>

Updates parameters of an existing task, such as its name or recurrence settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `taskId` | <code>string</code> | Yes | UUID of the task to update |
| `payload` | <code>TaskOptions</code> | Yes | Task object with updated values |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Task|error`

**Sample code:**

```ballerina
runzero:TaskOptions taskOpts = {name: "Weekly Full Scan", hidden: false};
runzero:Task task = check runzeroClient->updateTask("d0e1f2a3-b4c5-6789-3456-890123456789", taskOpts);
```

**Sample response:**

```json
{
  "id": "d0e1f2a3-b4c5-6789-3456-890123456789",
  "name": "Weekly Full Scan",
  "type": "scan",
  "status": "active",
  "updated_at": 1700700000
}
```

</div>
</details>

<details>
<summary>getTaskScanData</summary>

<div>

Returns a temporary redirect URL to the scan data file for a completed task.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `taskId` | <code>string</code> | Yes | UUID of the task |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response response = check runzeroClient->getTaskScanData("d0e1f2a3-b4c5-6789-3456-890123456789");
```

**Sample response:**

```json
{
  "redirect": "https://storage.runzero.com/tasks/d0e1f2a3-b4c5-6789-3456-890123456789/scan.runzero?token=..."
}
```

</div>
</details>

<details>
<summary>getTaskChangeReport</summary>

<div>

Returns a temporary redirect URL to the change report for a completed task.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `taskId` | <code>string</code> | Yes | UUID of the task |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response response = check runzeroClient->getTaskChangeReport("d0e1f2a3-b4c5-6789-3456-890123456789");
```

**Sample response:**

```json
{
  "redirect": "https://storage.runzero.com/tasks/d0e1f2a3-b4c5-6789-3456-890123456789/changes.json?token=..."
}
```

</div>
</details>

<details>
<summary>getTaskLog</summary>

<div>

Returns a temporary redirect URL to the log file for a completed task.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `taskId` | <code>string</code> | Yes | UUID of the task |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response response = check runzeroClient->getTaskLog("d0e1f2a3-b4c5-6789-3456-890123456789");
```

**Sample response:**

```json
{
  "redirect": "https://storage.runzero.com/tasks/d0e1f2a3-b4c5-6789-3456-890123456789/scan.log?token=..."
}
```

</div>
</details>

<details>
<summary>stopTask</summary>

<div>

Signals that a task should be stopped or cancelled. Also removes recurring and scheduled tasks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `taskId` | <code>string</code> | Yes | UUID of the task to stop |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Task|error`

**Sample code:**

```ballerina
runzero:Task task = check runzeroClient->stopTask("d0e1f2a3-b4c5-6789-3456-890123456789");
```

**Sample response:**

```json
{
  "id": "d0e1f2a3-b4c5-6789-3456-890123456789",
  "name": "Weekly scan",
  "type": "scan",
  "status": "stopped",
  "updated_at": 1700700000
}
```

</div>
</details>

<details>
<summary>hideTask</summary>

<div>

Signals that a completed task should be hidden from the default task list view.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `taskId` | <code>string</code> | Yes | UUID of the task to hide |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Task|error`

**Sample code:**

```ballerina
runzero:Task task = check runzeroClient->hideTask("d0e1f2a3-b4c5-6789-3456-890123456789");
```

**Sample response:**

```json
{
  "id": "d0e1f2a3-b4c5-6789-3456-890123456789",
  "name": "Weekly scan",
  "type": "scan",
  "status": "complete",
  "hidden": true,
  "updated_at": 1700700000
}
```

</div>
</details>

#### Custom Integrations (Org-level)

<details>
<summary>getOrgCustomIntegrations</summary>

<div>

Returns all custom integrations registered in the current organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `CustomIntegration|error`

**Sample code:**

```ballerina
runzero:CustomIntegration integrations = check runzeroClient->getOrgCustomIntegrations();
```

**Sample response:**

```json
{
  "id": "e6f7a8b9-c0d1-2345-9012-456789012345",
  "name": "my-cmdb-integration",
  "description": "CMDB asset import",
  "created_at": "2024-11-01T00:00:00Z",
  "updated_at": "2024-11-01T00:00:00Z"
}
```

</div>
</details>

<details>
<summary>getOrgCustomIntegration</summary>

<div>

Returns details of a single custom integration in the current organization by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customIntegrationId` | <code>string</code> | Yes | UUID of the custom integration |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `CustomIntegration|error`

**Sample code:**

```ballerina
runzero:CustomIntegration integration = check runzeroClient->getOrgCustomIntegration("e6f7a8b9-c0d1-2345-9012-456789012345");
```

**Sample response:**

```json
{
  "id": "e6f7a8b9-c0d1-2345-9012-456789012345",
  "name": "my-cmdb-integration",
  "description": "CMDB asset import",
  "created_at": "2024-11-01T00:00:00Z",
  "updated_at": "2024-11-01T00:00:00Z"
}
```

</div>
</details>

<details>
<summary>importCustomIntegrationAssets</summary>

<div>

Imports assets described by a registered custom integration into the specified organization and site.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `orgID` | <code>string</code> | Yes | The ID of the organization to import the assets into |
| `payload` | <code>NewAssetImport</code> | Yes | Custom integration asset import payload |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Task|error`

**Sample code:**

```ballerina
runzero:NewAssetImport importPayload = {
    customIntegrationId: "e6f7a8b9-c0d1-2345-9012-456789012345",
    siteId: "d4e5f6a7-b8c9-0123-def0-234567890123",
    importTask: {name: "CMDB Import 2024-11-15"},
    assetData: {fileContent: check io:fileReadBytes("/path/to/assets.json.gz"), fileName: "assets.json.gz"}
};
runzero:Task task = check runzeroClient->importCustomIntegrationAssets("a1b2c3d4-e5f6-7890-abcd-ef1234567890", importPayload);
```

**Sample response:**

```json
{
  "id": "f7a8b9c0-d1e2-3456-0123-567890123456",
  "name": "CMDB Import 2024-11-15",
  "type": "import",
  "status": "queued",
  "created_at": 1700600000
}
```

</div>
</details>

<details>
<summary>bulkRemoveCustomIntegration</summary>

<div>

Removes the association of a custom integration from a list of assets.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customIntegrationId` | <code>string</code> | Yes | UUID of the custom integration |
| `payload` | <code>AssetIDs</code> | Yes | List of asset IDs to remove the integration from |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
runzero:AssetIDs ids = {assetIds: ["f2a3b4c5-d6e7-8901-5678-012345678901"]};
check runzeroClient->bulkRemoveCustomIntegration("e6f7a8b9-c0d1-2345-9012-456789012345", ids);
```

</div>
</details>

<details>
<summary>removeCustomIntegration</summary>

<div>

Removes the association of a custom integration from a single asset.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `assetId` | <code>string</code> | Yes | UUID of the asset to update |
| `customIntegrationId` | <code>string</code> | Yes | UUID of the custom integration |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check runzeroClient->removeCustomIntegration("f2a3b4c5-d6e7-8901-5678-012345678901", "e6f7a8b9-c0d1-2345-9012-456789012345");
```

</div>
</details>

<details>
<summary>removeAssetSource</summary>

<div>

Removes a single data source association from an asset.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `assetId` | <code>string</code> | Yes | UUID of the asset to update |
| `sourceId` | <code>string</code> | Yes | UUID of the source to remove |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check runzeroClient->removeAssetSource("f2a3b4c5-d6e7-8901-5678-012345678901", "a8b9c0d1-e2f3-4567-1234-678901234567");
```

</div>
</details>

#### Inventory Exports: Assets

<details>
<summary>exportAssetsJSON</summary>

<div>

Exports the asset inventory as JSON. Supports optional pagination via `page_size` query parameter: when set, returns a paginated object; otherwise returns a JSON array.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |
| `fields` | <code>string</code> | No | Comma-separated list of fields to export |
| `startKey` | <code>string</code> | No | Pagination cursor from the previous response's `next_key` |
| `pageSize` | <code>int</code> | No | Number of results per page |

**Returns:** `ExportAssetsResponse|error`

**Sample code:**

```ballerina
runzero:ExportAssetsResponse response = check runzeroClient->exportAssetsJSON(search = "alive:t");
```

**Sample response:**

```json
[
  {
    "id": "f2a3b4c5-d6e7-8901-5678-012345678901",
    "names": ["WORKSTATION-01"],
    "addresses": ["10.0.0.100"],
    "os": "Windows 11",
    "type": "endpoint",
    "alive": true,
    "site_id": "d4e5f6a7-b8c9-0123-def0-234567890123"
  }
]
```

</div>
</details>

<details>
<summary>exportAssetsJSONL</summary>

<div>

Exports the asset inventory as a JSON line-delimited file download.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |
| `fields` | <code>string</code> | No | Comma-separated list of fields to export |

**Returns:** `record {byte[] fileContent; string fileName;}|error`

**Sample code:**

```ballerina
record {byte[] fileContent; string fileName;} download = check runzeroClient->exportAssetsJSONL(search = "alive:t");
check io:fileWriteBytes(download.fileName, download.fileContent);
```

**Sample response:**

```json
{"fileName": "assets.jsonl", "fileContent": "<binary JSONL data>"}
```

</div>
</details>

<details>
<summary>exportAssetsCSV</summary>

<div>

Exports the asset inventory as a CSV-formatted string.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `string|error`

**Sample code:**

```ballerina
string csv = check runzeroClient->exportAssetsCSV(search = "type:server");
```

**Sample response:**

```
"id","name","address","os","type","alive","site_id"
"f2a3b4c5-d6e7-8901-5678-012345678901","WORKSTATION-01","10.0.0.100","Windows 11","endpoint","true","d4e5f6a7-b8c9-0123-def0-234567890123"
```

</div>
</details>

<details>
<summary>exportAssetsNmapXML</summary>

<div>

Exports the asset inventory in Nmap-style XML format, compatible with tools that consume Nmap output.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `xml|error`

**Sample code:**

```ballerina
xml result = check runzeroClient->exportAssetsNmapXML(search = "alive:t");
```

**Sample response:**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<nmaprun>
  <host state="up">
    <address addr="10.0.0.100" addrtype="ipv4"/>
    <hostnames><hostname name="WORKSTATION-01"/></hostnames>
    <ports>
      <port protocol="tcp" portid="443"><state state="open"/></port>
    </ports>
  </host>
</nmaprun>
```

</div>
</details>

#### Inventory Exports: Services

<details>
<summary>exportServicesJSON</summary>

<div>

Exports the service inventory as JSON. Supports optional pagination via `page_size`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |
| `fields` | <code>string</code> | No | Comma-separated list of fields to export |
| `startKey` | <code>string</code> | No | Pagination cursor from the previous response's `next_key` |
| `pageSize` | <code>int</code> | No | Number of results per page |

**Returns:** `ExportServicesResponse|error`

**Sample code:**

```ballerina
runzero:ExportServicesResponse response = check runzeroClient->exportServicesJSON(search = "port:443");
```

**Sample response:**

```json
[
  {
    "id": "b4c5d6e7-f8a9-0123-7890-234567890123",
    "asset_id": "f2a3b4c5-d6e7-8901-5678-012345678901",
    "transport": "tcp",
    "port": 443,
    "protocol": "tls",
    "service": "https"
  }
]
```

</div>
</details>

<details>
<summary>exportServicesJSONL</summary>

<div>

Exports the service inventory as a JSON line-delimited file download.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |
| `fields` | <code>string</code> | No | Comma-separated list of fields to export |

**Returns:** `record {byte[] fileContent; string fileName;}|error`

**Sample code:**

```ballerina
record {byte[] fileContent; string fileName;} download = check runzeroClient->exportServicesJSONL();
```

**Sample response:**

```json
{"fileName": "services.jsonl", "fileContent": "<binary JSONL data>"}
```

</div>
</details>

<details>
<summary>exportServicesCSV</summary>

<div>

Exports the service inventory as a CSV-formatted string.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `string|error`

**Sample code:**

```ballerina
string csv = check runzeroClient->exportServicesCSV(search = "port:22");
```

**Sample response:**

```
"id","asset_id","transport","port","protocol","service"
"b4c5d6e7-f8a9-0123-7890-234567890123","f2a3b4c5-d6e7-8901-5678-012345678901","tcp","22","ssh","ssh"
```

</div>
</details>

#### Inventory Exports: Sites

<details>
<summary>exportSitesJSON</summary>

<div>

Exports all sites as a JSON array.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |
| `fields` | <code>string</code> | No | Comma-separated list of fields to export |

**Returns:** `Site[]|error`

**Sample code:**

```ballerina
runzero:Site[] sites = check runzeroClient->exportSitesJSON();
```

**Sample response:**

```json
[
  {
    "id": "d4e5f6a7-b8c9-0123-def0-234567890123",
    "name": "HQ Network",
    "scope": "10.0.0.0/8",
    "description": "Headquarters site"
  }
]
```

</div>
</details>

<details>
<summary>exportSitesJSONL</summary>

<div>

Exports all sites as a JSON line-delimited file download.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |
| `fields` | <code>string</code> | No | Comma-separated list of fields to export |

**Returns:** `record {byte[] fileContent; string fileName;}|error`

**Sample code:**

```ballerina
record {byte[] fileContent; string fileName;} download = check runzeroClient->exportSitesJSONL();
```

**Sample response:**

```json
{"fileName": "sites.jsonl", "fileContent": "<binary JSONL data>"}
```

</div>
</details>

<details>
<summary>exportSitesCSV</summary>

<div>

Exports all sites as a CSV-formatted string.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `string|error`

**Sample code:**

```ballerina
string csv = check runzeroClient->exportSitesCSV();
```

**Sample response:**

```
"id","name","scope","description"
"d4e5f6a7-b8c9-0123-def0-234567890123","HQ Network","10.0.0.0/8","Headquarters site"
```

</div>
</details>

#### Inventory Exports: Wireless

<details>
<summary>exportWirelessJSON</summary>

<div>

Exports the wireless LAN inventory as JSON. Supports optional pagination via `page_size`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |
| `fields` | <code>string</code> | No | Comma-separated list of fields to export |
| `startKey` | <code>string</code> | No | Pagination cursor from the previous response's `next_key` |
| `pageSize` | <code>int</code> | No | Number of results per page |

**Returns:** `ExportWirelessResponse|error`

**Sample code:**

```ballerina
runzero:ExportWirelessResponse response = check runzeroClient->exportWirelessJSON();
```

**Sample response:**

```json
[
  {
    "id": "c5d6e7f8-a9b0-1234-8901-345678901234",
    "essid": "CorpWiFi",
    "bssid": "aa:bb:cc:dd:ee:ff",
    "encryption": "WPA2",
    "signal": 75
  }
]
```

</div>
</details>

<details>
<summary>exportWirelessJSONL</summary>

<div>

Exports the wireless LAN inventory as a JSON line-delimited file download.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |
| `fields` | <code>string</code> | No | Comma-separated list of fields to export |

**Returns:** `record {byte[] fileContent; string fileName;}|error`

**Sample code:**

```ballerina
record {byte[] fileContent; string fileName;} download = check runzeroClient->exportWirelessJSONL();
```

**Sample response:**

```json
{"fileName": "wireless.jsonl", "fileContent": "<binary JSONL data>"}
```

</div>
</details>

<details>
<summary>exportWirelessCSV</summary>

<div>

Exports the wireless LAN inventory as a CSV-formatted string.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `string|error`

**Sample code:**

```ballerina
string csv = check runzeroClient->exportWirelessCSV();
```

**Sample response:**

```
"id","essid","bssid","encryption","signal"
"c5d6e7f8-a9b0-1234-8901-345678901234","CorpWiFi","aa:bb:cc:dd:ee:ff","WPA2","75"
```

</div>
</details>

#### Inventory Exports: Software

<details>
<summary>exportSoftwareJSON</summary>

<div>

Exports the software inventory as JSON. Supports optional pagination via `page_size`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |
| `fields` | <code>string</code> | No | Comma-separated list of fields to export |
| `startKey` | <code>string</code> | No | Pagination cursor from the previous response's `next_key` |
| `pageSize` | <code>int</code> | No | Number of results per page |

**Returns:** `ExportSoftwareResponse|error`

**Sample code:**

```ballerina
runzero:ExportSoftwareResponse response = check runzeroClient->exportSoftwareJSON(search = "software.vendor:Microsoft");
```

**Sample response:**

```json
[
  {
    "id": "d6e7f8a9-b0c1-2345-9012-456789012345",
    "software_product": "Windows 11",
    "software_vendor": "Microsoft",
    "software_version": "22H2",
    "software_cpe23": "cpe:2.3:o:microsoft:windows_11:22h2:*:*:*:*:*:*:*",
    "software_asset_id": "f2a3b4c5-d6e7-8901-5678-012345678901"
  }
]
```

</div>
</details>

<details>
<summary>exportSoftwareJSONL</summary>

<div>

Exports the software inventory as a JSON line-delimited file download.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |
| `fields` | <code>string</code> | No | Comma-separated list of fields to export |

**Returns:** `record {byte[] fileContent; string fileName;}|error`

**Sample code:**

```ballerina
record {byte[] fileContent; string fileName;} download = check runzeroClient->exportSoftwareJSONL();
```

**Sample response:**

```json
{"fileName": "software.jsonl", "fileContent": "<binary JSONL data>"}
```

</div>
</details>

<details>
<summary>exportSoftwareCSV</summary>

<div>

Exports the software inventory as a CSV-formatted string.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `string|error`

**Sample code:**

```ballerina
string csv = check runzeroClient->exportSoftwareCSV(search = "software.vendor:Microsoft");
```

**Sample response:**

```
"id","software_product","software_vendor","software_version","software_asset_id"
"d6e7f8a9-b0c1-2345-9012-456789012345","Windows 11","Microsoft","22H2","f2a3b4c5-d6e7-8901-5678-012345678901"
```

</div>
</details>

#### Inventory Exports: Vulnerabilities

<details>
<summary>exportVulnerabilitiesJSON</summary>

<div>

Exports the vulnerability inventory as JSON. Supports optional pagination via `page_size`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |
| `startKey` | <code>string</code> | No | Pagination cursor from the previous response's `next_key` |
| `pageSize` | <code>int</code> | No | Number of results per page |

**Returns:** `ExportVulnerabilitiesResponse|error`

**Sample code:**

```ballerina
runzero:ExportVulnerabilitiesResponse response = check runzeroClient->exportVulnerabilitiesJSON(search = "vulnerability.severity:critical");
```

**Sample response:**

```json
[
  {
    "id": "e7f8a9b0-c1d2-3456-0123-567890123456",
    "vulnerability_name": "Log4Shell",
    "vulnerability_cve": "CVE-2021-44228",
    "vulnerability_severity": "critical",
    "vulnerability_cvss3_base_score": 10.0,
    "vulnerability_asset_id": "f2a3b4c5-d6e7-8901-5678-012345678901"
  }
]
```

</div>
</details>

<details>
<summary>exportVulnerabilitiesJSONL</summary>

<div>

Exports the vulnerability inventory as a JSON line-delimited file download.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |
| `fields` | <code>string</code> | No | Comma-separated list of fields to export |

**Returns:** `record {byte[] fileContent; string fileName;}|error`

**Sample code:**

```ballerina
record {byte[] fileContent; string fileName;} download = check runzeroClient->exportVulnerabilitiesJSONL();
```

**Sample response:**

```json
{"fileName": "vulnerabilities.jsonl", "fileContent": "<binary JSONL data>"}
```

</div>
</details>

<details>
<summary>exportVulnerabilitiesCSV</summary>

<div>

Exports the vulnerability inventory as a CSV-formatted string.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `string|error`

**Sample code:**

```ballerina
string csv = check runzeroClient->exportVulnerabilitiesCSV(search = "vulnerability.severity:critical");
```

**Sample response:**

```
"id","vulnerability_name","vulnerability_cve","vulnerability_severity","vulnerability_cvss3_base_score"
"e7f8a9b0-c1d2-3456-0123-567890123456","Log4Shell","CVE-2021-44228","critical","10.0"
```

</div>
</details>

#### Inventory Exports: Certificates

<details>
<summary>exportCertificatesJSON</summary>

<div>

Exports the certificate inventory as a JSON array.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Certificate[]|error`

**Sample code:**

```ballerina
runzero:Certificate[] certs = check runzeroClient->exportCertificatesJSON(search = "cert.self_signed:t");
```

**Sample response:**

```json
[
  {
    "id": "f8a9b0c1-d2e3-4567-1234-678901234567",
    "subject": "CN=example.com",
    "issuer": "CN=Example CA",
    "type": "x509",
    "self_signed": true,
    "fp_sha256": "abcdef1234567890",
    "validity_start": 1699000000,
    "validity_end": 1762000000,
    "organization_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
  }
]
```

</div>
</details>

<details>
<summary>exportCertificatesJSONL</summary>

<div>

Exports the certificate inventory as JSON line-delimited.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Certificate|error`

**Sample code:**

```ballerina
runzero:Certificate cert = check runzeroClient->exportCertificatesJSONL();
```

**Sample response:**

```json
{
  "id": "f8a9b0c1-d2e3-4567-1234-678901234567",
  "subject": "CN=example.com",
  "issuer": "CN=Example CA",
  "type": "x509",
  "fp_sha256": "abcdef1234567890",
  "organization_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
}
```

</div>
</details>

<details>
<summary>exportCertificatesCSV</summary>

<div>

Exports the certificate inventory as a CSV-formatted string.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `string|error`

**Sample code:**

```ballerina
string csv = check runzeroClient->exportCertificatesCSV();
```

**Sample response:**

```
"id","subject","issuer","type","self_signed","fp_sha256","validity_start","validity_end"
"f8a9b0c1-d2e3-4567-1234-678901234567","CN=example.com","CN=Example CA","x509","true","abcdef1234567890","1699000000","1762000000"
```

</div>
</details>

#### Inventory Exports: Directory Users

<details>
<summary>exportDirectoryUsersJSON</summary>

<div>

Exports the directory
user inventory as a JSON array.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |
| `fields` | <code>string</code> | No | Comma-separated list of fields to export |

**Returns:** `DirectoryUser[]|error`

**Sample code:**

```ballerina
runzero:DirectoryUser[] users = check runzeroClient->exportDirectoryUsersJSON();
```

**Sample response:**

```json
[
  {
    "id": "a9b0c1d2-e3f4-5678-2345-789012345678",
    "directory_user_name": "jdoe",
    "directory_user_email": "jdoe@example.com",
    "directory_user_first_name": "John",
    "directory_user_last_name": "Doe",
    "directory_user_display_name": "John Doe",
    "directory_user_organization_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
  }
]
```

</div>
</details>

<details>
<summary>exportDirectoryUsersJSONL</summary>

<div>

Exports the directory user inventory as a JSON line-delimited file download.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |
| `fields` | <code>string</code> | No | Comma-separated list of fields to export |

**Returns:** `record {byte[] fileContent; string fileName;}|error`

**Sample code:**

```ballerina
record {byte[] fileContent; string fileName;} download = check runzeroClient->exportDirectoryUsersJSONL();
```

**Sample response:**

```json
{"fileName": "users.jsonl", "fileContent": "<binary JSONL data>"}
```

</div>
</details>

<details>
<summary>exportDirectoryUsersCSV</summary>

<div>

Exports the directory user inventory as a CSV-formatted string.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `string|error`

**Sample code:**

```ballerina
string csv = check runzeroClient->exportDirectoryUsersCSV();
```

**Sample response:**

```
"id","directory_user_name","directory_user_email","directory_user_first_name","directory_user_last_name"
"a9b0c1d2-e3f4-5678-2345-789012345678","jdoe","jdoe@example.com","John","Doe"
```

</div>
</details>

#### Inventory Exports: Directory Groups

<details>
<summary>exportDirectoryGroupsJSON</summary>

<div>

Exports the directory group inventory as a JSON array.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |
| `fields` | <code>string</code> | No | Comma-separated list of fields to export |

**Returns:** `DirectoryGroup[]|error`

**Sample code:**

```ballerina
runzero:DirectoryGroup[] groups = check runzeroClient->exportDirectoryGroupsJSON();
```

**Sample response:**

```json
[
  {
    "id": "b0c1d2e3-f4a5-6789-3456-890123456789",
    "directory_group_name": "Domain Admins",
    "directory_group_display_name": "Domain Admins",
    "directory_group_email": "domain-admins@example.com",
    "directory_group_user_count": 5,
    "directory_group_organization_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
  }
]
```

</div>
</details>

<details>
<summary>exportDirectoryGroupsJSONL</summary>

<div>

Exports the directory group inventory as a JSON line-delimited file download.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |
| `fields` | <code>string</code> | No | Comma-separated list of fields to export |

**Returns:** `record {byte[] fileContent; string fileName;}|error`

**Sample code:**

```ballerina
record {byte[] fileContent; string fileName;} download = check runzeroClient->exportDirectoryGroupsJSONL();
```

**Sample response:**

```json
{"fileName": "groups.jsonl", "fileContent": "<binary JSONL data>"}
```

</div>
</details>

<details>
<summary>exportDirectoryGroupsCSV</summary>

<div>

Exports the directory group inventory as a CSV-formatted string.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `string|error`

**Sample code:**

```ballerina
string csv = check runzeroClient->exportDirectoryGroupsCSV();
```

**Sample response:**

```
"id","directory_group_name","directory_group_email","directory_group_user_count"
"b0c1d2e3-f4a5-6789-3456-890123456789","Domain Admins","domain-admins@example.com","5"
```

</div>
</details>

#### Inventory Exports: Findings

<details>
<summary>exportFindingsJSON</summary>

<div>

Exports security findings as a JSON array.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Finding[]|error`

**Sample code:**

```ballerina
runzero:Finding[] findings = check runzeroClient->exportFindingsJSON(search = "risk_rank:>=3");
```

**Sample response:**

```json
[
  {
    "id": "c1d2e3f4-a5b6-7890-4567-901234567890",
    "name": "Outdated TLS Version",
    "finding_code": "tls-version-old",
    "category": "cryptography",
    "risk_rank": "high",
    "risk_rank_value": 3,
    "description": "TLS 1.0 or 1.1 is in use.",
    "solution": "Disable TLS 1.0 and 1.1.",
    "instance_count": 12,
    "organization_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
  }
]
```

</div>
</details>

<details>
<summary>exportFindingsJSONL</summary>

<div>

Exports security findings as JSON line-delimited.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `Finding[]|error`

**Sample code:**

```ballerina
runzero:Finding[] findings = check runzeroClient->exportFindingsJSONL();
```

**Sample response:**

```json
[
  {
    "id": "c1d2e3f4-a5b6-7890-4567-901234567890",
    "name": "Outdated TLS Version",
    "risk_rank": "high",
    "instance_count": 12,
    "organization_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
  }
]
```

</div>
</details>

<details>
<summary>exportFindingsCSV</summary>

<div>

Exports security findings as a CSV-formatted string.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `string|error`

**Sample code:**

```ballerina
string csv = check runzeroClient->exportFindingsCSV();
```

**Sample response:**

```
"id","name","finding_code","category","risk_rank","instance_count"
"c1d2e3f4-a5b6-7890-4567-901234567890","Outdated TLS Version","tls-version-old","cryptography","high","12"
```

</div>
</details>

#### Inventory Exports: Tasks

<details>
<summary>exportTasksJSON</summary>

<div>

Exports organization tasks as a JSON array.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |
| `fields` | <code>string</code> | No | Comma-separated list of fields to export |

**Returns:** `Task[]|error`

**Sample code:**

```ballerina
runzero:Task[] tasks = check runzeroClient->exportTasksJSON(search = "status:complete");
```

**Sample response:**

```json
[
  {
    "id": "d0e1f2a3-b4c5-6789-3456-890123456789",
    "name": "Weekly scan",
    "type": "scan",
    "status": "complete",
    "site_id": "d4e5f6a7-b8c9-0123-def0-234567890123",
    "created_at": 1700600000
  }
]
```

</div>
</details>

<details>
<summary>exportTasksJSONL</summary>

<div>

Exports organization tasks as a JSON line-delimited file download.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | A search query in runZero search query syntax |
| `oid` | <code>string</code> | No | The current organization ID |
| `fields` | <code>string</code> | No | Comma-separated list of fields to export |

**Returns:** `record {byte[] fileContent; string fileName;}|error`

**Sample code:**

```ballerina
record {byte[] fileContent; string fileName;} download = check runzeroClient->exportTasksJSONL();
```

**Sample response:**

```json
{"fileName": "tasks.jsonl", "fileContent": "<binary JSONL data>"}
```

</div>
</details>

#### Stats & Analytics

<details>
<summary>exportAssetMetricsJSON</summary>

<div>

Exports asset metrics for the current organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `record {&#124;AssetMetricsResponse...;&#124;}|error`

**Sample code:**

```ballerina
record {|runzero:AssetMetricsResponse...;|} metrics = check runzeroClient->exportAssetMetricsJSON();
```

**Sample response:**

```json
{
  "total_assets": 1250,
  "alive_assets": 980,
  "asset_types": {"endpoint": 650, "server": 200, "network": 130},
  "os_counts": {"Windows 11": 400, "Linux": 300, "macOS": 150}
}
```

</div>
</details>

<details>
<summary>exportSubnetUtilizationStatsCSV</summary>

<div>

Exports subnet utilization statistics as a CSV-formatted string.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |
| `mask` | <code>string</code> | No | Optional subnet mask size (e.g. `"24"`) |

**Returns:** `string|error`

**Sample code:**

```ballerina
string csv = check runzeroClient->exportSubnetUtilizationStatsCSV(mask = "24");
```

**Sample response:**

```
"subnet","total_addresses","used_addresses","utilization_pct"
"10.0.0.0/24","254","128","50.4"
```

</div>
</details>

<details>
<summary>exportSNMPARPCacheCSV</summary>

<div>

Exports SNMP ARP cache data as a CSV-formatted string.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `string|error`

**Sample code:**

```ballerina
string csv = check runzeroClient->exportSNMPARPCacheCSV();
```

**Sample response:**

```
"ip_address","mac_address","interface","device","site"
"10.0.0.1","aa:bb:cc:dd:ee:ff","GigabitEthernet0/0","core-switch-01","HQ Network"
```

</div>
</details>

<details>
<summary>exportAssetTopTypesCSV</summary>

<div>

Exports the top asset types and their counts as CSV.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `string|error`

**Sample code:**

```ballerina
string csv = check runzeroClient->exportAssetTopTypesCSV();
```

**Sample response:**

```
"type","count"
"endpoint","650"
"server","200"
"network","130"
```

</div>
</details>

<details>
<summary>exportAssetTopOSCSV</summary>

<div>

Exports the top asset operating systems and their counts as CSV.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `string|error`

**Sample code:**

```ballerina
string csv = check runzeroClient->exportAssetTopOSCSV();
```

**Sample response:**

```
"os","count"
"Windows 11","400"
"Linux","300"
"macOS","150"
```

</div>
</details>

<details>
<summary>exportAssetTopHWCSV</summary>

<div>

Exports the top asset hardware platforms and their counts as CSV.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `string|error`

**Sample code:**

```ballerina
string csv = check runzeroClient->exportAssetTopHWCSV();
```

**Sample response:**

```
"hardware","count"
"Dell Inc. OptiPlex 7090","120"
"HP EliteBook 840","95"
"Cisco Catalyst 9300","45"
```

</div>
</details>

<details>
<summary>exportAssetTopTagsCSV</summary>

<div>

Exports the top asset tags and their counts as CSV.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `string|error`

**Sample code:**

```ballerina
string csv = check runzeroClient->exportAssetTopTagsCSV();
```

**Sample response:**

```
"tag","count"
"environment=production","580"
"team=infra","210"
"patching=required","75"
```

</div>
</details>

<details>
<summary>exportServicesTopTCPCSV</summary>

<div>

Exports the top TCP service ports and their counts as CSV.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `string|error`

**Sample code:**

```ballerina
string csv = check runzeroClient->exportServicesTopTCPCSV();
```

**Sample response:**

```
"port","count"
"443","850"
"80","620"
"22","310"
```

</div>
</details>

<details>
<summary>exportServicesTopUDPCSV</summary>

<div>

Exports the top UDP service ports and their counts as CSV.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `string|error`

**Sample code:**

```ballerina
string csv = check runzeroClient->exportServicesTopUDPCSV();
```

**Sample response:**

```
"port","count"
"161","280"
"53","240"
"67","110"
```

</div>
</details>

<details>
<summary>exportServicesTopProtocolsCSV</summary>

<div>

Exports the top service protocols and their counts as CSV.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `string|error`

**Sample code:**

```ballerina
string csv = check runzeroClient->exportServicesTopProtocolsCSV();
```

**Sample response:**

```
"protocol","count"
"tls","850"
"http","620"
"ssh","310"
```

</div>
</details>

<details>
<summary>exportServicesTopProductsCSV</summary>

<div>

Exports the top service products and their counts as CSV.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `string|error`

**Sample code:**

```ballerina
string csv = check runzeroClient->exportServicesTopProductsCSV();
```

**Sample response:**

```
"product","count"
"nginx","320"
"OpenSSH","310"
"Apache httpd","180"
```

</div>
</details>

#### ITSM & SIEM Integrations

<details>
<summary>splunkAssetSyncCreatedJSON</summary>

<div>

Exports the asset inventory in a Splunk-compatible sync format using `created_at` as a checkpoint for incremental ingestion. Requires the Splunk entitlement.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | Optional search string for filtering results |
| `oid` | <code>string</code> | No | The current organization ID |
| `fields` | <code>string</code> | No | Optional comma-separated list of fields to export |
| `since` | <code>int</code> | No | Optional Unix timestamp to use as a checkpoint |

**Returns:** `AssetsWithCheckpoint|error`

**Sample code:**

```ballerina
runzero:AssetsWithCheckpoint result = check runzeroClient->splunkAssetSyncCreatedJSON(since = 1700000000);
```

**Sample response:**

```json
{
  "since": 1700600000,
  "assets": [
    {
      "id": "f2a3b4c5-d6e7-8901-5678-012345678901",
      "names": ["WORKSTATION-01"],
      "addresses": ["10.0.0.100"],
      "os": "Windows 11",
      "created_at": 1700500000
    }
  ]
}
```

</div>
</details>

<details>
<summary>splunkAssetSyncUpdatedJSON</summary>

<div>

Exports the asset inventory in a Splunk-compatible sync format using `updated_at` as a checkpoint for incremental ingestion. Requires the Splunk entitlement.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | Optional search string for filtering results |
| `oid` | <code>string</code> | No | The current organization ID |
| `fields` | <code>string</code> | No | Optional comma-separated list of fields to export |
| `since` | <code>int</code> | No | Optional Unix timestamp to use as a checkpoint |

**Returns:** `AssetsWithCheckpoint|error`

**Sample code:**

```ballerina
runzero:AssetsWithCheckpoint result = check runzeroClient->splunkAssetSyncUpdatedJSON(since = 1700000000);
```

**Sample response:**

```json
{
  "since": 1700600000,
  "assets": [
    {
      "id": "f2a3b4c5-d6e7-8901-5678-012345678901",
      "names": ["WORKSTATION-01"],
      "updated_at": 1700550000
    }
  ]
}
```

</div>
</details>

<details>
<summary>snowExportAssetsCSV</summary>

<div>

Exports the asset inventory as a ServiceNow-compatible CSV for ITSM integration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `string|error`

**Sample code:**

```ballerina
string csv = check runzeroClient->snowExportAssetsCSV();
```

**Sample response:**

```
"asset_id","ip_address","mac_address","name","type","os","sys_class_name"
"f2a3b4c5-d6e7-8901-5678-012345678901","10.0.0.100","aa:bb:cc:dd:ee:ff","WORKSTATION-01","endpoint","Windows 11","cmdb_ci_computer"
```

</div>
</details>

<details>
<summary>snowExportAssetsJSON</summary>

<div>

Exports the asset inventory as ServiceNow-compatible JSON for ITSM integration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `AssetServiceNow[]|error`

**Sample code:**

```ballerina
runzero:AssetServiceNow[] assets = check runzeroClient->snowExportAssetsJSON();
```

**Sample response:**

```json
[
  {
    "asset_id": "f2a3b4c5-d6e7-8901-5678-012345678901",
    "ip_address": "10.0.0.100",
    "mac_address": "aa:bb:cc:dd:ee:ff",
    "name": "WORKSTATION-01",
    "type": "endpoint",
    "sys_class_name": "cmdb_ci_computer",
    "os_product": "Windows 11",
    "alive": true
  }
]
```

</div>
</details>

<details>
<summary>snowExportServicesCSV</summary>

<div>

Exports the service inventory as a ServiceNow-compatible CSV for ITSM integration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `string|error`

**Sample code:**

```ballerina
string csv = check runzeroClient->snowExportServicesCSV();
```

**Sample response:**

```
"asset_id","port","transport","service","product"
"f2a3b4c5-d6e7-8901-5678-012345678901","443","tcp","https","nginx"
```

</div>
</details>

<details>
<summary>snowServiceGraphExportAssetsJSON</summary>

<div>

Exports the asset inventory in ServiceNow Service Graph Connector JSON format.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `AssetServiceNow[]|error`

**Sample code:**

```ballerina
runzero:AssetServiceNow[] assets = check runzeroClient->snowServiceGraphExportAssetsJSON();
```

**Sample response:**

```json
[
  {
    "asset_id": "f2a3b4c5-d6e7-8901-5678-012345678901",
    "ip_address": "10.0.0.100",
    "name": "WORKSTATION-01",
    "sys_class_name": "cmdb_ci_computer",
    "os_product": "Windows 11",
    "alive": true,
    "service_count": 12
  }
]
```

</div>
</details>

<details>
<summary>exportAssetsCiscoCSV</summary>

<div>

Exports Cisco serial number and model name data as CSV for Cisco Smart Net Total Care Service.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | Optional search string for filtering results |
| `oid` | <code>string</code> | No | The current organization ID |

**Returns:** `string|error`

**Sample code:**

```ballerina
string csv = check runzeroClient->exportAssetsCiscoCSV(search = "type:network");
```

**Sample response:**

```
"serial_number","model_name","ip_address","hostname"
"FTX1234ABCD","Cisco Catalyst 9300","10.0.0.1","core-switch-01"
```

</div>
</details>

#### Account: Organizations

<details>
<summary>getAccountOrganizations</summary>

<div>

Returns all organizations in the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | Optional search string for filtering results |

**Returns:** `Organization[]|error`

**Sample code:**

```ballerina
runzero:Organization[] orgs = check runzeroClient->getAccountOrganizations();
```

**Sample response:**

```json
[
  {
    "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "name": "Acme Corp",
    "asset_count": 1250,
    "created_at": 1699000000
  }
]
```

</div>
</details>

<details>
<summary>createAccountOrganization</summary>

<div>

Creates a new organization in the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>OrgOptions</code> | Yes | Organization definition |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Organization|error`

**Sample code:**

```ballerina
runzero:OrgOptions orgOpts = {name: "Branch Corp", description: "Branch office organization"};
runzero:Organization org = check runzeroClient->createAccountOrganization(orgOpts);
```

**Sample response:**

```json
{
  "id": "b2c3d4e5-f6a7-8901-bcde-f12345678901",
  "name": "Branch Corp",
  "description": "Branch office organization",
  "asset_count": 0,
  "created_at": 1700600000
}
```

</div>
</details>

<details>
<summary>getAccountOrganization</summary>

<div>

Returns details of a single account organization by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `orgId` | <code>string</code> | Yes | UUID of the organization to retrieve |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Organization|error`

**Sample code:**

```ballerina
runzero:Organization org = check runzeroClient->getAccountOrganization("a1b2c3d4-e5f6-7890-abcd-ef1234567890");
```

**Sample response:**

```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "name": "Acme Corp",
  "description": "Primary organization",
  "asset_count": 1250,
  "service_count": 4800,
  "created_at": 1699000000,
  "updated_at": 1700500000
}
```

</div>
</details>

<details>
<summary>removeAccountOrganization</summary>

<div>

Removes an organization from the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `orgId` | <code>string</code> | Yes | UUID of the organization to remove |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check runzeroClient->removeAccountOrganization("b2c3d4e5-f6a7-8901-bcde-f12345678901");
```

</div>
</details>

<details>
<summary>updateAccountOrganization</summary>

<div>

Updates an account organization's details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `orgId` | <code>string</code> | Yes | UUID of the organization to update |
| `payload` | <code>OrgOptions</code> | Yes | Organization options to update |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Organization|error`

**Sample code:**

```ballerina
runzero:OrgOptions opts = {name: "Acme Corp Renamed"};
runzero:Organization org = check runzeroClient->updateAccountOrganization("a1b2c3d4-e5f6-7890-abcd-ef1234567890", opts);
```

**Sample response:**

```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "name": "Acme Corp Renamed",
  "updated_at": 1700700000
}
```

</div>
</details>

<details>
<summary>getAccountOrganizationExportTokens</summary>

<div>

Returns all active export tokens for an organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `orgId` | <code>string</code> | Yes | UUID of the organization |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `ExportToken[]|error`

**Sample code:**

```ballerina
runzero:ExportToken[] tokens = check runzeroClient->getAccountOrganizationExportTokens("a1b2c3d4-e5f6-7890-abcd-ef1234567890");
```

**Sample response:**

```json
[
  {
    "id": "tok-001",
    "token": "rzexport_abc123",
    "comment": "SIEM export token",
    "counter": 42,
    "last_used_at": 1700500000,
    "created_at": 1699000000
  }
]
```

</div>
</details>

<details>
<summary>createAccountOrganizationExportToken</summary>

<div>

Creates a new export token for an organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `orgId` | <code>string</code> | Yes | UUID of the organization |
| `payload` | <code>ExportTokenOptions</code> | Yes | Export token parameters |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `ExportToken|error`

**Sample code:**

```ballerina
runzero:ExportTokenOptions tokenOpts = {comment: "New SIEM token"};
runzero:ExportToken token = check runzeroClient->createAccountOrganizationExportToken("a1b2c3d4-e5f6-7890-abcd-ef1234567890", tokenOpts);
```

**Sample response:**

```json
{
  "id": "tok-002",
  "token": "rzexport_newtoken456",
  "comment": "New SIEM token",
  "created_at": 1700600000
}
```

</div>
</details>

<details>
<summary>getAccountOrganizationExportToken</summary>

<div>

Returns details of a specific export token for an organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `orgId` | <code>string</code> | Yes | UUID of the organization |
| `keyId` | <code>string</code> | Yes | UUID of the export token |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `ExportToken|error`

**Sample code:**

```ballerina
runzero:ExportToken token = check runzeroClient->getAccountOrganizationExportToken("a1b2c3d4-e5f6-7890-abcd-ef1234567890", "tok-001");
```

**Sample response:**

```json
{
  "id": "tok-001",
  "token": "rzexport_abc123",
  "comment": "SIEM export token",
  "counter": 42,
  "last_used_at": 1700500000,
  "created_at": 1699000000
}
```

</div>
</details>

<details>
<summary>deleteAccountOrganizationExportToken</summary>

<div>

Removes an export token from an organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `orgId` | <code>string</code> | Yes | UUID of the organization |
| `keyId` | <code>string</code> | Yes | UUID of the export token to remove |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check runzeroClient->deleteAccountOrganizationExportToken("a1b2c3d4-e5f6-7890-abcd-ef1234567890", "tok-001");
```

</div>
</details>

<details>
<summary>rotateAccountOrganizationExportToken</summary>

<div>

Rotates an organization export token and returns the updated token with a new secret.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `orgId` | <code>string</code> | Yes | UUID of the organization |
| `keyId` | <code>string</code> | Yes | UUID of the export token to rotate |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `ExportToken|error`

**Sample code:**

```ballerina
runzero:ExportToken token = check runzeroClient->rotateAccountOrganizationExportToken("a1b2c3d4-e5f6-7890-abcd-ef1234567890", "tok-001");
```

**Sample response:**

```json
{
  "id": "tok-001",
  "token": "rzexport_rotated789",
  "comment": "SIEM export token",
  "created_at": 1699000000,
  "updated_at": 1700700000
}
```

</div>
</details>

<details>
<summary>deleteAccountOrgExportTokenLegacy</summary>

<div>

> **Deprecated.** Use `deleteAccountOrganizationExportToken` instead.

Removes the legacy export token from an organization.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `orgId` | <code>string</code> | Yes | UUID of the organization |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check runzeroClient->deleteAccountOrgExportTokenLegacy("a1b2c3d4-e5f6-7890-abcd-ef1234567890");
```

</div>
</details>

<details>
<summary>rotateAccountOrgExportTokenLegacy</summary>

<div>

> **Deprecated.** Use `rotateAccountOrganizationExportToken` instead.

Rotates the legacy organization export token and returns the updated token.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `orgId` | <code>string</code> | Yes | UUID of the organization |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `ExportToken|error`

**Sample code:**

```ballerina
runzero:ExportToken token = check runzeroClient->rotateAccountOrgExportTokenLegacy("a1b2c3d4-e5f6-7890-abcd-ef1234567890");
```

**Sample response:**

```json
{
  "id": "legacy-tok-001",
  "token": "rzexport_legacy_rotated",
  "created_at": 1699000000,
  "updated_at": 1700700000
}
```

</div>
</details>

#### Account: License & Sites

<details>
<summary>getAccountLicense</summary>

<div>

Returns account license details including type, expiration, and asset limits.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `License|error`

**Sample code:**

```ballerina
runzero:License license = check runzeroClient->getAccountLicense();
```

**Sample response:**

```json
{
  "id": "lic-001",
  "license_type": "enterprise",
  "license_max_assets": 10000,
  "license_live_asset_count": 1250,
  "license_expiration": 1762000000,
  "name": "Acme Corp",
  "created_at": 1699000000
}
```

</div>
</details>

<details>
<summary>getAccountSites</summary>

<div>

Returns all sites across all organizations in the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | Optional search string for filtering results |

**Returns:** `Site[]|error`

**Sample code:**

```ballerina
runzero:Site[] sites = check runzeroClient->getAccountSites();
```

**Sample response:**

```json
[
  {
    "id": "d4e5f6a7-b8c9-0123-def0-234567890123",
    "name": "HQ Network",
    "scope": "10.0.0.0/8",
    "created_at": 1699000000
  }
]
```

</div>
</details>

#### Account: Credentials

<details>
<summary>getAccountCredentials</summary>

<div>

Returns all credentials in the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | Optional search string for filtering results |

**Returns:** `Credential[]|error`

**Sample code:**

```ballerina
runzero:Credential[] creds = check runzeroClient->getAccountCredentials();
```

**Sample response:**

```json
[
  {
    "id": "g8h9i0j1-k2l3-4567-8901-234567890123",
    "name": "SNMP Community String",
    "type": "snmpv2_community",
    "global": true,
    "created_at": 1699000000
  }
]
```

</div>
</details>

<details>
<summary>createAccountCredential</summary>

<div>

Creates a new credential in the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CredentialOptions</code> | Yes | Credential parameters |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Credential|error`

**Sample code:**

```ballerina
runzero:CredentialOptions credOpts = {
    name: "SNMP v2 Community",
    'type: "snmpv2_community",
    global: true,
    secret: {community: "public"}
};
runzero:Credential cred = check runzeroClient->createAccountCredential(credOpts);
```

**Sample response:**

```json
{
  "id": "h9i0j1k2-l3m4-5678-9012-345678901234",
  "name": "SNMP v2 Community",
  "type": "snmpv2_community",
  "global": true,
  "created_at": 1700600000
}
```

</div>
</details>

<details>
<summary>getAccountCredential</summary>

<div>

Returns details of a single credential by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `credentialId` | <code>string</code> | Yes | UUID of the credential to retrieve |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Credential|error`

**Sample code:**

```ballerina
runzero:Credential cred = check runzeroClient->getAccountCredential("g8h9i0j1-k2l3-4567-8901-234567890123");
```

**Sample response:**

```json
{
  "id": "g8h9i0j1-k2l3-4567-8901-234567890123",
  "name": "SNMP Community String",
  "type": "snmpv2_community",
  "global": true,
  "last_used_at": 1700500000,
  "created_at": 1699000000
}
```

</div>
</details>

<details>
<summary>removeAccountCredential</summary>

<div>

Removes a credential from the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `credentialId` | <code>string</code> | Yes | UUID of the credential to delete |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check runzeroClient->removeAccountCredential("g8h9i0j1-k2l3-4567-8901-234567890123");
```

</div>
</details>

#### Account: API Keys

<details>
<summary>getAccountKeys</summary>

<div>

Returns all active API keys in the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `APIKey[]|error`

**Sample code:**

```ballerina
runzero:APIKey[] keys = check runzeroClient->getAccountKeys();
```

**Sample response:**

```json
[
  {
    "id": "i0j1k2l3-m4n5-6789-0123-456789012345",
    "comment": "CI/CD pipeline key",
    "type": "account",
    "created_at": 1699000000,
    "last_used_at": 1700500000
  }
]
```

</div>
</details>

<details>
<summary>createAccountKey</summary>

<div>

Creates a new API key in the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>APIKeyOptions</code> | Yes | Key parameters |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `APIKey|error`

**Sample code:**

```ballerina
runzero:APIKeyOptions keyOpts = {comment: "Automation key", organizationId: "a1b2c3d4-e5f6-7890-abcd-ef1234567890"};
runzero:APIKey key = check runzeroClient->createAccountKey(keyOpts);
```

**Sample response:**

```json
{
  "id": "j1k2l3m4-n5o6-7890-1234-567890123456",
  "token": "rzk_new_account_key",
  "comment": "Automation key",
  "type": "account",
  "created_at": 1700600000
}
```

</div>
</details>

<details>
<summary>getAccountKey</summary>

<div>

Returns details of a single account API key by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `keyId` | <code>string</code> | Yes | UUID of the key to retrieve |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `APIKey|error`

**Sample code:**

```ballerina
runzero:APIKey key = check runzeroClient->getAccountKey("i0j1k2l3-m4n5-6789-0123-456789012345");
```

**Sample response:**

```json
{
  "id": "i0j1k2l3-m4n5-6789-0123-456789012345",
  "comment": "CI/CD pipeline key",
  "type": "account",
  "counter": 128,
  "last_used_at": 1700500000,
  "created_at": 1699000000
}
```

</div>
</details>

<details>
<summary>removeAccountKey</summary>

<div>

Removes an account API key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `keyId` | <code>string</code> | Yes | UUID of the key to remove |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check runzeroClient->removeAccountKey("i0j1k2l3-m4n5-6789-0123-456789012345");
```

</div>
</details>

<details>
<summary>rotateAccountKey</summary>

<div>

Rotates an account API key secret and returns the updated key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `keyId` | <code>string</code> | Yes | UUID of the key to rotate |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `APIKey|error`

**Sample code:**

```ballerina
runzero:APIKey key = check runzeroClient->rotateAccountKey("i0j1k2l3-m4n5-6789-0123-456789012345");
```

**Sample response:**

```json
{
  "id": "i0j1k2l3-m4n5-6789-0123-456789012345",
  "token": "rzk_rotated_account_key",
  "comment": "CI/CD pipeline key",
  "created_at": 1699000000,
  "updated_at": 1700700000
}
```

</div>
</details>

#### Account: Events

<details>
<summary>exportEventsJSON</summary>

<div>

Exports the system event log as JSON. Supports optional pagination via `page_size`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | Optional search string for filtering results |
| `fields` | <code>string</code> | No | Optional comma-separated list of fields to export |
| `startKey` | <code>string</code> | No | Pagination cursor from the previous response's `next_key` |
| `pageSize` | <code>int</code> | No | Number of results per page |

**Returns:** `ExportEventsResponse|error`

**Sample code:**

```ballerina
runzero:ExportEventsResponse response = check runzeroClient->exportEventsJSON(search = "action:scan.created");
```

**Sample response:**

```json
[
  {
    "id": "k2l3m4n5-o6p7-8901-2345-678901234567",
    "action": "scan.created",
    "source_type": "user",
    "source_name": "admin@example.com",
    "target_type": "task",
    "target_name": "Weekly scan",
    "created_at": 1700600000,
    "success": true
  }
]
```

</div>
</details>

<details>
<summary>exportEventsJSONL</summary>

<div>

Exports the system event log as JSON line-delimited.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | Optional search string for filtering results |
| `fields` | <code>string</code> | No | Optional comma-separated list of fields to export |
| `startKey` | <code>string</code> | No | Pagination cursor from the previous response's `next_key` |
| `pageSize` | <code>int</code> | No | Number of results per page |

**Returns:** `Event[]|error`

**Sample code:**

```ballerina
runzero:Event[] events = check runzeroClient->exportEventsJSONL();
```

**Sample response:**

```json
[
  {
    "id": "k2l3m4n5-o6p7-8901-2345-678901234567",
    "action": "scan.created",
    "source_name": "admin@example.com",
    "created_at": 1700600000,
    "success": true
  }
]
```

</div>
</details>

#### Account: Tasks & Scan Templates

<details>
<summary>getAccountTasks</summary>

<div>

Returns all task details across all organizations (up to 1000).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | Optional search string for filtering results |
| `status` | <code>string</code> | No | Optional status string for filtering results |

**Returns:** `Task[]|error`

**Sample code:**

```ballerina
runzero:Task[] tasks = check runzeroClient->getAccountTasks(status = "active");
```

**Sample response:**

```json
[
  {
    "id": "d0e1f2a3-b4c5-6789-3456-890123456789",
    "name": "Weekly scan",
    "type": "scan",
    "status": "active",
    "organization_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "created_at": 1700600000
  }
]
```

</div>
</details>

<details>
<summary>getAccountScanTemplates</summary>

<div>

Returns all scan templates across all organizations (up to 1000).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | Optional search string for filtering results |

**Returns:** `ScanTemplate[]|error`

**Sample code:**

```ballerina
runzero:ScanTemplate[] templates = check runzeroClient->getAccountScanTemplates();
```

**Sample response:**

```json
[
  {
    "id": "l3m4n5o6-p7q8-9012-3456-789012345678",
    "name": "Full Network Scan",
    "type": "scan",
    "global": false,
    "organization_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "created_at": 1699000000
  }
]
```

</div>
</details>

<details>
<summary>getAccountScanTemplate</summary>

<div>

Returns details of a single scan template by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `scanTemplateId` | <code>string</code> | Yes | UUID of the scan template to retrieve |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `ScanTemplate|error`

**Sample code:**

```ballerina
runzero:ScanTemplate template = check runzeroClient->getAccountScanTemplate("l3m4n5o6-p7q8-9012-3456-789012345678");
```

**Sample response:**

```json
{
  "id": "l3m4n5o6-p7q8-9012-3456-789012345678",
  "name": "Full Network Scan",
  "type": "scan",
  "global": false,
  "params": {"targets": "10.0.0.0/8", "scan-name": "Full Network Scan"},
  "organization_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "created_at": 1699000000
}
```

</div>
</details>

<details>
<summary>updateAccountScanTemplate</summary>

<div>

Updates an existing scan template's settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ScanTemplate</code> | Yes | Scan template identifier and updated settings |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `ScanTemplate|error`

**Sample code:**

```ballerina
runzero:ScanTemplate template = {
    id: "l3m4n5o6-p7q8-9012-3456-789012345678",
    name: "Full Network Scan Updated",
    global: false,
    acl: {},
    organizationId: "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
};
runzero:ScanTemplate updated = check runzeroClient->updateAccountScanTemplate(template);
```

**Sample response:**

```json
{
  "id": "l3m4n5o6-p7q8-9012-3456-789012345678",
  "name": "Full Network Scan Updated",
  "updated_at": 1700700000
}
```

</div>
</details>

<details>
<summary>createAccountScanTemplate</summary>

<div>

Creates a new scan template in the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ScanTemplateOptions</code> | Yes | Scan template name, description, and scan settings |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `ScanTemplate|error`

**Sample code:**

```ballerina
runzero:ScanTemplateOptions templateOpts = {name: "Quick Scan", description: "Fast scan of critical ranges"};
runzero:ScanTemplate template = check runzeroClient->createAccountScanTemplate(templateOpts);
```

**Sample response:**

```json
{
  "id": "m4n5o6p7-q8r9-0123-4567-890123456789",
  "name": "Quick Scan",
  "description": "Fast scan of critical ranges",
  "type": "scan",
  "global": false,
  "created_at": 1700600000
}
```

</div>
</details>

<details>
<summary>removeAccountScanTemplate</summary>

<div>

Removes a scan template from the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `scanTemplateId` | <code>string</code> | Yes | UUID of the scan template to remove |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `ScanTemplate|error`

**Sample code:**

```ballerina
runzero:ScanTemplate removed = check runzeroClient->removeAccountScanTemplate("l3m4n5o6-p7q8-9012-3456-789012345678");
```

**Sample response:**

```json
{
  "id": "l3m4n5o6-p7q8-9012-3456-789012345678",
  "name": "Full Network Scan",
  "status": "deleted"
}
```

</div>
</details>

#### Account: Agents

<details>
<summary>getAccountAgents</summary>

<div>

Returns all agents (explorers) across all organizations in the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |
| `search` | <code>string</code> | No | Optional search string for filtering results |

**Returns:** `Agent[]|error`

**Sample code:**

```ballerina
runzero:Agent[] agents = check runzeroClient->getAccountAgents();
```

**Sample response:**

```json
[
  {
    "id": "c3d4e5f6-a7b8-9012-cdef-123456789012",
    "name": "explorer-prod-01",
    "version": "5.0.0",
    "connected": true,
    "organization_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
  }
]
```

</div>
</details>

#### Account: Users

<details>
<summary>getAccountUsers</summary>

<div>

Returns all users in the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `User[]|error`

**Sample code:**

```ballerina
runzero:User[] users = check runzeroClient->getAccountUsers();
```

**Sample response:**

```json
[
  {
    "id": "n5o6p7q8-r9s0-1234-5678-901234567890",
    "email": "admin@example.com",
    "first_name": "Alice",
    "last_name": "Smith",
    "client_admin": true,
    "mfa_enabled": true,
    "created_at": 1699000000
  }
]
```

</div>
</details>

<details>
<summary>createAccountUser</summary>

<div>

Creates a new user account without sending an invite email.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UserOptions</code> | Yes | User parameters |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `User|error`

**Sample code:**

```ballerina
runzero:UserOptions userOpts = {email: "bob@example.com", firstName: "Bob", lastName: "Jones", clientAdmin: false};
runzero:User user = check runzeroClient->createAccountUser(userOpts);
```

**Sample response:**

```json
{
  "id": "o6p7q8r9-s0t1-2345-6789-012345678901",
  "email": "bob@example.com",
  "first_name": "Bob",
  "last_name": "Jones",
  "client_admin": false,
  "created_at": 1700600000
}
```

</div>
</details>

<details>
<summary>createAccountUserInvite</summary>

<div>

Creates a new user account and sends an email invitation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UserInviteOptions</code> | Yes | User invite parameters |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `User|error`

**Sample code:**

```ballerina
runzero:UserInviteOptions inviteOpts = {
    email: "carol@example.com",
    firstName: "Carol",
    lastName: "White",
    subject: "Welcome to runZero",
    message: "You have been invited to join our runZero account."
};
runzero:User user = check runzeroClient->createAccountUserInvite(inviteOpts);
```

**Sample response:**

```json
{
  "id": "p7q8r9s0-t1u2-3456-7890-123456789012",
  "email": "carol@example.com",
  "first_name": "Carol",
  "last_name": "White",
  "client_admin": false,
  "created_at": 1700600000
}
```

</div>
</details>

<details>
<summary>getAccountUser</summary>

<div>

Returns details of a single user by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | UUID of the user to retrieve |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `User|error`

**Sample code:**

```ballerina
runzero:User user = check runzeroClient->getAccountUser("n5o6p7q8-r9s0-1234-5678-901234567890");
```

**Sample response:**

```json
{
  "id": "n5o6p7q8-r9s0-1234-5678-901234567890",
  "email": "admin@example.com",
  "first_name": "Alice",
  "last_name": "Smith",
  "client_admin": true,
  "mfa_enabled": true,
  "last_login_at": 1700500000,
  "created_at": 1699000000
}
```

</div>
</details>

<details>
<summary>removeAccountUser</summary>

<div>

Removes a user from the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | UUID of the user to delete |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check runzeroClient->removeAccountUser("n5o6p7q8-r9s0-1234-5678-901234567890");
```

</div>
</details>

<details>
<summary>updateAccountUser</summary>

<div>

Updates a user's details such as name, email, role, or admin status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | UUID of the user to update |
| `payload` | <code>UserOptions</code> | Yes | User parameters to update |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `User|error`

**Sample code:**

```ballerina
runzero:UserOptions userOpts = {firstName: "Alice", lastName: "Johnson", clientAdmin: true};
runzero:User user = check runzeroClient->updateAccountUser("n5o6p7q8-r9s0-1234-5678-901234567890", userOpts);
```

**Sample response:**

```json
{
  "id": "n5o6p7q8-r9s0-1234-5678-901234567890",
  "email": "admin@example.com",
  "first_name": "Alice",
  "last_name": "Johnson",
  "client_admin": true,
  "updated_at": 1700700000
}
```

</div>
</details>

<details>
<summary>resetAccountUserMFA</summary>

<div>

Resets all MFA tokens for a user, requiring them to re-enroll.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | UUID of the user |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `User|error`

**Sample code:**

```ballerina
runzero:User user = check runzeroClient->resetAccountUserMFA("n5o6p7q8-r9s0-1234-5678-901234567890");
```

**Sample response:**

```json
{
  "id": "n5o6p7q8-r9s0-1234-5678-901234567890",
  "email": "admin@example.com",
  "mfa_enabled": false,
  "updated_at": 1700700000
}
```

</div>
</details>

<details>
<summary>resetAccountUserLockout</summary>

<div>

Resets the lockout status for a user, restoring their ability to log in.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | UUID of the user |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `User|error`

**Sample code:**

```ballerina
runzero:User user = check runzeroClient->resetAccountUserLockout("n5o6p7q8-r9s0-1234-5678-901234567890");
```

**Sample response:**

```json
{
  "id": "n5o6p7q8-r9s0-1234-5678-901234567890",
  "email": "admin@example.com",
  "login_failures": 0,
  "updated_at": 1700700000
}
```

</div>
</details>

<details>
<summary>resetAccountUserPassword</summary>

<div>

Sends the user a password reset email.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `userId` | <code>string</code> | Yes | UUID of the user |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `User|error`

**Sample code:**

```ballerina
runzero:User user = check runzeroClient->resetAccountUserPassword("n5o6p7q8-r9s0-1234-5678-901234567890");
```

**Sample response:**

```json
{
  "id": "n5o6p7q8-r9s0-1234-5678-901234567890",
  "email": "admin@example.com",
  "updated_at": 1700700000
}
```

</div>
</details>

#### Account: Groups

<details>
<summary>getAccountGroups</summary>

<div>

Returns all groups in the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Group|error`

**Sample code:**

```ballerina
runzero:Group groups = check runzeroClient->getAccountGroups();
```

**Sample response:**

```json
{
  "id": "q8r9s0t1-u2v3-4567-8901-234567890123",
  "name": "Security Team",
  "description": "Security operations team",
  "user_count": 8,
  "created_at": 1699000000
}
```

</div>
</details>

<details>
<summary>createAccountGroup</summary>

<div>

Creates a new group in the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>GroupPost</code> | Yes | Group name, description, and organization permissions |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Group|error`

**Sample code:**

```ballerina
runzero:GroupPost groupOpts = {name: "Network Ops", description: "Network operations team"};
runzero:Group group = check runzeroClient->createAccountGroup(groupOpts);
```

**Sample response:**

```json
{
  "id": "r9s0t1u2-v3w4-5678-9012-345678901234",
  "name": "Network Ops",
  "description": "Network operations team",
  "user_count": 0,
  "created_at": 1700600000
}
```

</div>
</details>

<details>
<summary>updateAccountGroup</summary>

<div>

Updates an existing group's name, description, or permissions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>GroupPut</code> | Yes | Group identifier and updated name, description, or permissions |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Group|error`

**Sample code:**

```ballerina
runzero:GroupPut groupOpts = {id: "q8r9s0t1-u2v3-4567-8901-234567890123", name: "Security Operations"};
runzero:Group group = check runzeroClient->updateAccountGroup(groupOpts);
```

**Sample response:**

```json
{
  "id": "q8r9s0t1-u2v3-4567-8901-234567890123",
  "name": "Security Operations",
  "description": "Security operations team",
  "user_count": 8,
  "updated_at": 1700700000
}
```

</div>
</details>

<details>
<summary>getAccountGroup</summary>

<div>

Returns details of a single group by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupId` | <code>string</code> | Yes | UUID of the group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `Group|error`

**Sample code:**

```ballerina
runzero:Group group = check runzeroClient->getAccountGroup("q8r9s0t1-u2v3-4567-8901-234567890123");
```

**Sample response:**

```json
{
  "id": "q8r9s0t1-u2v3-4567-8901-234567890123",
  "name": "Security Team",
  "description": "Security operations team",
  "user_count": 8,
  "role_summary": "admin",
  "created_at": 1699000000
}
```

</div>
</details>

<details>
<summary>removeAccountGroup</summary>

<div>

Removes a group from the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupId` | <code>string</code> | Yes | UUID of the group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check runzeroClient->removeAccountGroup("q8r9s0t1-u2v3-4567-8901-234567890123");
```

</div>
</details>

#### Account: SSO Group Mappings

<details>
<summary>getAccountGroupMappings</summary>

<div>

Returns all SSO group mappings in the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GroupMapping|error`

**Sample code:**

```ballerina
runzero:GroupMapping mappings = check runzeroClient->getAccountGroupMappings();
```

**Sample response:**

```json
{
  "id": "s0t1u2v3-w4x5-6789-0123-456789012345",
  "sso_attribute": "groups",
  "sso_value": "security-team",
  "group_id": "q8r9s0t1-u2v3-4567-8901-234567890123",
  "group_name": "Security Team",
  "created_at": 1699000000
}
```

</div>
</details>

<details>
<summary>createAccountGroupMapping</summary>

<div>

Creates a new SSO group mapping that links an SSO attribute value to a runZero group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>GroupMapping</code> | Yes | SSO group attribute and the group to map it to |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GroupMapping|error`

**Sample code:**

```ballerina
runzero:GroupMapping mapping = {
    id: "",
    ssoAttribute: "groups",
    ssoValue: "network-ops",
    groupId: "r9s0t1u2-v3w4-5678-9012-345678901234"
};
runzero:GroupMapping created = check runzeroClient->createAccountGroupMapping(mapping);
```

**Sample response:**

```json
{
  "id": "t1u2v3w4-x5y6-7890-1234-567890123456",
  "sso_attribute": "groups",
  "sso_value": "network-ops",
  "group_id": "r9s0t1u2-v3w4-5678-9012-345678901234",
  "group_name": "Network Ops",
  "created_at": 1700600000
}
```

</div>
</details>

<details>
<summary>updateAccountGroupMapping</summary>

<div>

Updates an existing SSO group mapping.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>GroupMapping</code> | Yes | SSO group mapping identifier and updated mapping details |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GroupMapping|error`

**Sample code:**

```ballerina
runzero:GroupMapping mapping = {
    id: "s0t1u2v3-w4x5-6789-0123-456789012345",
    ssoAttribute: "groups",
    ssoValue: "security-operations",
    groupId: "q8r9s0t1-u2v3-4567-8901-234567890123"
};
runzero:GroupMapping updated = check runzeroClient->updateAccountGroupMapping(mapping);
```

**Sample response:**

```json
{
  "id": "s0t1u2v3-w4x5-6789-0123-456789012345",
  "sso_attribute": "groups",
  "sso_value": "security-operations",
  "group_id": "q8r9s0t1-u2v3-4567-8901-234567890123",
  "updated_at": 1700700000
}
```

</div>
</details>

<details>
<summary>getAccountGroupMapping</summary>

<div>

Returns details of a single SSO group mapping by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupMappingId` | <code>string</code> | Yes | UUID of the SSO group mapping |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `GroupMapping|error`

**Sample code:**

```ballerina
runzero:GroupMapping mapping = check runzeroClient->getAccountGroupMapping("s0t1u2v3-w4x5-6789-0123-456789012345");
```

**Sample response:**

```json
{
  "id": "s0t1u2v3-w4x5-6789-0123-456789012345",
  "sso_attribute": "groups",
  "sso_value": "security-team",
  "group_id": "q8r9s0t1-u2v3-4567-8901-234567890123",
  "group_name": "Security Team",
  "created_at": 1699000000
}
```

</div>
</details>

<details>
<summary>removeAccountGroupMapping</summary>

<div>

Removes an SSO group mapping.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupMappingId` | <code>string</code> | Yes | UUID of the SSO group mapping |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `error?`

**Sample code:**

```ballerina
check runzeroClient->removeAccountGroupMapping("s0t1u2v3-w4x5-6789-0123-456789012345");
```

</div>
</details>

#### Account: Asset Ownership Types

<details>
<summary>getAccountAssetOwnershipTypes</summary>

<div>

Returns all asset ownership types defined in the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `AssetOwnershipType[]|error`

**Sample code:**

```ballerina
runzero:AssetOwnershipType[] types = check runzeroClient->getAccountAssetOwnershipTypes();
```

**Sample response:**

```json
[
  {
    "id": "u2v3w4x5-y6z7-8901-2345-678901234567",
    "name": "Primary Owner",
    "order": 1,
    "hidden": false
  }
]
```

</div>
</details>

<details>
<summary>createAccountAssetOwnershipTypes</summary>

<div>

Creates new asset ownership types in bulk.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AssetOwnershipTypePost[]</code> | Yes | Array of asset ownership types to create |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `AssetOwnershipType[]|error`

**Sample code:**

```ballerina
runzero:AssetOwnershipTypePost[] newTypes = [{name: "Secondary Owner", 'order: 2}];
runzero:AssetOwnershipType[] types = check runzeroClient->createAccountAssetOwnershipTypes(newTypes);
```

**Sample response:**

```json
[
  {
    "id": "v3w4x5y6-z7a8-9012-3456-789012345678",
    "name": "Secondary Owner",
    "order": 2,
    "hidden": false
  }
]
```

</div>
</details>

<details>
<summary>updateAccountAssetOwnershipTypes</summary>

<div>

Replaces all asset ownership types in bulk.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>AssetOwnershipType[]</code> | Yes | Array of asset ownership types |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `AssetOwnershipType[]|error`

**Sample code:**

```ballerina
runzero:AssetOwnershipType[] types = [
    {id: "u2v3w4x5-y6z7-8901-2345-678901234567", name: "Primary Owner", 'order: 1}
];
runzero:AssetOwnershipType[] updated = check runzeroClient->updateAccountAssetOwnershipTypes(types);
```

**Sample response:**

```json
[
  {
    "id": "u2v3w4x5-y6z7-8901-2345-678901234567",
    "name": "Primary Owner",
    "order": 1,
    "hidden": false
  }
]
```

</div>
</details>

<details>
<summary>deleteAccountAssetOwnershipTypes</summary>

<div>

Deletes multiple asset ownership types by their IDs.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>string[]</code> | Yes | Array of ownership type IDs to delete |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `AssetOwnershipType[]|error`

**Sample code:**

```ballerina
runzero:AssetOwnershipType[] remaining = check runzeroClient->deleteAccountAssetOwnershipTypes(["u2v3w4x5-y6z7-8901-2345-678901234567"]);
```

**Sample response:**

```json
[
  {
    "id": "v3w4x5y6-z7a8-9012-3456-789012345678",
    "name": "Secondary Owner",
    "order": 2
  }
]
```

</div>
</details>

<details>
<summary>deleteAccountAssetOwnershipType</summary>

<div>

Deletes a single asset ownership type by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `ownershipTypeId` | <code>string</code> | Yes | UUID of the asset ownership type |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `AssetOwnershipType[]|error`

**Sample code:**

```ballerina
runzero:AssetOwnershipType[] remaining = check runzeroClient->deleteAccountAssetOwnershipType("u2v3w4x5-y6z7-8901-2345-678901234567");
```

**Sample response:**

```json
[
  {
    "id": "v3w4x5y6-z7a8-9012-3456-789012345678",
    "name": "Secondary Owner",
    "order": 2
  }
]
```

</div>
</details>

<details>
<summary>updateAccountAssetOwnershipType</summary>

<div>

Updates a single asset ownership type.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `ownershipTypeId` | <code>string</code> | Yes | UUID of the asset ownership type |
| `payload` | <code>AssetOwnershipTypePost</code> | Yes | Updated reference, display, and ownership type fields |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `AssetOwnershipType|error`

**Sample code:**

```ballerina
runzero:AssetOwnershipTypePost update = {name: "Primary Custodian", 'order: 1};
runzero:AssetOwnershipType updated = check runzeroClient->updateAccountAssetOwnershipType("u2v3w4x5-y6z7-8901-2345-678901234567", update);
```

**Sample response:**

```json
{
  "id": "u2v3w4x5-y6z7-8901-2345-678901234567",
  "name": "Primary Custodian",
  "order": 1,
  "hidden": false
}
```

</div>
</details>

#### Account: Custom Integrations

<details>
<summary>getAccountCustomIntegrations</summary>

<div>

Returns all custom integrations registered at the account level.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `CustomIntegration|error`

**Sample code:**

```ballerina
runzero:CustomIntegration integrations = check runzeroClient->getAccountCustomIntegrations();
```

**Sample response:**

```json
{
  "id": "w4x5y6z7-a8b9-0123-4567-890123456789",
  "name": "my-cmdb",
  "description": "CMDB integration",
  "created_at": "2024-11-01T00:00:00Z",
  "updated_at": "2024-11-01T00:00:00Z"
}
```

</div>
</details>

<details>
<summary>createAccountCustomIntegration</summary>

<div>

Creates a new custom integration at the account level.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>NewCustomIntegration</code> | Yes | The description of the custom integration |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `CustomIntegration|error`

**Sample code:**

```ballerina
runzero:NewCustomIntegration newIntegration = {name: "new-cmdb", description: "New CMDB integration"};
runzero:CustomIntegration integration = check runzeroClient->createAccountCustomIntegration(newIntegration);
```

**Sample response:**

```json
{
  "id": "x5y6z7a8-b9c0-1234-5678-901234567890",
  "name": "new-cmdb",
  "description": "New CMDB integration",
  "created_at": "2024-11-15T10:00:00Z",
  "updated_at": "2024-11-15T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>getAccountCustomIntegration</summary>

<div>

Returns details of a single account custom integration by ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customIntegrationId` | <code>string</code> | Yes | UUID of the custom integration |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `CustomIntegration|error`

**Sample code:**

```ballerina
runzero:CustomIntegration integration = check runzeroClient->getAccountCustomIntegration("w4x5y6z7-a8b9-0123-4567-890123456789");
```

**Sample response:**

```json
{
  "id": "w4x5y6z7-a8b9-0123-4567-890123456789",
  "name": "my-cmdb",
  "description": "CMDB integration",
  "created_at": "2024-11-01T00:00:00Z",
  "updated_at": "2024-11-01T00:00:00Z"
}
```

</div>
</details>

<details>
<summary>createAccountCustomIntegrationAndID</summary>

<div>

Replaces (or creates) a custom integration at a specified ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customIntegrationId` | <code>string</code> | Yes | UUID of the custom integration |
| `payload` | <code>NewCustomIntegration</code> | Yes | Single custom integration definition |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `CustomIntegration|error`

**Sample code:**

```ballerina
runzero:NewCustomIntegration newIntegration = {name: "my-cmdb", description: "Updated CMDB integration"};
runzero:CustomIntegration integration = check runzeroClient->createAccountCustomIntegrationAndID("w4x5y6z7-a8b9-0123-4567-890123456789", newIntegration);
```

**Sample response:**

```json
{
  "id": "w4x5y6z7-a8b9-0123-4567-890123456789",
  "name": "my-cmdb",
  "description": "Updated CMDB integration",
  "updated_at": "2024-11-15T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>deleteAccountCustomIntegration</summary>

<div>

Deletes a custom integration from the account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customIntegrationId` | <code>string</code> | Yes | UUID of the custom integration |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `CustomIntegration|error`

**Sample code:**

```ballerina
runzero:CustomIntegration deleted = check runzeroClient->deleteAccountCustomIntegration("w4x5y6z7-a8b9-0123-4567-890123456789");
```

**Sample response:**

```json
{
  "id": "w4x5y6z7-a8b9-0123-4567-890123456789",
  "name": "my-cmdb",
  "description": "CMDB integration"
}
```

</div>
</details>

<details>
<summary>updateAccountCustomIntegration</summary>

<div>

Updates a single custom integration's name, description, or icon.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customIntegrationId` | <code>string</code> | Yes | UUID of the custom integration |
| `payload` | <code>BaseCustomIntegration</code> | Yes | Updated custom integration name, description, and icon |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `CustomIntegration|error`

**Sample code:**

```ballerina
runzero:BaseCustomIntegration update = {name: "my-cmdb", description: "Updated CMDB integration v2"};
runzero:CustomIntegration integration = check runzeroClient->updateAccountCustomIntegration("w4x5y6z7-a8b9-0123-4567-890123456789", update);
```

**Sample response:**

```json
{
  "id": "w4x5y6z7-a8b9-0123-4567-890123456789",
  "name": "my-cmdb",
  "description": "Updated CMDB integration v2",
  "updated_at": "2024-11-15T12:00:00Z"
}
```

</div>
</details>

#### Account: API Token

<details>
<summary>getAPIToken</summary>

<div>

Generates an OAuth2 access token using an API client ID and secret.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ClientIDForm</code> | Yes | Client ID and secret |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `AccessToken|error`

**Sample code:**

```ballerina
runzero:ClientIDForm form = {clientId: "<CLIENT_ID>", clientSecret: "<CLIENT_SECRET>", grantType: "client_credentials"};
runzero:AccessToken token = check runzeroClient->getAPIToken(form);
```

**Sample response:**

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

</div>
</details>

<details>
<summary>rotateAPIToken</summary>

<div>

Rotates the API client secret and returns updated client details with the new secret.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>ClientIDForm</code> | Yes | Client ID and current secret |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional request headers |

**Returns:** `APIClient|error`

**Sample code:**

```ballerina
runzero:ClientIDForm form = {clientId: "<CLIENT_ID>", clientSecret: "<CLIENT_SECRET>", grantType: "client_credentials"};
runzero:APIClient apiClient = check runzeroClient->rotateAPIToken(form);
```

**Sample response:**

```json
{
  "api_client_id": "<CLIENT_ID>",
  "api_client_secret": "new_rotated_secret_value"
}
```

</div>
</details>