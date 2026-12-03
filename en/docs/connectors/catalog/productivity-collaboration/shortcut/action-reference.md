---
connector: true
connector_name: "shortcut"
toc_max_heading_level: 4
title: "Actions"
---

# Actions

The Shortcut connector exposes the following clients:

Available clients:

| Client | Purpose |
|--------|---------|
| [`Client`](#client) | Provides full access to all Shortcut REST API resources for managing stories, epics, iterations, workflows, and other project management entities. |

---

## Client

The `Client` provides full programmatic access to all Shortcut REST API v3 resources, including stories, epics, iterations, workflows, categories, labels, groups, projects, members, documents, files, objectives, and entity templates.

### Configuration

**ConnectionConfig**

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `httpVersion` | <code>http:HttpVersion</code> | <code>http:HTTP\_2\_0</code> | The HTTP version understood by the client |
| `http1Settings` | <code>http:ClientHttp1Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/1.x protocol |
| `http2Settings` | <code>http:ClientHttp2Settings</code> | <code>&#123;&#125;</code> | Configurations related to HTTP/2 protocol |
| `timeout` | <code>decimal</code> | <code>30</code> | The maximum time to wait (in seconds) for a response before closing the connection |
| `forwarded` | <code>string</code> | <code>"disable"</code> | The choice of setting `forwarded`/`x-forwarded` header |
| `followRedirects` | <code>http:FollowRedirects</code> | Optional | Configurations associated with redirection |
| `poolConfig` | <code>http:PoolConfiguration</code> | Optional | Configurations associated with request pooling |
| `cache` | <code>http:CacheConfig</code> | <code>&#123;&#125;</code> | HTTP caching related configurations |
| `compression` | <code>http:Compression</code> | <code>http:COMPRESSION\_AUTO</code> | Specifies the way of handling compression (`accept-encoding`) header |
| `circuitBreaker` | <code>http:CircuitBreakerConfig</code> | Optional | Configurations associated with the behaviour of the Circuit Breaker |
| `retryConfig` | <code>http:RetryConfig</code> | Optional | Configurations associated with retrying |
| `cookieConfig` | <code>http:CookieConfig</code> | Optional | Configurations associated with cookies |
| `responseLimits` | <code>http:ResponseLimitConfigs</code> | <code>&#123;&#125;</code> | Configurations associated with inbound response size limits |
| `secureSocket` | <code>http:ClientSecureSocket</code> | Optional | SSL/TLS-related options |
| `proxy` | <code>http:ProxyConfig</code> | Optional | Proxy server related options |
| `socketConfig` | <code>http:ClientSocketConfig</code> | <code>&#123;&#125;</code> | Provides settings related to client socket configuration |
| `validation` | <code>boolean</code> | <code>true</code> | Enables the inbound payload validation functionality provided by the constraint package |
| `laxDataBinding` | <code>boolean</code> | <code>true</code> | Enables relaxed data binding; `nil` values are treated as optional and absent fields as `nilable` types |

### Initializing the client

```ballerina
import ballerinax/shortcut;

shortcut:ApiKeysConfig config = {
    shortcutToken: "<SHORTCUT_API_TOKEN>"
};
shortcut:Client client = check new (config);
```

### Operations

#### Categories

<details>
<summary>listCategories</summary>

<div>

Lists all Categories available in the workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Category[]|error`

**Sample code:**

```ballerina
shortcut:Category[] categories = check client->listCategories();
```

**Sample response:**

```json
[
  {
    "id": 12,
    "entity_type": "category",
    "name": "Design",
    "type": "milestone",
    "color": "#ff0000",
    "archived": false,
    "created_at": "2024-01-10T09:00:00Z",
    "updated_at": "2024-06-01T14:00:00Z",
    "external_id": null,
    "global_id": "cat-12"
  }
]
```

</div>
</details>

<details>
<summary>createCategory</summary>

<div>

Creates a new Category in the workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateCategory</code> | Yes | Payload for the Create Category operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Category|error`

**Sample code:**

```ballerina
shortcut:Category category = check client->createCategory({
    name: "Design",
    color: "#ff0000"
});
```

**Sample response:**

```json
{
  "id": 12,
  "entity_type": "category",
  "name": "Design",
  "type": "milestone",
  "color": "#ff0000",
  "archived": false,
  "created_at": "2024-01-10T09:00:00Z",
  "updated_at": "2024-01-10T09:00:00Z",
  "external_id": null,
  "global_id": "cat-12"
}
```

</div>
</details>

<details>
<summary>getCategory</summary>

<div>

Retrieves a single Category by its unique ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `categoryPublicId` | <code>int</code> | Yes | The unique ID of the Category |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Category|error`

**Sample code:**

```ballerina
shortcut:Category category = check client->getCategory(12);
```

**Sample response:**

```json
{
  "id": 12,
  "entity_type": "category",
  "name": "Design",
  "type": "milestone",
  "color": "#ff0000",
  "archived": false,
  "created_at": "2024-01-10T09:00:00Z",
  "updated_at": "2024-06-01T14:00:00Z",
  "external_id": null,
  "global_id": "cat-12"
}
```

</div>
</details>

<details>
<summary>updateCategory</summary>

<div>

Updates an existing Category by its unique ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `categoryPublicId` | <code>int</code> | Yes | The unique ID of the Category you wish to update |
| `payload` | <code>UpdateCategory</code> | Yes | Payload for the Update Category operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Category|error`

**Sample code:**

```ballerina
shortcut:Category category = check client->updateCategory(12, {name: "Design v2", archived: false});
```

**Sample response:**

```json
{
  "id": 12,
  "entity_type": "category",
  "name": "Design v2",
  "type": "milestone",
  "color": "#ff0000",
  "archived": false,
  "created_at": "2024-01-10T09:00:00Z",
  "updated_at": "2024-07-01T12:00:00Z",
  "external_id": null,
  "global_id": "cat-12"
}
```

</div>
</details>

<details>
<summary>deleteCategory</summary>

<div>

Deletes a Category by its unique ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `categoryPublicId` | <code>int</code> | Yes | The unique ID of the Category |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteCategory(12);
```

</div>
</details>

<details>
<summary>listCategoryMilestones</summary>

<div>

Lists all Milestones associated with a specific Category.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `categoryPublicId` | <code>int</code> | Yes | The unique ID of the Category |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Milestone[]|error`

**Sample code:**

```ballerina
shortcut:Milestone[] milestones = check client->listCategoryMilestones(12);
```

**Sample response:**

```json
[
  {
    "id": 55,
    "entity_type": "milestone",
    "name": "Q1 Release",
    "state": "in progress",
    "started": true,
    "completed": false,
    "archived": false,
    "app_url": "https://app.shortcut.com/workspace/milestones/55",
    "global_id": "ml-55",
    "description": "First quarter release",
    "created_at": "2024-01-01T00:00:00Z",
    "updated_at": "2024-03-01T00:00:00Z",
    "started_at": "2024-01-02T00:00:00Z",
    "completed_at": null,
    "started_at_override": null,
    "completed_at_override": null,
    "position": 1,
    "stats": {"num_related_documents": 2, "average_cycle_time": 0, "average_lead_time": 0},
    "categories": [],
    "key_result_ids": []
  }
]
```

</div>
</details>

<details>
<summary>listCategoryObjectives</summary>

<div>

Lists all Objectives associated with a specific Category.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `categoryPublicId` | <code>int</code> | Yes | The unique ID of the Category |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Milestone[]|error`

**Sample code:**

```ballerina
shortcut:Milestone[] objectives = check client->listCategoryObjectives(12);
```

**Sample response:**

```json
[
  {
    "id": 70,
    "entity_type": "milestone",
    "name": "Increase Coverage",
    "state": "to do",
    "started": false,
    "completed": false,
    "archived": false,
    "app_url": "https://app.shortcut.com/workspace/objectives/70",
    "global_id": "obj-70",
    "description": "Improve test coverage to 80%",
    "created_at": "2024-02-01T00:00:00Z",
    "updated_at": "2024-02-01T00:00:00Z",
    "started_at": null,
    "completed_at": null,
    "started_at_override": null,
    "completed_at_override": null,
    "position": 1,
    "stats": {"num_related_documents": 0, "average_cycle_time": 0, "average_lead_time": 0},
    "categories": [],
    "key_result_ids": []
  }
]
```

</div>
</details>

#### Custom Fields

<details>
<summary>listCustomFields</summary>

<div>

Lists all Custom Fields defined in the workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `CustomField[]|error`

**Sample code:**

```ballerina
shortcut:CustomField[] fields = check client->listCustomFields();
```

**Sample response:**

```json
[
  {
    "id": "abc123-def456",
    "entity_type": "custom-field",
    "name": "Priority",
    "description": "Story priority level",
    "field_type": "enum",
    "enabled": true,
    "position": 1,
    "icon_set_identifier": "priority",
    "values": [
      {"id": "val-1", "entity_type": "custom-field-enum-value", "value": "High", "enabled": true, "position": 1, "color_key": null}
    ],
    "created_at": "2024-01-01T00:00:00Z",
    "updated_at": "2024-01-01T00:00:00Z"
  }
]
```

</div>
</details>

<details>
<summary>getCustomField</summary>

<div>

Retrieves a single Custom Field by its unique ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customFieldPublicId` | <code>string</code> | Yes | The unique ID of the CustomField |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `CustomField|error`

**Sample code:**

```ballerina
shortcut:CustomField field = check client->getCustomField("abc123-def456");
```

**Sample response:**

```json
{
  "id": "abc123-def456",
  "entity_type": "custom-field",
  "name": "Priority",
  "description": "Story priority level",
  "field_type": "enum",
  "enabled": true,
  "position": 1,
  "icon_set_identifier": "priority",
  "values": [],
  "created_at": "2024-01-01T00:00:00Z",
  "updated_at": "2024-01-01T00:00:00Z"
}
```

</div>
</details>

<details>
<summary>updateCustomField</summary>

<div>

Updates an existing Custom Field by its unique ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customFieldPublicId` | <code>string</code> | Yes | The unique ID of the CustomField |
| `payload` | <code>UpdateCustomField</code> | Yes | Payload for the Update Custom Field operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `CustomField|error`

**Sample code:**

```ballerina
shortcut:CustomField field = check client->updateCustomField("abc123-def456", {name: "Severity", enabled: true});
```

**Sample response:**

```json
{
  "id": "abc123-def456",
  "entity_type": "custom-field",
  "name": "Severity",
  "description": "Story priority level",
  "field_type": "enum",
  "enabled": true,
  "position": 1,
  "icon_set_identifier": "priority",
  "values": [],
  "created_at": "2024-01-01T00:00:00Z",
  "updated_at": "2024-07-01T00:00:00Z"
}
```

</div>
</details>

<details>
<summary>deleteCustomField</summary>

<div>

Deletes a Custom Field by its unique ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `customFieldPublicId` | <code>string</code> | Yes | The unique ID of the CustomField |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteCustomField("abc123-def456");
```

</div>
</details>

#### Documents

<details>
<summary>listDocs</summary>

<div>

Lists all Documents (slim view) available in the workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `DocSlim[]|error`

**Sample code:**

```ballerina
shortcut:DocSlim[] docs = check client->listDocs();
```

**Sample response:**

```json
[
  {
    "id": "doc-uuid-001",
    "title": "Architecture Decision Record",
    "app_url": "https://app.shortcut.com/workspace/docs/doc-uuid-001"
  }
]
```

</div>
</details>

<details>
<summary>createDoc</summary>

<div>

Creates a new Document in the workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateDoc</code> | Yes | Payload for the Create Doc operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `DocSlim|error`

**Sample code:**

```ballerina
shortcut:DocSlim doc = check client->createDoc({title: "Sprint Retro Notes"});
```

**Sample response:**

```json
{
  "id": "doc-uuid-002",
  "title": "Sprint Retro Notes",
  "app_url": "https://app.shortcut.com/workspace/docs/doc-uuid-002"
}
```

</div>
</details>

<details>
<summary>getDoc</summary>

<div>

Retrieves the full content of a Document by its public ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `docPublicId` | <code>string</code> | Yes | The Doc's public ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |
| `contentFormat` | <code>"markdown"&#124;"html"</code> | No | Format of the content to return; defaults to `"markdown"` |

**Returns:** `Doc|error`

**Sample code:**

```ballerina
shortcut:Doc doc = check client->getDoc("doc-uuid-002");
```

**Sample response:**

```json
{
  "id": "doc-uuid-002",
  "title": "Sprint Retro Notes",
  "app_url": "https://app.shortcut.com/workspace/docs/doc-uuid-002",
  "content": "# Sprint Retro Notes\n\nWhat went well...",
  "created_at": "2024-06-01T10:00:00Z",
  "updated_at": "2024-06-01T11:00:00Z"
}
```

</div>
</details>

<details>
<summary>updateDoc</summary>

<div>

Updates an existing Document by its public ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `docPublicId` | <code>string</code> | Yes | The Doc's public ID |
| `payload` | <code>UpdateDoc</code> | Yes | Payload for the Update Doc operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Doc|error`

**Sample code:**

```ballerina
shortcut:Doc doc = check client->updateDoc("doc-uuid-002", {title: "Sprint Retro Notes — Updated"});
```

**Sample response:**

```json
{
  "id": "doc-uuid-002",
  "title": "Sprint Retro Notes — Updated",
  "app_url": "https://app.shortcut.com/workspace/docs/doc-uuid-002",
  "content": "# Sprint Retro Notes\n\nWhat went well...",
  "created_at": "2024-06-01T10:00:00Z",
  "updated_at": "2024-07-01T09:00:00Z"
}
```

</div>
</details>

<details>
<summary>deleteDoc</summary>

<div>

Deletes a Document by its public ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `docPublicId` | <code>string</code> | Yes | The Doc's public ID |
| `payload` | <code>GetDoc</code> | Yes | Payload for the Delete Doc operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteDoc("doc-uuid-002", {});
```

</div>
</details>

<details>
<summary>listDocumentEpics</summary>

<div>

Lists all Epics linked to a specific Document.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `docPublicId` | <code>string</code> | Yes | The public ID of the Document |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `EpicSlim[]|error`

**Sample code:**

```ballerina
shortcut:EpicSlim[] epics = check client->listDocumentEpics("doc-uuid-002");
```

**Sample response:**

```json
[
  {
    "id": 101,
    "entity_type": "epic",
    "name": "Authentication Revamp",
    "state": "in progress",
    "started": true,
    "completed": false,
    "archived": false,
    "app_url": "https://app.shortcut.com/workspace/epics/101",
    "global_id": "ep-101"
  }
]
```

</div>
</details>

<details>
<summary>linkDocumentToEpic</summary>

<div>

Links a Document to a specific Epic.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `docPublicId` | <code>string</code> | Yes | The public ID of the Document |
| `epicPublicId` | <code>int</code> | Yes | The public ID of the Epic |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->linkDocumentToEpic("doc-uuid-002", 101);
```

</div>
</details>

<details>
<summary>unlinkDocumentFromEpic</summary>

<div>

Removes the link between a Document and a specific Epic.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `docPublicId` | <code>string</code> | Yes | The public ID of the Document |
| `epicPublicId` | <code>int</code> | Yes | The public ID of the Epic |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->unlinkDocumentFromEpic("doc-uuid-002", 101);
```

</div>
</details>

#### Entity Templates

<details>
<summary>listEntityTemplates</summary>

<div>

Lists all Entity Templates defined in the workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `EntityTemplate[]|error`

**Sample code:**

```ballerina
shortcut:EntityTemplate[] templates = check client->listEntityTemplates();
```

**Sample response:**

```json
[
  {
    "id": "tmpl-uuid-001",
    "entity_type": "entity-template",
    "name": "Bug Report",
    "created_at": "2024-01-01T00:00:00Z",
    "updated_at": "2024-01-01T00:00:00Z",
    "author_id": "member-uuid-001",
    "story_contents": {
      "story_type": "bug",
      "description": "Steps to reproduce:\n1. ...",
      "tasks": [],
      "labels": []
    }
  }
]
```

</div>
</details>

<details>
<summary>createEntityTemplate</summary>

<div>

Creates a new Entity Template from scratch.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateEntityTemplate</code> | Yes | Request parameters for creating an entirely new entity template |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `EntityTemplate|error`

**Sample code:**

```ballerina
shortcut:EntityTemplate template = check client->createEntityTemplate({
    name: "Bug Report",
    storyContents: {storyType: "bug"}
});
```

**Sample response:**

```json
{
  "id": "tmpl-uuid-002",
  "entity_type": "entity-template",
  "name": "Bug Report",
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-01T10:00:00Z",
  "author_id": "member-uuid-001",
  "story_contents": {
    "story_type": "bug",
    "description": null,
    "tasks": [],
    "labels": []
  }
}
```

</div>
</details>

<details>
<summary>disableStoryTemplates</summary>

<div>

Disables Story Templates for the entire workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->disableStoryTemplates();
```

</div>
</details>

<details>
<summary>enableStoryTemplates</summary>

<div>

Enables Story Templates for the entire workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->enableStoryTemplates();
```

</div>
</details>

<details>
<summary>getEntityTemplate</summary>

<div>

Retrieves a single Entity Template by its unique ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `entityTemplatePublicId` | <code>string</code> | Yes | The unique ID of the entity template |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `EntityTemplate|error`

**Sample code:**

```ballerina
shortcut:EntityTemplate template = check client->getEntityTemplate("tmpl-uuid-002");
```

**Sample response:**

```json
{
  "id": "tmpl-uuid-002",
  "entity_type": "entity-template",
  "name": "Bug Report",
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-01T10:00:00Z",
  "author_id": "member-uuid-001",
  "story_contents": {
    "story_type": "bug",
    "description": null,
    "tasks": [],
    "labels": []
  }
}
```

</div>
</details>

<details>
<summary>updateEntityTemplate</summary>

<div>

Updates an existing Entity Template's name or story contents.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `entityTemplatePublicId` | <code>string</code> | Yes | The unique ID of the template to be updated |
| `payload` | <code>UpdateEntityTemplate</code> | Yes | Request parameters for changing either a template's name or any of the attributes it is designed to pre-populate |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `EntityTemplate|error`

**Sample code:**

```ballerina
shortcut:EntityTemplate template = check client->updateEntityTemplate("tmpl-uuid-002", {name: "Bug Report v2"});
```

**Sample response:**

```json
{
  "id": "tmpl-uuid-002",
  "entity_type": "entity-template",
  "name": "Bug Report v2",
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-10T08:00:00Z",
  "author_id": "member-uuid-001",
  "story_contents": {
    "story_type": "bug",
    "tasks": [],
    "labels": []
  }
}
```

</div>
</details>

<details>
<summary>deleteEntityTemplate</summary>

<div>

Deletes an Entity Template by its unique ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `entityTemplatePublicId` | <code>string</code> | Yes | The unique ID of the entity template |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteEntityTemplate("tmpl-uuid-002");
```

</div>
</details>

#### Epic Workflow

<details>
<summary>getEpicWorkflow</summary>

<div>

Retrieves the workflow used for Epics in the workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `EpicWorkflow|error`

**Sample code:**

```ballerina
shortcut:EpicWorkflow workflow = check client->getEpicWorkflow();
```

**Sample response:**

```json
{
  "id": 1,
  "entity_type": "epic-workflow",
  "created_at": "2023-01-01T00:00:00Z",
  "updated_at": "2024-01-01T00:00:00Z",
  "default_epic_state_id": 500000016,
  "epic_states": [
    {
      "id": 500000016,
      "entity_type": "epic-state",
      "name": "to do",
      "type": "unstarted",
      "position": 0,
      "color": "#e8e8e8",
      "created_at": "2023-01-01T00:00:00Z",
      "updated_at": "2023-01-01T00:00:00Z"
    }
  ]
}
```

</div>
</details>

#### Epics

<details>
<summary>listEpics</summary>

<div>

Lists all Epics in the workspace, optionally filtering by archived state. This example shows how to inspect each epic's story progress, as demonstrated in the `epic_progress_report` example.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |
| `includes_description` | <code>boolean</code> | No | Whether to include the epic description in the response |

**Returns:** `EpicSlim[]|error`

**Sample code:**

```ballerina
shortcut:EpicSlim[] epics = check client->listEpics();
```

**Sample response:**

```json
[
  {
    "id": 101,
    "entity_type": "epic",
    "name": "Authentication Revamp",
    "state": "in progress",
    "started": true,
    "completed": false,
    "archived": false,
    "app_url": "https://app.shortcut.com/workspace/epics/101",
    "global_id": "ep-101",
    "deadline": "2024-09-30",
    "stats": {
      "num_stories_total": 10,
      "num_stories_done": 4,
      "num_stories_started": 3,
      "num_stories_unstarted": 3,
      "num_related_documents": 1
    },
    "created_at": "2024-01-01T00:00:00Z",
    "updated_at": "2024-06-01T00:00:00Z"
  }
]
```

</div>
</details>

<details>
<summary>createEpic</summary>

<div>

Creates a new Epic in the workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateEpic</code> | Yes | Payload for the Create Epic operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Epic|error`

**Sample code:**

```ballerina
shortcut:Epic epic = check client->createEpic({name: "Mobile App Redesign"});
```

**Sample response:**

```json
{
  "id": 102,
  "entity_type": "epic",
  "name": "Mobile App Redesign",
  "state": "to do",
  "started": false,
  "completed": false,
  "archived": false,
  "app_url": "https://app.shortcut.com/workspace/epics/102",
  "global_id": "ep-102",
  "description": "",
  "deadline": null,
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-01T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>listEpicsPaginated</summary>

<div>

Lists Epics using cursor-based pagination.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |
| `next` | <code>string</code> | No | The next page cursor token |
| `pageSize` | <code>int</code> | No | The number of results to include per page |

**Returns:** `EpicPaginatedResults|error`

**Sample code:**

```ballerina
shortcut:EpicPaginatedResults result = check client->listEpicsPaginated(pageSize = 25);
```

**Sample response:**

```json
{
  "data": [
    {
      "id": 101,
      "entity_type": "epic",
      "name": "Authentication Revamp",
      "state": "in progress"
    }
  ],
  "total": 50,
  "next": "cursor-token-page-2"
}
```

</div>
</details>

<details>
<summary>getEpic</summary>

<div>

Retrieves a single Epic including all details such as deadline and story counts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `epicPublicId` | <code>int</code> | Yes | The unique ID of the Epic |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Epic|error`

**Sample code:**

```ballerina
shortcut:Epic epic = check client->getEpic(101);
```

**Sample response:**

```json
{
  "id": 101,
  "entity_type": "epic",
  "name": "Authentication Revamp",
  "description": "Modernise authentication flows.",
  "state": "in progress",
  "started": true,
  "completed": false,
  "archived": false,
  "deadline": "2024-09-30",
  "app_url": "https://app.shortcut.com/workspace/epics/101",
  "global_id": "ep-101",
  "created_at": "2024-01-01T00:00:00Z",
  "updated_at": "2024-06-01T00:00:00Z"
}
```

</div>
</details>

<details>
<summary>updateEpic</summary>

<div>

Updates an existing Epic's attributes such as name, state, deadline, or owner.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `epicPublicId` | <code>int</code> | Yes | The unique ID of the Epic |
| `payload` | <code>UpdateEpic</code> | Yes | Payload for the Update Epic operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Epic|error`

**Sample code:**

```ballerina
shortcut:Epic epic = check client->updateEpic(101, {deadline: "2024-10-15", state: "in progress"});
```

**Sample response:**

```json
{
  "id": 101,
  "entity_type": "epic",
  "name": "Authentication Revamp",
  "state": "in progress",
  "deadline": "2024-10-15",
  "started": true,
  "completed": false,
  "archived": false,
  "app_url": "https://app.shortcut.com/workspace/epics/101",
  "global_id": "ep-101",
  "created_at": "2024-01-01T00:00:00Z",
  "updated_at": "2024-07-01T12:00:00Z"
}
```

</div>
</details>

<details>
<summary>deleteEpic</summary>

<div>

Deletes an Epic by its unique ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `epicPublicId` | <code>int</code> | Yes | The unique ID of the Epic |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteEpic(102);
```

</div>
</details>

<details>
<summary>listEpicComments</summary>

<div>

Lists all threaded comments on a specific Epic.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `epicPublicId` | <code>int</code> | Yes | The unique ID of the Epic |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `ThreadedComment[]|error`

**Sample code:**

```ballerina
shortcut:ThreadedComment[] comments = check client->listEpicComments(101);
```

**Sample response:**

```json
[
  {
    "id": 5001,
    "entity_type": "epic-comment",
    "text": "Looks good, proceeding.",
    "author_id": "member-uuid-001",
    "deleted": false,
    "created_at": "2024-05-01T10:00:00Z",
    "updated_at": "2024-05-01T10:00:00Z",
    "app_url": "https://app.shortcut.com/workspace/epics/101/comments/5001",
    "member_mention_ids": [],
    "group_mention_ids": [],
    "mention_ids": [],
    "external_id": null,
    "comments": []
  }
]
```

</div>
</details>

<details>
<summary>createEpicComment</summary>

<div>

Adds a comment to a specific Epic.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `epicPublicId` | <code>int</code> | Yes | The ID of the associated Epic |
| `payload` | <code>CreateEpicComment</code> | Yes | Payload for the Create Epic Comment operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `ThreadedComment|error`

**Sample code:**

```ballerina
shortcut:ThreadedComment comment = check client->createEpicComment(101, {text: "Ready for review."});
```

**Sample response:**

```json
{
  "id": 5002,
  "entity_type": "epic-comment",
  "text": "Ready for review.",
  "author_id": "member-uuid-001",
  "deleted": false,
  "created_at": "2024-07-01T11:00:00Z",
  "updated_at": "2024-07-01T11:00:00Z",
  "app_url": "https://app.shortcut.com/workspace/epics/101/comments/5002",
  "member_mention_ids": [],
  "group_mention_ids": [],
  "mention_ids": [],
  "external_id": null,
  "comments": []
}
```

</div>
</details>

<details>
<summary>getEpicComment</summary>

<div>

Retrieves a single comment from an Epic.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `epicPublicId` | <code>int</code> | Yes | The ID of the associated Epic |
| `commentPublicId` | <code>int</code> | Yes | The ID of the Comment |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `ThreadedComment|error`

**Sample code:**

```ballerina
shortcut:ThreadedComment comment = check client->getEpicComment(101, 5002);
```

**Sample response:**

```json
{
  "id": 5002,
  "entity_type": "epic-comment",
  "text": "Ready for review.",
  "author_id": "member-uuid-001",
  "deleted": false,
  "created_at": "2024-07-01T11:00:00Z",
  "updated_at": "2024-07-01T11:00:00Z",
  "app_url": "https://app.shortcut.com/workspace/epics/101/comments/5002",
  "member_mention_ids": [],
  "group_mention_ids": [],
  "mention_ids": [],
  "external_id": null,
  "comments": []
}
```

</div>
</details>

<details>
<summary>updateEpicComment</summary>

<div>

Updates the text of an existing Epic comment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `epicPublicId` | <code>int</code> | Yes | The ID of the associated Epic |
| `commentPublicId` | <code>int</code> | Yes | The ID of the Comment |
| `payload` | <code>UpdateComment</code> | Yes | Payload for the Update Epic Comment operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `ThreadedComment|error`

**Sample code:**

```ballerina
shortcut:ThreadedComment comment = check client->updateEpicComment(101, 5002, {text: "Approved."});
```

**Sample response:**

```json
{
  "id": 5002,
  "entity_type": "epic-comment",
  "text": "Approved.",
  "author_id": "member-uuid-001",
  "deleted": false,
  "created_at": "2024-07-01T11:00:00Z",
  "updated_at": "2024-07-02T08:00:00Z",
  "app_url": "https://app.shortcut.com/workspace/epics/101/comments/5002",
  "member_mention_ids": [],
  "group_mention_ids": [],
  "mention_ids": [],
  "external_id": null,
  "comments": []
}
```

</div>
</details>

<details>
<summary>createEpicCommentComment</summary>

<div>

Adds a threaded reply to an existing Epic comment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `epicPublicId` | <code>int</code> | Yes | The ID of the associated Epic |
| `commentPublicId` | <code>int</code> | Yes | The ID of the parent Epic Comment |
| `payload` | <code>CreateCommentComment</code> | Yes | Payload for the Create Epic Comment Comment operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `ThreadedComment|error`

**Sample code:**

```ballerina
shortcut:ThreadedComment reply = check client->createEpicCommentComment(101, 5002, {text: "Agreed!"});
```

**Sample response:**

```json
{
  "id": 5003,
  "entity_type": "epic-comment",
  "text": "Agreed!",
  "author_id": "member-uuid-002",
  "deleted": false,
  "created_at": "2024-07-02T09:00:00Z",
  "updated_at": "2024-07-02T09:00:00Z",
  "app_url": "https://app.shortcut.com/workspace/epics/101/comments/5003",
  "member_mention_ids": [],
  "group_mention_ids": [],
  "mention_ids": [],
  "external_id": null,
  "comments": []
}
```

</div>
</details>

<details>
<summary>deleteEpicComment</summary>

<div>

Deletes a comment from an Epic.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `epicPublicId` | <code>int</code> | Yes | The ID of the associated Epic |
| `commentPublicId` | <code>int</code> | Yes | The ID of the Comment |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteEpicComment(101, 5003);
```

</div>
</details>

<details>
<summary>listEpicDocuments</summary>

<div>

Lists all Documents linked to a specific Epic.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `epicPublicId` | <code>int</code> | Yes | The unique ID of the Epic |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `DocSlim[]|error`

**Sample code:**

```ballerina
shortcut:DocSlim[] docs = check client->listEpicDocuments(101);
```

**Sample response:**

```json
[
  {
    "id": "doc-uuid-002",
    "title": "Sprint Retro Notes — Updated",
    "app_url": "https://app.shortcut.com/workspace/docs/doc-uuid-002"
  }
]
```

</div>
</details>

<details>
<summary>getEpicHealth</summary>

<div>

Retrieves the current health status of a specific Epic.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `epicPublicId` | <code>int</code> | Yes | The unique ID of the Epic |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Health|error`

**Sample code:**

```ballerina
shortcut:Health health = check client->getEpicHealth(101);
```

**Sample response:**

```json
{
  "id": "health-uuid-001",
  "entity_type": "health",
  "status": "On Track",
  "text": "Everything is going as planned.",
  "author_id": "member-uuid-001",
  "created_at": "2024-06-01T09:00:00Z"
}
```

</div>
</details>

<details>
<summary>createEpicHealth</summary>

<div>

Creates a new health status entry for a specific Epic.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `epicPublicId` | <code>int</code> | Yes | The unique ID of the Epic |
| `payload` | <code>CreateEpicHealth</code> | Yes | Payload for the Create Epic Health operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Health|error`

**Sample code:**

```ballerina
shortcut:Health health = check client->createEpicHealth(101, {status: "At Risk", text: "Blocked on design reviews."});
```

**Sample response:**

```json
{
  "id": "health-uuid-002",
  "entity_type": "health",
  "status": "At Risk",
  "text": "Blocked on design reviews.",
  "author_id": "member-uuid-001",
  "created_at": "2024-07-01T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>listEpicHealths</summary>

<div>

Retrieves the full health history for a specific Epic.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `epicPublicId` | <code>int</code> | Yes | The unique ID of the Epic |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Health[]|error`

**Sample code:**

```ballerina
shortcut:Health[] history = check client->listEpicHealths(101);
```

**Sample response:**

```json
[
  {
    "id": "health-uuid-001",
    "entity_type": "health",
    "status": "On Track",
    "text": "Everything is going as planned.",
    "author_id": "member-uuid-001",
    "created_at": "2024-06-01T09:00:00Z"
  },
  {
    "id": "health-uuid-002",
    "entity_type": "health",
    "status": "At Risk",
    "text": "Blocked on design reviews.",
    "author_id": "member-uuid-001",
    "created_at": "2024-07-01T10:00:00Z"
  }
]
```

</div>
</details>

<details>
<summary>listEpicStories</summary>

<div>

Lists all Stories belonging to a specific Epic.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `epicPublicId` | <code>int</code> | Yes | The unique ID of the Epic |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |
| `includesDescription` | <code>boolean</code> | No | Whether to return Stories with their descriptions |

**Returns:** `StorySlim[]|error`

**Sample code:**

```ballerina
shortcut:StorySlim[] stories = check client->listEpicStories(101);
```

**Sample response:**

```json
[
  {
    "id": 2001,
    "entity_type": "story",
    "name": "Implement OAuth2 login",
    "story_type": "feature",
    "started": true,
    "completed": false,
    "archived": false,
    "app_url": "https://app.shortcut.com/workspace/story/2001",
    "global_id": "st-2001",
    "workflow_state_id": 500000016,
    "epic_id": 101,
    "estimate": 3
  }
]
```

</div>
</details>

#### External Links

<details>
<summary>getExternalLinkStories</summary>

<div>

Lists all Stories associated with a specific external link URL.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |
| `externalLinkUrl` | <code>string</code> | Yes | The external link URL to query stories for |

**Returns:** `StorySlim[]|error`

**Sample code:**

```ballerina
shortcut:StorySlim[] stories = check client->getExternalLinkStories(externalLinkUrl = "https://github.com/org/repo/issues/42");
```

**Sample response:**

```json
[
  {
    "id": 2002,
    "entity_type": "story",
    "name": "Fix GitHub issue #42",
    "story_type": "bug",
    "started": false,
    "completed": false,
    "archived": false,
    "app_url": "https://app.shortcut.com/workspace/story/2002",
    "global_id": "st-2002",
    "workflow_state_id": 500000017,
    "external_links": ["https://github.com/org/repo/issues/42"]
  }
]
```

</div>
</details>

#### Files

<details>
<summary>listFiles</summary>

<div>

Lists all uploaded files in the workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `UploadedFile[]|error`

**Sample code:**

```ballerina
shortcut:UploadedFile[] files = check client->listFiles();
```

**Sample response:**

```json
[
  {
    "id": 300,
    "entity_type": "file",
    "name": "design-mockup.png",
    "content_type": "image/png",
    "size": 204800,
    "url": "https://files.shortcut.com/workspace/design-mockup.png",
    "created_at": "2024-04-01T10:00:00Z",
    "updated_at": "2024-04-01T10:00:00Z",
    "uploader_id": "member-uuid-001",
    "description": null,
    "external_id": null,
    "story_ids": []
  }
]
```

</div>
</details>

<details>
<summary>uploadFiles</summary>

<div>

Uploads one or more files to the workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UploadFilesRequest</code> | Yes | Payload for the Upload Files operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `UploadedFile[]|error`

**Sample code:**

```ballerina
shortcut:UploadedFile[] uploaded = check client->uploadFiles({file: "path/to/screenshot.png"});
```

**Sample response:**

```json
[
  {
    "id": 301,
    "entity_type": "file",
    "name": "screenshot.png",
    "content_type": "image/png",
    "size": 102400,
    "url": "https://files.shortcut.com/workspace/screenshot.png",
    "created_at": "2024-07-01T10:00:00Z",
    "updated_at": "2024-07-01T10:00:00Z",
    "uploader_id": "member-uuid-001",
    "description": null,
    "external_id": null,
    "story_ids": []
  }
]
```

</div>
</details>

<details>
<summary>getFile</summary>

<div>

Retrieves metadata for a single uploaded file.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `filePublicId` | <code>int</code> | Yes | The File's unique ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `UploadedFile|error`

**Sample code:**

```ballerina
shortcut:UploadedFile file = check client->getFile(301);
```

**Sample response:**

```json
{
  "id": 301,
  "entity_type": "file",
  "name": "screenshot.png",
  "content_type": "image/png",
  "size": 102400,
  "url": "https://files.shortcut.com/workspace/screenshot.png",
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-01T10:00:00Z",
  "uploader_id": "member-uuid-001",
  "description": null,
  "external_id": null,
  "story_ids": [2001]
}
```

</div>
</details>

<details>
<summary>updateFile</summary>

<div>

Updates the metadata of an uploaded file, such as its name or description.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `filePublicId` | <code>int</code> | Yes | The unique ID assigned to the file in Shortcut |
| `payload` | <code>UpdateFile</code> | Yes | Payload for the Update File operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `UploadedFile|error`

**Sample code:**

```ballerina
shortcut:UploadedFile file = check client->updateFile(301, {description: "Sprint 12 screenshot"});
```

**Sample response:**

```json
{
  "id": 301,
  "entity_type": "file",
  "name": "screenshot.png",
  "content_type": "image/png",
  "size": 102400,
  "url": "https://files.shortcut.com/workspace/screenshot.png",
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-02T08:00:00Z",
  "uploader_id": "member-uuid-001",
  "description": "Sprint 12 screenshot",
  "external_id": null,
  "story_ids": [2001]
}
```

</div>
</details>

<details>
<summary>deleteFile</summary>

<div>

Deletes an uploaded file by its unique ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `filePublicId` | <code>int</code> | Yes | The File's unique ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteFile(301);
```

</div>
</details>

#### Groups

<details>
<summary>listGroups</summary>

<div>

Lists all Groups (teams) in the workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |
| `archived` | <code>boolean</code> | No | Filter by archived state |

**Returns:** `Group[]|error`

**Sample code:**

```ballerina
shortcut:Group[] groups = check client->listGroups();
```

**Sample response:**

```json
[
  {
    "id": "group-uuid-001",
    "entity_type": "group",
    "name": "Backend Team",
    "mention_name": "backend",
    "description": "Backend engineering group",
    "archived": false,
    "app_url": "https://app.shortcut.com/workspace/groups/group-uuid-001",
    "global_id": "grp-001",
    "color": "#336699",
    "color_key": "blue",
    "member_ids": ["member-uuid-001", "member-uuid-002"],
    "workflow_ids": [1],
    "num_stories": 15,
    "num_stories_started": 5,
    "num_stories_backlog": 7,
    "num_epics_started": 2,
    "created_at": "2023-06-01T00:00:00Z",
    "updated_at": "2024-01-01T00:00:00Z",
    "card_aging_mode": null,
    "card_aging_threshold_days": null
  }
]
```

</div>
</details>

<details>
<summary>createGroup</summary>

<div>

Creates a new Group in the workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateGroup</code> | Yes | Payload for the Create Group operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Group|error`

**Sample code:**

```ballerina
shortcut:Group group = check client->createGroup({name: "Platform Team", mentionName: "platform"});
```

**Sample response:**

```json
{
  "id": "group-uuid-002",
  "entity_type": "group",
  "name": "Platform Team",
  "mention_name": "platform",
  "description": "",
  "archived": false,
  "app_url": "https://app.shortcut.com/workspace/groups/group-uuid-002",
  "global_id": "grp-002",
  "color": null,
  "color_key": null,
  "member_ids": [],
  "workflow_ids": [],
  "num_stories": 0,
  "num_stories_started": 0,
  "num_stories_backlog": 0,
  "num_epics_started": 0,
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-01T10:00:00Z",
  "card_aging_mode": null,
  "card_aging_threshold_days": null
}
```

</div>
</details>

<details>
<summary>getGroup</summary>

<div>

Retrieves a single Group by its unique ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupPublicId` | <code>string</code> | Yes | The unique ID of the Group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Group|error`

**Sample code:**

```ballerina
shortcut:Group group = check client->getGroup("group-uuid-001");
```

**Sample response:**

```json
{
  "id": "group-uuid-001",
  "entity_type": "group",
  "name": "Backend Team",
  "mention_name": "backend",
  "description": "Backend engineering group",
  "archived": false,
  "app_url": "https://app.shortcut.com/workspace/groups/group-uuid-001",
  "global_id": "grp-001",
  "color": "#336699",
  "member_ids": ["member-uuid-001"],
  "workflow_ids": [1],
  "num_stories": 15,
  "num_stories_started": 5,
  "created_at": "2023-06-01T00:00:00Z",
  "updated_at": "2024-01-01T00:00:00Z"
}
```

</div>
</details>

<details>
<summary>updateGroup</summary>

<div>

Updates an existing Group's attributes such as name, members, or workflow associations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupPublicId` | <code>string</code> | Yes | The unique ID of the Group |
| `payload` | <code>UpdateGroup</code> | Yes | Payload for the Update Group operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Group|error`

**Sample code:**

```ballerina
shortcut:Group group = check client->updateGroup("group-uuid-002", {name: "Platform & Infra Team"});
```

**Sample response:**

```json
{
  "id": "group-uuid-002",
  "entity_type": "group",
  "name": "Platform & Infra Team",
  "mention_name": "platform",
  "description": "",
  "archived": false,
  "app_url": "https://app.shortcut.com/workspace/groups/group-uuid-002",
  "global_id": "grp-002",
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-05T09:00:00Z"
}
```

</div>
</details>

<details>
<summary>listGroupStories</summary>

<div>

Lists all Stories assigned to a specific Group.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `groupPublicId` | <code>string</code> | Yes | The unique ID of the Group |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |
| `limit` | <code>int</code> | No | The maximum number of stories to return |
| `offset` | <code>int</code> | No | The position in the results to begin returning results |

**Returns:** `StorySlim[]|error`

**Sample code:**

```ballerina
shortcut:StorySlim[] stories = check client->listGroupStories("group-uuid-001");
```

**Sample response:**

```json
[
  {
    "id": 2001,
    "entity_type": "story",
    "name": "Implement OAuth2 login",
    "story_type": "feature",
    "started": true,
    "completed": false,
    "archived": false,
    "app_url": "https://app.shortcut.com/workspace/story/2001",
    "global_id": "st-2001",
    "group_id": "group-uuid-001",
    "estimate": 3
  }
]
```

</div>
</details>

#### Health

<details>
<summary>updateHealth</summary>

<div>

Updates an existing health record's status or description.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `healthPublicId` | <code>string</code> | Yes | The unique ID of the Health record |
| `payload` | <code>UpdateHealth</code> | Yes | Payload for the Update Health operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Health|error`

**Sample code:**

```ballerina
shortcut:Health health = check client->updateHealth("health-uuid-002", {status: "On Track", text: "Issue resolved."});
```

**Sample response:**

```json
{
  "id": "health-uuid-002",
  "entity_type": "health",
  "status": "On Track",
  "text": "Issue resolved.",
  "author_id": "member-uuid-001",
  "created_at": "2024-07-01T10:00:00Z"
}
```

</div>
</details>

#### Integrations (Webhooks)

<details>
<summary>createGenericIntegration</summary>

<div>

Creates a new generic webhook integration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateGenericIntegration</code> | Yes | Payload for the Create Generic Integration operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->createGenericIntegration({webhookUrl: "https://hooks.example.com/shortcut"});
```

</div>
</details>

<details>
<summary>getGenericIntegration</summary>

<div>

Retrieves a generic webhook integration by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `integrationPublicId` | <code>int</code> | Yes | The unique ID of the Generic Integration |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->getGenericIntegration(50);
```

</div>
</details>

<details>
<summary>deleteGenericIntegration</summary>

<div>

Deletes a generic webhook integration by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `integrationPublicId` | <code>int</code> | Yes | The unique ID of the Generic Integration |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteGenericIntegration(50);
```

</div>
</details>

#### Iterations

<details>
<summary>listIterations</summary>

<div>

Lists all Iterations (sprints) in the workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `IterationSlim[]|error`

**Sample code:**

```ballerina
shortcut:IterationSlim[] iterations = check client->listIterations();
```

**Sample response:**

```json
[
  {
    "id": 400,
    "entity_type": "iteration",
    "name": "Sprint 12",
    "status": "started",
    "started": true,
    "completed": false,
    "app_url": "https://app.shortcut.com/workspace/iterations/400",
    "global_id": "it-400",
    "start_date": "2024-07-01",
    "end_date": "2024-07-14",
    "created_at": "2024-06-25T10:00:00Z",
    "updated_at": "2024-07-01T00:00:00Z",
    "stats": {"num_stories_total": 8, "num_stories_done": 2, "num_stories_started": 4}
  }
]
```

</div>
</details>

<details>
<summary>createIteration</summary>

<div>

Creates a new Iteration for sprint planning, as shown in the `iteration_story_planning` example.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateIteration</code> | Yes | Payload for the Create Iteration operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Iteration|error`

**Sample code:**

```ballerina
shortcut:Iteration iteration = check client->createIteration({
    name: "Sprint 13",
    startDate: "2024-07-15",
    endDate: "2024-07-28"
});
```

**Sample response:**

```json
{
  "id": 401,
  "entity_type": "iteration",
  "name": "Sprint 13",
  "status": "unstarted",
  "started": false,
  "completed": false,
  "app_url": "https://app.shortcut.com/workspace/iterations/401",
  "global_id": "it-401",
  "start_date": "2024-07-15",
  "end_date": "2024-07-28",
  "description": "",
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-01T10:00:00Z",
  "follower_ids": [],
  "group_ids": [],
  "labels": [],
  "stats": {"num_stories_total": 0, "num_stories_done": 0, "num_stories_started": 0}
}
```

</div>
</details>

<details>
<summary>disableIterations</summary>

<div>

Disables Iterations for the entire workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->disableIterations();
```

</div>
</details>

<details>
<summary>enableIterations</summary>

<div>

Enables Iterations for the entire workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->enableIterations();
```

</div>
</details>

<details>
<summary>getIteration</summary>

<div>

Retrieves a single Iteration by its unique ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `iterationPublicId` | <code>int</code> | Yes | The unique ID of the Iteration |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Iteration|error`

**Sample code:**

```ballerina
shortcut:Iteration iteration = check client->getIteration(401);
```

**Sample response:**

```json
{
  "id": 401,
  "entity_type": "iteration",
  "name": "Sprint 13",
  "status": "unstarted",
  "started": false,
  "completed": false,
  "app_url": "https://app.shortcut.com/workspace/iterations/401",
  "global_id": "it-401",
  "start_date": "2024-07-15",
  "end_date": "2024-07-28",
  "description": "",
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-01T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>updateIteration</summary>

<div>

Updates an existing Iteration's attributes such as name, dates, or labels.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `iterationPublicId` | <code>int</code> | Yes | The unique ID of the Iteration |
| `payload` | <code>UpdateIteration</code> | Yes | Payload for the Update Iteration operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Iteration|error`

**Sample code:**

```ballerina
shortcut:Iteration iteration = check client->updateIteration(401, {name: "Sprint 13 — Extended", endDate: "2024-07-30"});
```

**Sample response:**

```json
{
  "id": 401,
  "entity_type": "iteration",
  "name": "Sprint 13 — Extended",
  "status": "unstarted",
  "started": false,
  "completed": false,
  "app_url": "https://app.shortcut.com/workspace/iterations/401",
  "global_id": "it-401",
  "start_date": "2024-07-15",
  "end_date": "2024-07-30",
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-05T09:00:00Z"
}
```

</div>
</details>

<details>
<summary>deleteIteration</summary>

<div>

Deletes an Iteration by its unique ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `iterationPublicId` | <code>int</code> | Yes | The unique ID of the Iteration |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteIteration(401);
```

</div>
</details>

<details>
<summary>listIterationStories</summary>

<div>

Lists all Stories belonging to a specific Iteration.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `iterationPublicId` | <code>int</code> | Yes | The unique ID of the Iteration |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |
| `includesDescription` | <code>boolean</code> | No | Whether to return Stories with their descriptions |

**Returns:** `StorySlim[]|error`

**Sample code:**

```ballerina
shortcut:StorySlim[] stories = check client->listIterationStories(400);
```

**Sample response:**

```json
[
  {
    "id": 2003,
    "entity_type": "story",
    "name": "Add user profile page",
    "story_type": "feature",
    "started": true,
    "completed": false,
    "archived": false,
    "app_url": "https://app.shortcut.com/workspace/story/2003",
    "global_id": "st-2003",
    "iteration_id": 400,
    "estimate": 5
  }
]
```

</div>
</details>

#### Key Results

<details>
<summary>getKeyResult</summary>

<div>

Retrieves a single Key Result by its unique ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `keyResultPublicId` | <code>string</code> | Yes | The ID of the Key Result |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `KeyResult|error`

**Sample code:**

```ballerina
shortcut:KeyResult keyResult = check client->getKeyResult("kr-uuid-001");
```

**Sample response:**

```json
{
  "id": "kr-uuid-001",
  "entity_type": "key-result",
  "name": "Increase test coverage to 80%",
  "objective_id": 70,
  "initial_observed_value": {"numeric_value": "60.00"},
  "current_observed_value": {"numeric_value": "72.00"},
  "target_observed_value": {"numeric_value": "80.00"},
  "progress": 60.0,
  "created_at": "2024-01-01T00:00:00Z",
  "updated_at": "2024-06-01T00:00:00Z"
}
```

</div>
</details>

<details>
<summary>updateKeyResult</summary>

<div>

Updates an existing Key Result's observed value or name.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `keyResultPublicId` | <code>string</code> | Yes | The ID of the Key Result |
| `payload` | <code>UpdateKeyResult</code> | Yes | Payload for the Update Key Result operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `KeyResult|error`

**Sample code:**

```ballerina
shortcut:KeyResult keyResult = check client->updateKeyResult("kr-uuid-001", {
    currentObservedValue: {numericValue: "78.00"}
});
```

**Sample response:**

```json
{
  "id": "kr-uuid-001",
  "entity_type": "key-result",
  "name": "Increase test coverage to 80%",
  "objective_id": 70,
  "initial_observed_value": {"numeric_value": "60.00"},
  "current_observed_value": {"numeric_value": "78.00"},
  "target_observed_value": {"numeric_value": "80.00"},
  "progress": 90.0,
  "created_at": "2024-01-01T00:00:00Z",
  "updated_at": "2024-07-01T10:00:00Z"
}
```

</div>
</details>

#### Labels

<details>
<summary>listLabels</summary>

<div>

Lists all Labels in the workspace, with an option to return a slim version.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |
| `slim` | <code>boolean</code> | No | Whether to return the slim version of Labels |

**Returns:** `Label[]|error`

**Sample code:**

```ballerina
shortcut:Label[] labels = check client->listLabels();
```

**Sample response:**

```json
[
  {
    "id": 500,
    "entity_type": "label",
    "name": "frontend",
    "color": "#00cc00",
    "archived": false,
    "app_url": "https://app.shortcut.com/workspace/labels/500",
    "global_id": "lbl-500",
    "description": null,
    "created_at": "2023-05-01T00:00:00Z",
    "updated_at": "2024-01-01T00:00:00Z",
    "external_id": null,
    "stats": {"num_epics": 3, "num_stories": 12}
  }
]
```

</div>
</details>

<details>
<summary>createLabel</summary>

<div>

Creates a new Label to associate with Stories and Epics.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateLabelParams</code> | Yes | Request parameters for creating a Label on a Shortcut Story |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Label|error`

**Sample code:**

```ballerina
shortcut:Label label = check client->createLabel({name: "critical", color: "#ff0000"});
```

**Sample response:**

```json
{
  "id": 501,
  "entity_type": "label",
  "name": "critical",
  "color": "#ff0000",
  "archived": false,
  "app_url": "https://app.shortcut.com/workspace/labels/501",
  "global_id": "lbl-501",
  "description": null,
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-01T10:00:00Z",
  "external_id": null
}
```

</div>
</details>

<details>
<summary>getLabel</summary>

<div>

Retrieves a single Label by its unique ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `labelPublicId` | <code>int</code> | Yes | The unique ID of the Label |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Label|error`

**Sample code:**

```ballerina
shortcut:Label label = check client->getLabel(501);
```

**Sample response:**

```json
{
  "id": 501,
  "entity_type": "label",
  "name": "critical",
  "color": "#ff0000",
  "archived": false,
  "app_url": "https://app.shortcut.com/workspace/labels/501",
  "global_id": "lbl-501",
  "description": null,
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-01T10:00:00Z",
  "external_id": null
}
```

</div>
</details>

<details>
<summary>updateLabel</summary>

<div>

Updates an existing Label's name, color, or archived state.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `labelPublicId` | <code>int</code> | Yes | The unique ID of the Label you wish to update |
| `payload` | <code>UpdateLabel</code> | Yes | Payload for the Update Label operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Label|error`

**Sample code:**

```ballerina
shortcut:Label label = check client->updateLabel(501, {color: "#cc0000"});
```

**Sample response:**

```json
{
  "id": 501,
  "entity_type": "label",
  "name": "critical",
  "color": "#cc0000",
  "archived": false,
  "app_url": "https://app.shortcut.com/workspace/labels/501",
  "global_id": "lbl-501",
  "description": null,
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-05T09:00:00Z",
  "external_id": null
}
```

</div>
</details>

<details>
<summary>deleteLabel</summary>

<div>

Deletes a Label by its unique ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `labelPublicId` | <code>int</code> | Yes | The unique ID of the Label |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteLabel(501);
```

</div>
</details>

<details>
<summary>listLabelEpics</summary>

<div>

Lists all Epics associated with a specific Label.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `labelPublicId` | <code>int</code> | Yes | The unique ID of the Label |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `EpicSlim[]|error`

**Sample code:**

```ballerina
shortcut:EpicSlim[] epics = check client->listLabelEpics(500);
```

**Sample response:**

```json
[
  {
    "id": 101,
    "entity_type": "epic",
    "name": "Authentication Revamp",
    "state": "in progress",
    "app_url": "https://app.shortcut.com/workspace/epics/101",
    "global_id": "ep-101"
  }
]
```

</div>
</details>

<details>
<summary>listLabelStories</summary>

<div>

Lists all Stories tagged with a specific Label.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `labelPublicId` | <code>int</code> | Yes | The unique ID of the Label |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |
| `includesDescription` | <code>boolean</code> | No | Whether to include story descriptions in the response |

**Returns:** `StorySlim[]|error`

**Sample code:**

```ballerina
shortcut:StorySlim[] stories = check client->listLabelStories(500);
```

**Sample response:**

```json
[
  {
    "id": 2001,
    "entity_type": "story",
    "name": "Implement OAuth2 login",
    "story_type": "feature",
    "started": true,
    "completed": false,
    "archived": false,
    "app_url": "https://app.shortcut.com/workspace/story/2001",
    "global_id": "st-2001",
    "label_ids": [500],
    "estimate": 3
  }
]
```

</div>
</details>

#### Linked Files

<details>
<summary>listLinkedFiles</summary>

<div>

Lists all Linked Files (external links) in the workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `LinkedFile[]|error`

**Sample code:**

```ballerina
shortcut:LinkedFile[] linkedFiles = check client->listLinkedFiles();
```

**Sample response:**

```json
[
  {
    "id": 600,
    "entity_type": "linked-file",
    "name": "Design Spec",
    "type": "google",
    "url": "https://docs.google.com/document/d/xyz",
    "description": "Full design specification",
    "content_type": null,
    "size": null,
    "thumbnail_url": null,
    "uploader_id": "member-uuid-001",
    "story_ids": [2001],
    "created_at": "2024-03-01T00:00:00Z",
    "updated_at": "2024-03-01T00:00:00Z"
  }
]
```

</div>
</details>

<details>
<summary>createLinkedFile</summary>

<div>

Creates a new Linked File pointing to an external resource.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateLinkedFile</code> | Yes | Payload for the Create Linked File operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `LinkedFile|error`

**Sample code:**

```ballerina
shortcut:LinkedFile linkedFile = check client->createLinkedFile({
    name: "API Spec",
    url: "https://docs.google.com/spreadsheets/d/abc",
    'type: "google"
});
```

**Sample response:**

```json
{
  "id": 601,
  "entity_type": "linked-file",
  "name": "API Spec",
  "type": "google",
  "url": "https://docs.google.com/spreadsheets/d/abc",
  "description": null,
  "content_type": null,
  "size": null,
  "thumbnail_url": null,
  "uploader_id": "member-uuid-001",
  "story_ids": [],
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-01T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>getLinkedFile</summary>

<div>

Retrieves a single Linked File by its unique ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `linkedFilePublicId` | <code>int</code> | Yes | The unique identifier of the linked file |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `LinkedFile|error`

**Sample code:**

```ballerina
shortcut:LinkedFile linkedFile = check client->getLinkedFile(601);
```

**Sample response:**

```json
{
  "id": 601,
  "entity_type": "linked-file",
  "name": "API Spec",
  "type": "google",
  "url": "https://docs.google.com/spreadsheets/d/abc",
  "description": null,
  "uploader_id": "member-uuid-001",
  "story_ids": [],
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-01T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>updateLinkedFile</summary>

<div>

Updates an existing Linked File's metadata.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `linkedFilePublicId` | <code>int</code> | Yes | The unique identifier of the linked file |
| `payload` | <code>UpdateLinkedFile</code> | Yes | Payload for the Update Linked File operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `LinkedFile|error`

**Sample code:**

```ballerina
shortcut:LinkedFile linkedFile = check client->updateLinkedFile(601, {name: "API Spec v2"});
```

**Sample response:**

```json
{
  "id": 601,
  "entity_type": "linked-file",
  "name": "API Spec v2",
  "type": "google",
  "url": "https://docs.google.com/spreadsheets/d/abc",
  "description": null,
  "uploader_id": "member-uuid-001",
  "story_ids": [],
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-05T09:00:00Z"
}
```

</div>
</details>

<details>
<summary>deleteLinkedFile</summary>

<div>

Deletes a Linked File by its unique ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `linkedFilePublicId` | <code>int</code> | Yes | The unique identifier of the linked file |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteLinkedFile(601);
```

</div>
</details>

#### Members

<details>
<summary>getCurrentMemberInfo</summary>

<div>

Retrieves information about the authenticated member (the token owner).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `MemberInfo|error`

**Sample code:**

```ballerina
shortcut:MemberInfo memberInfo = check client->getCurrentMemberInfo();
```

**Sample response:**

```json
{
  "id": "member-uuid-001",
  "name": "Jane Smith",
  "mention_name": "jsmith",
  "role": "owner",
  "is_owner": true,
  "workspace2": {
    "estimate_scale": [1, 2, 3, 5, 8],
    "url_slug": "myworkspace"
  },
  "organization2": {
    "id": "org-uuid-001",
    "name": "Acme Corp"
  }
}
```

</div>
</details>

<details>
<summary>listMembers</summary>

<div>

Lists all Members in the workspace, optionally filtering by organization or disabled state.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |
| `orgPublicId` | <code>string</code> | No | The unique ID of the Organization to limit the list to |
| `disabled` | <code>boolean</code> | No | Filter members by their disabled state |

**Returns:** `Member[]|error`

**Sample code:**

```ballerina
shortcut:Member[] members = check client->listMembers();
```

**Sample response:**

```json
[
  {
    "id": "member-uuid-001",
    "entity_type": "member",
    "created_at": "2023-01-01T00:00:00Z",
    "updated_at": "2024-01-01T00:00:00Z",
    "global_id": "mem-001",
    "disabled": false,
    "role": "owner",
    "profile": {
      "name": "Jane Smith",
      "mention_name": "jsmith",
      "email_address": "jane@example.com",
      "is_owner": true,
      "deactivated": false
    }
  }
]
```

</div>
</details>

<details>
<summary>getMember</summary>

<div>

Retrieves a single Member by their unique ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `memberPublicId` | <code>string</code> | Yes | The Member's unique ID |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |
| `orgPublicId` | <code>string</code> | No | The unique ID of the Organization to query within |

**Returns:** `Member|error`

**Sample code:**

```ballerina
shortcut:Member member = check client->getMember("member-uuid-001");
```

**Sample response:**

```json
{
  "id": "member-uuid-001",
  "entity_type": "member",
  "created_at": "2023-01-01T00:00:00Z",
  "updated_at": "2024-01-01T00:00:00Z",
  "global_id": "mem-001",
  "disabled": false,
  "role": "owner",
  "profile": {
    "name": "Jane Smith",
    "mention_name": "jsmith",
    "email_address": "jane@example.com",
    "is_owner": true,
    "deactivated": false
  }
}
```

</div>
</details>

#### Milestones (Deprecated)

> **Note:** Milestones have been superseded by Objectives. Use Objective-related operations instead.

<details>
<summary>listMilestones (deprecated)</summary>

<div>

Lists all Milestones in the workspace. Deprecated — use `listObjectives` instead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Milestone[]|error`

**Sample code:**

```ballerina
shortcut:Milestone[] milestones = check client->listMilestones();
```

**Sample response:**

```json
[
  {
    "id": 55,
    "entity_type": "milestone",
    "name": "Q1 Release",
    "state": "in progress",
    "started": true,
    "completed": false,
    "archived": false,
    "app_url": "https://app.shortcut.com/workspace/milestones/55",
    "global_id": "ml-55",
    "description": "First quarter release",
    "created_at": "2024-01-01T00:00:00Z",
    "updated_at": "2024-03-01T00:00:00Z",
    "position": 1,
    "stats": {"num_related_documents": 2},
    "categories": [],
    "key_result_ids": []
  }
]
```

</div>
</details>

<details>
<summary>createMilestone (deprecated)</summary>

<div>

Creates a new Milestone. Deprecated — use `createObjective` instead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateMilestone</code> | Yes | Payload for the Create Milestone operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Milestone|error`

**Sample code:**

```ballerina
shortcut:Milestone milestone = check client->createMilestone({name: "Q2 Release", state: "to do"});
```

**Sample response:**

```json
{
  "id": 56,
  "entity_type": "milestone",
  "name": "Q2 Release",
  "state": "to do",
  "started": false,
  "completed": false,
  "archived": false,
  "app_url": "https://app.shortcut.com/workspace/milestones/56",
  "global_id": "ml-56",
  "description": "",
  "created_at": "2024-04-01T00:00:00Z",
  "updated_at": "2024-04-01T00:00:00Z",
  "position": 2,
  "stats": {"num_related_documents": 0},
  "categories": [],
  "key_result_ids": []
}
```

</div>
</details>

<details>
<summary>getMilestone (deprecated)</summary>

<div>

Retrieves a single Milestone by its ID. Deprecated — use `getObjective` instead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `milestonePublicId` | <code>int</code> | Yes | The ID of the Milestone |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Milestone|error`

**Sample code:**

```ballerina
shortcut:Milestone milestone = check client->getMilestone(55);
```

**Sample response:**

```json
{
  "id": 55,
  "entity_type": "milestone",
  "name": "Q1 Release",
  "state": "in progress",
  "started": true,
  "completed": false,
  "archived": false,
  "app_url": "https://app.shortcut.com/workspace/milestones/55",
  "global_id": "ml-55",
  "description": "First quarter release",
  "created_at": "2024-01-01T00:00:00Z",
  "updated_at": "2024-03-01T00:00:00Z",
  "categories": [],
  "key_result_ids": []
}
```

</div>
</details>

<details>
<summary>updateMilestone (deprecated)</summary>

<div>

Updates an existing Milestone. Deprecated — use `updateObjective` instead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `milestonePublicId` | <code>int</code> | Yes | The ID of the Milestone |
| `payload` | <code>UpdateMilestone</code> | Yes | Payload for the Update Milestone operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Milestone|error`

**Sample code:**

```ballerina
shortcut:Milestone milestone = check client->updateMilestone(55, {state: "done"});
```

**Sample response:**

```json
{
  "id": 55,
  "entity_type": "milestone",
  "name": "Q1 Release",
  "state": "done",
  "started": true,
  "completed": true,
  "archived": false,
  "app_url": "https://app.shortcut.com/workspace/milestones/55",
  "global_id": "ml-55",
  "created_at": "2024-01-01T00:00:00Z",
  "updated_at": "2024-04-01T00:00:00Z",
  "categories": [],
  "key_result_ids": []
}
```

</div>
</details>

<details>
<summary>deleteMilestone (deprecated)</summary>

<div>

Deletes a Milestone by its ID. Deprecated — use `deleteObjective` instead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `milestonePublicId` | <code>int</code> | Yes | The ID of the Milestone |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteMilestone(56);
```

</div>
</details>

<details>
<summary>listMilestoneEpics (deprecated)</summary>

<div>

Lists all Epics associated with a Milestone. Deprecated — use `listObjectiveEpics` instead.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `milestonePublicId` | <code>int</code> | Yes | The ID of the Milestone |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `EpicSlim[]|error`

**Sample code:**

```ballerina
shortcut:EpicSlim[] epics = check client->listMilestoneEpics(55);
```

**Sample response:**

```json
[
  {
    "id": 101,
    "entity_type": "epic",
    "name": "Authentication Revamp",
    "state": "in progress",
    "app_url": "https://app.shortcut.com/workspace/epics/101",
    "global_id": "ep-101"
  }
]
```

</div>
</details>

#### Objectives

<details>
<summary>listObjectives</summary>

<div>

Lists all Objectives in the workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Objective[]|error`

**Sample code:**

```ballerina
shortcut:Objective[] objectives = check client->listObjectives();
```

**Sample response:**

```json
[
  {
    "id": 70,
    "entity_type": "objective",
    "name": "Increase Coverage",
    "state": "to do",
    "started": false,
    "completed": false,
    "archived": false,
    "app_url": "https://app.shortcut.com/workspace/objectives/70",
    "global_id": "obj-70",
    "description": "Improve test coverage to 80%",
    "created_at": "2024-02-01T00:00:00Z",
    "updated_at": "2024-02-01T00:00:00Z",
    "categories": [],
    "key_result_ids": ["kr-uuid-001"],
    "stats": {"num_related_documents": 0}
  }
]
```

</div>
</details>

<details>
<summary>createObjective</summary>

<div>

Creates a new Objective in the workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateObjective</code> | Yes | Payload for the Create Objective operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Objective|error`

**Sample code:**

```ballerina
shortcut:Objective objective = check client->createObjective({name: "Improve Performance", state: "to do"});
```

**Sample response:**

```json
{
  "id": 71,
  "entity_type": "objective",
  "name": "Improve Performance",
  "state": "to do",
  "started": false,
  "completed": false,
  "archived": false,
  "app_url": "https://app.shortcut.com/workspace/objectives/71",
  "global_id": "obj-71",
  "description": "",
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-01T10:00:00Z",
  "categories": [],
  "key_result_ids": [],
  "stats": {"num_related_documents": 0}
}
```

</div>
</details>

<details>
<summary>getObjective</summary>

<div>

Retrieves a single Objective by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `objectivePublicId` | <code>int</code> | Yes | The ID of the Objective |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Objective|error`

**Sample code:**

```ballerina
shortcut:Objective objective = check client->getObjective(71);
```

**Sample response:**

```json
{
  "id": 71,
  "entity_type": "objective",
  "name": "Improve Performance",
  "state": "to do",
  "started": false,
  "completed": false,
  "archived": false,
  "app_url": "https://app.shortcut.com/workspace/objectives/71",
  "global_id": "obj-71",
  "description": "",
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-01T10:00:00Z",
  "categories": [],
  "key_result_ids": []
}
```

</div>
</details>

<details>
<summary>updateObjective</summary>

<div>

Updates an existing Objective's name, state, or other attributes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `objectivePublicId` | <code>int</code> | Yes | The ID of the Objective |
| `payload` | <code>UpdateObjective</code> | Yes | Payload for the Update Objective operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Objective|error`

**Sample code:**

```ballerina
shortcut:Objective objective = check client->updateObjective(71, {state: "in progress"});
```

**Sample response:**

```json
{
  "id": 71,
  "entity_type": "objective",
  "name": "Improve Performance",
  "state": "in progress",
  "started": true,
  "completed": false,
  "archived": false,
  "app_url": "https://app.shortcut.com/workspace/objectives/71",
  "global_id": "obj-71",
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-05T09:00:00Z"
}
```

</div>
</details>

<details>
<summary>deleteObjective</summary>

<div>

Deletes an Objective by its ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `objectivePublicId` | <code>int</code> | Yes | The ID of the Objective |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteObjective(71);
```

</div>
</details>

<details>
<summary>listObjectiveEpics</summary>

<div>

Lists all Epics associated with a specific Objective.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `objectivePublicId` | <code>int</code> | Yes | The ID of the Objective |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `EpicSlim[]|error`

**Sample code:**

```ballerina
shortcut:EpicSlim[] epics = check client->listObjectiveEpics(70);
```

**Sample response:**

```json
[
  {
    "id": 101,
    "entity_type": "epic",
    "name": "Authentication Revamp",
    "state": "in progress",
    "app_url": "https://app.shortcut.com/workspace/epics/101",
    "global_id": "ep-101"
  }
]
```

</div>
</details>

<details>
<summary>getObjectiveHealth</summary>

<div>

Retrieves the current health status of a specific Objective.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `objectivePublicId` | <code>int</code> | Yes | The unique ID of the Objective |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Health|error`

**Sample code:**

```ballerina
shortcut:Health health = check client->getObjectiveHealth(70);
```

**Sample response:**

```json
{
  "id": "health-uuid-010",
  "entity_type": "health",
  "status": "On Track",
  "text": "Coverage increasing steadily.",
  "author_id": "member-uuid-001",
  "created_at": "2024-06-15T09:00:00Z"
}
```

</div>
</details>

<details>
<summary>createObjectiveHealth</summary>

<div>

Creates a new health status entry for a specific Objective.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `objectivePublicId` | <code>int</code> | Yes | The unique ID of the Objective |
| `payload` | <code>CreateObjectiveHealth</code> | Yes | Payload for the Create Objective Health operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Health|error`

**Sample code:**

```ballerina
shortcut:Health health = check client->createObjectiveHealth(70, {status: "Off Track", text: "Coverage dropped."});
```

**Sample response:**

```json
{
  "id": "health-uuid-011",
  "entity_type": "health",
  "status": "Off Track",
  "text": "Coverage dropped.",
  "author_id": "member-uuid-001",
  "created_at": "2024-07-01T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>listObjectiveHealths</summary>

<div>

Retrieves the full health history for a specific Objective.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `objectivePublicId` | <code>int</code> | Yes | The unique ID of the Objective |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Health[]|error`

**Sample code:**

```ballerina
shortcut:Health[] history = check client->listObjectiveHealths(70);
```

**Sample response:**

```json
[
  {
    "id": "health-uuid-010",
    "entity_type": "health",
    "status": "On Track",
    "text": "Coverage increasing steadily.",
    "author_id": "member-uuid-001",
    "created_at": "2024-06-15T09:00:00Z"
  },
  {
    "id": "health-uuid-011",
    "entity_type": "health",
    "status": "Off Track",
    "text": "Coverage dropped.",
    "author_id": "member-uuid-001",
    "created_at": "2024-07-01T10:00:00Z"
  }
]
```

</div>
</details>

#### Projects

<details>
<summary>listProjects</summary>

<div>

Lists all Projects in the workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Project[]|error`

**Sample code:**

```ballerina
shortcut:Project[] projects = check client->listProjects();
```

**Sample response:**

```json
[
  {
    "id": 10,
    "entity_type": "project",
    "name": "Backend",
    "description": "Backend engineering project",
    "color": "#336699",
    "abbreviation": "BE",
    "archived": false,
    "app_url": "https://app.shortcut.com/workspace/projects/10",
    "global_id": "proj-10",
    "workflow_id": 1,
    "team_id": 1,
    "iteration_length": 2,
    "show_thermometer": true,
    "days_to_thermometer": 1,
    "start_time": "2023-01-01T00:00:00Z",
    "created_at": "2023-01-01T00:00:00Z",
    "updated_at": "2024-01-01T00:00:00Z",
    "follower_ids": [],
    "stats": {"num_stories": 42, "num_points": 120, "num_related_documents": 5}
  }
]
```

</div>
</details>

<details>
<summary>createProject</summary>

<div>

Creates a new Project in the workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateProject</code> | Yes | Payload for the Create Project operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Project|error`

**Sample code:**

```ballerina
shortcut:Project project = check client->createProject({name: "Mobile", teamId: 1});
```

**Sample response:**

```json
{
  "id": 11,
  "entity_type": "project",
  "name": "Mobile",
  "description": null,
  "color": null,
  "abbreviation": null,
  "archived": false,
  "app_url": "https://app.shortcut.com/workspace/projects/11",
  "global_id": "proj-11",
  "workflow_id": 1,
  "team_id": 1,
  "iteration_length": 1,
  "show_thermometer": false,
  "days_to_thermometer": 1,
  "start_time": "2024-07-01T00:00:00Z",
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-01T10:00:00Z",
  "follower_ids": [],
  "stats": {"num_stories": 0, "num_points": 0, "num_related_documents": 0}
}
```

</div>
</details>

<details>
<summary>getProject</summary>

<div>

Retrieves a single Project by its unique ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectPublicId` | <code>int</code> | Yes | The unique ID of the Project |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Project|error`

**Sample code:**

```ballerina
shortcut:Project project = check client->getProject(10);
```

**Sample response:**

```json
{
  "id": 10,
  "entity_type": "project",
  "name": "Backend",
  "description": "Backend engineering project",
  "color": "#336699",
  "archived": false,
  "app_url": "https://app.shortcut.com/workspace/projects/10",
  "global_id": "proj-10",
  "workflow_id": 1,
  "team_id": 1,
  "created_at": "2023-01-01T00:00:00Z",
  "updated_at": "2024-01-01T00:00:00Z",
  "stats": {"num_stories": 42, "num_points": 120, "num_related_documents": 5}
}
```

</div>
</details>

<details>
<summary>updateProject</summary>

<div>

Updates an existing Project's attributes such as name, color, or description.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectPublicId` | <code>int</code> | Yes | The unique ID of the Project |
| `payload` | <code>UpdateProject</code> | Yes | Payload for the Update Project operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Project|error`

**Sample code:**

```ballerina
shortcut:Project project = check client->updateProject(11, {name: "Mobile Apps", color: "#993366"});
```

**Sample response:**

```json
{
  "id": 11,
  "entity_type": "project",
  "name": "Mobile Apps",
  "description": null,
  "color": "#993366",
  "archived": false,
  "app_url": "https://app.shortcut.com/workspace/projects/11",
  "global_id": "proj-11",
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-05T09:00:00Z",
  "stats": {"num_stories": 0, "num_points": 0, "num_related_documents": 0}
}
```

</div>
</details>

<details>
<summary>deleteProject</summary>

<div>

Deletes a Project by its unique ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectPublicId` | <code>int</code> | Yes | The unique ID of the Project |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteProject(11);
```

</div>
</details>

<details>
<summary>listStories</summary>

<div>

Lists all Stories belonging to a specific Project.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `projectPublicId` | <code>int</code> | Yes | The unique ID of the Project |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |
| `includesDescription` | <code>boolean</code> | No | Whether to return Stories with their descriptions |

**Returns:** `StorySlim[]|error`

**Sample code:**

```ballerina
shortcut:StorySlim[] stories = check client->listStories(10);
```

**Sample response:**

```json
[
  {
    "id": 2001,
    "entity_type": "story",
    "name": "Implement OAuth2 login",
    "story_type": "feature",
    "started": true,
    "completed": false,
    "archived": false,
    "app_url": "https://app.shortcut.com/workspace/story/2001",
    "global_id": "st-2001",
    "project_id": 10,
    "estimate": 3
  }
]
```

</div>
</details>

#### Repositories

<details>
<summary>listRepositories</summary>

<div>

Lists all VCS repositories connected to the workspace.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Repository[]|error`

**Sample code:**

```ballerina
shortcut:Repository[] repos = check client->listRepositories();
```

**Sample response:**

```json
[
  {
    "id": 900,
    "entity_type": "repository",
    "name": "api-service",
    "full_name": "acme/api-service",
    "type": "github",
    "url": "https://github.com/acme/api-service",
    "external_id": "123456789",
    "created_at": "2023-01-01T00:00:00Z",
    "updated_at": "2024-01-01T00:00:00Z"
  }
]
```

</div>
</details>

<details>
<summary>getRepository</summary>

<div>

Retrieves a single VCS repository by its unique ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `repoPublicId` | <code>int</code> | Yes | The unique ID of the Repository |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Repository|error`

**Sample code:**

```ballerina
shortcut:Repository repo = check client->getRepository(900);
```

**Sample response:**

```json
{
  "id": 900,
  "entity_type": "repository",
  "name": "api-service",
  "full_name": "acme/api-service",
  "type": "github",
  "url": "https://github.com/acme/api-service",
  "external_id": "123456789",
  "created_at": "2023-01-01T00:00:00Z",
  "updated_at": "2024-01-01T00:00:00Z"
}
```

</div>
</details>

#### Search

<details>
<summary>search</summary>

<div>

Performs a multi-entity search across stories, epics, iterations, and objectives using the Shortcut search query syntax.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |
| `query` | <code>string</code> | Yes | Search query string using Shortcut search operators |
| `next` | <code>string</code> | No | The next page cursor token |
| `entityTypes` | <code>("story"&#124;"milestone"&#124;"epic"&#124;"iteration"&#124;"objective")[]</code> | No | Collection of entity types to search |
| `detail` | <code>"full"&#124;"slim"</code> | No | Level of detail to include in results |
| `pageSize` | <code>int</code> | No | Number of results per page (1–250) |

**Returns:** `SearchResults|error`

**Sample code:**

```ballerina
shortcut:SearchResults results = check client->search(query = "is:story owner:me");
```

**Sample response:**

```json
{
  "stories": {
    "data": [
      {
        "id": 2001,
        "name": "Implement OAuth2 login",
        "story_type": "feature",
        "started": true
      }
    ],
    "total": 1,
    "next": null
  },
  "epics": null,
  "iterations": null
}
```

</div>
</details>

<details>
<summary>searchDocuments</summary>

<div>

Searches Documents in the workspace using a query string.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |
| `query` | <code>string</code> | Yes | Search query string |
| `next` | <code>string</code> | No | The next page cursor token |
| `pageSize` | <code>int</code> | No | Number of results per page |

**Returns:** `DocSearchResults|error`

**Sample code:**

```ballerina
shortcut:DocSearchResults results = check client->searchDocuments(query = "retro");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": "doc-uuid-002",
      "title": "Sprint Retro Notes — Updated",
      "app_url": "https://app.shortcut.com/workspace/docs/doc-uuid-002"
    }
  ],
  "total": 1,
  "next": null
}
```

</div>
</details>

<details>
<summary>searchEpics</summary>

<div>

Searches Epics using a query string.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |
| `query` | <code>string</code> | Yes | Search query string using Shortcut search operators |
| `next` | <code>string</code> | No | The next page cursor token |
| `entityTypes` | <code>("story"&#124;"milestone"&#124;"epic"&#124;"iteration"&#124;"objective")[]</code> | No | Collection of entity types to search |
| `detail` | <code>"full"&#124;"slim"</code> | No | Level of detail to include in results |
| `pageSize` | <code>int</code> | No | Number of results per page |

**Returns:** `EpicSearchResults|error`

**Sample code:**

```ballerina
shortcut:EpicSearchResults results = check client->searchEpics(query = "authentication");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": 101,
      "name": "Authentication Revamp",
      "state": "in progress",
      "app_url": "https://app.shortcut.com/workspace/epics/101"
    }
  ],
  "total": 1,
  "next": null
}
```

</div>
</details>

<details>
<summary>searchIterations</summary>

<div>

Searches Iterations using a query string.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |
| `query` | <code>string</code> | Yes | Search query string using Shortcut search operators |
| `next` | <code>string</code> | No | The next page cursor token |
| `entityTypes` | <code>("story"&#124;"milestone"&#124;"epic"&#124;"iteration"&#124;"objective")[]</code> | No | Collection of entity types to search |
| `detail` | <code>"full"&#124;"slim"</code> | No | Level of detail to include in results |
| `pageSize` | <code>int</code> | No | Number of results per page |

**Returns:** `IterationSearchResults|error`

**Sample code:**

```ballerina
shortcut:IterationSearchResults results = check client->searchIterations(query = "Sprint 12");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": 400,
      "name": "Sprint 12",
      "status": "started",
      "start_date": "2024-07-01",
      "end_date": "2024-07-14"
    }
  ],
  "total": 1,
  "next": null
}
```

</div>
</details>

<details>
<summary>searchMilestones</summary>

<div>

Searches Milestones (deprecated; now returns Objectives) using a query string.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |
| `query` | <code>string</code> | Yes | Search query string using Shortcut search operators |
| `next` | <code>string</code> | No | The next page cursor token |
| `entityTypes` | <code>("story"&#124;"milestone"&#124;"epic"&#124;"iteration"&#124;"objective")[]</code> | No | Collection of entity types to search |
| `detail` | <code>"full"&#124;"slim"</code> | No | Level of detail to include in results |
| `pageSize` | <code>int</code> | No | Number of results per page |

**Returns:** `ObjectiveSearchResults|error`

**Sample code:**

```ballerina
shortcut:ObjectiveSearchResults results = check client->searchMilestones(query = "Q1");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": 55,
      "name": "Q1 Release",
      "state": "in progress"
    }
  ],
  "total": 1,
  "next": null
}
```

</div>
</details>

<details>
<summary>searchObjectives</summary>

<div>

Searches Objectives using a query string.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |
| `query` | <code>string</code> | Yes | Search query string using Shortcut search operators |
| `next` | <code>string</code> | No | The next page cursor token |
| `entityTypes` | <code>("story"&#124;"milestone"&#124;"epic"&#124;"iteration"&#124;"objective")[]</code> | No | Collection of entity types to search |
| `detail` | <code>"full"&#124;"slim"</code> | No | Level of detail to include in results |
| `pageSize` | <code>int</code> | No | Number of results per page |

**Returns:** `ObjectiveSearchResults|error`

**Sample code:**

```ballerina
shortcut:ObjectiveSearchResults results = check client->searchObjectives(query = "coverage");
```

**Sample response:**

```json
{
  "data": [
    {
      "id": 70,
      "name": "Increase Coverage",
      "state": "to do"
    }
  ],
  "total": 1,
  "next": null
}
```

</div>
</details>

<details>
<summary>searchStories</summary>

<div>

Searches Stories using a query string, as shown in the `epic_progress_report` example.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |
| `query` | <code>string</code> | Yes | Search query string using Shortcut search operators |
| `next` | <code>string</code> | No | The next page cursor token |
| `entityTypes` | <code>("story"&#124;"milestone"&#124;"epic"&#124;"iteration"&#124;"objective")[]</code> | No | Collection of entity types to search |
| `detail` | <code>"full"&#124;"slim"</code> | No | Level of detail to include in results |
| `pageSize` | <code>int</code> | No | Number of results per page (1–250) |

**Returns:** `StorySearchResults|error`

**Sample code:**

```ballerina
shortcut:StorySearchResults results = check client->searchStories(query = "is:bug owner:me", pageSize = 25);
```

**Sample response:**

```json
{
  "data": [
    {
      "id": 2004,
      "name": "Fix login redirect on mobile",
      "story_type": "bug",
      "started": false,
      "completed": false,
      "app_url": "https://app.shortcut.com/workspace/story/2004"
    }
  ],
  "total": 3,
  "next": "cursor-page-2"
}
```

</div>
</details>

#### Stories

<details>
<summary>createStory</summary>

<div>

Creates a new Story in the workspace, as shown in the `iteration_story_planning` example.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateStoryParams</code> | Yes | Request parameters for creating a story |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Story|error`

