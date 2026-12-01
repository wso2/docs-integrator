---
sidebar_position: 7
title: Vector Stores
description: Reference for every vector store in Choreo Agent Builder, covering create form fields, advanced configurations, query modes, and metadata filter support for In-Memory, Amazon OpenSearch, Amazon S3 Vectors, Pinecone, pgvector, Weaviate, and Milvus.
keywords: [choreo agent builder, vector store, embeddings, knowledge base, in-memory, amazon opensearch, opensearch serverless, amazon s3 vectors, aws, milvus, pgvector, pinecone, weaviate]
slug: /develop-and-test/integration-artifacts/knowledge-bases/vector-stores
---

import ThemedImage from '@theme/ThemedImage';
import useBaseUrl from '@docusaurus/useBaseUrl';

# Vector Stores

A vector database stores vector embeddings and enables similarity search over them, forming the foundation for semantic search and RAG applications.

A **Vector Store** is Choreo Agent Builder's abstraction over these databases, exposing a common interface for every supported backend.

It is the storage half of a [Knowledge Base](../knowledge-bases/knowledge-bases.md). The [Embedding Provider](embedding-providers.md) produces the vectors, and the Vector Store abstracts where and how they are persisted and retrieved at query time.

## Available actions

Every vector store exposes the same three actions. You don't usually call them directly. The Knowledge Base uses them under the hood.

| Action | What it does | Required parameters |
|---|---|---|
| **Add** | Persists vector entries (embeddings + their source chunks). Replaces existing entries with the same id, except on Amazon OpenSearch Serverless Classic, which adds a copy. | **Entries** (the vectors to add). |
| **Query** | Returns the most similar entries for a given query embedding and/or metadata filter. | **Query** (an embedding and/or filters, plus `topK`). |
| **Delete** | Deletes entries by id. | **IDs** (a single id or list). |

### Query input fields

When something calls **Query** on a vector store, the request carries these fields:

