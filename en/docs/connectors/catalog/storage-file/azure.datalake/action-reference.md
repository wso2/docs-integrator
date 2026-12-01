---
connector: true
connector_name: "azure.datalake"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Azure Datalake connector exposes the following clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Manage filesystems, directories and files in an Azure Data Lake Storage Gen2 account: create, list, configure and delete filesystems, create, update, read and delete paths, read path properties and lease paths for exclusive access. |

---

## Client

The `Client` connects to the Azure Data Lake Storage Gen2 REST API of a storage account (`https://<storage-account-name>.dfs.core.windows.net`), version 2019-10-31. It exposes 12 operations. The service URL is the second argument of `init`.

### Configuration

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>OAuth2ClientCredentialsGrantConfig&#124;http:BearerTokenConfig&#124;OAuth2RefreshTokenGrantConfig</code> | Required | Configurations related to client authentication |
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
import ballerinax/azure.datalake;

configurable string storageAccount = ?;
configurable string tenantId = ?;
configurable string clientId = ?;
configurable string clientSecret = ?;
configurable string refreshToken = ?;

final datalake:Client datalakeClient = check new ({
    auth: {
        clientId,
        clientSecret,
        refreshToken,
        refreshUrl: string `https://login.microsoftonline.com/${tenantId}/oauth2/v2.0/token`,
        scopes: ["https://storage.azure.com/user_impersonation", "offline_access"]
    }
}, string `https://${storageAccount}.dfs.core.windows.net`);
```

### Operations

#### Filesystems and paths

<details>
<summary>listFilesystems</summary>

<div>

List Filesystems.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListFilesystemsHeaders</code> | No | Request headers. Optional fields: `xMsVersion`, `xMsDate`, `xMsClientRequestId`. Defaults to `{}`. |
| `'resource` | <code>"account"</code> | No | The value must be "account" for all account operations. Defaults to `"account"`. |
| `prefix` | <code>string</code> | No | Filters results to filesystems within the specified prefix. |
| `maxResults` | <code>int:Signed32</code> | No | An optional value that specifies the maximum number of items to return. If omitted or greater than 5,000, the response will include up to 5,000 items. |
| `continuation` | <code>string</code> | No | The number of filesystems returned with each invocation is limited. If the number of filesystems to be returned exceeds this limit, a continuation token is returned in the response header x-ms-continuation. When a continuation token is returned in the response, it must be specified in a subsequent invocation of the list operation to continue listing the filesystems. |
| `timeout` | <code>int:Signed32</code> | No | An optional operation timeout value in seconds. The period begins when the request is received by the service. If the timeout value elapses before the operation completes, the operation fails. |

**Returns:** `FilesystemList|error`

**Sample code:**

```ballerina
datalake:FilesystemList result = check datalakeClient->listFilesystems();
```

**Sample response:**

```json
{
  "filesystems": [
    {
      "name": "Sample name",
      "eTag": "string",
      "lastModified": "string"
    }
  ]
}
```

</div>
</details>

<details>
<summary>listPaths</summary>

<div>

List Paths.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `filesystem` | <code>string</code> | Yes | The filesystem identifier. The value must start and end with a letter or number and must contain only letters, numbers, and the dash (-) character. Consecutive dashes are not permitted. All letters must be lowercase. The value must have between 3 and 63 characters. |
| `headers` | <code>ListPathsHeaders</code> | No | Request headers. Optional fields: `xMsVersion`, `xMsDate`, `xMsClientRequestId`. Defaults to `{}`. |
| `upn` | <code>boolean</code> | No | Optional. Valid only when Hierarchical Namespace is enabled for the account. If "true", the user identity values returned in the owner and group fields of each list entry will be transformed from Azure Active Directory Object IDs to User Principal Names. If "false", the values will be returned as Azure Active Directory Object IDs. The default value is false. Note that group and application Object IDs are not translated because they do not have unique friendly names. |
| `'resource` | <code>"filesystem"</code> | No | The value must be "filesystem" for all filesystem operations. Defaults to `"filesystem"`. |
| `maxResults` | <code>int:Signed32</code> | No | An optional value that specifies the maximum number of items to return. If omitted or greater than 5,000, the response will include up to 5,000 items. |
| `directory` | <code>string</code> | No | Filters results to paths within the specified directory. An error occurs if the directory does not exist. |
| `continuation` | <code>string</code> | No | The number of paths returned with each invocation is limited. If the number of paths to be returned exceeds this limit, a continuation token is returned in the response header x-ms-continuation. When a continuation token is returned in the response, it must be specified in a subsequent invocation of the list operation to continue listing the paths. |
| `timeout` | <code>int:Signed32</code> | No | An optional operation timeout value in seconds. The period begins when the request is received by the service. If the timeout value elapses before the operation completes, the operation fails. |
| `recursive` | <code>boolean</code> | Yes | If "true", all paths are listed; otherwise, only paths at the root of the filesystem are listed. If "directory" is specified, the list will only include paths that share the same root. |