**Sample code:**

```ballerina
shortcut:Story story = check client->createStory({
    name: "Add dark mode toggle",
    description: "Allow users to switch to dark mode.",
    storyType: "feature",
    workflowStateId: 500000016,
    iterationId: 400
});
```

**Sample response:**

```json
{
  "id": 2005,
  "entity_type": "story",
  "name": "Add dark mode toggle",
  "description": "Allow users to switch to dark mode.",
  "story_type": "feature",
  "started": false,
  "completed": false,
  "archived": false,
  "app_url": "https://app.shortcut.com/workspace/story/2005",
  "global_id": "st-2005",
  "workflow_state_id": 500000016,
  "iteration_id": 400,
  "estimate": null,
  "owner_ids": [],
  "label_ids": [],
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-01T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>getStory</summary>

<div>

Retrieves a single Story with all its details.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `storyPublicId` | <code>int</code> | Yes | The ID of the Story |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Story|error`

**Sample code:**

```ballerina
shortcut:Story story = check client->getStory(2005);
```

**Sample response:**

```json
{
  "id": 2005,
  "entity_type": "story",
  "name": "Add dark mode toggle",
  "description": "Allow users to switch to dark mode.",
  "story_type": "feature",
  "started": false,
  "completed": false,
  "archived": false,
  "app_url": "https://app.shortcut.com/workspace/story/2005",
  "global_id": "st-2005",
  "workflow_state_id": 500000016,
  "iteration_id": 400,
  "estimate": null,
  "tasks": [],
  "comments": [],
  "labels": [],
  "owner_ids": [],
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-01T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>updateStory</summary>

<div>

Updates an existing Story's attributes such as estimate, state, or iteration, as shown in the `iteration_story_planning` example.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `storyPublicId` | <code>int</code> | Yes | The unique identifier of this story |
| `payload` | <code>UpdateStory</code> | Yes | Payload for the Update Story operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Story|error`

