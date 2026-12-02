---
title: Actions
---

# Actions

The Bitbucket connector exposes the following clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Manage Bitbucket Cloud repositories, branches and tags, commits, pull requests, pipelines, snippets, projects, workspaces and permissions through the Bitbucket Cloud REST API 2.0. |

---

## Client

The `Client` connects to the Bitbucket Cloud REST API 2.0 (`https://api.bitbucket.org/2.0`). It exposes 294 operations.

### Configuration

**ApiKeysConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `authorization` | <code>string</code> | Required | API Keys can be used as Basic HTTP Authentication credentials and provide a substitute for the account's actual username and password. API Keys are only available to team accounts and there is only 1 key per account. API Keys do not support scopes and have therefore access to all contents of the account. |

**OAuth2RefreshTokenGrantConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `refreshUrl` | <code>string</code> | <code>"https://bitbucket.org/site/oauth2/access_token"</code> | Refresh URL |

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:BearerTokenConfig&#124;OAuth2RefreshTokenGrantConfig&#124;http:CredentialsConfig&#124;ApiKeysConfig</code> | Required | Provides Auth configurations needed when communicating with a remote HTTP endpoint. |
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
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality which provided by the constraint package. Enabled by default |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding on the client side. When enabled, `nil` values are treated as optional, and absent fields are handled as `nilable` types. Enabled by default. |

### Initializing the client

```ballerina
import ballerinax/bitbucket;

configurable string accessToken = ?;

final bitbucket:Client bitbucketClient = check new ({
    auth: {token: accessToken}
});
```

### Operations

#### Addon

<details>
<summary>updateInstalledApp</summary>

Update an installed app.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->updateInstalledApp();
```

</details>

<details>
<summary>deleteApp</summary>

Delete an app.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteApp();
```

</details>

<details>
<summary>getClientKeyConnectAddon</summary>

Get the client key of a Connect addon.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `addonKey` | <code>string</code> | Yes | The Connect addon key as defined in an application descriptor. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->getClientKeyConnectAddon("string");
```

</details>

#### Hook events

<details>
<summary>getWebhookResource</summary>

Get a webhook resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SubjectTypes|error`

**Sample code:**

```ballerina
bitbucket:SubjectTypes result = check bitbucketClient->getWebhookResource();
```

**Sample response:**

```json
{}
```

</details>

<details>
<summary>listSubscribableWebhookTypes</summary>

List subscribable webhook types.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `subjectType` | <code>"repository"&#124;"workspace"</code> | Yes | A resource or subject type. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedHookEvents|error`

**Sample code:**

```ballerina
bitbucket:PaginatedHookEvents result = check bitbucketClient->listSubscribableWebhookTypes("repository");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "description": "Sample description",
      "label": "string",
      "event": "issue:comment_created"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

#### Repositories

<details>
<summary>listRepositoriesInWorkspace</summary>

List repositories in a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `q` | <code>string</code> | No | Query string to narrow down the response as per [filtering and sorting](/cloud/bitbucket/rest/intro/#filtering). |
| `role` | <code>"admin"&#124;"contributor"&#124;"member"&#124;"owner"</code> | No | Filters the result based on the authenticated user's role on each repository. * **member**: returns repositories to which the user has explicit read access * **contributor**: returns repositories to which the user has explicit write access * **admin**: returns repositories to which the user has explicit administrator access * **owner**: returns all repositories owned by the current user. |
| `sort` | <code>string</code> | No | Field by which the results should be sorted as per [filtering and sorting](/cloud/bitbucket/rest/intro/#filtering). |

**Returns:** `PaginatedRepositories|error`

**Sample code:**

```ballerina
bitbucket:PaginatedRepositories result = check bitbucketClient->listRepositoriesInWorkspace("string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "full_name": "Sample name"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>getRepository</summary>

Get a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Repository|error`

**Sample code:**

```ballerina
bitbucket:Repository result = check bitbucketClient->getRepository("string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "full_name": "Sample name",
  "is_private": false,
  "parent": {
    "type": "string",
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "full_name": "Sample name"
  },
  "scm": "git"
}
```

</details>

<details>
<summary>updateRepository</summary>

Update a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `payload` | <code>Repository</code> | Yes | The repository that is to be updated. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Repository|error`

**Sample code:**

```ballerina
bitbucket:Repository result = check bitbucketClient->updateRepository("string", "string", {
    'type: "string",
    uuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    full_name: "Sample name",
    is_private: false
});
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "full_name": "Sample name",
  "is_private": false,
  "parent": {
    "type": "string",
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "full_name": "Sample name"
  },
  "scm": "git"
}
```

</details>

<details>
<summary>createRepository</summary>

Create a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `payload` | <code>Repository</code> | Yes | The repository that is to be created. Note that most object elements are optional. Elements "owner" and "full_name" are ignored as the URL implies them. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Repository|error`

**Sample code:**

```ballerina
bitbucket:Repository result = check bitbucketClient->createRepository("string", "string", {
    'type: "string",
    uuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    full_name: "Sample name",
    is_private: false
});
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "full_name": "Sample name",
  "is_private": false,
  "parent": {
    "type": "string",
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "full_name": "Sample name"
  },
  "scm": "git"
}
```

</details>

<details>
<summary>deleteRepository</summary>

Delete a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `redirect_to` | <code>string</code> | No | If a repository has been moved to a new location, use this parameter to show users a friendly message in the Bitbucket UI that the repository has moved to a new location. However, a GET to this endpoint will still return a 404. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteRepository("string", "string");
```

</details>

#### Branches and restrictions

<details>
<summary>listBranchRestrictions</summary>

List branch restrictions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `kind` | <code>string</code> | No | Branch restrictions of this type. |
| `pattern` | <code>string</code> | No | Branch restrictions applied to branches of this pattern. |

**Returns:** `PaginatedBranchRestrictions|error`

**Sample code:**

```ballerina
bitbucket:PaginatedBranchRestrictions result = check bitbucketClient->listBranchRestrictions("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "kind": "push",
      "branch_match_kind": "branching_model",
      "pattern": "string"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>createBranchRestrictionRule</summary>

Create a branch restriction rule.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `payload` | <code>BranchRestriction</code> | Yes | The new rule. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BranchRestriction|error`

**Sample code:**

```ballerina
bitbucket:BranchRestriction result = check bitbucketClient->createBranchRestrictionRule("string", "string", {
    'type: "string",
    kind: "push",
    branch_match_kind: "branching_model",
    pattern: "string"
});
```

**Sample response:**

```json
{
  "type": "string",
  "kind": "push",
  "branch_match_kind": "branching_model",
  "pattern": "string",
  "id": 1,
  "branch_type": "feature"
}
```

</details>

<details>
<summary>getBranchRestrictionRule</summary>

Get a branch restriction rule.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The restriction rule's id. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BranchRestriction|error`

**Sample code:**

```ballerina
bitbucket:BranchRestriction result = check bitbucketClient->getBranchRestrictionRule("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "kind": "push",
  "branch_match_kind": "branching_model",
  "pattern": "string",
  "id": 1,
  "branch_type": "feature"
}
```

</details>

<details>
<summary>updateBranchRestrictionRule</summary>

Update a branch restriction rule.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The restriction rule's id. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `payload` | <code>BranchRestriction</code> | Yes | The new version of the existing rule. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BranchRestriction|error`

**Sample code:**

```ballerina
bitbucket:BranchRestriction result = check bitbucketClient->updateBranchRestrictionRule("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", "string", {
    'type: "string",
    kind: "push",
    branch_match_kind: "branching_model",
    pattern: "string"
});
```

**Sample response:**

```json
{
  "type": "string",
  "kind": "push",
  "branch_match_kind": "branching_model",
  "pattern": "string",
  "id": 1,
  "branch_type": "feature"
}
```

</details>

<details>
<summary>deleteBranchRestrictionRule</summary>

Delete a branch restriction rule.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | The restriction rule's id. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteBranchRestrictionRule("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", "string");
```

</details>

<details>
<summary>getBranchingModelForRepository</summary>

Get the branching model for a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BranchingModel|error`

**Sample code:**

```ballerina
bitbucket:BranchingModel result = check bitbucketClient->getBranchingModelForRepository("string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "branch_types": [
    {
      "kind": "feature",
      "prefix": "string"
    }
  ],
  "development": {
    "name": "Sample name",
    "use_mainbranch": false,
    "branch": {
      "type": "string"
    }
  },
  "production": {
    "name": "Sample name",
    "use_mainbranch": false,
    "branch": {
      "type": "string"
    }
  }
}
```

</details>

<details>
<summary>getBranchingModelConfigForRepository</summary>

Get the branching model config for a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BranchingModelSettings|error`

**Sample code:**

```ballerina
bitbucket:BranchingModelSettings result = check bitbucketClient->getBranchingModelConfigForRepository("string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "branch_types": [
    {
      "kind": "feature",
      "prefix": "string",
      "enabled": false
    }
  ],
  "development": {
    "is_valid": false,
    "name": "Sample name",
    "use_mainbranch": false
  },
  "production": {
    "is_valid": false,
    "name": "Sample name",
    "use_mainbranch": false
  }
}
```

</details>

<details>
<summary>updateRepoBranchingModelConfig</summary>

Update the branching model config for a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BranchingModelSettings|error`

**Sample code:**

```ballerina
bitbucket:BranchingModelSettings result = check bitbucketClient->updateRepoBranchingModelConfig("string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "branch_types": [
    {
      "kind": "feature",
      "prefix": "string",
      "enabled": false
    }
  ],
  "development": {
    "is_valid": false,
    "name": "Sample name",
    "use_mainbranch": false
  },
  "production": {
    "is_valid": false,
    "name": "Sample name",
    "use_mainbranch": false
  }
}
```

</details>

<details>
<summary>getEffectiveBranchingModel</summary>

Get the effective, or currently applied, branching model for a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `EffectiveRepoBranchingModel|error`

**Sample code:**

```ballerina
bitbucket:EffectiveRepoBranchingModel result = check bitbucketClient->getEffectiveBranchingModel("string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "branch_types": [
    {
      "kind": "feature",
      "prefix": "string"
    }
  ],
  "development": {
    "name": "Sample name",
    "use_mainbranch": false,
    "branch": {
      "type": "string"
    }
  },
  "production": {
    "name": "Sample name",
    "use_mainbranch": false,
    "branch": {
      "type": "string"
    }
  }
}
```

</details>

<details>
<summary>listBranchesAndTags</summary>