**Returns:** `PathList|error`

**Sample code:**

```ballerina
datalake:PathList result = check datalakeClient->listPaths("string", recursive = false);
```

**Sample response:**

```json
{
  "paths": [
    {
      "owner": "string",
      "permissions": "string",
      "name": "Sample name"
    }
  ]
}
```

</div>
</details>

<details>
<summary>createFilesystem</summary>

<div>

Create Filesystem.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `filesystem` | <code>string</code> | Yes | The filesystem identifier. The value must start and end with a letter or number and must contain only letters, numbers, and the dash (-) character. Consecutive dashes are not permitted. All letters must be lowercase. The value must have between 3 and 63 characters. |
| `headers` | <code>CreateFilesystemHeaders</code> | No | Request headers. Optional fields: `xMsVersion`, `xMsDate`, `xMsProperties`, `xMsClientRequestId`. Defaults to `{}`. |
| `'resource` | <code>"filesystem"</code> | No | The value must be "filesystem" for all filesystem operations. Defaults to `"filesystem"`. |
| `timeout` | <code>int:Signed32</code> | No | An optional operation timeout value in seconds. The period begins when the request is received by the service. If the timeout value elapses before the operation completes, the operation fails. |

**Returns:** `error?`

**Sample code:**

```ballerina
check datalakeClient->createFilesystem("string");
```

</div>
</details>

<details>
<summary>deleteFilesystem</summary>

<div>

Delete Filesystem.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `filesystem` | <code>string</code> | Yes | The filesystem identifier. The value must start and end with a letter or number and must contain only letters, numbers, and the dash (-) character. Consecutive dashes are not permitted. All letters must be lowercase. The value must have between 3 and 63 characters. |
| `headers` | <code>DeleteFilesystemHeaders</code> | No | Request headers. Optional fields: `xMsVersion`, `xMsDate`, `ifModifiedSince`, `xMsClientRequestId`, `ifUnmodifiedSince`. Defaults to `{}`. |
| `'resource` | <code>"filesystem"</code> | No | The value must be "filesystem" for all filesystem operations. Defaults to `"filesystem"`. |
| `timeout` | <code>int:Signed32</code> | No | An optional operation timeout value in seconds. The period begins when the request is received by the service. If the timeout value elapses before the operation completes, the operation fails. |

**Returns:** `error?`

**Sample code:**

```ballerina
check datalakeClient->deleteFilesystem("string");
```

</div>
</details>

<details>
<summary>setFilesystemProperties</summary>

<div>

Set Filesystem Properties.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `filesystem` | <code>string</code> | Yes | The filesystem identifier. The value must start and end with a letter or number and must contain only letters, numbers, and the dash (-) character. Consecutive dashes are not permitted. All letters must be lowercase. The value must have between 3 and 63 characters. |
| `headers` | <code>SetFilesystemPropertiesHeaders</code> | No | Request headers. Optional fields: `xMsVersion`, `xMsDate`, `ifModifiedSince`, `xMsProperties`, `xMsClientRequestId`, `ifUnmodifiedSince`. Defaults to `{}`. |
| `'resource` | <code>"filesystem"</code> | No | The value must be "filesystem" for all filesystem operations. Defaults to `"filesystem"`. |
| `timeout` | <code>int:Signed32</code> | No | An optional operation timeout value in seconds. The period begins when the request is received by the service. If the timeout value elapses before the operation completes, the operation fails. |