| Field | Default | Available values | What it controls |
|---|---|---|---|
| **Embedding** | optional | A vector | The vector to use for similarity search. If omitted, the search returns by filter only. |
| **Filters** | optional | Metadata filters | Restrict the search by metadata fields. See [Metadata filters](#metadata-filters). |
| **Top K** | `10` | Any positive integer or `-1` (all) | Max number of items to return. |

### Metadata filters

Most stores support filtering vectors by their metadata using standard operators:

| Operator | Meaning |
|---|---|
| `==` | Equal |
| `!=` | Not equal |
| `>` `<` `>=` `<=` | Greater than / less than (and equal) |
| `in` | Value is in the given list |
| `nin` | Value is not in the given list |

Multiple filters can be combined with `AND` or `OR`. Each connector handles the exact wire-format mapping (Pinecone and Amazon S3 Vectors use `$eq`, Amazon OpenSearch compiles to `bool` queries, pgvector compiles to JSONB, Weaviate uses GraphQL `Equal`, and Milvus has its own filter syntax). You write filters the same way regardless of store.

### Query modes

Some stores support more than just dense vector search. The mode you pick when you create the store determines what kind of embeddings it accepts:

| Mode | When to use | Supported by |
|---|---|---|
| `DENSE` | Standard semantic search using dense vectors. The default everywhere. | All stores |
| `SPARSE` | Keyword/lexical-style search using sparse vectors. | Amazon OpenSearch, Pinecone, pgvector |
| `HYBRID` | Combine dense and sparse vectors. | Amazon OpenSearch, Pinecone |

### Similarity metrics

Local stores let you choose the metric. Hosted stores manage it themselves (you pick when you create the index/collection in their UI). Amazon OpenSearch lets you choose it too, because the store can create the index.

| Metric | Measures |
|---|---|
| `COSINE` | Cosine of the angle between vectors. Most common for semantic search. |
| `EUCLIDEAN` | Straight-line distance between vector points. |
| `DOT_PRODUCT` | Directional similarity, magnitude-sensitive. Not supported on pgvector. |
| `MANHATTAN` | Sum of absolute differences (pgvector only). |

## Where to find vector stores

- On the agent canvas, click **Add Tool** > **Use Knowledge Base**, then select **Vector Knowledge Base** and the **Retrieve** action.
- Under **Knowledge Base Instance**, click **+ Create knowledge base**.
- In the **Create Vector Knowledge Base** form, click **+ Create Vector Store**.
- The **Select Vector Store** picker opens, listing all supported stores with a search bar at the top:

<ThemedImage
    alt="Select Vector Store picker with a search bar and six cards: In Memory Vector Store described as providing simple storage for vector entries, Amazon S3 Vectors Vector Store described as a vector store backed by an Amazon S3 Vectors index, and Milvus, Pgvector, Pinecone, and Weaviate Vector Stores, each described as supporting Dense, Sparse, and Hybrid vector search."
    sources={{
        light: useBaseUrl('/img/genai/develop/components/vector-stores/01-select-list-v1.0.png'),
        dark: useBaseUrl('/img/genai/develop/components/vector-stores/01-select-list-v1.0.png'),
    }}
/>

## Supported vector stores

| Store | Module | Modes supported | Hosted/local |
|---|---|---|---|
| **In-Memory** | `ballerina/ai` | DENSE | Local (process memory) |
| **Amazon OpenSearch** | [`ballerinax/ai.aws.opensearch`](https://central.ballerina.io/ballerinax/ai.aws.opensearch/latest) | DENSE, SPARSE, HYBRID | Hosted (AWS managed domain or Serverless) |
| **Amazon S3 Vectors** | [`ballerinax/ai.aws.s3`](https://central.ballerina.io/ballerinax/ai.aws.s3/latest) | DENSE | Hosted (AWS) |
| **Milvus** | [`ballerinax/ai.milvus`](https://central.ballerina.io/ballerinax/ai.milvus/latest) | DENSE | Hosted or self-hosted |
| **pgvector** | [`ballerinax/ai.pgvector`](https://central.ballerina.io/ballerinax/ai.pgvector/latest) | DENSE, SPARSE | Self-hosted PostgreSQL |
| **Pinecone** | [`ballerinax/ai.pinecone`](https://central.ballerina.io/ballerinax/ai.pinecone/latest) | DENSE, SPARSE, HYBRID | Hosted |
| **Weaviate** | [`ballerinax/ai.weaviate`](https://central.ballerina.io/ballerinax/ai.weaviate/latest) | DENSE | Hosted or self-hosted |

## In-memory vector store

Embeddings live in the running integration's process memory. The store loses all data on restart, so it is not durable. Use it for development, testing, and small datasets.

### Create form

<ThemedImage
    alt="Create Vector Store form for In-Memory. Header reads 'Initializes a new in-memory vector store.' Banner: 'This operation has no required parameters. Optional settings can be configured below.' Similarity Metric field (default COSINE), Vector Store Name (default aiInmemoryvectorstore), Result Type (locked to ai:InMemoryVectorStore). Save button."
    sources={{
        light: useBaseUrl('/img/genai/develop/components/vector-stores/02-in-memory-basic-v1.0.png'),
        dark: useBaseUrl('/img/genai/develop/components/vector-stores/02-in-memory-basic-v1.0.png'),
    }}
/>

No required fields. **Similarity Metric** is shown directly on the form:

| Field | Default | Available values | What it controls |
|---|---|---|---|
| **Similarity Metric** | `COSINE` | `COSINE`, `EUCLIDEAN`, `DOT_PRODUCT` | Metric used for vector similarity. |

:::warning
Supports dense vectors only. Adding sparse or hybrid vectors raises an error.
:::

## Amazon OpenSearch

Amazon OpenSearch Service runs OpenSearch in two ways: as a managed domain, a cluster you size yourself, or as OpenSearch Serverless, a collection that scales on its own. Each has its own store: **OpenSearch Managed Vector Store** for a domain, and **OpenSearch Serverless Vector Store** for a Serverless vector search collection of either generation, Classic or NextGen. Both support dense, sparse, and hybrid search, though sparse and hybrid search on Serverless haven't been tested against a real collection yet.

Official website: [Amazon OpenSearch Service](https://aws.amazon.com/opensearch-service/).

### Before you start

**Create the domain or collection first.** The store creates the index when it is missing, with the mapping its search mode needs, unless you turn off **Create Index If Missing**. An index you create yourself must declare the store's vector fields with the same type, dimension, and space type, and map string metadata as `keyword`, or `==` and `in` filters match nothing.

**Check the OpenSearch version of a managed domain.** The store reads it when it is created and fails if the domain is too old for the settings you chose. If it can't read the version, it logs a warning and skips the check.

| Feature | Minimum version |
|---|---|
| `SPARSE` and `HYBRID` search | 2.14 |
| **twoPhaseAcceleration** | 2.15 |
| **efSearch** | 2.16 |
| RRF fusion | 2.19 |
| Creating an index with the default `FAISS` engine and `COSINE` metric | 2.19. Set **engine** to `LUCENE` for an older domain. |
| Creating an index with `LUCENE` and `DOT_PRODUCT` | 2.13 |

Serverless doesn't report a version. On Serverless, sparse and hybrid search are available only in some AWS regions. See [Configure neural search and hybrid search on OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-configure-neural-search.html).

**Grant access.** On a managed domain, add a statement like this to the domain access policy's `Statement` list:

```json
{
  "Effect": "Allow",
  "Principal": {"AWS": "arn:aws:iam::111122223333:role/my-integration-role"},
  "Action": "es:ESHttp*",
  "Resource": "arn:aws:es:us-east-1:111122223333:domain/my-domain/*"
}
```

On a domain with fine-grained access control, also map the IAM role to an OpenSearch role that can read and write the index, or use an internal user through `BasicAuth`. On Serverless, add a [data access policy](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-data-access.html) rule for the index with `aoss:CreateIndex`, `aoss:DescribeIndex`, `aoss:WriteDocument`, and `aoss:ReadDocument`, and leave out `aoss:CreateIndex` if **Create Index If Missing** is off. The identity's IAM policy also needs `aoss:APIAccessAll` on the collection; without it, every request fails with `403` even when the data access policy allows it.

### Create form

In the **Select Vector Store** picker, the two stores are listed as **OpenSearch Managed Vector Store** and **OpenSearch Serverless Vector Store**. Their forms share every field except **Collection Configuration**, which only the Serverless store has:

| Field | Required | Default | Available values |
|---|---|---|---|
| **Service URL** | Yes | N/A | The endpoint. A domain looks like `https://search-my-domain-abc123.us-east-1.es.amazonaws.com`. A Classic collection looks like `https://abc123.us-east-1.aoss.amazonaws.com`, and a NextGen collection like `https://abc123.aoss.us-east-1.on.aws`. |
| **Region** | Yes | N/A | The region of the domain or collection. |
| **Index Name** | Yes | N/A | One index or alias. A pattern such as `logs-*` or a list such as `a,b` is rejected. |
| **Authentication** | Yes | N/A | AWS credentials: `DEFAULT_CREDENTIALS`, or one of the credential records in [AWS credential options](../model-providers.md#aws-credential-options) except **Bedrock API key**. The managed store also accepts `BasicAuth`, `{username, password}`, for a fine-grained access control user, over an `https://` URL only. |
| **Collection Configuration** | Yes (Serverless only) | N/A | `{generation: CLASSIC}`, or `{generation: NEXTGEN}` with two optional fields: **collection**, `{name: "..."}` or `{id: "..."}`, needed only on a per-account NextGen endpoint, and **compressionLevel**: `COMPRESSION_1X`, `COMPRESSION_2X`, `COMPRESSION_8X`, `COMPRESSION_16X`, or `COMPRESSION_32X`. Unset keeps NextGen's default of `32x`, which is lossy. It can't be set with `SPARSE`. |
| **Create Index If Missing** | No | `true` | Turn off to fail on a missing or mistyped index name instead of creating an empty index. |
| **Search Mode** | No | Dense search over 1536-dimensional vectors | See [Search mode](#opensearch-search-mode). |
| **Store Configuration** | No | `{}` | See [Store configuration](#opensearch-store-config). |
| **HTTP Configuration** | No | `{}` | The [Standard HTTP advanced configurations](../model-providers.md#standard-http-advanced-configurations), with four exceptions. The store always uses HTTP/1.1 without chunked request bodies, which request signing needs. It ignores **Retry Configuration** (`retryConfig`), because it retries on its own, and `auth`, because credentials come only from **Authentication**. |

:::tip
The **Authentication** Type dropdown lists the credential records only. To use the default AWS credential chain, which is the safest choice when the integration runs on AWS, switch the field to **Expression** and enter `"DEFAULT_CREDENTIALS"`.
:::

#### Search mode {#opensearch-search-mode}

**Search Mode** takes one of three records, each starting with **queryMode** (`DENSE`, `SPARSE`, or `HYBRID`), for example `{queryMode: "DENSE", indexConfig: {dimension: 768}}`. The mode decides the index mapping and which embeddings **Add** and **Query** accept.

| Mode | Field | Default | Description |
|---|---|---|---|
| `DenseSearch` | **indexConfig** | N/A | Required. The default **Search Mode** uses `{dimension: 1536}`. **dimension** (1 to 16,000) must match the embedding provider's output. **similarityMetric** is `COSINE` (default), `EUCLIDEAN`, or `DOT_PRODUCT`. **efConstruction** and **m** tune the HNSW graph, and are left to OpenSearch when unset. Used only when the store creates the index. |
| | **vectorFieldName** | `"embedding"` | The field that holds the dense vector. |
| | **normalizeCosineScore** | `true` | Returns cosine scores as a cosine similarity from -1 to 1, instead of OpenSearch's raw score from 0 to 1. |
| | **efSearch** | unset | The HNSW search depth for each query. Unset uses the index setting. |
| `SparseSearch` | **sparseVectorFieldName** | `"sparse_embedding"` | The field that holds the sparse vector. |
| | **maxQueryTokens** | `1024` | The most non-zero terms a query vector may have. |
| | **twoPhaseAcceleration** | unset | Speeds up sparse search: the high-weight terms pick candidates and the rest rescore them. **pruneRatio**, at least 0 and below 1, sets the split; unset uses OpenSearch's default. A query for more than 2,000 results runs without it. |
| `HybridSearch` | **indexConfig**, **vectorFieldName**, **sparseVectorFieldName**, **maxQueryTokens**, **efSearch** | As above | The dense and sparse settings combined. |
| | **fusion** | `{}` | How the two scores are combined. `{}` uses OpenSearch's defaults: min-max normalization and an arithmetic mean with equal weights. Set **normalization**, **combination**, or both **denseWeight** and **sparseWeight**, summing to 1.0, to change them. `{technique: RRF}` fuses by rank instead (2.19 or later), and `{name: "..."}` uses a search pipeline that already exists on the cluster. |

:::info
`SPARSE` and `HYBRID` take sparse vectors that you compute yourself, for example with a SPLADE encoder. The built-in [Embedding Providers](embedding-providers.md) return dense vectors only, so these modes need an embedding provider that returns sparse or hybrid vectors.
:::

#### Store configuration {#opensearch-store-config}

| Field | Type | Default | Description |
|---|---|---|---|
| **contentFieldName** | `string` | `"content"` | The field that holds the chunk text. |
| **idFieldName** | `string` | `"doc_id"` | The field that holds each entry's id. |
| **metadataFieldName** | `string` | `"metadata"` | The field metadata is nested under. `""` stores metadata at the top level, for an existing index with a flat schema. |
| **includeEmbeddingsInResults** | `boolean` | `false` | Whether **Query** returns each match's vectors. |
| **maxBulkSize** | `int` | `500` | The most entries per request. Larger **Add** and **Delete** calls are split. It counts entries, not bytes, so lower it if large entries exceed the endpoint's request size limit. |
| **maxResultWindow** | `int` | `10000` | The number of results a **Query** with **Top K** `-1` asks for, and the largest **Top K** allowed. At least 2 on Serverless Classic. |
| **retryConfig** | `RetryConfig` | 3 retries, 0.5 s initial delay doubling up to 8 s | Retries `429`, `408`, `500`, `502`, `503`, and `504` responses and connection failures, and re-sends **Add** entries rejected with `429`. |
| **engine** | `Engine` | `FAISS` | Managed store only. `FAISS` or `LUCENE`, used when the store creates the index. |
| **refreshOnWrite** | `boolean` | `false` | Managed store only. Makes **Add** wait until new entries are searchable. |

### Behavior and limits {#opensearch-behavior-and-limits}

- **The index is checked when the store is created.** A vector field that is missing, or has the wrong type, dimension, or space type, fails creation. If the identity can't read the cluster version or the index mapping, the store logs a warning and skips that check. A field without a declared space type gets a warning, since its space is set elsewhere.
- **New entries aren't searchable right away.** A managed domain needs about a second, unless **refreshOnWrite** is on. Serverless Classic needs about a minute and NextGen about ten seconds, and neither can be forced. On Classic, an index the store has just created also can't be searched for about ten seconds, though writes work at once.
- **On Serverless Classic, Add appends.** Classic doesn't accept a custom document id, so adding an entry with an existing id creates a second copy. **Delete** finds the copies by **idFieldName** first, so an entry added within the last minute may not be deleted. A failed **Add** request isn't retried on Classic, because a retry could add copies, but entries the collection rejects as overloaded are re-sent.
- **`similarityScore` depends on the mode.** Dense cosine scores are from -1 to 1 by default. Sparse scores are unbounded. Hybrid scores are from 0 to 1, or much smaller with RRF. A query without an embedding scores every match `0.0`.
- **Top K `-1` returns at most `maxResultWindow` entries,** and a dense query at most the nearest 10,000. A dense or hybrid query with an embedding rejects a **Top K** above 10,000, and a hybrid one needs a positive **Top K**.
- **Large adds and deletes aren't atomic.** If a request fails, the earlier requests are already applied.

## Amazon S3 Vectors

Amazon S3 Vectors stores vectors in a vector index inside an S3 vector bucket, and searches them with an approximate nearest neighbor query. It is a separate AWS service from S3 object storage, with its own endpoint and its own `s3vectors` IAM actions. The store ships in the same package as the [AWS S3 Text Data Loader](data-loaders.md#aws-s3-text-data-loader), so one package covers loading documents from S3 and storing their vectors in S3 Vectors.

Official website: [Amazon S3 Vectors](https://aws.amazon.com/s3/features/vectors/).

:::tip
To have Amazon Bedrock chunk and embed the documents and query S3 Vectors for you, use the [Bedrock Self-Managed Knowledge Base](../knowledge-bases/knowledge-bases.md#aws-bedrock) instead of a Vector Knowledge Base with this store.
:::

### Before you start

**Create the vector bucket and index first.** The store doesn't create them. Three index settings matter, and AWS doesn't let you change any of them after the index is created:

- **Dimension** must match your embedding provider's output dimension (1 to 4,096).
- **Distance metric** is `cosine` or `euclidean`.
- **Non-filterable metadata keys** must include `content`. The store keeps each chunk's text in this metadata key. AWS limits filterable metadata to 2 KB per vector, which chunk text easily exceeds, while non-filterable metadata can use the rest of the 40 KB per vector. If you set a different **contentKey** (see [Vector store config](#s3-vectors-store-config)), declare that key instead.

See [Creating a vector index in a vector bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors-create-index.html).

**Use a region where S3 Vectors is available.** It isn't offered in every AWS region. See [S3 Vectors AWS Regions and endpoints](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors-regions-quotas.html).

**Grant the IAM permissions.** The identity the store runs as needs these actions on the index:

| Action | Needed for |
|---|---|
| `s3vectors:GetIndex` | Checking the index when the store is created. Not needed when **validateIndexOnInit** is `false`. |
| `s3vectors:PutVectors` | **Add**. |
| `s3vectors:QueryVectors` | **Query** with an embedding. |
| `s3vectors:ListVectors` | **Query** without an embedding, which the Vector Knowledge Base's **Delete By Filter** uses. |
| `s3vectors:GetVectors` | Every **Query**. AWS requires it whenever a query returns metadata or uses a filter, and the store always reads the chunk from metadata. Without it, **Query** fails with `403`. |
| `s3vectors:DeleteVectors` | **Delete**. |

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3vectors:GetIndex",
        "s3vectors:PutVectors",
        "s3vectors:QueryVectors",
        "s3vectors:ListVectors",
        "s3vectors:GetVectors",
        "s3vectors:DeleteVectors"
      ],
      "Resource": "arn:aws:s3vectors:us-east-1:111122223333:bucket/amzn-s3-demo-vector-bucket/index/idx"
    }
  ]
}
```

See the permissions sections of [QueryVectors](https://docs.aws.amazon.com/AmazonS3/latest/API/API_S3VectorBuckets_QueryVectors.html) and [ListVectors](https://docs.aws.amazon.com/AmazonS3/latest/API/API_S3VectorBuckets_ListVectors.html).

### Create form

In the **Select Vector Store** picker, this store is listed as **Amazon S3 Vectors Vector Store**.

<ThemedImage
    alt={"Create Vector Store form titled 'Initializes the S3 Vectors vector store.' showing Connection Config (required, Record/Expression toggle, prefilled with {auth: {accessKeyId: \"\", secretAccessKey: \"\"}, region: \"us-west-2\"}), Vector Index (required, Record/Expression toggle, prefilled with {vectorBucketName: \"\", indexName: \"\"}), Vector Store Config (Default: {}), Vector Store Name (default s3Vectorstore), and Result Type (locked to s3:VectorStore)."}
    sources={{
        light: useBaseUrl('/img/genai/develop/components/vector-stores/08-s3-vectors-form-v1.0.png'),
        dark: useBaseUrl('/img/genai/develop/components/vector-stores/08-s3-vectors-form-v1.0.png'),
    }}
/>

| Field | Required | Default | Available values |
|---|---|---|---|
| **Connection Config** | Yes | N/A | How to reach S3 Vectors. See [Connection config](#s3-vectors-connection-config). |
| **Vector Index** | Yes | N/A | The target index, as one of two records: `VectorBucketIndex`, with the bucket and index name, for example `{vectorBucketName: "amzn-s3-demo-vector-bucket", indexName: "idx"}`, or `IndexArn`, for example `{indexArn: "arn:aws:s3vectors:us-east-1:111122223333:bucket/amzn-s3-demo-vector-bucket/index/idx"}`. Use the ARN for an index in another AWS account, because bucket and index names are looked up in your own account. |
| **Vector Store Config** | No | `{}` | Store behavior. See [Vector store config](#s3-vectors-store-config). |

:::tip
**Connection Config** is prefilled with empty static access keys and the region `us-west-2`. Set **region** to the region of your vector bucket. When the integration runs on AWS, use `DEFAULT_CREDENTIALS` instead so that no long-lived keys are kept in the integration.
:::

#### Connection config {#s3-vectors-connection-config}

| Field | Type | Default | Description |
|---|---|---|---|
| **auth** | `auth:AuthConfig` | N/A | `DEFAULT_CREDENTIALS`, or one of the credential records in [AWS credential options](../model-providers.md#aws-credential-options). |
| **region** | `aws:Region \| string` | N/A | The region of the vector bucket. |
| **endpoint** | `aws:EndpointConfig` | `()` (derived from **region**) | Only `customEndpoint` is useful here: a full endpoint URL, including the scheme, that replaces the derived one. `fips` must stay `false`; AWS lists no FIPS endpoint for S3 Vectors, so `true` fails when the store is created. `dualstack` is ignored, because every S3 Vectors endpoint is already dual-stack (`s3vectors.<region>.api.aws`). |

| **httpConfig** | `http:ClientConfiguration` | `{}` | The [Standard HTTP advanced configurations](../model-providers.md#standard-http-advanced-configurations), with three exceptions: the store always uses HTTP/1.1 without chunked request bodies, because S3 Vectors rejects both HTTP/2 and chunked bodies, and it ignores **Retry Config**, because it retries failed requests on its own. |

For an [interface VPC endpoint](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors-privatelink.html), enable private DNS on the endpoint and leave **endpoint** empty.

#### Vector store config {#s3-vectors-store-config}

| Field | Type | Default | Description |
|---|---|---|---|
| **contentKey** | `string` | `"content"` | The metadata key that holds the chunk text, up to 63 characters. It must be a non-filterable key on the index. |
| **filters** | `ai:MetadataFilters` | `()` | Filters applied to every **Query**, combined with the query's own filters using `AND`. |
| **queryMode** | `QueryMode` | `()` (the index's own mode) | How filters are applied in a **Query** with an embedding. `CLASSIC` applies them during the search, so a filtered query can return fewer than **Top K** matches. `ENHANCED` applies them before the search. AWS rejects `CLASSIC` on an `ENHANCED` index. |
| **returnVectorData** | `boolean` | `false` | Whether **Query** returns each match's embedding. For a query with an embedding, S3 Vectors doesn't return embeddings from the search, so the store makes extra `GetVectors` calls (up to 100 keys each). A query without an embedding gets them from the `ListVectors` listing. When `false`, the embedding of each match is empty. |
| **maxListScan** | `int` | `100000` | The most vectors that a **Query** without an embedding reads before it fails. See [Behavior and limits](#s3-vectors-behavior-and-limits). |
| **validateIndexOnInit** | `boolean` | `true` | Whether the store reads the index with `GetIndex` when it is created. This catches a missing index and a filterable content key at startup, and lets **Add** check each vector's dimension before sending it. |

### Behavior and limits {#s3-vectors-behavior-and-limits}

- **Dense vectors and text chunks only.** S3 Vectors has no sparse or hybrid index, and the chunk text is stored as metadata, so chunk content must be a `string`.
- **Large adds and deletes aren't atomic.** The store sends up to 500 vectors per request. If a request fails, the earlier requests are already applied.
- **`similarityScore` is converted from the S3 Vectors distance** so that higher means more similar: `1 - distance` for a `cosine` index, and `1 / (1 + distance)` for a `euclidean` index.
- **Two metadata keys are reserved.** The store saves the chunk text under **contentKey** and the chunk type under `_chunkType`, so **Add** rejects a chunk whose own metadata uses either key.
- **Range filters need numbers.** The store saves `createdAt` and `modifiedAt` as epoch seconds, because S3 Vectors range filters accept only numbers. A filter on them can use a `time:Utc` value or epoch seconds.
- **Filtered queries on a `CLASSIC` index can return fewer than Top K matches.** Indexes in vector buckets created on or after September 30, 2026 are `ENHANCED` and filter before searching. To filter first on an older index, set **queryMode** to `ENHANCED`. See [Changing a vector index's mode](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors-index-mode.html).
- **A query without an embedding scans the index** with `ListVectors` and checks the filters in the integration. The Vector Knowledge Base's **Delete By Filter** sends this kind of query, so it reads the whole index, and fails after more than **maxListScan** vectors.

## Milvus

Milvus is an open-source vector database optimized for very large datasets. The collection (and its schema and index) must exist before the connector can use it.

Official website: [Milvus documentation](https://milvus.io/docs).

### Create form

<ThemedImage
    alt="Create Vector Store form for Milvus. Header reads 'Initializes the Milvus vector store with the given configuration.' Fields: Service URL, API Key, Milvus Configuration (record/expression toggle, default {}), HTTP Configuration (default {}), Vector Store Name (default milvusVectorstore), Result Type (locked to milvus:VectorStore). Save button."
    sources={{
        light: useBaseUrl('/img/genai/develop/components/vector-stores/03-milvus-basic-v1.0.png'),
        dark: useBaseUrl('/img/genai/develop/components/vector-stores/03-milvus-basic-v1.0.png'),
    }}
/>

| Field | Required | Default | Available values |
|---|---|---|---|
| **Service URL** | Yes | N/A | The Milvus service URL. |
| **API Key** | Yes | N/A | Milvus API key (sent as a bearer token). |
| **Milvus Configuration** | Yes | `{}` | Record with collection settings. **Collection Name** (default `"default"`): the Milvus collection to use. **Chunk Field Name** (optional): the field on the collection that holds the chunk content. **Primary Key Field** (default `"id"`): the collection's primary-key field. **Additional Fields** (default `[]`): extra fields to include in search results, on top of `content`, `type`, `vector`, `metadata`. |
| **HTTP Configuration** | No | `{}` | Record. Standard HTTP knobs. Same fields as [Standard HTTP advanced configurations](../model-providers.md#standard-http-advanced-configurations). Shown directly on the form. |

:::info
The connector loads the collection into memory automatically before each search. Milvus converts IDs to integers for the primary key field.
:::

## pgvector

The pgvector extension enables vector search inside PostgreSQL. The connector creates the table and an HNSW index automatically on first use.

Official website: [pgvector on GitHub](https://github.com/pgvector/pgvector).

### Create form

The form opens with **Host Name**, **Username**, **Password**, **Database Name**, **Table Name**, and the start of **Port Number**:

<ThemedImage
    alt="Create Vector Store form for pgvector showing Host Name, Username, Password, Database Name, Table Name (default 'vector_store'), and the start of Port Number (default 5432)."
    sources={{
        light: useBaseUrl('/img/genai/develop/components/vector-stores/04-pgvector-basic-v1.0.png'),
        dark: useBaseUrl('/img/genai/develop/components/vector-stores/04-pgvector-basic-v1.0.png'),
    }}
/>

| Field | Required | Default | Available values |
|---|---|---|---|
| **Host Name** | Yes | N/A | Database host, for example `localhost`. |
| **Username** | Yes | N/A | Database user. |
| **Password** | Yes | N/A | Database password. |
| **Database Name** | Yes | N/A | PostgreSQL database name. |
| **Table Name** | No | `"vector_store"` | Table to store vectors in. Created on first use if missing. |
| **Port Number** | No | `5432` | Any positive integer. Database port. |

Scrolling further shows Additional Set Of Configurations For The Database, Properties To Configure Connection Pool, Configurations For The Vector Store, then **Vector Store Name** and **Result Type**:

<ThemedImage
    alt="Bottom of the pgvector Create Vector Store form showing Additional Set Of Configurations For The Database (default {}), Properties To Configure Connection Pool (default {}), Configurations For The Vector Store (default {}), Vector Store Name set to pgvectorVectorstore, and Result Type locked to pgvector:VectorStore."
    sources={{
        light: useBaseUrl('/img/genai/develop/components/vector-stores/05-pgvector-inline-bottom-v1.0.png'),
        dark: useBaseUrl('/img/genai/develop/components/vector-stores/05-pgvector-inline-bottom-v1.0.png'),
    }}
/>

| Field | Default | Available values | What it controls |
|---|---|---|---|
| **Additional Set Of Configurations For The Database** | `{}` | Record | Extra PostgreSQL options (SSL mode, connect timeout, and so on). |
| **Properties To Configure Connection Pool** | `{}` | Record | Connection pool settings. |
| **Configurations For The Vector Store** | `{}` | Record (`embeddingType`, `vectorDimension`, `similarityMetric`) | **Embedding Type**: `ai:DENSE` (default) or `ai:SPARSE`. Picks the column type (`vector` vs `sparsevec`). **Vector Dimension**: `1536` by default; must match your embedding provider's output dimension. **Similarity Metric**: `COSINE` (default), `EUCLIDEAN`, or `MANHATTAN`. |

:::info
Auto-created table schema: `id VARCHAR PRIMARY KEY, content TEXT, embedding vector|sparsevec, metadata JSONB`. The connector creates an HNSW index automatically for fast similarity search.
:::

## Pinecone

Pinecone is a hosted vector database with native dense, sparse, and hybrid support. It provides multi-tenancy through namespaces.

Official website: [Pinecone documentation](https://docs.pinecone.io).

### Create form

<ThemedImage
    alt="Create Vector Store form for Pinecone. Header reads 'Initializes the PineconeVectorStore with the given configuration.' Fields: Service URL, API Key, Query Mode (default DENSE), Pinecone Configuration (default {}), HTTP Configuration (default {}), Vector Store Name (default pineconeVectorstore), Result Type (locked to pinecone:VectorStore). Save button."
    sources={{
        light: useBaseUrl('/img/genai/develop/components/vector-stores/06-pinecone-basic-v1.0.png'),
        dark: useBaseUrl('/img/genai/develop/components/vector-stores/06-pinecone-basic-v1.0.png'),
    }}
/>

| Field | Required | Default | Available values |
|---|---|---|---|
| **Service URL** | Yes | N/A | URL of the Pinecone index endpoint. |
| **API Key** | Yes | N/A | Pinecone API key. |
| **Query Mode** | No | `ai:DENSE` | `ai:DENSE`, `ai:SPARSE`, `ai:HYBRID`. Search mode. |
| **Pinecone Configuration** | No | `{}` | Record (`namespace`, `filters`, `sparseVector`). Pinecone-specific settings. **Namespace** isolates vectors for multi-tenancy. **Filters** sets default metadata filters applied on every query. **Sparse Vector** is needed for hybrid search. |
| **HTTP Configuration** | No | `{}` | Record. Standard HTTP knobs. Same fields as [Standard HTTP advanced configurations](../model-providers.md#standard-http-advanced-configurations). |

:::info
`topK` must be in the range 1–10000.
:::

## Weaviate

Weaviate is an open-source vector database with structured filtering and a GraphQL query layer. The connector queries pre-existing collections. Create the collection (with its schema) in Weaviate before connecting.

Official website: [Weaviate documentation](https://weaviate.io/developers/weaviate).

### Create form

<ThemedImage
    alt={"Create Vector Store form for Weaviate. Header reads 'Initializes the Weaviate vector store with the given configuration.' Fields: Service URL, API Key, Weaviate Configuration (record/expression toggle, default '{collectionName: \"\"}'), HTTP Configuration (default {}), Vector Store Name (default weaviateVectorstore), Result Type (locked to weaviate:VectorStore). Save button."}
    sources={{
        light: useBaseUrl('/img/genai/develop/components/vector-stores/07-weaviate-basic-v1.0.png'),
        dark: useBaseUrl('/img/genai/develop/components/vector-stores/07-weaviate-basic-v1.0.png'),
    }}
/>

| Field | Required | Default | Available values |
|---|---|---|---|
| **Service URL** | Yes | N/A | The Weaviate endpoint URL. |
| **API Key** | Yes | N/A | Weaviate API key (sent as a bearer token). |
| **Weaviate Configuration** | Yes | `{collectionName: ""}` | Record with collection-level config. **Collection Name** (required): the Weaviate collection to use; must already exist. **Chunk Field Name** (optional, default `"content"`): the field on the collection that holds the chunk content. |
| **HTTP Configuration** | No | `{}` | Record. Standard HTTP knobs. Same fields as [Standard HTTP advanced configurations](../model-providers.md#standard-http-advanced-configurations). |

:::info
This connector supports dense vectors only. Weaviate maps the `certainty` score to the `similarityScore` field in the response.
:::

## Selecting a store

| Situation | Recommended |
|---|---|
| Prototyping; tiny dataset; tests | **In-Memory.** No infrastructure required. |
| Already on AWS; don't want to run a vector database | **Amazon S3 Vectors.** |
| Need sparse or hybrid search on AWS, or already run OpenSearch | **Amazon OpenSearch.** Managed domain or Serverless. |
| Already running PostgreSQL | **pgvector.** Keeps vectors next to your existing data. |
| Want hosted, multi-tenant by default | **Pinecone**. |
| Want open-source plus rich filtering & GraphQL | **Weaviate**. |
| Very large datasets, k8s-native | **Milvus**. |

Selection is based on operational concerns (where your data already lives, what your team already runs). All seven satisfy the same Vector Store contract. The rest of the project does not change when you swap.

## What's next

- [Knowledge Bases](../knowledge-bases/knowledge-bases.md) — Combine a vector store with an embedding provider and a chunker.
- [Chunkers](chunkers.md) — Split documents into chunks before embedding for ingestion into a vector store.
- [How Knowledge Bases Work](../knowledge-bases/how-knowledge-bases-work.md) — Visual designer walkthrough for RAG ingestion and query in Choreo Agent Builder.