List branches and tags.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `q` | <code>string</code> | No | Query string to narrow down the response as per [filtering and sorting](/cloud/bitbucket/rest/intro/#filtering). |
| `sort` | <code>string</code> | No | Field by which the results should be sorted as per [filtering and sorting](/cloud/bitbucket/rest/intro/#filtering). The `name` field is handled specially for refs in that, if specified as the sort field, it uses a natural sort order instead of the default lexicographical sort order. For example, it will return ['1.1', '1.2', '1.10'] instead of ['1.1', '1.10', '1.2']. |

**Returns:** `PaginatedRefs|error`

**Sample code:**

```ballerina
bitbucket:PaginatedRefs result = check bitbucketClient->listBranchesAndTags("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "name": "Sample name",
      "target": {
        "type": "string"
      }
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>listOpenBranches</summary>

List open branches.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `q` | <code>string</code> | No | Query string to narrow down the response as per [filtering and sorting](/cloud/bitbucket/rest/intro/#filtering). |
| `sort` | <code>string</code> | No | Field by which the results should be sorted as per [filtering and sorting](/cloud/bitbucket/rest/intro/#filtering). The `name` field is handled specially for branches in that, if specified as the sort field, it uses a natural sort order instead of the default lexicographical sort order. For example, it will return ['branch1', 'branch2', 'branch10'] instead of ['branch1', 'branch10', 'branch2']. |

**Returns:** `PaginatedBranches|error`

**Sample code:**

```ballerina
bitbucket:PaginatedBranches result = check bitbucketClient->listOpenBranches("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "name": "Sample name",
      "target": {
        "type": "string"
      }
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>createBranch</summary>

Create a branch.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Branch|error`

**Sample code:**

```ballerina
bitbucket:Branch result = check bitbucketClient->createBranch("string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "name": "Sample name",
  "target": {
    "type": "string",
    "hash": "string",
    "date": "2026-01-15T00:00:00"
  },
  "merge_strategies": [
    "merge_commit"
  ],
  "default_merge_strategy": "string"
}
```

</details>

<details>
<summary>getBranch</summary>

Get a branch.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `name` | <code>string</code> | Yes | The name of the branch. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Branch|error`

**Sample code:**

```ballerina
bitbucket:Branch result = check bitbucketClient->getBranch("Sample name", "string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "name": "Sample name",
  "target": {
    "type": "string",
    "hash": "string",
    "date": "2026-01-15T00:00:00"
  },
  "merge_strategies": [
    "merge_commit"
  ],
  "default_merge_strategy": "string"
}
```

</details>

<details>
<summary>deleteBranch</summary>

Delete a branch.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `name` | <code>string</code> | Yes | The name of the branch. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteBranch("Sample name", "string", "string");
```

</details>

<details>
<summary>listTags</summary>

List tags.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `q` | <code>string</code> | No | Query string to narrow down the response as per [filtering and sorting](/cloud/bitbucket/rest/intro/#filtering). |
| `sort` | <code>string</code> | No | Field by which the results should be sorted as per [filtering and sorting](/cloud/bitbucket/rest/intro/#filtering). The `name` field is handled specially for tags in that, if specified as the sort field, it uses a natural sort order instead of the default lexicographical sort order. For example, it will return ['1.1', '1.2', '1.10'] instead of ['1.1', '1.10', '1.2']. |

**Returns:** `PaginatedTags|error`

**Sample code:**

```ballerina
bitbucket:PaginatedTags result = check bitbucketClient->listTags("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "name": "Sample name",
      "target": {
        "type": "string"
      }
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>createTag</summary>

Create a tag.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `payload` | <code>Tag</code> | Yes | Name and target commit of the tag to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Tag|error`

**Sample code:**

```ballerina
bitbucket:Tag result = check bitbucketClient->createTag("string", "string", {
    'type: "string",
    name: "Sample name",
    target: {
        'type: "string",
        hash: "string",
        date: "2026-01-15T00:00:00"
    },
    message: "string"
});
```

**Sample response:**

```json
{
  "type": "string",
  "name": "Sample name",
  "target": {
    "type": "string",
    "hash": "string",
    "date": "2026-01-15T00:00:00"
  },
  "message": "string",
  "date": "2026-01-15T00:00:00",
  "tagger": {
    "type": "string",
    "raw": "string",
    "user": {
      "type": "string"
    }
  }
}
```

</details>

<details>
<summary>getTag</summary>

Get a tag.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `name` | <code>string</code> | Yes | The name of the tag. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Tag|error`

**Sample code:**

```ballerina
bitbucket:Tag result = check bitbucketClient->getTag("Sample name", "string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "name": "Sample name",
  "target": {
    "type": "string",
    "hash": "string",
    "date": "2026-01-15T00:00:00"
  },
  "message": "string",
  "date": "2026-01-15T00:00:00",
  "tagger": {
    "type": "string",
    "raw": "string",
    "user": {
      "type": "string"
    }
  }
}
```

</details>

<details>
<summary>deleteTag</summary>

Delete a tag.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `name` | <code>string</code> | Yes | The name of the tag. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteTag("Sample name", "string", "string");
```

</details>

#### Commits and source

<details>
<summary>getCommit</summary>

Get a commit + 'commit - The commit's SHA1.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'commit` | <code>string</code> | Yes |  |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Commit|error`

**Sample code:**

```ballerina
bitbucket:Commit result = check bitbucketClient->getCommit("string", "string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "hash": "string",
  "date": "2026-01-15T00:00:00",
  "author": {
    "type": "string",
    "raw": "string",
    "user": {
      "type": "string"
    }
  },
  "committer": {
    "type": "string",
    "raw": "string",
    "user": {
      "type": "string"
    }
  },
  "message": "string"
}
```

</details>

<details>
<summary>approveCommit</summary>

Approve a commit + 'commit - The commit's SHA1.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'commit` | <code>string</code> | Yes |  |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Participant|error`

**Sample code:**

```ballerina
bitbucket:Participant result = check bitbucketClient->approveCommit("string", "string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "user": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  },
  "role": "PARTICIPANT",
  "approved": false,
  "state": "approved",
  "participated_on": "string"
}
```

</details>

<details>
<summary>unapproveCommit</summary>

Unapprove a commit + 'commit - The commit's SHA1.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'commit` | <code>string</code> | Yes |  |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->unapproveCommit("string", "string", "string");
```

</details>

<details>
<summary>listCommitComments</summary>

List a commit's comments + 'commit - The commit's SHA1.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'commit` | <code>string</code> | Yes |  |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `q` | <code>string</code> | No | Query string to narrow down the response as per [filtering and sorting](/cloud/bitbucket/rest/intro/#filtering). |
| `sort` | <code>string</code> | No | Field by which the results should be sorted as per [filtering and sorting](/cloud/bitbucket/rest/intro/#filtering). |

**Returns:** `PaginatedCommitComments|error`

**Sample code:**

```ballerina
bitbucket:PaginatedCommitComments result = check bitbucketClient->listCommitComments("string", "string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "id": 1,
      "created_on": "string"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>createCommentForCommit</summary>

Create comment for a commit + 'commit - The commit's SHA1.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'commit` | <code>string</code> | Yes |  |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `payload` | <code>CommitComment</code> | Yes | The specified comment. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->createCommentForCommit("string", "string", "string", {
    'type: "string",
    id: 1,
    created_on: "string",
    updated_on: "2026-01-15T00:00:00"
});
```

</details>

<details>
<summary>getCommitComment</summary>

Get a commit comment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `commentId` | <code>int</code> | Yes | The id of the comment. |
| `'commit` | <code>string</code> | Yes |  |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CommitComment|error`

**Sample code:**

```ballerina
bitbucket:CommitComment result = check bitbucketClient->getCommitComment(1, "string", "string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "id": 1,
  "created_on": "string",
  "updated_on": "2026-01-15T00:00:00",
  "content": {
    "markup": "markdown",
    "raw": "string",
    "html": "string"
  },
  "user": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  }
}
```

</details>

<details>
<summary>updateCommitComment</summary>

Update a commit comment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `commentId` | <code>int</code> | Yes | The id of the comment. |
| `'commit` | <code>string</code> | Yes |  |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `payload` | <code>CommitComment</code> | Yes | The updated comment. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->updateCommitComment(1, "string", "string", "string", {
    'type: "string",
    id: 1,
    created_on: "string",
    updated_on: "2026-01-15T00:00:00"
});
```

</details>

<details>
<summary>deleteCommitComment</summary>

Delete a commit comment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `commentId` | <code>int</code> | Yes | The id of the comment. |
| `'commit` | <code>string</code> | Yes |  |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteCommitComment(1, "string", "string", "string");
```

</details>

<details>
<summary>getCommitApplicationProperty</summary>

**Deprecated.** Get a commit application property.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | The repository container; either the workspace slug or the UUID in curly braces. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `'commit` | <code>string</code> | Yes |  |
| `appKey` | <code>string</code> | Yes | The key of the Connect app. |
| `propertyName` | <code>string</code> | Yes | The name of the property. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ApplicationProperty|error`

**Sample code:**

```ballerina
bitbucket:ApplicationProperty result = check bitbucketClient->getCommitApplicationProperty("string", "string", "string", "string", "Sample name");
```

**Sample response:**

```json
{
  "_attributes": [
    "public"
  ]
}
```

</details>

<details>
<summary>updateCommitApplicationProperty</summary>

**Deprecated.** Update a commit application property.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | The repository container; either the workspace slug or the UUID in curly braces. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `'commit` | <code>string</code> | Yes |  |
| `appKey` | <code>string</code> | Yes | The key of the Connect app. |
| `propertyName` | <code>string</code> | Yes | The name of the property. |
| `payload` | <code>ApplicationProperty</code> | Yes | The application property to create or update. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->updateCommitApplicationProperty("string", "string", "string", "string", "Sample name", {
    _attributes: ["public"]
});
```

</details>

<details>
<summary>deleteCommitApplicationProperty</summary>

**Deprecated.** Delete a commit application property.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | The repository container; either the workspace slug or the UUID in curly braces. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `'commit` | <code>string</code> | Yes |  |
| `appKey` | <code>string</code> | Yes | The key of the Connect app. |
| `propertyName` | <code>string</code> | Yes | The name of the property. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteCommitApplicationProperty("string", "string", "string", "string", "Sample name");
```

</details>

<details>
<summary>listPullRequestsThatContainCommit</summary>

List pull requests that contain a commit.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces. |
| `repoSlug` | <code>string</code> | Yes | The repository; either the UUID in curly braces, or the slug. |
| `'commit` | <code>string</code> | Yes |  |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `page` | <code>int:Signed32</code> | No | Which page to retrieve. Defaults to `1`. |
| `pagelen` | <code>int:Signed32</code> | No | How many pull requests to retrieve per page. Defaults to `30`. |

**Returns:** `PaginatedPullrequests|error`

**Sample code:**

```ballerina
bitbucket:PaginatedPullrequests result = check bitbucketClient->listPullRequestsThatContainCommit("string", "string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "id": 1,
      "title": "string"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>listReports</summary>

List reports.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `'commit` | <code>string</code> | Yes |  |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedReports|error`

**Sample code:**

```ballerina
bitbucket:PaginatedReports result = check bitbucketClient->listReports("string", "string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "title": "string"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>getReport</summary>

Get a report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `'commit` | <code>string</code> | Yes |  |
| `reportId` | <code>string</code> | Yes | Either the uuid or external-id of the report. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Report|error`

**Sample code:**

```ballerina
bitbucket:Report result = check bitbucketClient->getReport("string", "string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "title": "string",
  "details": "string",
  "external_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "reporter": "string"
}
```

</details>

<details>
<summary>createOrUpdateReport</summary>

Create or update a report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `'commit` | <code>string</code> | Yes |  |
| `reportId` | <code>string</code> | Yes | Either the uuid or external-id of the report. |
| `payload` | <code>Report</code> | Yes | The report to create or update. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Report|error`

**Sample code:**

```ballerina
bitbucket:Report result = check bitbucketClient->createOrUpdateReport("string", "string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    'type: "string",
    uuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    title: "string",
    details: "string"
});
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "title": "string",
  "details": "string",
  "external_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "reporter": "string"
}
```

</details>

<details>
<summary>deleteReport</summary>

Delete a report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `'commit` | <code>string</code> | Yes |  |
| `reportId` | <code>string</code> | Yes | Either the uuid or external-id of the report. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteReport("string", "string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</details>

<details>
<summary>listAnnotations</summary>

List annotations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `'commit` | <code>string</code> | Yes |  |
| `reportId` | <code>string</code> | Yes | Uuid or external-if of the report for which to get annotations for. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedAnnotations|error`

**Sample code:**

```ballerina
bitbucket:PaginatedAnnotations result = check bitbucketClient->listAnnotations("string", "string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "external_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>bulkCreateOrUpdateAnnotations</summary>

Bulk create or update annotations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `'commit` | <code>string</code> | Yes |  |
| `reportId` | <code>string</code> | Yes | Uuid or external-if of the report for which to get annotations for. |
| `payload` | <code>ReportAnnotation[]</code> | Yes | The annotations to create or update. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ReportAnnotation[]|error`

**Sample code:**

```ballerina
bitbucket:ReportAnnotation[] result = check bitbucketClient->bulkCreateOrUpdateAnnotations("string", "string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", [{
    'type: "string",
    external_id: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    uuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}]);
```

**Sample response:**

The raw response content as `ReportAnnotation[]`.

</details>

<details>
<summary>getAnnotation</summary>

Get an annotation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `'commit` | <code>string</code> | Yes |  |
| `reportId` | <code>string</code> | Yes | Either the uuid or external-id of the report. |
| `annotationId` | <code>string</code> | Yes | Either the uuid or external-id of the annotation. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ReportAnnotation|error`

**Sample code:**

```ballerina
bitbucket:ReportAnnotation result = check bitbucketClient->getAnnotation("string", "string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "type": "string",
  "external_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "annotation_type": "VULNERABILITY",
  "path": "string",
  "line": 1
}
```

</details>

<details>
<summary>createOrUpdateAnnotation</summary>

Create or update an annotation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `'commit` | <code>string</code> | Yes |  |
| `reportId` | <code>string</code> | Yes | Either the uuid or external-id of the report. |
| `annotationId` | <code>string</code> | Yes | Either the uuid or external-id of the annotation. |
| `payload` | <code>ReportAnnotation</code> | Yes | The annotation to create or update. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ReportAnnotation|error`

**Sample code:**

```ballerina
bitbucket:ReportAnnotation result = check bitbucketClient->createOrUpdateAnnotation("string", "string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    'type: "string",
    external_id: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    uuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    annotation_type: "VULNERABILITY"
});
```

**Sample response:**

```json
{
  "type": "string",
  "external_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "annotation_type": "VULNERABILITY",
  "path": "string",
  "line": 1
}
```

</details>

<details>
<summary>deleteAnnotation</summary>

Delete an annotation.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `'commit` | <code>string</code> | Yes |  |
| `reportId` | <code>string</code> | Yes | Either the uuid or external-id of the annotation. |
| `annotationId` | <code>string</code> | Yes | Either the uuid or external-id of the annotation. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteAnnotation("string", "string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</details>

<details>
<summary>listCommitStatusesForCommit</summary>

List commit statuses for a commit + 'commit - The commit's SHA1.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'commit` | <code>string</code> | Yes |  |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `q` | <code>string</code> | No | Query string to narrow down the response as per [filtering and sorting](/cloud/bitbucket/rest/intro/#filtering). |
| `sort` | <code>string</code> | No | Field by which the results should be sorted as per [filtering and sorting](/cloud/bitbucket/rest/intro/#filtering). Defaults to `created_on`. |
| `refname` | <code>string</code> | No | If specified, only return commit status objects that were either created without a refname, or were created with the specified refname. |

**Returns:** `PaginatedCommitstatuses|error`

**Sample code:**

```ballerina
bitbucket:PaginatedCommitstatuses result = check bitbucketClient->listCommitStatusesForCommit("string", "string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "key": "string",
      "state": "FAILED"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>createBuildStatusForCommit</summary>

Create a build status for a commit + 'commit - The commit's SHA1.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'commit` | <code>string</code> | Yes |  |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `payload` | <code>Commitstatus</code> | Yes | The new commit status object. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Commitstatus|error`

**Sample code:**

```ballerina
bitbucket:Commitstatus result = check bitbucketClient->createBuildStatusForCommit("string", "string", "string", {
    'type: "string",
    'key: "string",
    state: "FAILED",
    refname: "Sample name"
});
```

**Sample response:**

```json
{
  "type": "string",
  "key": "string",
  "state": "FAILED",
  "refname": "Sample name",
  "url": "https://example.com/resource",
  "name": "Sample name"
}
```

</details>

<details>
<summary>getBuildStatusForCommit</summary>

Get a build status for a commit + 'commit - The commit's SHA1 + 'key - The build status' unique key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'commit` | <code>string</code> | Yes |  |
| `'key` | <code>string</code> | Yes |  |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Commitstatus|error`

**Sample code:**

```ballerina
bitbucket:Commitstatus result = check bitbucketClient->getBuildStatusForCommit("string", "string", "string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "key": "string",
  "state": "FAILED",
  "refname": "Sample name",
  "url": "https://example.com/resource",
  "name": "Sample name"
}
```

</details>

<details>
<summary>updateBuildStatusForCommit</summary>

Update a build status for a commit + 'commit - The commit's SHA1 + 'key - The build status' unique key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'commit` | <code>string</code> | Yes |  |
| `'key` | <code>string</code> | Yes |  |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `payload` | <code>Commitstatus</code> | Yes | The updated build status object. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Commitstatus|error`

**Sample code:**

```ballerina
bitbucket:Commitstatus result = check bitbucketClient->updateBuildStatusForCommit("string", "string", "string", "string", {
    'type: "string",
    'key: "string",
    state: "FAILED",
    refname: "Sample name"
});
```

**Sample response:**

```json
{
  "type": "string",
  "key": "string",
  "state": "FAILED",
  "refname": "Sample name",
  "url": "https://example.com/resource",
  "name": "Sample name"
}
```

</details>

<details>
<summary>listCommits</summary>

List commits.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedChangeset|error`

**Sample code:**

```ballerina
bitbucket:PaginatedChangeset result = check bitbucketClient->listCommits("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "hash": "string",
      "date": "2026-01-15T00:00:00"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>listCommitsWithIncludeExclude</summary>

List commits with include/exclude.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedChangeset|error`

**Sample code:**

```ballerina
bitbucket:PaginatedChangeset result = check bitbucketClient->listCommitsWithIncludeExclude("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "hash": "string",
      "date": "2026-01-15T00:00:00"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>listCommitsForRevision</summary>

List commits for revision.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `revision` | <code>string</code> | Yes | A commit SHA1 or ref name. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedChangeset|error`

**Sample code:**

```ballerina
bitbucket:PaginatedChangeset result = check bitbucketClient->listCommitsForRevision("string", "string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "hash": "string",
      "date": "2026-01-15T00:00:00"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>listCommitsWithFilters</summary>

List commits for revision using include/exclude.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `revision` | <code>string</code> | Yes | A commit SHA1 or ref name. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedChangeset|error`

**Sample code:**

```ballerina
bitbucket:PaginatedChangeset result = check bitbucketClient->listCommitsWithFilters("string", "string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "hash": "string",
      "date": "2026-01-15T00:00:00"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>compareTwoCommits</summary>

Compare two commits.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `spec` | <code>string</code> | Yes | A commit SHA (e.g. `3a8b42`) or a commit range using double dot. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `path` | <code>string</code> | No | Limit the diff to a particular file (this parameter can be repeated for multiple paths). |
| `ignoreWhitespace` | <code>boolean</code> | No | Generate diffs that ignore whitespace. |
| `binary` | <code>boolean</code> | No | Generate diffs that include binary files, true if omitted. |
| `merge` | <code>boolean</code> | No | This parameter is deprecated. The 'topic' parameter should be used instead. The 'merge' and 'topic' parameters cannot be both used at the same time. If true, the source commit is merged into the destination commit, and then a diff from the destination to the merge result is returned. If false, a simple 'two dot' diff between the source and destination is returned. True if omitted. |
| `context` | <code>int</code> | No | Generate diffs with &#60;n&#62; lines of context instead of the usual three. |
| `topic` | <code>boolean</code> | No | If true, returns 2-way 'three-dot' diff. This is a diff between the source commit and the merge base of the source commit and the destination commit. If false, a simple 'two dot' diff between the source and destination is returned. If omitted, defaults to true, ie. a 2 way 'three-dot' diff is returned. |
| `renames` | <code>boolean</code> | No | Whether to perform rename detection, true if omitted. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->compareTwoCommits("string", "string", "string");
```

</details>

<details>
<summary>compareTwoCommitDiffStats</summary>

Compare two commit diff stats.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `spec` | <code>string</code> | Yes | A commit SHA (e.g. `3a8b42`) or a commit range using double dot. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `path` | <code>string</code> | No | Limit the diffstat to a particular file (this parameter can be repeated for multiple paths). |
| `ignoreWhitespace` | <code>boolean</code> | No | Generate diffs that ignore whitespace. |
| `merge` | <code>boolean</code> | No | This parameter is deprecated. The 'topic' parameter should be used instead. The 'merge' and 'topic' parameters cannot be both used at the same time. If true, the source commit is merged into the destination commit, and then a diffstat from the destination to the merge result is returned. If false, a simple 'two dot' diffstat between the source and destination is returned. True if omitted. |
| `topic` | <code>boolean</code> | No | If true, returns 2-way 'three-dot' diff. This is a diff between the source commit and the merge base of the source commit and the destination commit. If false, a simple 'two dot' diff between the source and destination is returned. |
| `renames` | <code>boolean</code> | No | Whether to perform rename detection, true if omitted. |

**Returns:** `PaginatedDiffstats|error`

**Sample code:**

```ballerina
bitbucket:PaginatedDiffstats result = check bitbucketClient->compareTwoCommitDiffStats("string", "string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "status": "added",
      "lines_added": 1
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>getFileConflictsForCommitSpec</summary>

Get file conflicts for a commit spec.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `spec` | <code>string</code> | Yes | A commit SHA (e.g. `3a8b42`) or a commit range using double dot. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedFileConflicts|error`

**Sample code:**

```ballerina
bitbucket:PaginatedFileConflicts result = check bitbucketClient->getFileConflictsForCommitSpec("string", "string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "path": "string",
      "scenario": "delete_modify"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>listCommitsThatModifiedFile</summary>

List commits that modified a file + 'commit - The commit's SHA1.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'commit` | <code>string</code> | Yes |  |
| `path` | <code>string</code> | Yes | Path to the file. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `q` | <code>string</code> | No | Query string to narrow down the response as per [filtering and sorting](/cloud/bitbucket/rest/intro/#filtering). |
| `sort` | <code>string</code> | No | Name of a response property sort the result by as per [filtering and sorting](/cloud/bitbucket/rest/intro/#sorting-query-results). |
| `renames` | <code>string</code> | No | When `true`, Bitbucket will follow the history of the file across renames (this is the default behavior). This can be turned off by specifying `false`. |

**Returns:** `PaginatedFiles|error`

**Sample code:**

```ballerina
bitbucket:PaginatedFiles result = check bitbucketClient->listCommitsThatModifiedFile("string", "string", "string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "path": "string",
      "commit": {
        "type": "string"
      }
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>getCommonAncestorBetweenTwoCommits</summary>

Get the common ancestor between two commits.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `revspec` | <code>string</code> | Yes | A commit range using double dot notation (e.g. `3a8b42..9ff173`). |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Commit|error`

**Sample code:**

```ballerina
bitbucket:Commit result = check bitbucketClient->getCommonAncestorBetweenTwoCommits("string", "string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "hash": "string",
  "date": "2026-01-15T00:00:00",
  "author": {
    "type": "string",
    "raw": "string",
    "user": {
      "type": "string"
    }
  },
  "committer": {
    "type": "string",
    "raw": "string",
    "user": {
      "type": "string"
    }
  },
  "message": "string"
}
```

</details>

<details>
<summary>getPatchForTwoCommits</summary>

Get a patch for two commits.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `spec` | <code>string</code> | Yes | A commit SHA (e.g. `3a8b42`) or a commit range using double dot. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->getPatchForTwoCommits("string", "string", "string");
```

</details>

<details>
<summary>getRootDirectoryMainBranch</summary>

Get the root directory of the main branch.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `format` | <code>"meta"</code> | No | Instead of returning the file's contents, return the (json) meta data for it. |

**Returns:** `PaginatedTreeentries|error`

**Sample code:**

```ballerina
bitbucket:PaginatedTreeentries result = check bitbucketClient->getRootDirectoryMainBranch("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "path": "string",
      "commit": {
        "type": "string"
      }
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>createCommitByUploadingFile</summary>

Create a commit by uploading a file.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `author` | <code>string</code> | No | The raw string to be used as the new commit's author. This string follows the format `Erik van Zijst <evzijst@atlassian.com>`. When omitted, Bitbucket uses the authenticated user's full/display name and primary email address. Commits cannot be created anonymously. |
| `files` | <code>string</code> | No | Optional field that declares the files that the request is manipulating. When adding a new file to a repo, or when overwriting an existing file, the client can just upload the full contents of the file in a normal form field and the use of this `files` meta data field is redundant. However, when the `files` field contains a file path that does not have a corresponding, identically-named form field, then Bitbucket interprets that as the client wanting to replace the named file with the null set and the file is deleted instead. Paths in the repo that are referenced in neither files nor an individual file field, remain unchanged and carry over from the parent to the new commit. This API does not support renaming as an explicit feature. To rename a file, simply delete it and recreate it under the new name in the same commit. |
| `message` | <code>string</code> | No | The commit message. When omitted, Bitbucket uses a canned string. |
| `branch` | <code>string</code> | No | The name of the branch that the new commit should be created on. When omitted, the commit will be created on top of the main branch and will become the main branch's new head. When a branch name is provided that already exists in the repo, then the commit will be created on top of that branch. In this case, *if* a parent SHA1 was also provided, then it is asserted that the parent is the branch's tip/HEAD at the time the request is made. When this is not the case, a 409 is returned. When a new branch name is specified (that does not already exist in the repo), and no parent SHA1s are provided, then the new commit will inherit from the current main branch's tip/HEAD commit, but not advance the main branch. The new commit will be the new branch. When the request *also* specifies a parent SHA1, then the new commit and branch are created directly on top of the parent commit, regardless of the state of the main branch. When a branch name is not specified, but a parent SHA1 is provided, then Bitbucket asserts that it represents the main branch's current HEAD/tip, or a 409 is returned. When a branch name is not specified and the repo is empty, the new commit will become the repo's root commit and will be on the main branch. When a branch name is specified and the repo is empty, the new commit will become the repo's root commit and also define the repo's main branch going forward. This API cannot be used to create additional root commits in non-empty repos. The branch field cannot be repeated. As a side effect, this API can be used to create a new branch without modifying any files, by specifying a new branch name in this field, together with `parents`, but omitting the `files` fields, while not sending any files. This will create a new commit and branch with the same contents as the first parent. The diff of this commit against its first parent will be empty. |
| `parents` | <code>string</code> | No | #### Deprecation Notice: Support for specifying multiple parent commits is deprecated and will be removed in a future release. Only a single SHA1 is accepted. A SHA1 of the commit that should be the parent of the newly created commit. When omitted, the new commit will inherit from and become a child of the main branch's tip/HEAD commit. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->createCommitByUploadingFile("string", "string");
```

</details>

<details>
<summary>getFileOrDirectoryContents</summary>

Get file or directory contents + 'commit - The commit's SHA1.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `'commit` | <code>string</code> | Yes |  |
| `path` | <code>string</code> | Yes | Path to the file. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `q` | <code>string</code> | No | Optional filter expression as per [filtering and sorting](/cloud/bitbucket/rest/intro/#filtering). |
| `maxDepth` | <code>int</code> | No | If provided, returns the contents of the repository and its subdirectories recursively until the specified max_depth of nested directories. When omitted, this defaults to 1. |
| `format` | <code>"meta"&#124;"rendered"</code> | No | If 'meta' is provided, returns the (json) meta data for the contents of the file. If 'rendered' is provided, returns the contents of a non-binary file in HTML-formatted rendered markup. The 'rendered' option only supports these filetypes: `.md`, `.markdown`, `.mkd`, `.mkdn`, `.mdown`, `.text`, `.rst`, and `.textile`. Since Git does not generally track what text encoding scheme is used, this endpoint attempts to detect the most appropriate character encoding. While usually correct, determining the character encoding can be ambiguous which in exceptional cases can lead to misinterpretation of the characters. As such, the raw element in the response object should not be treated as equivalent to the file's actual contents. |
| `sort` | <code>string</code> | No | Optional sorting parameter as per [filtering and sorting](/cloud/bitbucket/rest/intro/#sorting-query-results). |

**Returns:** `PaginatedTreeentries|error`

**Sample code:**

```ballerina
bitbucket:PaginatedTreeentries result = check bitbucketClient->getFileOrDirectoryContents("string", "string", "string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "path": "string",
      "commit": {
        "type": "string"
      }
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

#### Pull requests

<details>
<summary>listDefaultReviewers</summary>

List default reviewers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedAccounts|error`

**Sample code:**

```ballerina
bitbucket:PaginatedAccounts result = check bitbucketClient->listDefaultReviewers("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "created_on": "string",
      "display_name": "Sample name"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>getRepoDefaultReviewer</summary>

Get a repository default reviewer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `targetUsername` | <code>string</code> | Yes | This can either be the username or the UUID of the default reviewer,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Account|error`

**Sample code:**

```ballerina
bitbucket:Account result = check bitbucketClient->getRepoDefaultReviewer("string", "Sample name", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "created_on": "string",
  "display_name": "Sample name",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</details>

<details>
<summary>addUserToDefaultReviewers</summary>

Add a user to the default reviewers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `targetUsername` | <code>string</code> | Yes | This can either be the username or the UUID of the default reviewer,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Account|error`

**Sample code:**

```ballerina
bitbucket:Account result = check bitbucketClient->addUserToDefaultReviewers("string", "Sample name", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "created_on": "string",
  "display_name": "Sample name",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</details>

<details>
<summary>removeUserFromDefaultReviewers</summary>

Remove a user from the default reviewers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `targetUsername` | <code>string</code> | Yes | This can either be the username or the UUID of the default reviewer,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->removeUserFromDefaultReviewers("string", "Sample name", "string");
```

</details>

<details>
<summary>listEffectiveDefaultReviewers</summary>

List effective default reviewers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedDefaultReviewerAndType|error`

**Sample code:**

```ballerina
bitbucket:PaginatedDefaultReviewerAndType result = check bitbucketClient->listEffectiveDefaultReviewers("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "reviewer_type": "string",
      "user": {
        "type": "string"
      }
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>listPullRequests</summary>

List pull requests.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `state` | <code>"OPEN"&#124;"MERGED"&#124;"DECLINED"&#124;"SUPERSEDED"</code> | No | Only return pull requests that are in this state. This parameter can be repeated. |

**Returns:** `PaginatedPullrequests|error`

**Sample code:**

```ballerina
bitbucket:PaginatedPullrequests result = check bitbucketClient->listPullRequests("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "id": 1,
      "title": "string"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>createPullRequest</summary>

Create a pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `payload` | <code>Pullrequest</code> | Yes | The new pull request. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Pullrequest|error`

**Sample code:**

```ballerina
bitbucket:Pullrequest result = check bitbucketClient->createPullRequest("string", "string", {
    'type: "string",
    id: 1,
    title: "string",
    summary: {
        markup: "markdown",
        raw: "string",
        html: "string"
    }
});
```

**Sample response:**

```json
{
  "type": "string",
  "id": 1,
  "title": "string",
  "summary": {
    "markup": "markdown",
    "raw": "string",
    "html": "string"
  },
  "state": "OPEN",
  "author": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  }
}
```

</details>

<details>
<summary>listRepoPullRequestActivity</summary>

List pull request activity log for a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->listRepoPullRequestActivity("string", "string");
```

</details>

<details>
<summary>getPullRequest</summary>

Get a pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Pullrequest|error`

**Sample code:**

```ballerina
bitbucket:Pullrequest result = check bitbucketClient->getPullRequest(1, "string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "id": 1,
  "title": "string",
  "summary": {
    "markup": "markdown",
    "raw": "string",
    "html": "string"
  },
  "state": "OPEN",
  "author": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  }
}
```

</details>

<details>
<summary>updatePullRequest</summary>

Update a pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `payload` | <code>Pullrequest</code> | Yes | The pull request that is to be updated. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Pullrequest|error`

**Sample code:**

```ballerina
bitbucket:Pullrequest result = check bitbucketClient->updatePullRequest(1, "string", "string", {
    'type: "string",
    id: 1,
    title: "string",
    summary: {
        markup: "markdown",
        raw: "string",
        html: "string"
    }
});
```

**Sample response:**

```json
{
  "type": "string",
  "id": 1,
  "title": "string",
  "summary": {
    "markup": "markdown",
    "raw": "string",
    "html": "string"
  },
  "state": "OPEN",
  "author": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  }
}
```

</details>

<details>
<summary>listPullRequestActivity</summary>

List activity log for a pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->listPullRequestActivity(1, "string", "string");
```

</details>

<details>
<summary>approvePullRequest</summary>

Approve a pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Participant|error`

**Sample code:**

```ballerina
bitbucket:Participant result = check bitbucketClient->approvePullRequest(1, "string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "user": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  },
  "role": "PARTICIPANT",
  "approved": false,
  "state": "approved",
  "participated_on": "string"
}
```

</details>

<details>
<summary>unapprovePullRequest</summary>

Unapprove a pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->unapprovePullRequest(1, "string", "string");
```

</details>

<details>
<summary>listCommentsOnPullRequest</summary>

List comments on a pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedPullrequestComments|error`

**Sample code:**

```ballerina
bitbucket:PaginatedPullrequestComments result = check bitbucketClient->listCommentsOnPullRequest(1, "string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "id": 1,
      "created_on": "string"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>createCommentOnPullRequest</summary>

Create a comment on a pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `payload` | <code>PullrequestComment</code> | Yes | The comment object. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PullrequestComment|error`

**Sample code:**

```ballerina
bitbucket:PullrequestComment result = check bitbucketClient->createCommentOnPullRequest(1, "string", "string", {
    'type: "string",
    id: 1,
    created_on: "string",
    updated_on: "2026-01-15T00:00:00"
});
```

**Sample response:**

```json
{
  "type": "string",
  "id": 1,
  "created_on": "string",
  "updated_on": "2026-01-15T00:00:00",
  "content": {
    "markup": "markdown",
    "raw": "string",
    "html": "string"
  },
  "user": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  }
}
```

</details>

<details>
<summary>getCommentOnPullRequest</summary>

Get a comment on a pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `commentId` | <code>int</code> | Yes | The id of the comment. |
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PullrequestComment|error`

**Sample code:**

```ballerina
bitbucket:PullrequestComment result = check bitbucketClient->getCommentOnPullRequest(1, 1, "string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "id": 1,
  "created_on": "string",
  "updated_on": "2026-01-15T00:00:00",
  "content": {
    "markup": "markdown",
    "raw": "string",
    "html": "string"
  },
  "user": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  }
}
```

</details>

<details>
<summary>updateCommentOnPullRequest</summary>

Update a comment on a pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `commentId` | <code>int</code> | Yes | The id of the comment. |
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `payload` | <code>PullrequestComment</code> | Yes | The contents of the updated comment. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PullrequestComment|error`

**Sample code:**

```ballerina
bitbucket:PullrequestComment result = check bitbucketClient->updateCommentOnPullRequest(1, 1, "string", "string", {
    'type: "string",
    id: 1,
    created_on: "string",
    updated_on: "2026-01-15T00:00:00"
});
```

**Sample response:**

```json
{
  "type": "string",
  "id": 1,
  "created_on": "string",
  "updated_on": "2026-01-15T00:00:00",
  "content": {
    "markup": "markdown",
    "raw": "string",
    "html": "string"
  },
  "user": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  }
}
```

</details>

<details>
<summary>deleteCommentOnPullRequest</summary>

Delete a comment on a pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `commentId` | <code>int</code> | Yes | The id of the comment. |
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteCommentOnPullRequest(1, 1, "string", "string");
```

</details>

<details>
<summary>resolveCommentThread</summary>

Resolve a comment thread.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `commentId` | <code>int</code> | Yes | The id of the comment. |
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `CommentResolution|error`

**Sample code:**

```ballerina
bitbucket:CommentResolution result = check bitbucketClient->resolveCommentThread(1, 1, "string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "user": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  },
  "created_on": "string"
}
```

</details>

<details>
<summary>reopenCommentThread</summary>

Reopen a comment thread.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `commentId` | <code>int</code> | Yes | The id of the comment. |
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->reopenCommentThread(1, 1, "string", "string");
```

</details>

<details>
<summary>listCommitsOnPullRequest</summary>

List commits on a pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->listCommitsOnPullRequest(1, "string", "string");
```

</details>

<details>
<summary>getFileConflictsForPullRequest</summary>

Get file conflicts for a pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->getFileConflictsForPullRequest(1, "string", "string");
```

</details>

<details>
<summary>declinePullRequest</summary>

Decline a pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Pullrequest|error`

**Sample code:**

```ballerina
bitbucket:Pullrequest result = check bitbucketClient->declinePullRequest(1, "string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "id": 1,
  "title": "string",
  "summary": {
    "markup": "markdown",
    "raw": "string",
    "html": "string"
  },
  "state": "OPEN",
  "author": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  }
}
```

</details>

<details>
<summary>listChangesInPullRequest</summary>

List changes in a pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->listChangesInPullRequest(1, "string", "string");
```

</details>

<details>
<summary>getDiffStatForPullRequest</summary>

Get the diff stat for a pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->getDiffStatForPullRequest(1, "string", "string");
```

</details>

<details>
<summary>mergePullRequest</summary>

Merge a pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `payload` | <code>PullrequestMergeParameters</code> | Yes | Merge strategy, commit message and branch-closing options. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `async` | <code>boolean</code> | No | Default value is false. When set to true, runs merge asynchronously and immediately returns a 202 with polling link to the task-status API in the Location header. When set to false, runs merge and waits for it to complete, returning 200 when it succeeds. If the duration of the merge exceeds a timeout threshold, the API returns a 202 with polling link to the task-status API in the Location header. |

**Returns:** `Pullrequest|error?`

**Sample code:**

```ballerina
bitbucket:Pullrequest? result = check bitbucketClient->mergePullRequest(1, "string", "string", {
    'type: "string",
    message: "string",
    close_source_branch: false,
    merge_strategy: "merge_commit"
});
```

**Sample response:**

```json
{
  "type": "string",
  "id": 1,
  "title": "string",
  "summary": {
    "markup": "markdown",
    "raw": "string",
    "html": "string"
  },
  "state": "OPEN",
  "author": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  }
}
```

</details>

<details>
<summary>getMergeTaskStatusForPullRequest</summary>

Get the merge task status for a pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `taskId` | <code>string</code> | Yes | ID of the merge task. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->getMergeTaskStatusForPullRequest(1, "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

</details>

<details>
<summary>listPullRequestMergeabilityChecks</summary>

List pull request mergeability checks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `q` | <code>string</code> | No | Only a limited subset of BBQL is supported here. Checks that are expensive to calculate can be excluded: `type!="git_mergeability_check"` skips Git conflict evaluation, and `check.kind!="maximum_commits_behind"` skips the bounded Git ancestry check behind that standard merge check. Combine both with `AND` (either order). Anything else returns `400 Bad Request`. |

**Returns:** `PullrequestMergeabilityChecks|error`

**Sample code:**

```ballerina
bitbucket:PullrequestMergeabilityChecks result = check bitbucketClient->listPullRequestMergeabilityChecks(1, "string", "string");
```

**Sample response:**

```json
{
  "values": [
    {
      "type": "pullrequest_state_check",
      "status": "PASSED",
      "required": false,
      "blocking": false
    }
  ],
  "size": 1
}
```

</details>

<details>
<summary>getPatchForPullRequest</summary>

Get the patch for a pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->getPatchForPullRequest(1, "string", "string");
```

</details>

<details>
<summary>requestChangesForPullRequest</summary>

Request changes for a pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Participant|error`

**Sample code:**

```ballerina
bitbucket:Participant result = check bitbucketClient->requestChangesForPullRequest(1, "string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "user": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  },
  "role": "PARTICIPANT",
  "approved": false,
  "state": "approved",
  "participated_on": "string"
}
```

</details>

<details>
<summary>removeChangeRequestForPullRequest</summary>

Remove change request for a pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->removeChangeRequestForPullRequest(1, "string", "string");
```

</details>

<details>
<summary>listCommitStatusesForPullRequest</summary>

List commit statuses for a pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `q` | <code>string</code> | No | Query string to narrow down the response as per [filtering and sorting](/cloud/bitbucket/rest/intro/#filtering). |
| `sort` | <code>string</code> | No | Field by which the results should be sorted as per [filtering and sorting](/cloud/bitbucket/rest/intro/#filtering). Defaults to `created_on`. |

**Returns:** `PaginatedCommitstatuses|error`

**Sample code:**

```ballerina
bitbucket:PaginatedCommitstatuses result = check bitbucketClient->listCommitStatusesForPullRequest(1, "string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "key": "string",
      "state": "FAILED"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>listTasksOnPullRequest</summary>

List tasks on a pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `q` | <code>string</code> | No | Query string to narrow down the response. See [filtering and sorting](/cloud/bitbucket/rest/intro/#filtering) for details. |
| `sort` | <code>string</code> | No | Field by which the results should be sorted as per [filtering and sorting](/cloud/bitbucket/rest/intro/#filtering). Defaults to `created_on`. |
| `pagelen` | <code>int</code> | No | Current number of objects on the existing page. The default value is 10 with 100 being the maximum allowed value. Individual APIs may enforce different values. |

**Returns:** `PaginatedTasks|error`

**Sample code:**

```ballerina
bitbucket:PaginatedTasks result = check bitbucketClient->listTasksOnPullRequest(1, "string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "updated_on": "2026-01-15T00:00:00",
      "creator": {
        "type": "string"
      },
      "created_on": "string",
      "state": "RESOLVED",
      "content": {}
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>createTaskOnPullRequest</summary>

Create a task on a pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `payload` | <code>PullrequestTaskCreate</code> | Yes | The contents of the task. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PullrequestCommentTask|error`

**Sample code:**

```ballerina
bitbucket:PullrequestCommentTask result = check bitbucketClient->createTaskOnPullRequest(1, "string", "string", {
    content: {
        raw: "string"
    },
    pending: false,
    comment: {
        'type: "string",
        id: 1,
        created_on: "string"
    }
});
```

**Sample response:**

```json
{
  "updated_on": "2026-01-15T00:00:00",
  "creator": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  },
  "created_on": "string",
  "state": "RESOLVED",
  "content": {
    "markup": "markdown",
    "raw": "string",
    "html": "string"
  },
  "resolved_by": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  }
}
```

</details>

<details>
<summary>getTaskOnPullRequest</summary>

Get a task on a pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `taskId` | <code>int</code> | Yes | The ID of the task. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PullrequestCommentTask|error`

**Sample code:**

```ballerina
bitbucket:PullrequestCommentTask result = check bitbucketClient->getTaskOnPullRequest(1, "string", 1, "string");
```

**Sample response:**

```json
{
  "updated_on": "2026-01-15T00:00:00",
  "creator": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  },
  "created_on": "string",
  "state": "RESOLVED",
  "content": {
    "markup": "markdown",
    "raw": "string",
    "html": "string"
  },
  "resolved_by": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  }
}
```

</details>

<details>
<summary>updateTaskOnPullRequest</summary>

Update a task on a pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `taskId` | <code>int</code> | Yes | The ID of the task. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `payload` | <code>PullrequestTaskUpdate</code> | Yes | The updated state and content of the task. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PullrequestCommentTask|error`

**Sample code:**

```ballerina
bitbucket:PullrequestCommentTask result = check bitbucketClient->updateTaskOnPullRequest(1, "string", 1, "string", {
    state: "RESOLVED",
    content: {
        raw: "string"
    }
});
```

**Sample response:**

```json
{
  "updated_on": "2026-01-15T00:00:00",
  "creator": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  },
  "created_on": "string",
  "state": "RESOLVED",
  "content": {
    "markup": "markdown",
    "raw": "string",
    "html": "string"
  },
  "resolved_by": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  }
}
```

</details>

<details>
<summary>deleteTaskOnPullRequest</summary>

Delete a task on a pull request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pullRequestId` | <code>int</code> | Yes | The id of the pull request. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `taskId` | <code>int</code> | Yes | The ID of the task. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteTaskOnPullRequest(1, "string", 1, "string");
```

</details>

<details>
<summary>getPullRequestApplicationProperty</summary>

**Deprecated.** Get a pull request application property.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | The repository container; either the workspace slug or the UUID in curly braces. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `pullrequestId` | <code>string</code> | Yes | The pull request ID. |
| `appKey` | <code>string</code> | Yes | The key of the Connect app. |
| `propertyName` | <code>string</code> | Yes | The name of the property. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ApplicationProperty|error`

**Sample code:**

```ballerina
bitbucket:ApplicationProperty result = check bitbucketClient->getPullRequestApplicationProperty("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", "Sample name");
```

**Sample response:**

```json
{
  "_attributes": [
    "public"
  ]
}
```

</details>

<details>
<summary>updatePullRequestApplicationProperty</summary>

**Deprecated.** Update a pull request application property.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | The repository container; either the workspace slug or the UUID in curly braces. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `pullrequestId` | <code>string</code> | Yes | The pull request ID. |
| `appKey` | <code>string</code> | Yes | The key of the Connect app. |
| `propertyName` | <code>string</code> | Yes | The name of the property. |
| `payload` | <code>ApplicationProperty</code> | Yes | The application property to create or update. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->updatePullRequestApplicationProperty("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", "Sample name", {
    _attributes: ["public"]
});
```

</details>

<details>
<summary>deletePullRequestApplicationProperty</summary>

**Deprecated.** Delete a pull request application property.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | The repository container; either the workspace slug or the UUID in curly braces. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `pullrequestId` | <code>string</code> | Yes | The pull request ID. |
| `appKey` | <code>string</code> | Yes | The key of the Connect app. |
| `propertyName` | <code>string</code> | Yes | The name of the property. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deletePullRequestApplicationProperty("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", "Sample name");
```

</details>

<details>
<summary>listWorkspacePullRequestsForUser</summary>

List workspace pull requests for a user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `selectedUser` | <code>string</code> | Yes | This can either be the username of the pull request author, the author's UUID. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `state` | <code>"OPEN"&#124;"MERGED"&#124;"DECLINED"&#124;"SUPERSEDED"</code> | No | Only return pull requests that are in this state. This parameter can be repeated. |

**Returns:** `PaginatedPullrequests|error`

**Sample code:**

```ballerina
bitbucket:PaginatedPullrequests result = check bitbucketClient->listWorkspacePullRequestsForUser("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "id": 1,
      "title": "string"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

#### Repository settings and access

<details>
<summary>listRepositoryDeployKeys</summary>

List repository deploy keys.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedDeployKeys|error`

**Sample code:**

```ballerina
bitbucket:PaginatedDeployKeys result = check bitbucketClient->listRepositoryDeployKeys("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "key": "string",
      "repository": {
        "type": "string"
      }
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>addRepositoryDeployKey</summary>

Add a repository deploy key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeployKey|error`

**Sample code:**

```ballerina
bitbucket:DeployKey result = check bitbucketClient->addRepositoryDeployKey("string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "key": "string",
  "repository": {
    "type": "string",
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "full_name": "Sample name"
  },
  "comment": "string",
  "label": "string",
  "added_on": "string"
}
```

</details>

<details>
<summary>getRepositoryDeployKey</summary>

Get a repository deploy key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `keyId` | <code>string</code> | Yes | The key ID matching the deploy key. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeployKey|error`

**Sample code:**

```ballerina
bitbucket:DeployKey result = check bitbucketClient->getRepositoryDeployKey("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "key": "string",
  "repository": {
    "type": "string",
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "full_name": "Sample name"
  },
  "comment": "string",
  "label": "string",
  "added_on": "string"
}
```

</details>

<details>
<summary>updateRepositoryDeployKey</summary>

Update a repository deploy key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `keyId` | <code>string</code> | Yes | The key ID matching the deploy key. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeployKey|error`

**Sample code:**

```ballerina
bitbucket:DeployKey result = check bitbucketClient->updateRepositoryDeployKey("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "key": "string",
  "repository": {
    "type": "string",
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "full_name": "Sample name"
  },
  "comment": "string",
  "label": "string",
  "added_on": "string"
}
```

</details>

<details>
<summary>deleteRepositoryDeployKey</summary>

Delete a repository deploy key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `keyId` | <code>string</code> | Yes | The key ID matching the deploy key. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteRepositoryDeployKey("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", "string");
```

</details>

<details>
<summary>listDownloadArtifacts</summary>

List download artifacts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->listDownloadArtifacts("string", "string");
```

</details>

<details>
<summary>uploadDownloadArtifact</summary>

Upload a download artifact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->uploadDownloadArtifact("string", "string");
```

</details>

<details>
<summary>getDownloadArtifactLink</summary>

Get a download artifact link.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `filename` | <code>string</code> | Yes | Name of the file. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->getDownloadArtifactLink("import.csv", "string", "string");
```

</details>

<details>
<summary>deleteDownloadArtifact</summary>

Delete a download artifact.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `filename` | <code>string</code> | Yes | Name of the file. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteDownloadArtifact("import.csv", "string", "string");
```

</details>

<details>
<summary>listRepositoryForks</summary>

List repository forks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `q` | <code>string</code> | No | Query string to narrow down the response as per [filtering and sorting](/cloud/bitbucket/rest/intro/#filtering). |
| `role` | <code>"admin"&#124;"contributor"&#124;"member"&#124;"owner"</code> | No | Filters the result based on the authenticated user's role on each repository. * **member**: returns repositories to which the user has explicit read access * **contributor**: returns repositories to which the user has explicit write access * **admin**: returns repositories to which the user has explicit administrator access * **owner**: returns all repositories owned by the current user. |
| `sort` | <code>string</code> | No | Field by which the results should be sorted as per [filtering and sorting](/cloud/bitbucket/rest/intro/#filtering). |

**Returns:** `PaginatedRepositories|error`

**Sample code:**

```ballerina
bitbucket:PaginatedRepositories result = check bitbucketClient->listRepositoryForks("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "full_name": "Sample name"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>forkRepository</summary>

Fork a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `payload` | <code>Repository</code> | Yes | A repository object. This can be left blank. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Repository|error`

**Sample code:**

```ballerina
bitbucket:Repository result = check bitbucketClient->forkRepository("string", "string", {
    'type: "string",
    uuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    full_name: "Sample name",
    is_private: false
});
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "full_name": "Sample name",
  "is_private": false,
  "parent": {
    "type": "string",
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "full_name": "Sample name"
  },
  "scm": "git"
}
```

</details>

<details>
<summary>getRepoInheritanceState</summary>

Retrieve the inheritance state for repository settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RepositoryInheritanceState|error`

**Sample code:**

```ballerina
bitbucket:RepositoryInheritanceState result = check bitbucketClient->getRepoInheritanceState("string", "string");
```

**Sample response:**

```json
{
  "type": "string"
}
```

</details>

<details>
<summary>setRepoInheritanceState</summary>

Set the inheritance state for repository settings.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->setRepoInheritanceState("string", "string");
```

</details>

<details>
<summary>listGroupPermissionsForRepository</summary>

List explicit group permissions for a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedRepositoryGroupPermissions|error`

**Sample code:**

```ballerina
bitbucket:PaginatedRepositoryGroupPermissions result = check bitbucketClient->listGroupPermissionsForRepository("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "permission": "read",
      "group": {
        "type": "string"
      }
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>getGroupPermissionForRepository</summary>

Get an explicit group permission for a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupSlug` | <code>string</code> | Yes | Slug of the requested group. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RepositoryGroupPermission|error`

**Sample code:**

```ballerina
bitbucket:RepositoryGroupPermission result = check bitbucketClient->getGroupPermissionForRepository("string", "string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "permission": "read",
  "group": {
    "type": "string",
    "owner": {
      "type": "string"
    },
    "workspace": {
      "type": "string"
    }
  },
  "repository": {
    "type": "string",
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "full_name": "Sample name"
  }
}
```

</details>

<details>
<summary>updateGroupPermissionForRepository</summary>

Update an explicit group permission for a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupSlug` | <code>string</code> | Yes | Slug of the requested group. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `payload` | <code>RepoPermissionUpdate</code> | Yes | The permission to grant. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RepositoryGroupPermission|error`

**Sample code:**

```ballerina
bitbucket:RepositoryGroupPermission result = check bitbucketClient->updateGroupPermissionForRepository("string", "string", "string", {
    permission: "read"
});
```

**Sample response:**

```json
{
  "type": "string",
  "permission": "read",
  "group": {
    "type": "string",
    "owner": {
      "type": "string"
    },
    "workspace": {
      "type": "string"
    }
  },
  "repository": {
    "type": "string",
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "full_name": "Sample name"
  }
}
```

</details>

<details>
<summary>deleteGroupPermissionForRepository</summary>

Delete an explicit group permission for a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupSlug` | <code>string</code> | Yes | Slug of the requested group. |
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteGroupPermissionForRepository("string", "string", "string");
```

</details>

<details>
<summary>listUserPermissionsForRepository</summary>

List explicit user permissions for a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedRepositoryUserPermissions|error`

**Sample code:**

```ballerina
bitbucket:PaginatedRepositoryUserPermissions result = check bitbucketClient->listUserPermissionsForRepository("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "permission": "read",
      "user": {
        "type": "string"
      }
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>getUserPermissionForRepository</summary>

Get an explicit user permission for a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `selectedUserId` | <code>string</code> | Yes | This can either be the UUID of the account, surrounded by curly-braces, for. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RepositoryUserPermission|error`

**Sample code:**

```ballerina
bitbucket:RepositoryUserPermission result = check bitbucketClient->getUserPermissionForRepository("string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "permission": "read",
  "user": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  },
  "repository": {
    "type": "string",
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "full_name": "Sample name"
  }
}
```

</details>

<details>
<summary>updateUserPermissionForRepository</summary>

Update an explicit user permission for a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `selectedUserId` | <code>string</code> | Yes | This can either be the UUID of the account, surrounded by curly-braces, for. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `payload` | <code>RepoPermissionUpdate</code> | Yes | The permission to grant. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RepositoryUserPermission|error`

**Sample code:**

```ballerina
bitbucket:RepositoryUserPermission result = check bitbucketClient->updateUserPermissionForRepository("string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", {
    permission: "read"
});
```

**Sample response:**

```json
{
  "type": "string",
  "permission": "read",
  "user": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  },
  "repository": {
    "type": "string",
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "full_name": "Sample name"
  }
}
```

</details>

<details>
<summary>deleteUserPermissionForRepository</summary>

Delete an explicit user permission for a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `selectedUserId` | <code>string</code> | Yes | This can either be the UUID of the account, surrounded by curly-braces, for. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteUserPermissionForRepository("string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

</details>

<details>
<summary>getRepositoryApplicationProperty</summary>

**Deprecated.** Get a repository application property.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | The repository container; either the workspace slug or the UUID in curly braces. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `appKey` | <code>string</code> | Yes | The key of the Connect app. |
| `propertyName` | <code>string</code> | Yes | The name of the property. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ApplicationProperty|error`

**Sample code:**

```ballerina
bitbucket:ApplicationProperty result = check bitbucketClient->getRepositoryApplicationProperty("string", "string", "string", "Sample name");
```

**Sample response:**

```json
{
  "_attributes": [
    "public"
  ]
}
```

</details>

<details>
<summary>updateRepositoryApplicationProperty</summary>

**Deprecated.** Update a repository application property.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | The repository container; either the workspace slug or the UUID in curly braces. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `appKey` | <code>string</code> | Yes | The key of the Connect app. |
| `propertyName` | <code>string</code> | Yes | The name of the property. |
| `payload` | <code>ApplicationProperty</code> | Yes | The application property to create or update. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->updateRepositoryApplicationProperty("string", "string", "string", "Sample name", {
    _attributes: ["public"]
});
```

</details>

<details>
<summary>deleteRepositoryApplicationProperty</summary>

**Deprecated.** Delete a repository application property.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | The repository container; either the workspace slug or the UUID in curly braces. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `appKey` | <code>string</code> | Yes | The key of the Connect app. |
| `propertyName` | <code>string</code> | Yes | The name of the property. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteRepositoryApplicationProperty("string", "string", "string", "Sample name");
```

</details>

<details>
<summary>listRepositoriesWatchers</summary>

List repositories watchers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedAccounts|error`

**Sample code:**

```ballerina
bitbucket:PaginatedAccounts result = check bitbucketClient->listRepositoriesWatchers("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "created_on": "string",
      "display_name": "Sample name"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

#### Pipelines and deployments

<details>
<summary>listDeployments</summary>

List deployments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedDeployments|error`

**Sample code:**

```ballerina
bitbucket:PaginatedDeployments result = check bitbucketClient->listDeployments("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "state": {
        "type": "string"
      }
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>getDeployment</summary>

Get a deployment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `deploymentUuid` | <code>string</code> | Yes | The deployment UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Deployment|error`

**Sample code:**

```ballerina
bitbucket:Deployment result = check bitbucketClient->getDeployment("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "state": {
    "type": "string"
  },
  "environment": {
    "type": "string",
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "name": "Sample name"
  },
  "release": {
    "type": "string",
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "name": "Sample name"
  }
}
```

</details>

<details>
<summary>listVariablesForEnvironment</summary>

List variables for an environment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `environmentUuid` | <code>string</code> | Yes | The environment. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedDeploymentVariable|error`

**Sample code:**

```ballerina
bitbucket:PaginatedDeploymentVariable result = check bitbucketClient->listVariablesForEnvironment("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "key": "string"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>createVariableForEnvironment</summary>

Create a variable for an environment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `environmentUuid` | <code>string</code> | Yes | The environment. |
| `payload` | <code>DeploymentVariable</code> | Yes | The variable to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeploymentVariable|error`

**Sample code:**

```ballerina
bitbucket:DeploymentVariable result = check bitbucketClient->createVariableForEnvironment("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    'type: "string",
    uuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    'key: "string",
    value: "string"
});
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "key": "string",
  "value": "string",
  "secured": false
}
```

</details>

<details>
<summary>updateVariableForEnvironment</summary>

Update a variable for an environment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `environmentUuid` | <code>string</code> | Yes | The environment. |
| `variableUuid` | <code>string</code> | Yes | The UUID of the variable to update. |
| `payload` | <code>DeploymentVariable</code> | Yes | The updated deployment variable. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeploymentVariable|error`

**Sample code:**

```ballerina
bitbucket:DeploymentVariable result = check bitbucketClient->updateVariableForEnvironment("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    'type: "string",
    uuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    'key: "string",
    value: "string"
});
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "key": "string",
  "value": "string",
  "secured": false
}
```

</details>

<details>
<summary>deleteVariableForEnvironment</summary>

Delete a variable for an environment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `environmentUuid` | <code>string</code> | Yes | The environment. |
| `variableUuid` | <code>string</code> | Yes | The UUID of the variable to delete. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteVariableForEnvironment("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</details>

<details>
<summary>listEnvironments</summary>

List environments.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedEnvironments|error`

**Sample code:**

```ballerina
bitbucket:PaginatedEnvironments result = check bitbucketClient->listEnvironments("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "name": "Sample name"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>createEnvironment</summary>

Create an environment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `payload` | <code>DeploymentEnvironment</code> | Yes | The environment to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeploymentEnvironment|error`

**Sample code:**

```ballerina
bitbucket:DeploymentEnvironment result = check bitbucketClient->createEnvironment("string", "string", {
    'type: "string",
    uuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    name: "Sample name"
});
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "Sample name"
}
```

</details>

<details>
<summary>getEnvironment</summary>

Get an environment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `environmentUuid` | <code>string</code> | Yes | The environment UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `DeploymentEnvironment|error`

**Sample code:**

```ballerina
bitbucket:DeploymentEnvironment result = check bitbucketClient->getEnvironment("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "Sample name"
}
```

</details>

<details>
<summary>deleteEnvironment</summary>

Delete an environment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `environmentUuid` | <code>string</code> | Yes | The environment UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteEnvironment("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</details>

<details>
<summary>updateEnvironment</summary>

Update an environment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `environmentUuid` | <code>string</code> | Yes | The environment UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->updateEnvironment("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</details>

<details>
<summary>listPipelines</summary>

List pipelines.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `triggerType` | <code>"PUSH"&#124;"MANUAL"&#124;"SCHEDULED"&#124;"PARENT_STEP"</code> | No | The trigger type to filter by. |
| `creatorUuid` | <code>string</code> | No | The UUID of the creator of the pipeline to filter by. |
| `targetSelectorType` | <code>"BRANCH"&#124;"TAG"&#124;"CUSTOM"&#124;"PULLREQUESTS"&#124;"DEFAULT"</code> | No | The type of pipeline to filter by. |
| `sort` | <code>"creator.uuid"&#124;"created_on"&#124;"run_creation_date"</code> | No | The attribute name to sort on. |
| `targetCommitHash` | <code>string</code> | No | The revision to filter by. |
| `targetRefType` | <code>"BRANCH"&#124;"TAG"&#124;"ANNOTATED_TAG"</code> | No | The type of the reference to filter by. |
| `createdOn` | <code>string</code> | No | The creation date to filter by. |
| `targetBranch` | <code>string</code> | No | The name of the branch to filter by. |
| `targetRefName` | <code>string</code> | No | The reference name to filter by. |
| `targetSelectorPattern` | <code>string</code> | No | The pipeline pattern to filter by. |
| `page` | <code>int:Signed32</code> | No | The page number of elements to retrieve. Defaults to `1`. |
| `pagelen` | <code>int:Signed32</code> | No | The maximum number of results to return. Defaults to `10`. |
| `status` | <code>"PARSING"&#124;"PENDING"&#124;"PAUSED"&#124;"HALTED"&#124;"BUILDING"&#124;"ERROR"&#124;"PASSED"&#124;"FAILED"&#124;"STOPPED"&#124;"UNKNOWN"</code> | No | The pipeline status to filter by. |

**Returns:** `PaginatedPipelines|error`

**Sample code:**

```ballerina
bitbucket:PaginatedPipelines result = check bitbucketClient->listPipelines("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "build_number": 1
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>runPipeline</summary>

Run a pipeline.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `payload` | <code>Pipeline</code> | Yes | The pipeline to initiate. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `targetBranchToCreate` | <code>string</code> | No | Optional branch name to create from the requested branch or commit target. |
| `mergeDefaults` | <code>boolean</code> | No | Whether to merge repository-level defaults into the supplied YAML. Defaults to false. Defaults to `false`. |

**Returns:** `Pipeline|error`

**Sample code:**

```ballerina
bitbucket:Pipeline result = check bitbucketClient->runPipeline("string", "string", {
    'type: "string",
    uuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    build_number: 1,
    creator: {
        'type: "string",
        created_on: "string",
        display_name: "Sample name"
    }
});
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "build_number": 1,
  "creator": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  },
  "repository": {
    "type": "string",
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "full_name": "Sample name"
  },
  "target": {
    "type": "string"
  }
}
```

</details>

<details>
<summary>listCaches</summary>

List caches.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | The account. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedPipelineCaches|error`

**Sample code:**

```ballerina
bitbucket:PaginatedPipelineCaches result = check bitbucketClient->listCaches("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "pipeline_uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>clearRepoCaches</summary>

Delete caches.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | The account. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `name` | <code>string</code> | Yes | The cache name. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->clearRepoCaches("string", "string", name = "Sample name");
```

</details>

<details>
<summary>deleteCache</summary>

Delete a cache.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | The account. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `cacheUuid` | <code>string</code> | Yes | The UUID of the cache to delete. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteCache("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</details>

<details>
<summary>getCacheContentUri</summary>

Get cache content URI.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | The account. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `cacheUuid` | <code>string</code> | Yes | The UUID of the cache. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineCacheContentUri|error`

**Sample code:**

```ballerina
bitbucket:PipelineCacheContentUri result = check bitbucketClient->getCacheContentUri("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "uri": "string"
}
```

</details>

<details>
<summary>listRepoRunners</summary>

Get repository runners.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedPipelineRunners|error`

**Sample code:**

```ballerina
bitbucket:PaginatedPipelineRunners result = check bitbucketClient->listRepoRunners("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "name": "Sample name"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>createRepositoryRunner</summary>

Create repository runner.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineRunner|error`

**Sample code:**

```ballerina
bitbucket:PipelineRunner result = check bitbucketClient->createRepositoryRunner("string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "Sample name",
  "labels": [
    "string"
  ],
  "state": {
    "type": "string",
    "status": "UNREGISTERED",
    "version": {
      "type": "string"
    }
  },
  "created_on": "string"
}
```

</details>

<details>
<summary>getRepoRunnerByUuid</summary>

Get repository runner.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `runnerUuid` | <code>string</code> | Yes | The runner uuid. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineRunner|error`

**Sample code:**

```ballerina
bitbucket:PipelineRunner result = check bitbucketClient->getRepoRunnerByUuid("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "Sample name",
  "labels": [
    "string"
  ],
  "state": {
    "type": "string",
    "status": "UNREGISTERED",
    "version": {
      "type": "string"
    }
  },
  "created_on": "string"
}
```

</details>

<details>
<summary>updateRepositoryRunner</summary>

Update repository runner.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `runnerUuid` | <code>string</code> | Yes | The runner uuid. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineRunner|error`

**Sample code:**

```ballerina
bitbucket:PipelineRunner result = check bitbucketClient->updateRepositoryRunner("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "Sample name",
  "labels": [
    "string"
  ],
  "state": {
    "type": "string",
    "status": "UNREGISTERED",
    "version": {
      "type": "string"
    }
  },
  "created_on": "string"
}
```

</details>

<details>
<summary>deleteRepositoryRunner</summary>

Delete repository runner.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `runnerUuid` | <code>string</code> | Yes | The runner uuid. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteRepositoryRunner("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</details>

<details>
<summary>getPipeline</summary>

Get a pipeline.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `pipelineUuid` | <code>string</code> | Yes | The pipeline UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Pipeline|error`

**Sample code:**

```ballerina
bitbucket:Pipeline result = check bitbucketClient->getPipeline("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "build_number": 1,
  "creator": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  },
  "repository": {
    "type": "string",
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "full_name": "Sample name"
  },
  "target": {
    "type": "string"
  }
}
```

</details>

<details>
<summary>listStepsForPipeline</summary>

List steps for a pipeline.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `pipelineUuid` | <code>string</code> | Yes | The UUID of the pipeline. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedPipelineSteps|error`

**Sample code:**

```ballerina
bitbucket:PaginatedPipelineSteps result = check bitbucketClient->listStepsForPipeline("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "started_on": "string"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>getStepPipeline</summary>

Get a step of a pipeline.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `pipelineUuid` | <code>string</code> | Yes | The UUID of the pipeline. |
| `stepUuid` | <code>string</code> | Yes | The UUID of the step. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineStep|error`

**Sample code:**

```ballerina
bitbucket:PipelineStep result = check bitbucketClient->getStepPipeline("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "started_on": "string",
  "completed_on": "string",
  "state": {
    "type": "string"
  },
  "image": {
    "password": "string",
    "name": "Sample name",
    "email": "user@example.com"
  }
}
```

</details>

<details>
<summary>getLogFileForStep</summary>

Get log file for a step.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `pipelineUuid` | <code>string</code> | Yes | The UUID of the pipeline. |
| `stepUuid` | <code>string</code> | Yes | The UUID of the step. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->getLogFileForStep("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</details>

<details>
<summary>getPipelineStepContainerLog</summary>

Get the logs for the build container or a service container for a given step of a pipeline.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `pipelineUuid` | <code>string</code> | Yes | The UUID of the pipeline. |
| `stepUuid` | <code>string</code> | Yes | The UUID of the step. |
| `logUuid` | <code>string</code> | Yes | For the main build container specify the step UUID; for a service container specify the service container UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->getPipelineStepContainerLog("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</details>

<details>
<summary>getPipelineStepTestReportSummary</summary>

Get a summary of test reports for a given step of a pipeline.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `pipelineUuid` | <code>string</code> | Yes | The UUID of the pipeline. |
| `stepUuid` | <code>string</code> | Yes | The UUID of the step. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->getPipelineStepTestReportSummary("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</details>

<details>
<summary>getTestCasesForStepPipeline</summary>

Get test cases for a given step of a pipeline.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `pipelineUuid` | <code>string</code> | Yes | The UUID of the pipeline. |
| `stepUuid` | <code>string</code> | Yes | The UUID of the step. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->getTestCasesForStepPipeline("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</details>

<details>
<summary>getPipelineTestCaseReasons</summary>

Get test case reasons (output) for a given test case in a step of a pipeline.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `pipelineUuid` | <code>string</code> | Yes | The UUID of the pipeline. |
| `stepUuid` | <code>string</code> | Yes | The UUID of the step. |
| `testCaseUuid` | <code>string</code> | Yes | The UUID of the test case. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->getPipelineTestCaseReasons("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</details>

<details>
<summary>stopPipeline</summary>

Stop a pipeline.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `pipelineUuid` | <code>string</code> | Yes | The UUID of the pipeline. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->stopPipeline("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</details>

<details>
<summary>getConfiguration</summary>

Get configuration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | The account. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelinesConfig|error`

**Sample code:**

```ballerina
bitbucket:PipelinesConfig result = check bitbucketClient->getConfiguration("string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "enabled": false,
  "repository": {
    "type": "string",
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "full_name": "Sample name"
  }
}
```

</details>

<details>
<summary>updateConfiguration</summary>

Update configuration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `payload` | <code>PipelinesConfig</code> | Yes | The updated repository pipelines configuration. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelinesConfig|error`

**Sample code:**

```ballerina
bitbucket:PipelinesConfig result = check bitbucketClient->updateConfiguration("string", "string", {
    'type: "string",
    enabled: false,
    repository: {
        'type: "string",
        uuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        full_name: "Sample name"
    }
});
```

**Sample response:**

```json
{
  "type": "string",
  "enabled": false,
  "repository": {
    "type": "string",
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "full_name": "Sample name"
  }
}
```

</details>

<details>
<summary>updateNextBuildNumber</summary>

Update the next build number.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `payload` | <code>PipelineBuildNumber</code> | Yes | The build number to update. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineBuildNumber|error`

**Sample code:**

```ballerina
bitbucket:PipelineBuildNumber result = check bitbucketClient->updateNextBuildNumber("string", "string", {
    'type: "string",
    next: 1
});
```

**Sample response:**

```json
{
  "type": "string",
  "next": 1
}
```

</details>

<details>
<summary>listSchedules</summary>

List schedules.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedPipelineSchedules|error`

**Sample code:**

```ballerina
bitbucket:PaginatedPipelineSchedules result = check bitbucketClient->listSchedules("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "enabled": false
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>createSchedule</summary>

Create a schedule.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `payload` | <code>PipelineSchedulePostRequestBody</code> | Yes | The schedule to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineSchedule|error`

**Sample code:**

```ballerina
bitbucket:PipelineSchedule result = check bitbucketClient->createSchedule("string", "string", {
    'type: "pipeline_schedule",
    target: {refName: "main", refType: "branch", selector: {'type: "branches", pattern: "main"}},
    cron_pattern: "0 0 12 * * ?",
    enabled: true
});
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "enabled": false,
  "target": {
    "type": "string",
    "ref_type": "branch",
    "ref_name": "Sample name"
  },
  "cron_pattern": "string",
  "created_on": "string"
}
```

</details>

<details>
<summary>getSchedule</summary>

Get a schedule.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `scheduleUuid` | <code>string</code> | Yes | The uuid of the schedule. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineSchedule|error`

**Sample code:**

```ballerina
bitbucket:PipelineSchedule result = check bitbucketClient->getSchedule("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "enabled": false,
  "target": {
    "type": "string",
    "ref_type": "branch",
    "ref_name": "Sample name"
  },
  "cron_pattern": "string",
  "created_on": "string"
}
```

</details>

<details>
<summary>updateSchedule</summary>

Update a schedule.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `scheduleUuid` | <code>string</code> | Yes | The uuid of the schedule. |
| `payload` | <code>PipelineSchedulePutRequestBody</code> | Yes | The schedule to update. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineSchedule|error`

**Sample code:**

```ballerina
bitbucket:PipelineSchedule result = check bitbucketClient->updateSchedule("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    'type: "string",
    enabled: false
});
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "enabled": false,
  "target": {
    "type": "string",
    "ref_type": "branch",
    "ref_name": "Sample name"
  },
  "cron_pattern": "string",
  "created_on": "string"
}
```

</details>

<details>
<summary>deleteSchedule</summary>

Delete a schedule.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `scheduleUuid` | <code>string</code> | Yes | The uuid of the schedule. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteSchedule("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</details>

<details>
<summary>listExecutionsSchedule</summary>

List executions of a schedule.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `scheduleUuid` | <code>string</code> | Yes | The uuid of the schedule. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedPipelineScheduleExecutions|error`

**Sample code:**

```ballerina
bitbucket:PaginatedPipelineScheduleExecutions result = check bitbucketClient->listExecutionsSchedule("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>getSshKeyPair</summary>

Get SSH key pair.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineSshKeyPair|error`

**Sample code:**

```ballerina
bitbucket:PipelineSshKeyPair result = check bitbucketClient->getSshKeyPair("string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "private_key": "string",
  "public_key": "string"
}
```

</details>

<details>
<summary>updateSshKeyPair</summary>

Update SSH key pair.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `payload` | <code>PipelineSshKeyPair</code> | Yes | The created or updated SSH key pair. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineSshKeyPair|error`

**Sample code:**

```ballerina
bitbucket:PipelineSshKeyPair result = check bitbucketClient->updateSshKeyPair("string", "string", {
    'type: "string",
    private_key: "string",
    public_key: "string"
});
```

**Sample response:**

```json
{
  "type": "string",
  "private_key": "string",
  "public_key": "string"
}
```

</details>

<details>
<summary>deleteSshKeyPair</summary>

Delete SSH key pair.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteSshKeyPair("string", "string");
```

</details>

<details>
<summary>listKnownHosts</summary>

List known hosts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedPipelineKnownHosts|error`

**Sample code:**

```ballerina
bitbucket:PaginatedPipelineKnownHosts result = check bitbucketClient->listKnownHosts("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "hostname": "Sample name"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>createKnownHost</summary>

Create a known host.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `payload` | <code>PipelineKnownHost</code> | Yes | The known host to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineKnownHost|error`

**Sample code:**

```ballerina
bitbucket:PipelineKnownHost result = check bitbucketClient->createKnownHost("string", "string", {
    'type: "string",
    uuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    hostname: "Sample name",
    public_key: {
        'type: "string",
        key_type: "string",
        'key: "string"
    }
});
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "hostname": "Sample name",
  "public_key": {
    "type": "string",
    "key_type": "string",
    "key": "string"
  }
}
```

</details>

<details>
<summary>getKnownHost</summary>

Get a known host.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `knownHostUuid` | <code>string</code> | Yes | The UUID of the known host to retrieve. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineKnownHost|error`

**Sample code:**

```ballerina
bitbucket:PipelineKnownHost result = check bitbucketClient->getKnownHost("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "hostname": "Sample name",
  "public_key": {
    "type": "string",
    "key_type": "string",
    "key": "string"
  }
}
```

</details>

<details>
<summary>updateKnownHost</summary>

Update a known host.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `knownHostUuid` | <code>string</code> | Yes | The UUID of the known host to update. |
| `payload` | <code>PipelineKnownHost</code> | Yes | The updated known host. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineKnownHost|error`

**Sample code:**

```ballerina
bitbucket:PipelineKnownHost result = check bitbucketClient->updateKnownHost("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    'type: "string",
    uuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    hostname: "Sample name",
    public_key: {
        'type: "string",
        key_type: "string",
        'key: "string"
    }
});
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "hostname": "Sample name",
  "public_key": {
    "type": "string",
    "key_type": "string",
    "key": "string"
  }
}
```

</details>

<details>
<summary>deleteKnownHost</summary>

Delete a known host.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `knownHostUuid` | <code>string</code> | Yes | The UUID of the known host to delete. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteKnownHost("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</details>

<details>
<summary>listVariablesForRepository</summary>

List variables for a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedPipelineVariables|error`

**Sample code:**

```ballerina
bitbucket:PaginatedPipelineVariables result = check bitbucketClient->listVariablesForRepository("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "key": "string"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>createVariableForRepository</summary>

Create a variable for a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `payload` | <code>PipelineVariable</code> | Yes | The variable to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineVariable|error`

**Sample code:**

```ballerina
bitbucket:PipelineVariable result = check bitbucketClient->createVariableForRepository("string", "string", {
    'type: "string",
    uuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    'key: "string",
    value: "string"
});
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "key": "string",
  "value": "string",
  "secured": false
}
```

</details>

<details>
<summary>getVariableForRepository</summary>

Get a variable for a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `variableUuid` | <code>string</code> | Yes | The UUID of the variable to retrieve. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineVariable|error`

**Sample code:**

```ballerina
bitbucket:PipelineVariable result = check bitbucketClient->getVariableForRepository("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "key": "string",
  "value": "string",
  "secured": false
}
```

</details>

<details>
<summary>updateVariableForRepository</summary>

Update a variable for a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `variableUuid` | <code>string</code> | Yes | The UUID of the variable to update. |
| `payload` | <code>PipelineVariable</code> | Yes | The updated variable. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineVariable|error`

**Sample code:**

```ballerina
bitbucket:PipelineVariable result = check bitbucketClient->updateVariableForRepository("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    'type: "string",
    uuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    'key: "string",
    value: "string"
});
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "key": "string",
  "value": "string",
  "secured": false
}
```

</details>

<details>
<summary>deleteVariableForRepository</summary>

Delete a variable for a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `repoSlug` | <code>string</code> | Yes | The repository. |
| `variableUuid` | <code>string</code> | Yes | The UUID of the variable to delete. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteVariableForRepository("string", "string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</details>

<details>
<summary>listVariablesForAccount</summary>

**Deprecated.** List variables for an account.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | The account. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedPipelineVariables|error`

**Sample code:**

```ballerina
bitbucket:PaginatedPipelineVariables result = check bitbucketClient->listVariablesForAccount("Sample name");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "key": "string"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>createTeamPipelineVariable</summary>

**Deprecated.** Create a variable for a team.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | The account. |
| `payload` | <code>PipelineVariable</code> | Yes | The variable to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineVariable|error`

**Sample code:**

```ballerina
bitbucket:PipelineVariable result = check bitbucketClient->createTeamPipelineVariable("Sample name", {
    'type: "string",
    uuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    'key: "string",
    value: "string"
});
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "key": "string",
  "value": "string",
  "secured": false
}
```

</details>

<details>
<summary>getVariableForTeam</summary>

**Deprecated.** Get a variable for a team.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | The account. |
| `variableUuid` | <code>string</code> | Yes | The UUID of the variable to retrieve. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineVariable|error`

**Sample code:**

```ballerina
bitbucket:PipelineVariable result = check bitbucketClient->getVariableForTeam("Sample name", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "key": "string",
  "value": "string",
  "secured": false
}
```

</details>

<details>
<summary>updateVariableForTeam</summary>

**Deprecated.** Update a variable for a team.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | The account. |
| `variableUuid` | <code>string</code> | Yes | The UUID of the variable. |
| `payload` | <code>PipelineVariable</code> | Yes | The updated variable. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineVariable|error`

**Sample code:**

```ballerina
bitbucket:PipelineVariable result = check bitbucketClient->updateVariableForTeam("Sample name", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    'type: "string",
    uuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    'key: "string",
    value: "string"
});
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "key": "string",
  "value": "string",
  "secured": false
}
```

</details>

<details>
<summary>deleteVariableForTeam</summary>

**Deprecated.** Delete a variable for a team.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | The account. |
| `variableUuid` | <code>string</code> | Yes | The UUID of the variable to delete. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteVariableForTeam("Sample name", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</details>

<details>
<summary>listVariablesForUser</summary>

**Deprecated.** List variables for a user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `selectedUser` | <code>string</code> | Yes | Either the UUID of the account surrounded by curly-braces, for example `{account UUID}`, OR an Atlassian Account ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedPipelineVariables|error`

**Sample code:**

```ballerina
bitbucket:PaginatedPipelineVariables result = check bitbucketClient->listVariablesForUser("string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "key": "string"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>createUserPipelineVariable</summary>

**Deprecated.** Create a variable for a user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `selectedUser` | <code>string</code> | Yes | Either the UUID of the account surrounded by curly-braces, for example `{account UUID}`, OR an Atlassian Account ID. |
| `payload` | <code>PipelineVariable</code> | Yes | The variable to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineVariable|error`

**Sample code:**

```ballerina
bitbucket:PipelineVariable result = check bitbucketClient->createUserPipelineVariable("string", {
    'type: "string",
    uuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    'key: "string",
    value: "string"
});
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "key": "string",
  "value": "string",
  "secured": false
}
```

</details>

<details>
<summary>getVariableForUser</summary>

**Deprecated.** Get a variable for a user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `selectedUser` | <code>string</code> | Yes | Either the UUID of the account surrounded by curly-braces, for example `{account UUID}`, OR an Atlassian Account ID. |
| `variableUuid` | <code>string</code> | Yes | The UUID of the variable to retrieve. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineVariable|error`

**Sample code:**

```ballerina
bitbucket:PipelineVariable result = check bitbucketClient->getVariableForUser("string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "key": "string",
  "value": "string",
  "secured": false
}
```

</details>

<details>
<summary>updateVariableForUser</summary>

**Deprecated.** Update a variable for a user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `selectedUser` | <code>string</code> | Yes | Either the UUID of the account surrounded by curly-braces, for example `{account UUID}`, OR an Atlassian Account ID. |
| `variableUuid` | <code>string</code> | Yes | The UUID of the variable. |
| `payload` | <code>PipelineVariable</code> | Yes | The updated variable. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineVariable|error`

**Sample code:**

```ballerina
bitbucket:PipelineVariable result = check bitbucketClient->updateVariableForUser("string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    'type: "string",
    uuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    'key: "string",
    value: "string"
});
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "key": "string",
  "value": "string",
  "secured": false
}
```

</details>

<details>
<summary>deleteVariableForUser</summary>

**Deprecated.** Delete a variable for a user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `selectedUser` | <code>string</code> | Yes | Either the UUID of the account surrounded by curly-braces, for example `{account UUID}`, OR an Atlassian Account ID. |
| `variableUuid` | <code>string</code> | Yes | The UUID of the variable to delete. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteVariableForUser("string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</details>

<details>
<summary>getPipelinesOidcConfiguration</summary>

Get OpenID configuration for OIDC in Pipelines.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->getPipelinesOidcConfiguration("string");
```

</details>

<details>
<summary>getKeysForOidcInPipelines</summary>

Get keys for OIDC in Pipelines.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->getKeysForOidcInPipelines("string");
```

</details>

<details>
<summary>listWorkspaceRunners</summary>

Get workspace runners.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedPipelineRunners|error`

**Sample code:**

```ballerina
bitbucket:PaginatedPipelineRunners result = check bitbucketClient->listWorkspaceRunners("string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "name": "Sample name"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>createWorkspaceRunner</summary>

Create workspace runner.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineRunner|error`

**Sample code:**

```ballerina
bitbucket:PipelineRunner result = check bitbucketClient->createWorkspaceRunner("string");
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "Sample name",
  "labels": [
    "string"
  ],
  "state": {
    "type": "string",
    "status": "UNREGISTERED",
    "version": {
      "type": "string"
    }
  },
  "created_on": "string"
}
```

</details>

<details>
<summary>getWorkspaceRunnerByUuid</summary>

Get workspace runner.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `runnerUuid` | <code>string</code> | Yes | The runner uuid. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineRunner|error`

**Sample code:**

```ballerina
bitbucket:PipelineRunner result = check bitbucketClient->getWorkspaceRunnerByUuid("string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "Sample name",
  "labels": [
    "string"
  ],
  "state": {
    "type": "string",
    "status": "UNREGISTERED",
    "version": {
      "type": "string"
    }
  },
  "created_on": "string"
}
```

</details>

<details>
<summary>updateWorkspaceRunner</summary>

Update workspace runner.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `runnerUuid` | <code>string</code> | Yes | The runner uuid. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineRunner|error`

**Sample code:**

```ballerina
bitbucket:PipelineRunner result = check bitbucketClient->updateWorkspaceRunner("string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "Sample name",
  "labels": [
    "string"
  ],
  "state": {
    "type": "string",
    "status": "UNREGISTERED",
    "version": {
      "type": "string"
    }
  },
  "created_on": "string"
}
```

</details>

<details>
<summary>deleteWorkspaceRunner</summary>

Delete workspace runner.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `runnerUuid` | <code>string</code> | Yes | The runner uuid. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteWorkspaceRunner("string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</details>

<details>
<summary>listVariablesForWorkspace</summary>

List variables for a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedPipelineVariables|error`

**Sample code:**

```ballerina
bitbucket:PaginatedPipelineVariables result = check bitbucketClient->listVariablesForWorkspace("string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "key": "string"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>createVariableForWorkspace</summary>

Create a variable for a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `payload` | <code>PipelineVariable</code> | Yes | The variable to create. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineVariable|error`

**Sample code:**

```ballerina
bitbucket:PipelineVariable result = check bitbucketClient->createVariableForWorkspace("string", {
    'type: "string",
    uuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    'key: "string",
    value: "string"
});
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "key": "string",
  "value": "string",
  "secured": false
}
```

</details>

<details>
<summary>getVariableForWorkspace</summary>

Get variable for a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `variableUuid` | <code>string</code> | Yes | The UUID of the variable to retrieve. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineVariable|error`

**Sample code:**

```ballerina
bitbucket:PipelineVariable result = check bitbucketClient->getVariableForWorkspace("string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "key": "string",
  "value": "string",
  "secured": false
}
```

</details>

<details>
<summary>updateVariableForWorkspace</summary>

Update variable for a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `variableUuid` | <code>string</code> | Yes | The UUID of the variable. |
| `payload` | <code>PipelineVariable</code> | Yes | The updated variable. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PipelineVariable|error`

**Sample code:**

```ballerina
bitbucket:PipelineVariable result = check bitbucketClient->updateVariableForWorkspace("string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", {
    'type: "string",
    uuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    'key: "string",
    value: "string"
});
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "key": "string",
  "value": "string",
  "secured": false
}
```

</details>

<details>
<summary>deleteVariableForWorkspace</summary>

Delete a variable for a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID surrounded by curly-braces, for example `{workspace UUID}`. |
| `variableUuid` | <code>string</code> | Yes | The UUID of the variable to delete. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteVariableForWorkspace("string", "3fa85f64-5717-4562-b3fc-2c963f66afa6");
```

</details>

#### Webhooks

<details>
<summary>listWebhooksForRepository</summary>

List webhooks for a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedWebhookSubscriptions|error`

**Sample code:**

```ballerina
bitbucket:PaginatedWebhookSubscriptions result = check bitbucketClient->listWebhooksForRepository("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "url": "https://example.com/resource"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>createWebhookForRepository</summary>

Create a webhook for a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `WebhookSubscription|error`

**Sample code:**

```ballerina
bitbucket:WebhookSubscription result = check bitbucketClient->createWebhookForRepository("string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "url": "https://example.com/resource",
  "description": "Sample description",
  "subject_type": "repository",
  "subject": {
    "type": "string"
  }
}
```

</details>

<details>
<summary>getWebhookForRepository</summary>

Get a webhook for a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `uid` | <code>string</code> | Yes | Installed webhook's ID. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `WebhookSubscription|error`

**Sample code:**

```ballerina
bitbucket:WebhookSubscription result = check bitbucketClient->getWebhookForRepository("string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "url": "https://example.com/resource",
  "description": "Sample description",
  "subject_type": "repository",
  "subject": {
    "type": "string"
  }
}
```

</details>

<details>
<summary>updateWebhookForRepository</summary>

Update a webhook for a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `uid` | <code>string</code> | Yes | Installed webhook's ID. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `WebhookSubscription|error`

**Sample code:**

```ballerina
bitbucket:WebhookSubscription result = check bitbucketClient->updateWebhookForRepository("string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "url": "https://example.com/resource",
  "description": "Sample description",
  "subject_type": "repository",
  "subject": {
    "type": "string"
  }
}
```

</details>

<details>
<summary>deleteWebhookForRepository</summary>

Delete a webhook for a repository.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `uid` | <code>string</code> | Yes | Installed webhook's ID. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteWebhookForRepository("string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

</details>

<details>
<summary>listWebhooksForWorkspace</summary>

List webhooks for a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedWebhookSubscriptions|error`

**Sample code:**

```ballerina
bitbucket:PaginatedWebhookSubscriptions result = check bitbucketClient->listWebhooksForWorkspace("string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "url": "https://example.com/resource"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>createWebhookForWorkspace</summary>

Create a webhook for a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `WebhookSubscription|error`

**Sample code:**

```ballerina
bitbucket:WebhookSubscription result = check bitbucketClient->createWebhookForWorkspace("string");
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "url": "https://example.com/resource",
  "description": "Sample description",
  "subject_type": "repository",
  "subject": {
    "type": "string"
  }
}
```

</details>

<details>
<summary>getWebhookForWorkspace</summary>

Get a webhook for a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `uid` | <code>string</code> | Yes | Installed webhook's ID. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `WebhookSubscription|error`

**Sample code:**

```ballerina
bitbucket:WebhookSubscription result = check bitbucketClient->getWebhookForWorkspace("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "url": "https://example.com/resource",
  "description": "Sample description",
  "subject_type": "repository",
  "subject": {
    "type": "string"
  }
}
```

</details>

<details>
<summary>updateWebhookForWorkspace</summary>

Update a webhook for a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `uid` | <code>string</code> | Yes | Installed webhook's ID. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `WebhookSubscription|error`

**Sample code:**

```ballerina
bitbucket:WebhookSubscription result = check bitbucketClient->updateWebhookForWorkspace("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "url": "https://example.com/resource",
  "description": "Sample description",
  "subject_type": "repository",
  "subject": {
    "type": "string"
  }
}
```

</details>

<details>
<summary>deleteWebhookForWorkspace</summary>

Delete a webhook for a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `uid` | <code>string</code> | Yes | Installed webhook's ID. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteWebhookForWorkspace("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

</details>

#### Snippets

<details>
<summary>createSnippet</summary>

Create a snippet.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Snippet</code> | Yes | The new snippet object. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Snippet|error`

**Sample code:**

```ballerina
bitbucket:Snippet result = check bitbucketClient->createSnippet({
    'type: "string",
    id: 1,
    title: "string",
    scm: "git"
});
```

**Sample response:**

```json
{
  "type": "string",
  "id": 1,
  "title": "string",
  "scm": "git",
  "created_on": "string",
  "updated_on": "2026-01-15T00:00:00"
}
```

</details>

<details>
<summary>listSnippetsInWorkspace</summary>

List snippets in a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `role` | <code>"owner"&#124;"contributor"&#124;"member"</code> | No | Filter down the result based on the authenticated user's role (`owner`, `contributor`, or `member`). |

**Returns:** `PaginatedSnippets|error`

**Sample code:**

```ballerina
bitbucket:PaginatedSnippets result = check bitbucketClient->listSnippetsInWorkspace("string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "id": 1,
      "title": "string"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>createSnippetForWorkspace</summary>

Create a snippet for a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `payload` | <code>Snippet</code> | Yes | The new snippet object. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Snippet|error`

**Sample code:**

```ballerina
bitbucket:Snippet result = check bitbucketClient->createSnippetForWorkspace("string", {
    'type: "string",
    id: 1,
    title: "string",
    scm: "git"
});
```

**Sample response:**

```json
{
  "type": "string",
  "id": 1,
  "title": "string",
  "scm": "git",
  "created_on": "string",
  "updated_on": "2026-01-15T00:00:00"
}
```

</details>

<details>
<summary>getSnippet</summary>

Get a snippet.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `encodedId` | <code>string</code> | Yes | The snippet id. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Snippet|error`

**Sample code:**

```ballerina
bitbucket:Snippet result = check bitbucketClient->getSnippet("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "id": 1,
  "title": "string",
  "scm": "git",
  "created_on": "string",
  "updated_on": "2026-01-15T00:00:00"
}
```

</details>

<details>
<summary>updateSnippet</summary>

Update a snippet.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `encodedId` | <code>string</code> | Yes | The snippet id. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Snippet|error`

**Sample code:**

```ballerina
bitbucket:Snippet result = check bitbucketClient->updateSnippet("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "id": 1,
  "title": "string",
  "scm": "git",
  "created_on": "string",
  "updated_on": "2026-01-15T00:00:00"
}
```

</details>

<details>
<summary>deleteSnippet</summary>

Delete a snippet.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `encodedId` | <code>string</code> | Yes | The snippet id. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteSnippet("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

</details>

<details>
<summary>listCommentsOnSnippet</summary>

List comments on a snippet.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `encodedId` | <code>string</code> | Yes | The snippet id. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedSnippetComments|error`

**Sample code:**

```ballerina
bitbucket:PaginatedSnippetComments result = check bitbucketClient->listCommentsOnSnippet("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "snippet": {
        "type": "string"
      }
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>createCommentOnSnippet</summary>

Create a comment on a snippet.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `encodedId` | <code>string</code> | Yes | The snippet id. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `payload` | <code>SnippetComment</code> | Yes | The contents of the new comment. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SnippetComment|error`

**Sample code:**

```ballerina
bitbucket:SnippetComment result = check bitbucketClient->createCommentOnSnippet("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", {
    'type: "string",
    snippet: {
        'type: "string",
        id: 1,
        title: "string"
    }
});
```

**Sample response:**

```json
{
  "type": "string",
  "snippet": {
    "type": "string",
    "id": 1,
    "title": "string"
  }
}
```

</details>

<details>
<summary>getCommentOnSnippet</summary>

Get a comment on a snippet.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `commentId` | <code>int</code> | Yes | The id of the comment. |
| `encodedId` | <code>string</code> | Yes | The snippet id. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SnippetComment|error`

**Sample code:**

```ballerina
bitbucket:SnippetComment result = check bitbucketClient->getCommentOnSnippet(1, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "snippet": {
    "type": "string",
    "id": 1,
    "title": "string"
  }
}
```

</details>

<details>
<summary>updateCommentOnSnippet</summary>

Update a comment on a snippet.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `commentId` | <code>int</code> | Yes | The id of the comment. |
| `encodedId` | <code>string</code> | Yes | The snippet id. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `payload` | <code>SnippetComment</code> | Yes | The contents to update the comment to. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SnippetComment|error`

**Sample code:**

```ballerina
bitbucket:SnippetComment result = check bitbucketClient->updateCommentOnSnippet(1, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", {
    'type: "string",
    snippet: {
        'type: "string",
        id: 1,
        title: "string"
    }
});
```

**Sample response:**

```json
{
  "type": "string",
  "snippet": {
    "type": "string",
    "id": 1,
    "title": "string"
  }
}
```

</details>

<details>
<summary>deleteCommentOnSnippet</summary>

Delete a comment on a snippet.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `commentId` | <code>int</code> | Yes | The id of the comment. |
| `encodedId` | <code>string</code> | Yes | The snippet id. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteCommentOnSnippet(1, "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

</details>

<details>
<summary>listSnippetChanges</summary>

List snippet changes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `encodedId` | <code>string</code> | Yes | The snippet id. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedSnippetCommit|error`

**Sample code:**

```ballerina
bitbucket:PaginatedSnippetCommit result = check bitbucketClient->listSnippetChanges("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "hash": "string",
      "date": "2026-01-15T00:00:00"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>getPreviousSnippetChange</summary>

Get a previous snippet change.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `encodedId` | <code>string</code> | Yes | The snippet id. |
| `revision` | <code>string</code> | Yes | The commit's SHA1. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SnippetCommit|error`

**Sample code:**

```ballerina
bitbucket:SnippetCommit result = check bitbucketClient->getPreviousSnippetChange("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "hash": "string",
  "date": "2026-01-15T00:00:00",
  "author": {
    "type": "string",
    "raw": "string",
    "user": {
      "type": "string"
    }
  },
  "committer": {
    "type": "string",
    "raw": "string",
    "user": {
      "type": "string"
    }
  },
  "message": "string"
}
```

</details>

<details>
<summary>getSnippetRawFileAtHead</summary>

Get a snippet's raw file at HEAD.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `encodedId` | <code>string</code> | Yes | The snippet id. |
| `path` | <code>string</code> | Yes | Path to the file. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->getSnippetRawFileAtHead("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", "string");
```

</details>

<details>
<summary>checkIfCurrentUserIsWatchingSnippet</summary>

Check if the current user is watching a snippet.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `encodedId` | <code>string</code> | Yes | The snippet id. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->checkIfCurrentUserIsWatchingSnippet("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

</details>

<details>
<summary>watchSnippet</summary>

Watch a snippet.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `encodedId` | <code>string</code> | Yes | The snippet id. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->watchSnippet("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

</details>

<details>
<summary>stopWatchingSnippet</summary>

Stop watching a snippet.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `encodedId` | <code>string</code> | Yes | The snippet id. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->stopWatchingSnippet("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

</details>

<details>
<summary>listUsersWatchingSnippet</summary>

**Deprecated.** List users watching a snippet.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `encodedId` | <code>string</code> | Yes | The snippet id. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedAccounts|error`

**Sample code:**

```ballerina
bitbucket:PaginatedAccounts result = check bitbucketClient->listUsersWatchingSnippet("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "created_on": "string",
      "display_name": "Sample name"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>getPreviousRevisionSnippet</summary>

Get a previous revision of a snippet.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `encodedId` | <code>string</code> | Yes | The snippet id. |
| `nodeId` | <code>string</code> | Yes | A commit revision (SHA1). |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Snippet|error`

**Sample code:**

```ballerina
bitbucket:Snippet result = check bitbucketClient->getPreviousRevisionSnippet("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "id": 1,
  "title": "string",
  "scm": "git",
  "created_on": "string",
  "updated_on": "2026-01-15T00:00:00"
}
```

</details>

<details>
<summary>updatePreviousRevisionSnippet</summary>

Update a previous revision of a snippet.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `encodedId` | <code>string</code> | Yes | The snippet id. |
| `nodeId` | <code>string</code> | Yes | A commit revision (SHA1). |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Snippet|error`

**Sample code:**

```ballerina
bitbucket:Snippet result = check bitbucketClient->updatePreviousRevisionSnippet("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "id": 1,
  "title": "string",
  "scm": "git",
  "created_on": "string",
  "updated_on": "2026-01-15T00:00:00"
}
```

</details>

<details>
<summary>deletePreviousRevisionSnippet</summary>

Delete a previous revision of a snippet.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `encodedId` | <code>string</code> | Yes | The snippet id. |
| `nodeId` | <code>string</code> | Yes | A commit revision (SHA1). |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deletePreviousRevisionSnippet("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

</details>

<details>
<summary>getSnippetRawFile</summary>

Get a snippet's raw file.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `encodedId` | <code>string</code> | Yes | The snippet id. |
| `nodeId` | <code>string</code> | Yes | A commit revision (SHA1). |
| `path` | <code>string</code> | Yes | Path to the file. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->getSnippetRawFile("3fa85f64-5717-4562-b3fc-2c963f66afa6", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", "string");
```

</details>

<details>
<summary>getSnippetChangesBetweenVersions</summary>

Get snippet changes between versions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `encodedId` | <code>string</code> | Yes | The snippet id. |
| `revision` | <code>string</code> | Yes | A revspec expression. This can simply be a commit SHA1, a ref name, or a compare expression like `staging..production`. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `path` | <code>string</code> | No | When used, only one the diff of the specified file will be returned. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->getSnippetChangesBetweenVersions("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", "string");
```

</details>

<details>
<summary>getSnippetPatchBetweenVersions</summary>

Get snippet patch between versions.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `encodedId` | <code>string</code> | Yes | The snippet id. |
| `revision` | <code>string</code> | Yes | A revspec expression. This can simply be a commit SHA1, a ref name, or a compare expression like `staging..production`. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->getSnippetPatchBetweenVersions("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", "string");
```

</details>

#### Teams

<details>
<summary>searchCodeInTeamRepositories</summary>

**Deprecated.** Search for code in a team's repositories.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `username` | <code>string</code> | Yes | The account to search in; either the username or the UUID in curly braces. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `page` | <code>int:Signed32</code> | No | Which page of the search results to retrieve. Defaults to `1`. |
| `searchQuery` | <code>string</code> | Yes | The search query. |
| `pagelen` | <code>int:Signed32</code> | No | How many search results to retrieve per page. Defaults to `10`. |

**Returns:** `SearchResultPage|error`

**Sample code:**

```ballerina
bitbucket:SearchResultPage result = check bitbucketClient->searchCodeInTeamRepositories("Sample name", searchQuery = "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "query_substituted": false,
  "values": [
    {
      "file": {
        "type": "string"
      },
      "content_match_count": 1,
      "type": "string"
    }
  ],
  "page": 1
}
```

</details>

#### User

<details>
<summary>getCurrentUser</summary>

Get current user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Account|error`

**Sample code:**

```ballerina
bitbucket:Account result = check bitbucketClient->getCurrentUser();
```

**Sample response:**

```json
{
  "type": "string",
  "created_on": "string",
  "display_name": "Sample name",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</details>

<details>
<summary>listEmailAddressesForCurrentUser</summary>

List email addresses for current user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response result = check bitbucketClient->listEmailAddressesForCurrentUser();
```

**Sample response:**

The raw `http:Response`. Read the PDF content with `check result.getBinaryPayload()`.

</details>

<details>
<summary>getEmailAddressForCurrentUser</summary>

Get an email address for current user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `email` | <code>string</code> | Yes | Email address of the user. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response result = check bitbucketClient->getEmailAddressForCurrentUser("user@example.com");
```

**Sample response:**

The raw `http:Response`. Read the PDF content with `check result.getBinaryPayload()`.

</details>

<details>
<summary>listWorkspacesForCurrentUser</summary>

List workspaces for the current user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `administrator` | <code>boolean</code> | No | Filter workspaces based on which ones the caller has admin permissions or not. |
| `sort` | <code>string</code> | No | Name of a response property to sort results (only slug is supported). |

**Returns:** `PaginatedWorkspaceAccess|error`

**Sample code:**

```ballerina
bitbucket:PaginatedWorkspaceAccess result = check bitbucketClient->listWorkspacesForCurrentUser();
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "administrator": false,
      "workspace": {
        "type": "string"
      }
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>getUserPermissionOnWorkspace</summary>

Get user permission on a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `WorkspaceMembership|error`

**Sample code:**

```ballerina
bitbucket:WorkspaceMembership result = check bitbucketClient->getUserPermissionOnWorkspace("string");
```

**Sample response:**

```json
{
  "type": "string",
  "user": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  },
  "workspace": {
    "type": "string",
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "name": "Sample name"
  }
}
```

</details>

<details>
<summary>listUserWorkspaceRepoPermissions</summary>

List repository permissions in a workspace for a user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `q` | <code>string</code> | No | Query string to narrow down the response as per [filtering and sorting](/cloud/bitbucket/rest/intro/#filtering). |
| `sort` | <code>string</code> | No | Name of a response property sort the result by as per [filtering and sorting](/cloud/bitbucket/rest/intro/#filtering). |

**Returns:** `PaginatedRepositoryPermissions|error`

**Sample code:**

```ballerina
bitbucket:PaginatedRepositoryPermissions result = check bitbucketClient->listUserWorkspaceRepoPermissions("string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "permission": "read",
      "user": {
        "type": "string"
      }
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

#### Users

<details>
<summary>getUser</summary>

Get a user.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `selectedUser` | <code>string</code> | Yes | This can either be an Atlassian Account ID OR the UUID of the account,. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Account|error`

**Sample code:**

```ballerina
bitbucket:Account result = check bitbucketClient->getUser("string");
```

**Sample response:**

```json
{
  "type": "string",
  "created_on": "string",
  "display_name": "Sample name",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

</details>

<details>
<summary>getUserApplicationProperty</summary>

**Deprecated.** Get a user application property.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `selectedUser` | <code>string</code> | Yes | Either the UUID of the account surrounded by curly-braces, for example `{account UUID}`, OR an Atlassian Account ID. |
| `appKey` | <code>string</code> | Yes | The key of the Connect app. |
| `propertyName` | <code>string</code> | Yes | The name of the property. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ApplicationProperty|error`

**Sample code:**

```ballerina
bitbucket:ApplicationProperty result = check bitbucketClient->getUserApplicationProperty("string", "string", "Sample name");
```

**Sample response:**

```json
{
  "_attributes": [
    "public"
  ]
}
```

</details>

<details>
<summary>updateUserApplicationProperty</summary>

**Deprecated.** Update a user application property.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `selectedUser` | <code>string</code> | Yes | Either the UUID of the account surrounded by curly-braces, for example `{account UUID}`, OR an Atlassian Account ID. |
| `appKey` | <code>string</code> | Yes | The key of the Connect app. |
| `propertyName` | <code>string</code> | Yes | The name of the property. |
| `payload` | <code>ApplicationProperty</code> | Yes | The application property to create or update. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->updateUserApplicationProperty("string", "string", "Sample name", {
    _attributes: ["public"]
});
```

</details>

<details>
<summary>deleteUserApplicationProperty</summary>

**Deprecated.** Delete a user application property.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `selectedUser` | <code>string</code> | Yes | Either the UUID of the account surrounded by curly-braces, for example `{account UUID}`, OR an Atlassian Account ID. |
| `appKey` | <code>string</code> | Yes | The key of the Connect app. |
| `propertyName` | <code>string</code> | Yes | The name of the property. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteUserApplicationProperty("string", "string", "Sample name");
```

</details>

<details>
<summary>searchCodeInUserRepositories</summary>

**Deprecated.** Search for code in a user's repositories.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `selectedUser` | <code>string</code> | Yes | Either the UUID of the account surrounded by curly-braces, for example `{account UUID}`, OR an Atlassian Account ID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `page` | <code>int:Signed32</code> | No | Which page of the search results to retrieve. Defaults to `1`. |
| `searchQuery` | <code>string</code> | Yes | The search query. |
| `pagelen` | <code>int:Signed32</code> | No | How many search results to retrieve per page. Defaults to `10`. |

**Returns:** `SearchResultPage|error`

**Sample code:**

```ballerina
bitbucket:SearchResultPage result = check bitbucketClient->searchCodeInUserRepositories("string", searchQuery = "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "query_substituted": false,
  "values": [
    {
      "file": {
        "type": "string"
      },
      "content_match_count": 1,
      "type": "string"
    }
  ],
  "page": 1
}
```

</details>

#### User keys

<details>
<summary>listGpgKeys</summary>

List GPG keys.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `selectedUser` | <code>string</code> | Yes | This can either be an Atlassian Account ID OR the UUID of the account,. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedGpgUserKeys|error`

**Sample code:**

```ballerina
bitbucket:PaginatedGpgUserKeys result = check bitbucketClient->listGpgKeys("string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "owner": {
        "type": "string"
      },
      "key": "string"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>addNewGpgKey</summary>

Add a new GPG key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `selectedUser` | <code>string</code> | Yes | This can either be an Atlassian Account ID OR the UUID of the account,. |
| `payload` | <code>GpgAccountKey</code> | Yes | The new GPG key object. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GpgAccountKey|error`

**Sample code:**

```ballerina
bitbucket:GpgAccountKey result = check bitbucketClient->addNewGpgKey("string", {
    'type: "string",
    owner: {
        'type: "string",
        created_on: "string",
        display_name: "Sample name"
    },
    'key: "string",
    key_id: "3fa85f64-5717-4562-b3fc-2c963f66afa6"
});
```

**Sample response:**

```json
{
  "type": "string",
  "owner": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  },
  "key": "string",
  "key_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "fingerprint": "string",
  "parent_fingerprint": "string"
}
```

</details>

<details>
<summary>getGpgKey</summary>

Get a GPG key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fingerprint` | <code>string</code> | Yes | A GPG key fingerprint. |
| `selectedUser` | <code>string</code> | Yes | This can either be an Atlassian Account ID OR the UUID of the account,. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `GpgAccountKey|error`

**Sample code:**

```ballerina
bitbucket:GpgAccountKey result = check bitbucketClient->getGpgKey("string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "owner": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  },
  "key": "string",
  "key_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "fingerprint": "string",
  "parent_fingerprint": "string"
}
```

</details>

<details>
<summary>deleteGpgKey</summary>

Delete a GPG key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fingerprint` | <code>string</code> | Yes | A GPG key fingerprint. |
| `selectedUser` | <code>string</code> | Yes | This can either be an Atlassian Account ID OR the UUID of the account,. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteGpgKey("string", "string");
```

</details>

<details>
<summary>listSshKeys</summary>

List SSH keys.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `selectedUser` | <code>string</code> | Yes | This can either be an Atlassian Account ID OR the UUID of the account,. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedSshUserKeys|error`

**Sample code:**

```ballerina
bitbucket:PaginatedSshUserKeys result = check bitbucketClient->listSshKeys("string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "key": "string"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>addNewSshKey</summary>

Add a new SSH key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `selectedUser` | <code>string</code> | Yes | This can either be an Atlassian Account ID OR the UUID of the account,. |
| `payload` | <code>SshAccountKey</code> | Yes | The new SSH key object. Note that the username property has been deprecated due to [privacy changes](https://developer.atlassian.com/cloud/bitbucket/bitbucket-api-changes-gdpr/#removal-of-usernames-from-user-referencing-apis). |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `expires_on` | <code>string</code> | No | The date or date-time of when the key will expire, in [ISO-8601](https://en.wikipedia.org/wiki/ISO_8601) format. Example: `YYYY-MM-DDTHH:mm:ss.sssZ`. |

**Returns:** `SshAccountKey|error`

**Sample code:**

```ballerina
bitbucket:SshAccountKey result = check bitbucketClient->addNewSshKey("string", {
    'type: "string",
    uuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    'key: "string",
    comment: "string"
});
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "key": "string",
  "comment": "string",
  "label": "string",
  "created_on": "string"
}
```

</details>

<details>
<summary>getSshKey</summary>

Get a SSH key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `keyId` | <code>string</code> | Yes | The SSH key's UUID value. |
| `selectedUser` | <code>string</code> | Yes | This can either be an Atlassian Account ID OR the UUID of the account,. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SshAccountKey|error`

**Sample code:**

```ballerina
bitbucket:SshAccountKey result = check bitbucketClient->getSshKey("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "key": "string",
  "comment": "string",
  "label": "string",
  "created_on": "string"
}
```

</details>

<details>
<summary>updateSshKey</summary>

Update a SSH key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `keyId` | <code>string</code> | Yes | The SSH key's UUID value. |
| `selectedUser` | <code>string</code> | Yes | This can either be an Atlassian Account ID OR the UUID of the account,. |
| `payload` | <code>SshAccountKey</code> | Yes | The updated SSH key object. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `SshAccountKey|error`

**Sample code:**

```ballerina
bitbucket:SshAccountKey result = check bitbucketClient->updateSshKey("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", {
    'type: "string",
    uuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    'key: "string",
    comment: "string"
});
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "key": "string",
  "comment": "string",
  "label": "string",
  "created_on": "string"
}
```

</details>

<details>
<summary>deleteSshKey</summary>

Delete a SSH key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `keyId` | <code>string</code> | Yes | The SSH key's UUID value. |
| `selectedUser` | <code>string</code> | Yes | This can either be an Atlassian Account ID OR the UUID of the account,. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteSshKey("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

</details>

#### Workspaces

<details>
<summary>getWorkspace</summary>

Get a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Workspace|error`

**Sample code:**

```ballerina
bitbucket:Workspace result = check bitbucketClient->getWorkspace("string");
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "Sample name",
  "slug": "string",
  "is_private": false,
  "is_personal": false
}
```

</details>

<details>
<summary>searchForCodeInWorkspace</summary>

**Deprecated.** Search for code in a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | The workspace to search in; either the slug or the UUID in curly braces. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `page` | <code>int:Signed32</code> | No | Which page of the search results to retrieve. Defaults to `1`. |
| `searchQuery` | <code>string</code> | Yes | The search query. |
| `pagelen` | <code>int:Signed32</code> | No | How many search results to retrieve per page. Defaults to `10`. |

**Returns:** `SearchResultPage|error`

**Sample code:**

```ballerina
bitbucket:SearchResultPage result = check bitbucketClient->searchForCodeInWorkspace("string", searchQuery = "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "query_substituted": false,
  "values": [
    {
      "file": {
        "type": "string"
      },
      "content_match_count": 1,
      "type": "string"
    }
  ],
  "page": 1
}
```

</details>

<details>
<summary>getWorkspaceSystemGpgPublicKey</summary>

Get the workspace system GPG public key(s).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->getWorkspaceSystemGpgPublicKey("string");
```

</details>

#### Workspace members and permissions

<details>
<summary>listUsersInWorkspace</summary>

List users in a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedWorkspaceMemberships|error`

**Sample code:**

```ballerina
bitbucket:PaginatedWorkspaceMemberships result = check bitbucketClient->listUsersInWorkspace("string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "user": {
        "type": "string"
      },
      "workspace": {
        "type": "string"
      }
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>getUserMembershipForWorkspace</summary>

Get user membership for a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `member` | <code>string</code> | Yes | Member's UUID or Atlassian ID. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `WorkspaceMembership|error`

**Sample code:**

```ballerina
bitbucket:WorkspaceMembership result = check bitbucketClient->getUserMembershipForWorkspace("string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "user": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  },
  "workspace": {
    "type": "string",
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "name": "Sample name"
  }
}
```

</details>

<details>
<summary>listUserPermissionsInWorkspace</summary>

List user permissions in a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `q` | <code>string</code> | No | Query string to narrow down the response as per [filtering and sorting](/cloud/bitbucket/rest/intro/#filtering). |

**Returns:** `PaginatedWorkspaceMemberships|error`

**Sample code:**

```ballerina
bitbucket:PaginatedWorkspaceMemberships result = check bitbucketClient->listUserPermissionsInWorkspace("string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "user": {
        "type": "string"
      },
      "workspace": {
        "type": "string"
      }
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>listWorkspaceRepoPermissions</summary>

List all repository permissions for a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `q` | <code>string</code> | No | Query string to narrow down the response as per [filtering and sorting](/cloud/bitbucket/rest/intro/#filtering). |
| `sort` | <code>string</code> | No | Name of a response property sort the result by as per [filtering and sorting](/cloud/bitbucket/rest/intro/#sorting-query-results). |

**Returns:** `PaginatedRepositoryPermissions|error`

**Sample code:**

```ballerina
bitbucket:PaginatedRepositoryPermissions result = check bitbucketClient->listWorkspaceRepoPermissions("string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "permission": "read",
      "user": {
        "type": "string"
      }
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>listRepositoryPermissionsForWorkspace</summary>

List a repository permissions for a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoSlug` | <code>string</code> | Yes | This can either be the repository slug or the UUID of the repository,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |
| `q` | <code>string</code> | No | Query string to narrow down the response as per [filtering and sorting](/cloud/bitbucket/rest/intro/#filtering). |
| `sort` | <code>string</code> | No | Name of a response property sort the result by as per [filtering and sorting](/cloud/bitbucket/rest/intro/#sorting-query-results). |

**Returns:** `PaginatedRepositoryPermissions|error`

**Sample code:**

```ballerina
bitbucket:PaginatedRepositoryPermissions result = check bitbucketClient->listRepositoryPermissionsForWorkspace("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "permission": "read",
      "user": {
        "type": "string"
      }
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

#### Projects

<details>
<summary>listProjectsInWorkspace</summary>

List projects in a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedProjects|error`

**Sample code:**

```ballerina
bitbucket:PaginatedProjects result = check bitbucketClient->listProjectsInWorkspace("string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "key": "string"
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>createProjectInWorkspace</summary>

Create a project in a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `payload` | <code>Project</code> | Yes | Request payload containing the project to submit. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Project|error`

**Sample code:**

```ballerina
bitbucket:Project result = check bitbucketClient->createProjectInWorkspace("string", {
    'type: "string",
    uuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    'key: "string",
    owner: {
        'type: "string",
        created_on: "string",
        display_name: "Sample name"
    }
});
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "key": "string",
  "owner": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  },
  "name": "Sample name",
  "description": "Sample description"
}
```

</details>

<details>
<summary>getProjectForWorkspace</summary>

Get a project for a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The project in question. This is the actual `key` assigned. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Project|error`

**Sample code:**

```ballerina
bitbucket:Project result = check bitbucketClient->getProjectForWorkspace("string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "key": "string",
  "owner": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  },
  "name": "Sample name",
  "description": "Sample description"
}
```

</details>

<details>
<summary>updateProjectForWorkspace</summary>

Update a project for a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The project in question. This is the actual `key` assigned. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `payload` | <code>Project</code> | Yes | Request payload containing the project to submit. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `Project|error`

**Sample code:**

```ballerina
bitbucket:Project result = check bitbucketClient->updateProjectForWorkspace("string", "string", {
    'type: "string",
    uuid: "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    'key: "string",
    owner: {
        'type: "string",
        created_on: "string",
        display_name: "Sample name"
    }
});
```

**Sample response:**

```json
{
  "type": "string",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "key": "string",
  "owner": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  },
  "name": "Sample name",
  "description": "Sample description"
}
```

</details>

<details>
<summary>deleteProjectForWorkspace</summary>

Delete a project for a workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The project in question. This is the actual `key` assigned. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteProjectForWorkspace("string", "string");
```

</details>

<details>
<summary>getBranchingModelForProject</summary>

Get the branching model for a project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The project in question. This is the actual `key` assigned. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ProjectBranchingModel|error`

**Sample code:**

```ballerina
bitbucket:ProjectBranchingModel result = check bitbucketClient->getBranchingModelForProject("string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "branch_types": [
    {
      "kind": "feature",
      "prefix": "string"
    }
  ],
  "development": {
    "name": "Sample name",
    "use_mainbranch": false
  },
  "production": {
    "name": "Sample name",
    "use_mainbranch": false
  }
}
```

</details>

<details>
<summary>getBranchingModelConfigForProject</summary>

Get the branching model config for a project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The project in question. This is the actual `key` assigned. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BranchingModelSettings|error`

**Sample code:**

```ballerina
bitbucket:BranchingModelSettings result = check bitbucketClient->getBranchingModelConfigForProject("string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "branch_types": [
    {
      "kind": "feature",
      "prefix": "string",
      "enabled": false
    }
  ],
  "development": {
    "is_valid": false,
    "name": "Sample name",
    "use_mainbranch": false
  },
  "production": {
    "is_valid": false,
    "name": "Sample name",
    "use_mainbranch": false
  }
}
```

</details>

<details>
<summary>updateBranchingModelConfigForProject</summary>

Update the branching model config for a project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The project in question. This is the actual `key` assigned. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `BranchingModelSettings|error`

**Sample code:**

```ballerina
bitbucket:BranchingModelSettings result = check bitbucketClient->updateBranchingModelConfigForProject("string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "branch_types": [
    {
      "kind": "feature",
      "prefix": "string",
      "enabled": false
    }
  ],
  "development": {
    "is_valid": false,
    "name": "Sample name",
    "use_mainbranch": false
  },
  "production": {
    "is_valid": false,
    "name": "Sample name",
    "use_mainbranch": false
  }
}
```

</details>

<details>
<summary>listDefaultReviewersInProject</summary>

List the default reviewers in a project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The project in question. This is the actual `key` assigned. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedDefaultReviewerAndType|error`

**Sample code:**

```ballerina
bitbucket:PaginatedDefaultReviewerAndType result = check bitbucketClient->listDefaultReviewersInProject("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "reviewer_type": "string",
      "user": {
        "type": "string"
      }
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>getProjectDefaultReviewer</summary>

Get a project default reviewer.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The project in question. This can either be the actual `key` assigned. |
| `selectedUser` | <code>string</code> | Yes | This can either be the username or the UUID of the default reviewer,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `User|error`

**Sample code:**

```ballerina
bitbucket:User result = check bitbucketClient->getProjectDefaultReviewer("string", "string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "created_on": "string",
  "display_name": "Sample name",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "account_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "account_status": "string"
}
```

</details>

<details>
<summary>addProjectDefaultReviewer</summary>

Add the specific user as a default reviewer for the project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The project in question. This can either be the actual `key` assigned. |
| `selectedUser` | <code>string</code> | Yes | This can either be the username or the UUID of the default reviewer,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `User|error`

**Sample code:**

```ballerina
bitbucket:User result = check bitbucketClient->addProjectDefaultReviewer("string", "string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "created_on": "string",
  "display_name": "Sample name",
  "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "account_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "account_status": "string"
}
```

</details>

<details>
<summary>removeProjectDefaultReviewer</summary>

Remove the specific user from the project's default reviewers.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The project in question. This can either be the actual `key` assigned. |
| `selectedUser` | <code>string</code> | Yes | This can either be the username or the UUID of the default reviewer,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->removeProjectDefaultReviewer("string", "string", "string");
```

</details>

<details>
<summary>listProjectDeployKeys</summary>

List project deploy keys.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The project in question. This is the actual `key` assigned. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedProjectDeployKeys|error`

**Sample code:**

```ballerina
bitbucket:PaginatedProjectDeployKeys result = check bitbucketClient->listProjectDeployKeys("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "key": "string",
      "project": {
        "type": "string"
      }
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>createProjectDeployKey</summary>

Create a project deploy key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The project in question. This is the actual `key` assigned. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ProjectDeployKey|error`

**Sample code:**

```ballerina
bitbucket:ProjectDeployKey result = check bitbucketClient->createProjectDeployKey("string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "key": "string",
  "project": {
    "type": "string",
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "key": "string"
  },
  "comment": "string",
  "label": "string",
  "added_on": "string"
}
```

</details>

<details>
<summary>getProjectDeployKey</summary>

Get a project deploy key.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `keyId` | <code>string</code> | Yes | The key ID matching the project deploy key. |
| `projectKey` | <code>string</code> | Yes | The project in question. This is the actual `key` assigned. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ProjectDeployKey|error`

**Sample code:**

```ballerina
bitbucket:ProjectDeployKey result = check bitbucketClient->getProjectDeployKey("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "key": "string",
  "project": {
    "type": "string",
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "key": "string"
  },
  "comment": "string",
  "label": "string",
  "added_on": "string"
}
```

</details>

<details>
<summary>deleteDeployKeyFromProject</summary>

Delete a deploy key from a project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `keyId` | <code>string</code> | Yes | The key ID matching the project deploy key. |
| `projectKey` | <code>string</code> | Yes | The project in question. This is the actual `key` assigned. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteDeployKeyFromProject("3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", "string");
```

</details>

<details>
<summary>listGroupPermissionsForProject</summary>

List explicit group permissions for a project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The project in question. This is the actual key assigned to the project. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedProjectGroupPermissions|error`

**Sample code:**

```ballerina
bitbucket:PaginatedProjectGroupPermissions result = check bitbucketClient->listGroupPermissionsForProject("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "permission": "read",
      "group": {
        "type": "string"
      }
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>getGroupPermissionForProject</summary>

Get an explicit group permission for a project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupSlug` | <code>string</code> | Yes | Slug of the requested group. |
| `projectKey` | <code>string</code> | Yes | The project in question. This is the actual key assigned to the project. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ProjectGroupPermission|error`

**Sample code:**

```ballerina
bitbucket:ProjectGroupPermission result = check bitbucketClient->getGroupPermissionForProject("string", "string", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "permission": "read",
  "group": {
    "type": "string",
    "owner": {
      "type": "string"
    },
    "workspace": {
      "type": "string"
    }
  },
  "project": {
    "type": "string",
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "key": "string"
  }
}
```

</details>

<details>
<summary>updateGroupPermissionForProject</summary>

Update an explicit group permission for a project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupSlug` | <code>string</code> | Yes | Slug of the requested group. |
| `projectKey` | <code>string</code> | Yes | The project in question. This is the actual key assigned to the project. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `payload` | <code>ProjectPermissionUpdate</code> | Yes | The permission to grant. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ProjectGroupPermission|error`

**Sample code:**

```ballerina
bitbucket:ProjectGroupPermission result = check bitbucketClient->updateGroupPermissionForProject("string", "string", "string", {
    permission: "read"
});
```

**Sample response:**

```json
{
  "type": "string",
  "permission": "read",
  "group": {
    "type": "string",
    "owner": {
      "type": "string"
    },
    "workspace": {
      "type": "string"
    }
  },
  "project": {
    "type": "string",
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "key": "string"
  }
}
```

</details>

<details>
<summary>deleteGroupPermissionForProject</summary>

Delete an explicit group permission for a project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupSlug` | <code>string</code> | Yes | Slug of the requested group. |
| `projectKey` | <code>string</code> | Yes | The project in question. This is the actual key assigned to the project. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteGroupPermissionForProject("string", "string", "string");
```

</details>

<details>
<summary>listUserPermissionsForProject</summary>

List explicit user permissions for a project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The project in question. This is the actual key assigned to the project. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `PaginatedProjectUserPermissions|error`

**Sample code:**

```ballerina
bitbucket:PaginatedProjectUserPermissions result = check bitbucketClient->listUserPermissionsForProject("string", "string");
```

**Sample response:**

```json
{
  "next": "string",
  "size": 1,
  "previous": "string",
  "values": [
    {
      "type": "string",
      "permission": "read",
      "user": {
        "type": "string"
      }
    }
  ],
  "page": 1,
  "pagelen": 1
}
```

</details>

<details>
<summary>getUserPermissionForProject</summary>

Get an explicit user permission for a project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The project in question. This is the actual key assigned to the project. |
| `selectedUserId` | <code>string</code> | Yes | This can either be the username, the user's UUID surrounded by curly-braces,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ProjectUserPermission|error`

**Sample code:**

```ballerina
bitbucket:ProjectUserPermission result = check bitbucketClient->getUserPermissionForProject("string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

**Sample response:**

```json
{
  "type": "string",
  "permission": "read",
  "user": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  },
  "project": {
    "type": "string",
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "key": "string"
  }
}
```

</details>

<details>
<summary>updateUserPermissionForProject</summary>

Update an explicit user permission for a project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The project in question. This is the actual key assigned to the project. |
| `selectedUserId` | <code>string</code> | Yes | This can either be the username, the user's UUID surrounded by curly-braces,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `payload` | <code>ProjectPermissionUpdate</code> | Yes | The permission to grant. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ProjectUserPermission|error`

**Sample code:**

```ballerina
bitbucket:ProjectUserPermission result = check bitbucketClient->updateUserPermissionForProject("string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string", {
    permission: "read"
});
```

**Sample response:**

```json
{
  "type": "string",
  "permission": "read",
  "user": {
    "type": "string",
    "created_on": "string",
    "display_name": "Sample name"
  },
  "project": {
    "type": "string",
    "uuid": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "key": "string"
  }
}
```

</details>

<details>
<summary>deleteUserPermissionForProject</summary>

Delete an explicit user permission for a project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectKey` | <code>string</code> | Yes | The project in question. This is the actual key assigned to the project. |
| `selectedUserId` | <code>string</code> | Yes | This can either be the username, the user's UUID surrounded by curly-braces,. |
| `workspace` | <code>string</code> | Yes | This can either be the workspace ID (slug) or the workspace UUID. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check bitbucketClient->deleteUserPermissionForProject("string", "3fa85f64-5717-4562-b3fc-2c963f66afa6", "string");
```

</details>