**Sample code:**

```ballerina
shortcut:Story story = check client->updateStory(2005, {estimate: 3});
```

**Sample response:**

```json
{
  "id": 2005,
  "entity_type": "story",
  "name": "Add dark mode toggle",
  "story_type": "feature",
  "started": false,
  "completed": false,
  "archived": false,
  "app_url": "https://app.shortcut.com/workspace/story/2005",
  "global_id": "st-2005",
  "workflow_state_id": 500000016,
  "iteration_id": 400,
  "estimate": 3,
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-02T08:00:00Z"
}
```

</div>
</details>

<details>
<summary>deleteStory</summary>

<div>

Deletes a Story by its unique ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `storyPublicId` | <code>int</code> | Yes | The ID of the Story |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteStory(2005);
```

</div>
</details>

<details>
<summary>updateMultipleStories</summary>

<div>

Updates multiple Stories in a single request using a shared set of field changes.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>UpdateStories</code> | Yes | Payload for the Update Multiple Stories operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `StorySlim[]|error`

**Sample code:**

```ballerina
shortcut:StorySlim[] stories = check client->updateMultipleStories({
    storyIds: [2001, 2003],
    epicId: 101
});
```

**Sample response:**

```json
[
  {
    "id": 2001,
    "entity_type": "story",
    "name": "Implement OAuth2 login",
    "story_type": "feature",
    "epic_id": 101,
    "started": true,
    "completed": false,
    "app_url": "https://app.shortcut.com/workspace/story/2001"
  },
  {
    "id": 2003,
    "entity_type": "story",
    "name": "Add user profile page",
    "story_type": "feature",
    "epic_id": 101,
    "started": true,
    "completed": false,
    "app_url": "https://app.shortcut.com/workspace/story/2003"
  }
]
```

</div>
</details>

<details>
<summary>createMultipleStories</summary>

<div>

Creates multiple Stories in a single request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateStories</code> | Yes | Payload for the Create Multiple Stories operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `StorySlim[]|error`

**Sample code:**

```ballerina
shortcut:StorySlim[] stories = check client->createMultipleStories({
    stories: [
        {name: "Design wireframes", storyType: "feature"},
        {name: "Write unit tests", storyType: "chore"}
    ]
});
```

**Sample response:**

```json
[
  {
    "id": 2006,
    "entity_type": "story",
    "name": "Design wireframes",
    "story_type": "feature",
    "started": false,
    "completed": false,
    "app_url": "https://app.shortcut.com/workspace/story/2006"
  },
  {
    "id": 2007,
    "entity_type": "story",
    "name": "Write unit tests",
    "story_type": "chore",
    "started": false,
    "completed": false,
    "app_url": "https://app.shortcut.com/workspace/story/2007"
  }
]
```

</div>
</details>

<details>
<summary>deleteMultipleStories</summary>

<div>

Deletes multiple Stories in a single request.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>DeleteStories</code> | Yes | Payload for the Delete Multiple Stories operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteMultipleStories({storyIds: [2006, 2007]});
```