**Returns:** `error?`

**Sample code:**

```ballerina
check datalakeClient->setFilesystemProperties("string");
```

</div>
</details>

<details>
<summary>getFilesystemProperties</summary>

<div>

Get Filesystem Properties.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `filesystem` | <code>string</code> | Yes | The filesystem identifier. The value must start and end with a letter or number and must contain only letters, numbers, and the dash (-) character. Consecutive dashes are not permitted. All letters must be lowercase. The value must have between 3 and 63 characters. |
| `headers` | <code>GetFilesystemPropertiesHeaders</code> | No | Request headers. Optional fields: `xMsVersion`, `xMsDate`, `xMsClientRequestId`. Defaults to `{}`. |
| `'resource` | <code>"filesystem"</code> | No | The value must be "filesystem" for all filesystem operations. Defaults to `"filesystem"`. |
| `timeout` | <code>int:Signed32</code> | No | An optional operation timeout value in seconds. The period begins when the request is received by the service. If the timeout value elapses before the operation completes, the operation fails. |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response result = check datalakeClient->getFilesystemProperties("string");
```

**Sample response:**

The raw `http:Response`. Read the PDF content with `check result.getBinaryPayload()`.

</div>
</details>

<details>
<summary>readFile</summary>

<div>

Read File.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `filesystem` | <code>string</code> | Yes | The filesystem identifier. |
| `path` | <code>string</code> | Yes | The file or directory path. |
| `headers` | <code>ReadFileHeaders</code> | No | Request headers. Optional fields: `ifNoneMatch`, `xMsVersion`, `ifMatch`, `xMsDate`, `xMsLeaseId`, `ifModifiedSince`, `range`, `xMsRangeGetContentMd5`, `xMsClientRequestId`, `ifUnmodifiedSince`. Defaults to `{}`. |
| `timeout` | <code>int:Signed32</code> | No | An optional operation timeout value in seconds. The period begins when the request is received by the service. If the timeout value elapses before the operation completes, the operation fails. |

**Returns:** `byte[]|error`

**Sample code:**

```ballerina
byte[] result = check datalakeClient->readFile("string", "string");
```

**Sample response:**

The raw response content as `byte[]`.

</div>
</details>

<details>
<summary>createPath</summary>

<div>

Create File &#124; Create Directory &#124; Rename File &#124; Rename Directory.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `filesystem` | <code>string</code> | Yes | The filesystem identifier. |
| `path` | <code>string</code> | Yes | The file or directory path. |
| `headers` | <code>CreatePathHeaders</code> | No | Request headers. Optional fields: `xMsUmask`, `xMsSourceLeaseId`, `xMsLeaseId`, `xMsSourceIfModifiedSince`, `xMsProperties`, `xMsSourceIfMatch`, `xMsSourceIfUnmodifiedSince`, `xMsCacheControl`, `xMsContentLanguage`, `contentEncoding`, `xMsPermissions`, `xMsVersion`, `xMsRenameSource`, `xMsContentType`, `xMsContentEncoding`, `ifNoneMatch`, `xMsContentDisposition`, `ifMatch`, `cacheControl`, `xMsDate`, `contentDisposition`, `ifModifiedSince`, `xMsSourceIfNoneMatch`, `xMsClientRequestId`, `contentLanguage`, `ifUnmodifiedSince`. Defaults to `{}`. |
| `mode` | <code>"legacy"&#124;"posix"</code> | No | Optional. Valid only when namespace is enabled. This parameter determines the behavior of the rename operation. The value must be "legacy" or "posix", and the default value will be "posix". |
| `'resource` | <code>"directory"&#124;"file"</code> | No | Required only for Create File and Create Directory. The value must be "file" or "directory". |
| `continuation` | <code>string</code> | No | Optional. When renaming a directory, the number of paths that are renamed with each invocation is limited. If the number of paths to be renamed exceeds this limit, a continuation token is returned in this response header. When a continuation token is returned in the response, it must be specified in a subsequent invocation of the rename operation to continue renaming the directory. |
| `timeout` | <code>int:Signed32</code> | No | An optional operation timeout value in seconds. The period begins when the request is received by the service. If the timeout value elapses before the operation completes, the operation fails. |

