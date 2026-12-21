---
connector: true
connector_name: "netsuite.crm"
title: "Actions"
toc_max_heading_level: 4
---

# Actions

The Oracle NetSuite CRM connector provides the client. It is built on the Oracle NetSuite connector, whose types it uses for the configuration, the options and the errors.

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Typed operations for the CRM records of Oracle NetSuite: campaigns, support cases, activities and messages. |

---

## Client

Typed operations for the CRM records of Oracle NetSuite: campaigns, support cases, activities and messages.

### Configuration

The client takes the `netsuite:ConnectionConfig` of the Oracle NetSuite connector. See its [configuration](../netsuite/actions.md#configuration) for all fields.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `accountId` | <code>string</code> | Required | NetSuite account ID, for example `1234567`, or `1234567_SB1` for a sandbox account. |
| `auth` | <code>netsuite:OAuth2ClientCredentialsConfig&#124;netsuite:TokenBasedAuthConfig</code> | Required | Authentication configuration: OAuth 2.0 client credentials (recommended) or token-based authentication. |
| `timeout` | <code>decimal</code> | `60` | The maximum time to wait (in seconds) for a response before closing the connection. |

### Initializing the client

```ballerina
import ballerinax/netsuite;
import ballerinax/netsuite.crm;

configurable string accountId = ?;
configurable string clientId = ?;
configurable string certificateId = ?;
configurable string privateKeyPath = ?;

crm:Client crmClient = check new ({
    accountId,
    auth: {
        clientId,
        certificateId,
        privateKey: {path: privateKeyPath}
    }
});
```

### Operations

A record is identified by its internal ID, or by its external ID with the `eid:` prefix, for example `eid:EXT-1001`.

The records are open: a custom field is set and read as a rest field, for example `{"custbody_channel": "web"}`. The `get` operations return a reference as a `RecordRef` and an enumeration value as an `EnumValue`, both with an `id` and a `refName`.

Every operation returns a `netsuite:Error` when it fails. See [error handling](../netsuite/actions.md#error-handling).

The operations take these options as named arguments, for example `'limit = 10` or `expandSubResources = true`:

| Options | Used by | Fields |
|---------|---------|--------|
| <code>GetQueries</code> | `get` | `expandSubResources`: whether to expand all sublists, sublist lines and subrecords. `fields`: names of the fields and sublists to return. |
| <code>netsuite:ListRecordsQueries</code> | `list` | `q`: filter condition, for example `email START_WITH "info"`. `limit`: maximum number of results in a page (1000 at most). `offset`: index of the first result of the page. |
| <code>netsuite:CreateOptions</code> | `create`, `transform` | `replace`: names of the sublists whose lines the request replaces. `propertyNameValidation` and `propertyValueValidation`: how NetSuite treats unknown property names and invalid values (`netsuite:ERROR`, `netsuite:WARNING` or `netsuite:IGNORE`). |
| <code>netsuite:UpdateOptions</code> | `update`, `upsert` | The fields of `netsuite:CreateOptions`, and `replaceSelectedFields`: whether the fields to delete are named in `replace`. |

#### Campaign

<details>
<summary>getCampaign</summary>

<div>

Gets a campaign.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Campaign|netsuite:Error`

Sample code:

```ballerina
crm:Campaign campaign = check crmClient->getCampaign("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCampaigns</summary>

<div>

Lists campaigns. Each item carries the `id` and `links` of a campaign.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check crmClient->listCampaigns('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createCampaign</summary>

<div>

Creates a campaign.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Campaign</code> | Yes | Fields of the campaign. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createCampaign({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/campaign/647"}
```

</div>

</details>

<details>
<summary>updateCampaign</summary>

<div>

Updates the given fields of a campaign.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign, or its external ID prefixed with `eid:`. |
| `payload` | <code>Campaign</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updateCampaign("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertCampaign</summary>

<div>

Creates the campaign with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the campaign, with or without the `eid:` prefix. |
| `payload` | <code>Campaign</code> | Yes | Fields of the campaign. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertCampaign("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/campaign/647"}
```

</div>

</details>

<details>
<summary>deleteCampaign</summary>

<div>

Deletes a campaign.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deleteCampaign("647");
```

</div>

</details>

#### Campaign Audience

<details>
<summary>getCampaignAudience</summary>

<div>

Gets a campaign audience.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign audience, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CampaignAudience|netsuite:Error`

Sample code:

```ballerina
crm:CampaignAudience campaignAudience = check crmClient->getCampaignAudience("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCampaignAudiences</summary>

<div>

Lists campaign audiences. Each item carries the `id` and `links` of a campaign audience.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check crmClient->listCampaignAudiences('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createCampaignAudience</summary>

<div>

Creates a campaign audience.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CampaignAudience</code> | Yes | Fields of the campaign audience. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createCampaignAudience({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/campaignAudience/647"}
```

</div>

</details>

<details>
<summary>updateCampaignAudience</summary>

<div>

Updates the given fields of a campaign audience.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign audience, or its external ID prefixed with `eid:`. |
| `payload` | <code>CampaignAudience</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updateCampaignAudience("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertCampaignAudience</summary>

<div>

Creates the campaign audience with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the campaign audience, with or without the `eid:` prefix. |
| `payload` | <code>CampaignAudience</code> | Yes | Fields of the campaign audience. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertCampaignAudience("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/campaignAudience/647"}
```

</div>

</details>

<details>
<summary>deleteCampaignAudience</summary>

<div>

Deletes a campaign audience.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign audience, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deleteCampaignAudience("647");
```

</div>

</details>

#### Campaign Category

<details>
<summary>getCampaignCategory</summary>

<div>

Gets a campaign category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign category, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CampaignCategory|netsuite:Error`

Sample code:

```ballerina
crm:CampaignCategory campaignCategory = check crmClient->getCampaignCategory("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCampaignCategories</summary>

<div>

Lists campaign categories. Each item carries the `id` and `links` of a campaign category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check crmClient->listCampaignCategories('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createCampaignCategory</summary>

<div>

Creates a campaign category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CampaignCategory</code> | Yes | Fields of the campaign category. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createCampaignCategory({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/campaignCategory/647"}
```

</div>

</details>

<details>
<summary>updateCampaignCategory</summary>

<div>

Updates the given fields of a campaign category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign category, or its external ID prefixed with `eid:`. |
| `payload` | <code>CampaignCategory</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updateCampaignCategory("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertCampaignCategory</summary>

<div>

Creates the campaign category with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the campaign category, with or without the `eid:` prefix. |
| `payload` | <code>CampaignCategory</code> | Yes | Fields of the campaign category. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertCampaignCategory("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/campaignCategory/647"}
```

</div>

</details>

<details>
<summary>deleteCampaignCategory</summary>

<div>

Deletes a campaign category.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign category, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deleteCampaignCategory("647");
```

</div>

</details>

#### Campaign Channel

<details>
<summary>getCampaignChannel</summary>

<div>

Gets a campaign channel.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign channel, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CampaignChannel|netsuite:Error`

Sample code:

```ballerina
crm:CampaignChannel campaignChannel = check crmClient->getCampaignChannel("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCampaignChannels</summary>

<div>

Lists campaign channels. Each item carries the `id` and `links` of a campaign channel.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check crmClient->listCampaignChannels('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createCampaignChannel</summary>

<div>

Creates a campaign channel.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CampaignChannel</code> | Yes | Fields of the campaign channel. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createCampaignChannel({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/campaignChannel/647"}
```

</div>

</details>

<details>
<summary>updateCampaignChannel</summary>

<div>

Updates the given fields of a campaign channel.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign channel, or its external ID prefixed with `eid:`. |
| `payload` | <code>CampaignChannel</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updateCampaignChannel("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertCampaignChannel</summary>

<div>

Creates the campaign channel with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the campaign channel, with or without the `eid:` prefix. |
| `payload` | <code>CampaignChannel</code> | Yes | Fields of the campaign channel. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertCampaignChannel("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/campaignChannel/647"}
```

</div>

</details>

<details>
<summary>deleteCampaignChannel</summary>

<div>

Deletes a campaign channel.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign channel, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deleteCampaignChannel("647");
```

</div>

</details>

#### Campaign Family

<details>
<summary>getCampaignFamily</summary>

<div>

Gets a campaign family.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign family, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CampaignFamily|netsuite:Error`

Sample code:

```ballerina
crm:CampaignFamily campaignFamily = check crmClient->getCampaignFamily("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCampaignFamilies</summary>

<div>

Lists campaign families. Each item carries the `id` and `links` of a campaign family.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check crmClient->listCampaignFamilies('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createCampaignFamily</summary>

<div>

Creates a campaign family.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CampaignFamily</code> | Yes | Fields of the campaign family. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createCampaignFamily({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/campaignFamily/647"}
```

</div>

</details>

<details>
<summary>updateCampaignFamily</summary>

<div>

Updates the given fields of a campaign family.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign family, or its external ID prefixed with `eid:`. |
| `payload` | <code>CampaignFamily</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updateCampaignFamily("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertCampaignFamily</summary>

<div>

Creates the campaign family with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the campaign family, with or without the `eid:` prefix. |
| `payload` | <code>CampaignFamily</code> | Yes | Fields of the campaign family. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertCampaignFamily("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/campaignFamily/647"}
```

</div>

</details>

<details>
<summary>deleteCampaignFamily</summary>

<div>

Deletes a campaign family.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign family, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deleteCampaignFamily("647");
```

</div>

</details>

#### Campaign Offer

<details>
<summary>getCampaignOffer</summary>

<div>

Gets a campaign offer.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign offer, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CampaignOffer|netsuite:Error`

Sample code:

```ballerina
crm:CampaignOffer campaignOffer = check crmClient->getCampaignOffer("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCampaignOffers</summary>

<div>

Lists campaign offers. Each item carries the `id` and `links` of a campaign offer.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check crmClient->listCampaignOffers('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createCampaignOffer</summary>

<div>

Creates a campaign offer.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CampaignOffer</code> | Yes | Fields of the campaign offer. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createCampaignOffer({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/campaignOffer/647"}
```

</div>

</details>

<details>
<summary>updateCampaignOffer</summary>

<div>

Updates the given fields of a campaign offer.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign offer, or its external ID prefixed with `eid:`. |
| `payload` | <code>CampaignOffer</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updateCampaignOffer("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertCampaignOffer</summary>

<div>

Creates the campaign offer with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the campaign offer, with or without the `eid:` prefix. |
| `payload` | <code>CampaignOffer</code> | Yes | Fields of the campaign offer. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertCampaignOffer("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/campaignOffer/647"}
```

</div>

</details>

<details>
<summary>deleteCampaignOffer</summary>

<div>

Deletes a campaign offer.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign offer, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deleteCampaignOffer("647");
```

</div>

</details>

#### Campaign Response

<details>
<summary>getCampaignResponse</summary>

<div>

Gets a campaign response.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign response, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CampaignResponse|netsuite:Error`

Sample code:

```ballerina
crm:CampaignResponse campaignResponse = check crmClient->getCampaignResponse("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCampaignResponses</summary>

<div>

Lists campaign responses. Each item carries the `id` and `links` of a campaign response.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check crmClient->listCampaignResponses('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createCampaignResponse</summary>

<div>

Creates a campaign response.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CampaignResponse</code> | Yes | Fields of the campaign response. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createCampaignResponse({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/campaignResponse/647"}
```

</div>

</details>

<details>
<summary>updateCampaignResponse</summary>

<div>

Updates the given fields of a campaign response.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign response, or its external ID prefixed with `eid:`. |
| `payload` | <code>CampaignResponse</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updateCampaignResponse("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertCampaignResponse</summary>

<div>

Creates the campaign response with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the campaign response, with or without the `eid:` prefix. |
| `payload` | <code>CampaignResponse</code> | Yes | Fields of the campaign response. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertCampaignResponse("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/campaignResponse/647"}
```

</div>

</details>

<details>
<summary>deleteCampaignResponse</summary>

<div>

Deletes a campaign response.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign response, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deleteCampaignResponse("647");
```

</div>

</details>

#### Campaign Search Engine

<details>
<summary>getCampaignSearchEngine</summary>

<div>

Gets a campaign search engine.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign search engine, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CampaignSearchEngine|netsuite:Error`

Sample code:

```ballerina
crm:CampaignSearchEngine campaignSearchEngine = check crmClient->getCampaignSearchEngine("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCampaignSearchEngines</summary>

<div>

Lists campaign search engines. Each item carries the `id` and `links` of a campaign search engine.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check crmClient->listCampaignSearchEngines('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createCampaignSearchEngine</summary>

<div>

Creates a campaign search engine.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CampaignSearchEngine</code> | Yes | Fields of the campaign search engine. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createCampaignSearchEngine({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/campaignSearchEngine/647"}
```

</div>

</details>

<details>
<summary>updateCampaignSearchEngine</summary>

<div>

Updates the given fields of a campaign search engine.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign search engine, or its external ID prefixed with `eid:`. |
| `payload` | <code>CampaignSearchEngine</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updateCampaignSearchEngine("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertCampaignSearchEngine</summary>

<div>

Creates the campaign search engine with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the campaign search engine, with or without the `eid:` prefix. |
| `payload` | <code>CampaignSearchEngine</code> | Yes | Fields of the campaign search engine. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertCampaignSearchEngine("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/campaignSearchEngine/647"}
```

</div>

</details>

<details>
<summary>deleteCampaignSearchEngine</summary>

<div>

Deletes a campaign search engine.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign search engine, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deleteCampaignSearchEngine("647");
```

</div>

</details>

#### Campaign Subscription

<details>
<summary>getCampaignSubscription</summary>

<div>

Gets a campaign subscription.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign subscription, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CampaignSubscription|netsuite:Error`

Sample code:

```ballerina
crm:CampaignSubscription campaignSubscription = check crmClient->getCampaignSubscription("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCampaignSubscriptions</summary>

<div>

Lists campaign subscriptions. Each item carries the `id` and `links` of a campaign subscription.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check crmClient->listCampaignSubscriptions('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createCampaignSubscription</summary>

<div>

Creates a campaign subscription.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CampaignSubscription</code> | Yes | Fields of the campaign subscription. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createCampaignSubscription({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/campaignSubscription/647"}
```

</div>

</details>

<details>
<summary>updateCampaignSubscription</summary>

<div>

Updates the given fields of a campaign subscription.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign subscription, or its external ID prefixed with `eid:`. |
| `payload` | <code>CampaignSubscription</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updateCampaignSubscription("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertCampaignSubscription</summary>

<div>

Creates the campaign subscription with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the campaign subscription, with or without the `eid:` prefix. |
| `payload` | <code>CampaignSubscription</code> | Yes | Fields of the campaign subscription. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertCampaignSubscription("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/campaignSubscription/647"}
```

</div>

</details>

<details>
<summary>deleteCampaignSubscription</summary>

<div>

Deletes a campaign subscription.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign subscription, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deleteCampaignSubscription("647");
```

</div>

</details>

#### Campaign Template

<details>
<summary>getCampaignTemplate</summary>

<div>

Gets a campaign template.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign template, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CampaignTemplate|netsuite:Error`

Sample code:

```ballerina
crm:CampaignTemplate campaignTemplate = check crmClient->getCampaignTemplate("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCampaignTemplates</summary>

<div>

Lists campaign templates. Each item carries the `id` and `links` of a campaign template.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check crmClient->listCampaignTemplates('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createCampaignTemplate</summary>

<div>

Creates a campaign template.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CampaignTemplate</code> | Yes | Fields of the campaign template. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createCampaignTemplate({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/campaignTemplate/647"}
```

</div>

</details>

<details>
<summary>updateCampaignTemplate</summary>

<div>

Updates the given fields of a campaign template.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign template, or its external ID prefixed with `eid:`. |
| `payload` | <code>CampaignTemplate</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updateCampaignTemplate("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertCampaignTemplate</summary>

<div>

Creates the campaign template with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the campaign template, with or without the `eid:` prefix. |
| `payload` | <code>CampaignTemplate</code> | Yes | Fields of the campaign template. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertCampaignTemplate("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/campaignTemplate/647"}
```

</div>

</details>

<details>
<summary>deleteCampaignTemplate</summary>

<div>

Deletes a campaign template.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign template, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deleteCampaignTemplate("647");
```

</div>

</details>

#### Campaign Vertical

<details>
<summary>getCampaignVertical</summary>

<div>

Gets a campaign vertical.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign vertical, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CampaignVertical|netsuite:Error`

Sample code:

```ballerina
crm:CampaignVertical campaignVertical = check crmClient->getCampaignVertical("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCampaignVerticals</summary>

<div>

Lists campaign verticals. Each item carries the `id` and `links` of a campaign vertical.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check crmClient->listCampaignVerticals('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createCampaignVertical</summary>

<div>

Creates a campaign vertical.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CampaignVertical</code> | Yes | Fields of the campaign vertical. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createCampaignVertical({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/campaignVertical/647"}
```

</div>

</details>

<details>
<summary>updateCampaignVertical</summary>

<div>

Updates the given fields of a campaign vertical.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign vertical, or its external ID prefixed with `eid:`. |
| `payload` | <code>CampaignVertical</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updateCampaignVertical("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertCampaignVertical</summary>

<div>

Creates the campaign vertical with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the campaign vertical, with or without the `eid:` prefix. |
| `payload` | <code>CampaignVertical</code> | Yes | Fields of the campaign vertical. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertCampaignVertical("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/campaignVertical/647"}
```

</div>

</details>

<details>
<summary>deleteCampaignVertical</summary>

<div>

Deletes a campaign vertical.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the campaign vertical, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deleteCampaignVertical("647");
```

</div>

</details>

#### Sales Campaign

<details>
<summary>getSalesCampaign</summary>

<div>

Gets a sales campaign.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the sales campaign, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `SalesCampaign|netsuite:Error`

Sample code:

```ballerina
crm:SalesCampaign salesCampaign = check crmClient->getSalesCampaign("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>createSalesCampaign</summary>

<div>

Creates a sales campaign.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SalesCampaign</code> | Yes | Fields of the sales campaign. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createSalesCampaign({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/salesCampaign/647"}
```

</div>

</details>

<details>
<summary>updateSalesCampaign</summary>

<div>

Updates the given fields of a sales campaign.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the sales campaign, or its external ID prefixed with `eid:`. |
| `payload` | <code>SalesCampaign</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updateSalesCampaign("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertSalesCampaign</summary>

<div>

Creates the sales campaign with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the sales campaign, with or without the `eid:` prefix. |
| `payload` | <code>SalesCampaign</code> | Yes | Fields of the sales campaign. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertSalesCampaign("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/salesCampaign/647"}
```

</div>

</details>

<details>
<summary>deleteSalesCampaign</summary>

<div>

Deletes a sales campaign.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the sales campaign, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deleteSalesCampaign("647");
```

</div>

</details>

#### Support Case

<details>
<summary>getSupportCase</summary>

<div>

Gets a support case.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the support case, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `SupportCase|netsuite:Error`

Sample code:

```ballerina
crm:SupportCase supportCase = check crmClient->getSupportCase("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listSupportCases</summary>

<div>

Lists support cases. Each item carries the `id` and `links` of a support case.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check crmClient->listSupportCases('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createSupportCase</summary>

<div>

Creates a support case.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SupportCase</code> | Yes | Fields of the support case. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createSupportCase({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/supportCase/647"}
```

</div>

</details>

<details>
<summary>updateSupportCase</summary>

<div>

Updates the given fields of a support case.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the support case, or its external ID prefixed with `eid:`. |
| `payload` | <code>SupportCase</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updateSupportCase("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertSupportCase</summary>

<div>

Creates the support case with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the support case, with or without the `eid:` prefix. |
| `payload` | <code>SupportCase</code> | Yes | Fields of the support case. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertSupportCase("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/supportCase/647"}
```

</div>

</details>

<details>
<summary>deleteSupportCase</summary>

<div>

Deletes a support case.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the support case, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deleteSupportCase("647");
```

</div>

</details>

#### Support Case Origin

<details>
<summary>getSupportCaseOrigin</summary>

<div>

Gets a support case origin.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the support case origin, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `SupportCaseOrigin|netsuite:Error`

Sample code:

```ballerina
crm:SupportCaseOrigin supportCaseOrigin = check crmClient->getSupportCaseOrigin("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listSupportCaseOrigins</summary>

<div>

Lists support case origins. Each item carries the `id` and `links` of a support case origin.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check crmClient->listSupportCaseOrigins('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createSupportCaseOrigin</summary>

<div>

Creates a support case origin.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SupportCaseOrigin</code> | Yes | Fields of the support case origin. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createSupportCaseOrigin({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/supportCaseOrigin/647"}
```

</div>

</details>

<details>
<summary>updateSupportCaseOrigin</summary>

<div>

Updates the given fields of a support case origin.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the support case origin, or its external ID prefixed with `eid:`. |
| `payload` | <code>SupportCaseOrigin</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updateSupportCaseOrigin("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertSupportCaseOrigin</summary>

<div>

Creates the support case origin with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the support case origin, with or without the `eid:` prefix. |
| `payload` | <code>SupportCaseOrigin</code> | Yes | Fields of the support case origin. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertSupportCaseOrigin("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/supportCaseOrigin/647"}
```

</div>

</details>

<details>
<summary>deleteSupportCaseOrigin</summary>

<div>

Deletes a support case origin.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the support case origin, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deleteSupportCaseOrigin("647");
```

</div>

</details>

#### Support Case Priority

<details>
<summary>getSupportCasePriority</summary>

<div>

Gets a support case priority.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the support case priority, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `SupportCasePriority|netsuite:Error`

Sample code:

```ballerina
crm:SupportCasePriority supportCasePriority = check crmClient->getSupportCasePriority("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listSupportCasePriorities</summary>

<div>

Lists support case priorities. Each item carries the `id` and `links` of a support case priority.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check crmClient->listSupportCasePriorities('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createSupportCasePriority</summary>

<div>

Creates a support case priority.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SupportCasePriority</code> | Yes | Fields of the support case priority. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createSupportCasePriority({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/supportCasePriority/647"}
```

</div>

</details>

<details>
<summary>updateSupportCasePriority</summary>

<div>

Updates the given fields of a support case priority.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the support case priority, or its external ID prefixed with `eid:`. |
| `payload` | <code>SupportCasePriority</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updateSupportCasePriority("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertSupportCasePriority</summary>

<div>

Creates the support case priority with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the support case priority, with or without the `eid:` prefix. |
| `payload` | <code>SupportCasePriority</code> | Yes | Fields of the support case priority. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertSupportCasePriority("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/supportCasePriority/647"}
```

</div>

</details>

<details>
<summary>deleteSupportCasePriority</summary>

<div>

Deletes a support case priority.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the support case priority, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deleteSupportCasePriority("647");
```

</div>

</details>

#### Support Case Status

<details>
<summary>getSupportCaseStatus</summary>

<div>

Gets a support case status.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the support case status, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `SupportCaseStatus|netsuite:Error`

Sample code:

```ballerina
crm:SupportCaseStatus supportCaseStatus = check crmClient->getSupportCaseStatus("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listSupportCaseStatuses</summary>

<div>

Lists support case statuses. Each item carries the `id` and `links` of a support case status.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check crmClient->listSupportCaseStatuses('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createSupportCaseStatus</summary>

<div>

Creates a support case status.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SupportCaseStatus</code> | Yes | Fields of the support case status. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createSupportCaseStatus({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/supportCaseStatus/647"}
```

</div>

</details>

<details>
<summary>updateSupportCaseStatus</summary>

<div>

Updates the given fields of a support case status.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the support case status, or its external ID prefixed with `eid:`. |
| `payload` | <code>SupportCaseStatus</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updateSupportCaseStatus("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertSupportCaseStatus</summary>

<div>

Creates the support case status with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the support case status, with or without the `eid:` prefix. |
| `payload` | <code>SupportCaseStatus</code> | Yes | Fields of the support case status. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertSupportCaseStatus("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/supportCaseStatus/647"}
```

</div>

</details>

<details>
<summary>deleteSupportCaseStatus</summary>

<div>

Deletes a support case status.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the support case status, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deleteSupportCaseStatus("647");
```

</div>

</details>

#### Support Case Type

<details>
<summary>getSupportCaseType</summary>

<div>

Gets a support case type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the support case type, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `SupportCaseType|netsuite:Error`

Sample code:

```ballerina
crm:SupportCaseType supportCaseType = check crmClient->getSupportCaseType("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listSupportCaseTypes</summary>

<div>

Lists support case types. Each item carries the `id` and `links` of a support case type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check crmClient->listSupportCaseTypes('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createSupportCaseType</summary>

<div>

Creates a support case type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SupportCaseType</code> | Yes | Fields of the support case type. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createSupportCaseType({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/supportCaseType/647"}
```

</div>

</details>

<details>
<summary>updateSupportCaseType</summary>

<div>

Updates the given fields of a support case type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the support case type, or its external ID prefixed with `eid:`. |
| `payload` | <code>SupportCaseType</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updateSupportCaseType("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertSupportCaseType</summary>

<div>

Creates the support case type with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the support case type, with or without the `eid:` prefix. |
| `payload` | <code>SupportCaseType</code> | Yes | Fields of the support case type. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertSupportCaseType("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/supportCaseType/647"}
```

</div>

</details>

<details>
<summary>deleteSupportCaseType</summary>

<div>

Deletes a support case type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the support case type, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deleteSupportCaseType("647");
```

</div>

</details>

#### Issue

<details>
<summary>getIssue</summary>

<div>

Gets an issue.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the issue, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Issue|netsuite:Error`

Sample code:

```ballerina
crm:Issue issue = check crmClient->getIssue("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listIssues</summary>

<div>

Lists issues. Each item carries the `id` and `links` of an issue.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check crmClient->listIssues('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createIssue</summary>

<div>

Creates an issue.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Issue</code> | Yes | Fields of the issue. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createIssue({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/issue/647"}
```

</div>

</details>

<details>
<summary>updateIssue</summary>

<div>

Updates the given fields of an issue.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the issue, or its external ID prefixed with `eid:`. |
| `payload` | <code>Issue</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updateIssue("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertIssue</summary>

<div>

Creates the issue with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the issue, with or without the `eid:` prefix. |
| `payload` | <code>Issue</code> | Yes | Fields of the issue. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertIssue("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/issue/647"}
```

</div>

</details>

<details>
<summary>deleteIssue</summary>

<div>

Deletes an issue.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the issue, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deleteIssue("647");
```

</div>

</details>

#### Topic

<details>
<summary>getTopic</summary>

<div>

Gets a topic.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the topic, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Topic|netsuite:Error`

Sample code:

```ballerina
crm:Topic topic = check crmClient->getTopic("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listTopics</summary>

<div>

Lists topics. Each item carries the `id` and `links` of a topic.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check crmClient->listTopics('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createTopic</summary>

<div>

Creates a topic.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Topic</code> | Yes | Fields of the topic. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createTopic({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/topic/647"}
```

</div>

</details>

<details>
<summary>updateTopic</summary>

<div>

Updates the given fields of a topic.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the topic, or its external ID prefixed with `eid:`. |
| `payload` | <code>Topic</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updateTopic("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertTopic</summary>

<div>

Creates the topic with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the topic, with or without the `eid:` prefix. |
| `payload` | <code>Topic</code> | Yes | Fields of the topic. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertTopic("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/topic/647"}
```

</div>

</details>

<details>
<summary>deleteTopic</summary>

<div>

Deletes a topic.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the topic, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deleteTopic("647");
```

</div>

</details>

#### Transcript

<details>
<summary>getTranscript</summary>

<div>

Gets a transcript.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the transcript, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Transcript|netsuite:Error`

Sample code:

```ballerina
crm:Transcript transcript = check crmClient->getTranscript("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listTranscripts</summary>

<div>

Lists transcripts. Each item carries the `id` and `links` of a transcript.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check crmClient->listTranscripts('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createTranscript</summary>

<div>

Creates a transcript.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Transcript</code> | Yes | Fields of the transcript. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createTranscript({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/transcript/647"}
```

</div>

</details>

<details>
<summary>updateTranscript</summary>

<div>

Updates the given fields of a transcript.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the transcript, or its external ID prefixed with `eid:`. |
| `payload` | <code>Transcript</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updateTranscript("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertTranscript</summary>

<div>

Creates the transcript with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the transcript, with or without the `eid:` prefix. |
| `payload` | <code>Transcript</code> | Yes | Fields of the transcript. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertTranscript("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/transcript/647"}
```

</div>

</details>

<details>
<summary>deleteTranscript</summary>

<div>

Deletes a transcript.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the transcript, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deleteTranscript("647");
```

</div>

</details>

#### Calendar Event

<details>
<summary>getCalendarEvent</summary>

<div>

Gets a calendar event.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the calendar event, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `CalendarEvent|netsuite:Error`

Sample code:

```ballerina
crm:CalendarEvent calendarEvent = check crmClient->getCalendarEvent("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listCalendarEvents</summary>

<div>

Lists calendar events. Each item carries the `id` and `links` of a calendar event.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check crmClient->listCalendarEvents('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createCalendarEvent</summary>

<div>

Creates a calendar event.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CalendarEvent</code> | Yes | Fields of the calendar event. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createCalendarEvent({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/calendarEvent/647"}
```

</div>

</details>

<details>
<summary>updateCalendarEvent</summary>

<div>

Updates the given fields of a calendar event.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the calendar event, or its external ID prefixed with `eid:`. |
| `payload` | <code>CalendarEvent</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updateCalendarEvent("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertCalendarEvent</summary>

<div>

Creates the calendar event with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the calendar event, with or without the `eid:` prefix. |
| `payload` | <code>CalendarEvent</code> | Yes | Fields of the calendar event. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertCalendarEvent("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/calendarEvent/647"}
```

</div>

</details>

<details>
<summary>deleteCalendarEvent</summary>

<div>

Deletes a calendar event.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the calendar event, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deleteCalendarEvent("647");
```

</div>

</details>

#### Phone Call

<details>
<summary>getPhoneCall</summary>

<div>

Gets a phone call.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the phone call, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `PhoneCall|netsuite:Error`

Sample code:

```ballerina
crm:PhoneCall phoneCall = check crmClient->getPhoneCall("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listPhoneCalls</summary>

<div>

Lists phone calls. Each item carries the `id` and `links` of a phone call.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check crmClient->listPhoneCalls('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createPhoneCall</summary>

<div>

Creates a phone call.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PhoneCall</code> | Yes | Fields of the phone call. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createPhoneCall({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/phoneCall/647"}
```

</div>

</details>

<details>
<summary>updatePhoneCall</summary>

<div>

Updates the given fields of a phone call.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the phone call, or its external ID prefixed with `eid:`. |
| `payload` | <code>PhoneCall</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updatePhoneCall("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertPhoneCall</summary>

<div>

Creates the phone call with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the phone call, with or without the `eid:` prefix. |
| `payload` | <code>PhoneCall</code> | Yes | Fields of the phone call. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertPhoneCall("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/phoneCall/647"}
```

</div>

</details>

<details>
<summary>deletePhoneCall</summary>

<div>

Deletes a phone call.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the phone call, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deletePhoneCall("647");
```

</div>

</details>

#### Task

<details>
<summary>getTask</summary>

<div>

Gets a task.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the task, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Task|netsuite:Error`

Sample code:

```ballerina
crm:Task task = check crmClient->getTask("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listTasks</summary>

<div>

Lists tasks. Each item carries the `id` and `links` of a task.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check crmClient->listTasks('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createTask</summary>

<div>

Creates a task.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Task</code> | Yes | Fields of the task. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createTask({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/task/647"}
```

</div>

</details>

<details>
<summary>updateTask</summary>

<div>

Updates the given fields of a task.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the task, or its external ID prefixed with `eid:`. |
| `payload` | <code>Task</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updateTask("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertTask</summary>

<div>

Creates the task with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the task, with or without the `eid:` prefix. |
| `payload` | <code>Task</code> | Yes | Fields of the task. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertTask("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/task/647"}
```

</div>

</details>

<details>
<summary>deleteTask</summary>

<div>

Deletes a task.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the task, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deleteTask("647");
```

</div>

</details>

#### Message

<details>
<summary>getMessage</summary>

<div>

Gets a message.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the message, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Message|netsuite:Error`

Sample code:

```ballerina
crm:Message message = check crmClient->getMessage("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listMessages</summary>

<div>

Lists messages. Each item carries the `id` and `links` of a message.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check crmClient->listMessages('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createMessage</summary>

<div>

Creates a message.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Message</code> | Yes | Fields of the message. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createMessage({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/message/647"}
```

</div>

</details>

<details>
<summary>updateMessage</summary>

<div>

Updates the given fields of a message.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the message, or its external ID prefixed with `eid:`. |
| `payload` | <code>Message</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updateMessage("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertMessage</summary>

<div>

Creates the message with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the message, with or without the `eid:` prefix. |
| `payload` | <code>Message</code> | Yes | Fields of the message. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertMessage("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/message/647"}
```

</div>

</details>

<details>
<summary>deleteMessage</summary>

<div>

Deletes a message.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the message, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deleteMessage("647");
```

</div>

</details>

#### Goal

<details>
<summary>getGoal</summary>

<div>

Gets a goal.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the goal, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Goal|netsuite:Error`

Sample code:

```ballerina
crm:Goal goal = check crmClient->getGoal("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listGoals</summary>

<div>

Lists goals. Each item carries the `id` and `links` of a goal.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check crmClient->listGoals('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createGoal</summary>

<div>

Creates a goal.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Goal</code> | Yes | Fields of the goal. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createGoal({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/goal/647"}
```

</div>

</details>

<details>
<summary>updateGoal</summary>

<div>

Updates the given fields of a goal.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the goal, or its external ID prefixed with `eid:`. |
| `payload` | <code>Goal</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updateGoal("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertGoal</summary>

<div>

Creates the goal with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the goal, with or without the `eid:` prefix. |
| `payload` | <code>Goal</code> | Yes | Fields of the goal. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertGoal("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/goal/647"}
```

</div>

</details>

<details>
<summary>deleteGoal</summary>

<div>

Deletes a goal.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the goal, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deleteGoal("647");
```

</div>

</details>

#### Note Type

<details>
<summary>getNoteType</summary>

<div>

Gets a note type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the note type, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `NoteType|netsuite:Error`

Sample code:

```ballerina
crm:NoteType noteType = check crmClient->getNoteType("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listNoteTypes</summary>

<div>

Lists note types. Each item carries the `id` and `links` of a note type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check crmClient->listNoteTypes('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createNoteType</summary>

<div>

Creates a note type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>NoteType</code> | Yes | Fields of the note type. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createNoteType({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/noteType/647"}
```

</div>

</details>

<details>
<summary>updateNoteType</summary>

<div>

Updates the given fields of a note type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the note type, or its external ID prefixed with `eid:`. |
| `payload` | <code>NoteType</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updateNoteType("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertNoteType</summary>

<div>

Creates the note type with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the note type, with or without the `eid:` prefix. |
| `payload` | <code>NoteType</code> | Yes | Fields of the note type. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertNoteType("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/noteType/647"}
```

</div>

</details>

<details>
<summary>deleteNoteType</summary>

<div>

Deletes a note type.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the note type, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deleteNoteType("647");
```

</div>

</details>

#### Email Template

<details>
<summary>getEmailTemplate</summary>

<div>

Gets an email template.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the email template, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `EmailTemplate|netsuite:Error`

Sample code:

```ballerina
crm:EmailTemplate emailTemplate = check crmClient->getEmailTemplate("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listEmailTemplates</summary>

<div>

Lists email templates. Each item carries the `id` and `links` of an email template.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check crmClient->listEmailTemplates('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createEmailTemplate</summary>

<div>

Creates an email template.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>EmailTemplate</code> | Yes | Fields of the email template. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createEmailTemplate({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/emailTemplate/647"}
```

</div>

</details>

<details>
<summary>updateEmailTemplate</summary>

<div>

Updates the given fields of an email template.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the email template, or its external ID prefixed with `eid:`. |
| `payload` | <code>EmailTemplate</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updateEmailTemplate("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertEmailTemplate</summary>

<div>

Creates the email template with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the email template, with or without the `eid:` prefix. |
| `payload` | <code>EmailTemplate</code> | Yes | Fields of the email template. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertEmailTemplate("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/emailTemplate/647"}
```

</div>

</details>

<details>
<summary>deleteEmailTemplate</summary>

<div>

Deletes an email template.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the email template, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deleteEmailTemplate("647");
```

</div>

</details>

#### Entity Group

<details>
<summary>getEntityGroup</summary>

<div>

Gets an entity group.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the entity group, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `EntityGroup|netsuite:Error`

Sample code:

```ballerina
crm:EntityGroup entityGroup = check crmClient->getEntityGroup("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</div>

</details>

<details>
<summary>listEntityGroups</summary>

<div>

Lists entity groups. Each item carries the `id` and `links` of an entity group.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check crmClient->listEntityGroups('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</div>

</details>

<details>
<summary>createEntityGroup</summary>

<div>

Creates an entity group.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>EntityGroup</code> | Yes | Fields of the entity group. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check crmClient->createEntityGroup({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/entityGroup/647"}
```

</div>

</details>

<details>
<summary>updateEntityGroup</summary>

<div>

Updates the given fields of an entity group.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the entity group, or its external ID prefixed with `eid:`. |
| `payload` | <code>EntityGroup</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->updateEntityGroup("647", {externalId: "EXT-1001"});
```

</div>

</details>

<details>
<summary>upsertEntityGroup</summary>

<div>

Creates the entity group with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the entity group, with or without the `eid:` prefix. |
| `payload` | <code>EntityGroup</code> | Yes | Fields of the entity group. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check crmClient->upsertEntityGroup("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/entityGroup/647"}
```

</div>

</details>

<details>
<summary>deleteEntityGroup</summary>

<div>

Deletes an entity group.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the entity group, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check crmClient->deleteEntityGroup("647");
```

</div>

</details>

