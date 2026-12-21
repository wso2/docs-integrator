---
title: Actions
---

# Actions

The Oracle NetSuite Billing connector provides the client. It is built on the Oracle NetSuite connector, whose types it uses for the configuration, the options and the errors.

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Typed operations for the Billing records of Oracle NetSuite: billing accounts, schedules, charges, subscriptions, price plans and usage. |

---

## Client

Typed operations for the Billing records of Oracle NetSuite: billing accounts, schedules, charges, subscriptions, price plans and usage.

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
import ballerinax/netsuite.billing;

configurable string accountId = ?;
configurable string clientId = ?;
configurable string certificateId = ?;
configurable string privateKeyPath = ?;

billing:Client billingClient = check new ({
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

#### Billing Account

<details>
<summary>getBillingAccount</summary>

Gets a billing account.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the billing account, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `BillingAccount|netsuite:Error`

Sample code:

```ballerina
billing:BillingAccount billingAccount = check billingClient->getBillingAccount("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listBillingAccounts</summary>

Lists billing accounts. Each item carries the `id` and `links` of a billing account.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check billingClient->listBillingAccounts('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createBillingAccount</summary>

Creates a billing account.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BillingAccount</code> | Yes | Fields of the billing account. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check billingClient->createBillingAccount({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/billingAccount/647"}
```

</details>

<details>
<summary>updateBillingAccount</summary>

Updates the given fields of a billing account.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the billing account, or its external ID prefixed with `eid:`. |
| `payload` | <code>BillingAccount</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check billingClient->updateBillingAccount("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertBillingAccount</summary>

Creates the billing account with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the billing account, with or without the `eid:` prefix. |
| `payload` | <code>BillingAccount</code> | Yes | Fields of the billing account. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check billingClient->upsertBillingAccount("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/billingAccount/647"}
```

</details>

<details>
<summary>deleteBillingAccount</summary>

Deletes a billing account.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the billing account, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check billingClient->deleteBillingAccount("647");
```

</details>

#### Billing Schedule

<details>
<summary>getBillingSchedule</summary>

Gets a billing schedule.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the billing schedule, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `BillingSchedule|netsuite:Error`

Sample code:

```ballerina
billing:BillingSchedule billingSchedule = check billingClient->getBillingSchedule("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listBillingSchedules</summary>

Lists billing schedules. Each item carries the `id` and `links` of a billing schedule.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check billingClient->listBillingSchedules('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createBillingSchedule</summary>

Creates a billing schedule.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BillingSchedule</code> | Yes | Fields of the billing schedule. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check billingClient->createBillingSchedule({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/billingSchedule/647"}
```

</details>

<details>
<summary>updateBillingSchedule</summary>

Updates the given fields of a billing schedule.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the billing schedule, or its external ID prefixed with `eid:`. |
| `payload` | <code>BillingSchedule</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check billingClient->updateBillingSchedule("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertBillingSchedule</summary>

Creates the billing schedule with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the billing schedule, with or without the `eid:` prefix. |
| `payload` | <code>BillingSchedule</code> | Yes | Fields of the billing schedule. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check billingClient->upsertBillingSchedule("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/billingSchedule/647"}
```

</details>

<details>
<summary>deleteBillingSchedule</summary>

Deletes a billing schedule.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the billing schedule, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check billingClient->deleteBillingSchedule("647");
```

</details>

#### Billing Revenue Event

<details>
<summary>getBillingRevenueEvent</summary>

Gets a billing revenue event.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the billing revenue event, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `BillingRevenueEvent|netsuite:Error`

Sample code:

```ballerina
billing:BillingRevenueEvent billingRevenueEvent = check billingClient->getBillingRevenueEvent("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listBillingRevenueEvents</summary>

Lists billing revenue events. Each item carries the `id` and `links` of a billing revenue event.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check billingClient->listBillingRevenueEvents('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createBillingRevenueEvent</summary>

Creates a billing revenue event.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>BillingRevenueEvent</code> | Yes | Fields of the billing revenue event. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check billingClient->createBillingRevenueEvent({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/billingRevenueEvent/647"}
```

</details>

<details>
<summary>updateBillingRevenueEvent</summary>

Updates the given fields of a billing revenue event.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the billing revenue event, or its external ID prefixed with `eid:`. |
| `payload` | <code>BillingRevenueEvent</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check billingClient->updateBillingRevenueEvent("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertBillingRevenueEvent</summary>

Creates the billing revenue event with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the billing revenue event, with or without the `eid:` prefix. |
| `payload` | <code>BillingRevenueEvent</code> | Yes | Fields of the billing revenue event. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check billingClient->upsertBillingRevenueEvent("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/billingRevenueEvent/647"}
```

</details>

<details>
<summary>deleteBillingRevenueEvent</summary>

Deletes a billing revenue event.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the billing revenue event, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check billingClient->deleteBillingRevenueEvent("647");
```

</details>

#### Charge

<details>
<summary>getCharge</summary>

Gets a charge.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the charge, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Charge|netsuite:Error`

Sample code:

```ballerina
billing:Charge charge = check billingClient->getCharge("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listCharges</summary>

Lists charges. Each item carries the `id` and `links` of a charge.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check billingClient->listCharges('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createCharge</summary>

Creates a charge.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Charge</code> | Yes | Fields of the charge. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check billingClient->createCharge({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/charge/647"}
```

</details>

<details>
<summary>updateCharge</summary>

Updates the given fields of a charge.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the charge, or its external ID prefixed with `eid:`. |
| `payload` | <code>Charge</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check billingClient->updateCharge("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertCharge</summary>

Creates the charge with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the charge, with or without the `eid:` prefix. |
| `payload` | <code>Charge</code> | Yes | Fields of the charge. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check billingClient->upsertCharge("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/charge/647"}
```

</details>

<details>
<summary>deleteCharge</summary>

Deletes a charge.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the charge, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check billingClient->deleteCharge("647");
```

</details>

#### Subscription

<details>
<summary>getSubscription</summary>

Gets a subscription.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the subscription, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Subscription|netsuite:Error`

Sample code:

```ballerina
billing:Subscription subscription = check billingClient->getSubscription("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listSubscriptions</summary>

Lists subscriptions. Each item carries the `id` and `links` of a subscription.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check billingClient->listSubscriptions('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createSubscription</summary>

Creates a subscription.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Subscription</code> | Yes | Fields of the subscription. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check billingClient->createSubscription({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/subscription/647"}
```

</details>

<details>
<summary>updateSubscription</summary>

Updates the given fields of a subscription.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the subscription, or its external ID prefixed with `eid:`. |
| `payload` | <code>Subscription</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check billingClient->updateSubscription("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertSubscription</summary>

Creates the subscription with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the subscription, with or without the `eid:` prefix. |
| `payload` | <code>Subscription</code> | Yes | Fields of the subscription. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check billingClient->upsertSubscription("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/subscription/647"}
```

</details>

<details>
<summary>deleteSubscription</summary>

Deletes a subscription.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the subscription, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check billingClient->deleteSubscription("647");
```

</details>

#### Subscription Change Order

<details>
<summary>getSubscriptionChangeOrder</summary>

Gets a subscription change order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the subscription change order, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `SubscriptionChangeOrder|netsuite:Error`

Sample code:

```ballerina
billing:SubscriptionChangeOrder subscriptionChangeOrder = check billingClient->getSubscriptionChangeOrder("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listSubscriptionChangeOrders</summary>

Lists subscription change orders. Each item carries the `id` and `links` of a subscription change order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check billingClient->listSubscriptionChangeOrders('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createSubscriptionChangeOrder</summary>

Creates a subscription change order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SubscriptionChangeOrder</code> | Yes | Fields of the subscription change order. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check billingClient->createSubscriptionChangeOrder({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/subscriptionChangeOrder/647"}
```

</details>

<details>
<summary>updateSubscriptionChangeOrder</summary>

Updates the given fields of a subscription change order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the subscription change order, or its external ID prefixed with `eid:`. |
| `payload` | <code>SubscriptionChangeOrder</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check billingClient->updateSubscriptionChangeOrder("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertSubscriptionChangeOrder</summary>

Creates the subscription change order with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the subscription change order, with or without the `eid:` prefix. |
| `payload` | <code>SubscriptionChangeOrder</code> | Yes | Fields of the subscription change order. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check billingClient->upsertSubscriptionChangeOrder("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/subscriptionChangeOrder/647"}
```

</details>

<details>
<summary>deleteSubscriptionChangeOrder</summary>

Deletes a subscription change order.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the subscription change order, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check billingClient->deleteSubscriptionChangeOrder("647");
```

</details>

#### Subscription Line

<details>
<summary>getSubscriptionLine</summary>

Gets a subscription line.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the subscription line, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `SubscriptionLine|netsuite:Error`

Sample code:

```ballerina
billing:SubscriptionLine subscriptionLine = check billingClient->getSubscriptionLine("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listSubscriptionLines</summary>

Lists subscription lines. Each item carries the `id` and `links` of a subscription line.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check billingClient->listSubscriptionLines('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createSubscriptionLine</summary>

Creates a subscription line.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SubscriptionLine</code> | Yes | Fields of the subscription line. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check billingClient->createSubscriptionLine({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/subscriptionLine/647"}
```

</details>

<details>
<summary>updateSubscriptionLine</summary>

Updates the given fields of a subscription line.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the subscription line, or its external ID prefixed with `eid:`. |
| `payload` | <code>SubscriptionLine</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check billingClient->updateSubscriptionLine("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertSubscriptionLine</summary>

Creates the subscription line with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the subscription line, with or without the `eid:` prefix. |
| `payload` | <code>SubscriptionLine</code> | Yes | Fields of the subscription line. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check billingClient->upsertSubscriptionLine("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/subscriptionLine/647"}
```

</details>

<details>
<summary>deleteSubscriptionLine</summary>

Deletes a subscription line.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the subscription line, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check billingClient->deleteSubscriptionLine("647");
```

</details>

#### Subscription Plan

<details>
<summary>getSubscriptionPlan</summary>

Gets a subscription plan.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the subscription plan, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `SubscriptionPlan|netsuite:Error`

Sample code:

```ballerina
billing:SubscriptionPlan subscriptionPlan = check billingClient->getSubscriptionPlan("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listSubscriptionPlans</summary>

Lists subscription plans. Each item carries the `id` and `links` of a subscription plan.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check billingClient->listSubscriptionPlans('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createSubscriptionPlan</summary>

Creates a subscription plan.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SubscriptionPlan</code> | Yes | Fields of the subscription plan. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check billingClient->createSubscriptionPlan({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/subscriptionPlan/647"}
```

</details>

<details>
<summary>updateSubscriptionPlan</summary>

Updates the given fields of a subscription plan.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the subscription plan, or its external ID prefixed with `eid:`. |
| `payload` | <code>SubscriptionPlan</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check billingClient->updateSubscriptionPlan("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertSubscriptionPlan</summary>

Creates the subscription plan with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the subscription plan, with or without the `eid:` prefix. |
| `payload` | <code>SubscriptionPlan</code> | Yes | Fields of the subscription plan. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check billingClient->upsertSubscriptionPlan("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/subscriptionPlan/647"}
```

</details>

<details>
<summary>deleteSubscriptionPlan</summary>

Deletes a subscription plan.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the subscription plan, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check billingClient->deleteSubscriptionPlan("647");
```

</details>

#### Subscription Term

<details>
<summary>getSubscriptionTerm</summary>

Gets a subscription term.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the subscription term, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `SubscriptionTerm|netsuite:Error`

Sample code:

```ballerina
billing:SubscriptionTerm subscriptionTerm = check billingClient->getSubscriptionTerm("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listSubscriptionTerms</summary>

Lists subscription terms. Each item carries the `id` and `links` of a subscription term.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check billingClient->listSubscriptionTerms('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createSubscriptionTerm</summary>

Creates a subscription term.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SubscriptionTerm</code> | Yes | Fields of the subscription term. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check billingClient->createSubscriptionTerm({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/subscriptionTerm/647"}
```

</details>

<details>
<summary>updateSubscriptionTerm</summary>

Updates the given fields of a subscription term.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the subscription term, or its external ID prefixed with `eid:`. |
| `payload` | <code>SubscriptionTerm</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check billingClient->updateSubscriptionTerm("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertSubscriptionTerm</summary>

Creates the subscription term with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the subscription term, with or without the `eid:` prefix. |
| `payload` | <code>SubscriptionTerm</code> | Yes | Fields of the subscription term. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check billingClient->upsertSubscriptionTerm("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/subscriptionTerm/647"}
```

</details>

<details>
<summary>deleteSubscriptionTerm</summary>

Deletes a subscription term.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the subscription term, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check billingClient->deleteSubscriptionTerm("647");
```

</details>

#### Price Book

<details>
<summary>getPriceBook</summary>

Gets a price book.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the price book, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `PriceBook|netsuite:Error`

Sample code:

```ballerina
billing:PriceBook priceBook = check billingClient->getPriceBook("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listPriceBooks</summary>

Lists price books. Each item carries the `id` and `links` of a price book.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check billingClient->listPriceBooks('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createPriceBook</summary>

Creates a price book.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PriceBook</code> | Yes | Fields of the price book. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check billingClient->createPriceBook({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/priceBook/647"}
```

</details>

<details>
<summary>updatePriceBook</summary>

Updates the given fields of a price book.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the price book, or its external ID prefixed with `eid:`. |
| `payload` | <code>PriceBook</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check billingClient->updatePriceBook("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertPriceBook</summary>

Creates the price book with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the price book, with or without the `eid:` prefix. |
| `payload` | <code>PriceBook</code> | Yes | Fields of the price book. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check billingClient->upsertPriceBook("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/priceBook/647"}
```

</details>

<details>
<summary>deletePriceBook</summary>

Deletes a price book.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the price book, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check billingClient->deletePriceBook("647");
```

</details>

#### Price Plan

<details>
<summary>getPricePlan</summary>

Gets a price plan.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the price plan, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `PricePlan|netsuite:Error`

Sample code:

```ballerina
billing:PricePlan pricePlan = check billingClient->getPricePlan("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listPricePlans</summary>

Lists price plans. Each item carries the `id` and `links` of a price plan.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check billingClient->listPricePlans('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createPricePlan</summary>

Creates a price plan.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>PricePlan</code> | Yes | Fields of the price plan. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check billingClient->createPricePlan({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/pricePlan/647"}
```

</details>

<details>
<summary>updatePricePlan</summary>

Updates the given fields of a price plan.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the price plan, or its external ID prefixed with `eid:`. |
| `payload` | <code>PricePlan</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check billingClient->updatePricePlan("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertPricePlan</summary>

Creates the price plan with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the price plan, with or without the `eid:` prefix. |
| `payload` | <code>PricePlan</code> | Yes | Fields of the price plan. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check billingClient->upsertPricePlan("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/pricePlan/647"}
```

</details>

<details>
<summary>deletePricePlan</summary>

Deletes a price plan.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the price plan, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check billingClient->deletePricePlan("647");
```

</details>

#### Usage

<details>
<summary>getUsage</summary>

Gets an usage record.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the usage record, or its external ID prefixed with `eid:`. |
| `queries` | <code>GetQueries</code> | No | Query options. |

Returns: `Usage|netsuite:Error`

Sample code:

```ballerina
billing:Usage usage = check billingClient->getUsage("107");
```

Sample response:

```ballerina
{"id": "107", "links": [...], ...}
```

</details>

<details>
<summary>listUsages</summary>

Lists usage records. Each item carries the `id` and `links` of an usage record.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `queries` | <code>netsuite:ListRecordsQueries</code> | No | Filter and paging options. |

Returns: `netsuite:RecordCollection|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordCollection page = check billingClient->listUsages('limit = 10);
```

Sample response:

```ballerina
{"items": [{"id": "107", "links": [...]}], "count": 1, "hasMore": false, "offset": 0, "totalResults": 1}
```

</details>

<details>
<summary>createUsage</summary>

Creates an usage record.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>Usage</code> | Yes | Fields of the usage record. |
| `options` | <code>netsuite:CreateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error`

Sample code:

```ballerina
netsuite:RecordLocation created = check billingClient->createUsage({externalId: "EXT-1001"});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/usage/647"}
```

</details>

<details>
<summary>updateUsage</summary>

Updates the given fields of an usage record.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the usage record, or its external ID prefixed with `eid:`. |
| `payload` | <code>Usage</code> | Yes | Fields to change. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check billingClient->updateUsage("647", {externalId: "EXT-1001"});
```

</details>

<details>
<summary>upsertUsage</summary>

Creates the usage record with the given external ID, or updates it if it exists.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `externalId` | <code>string</code> | Yes | External ID of the usage record, with or without the `eid:` prefix. |
| `payload` | <code>Usage</code> | Yes | Fields of the usage record. |
| `options` | <code>netsuite:UpdateOptions</code> | No | Options of the request. |

Returns: `netsuite:RecordLocation|netsuite:Error?`

Sample code:

```ballerina
netsuite:RecordLocation? result = check billingClient->upsertUsage("EXT-1001", {});
```

Sample response:

```ballerina
{"id": "647", "location": "https://1234567.suitetalk.api.netsuite.com/services/rest/record/v1/usage/647"}
```

</details>

<details>
<summary>deleteUsage</summary>

Deletes an usage record.

Parameters:

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `id` | <code>string</code> | Yes | Internal ID of the usage record, or its external ID prefixed with `eid:`. |

Returns: `netsuite:Error?`

Sample code:

```ballerina
check billingClient->deleteUsage("647");
```

</details>