**Returns:** `error?`

**Sample code:**

```ballerina
check datalakeClient->createPath("string", "string");
```

</div>
</details>

<details>
<summary>leasePath</summary>

<div>

Lease Path.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `filesystem` | <code>string</code> | Yes | The filesystem identifier. |
| `path` | <code>string</code> | Yes | The file or directory path. |
| `headers` | <code>LeasePathHeaders</code> | Yes | Request headers, including the required `xMsLeaseAction`. Optional: `ifNoneMatch`, `xMsVersion`, `ifMatch`, `xMsProposedLeaseId`, `xMsLeaseBreakPeriod`, `xMsDate`, `xMsLeaseId`, `ifModifiedSince`, `xMsLeaseDuration`, `xMsClientRequestId`, `ifUnmodifiedSince`. |
| `timeout` | <code>int:Signed32</code> | No | An optional operation timeout value in seconds. The period begins when the request is received by the service. If the timeout value elapses before the operation completes, the operation fails. |

**Returns:** `error?`

**Sample code:**

```ballerina
check datalakeClient->leasePath("string", "string", {xMsLeaseAction: "acquire"});
```

</div>
</details>

<details>
<summary>deletePath</summary>

<div>

Delete File &#124; Delete Directory.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `filesystem` | <code>string</code> | Yes | The filesystem identifier. |
| `path` | <code>string</code> | Yes | The file or directory path. |
| `headers` | <code>DeletePathHeaders</code> | No | Request headers. Optional fields: `ifNoneMatch`, `xMsVersion`, `ifMatch`, `xMsDate`, `xMsLeaseId`, `ifModifiedSince`, `xMsClientRequestId`, `ifUnmodifiedSince`. Defaults to `{}`. |
| `continuation` | <code>string</code> | No | Optional. When deleting a directory, the number of paths that are deleted with each invocation is limited. If the number of paths to be deleted exceeds this limit, a continuation token is returned in this response header. When a continuation token is returned in the response, it must be specified in a subsequent invocation of the delete operation to continue deleting the directory. |
| `timeout` | <code>int:Signed32</code> | No | An optional operation timeout value in seconds. The period begins when the request is received by the service. If the timeout value elapses before the operation completes, the operation fails. |
| `recursive` | <code>boolean</code> | No | Required and valid only when the resource is a directory. If "true", all paths beneath the directory will be deleted. If "false" and the directory is non-empty, an error occurs. |

**Returns:** `error?`

**Sample code:**

```ballerina
check datalakeClient->deletePath("string", "string");
```

</div>
</details>

<details>
<summary>updatePath</summary>

<div>

