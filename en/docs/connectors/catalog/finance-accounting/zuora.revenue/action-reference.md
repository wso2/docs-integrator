---
connector: true
connector_name: "zuora.revenue"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Zuora Revenue connector exposes the following clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Authenticate, upload transaction and event data, track uploads and staging errors, transfer accounting batches, download BI view data and reports, and submit and monitor revenue programs and data collection jobs in Zuora Revenue. |

---

## Client

The `Client` connects to the Zuora Revenue REST API (`https://<host>/api/integration`). It exposes 28 operations. Every operation except `createAuthentication` takes the token returned by the Authentication operation in its `token` header.

### Configuration

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `auth` | <code>http:CredentialsConfig</code> | Required | Configurations related to client authentication |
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
import ballerinax/zuora.revenue;

configurable string username = ?;
configurable string password = ?;
configurable string role = ?;
configurable string clientName = ?;
configurable string serviceUrl = ?;

final revenue:Client revenueClient = check new ({auth: {username, password}}, serviceUrl);
```

### Operations

#### Authentication

<details>
<summary>createAuthentication</summary>

<div>

Create authentication.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateAuthenticationHeaders</code> | No | Request headers. Optional fields: `role`, `clientname`. Defaults to `{}`. |

**Returns:** `AuthenticationResponse|error`

**Sample code:**

```ballerina
revenue:AuthenticationResponse result = check revenueClient->createAuthentication();
```

**Sample response:**

```json
{
  "Message": "string",
  "status": "string"
}
```

</div>
</details>

#### File upload status

<details>
<summary>getFileUploadStatus</summary>

<div>

Get file upload status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `fileRequestId` | <code>int</code> | Yes | The request ID of the file upload to be queried. |
| `headers` | <code>GetFileUploadStatusHeaders</code> | Yes | Request headers, including the required `token`. |

**Returns:** `FileUploadStatusResponse|error?`

**Sample code:**

```ballerina
revenue:FileUploadStatusResponse? result = check revenueClient->getFileUploadStatus(1, {token: "string"});
```

**Sample response:**

```json
{
  "Result": [
    {
      "file_request_id": 1,
      "file_log": "string"
    }
  ],
  "message": "string",
  "status": "string"
}
```

</div>
</details>

#### Uploads and field mapping

<details>
<summary>uploadFile</summary>

<div>

Upload file.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>UploadFileHeaders</code> | Yes | Request headers, including the required `templatename`, `token`, `contentType`. |
| `payload` | <code>UploadFileBody</code> | Yes | Multipart form with the CSV file to upload and its upload options. |

**Returns:** `UploadFileResponse|error`

**Sample code:**

```ballerina
revenue:UploadFileResponse result = check revenueClient->uploadFile({templatename: "Sample name", token: "string", contentType: "multipart/form-data"}, {
    file: {
        fileContent: check io:fileReadBytes("import.csv"),
        fileName: "import.csv"
    }
});
```

**Sample response:**

```json
{
  "message": "string",
  "status": "string"
}
```

</div>
</details>

<details>
<summary>getFieldMapping</summary>

<div>

Get field mapping.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>GetFieldMappingHeaders</code> | Yes | Request headers, including the required `token`. |
| `templatename` | <code>string</code> | No | Name of the upload template that contains the field mapping information. |

**Returns:** `FieldMappingResponse|error`

**Sample code:**

```ballerina
revenue:FieldMappingResponse result = check revenueClient->getFieldMapping({token: "string"});
```

**Sample response:**

```json
{
  "Dateformat": "2026-01-15T00:00:00",
  "Mapping": [
    {
      "upload_id": 1,
      "data_type": "string",
      "col_name": "Sample name"
    }
  ]
}
```

</div>
</details>

#### CSV uploads

<details>
<summary>getUploadStatus</summary>

<div>

Get upload status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>GetUploadStatusHeaders</code> | Yes | Request headers, including the required `token`. |
| `id` | <code>int</code> | Yes | The request ID of the uploaded file for which the status information is being queried. |

**Returns:** `UploadStatusResponse|error`

**Sample code:**

```ballerina
revenue:UploadStatusResponse result = check revenueClient->getUploadStatus({token: "string"}, id = 1);
```

**Sample response:**

```json
{
  "result": {
    "id": 1,
    "message": "string",
    "client_id": 1
  },
  "status": "string"
}
```

</div>
</details>

<details>
<summary>createUpload</summary>

<div>

Create upload.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>CreateUploadHeaders</code> | Yes | Request headers, including the required `filename`, `templatename`, `token`. |
| `payload` | <code>string</code> | Yes | CSV lines of transaction, event or bundle configuration data to upload. |

**Returns:** `CreateUploadResponse|error`

**Sample code:**

```ballerina
revenue:CreateUploadResponse result = check revenueClient->createUpload({filename: "import.csv", templatename: "Sample name", token: "string"}, "string");
```

**Sample response:**

```json
{
  "message": "string",
  "result": {
    "id": 1,
    "message": "string",
    "client_id": 1
  },
  "status": "string"
}
```

</div>
</details>

#### Transfer batches

<details>
<summary>updateTransferBatchStatus</summary>

<div>

Update transfer batch status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `batchId` | <code>int</code> | Yes | The batch ID of the transfer accounting batch. |
| `headers` | <code>UpdateTransferBatchStatusHeaders</code> | Yes | Request headers, including the required `token`. |

**Returns:** `TransferBatchStatusResponse|error`

**Sample code:**

```ballerina
revenue:TransferBatchStatusResponse result = check revenueClient->updateTransferBatchStatus(1, {token: "string"});
```

**Sample response:**

```json
{
  "status": "string"
}
```

</div>
</details>

<details>
<summary>getTransferBatch</summary>

<div>

Get transfer batch.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `batchid` | <code>int</code> | Yes | The batch ID of the transfer accounting batch. |
| `pagenum` | <code>int</code> | Yes | The number of page to be downloaded. |
| `headers` | <code>GetTransferBatchHeaders</code> | Yes | Request headers, including the required `token`. |
| `pagesize` | <code>int</code> | No | The number of records to be downloaded per request. The default is 1000 and the maximum is 10000. |

**Returns:** `TransferBatchStatusResponse|error`

**Sample code:**

```ballerina
revenue:TransferBatchStatusResponse result = check revenueClient->getTransferBatch(1, 1, {token: "string"});
```

**Sample response:**

```json
{
  "status": "string"
}
```

</div>
</details>

<details>
<summary>listTransferBatches</summary>

<div>

Get transfer batch list.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListTransferBatchesHeaders</code> | Yes | Request headers, including the required `token`. |

**Returns:** `TransferBatchListResponse|error?`

**Sample code:**

```ballerina
revenue:TransferBatchListResponse? result = check revenueClient->listTransferBatches({token: "string"});
```

**Sample response:**

```json
{
  "result": [
    {
      "crtd_dt": "string",
      "updt_by": "string",
      "crtd_by": "string"
    }
  ],
  "status": "string"
}
```

</div>
</details>

#### BI views

<details>
<summary>getBiViews</summary>

<div>

Get BI Views.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `viewName` | <code>string</code> | Yes | Name of the BI view. |
| `headers` | <code>GetBiViewsHeaders</code> | Yes | Request headers, including the required `token`. |
| `fromDate` | <code>string</code> | No | The date from which the data query begins. Defaults to `"2016-07-26T00:00:00"`. |
| `clientId` | <code>int</code> | No | The ID of the Zuora Revenue application user. Defaults to `1`. |
| `toDate` | <code>string</code> | No | The date on which the data query ends. Defaults to `"2016-07-26T00:00:00"`. |
| `pagesize` | <code>int</code> | No | The number of records to be downloaded per request. The default is 1000 and the maximum is 10000. |
| `count` | <code>boolean</code> | No | Set to `true` to get the row count of the BI view for the specified time period. **Note:** Setting this parameter to `true` might cause timeout errors for large volume scenarios. |
| `pagenum` | <code>int</code> | No | The number of page to download. Defaults to `1`. |

**Returns:** `byte[]|error?`

**Sample code:**

```ballerina
byte[]? result = check revenueClient->getBiViews("Sample name", {token: "string"});
```

**Sample response:**

The raw response content as `byte[]?`.

</div>
</details>

<details>
<summary>getBiViewsForFields</summary>

<div>

Get BI View data for selected fields.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `viewName` | <code>string</code> | Yes | Name of the BI view. |
| `headers` | <code>GetBiViewsForFieldsHeaders</code> | Yes | Request headers, including the required `token`. |
| `payload` | <code>string[]</code> | Yes | List of field names to be selected from the BI view. |
| `fromDate` | <code>string</code> | No | The date from which the data query begins. Defaults to `"2016-07-26T00:00:00"`. |
| `clientId` | <code>int</code> | No | The ID of the Zuora Revenue application user. Defaults to `1`. |
| `toDate` | <code>string</code> | No | The date on which the data query ends. Defaults to `"2016-07-26T00:00:00"`. |
| `count` | <code>boolean</code> | No | Set to `true` to get the row count of the BI view for the specified time period. **Note:** Setting this parameter to `true` might cause timeout errors for large volume scenarios. |
| `pagenum` | <code>int</code> | No | The number of page to download. Defaults to `1`. |

**Returns:** `byte[]|error?`

**Sample code:**

```ballerina
byte[]? result = check revenueClient->getBiViewsForFields("Sample name", {token: "string"}, ["string"]);
```

**Sample response:**

The raw response content as `byte[]?`.

</div>
</details>

<details>
<summary>getBiViewRowCount</summary>

<div>

Get BI view row count.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `tmplName` | <code>string</code> | Yes | Name of the BI view. |
| `headers` | <code>GetBiViewRowCountHeaders</code> | Yes | Request headers, including the required `token`. |
| `fromDate` | <code>string</code> | No | The date from which the data query begins. Defaults to `"2016-07-26T00:00:00"`. |
| `clientId` | <code>int</code> | No | The ID of the Zuora Revenue application user. Defaults to `1`. |
| `toDate` | <code>string</code> | No | The date on which the data query ends. Defaults to `"2018-07-26T00:00:00"`. |

**Returns:** `record {}|error`

**Sample code:**

```ballerina
record {} result = check revenueClient->getBiViewRowCount("Sample name", {token: "string"});
```

**Sample response:**

The raw response content as `record {}`.

</div>
</details>

<details>
<summary>downloadBiView</summary>

<div>

Download BI view.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `viewName` | <code>string</code> | Yes | Name of the BI view. |
| `headers` | <code>DownloadBiViewHeaders</code> | Yes | Request headers, including the required `token`. Optional: `continuationToken`. |
| `fromDate` | <code>string</code> | No | The date from which the data query begins. Defaults to `"2016-07-26T00:00:00"`. |
| `clientId` | <code>int</code> | No | The ID of the Zuora Revenue application user. Defaults to `1`. |
| `toDate` | <code>string</code> | No | The date on which the data query ends. Defaults to `"2018-07-26T00:00:00"`. |
| `pageSize` | <code>int</code> | No | The number of rows on each page to be downloaded. * For CSV format, the valid range is 1 - 10,000 with default 1,000. * For gzip format, the valid range is 1 - 20,000 with default 1,000. **Note:** Any value that is greater than 20,000 is invalid. |
| `outputType` | <code>"csv"&#124;"gzip"</code> | No | The output format of the download. Defaults to `"gzip"`. |
| `pagenum` | <code>int</code> | No | The number of page to be downloaded. Defaults to `1`. |

**Returns:** `byte[]|error?`

**Sample code:**

```ballerina
byte[]? result = check revenueClient->downloadBiView("Sample name", {token: "string"});
```

**Sample response:**

The raw response content as `byte[]?`.

</div>
</details>

<details>
<summary>listBiViewColumns</summary>

<div>

Get column list.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `tmplName` | <code>string</code> | Yes | Name of the BI view. |
| `headers` | <code>ListBiViewColumnsHeaders</code> | Yes | Request headers, including the required `token`. |

**Returns:** `record {}|error`

**Sample code:**

```ballerina
record {} result = check revenueClient->listBiViewColumns("Sample name", {token: "string"});
```

**Sample response:**

The raw response content as `record {}`.

</div>
</details>

#### Transfer batch files

<details>
<summary>getTransferBatchFile</summary>

<div>

Get transfer batch file.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `batchId` | <code>int</code> | Yes | The batch ID of the transfer accounting batch. |
| `headers` | <code>GetTransferBatchFileHeaders</code> | Yes | Request headers, including the required `token`. |

**Returns:** `TransferBatchFileResponse|error?`

**Sample code:**

```ballerina
revenue:TransferBatchFileResponse? result = check revenueClient->getTransferBatchFile(1, {token: "string"});
```

**Sample response:**

```json
{
  "active": [
    "string"
  ]
}
```

</div>
</details>

#### Reports

<details>
<summary>listReports</summary>

<div>

Get report list.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListReportsHeaders</code> | Yes | Request headers, including the required `token`. |
| `createddate` | <code>string</code> | No | The date when reports are created. |

**Returns:** `ReportListResponse|error`

**Sample code:**

```ballerina
revenue:ReportListResponse result = check revenueClient->listReports({token: "string"});
```

**Sample response:**

```json
{
  "Message": "string",
  "Result": [
    {
      "rep_desc": "string",
      "layout_name": "Sample name",
      "rep_name": "Sample name"
    }
  ],
  "status": "string"
}
```

</div>
</details>

<details>
<summary>downloadReport</summary>

<div>

Download a report.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `filename` | <code>string</code> | Yes | The name of the report file to be downloaded. |
| `headers` | <code>DownloadReportHeaders</code> | Yes | Request headers, including the required `token`. |

**Returns:** `byte[]|error?`

**Sample code:**

```ballerina
byte[]? result = check revenueClient->downloadReport("import.csv", {token: "string"});
```

**Sample response:**

The raw response content as `byte[]?`.

</div>
</details>

<details>
<summary>getReportSignedUrl</summary>

<div>

Get report signed URL.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `reportId` | <code>int</code> | Yes | The ID of the report to be downloaded. You can get the report ID in the (Get report list)[/other-api/revenue/operation/GET_ReportList] response. |
| `headers` | <code>GetReportSignedUrlHeaders</code> | Yes | Request headers, including the required `token`. |

**Returns:** `ReportSignedUrlResponse|error`

**Sample code:**

```ballerina
revenue:ReportSignedUrlResponse result = check revenueClient->getReportSignedUrl(1, {token: "string"});
```

**Sample response:**

```json
{
  "signed_url": "string",
  "success": false
}
```

</div>
</details>

#### Staging errors

<details>
<summary>getStagingErrors</summary>

<div>

Get staging error.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `errortype` | <code>"transaction"&#124;"event"</code> | Yes | The type of errors that you want to retrieve. |
| `headers` | <code>GetStagingErrorsHeaders</code> | Yes | Request headers, including the required `token`. |

**Returns:** `StagingErrorResponse|error?`

**Sample code:**

```ballerina
revenue:StagingErrorResponse? result = check revenueClient->getStagingErrors("transaction", {token: "string"});
```

**Sample response:**

```json
{
  "Result": [
    {
      "processed_flag": "string",
      "upload_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "updt_by": "string"
    }
  ],
  "status": "string"
}
```

</div>
</details>

#### BI view tasks

<details>
<summary>listBiViewTasks</summary>

<div>

Get all BI view task status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>ListBiViewTasksHeaders</code> | Yes | Request headers, including the required `token`. |

**Returns:** `BiViewTaskListResponse|error?`

**Sample code:**

```ballerina
revenue:BiViewTaskListResponse? result = check revenueClient->listBiViewTasks({token: "string"});
```

**Sample response:**

```json
{
  "status": "string"
}
```

</div>
</details>

<details>
<summary>getBiViewTask</summary>

<div>

Get active task details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `taskId` | <code>string</code> | Yes | The continuation token that was returned in the initial request. |
| `headers` | <code>GetBiViewTaskHeaders</code> | Yes | Request headers, including the required `token`. |

**Returns:** `BiViewTaskDetailsResponse|error?`

**Sample code:**

```ballerina
revenue:BiViewTaskDetailsResponse? result = check revenueClient->getBiViewTask("3fa85f64-5717-4562-b3fc-2c963f66afa6", {token: "string"});
```

**Sample response:**

```json
{
  "active": [
    {
      "metric": "string",
      "accumulate": 1,
      "task_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ],
  "completed": [
    "string"
  ],
  "draining": [
    "string"
  ],
  "stale": [
    "string"
  ]
}
```

</div>
</details>

<details>
<summary>cancelBiViewTask</summary>

<div>

Cancel BI view download tasks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `taskId` | <code>string</code> | Yes | The continuation token that is associated with the tasks to be canceled. |
| `headers` | <code>CancelBiViewTaskHeaders</code> | Yes | Request headers, including the required `token`. |

**Returns:** `error?`

**Sample code:**

```ballerina
check revenueClient->cancelBiViewTask("3fa85f64-5717-4562-b3fc-2c963f66afa6", {token: "string"});
```

</div>
</details>

#### Data collection jobs

<details>
<summary>createCollectionJob</summary>

<div>

Submit data collection job.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>RevenueJobRequest</code> | Yes | Data collection job request based on a revenue collection template. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RevenueJobResponse|error`

**Sample code:**

```ballerina
revenue:RevenueJobResponse result = check revenueClient->createCollectionJob({
    rc_template_name: "Sample name",
    org_id: 1
});
```

**Sample response:**

```json
{
  "message": "string",
  "success": false
}
```

</div>
</details>

<details>
<summary>getCollectionJob</summary>

<div>

Get data collection job details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `jobId` | <code>int</code> | Yes | The ID of the data collection job that you want to query. This is the ID that is returned when you submitted the data collection job. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `RevenueJobDetail|error`

**Sample code:**

```ballerina
revenue:RevenueJobDetail result = check revenueClient->getCollectionJob(1);
```

**Sample response:**

```json
{
  "data": {
    "crtd_dt": "string",
    "actual_start_date": "2026-01-15T00:00:00",
    "crtd_by": "string"
  },
  "success": false
}
```

</div>
</details>

#### Revenue programs

<details>
<summary>listPrograms</summary>

<div>

Get list of available programs and program parameters.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ProgramDetailsResponse|error`

**Sample code:**

```ballerina
revenue:ProgramDetailsResponse result = check revenueClient->listPrograms();
```

**Sample response:**

```json
{
  "data": [
    {
      "program_name": "Sample name",
      "program_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

<details>
<summary>submitProgram</summary>

<div>

Submit a program with specified parameters.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `programId` | <code>int</code> | Yes | The ID of the program that is to be submitted in Zuora Revenue. You can get the program ID by using the "Get list of available programs and program parameters" operation. |
| `orgId` | <code>int</code> | Yes | The ID of the organization for which the program is to be submitted. You can get the organization ID by using the "Get list of available organizations" operation. |
| `payload` | <code>SubmitJobRequest</code> | Yes | An array that contains the parameter values to be used for the program. For each parameter, you need to specify the parameter ID, sequence, and desired value. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `JobStatusResponse|error`

**Sample code:**

```ballerina
revenue:JobStatusResponse result = check revenueClient->submitProgram(1, 1, {
    parameters: [{
        sequence: 1,
        parameterValue: "string",
        parameterId: 1
    }]
});
```

**Sample response:**

```json
{
  "data": {
    "error_message": "string",
    "crtd_dt": "string",
    "actual_start_date": "2026-01-15T00:00:00"
  },
  "success": false
}
```

</div>
</details>

#### Revenue organizations

<details>
<summary>listRevenueOrgs</summary>

<div>

Get list of available organizations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `ProgramDetailsResponse|error`

**Sample code:**

```ballerina
revenue:ProgramDetailsResponse result = check revenueClient->listRevenueOrgs();
```

**Sample response:**

```json
{
  "data": [
    {
      "program_name": "Sample name",
      "program_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
    }
  ]
}
```

</div>
</details>

#### Job status

<details>
<summary>getJobStatus</summary>

<div>

Get the job status.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `jobId` | <code>int</code> | Yes | The ID of the Zuora Revenue job whose status is queried. This is the job ID returned when the program was submitted. |
| `orgId` | <code>int</code> | Yes | The ID of the organization that is specified when the job is submitted. |
| `headers` | <code>map&#60;string&#124;string[]&#62;</code> | No | Headers to be sent with the request. Defaults to `{}`. |

**Returns:** `JobStatusResponse|error`

**Sample code:**

```ballerina
revenue:JobStatusResponse result = check revenueClient->getJobStatus(1, 1);
```

**Sample response:**

```json
{
  "data": {
    "error_message": "string",
    "crtd_dt": "string",
    "actual_start_date": "2026-01-15T00:00:00"
  },
  "success": false
}
```

</div>
</details>