</div>
</details>

<details>
<summary>createStoryFromTemplate</summary>

<div>

Creates a Story from an existing Entity Template, merging template values with the provided parameters.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateStoryFromTemplateParams</code> | Yes | Request parameters for creating a story from a story template |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Story|error`

**Sample code:**

```ballerina
shortcut:Story story = check client->createStoryFromTemplate({
    storyTemplateId: "tmpl-uuid-002",
    name: "Login page crash on Android"
});
```

**Sample response:**

```json
{
  "id": 2008,
  "entity_type": "story",
  "name": "Login page crash on Android",
  "story_type": "bug",
  "started": false,
  "completed": false,
  "archived": false,
  "app_url": "https://app.shortcut.com/workspace/story/2008",
  "global_id": "st-2008",
  "story_template_id": "tmpl-uuid-002",
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-01T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>queryStories</summary>

<div>

Searches Stories using a structured filter object instead of a query string.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>SearchStories</code> | Yes | Payload for the Query Stories operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `StorySlim[]|error`

**Sample code:**

```ballerina
shortcut:StorySlim[] stories = check client->queryStories({
    storyType: "bug",
    epicId: 101,
    workflowStateTypes: ["started"]
});
```

**Sample response:**

```json
[
  {
    "id": 2004,
    "entity_type": "story",
    "name": "Fix login redirect on mobile",
    "story_type": "bug",
    "started": true,
    "completed": false,
    "app_url": "https://app.shortcut.com/workspace/story/2004",
    "global_id": "st-2004",
    "epic_id": 101
  }
]
```

</div>
</details>

<details>
<summary>listStoryComment</summary>

<div>

Lists all comments on a specific Story.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `storyPublicId` | <code>int</code> | Yes | The ID of the Story that the Comment is in |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `StoryComment[]|error`

**Sample code:**

```ballerina
shortcut:StoryComment[] comments = check client->listStoryComment(2001);
```

**Sample response:**

```json
[
  {
    "id": 7001,
    "entity_type": "story-comment",
    "text": "Needs PKCE flow.",
    "author_id": "member-uuid-001",
    "story_id": 2001,
    "deleted": false,
    "created_at": "2024-05-15T10:00:00Z",
    "updated_at": "2024-05-15T10:00:00Z",
    "app_url": "https://app.shortcut.com/workspace/story/2001/comments/7001",
    "member_mention_ids": [],
    "group_mention_ids": [],
    "mention_ids": [],
    "external_id": null,
    "linked_to_slack": false,
    "position": 1,
    "reactions": []
  }
]
```

</div>
</details>

<details>
<summary>createStoryComment</summary>

<div>

Adds a comment to a specific Story.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `storyPublicId` | <code>int</code> | Yes | The ID of the Story that the Comment is in |
| `payload` | <code>CreateStoryComment</code> | Yes | Payload for the Create Story Comment operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `StoryComment|error`

**Sample code:**

```ballerina
shortcut:StoryComment comment = check client->createStoryComment(2001, {text: "LGTM!"});
```

**Sample response:**

```json
{
  "id": 7002,
  "entity_type": "story-comment",
  "text": "LGTM!",
  "author_id": "member-uuid-001",
  "story_id": 2001,
  "deleted": false,
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-01T10:00:00Z",
  "app_url": "https://app.shortcut.com/workspace/story/2001/comments/7002",
  "member_mention_ids": [],
  "group_mention_ids": [],
  "mention_ids": [],
  "external_id": null,
  "linked_to_slack": false,
  "position": 2,
  "reactions": []
}
```

</div>
</details>

<details>
<summary>getStoryComment</summary>

<div>

Retrieves a single comment from a Story.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `storyPublicId` | <code>int</code> | Yes | The ID of the Story that the Comment is in |
| `commentPublicId` | <code>int</code> | Yes | The ID of the Comment |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `StoryComment|error`

**Sample code:**

```ballerina
shortcut:StoryComment comment = check client->getStoryComment(2001, 7002);
```

**Sample response:**

```json
{
  "id": 7002,
  "entity_type": "story-comment",
  "text": "LGTM!",
  "author_id": "member-uuid-001",
  "story_id": 2001,
  "deleted": false,
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-01T10:00:00Z",
  "app_url": "https://app.shortcut.com/workspace/story/2001/comments/7002",
  "linked_to_slack": false,
  "position": 2,
  "reactions": []
}
```

</div>
</details>

<details>
<summary>updateStoryComment</summary>

<div>

Updates the text of an existing Story comment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `storyPublicId` | <code>int</code> | Yes | The ID of the Story that the Comment is in |
| `commentPublicId` | <code>int</code> | Yes | The ID of the Comment |
| `payload` | <code>UpdateStoryComment</code> | Yes | Payload for the Update Story Comment operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `StoryComment|error`

**Sample code:**

```ballerina
shortcut:StoryComment comment = check client->updateStoryComment(2001, 7002, {text: "LGTM — merging now."});
```

**Sample response:**

```json
{
  "id": 7002,
  "entity_type": "story-comment",
  "text": "LGTM — merging now.",
  "author_id": "member-uuid-001",
  "story_id": 2001,
  "deleted": false,
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-02T08:00:00Z",
  "app_url": "https://app.shortcut.com/workspace/story/2001/comments/7002",
  "linked_to_slack": false,
  "position": 2,
  "reactions": []
}
```

</div>
</details>

<details>
<summary>deleteStoryComment</summary>

<div>

Deletes a comment from a Story.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `storyPublicId` | <code>int</code> | Yes | The ID of the Story that the Comment is in |
| `commentPublicId` | <code>int</code> | Yes | The ID of the Comment |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteStoryComment(2001, 7002);
```

</div>
</details>

<details>
<summary>createStoryReaction</summary>

<div>

Adds an emoji reaction to a Story comment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `storyPublicId` | <code>int</code> | Yes | The ID of the Story that the Comment is in |
| `commentPublicId` | <code>int</code> | Yes | The ID of the Comment |
| `payload` | <code>CreateOrDeleteStoryReaction</code> | Yes | The emoji reaction to add to the story comment |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `StoryReaction[]|error`

**Sample code:**

```ballerina
shortcut:StoryReaction[] reactions = check client->createStoryReaction(2001, 7001, {emoji: ":thumbsup:"});
```

**Sample response:**

```json
[
  {
    "emoji": ":thumbsup:",
    "member_ids": ["member-uuid-001"]
  }
]
```

</div>
</details>

<details>
<summary>deleteStoryReaction</summary>

<div>

Removes an emoji reaction from a Story comment.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `storyPublicId` | <code>int</code> | Yes | The ID of the Story that the Comment is in |
| `commentPublicId` | <code>int</code> | Yes | The ID of the Comment |
| `payload` | <code>CreateOrDeleteStoryReaction</code> | Yes | The emoji reaction to remove from the story comment |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteStoryReaction(2001, 7001, {emoji: ":thumbsup:"});
```

</div>
</details>

<details>
<summary>unlinkCommentThreadFromSlack</summary>

<div>

Unlinks a Story comment thread from its associated Slack thread.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `storyPublicId` | <code>int</code> | Yes | The ID of the Story to unlink |
| `commentPublicId` | <code>int</code> | Yes | The ID of the Comment to unlink |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `StoryComment|error`

**Sample code:**

```ballerina
shortcut:StoryComment comment = check client->unlinkCommentThreadFromSlack(2001, 7001);
```

**Sample response:**

```json
{
  "id": 7001,
  "entity_type": "story-comment",
  "text": "Needs PKCE flow.",
  "author_id": "member-uuid-001",
  "story_id": 2001,
  "deleted": false,
  "linked_to_slack": false,
  "created_at": "2024-05-15T10:00:00Z",
  "updated_at": "2024-07-01T11:00:00Z",
  "position": 1,
  "reactions": []
}
```

</div>
</details>

<details>
<summary>storyHistory</summary>

<div>

Retrieves the full change history for a Story.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `storyPublicId` | <code>int</code> | Yes | The ID of the Story |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `History[]|error`

**Sample code:**

```ballerina
shortcut:History[] history = check client->storyHistory(2001);
```

**Sample response:**

```json
[
  {
    "id": "hist-uuid-001",
    "version": "v1",
    "changed_at": "2024-07-01T10:00:00Z",
    "member_id": "member-uuid-001",
    "actions": [
      {
        "entity_type": "story",
        "action": "update",
        "id": 2001,
        "changes": {"estimate": {"old": null, "new": 3}}
      }
    ],
    "references": []
  }
]
```

</div>
</details>

<details>
<summary>listStorySubTasks</summary>

<div>

Lists all sub-tasks attached to a Story (applicable when the Sub-task feature is enabled).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `storyPublicId` | <code>int</code> | Yes | The ID of the Story |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `StorySlim[]|error`

**Sample code:**

```ballerina
shortcut:StorySlim[] subTasks = check client->listStorySubTasks(2001);
```

**Sample response:**

```json
[
  {
    "id": 2010,
    "entity_type": "story",
    "name": "Write unit tests for OAuth",
    "story_type": "chore",
    "started": false,
    "completed": false,
    "app_url": "https://app.shortcut.com/workspace/story/2010",
    "global_id": "st-2010",
    "parent_story_id": 2001
  }
]
```

</div>
</details>

<details>
<summary>createTask</summary>

<div>

Creates a checklist Task within a Story.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `storyPublicId` | <code>int</code> | Yes | The ID of the Story that the Task will be in |
| `payload` | <code>CreateTask</code> | Yes | Payload for the Create Task operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Task|error`

**Sample code:**

```ballerina
shortcut:Task task = check client->createTask(2001, {description: "Write integration tests"});
```

**Sample response:**

```json
{
  "id": 8001,
  "entity_type": "task",
  "description": "Write integration tests",
  "story_id": 2001,
  "complete": false,
  "position": 1,
  "owner_ids": [],
  "external_id": null,
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-01T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>getTask</summary>

<div>

Retrieves a single Task from a Story.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `storyPublicId` | <code>int</code> | Yes | The unique ID of the Story this Task is associated with |
| `taskPublicId` | <code>int</code> | Yes | The unique ID of the Task |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Task|error`

**Sample code:**

```ballerina
shortcut:Task task = check client->getTask(2001, 8001);
```

**Sample response:**

```json
{
  "id": 8001,
  "entity_type": "task",
  "description": "Write integration tests",
  "story_id": 2001,
  "complete": false,
  "position": 1,
  "owner_ids": [],
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-01T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>updateTask</summary>

<div>

Updates an existing Task within a Story, such as marking it complete.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `storyPublicId` | <code>int</code> | Yes | The unique identifier of the parent Story |
| `taskPublicId` | <code>int</code> | Yes | The unique identifier of the Task you wish to update |
| `payload` | <code>UpdateTask</code> | Yes | Payload for the Update Task operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Task|error`

**Sample code:**

```ballerina
shortcut:Task task = check client->updateTask(2001, 8001, {complete: true});
```

**Sample response:**

```json
{
  "id": 8001,
  "entity_type": "task",
  "description": "Write integration tests",
  "story_id": 2001,
  "complete": true,
  "position": 1,
  "owner_ids": [],
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-05T09:00:00Z"
}
```

</div>
</details>

<details>
<summary>deleteTask</summary>

<div>

Deletes a Task from a Story.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `storyPublicId` | <code>int</code> | Yes | The unique ID of the Story this Task is associated with |
| `taskPublicId` | <code>int</code> | Yes | The unique ID of the Task |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteTask(2001, 8001);
```

</div>
</details>

#### Story Links

<details>
<summary>createStoryLink</summary>

<div>

Creates a directional link between two Stories (blocks, duplicates, or relates to).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `payload` | <code>CreateStoryLink</code> | Yes | Payload for the Create Story Link operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `StoryLink|error`

**Sample code:**

```ballerina
shortcut:StoryLink link = check client->createStoryLink({
    subjectId: 2001,
    verb: "blocks",
    objectId: 2004
});
```

**Sample response:**

```json
{
  "id": 9001,
  "entity_type": "story-link",
  "verb": "blocks",
  "subject_id": 2001,
  "object_id": 2004,
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-01T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>getStoryLink</summary>

<div>

Retrieves a single Story Link by its unique ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `storyLinkPublicId` | <code>int</code> | Yes | The unique ID of the Story Link |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `StoryLink|error`

**Sample code:**

```ballerina
shortcut:StoryLink link = check client->getStoryLink(9001);
```

**Sample response:**

```json
{
  "id": 9001,
  "entity_type": "story-link",
  "verb": "blocks",
  "subject_id": 2001,
  "object_id": 2004,
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-01T10:00:00Z"
}
```

</div>
</details>

<details>
<summary>updateStoryLink</summary>

<div>

Updates the relationship verb of an existing Story Link.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `storyLinkPublicId` | <code>int</code> | Yes | The unique ID of the Story Link |
| `payload` | <code>UpdateStoryLink</code> | Yes | Payload for the Update Story Link operation |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `StoryLink|error`

**Sample code:**

```ballerina
shortcut:StoryLink link = check client->updateStoryLink(9001, {verb: "relates to"});
```

**Sample response:**

```json
{
  "id": 9001,
  "entity_type": "story-link",
  "verb": "relates to",
  "subject_id": 2001,
  "object_id": 2004,
  "created_at": "2024-07-01T10:00:00Z",
  "updated_at": "2024-07-05T09:00:00Z"
}
```

</div>
</details>

<details>
<summary>deleteStoryLink</summary>

<div>

Deletes a Story Link by its unique ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `storyLinkPublicId` | <code>int</code> | Yes | The unique ID of the Story Link |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `error?`

**Sample code:**

```ballerina
check client->deleteStoryLink(9001);
```

</div>
</details>

#### Workflows

<details>
<summary>listWorkflows</summary>

<div>

Lists all Workflows in the workspace, as shown in the `iteration_story_planning` example.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Workflow[]|error`

**Sample code:**

```ballerina
shortcut:Workflow[] workflows = check client->listWorkflows();
```

**Sample response:**

```json
[
  {
    "id": 1,
    "entity_type": "workflow",
    "name": "Default Workflow",
    "description": "The default engineering workflow",
    "team_id": 1,
    "auto_assign_owner": false,
    "default_state_id": 500000016,
    "project_ids": [10],
    "created_at": "2023-01-01T00:00:00Z",
    "updated_at": "2024-01-01T00:00:00Z",
    "states": [
      {
        "id": 500000016,
        "entity_type": "workflow-state",
        "name": "Backlog",
        "type": "unstarted",
        "position": 0,
        "num_stories": 15,
        "num_story_templates": 0,
        "color": "#e8e8e8",
        "created_at": "2023-01-01T00:00:00Z",
        "updated_at": "2023-01-01T00:00:00Z"
      }
    ]
  }
]
```

</div>
</details>

<details>
<summary>getWorkflow</summary>

<div>

Retrieves a single Workflow by its unique ID.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `workflowPublicId` | <code>int</code> | Yes | The ID of the Workflow |
| `headers` | <code>map\<string&#124;string[]\></code> | No | Additional headers to include with the request |

**Returns:** `Workflow|error`

**Sample code:**

```ballerina
shortcut:Workflow workflow = check client->getWorkflow(1);
```

**Sample response:**

```json
{
  "id": 1,
  "entity_type": "workflow",
  "name": "Default Workflow",
  "description": "The default engineering workflow",
  "team_id": 1,
  "auto_assign_owner": false,
  "default_state_id": 500000016,
  "project_ids": [10],
  "created_at": "2023-01-01T00:00:00Z",
  "updated_at": "2024-01-01T00:00:00Z",
  "states": [
    {
      "id": 500000016,
      "entity_type": "workflow-state",
      "name": "Backlog",
      "type": "unstarted",
      "position": 0,
      "num_stories": 15,
      "color": "#e8e8e8",
      "created_at": "2023-01-01T00:00:00Z",
      "updated_at": "2023-01-01T00:00:00Z"
    }
  ]
}
```

</div>
</details>