Append Data &#124; Flush Data &#124; Set Properties &#124; Set Access Control.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `filesystem` | <code>string</code> | Yes | The filesystem identifier. |
| `path` | <code>string</code> | Yes | The file or directory path. |
| `payload` | <code>byte[]</code> | Yes | Valid only for append operations. The data to be uploaded and appended to the file. |
| `headers` | <code>UpdatePathHeaders</code> | No | Request headers. Optional fields: `xMsGroup`, `xMsVersion`, `xMsLeaseId`, `xMsAcl`, `xMsContentMd5`, `xMsProperties`, `xMsContentType`, `contentMD5`, `xMsContentEncoding`, `ifNoneMatch`, `xMsContentDisposition`, `ifMatch`, `xMsCacheControl`, `xMsDate`, `xMsContentLanguage`, `ifModifiedSince`, `xMsPermissions`, `contentLength`, `xMsClientRequestId`, `xMsOwner`, `ifUnmodifiedSince`. Defaults to `{}`. |
| `action` | <code>"append"&#124;"flush"&#124;"setProperties"&#124;"setAccessControl"</code> | Yes | The action must be "append" to upload data to be appended to a file, "flush" to flush previously uploaded data to a file, "setProperties" to set the properties of a file or directory, or "setAccessControl" to set the owner, group, permissions, or access control list for a file or directory. Note that Hierarchical Namespace must be enabled for the account in order to use access control. Also note that the Access Control List (ACL) includes permissions for the owner, owning group, and others, so the x-ms-permissions and x-ms-acl request headers are mutually exclusive. |
| `retainUncommittedData` | <code>boolean</code> | No | Valid only for flush operations. If "true", uncommitted data is retained after the flush operation completes; otherwise, the uncommitted data is deleted after the flush operation. The default is false. Data at offsets less than the specified position are written to the file when flush succeeds, but this optional parameter allows data after the flush position to be retained for a future flush operation. |
| `position` | <code>int</code> | No | This parameter allows the caller to upload data in parallel and control the order in which it is appended to the file. It is required when uploading data to be appended to the file and when flushing previously uploaded data to the file. The value must be the position where the data is to be appended. Uploaded data is not immediately flushed, or written, to the file. To flush, the previously uploaded data must be contiguous, the position parameter must be specified and equal to the length of the file after all data has been written, and there must not be a request entity body included with the request. |
| `close` | <code>boolean</code> | No | Azure Storage Events allow applications to receive notifications when files change. When Azure Storage Events are enabled, a file changed event is raised. This event has a property indicating whether this is the final change to distinguish the difference between an intermediate flush to a file stream and the final close of a file stream. The close query parameter is valid only when the action is "flush" and change notifications are enabled. If the value of close is "true" and the flush operation completes successfully, the service raises a file change notification with a property indicating that this is the final update (the file stream has been closed). If "false" a change notification is raised indicating the file has changed. The default is false. This query parameter is set to true by the Hadoop ABFS driver to indicate that the file stream has been closed.". |
| `timeout` | <code>int:Signed32</code> | No | An optional operation timeout value in seconds. The period begins when the request is received by the service. If the timeout value elapses before the operation completes, the operation fails. |

**Returns:** `error?`

**Sample code:**

```ballerina
byte[] fileContent = check io:fileReadBytes("invoice.pdf");
check datalakeClient->updatePath("string", "string", fileContent, action = "append");
```

</div>
</details>

<details>
<summary>getPathProperties</summary>

<div>

Get Properties &#124; Get Status &#124; Get Access Control List &#124; Check Access.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `filesystem` | <code>string</code> | Yes | The filesystem identifier. |
| `path` | <code>string</code> | Yes | The file or directory path. |
| `headers` | <code>GetPathPropertiesHeaders</code> | No | Request headers. Optional fields: `ifNoneMatch`, `xMsVersion`, `ifMatch`, `xMsDate`, `xMsLeaseId`, `ifModifiedSince`, `xMsClientRequestId`, `ifUnmodifiedSince`. Defaults to `{}`. |
| `upn` | <code>boolean</code> | No | Optional. Valid only when Hierarchical Namespace is enabled for the account. If "true", the user identity values returned in the x-ms-owner, x-ms-group, and x-ms-acl response headers will be transformed from Azure Active Directory Object IDs to User Principal Names. If "false", the values will be returned as Azure Active Directory Object IDs. The default value is false. Note that group and application Object IDs are not translated because they do not have unique friendly names. |
| `action` | <code>"getAccessControl"&#124;"getStatus"&#124;"checkAccess"</code> | No | Optional. If the value is "getStatus" only the system defined properties for the path are returned. If the value is "getAccessControl" the access control list is returned in the response headers (Hierarchical Namespace must be enabled for the account), otherwise the properties are returned. |
| `fsAction` | <code>string</code> | No | Required only for check access action. Valid only when Hierarchical Namespace is enabled for the account. File system operation read/write/execute in string form, matching regex pattern '[rwx-]&#123;3&#125;'. |
| `timeout` | <code>int:Signed32</code> | No | An optional operation timeout value in seconds. The period begins when the request is received by the service. If the timeout value elapses before the operation completes, the operation fails. |

**Returns:** `http:Response|error`

**Sample code:**

```ballerina
http:Response result = check datalakeClient->getPathProperties("string", "string");
```

**Sample response:**

The raw `http:Response`. Read the PDF content with `check result.getBinaryPayload()`.

</div>
</details>
