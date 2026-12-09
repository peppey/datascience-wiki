# Elasticsearch

Elasticsearch is a distributed search and analytics engine built on Apache Lucene. It is designed to store, search, and analyze large volumes of structured, semi-structured, and unstructured data in near real time.

Unlike traditional relational databases, Elasticsearch is optimized for search-oriented workloads. Its core strength is fast full-text retrieval using an inverted index, combined with sophisticated relevance scoring, filtering, and aggregations.

Elasticsearch is widely used for:
- Full-text search applications
- Log and event analytics
- Search across large document collections
- Semantic and vector search
- Retrieval-Augmented Generation (RAG)
- Monitoring and observability
- Real-time data exploration

Elasticsearch can operate as a standalone search engine or as part of the Elastic Stack, which includes Kibana, Logstash, and Beats.

## TL;DR

- **Type:** Distributed search and analytics engine.
- **Underlying technology:** Apache Lucene.
- **Data model:** JSON documents organized into indices.
- **Core mechanism:** Inverted index for efficient full-text search.
- **Relevance ranking:** BM25 by default for standard full-text queries.
- **Query language:** Elasticsearch Query DSL (JSON-based).
- **Scalability:** Distributed architecture using nodes, shards, and replicas.
- **Additional capabilities:** Aggregations, geospatial search, vector search, and hybrid search.
- **Main advantage:** Efficient retrieval and analysis of large document collections.
- **Main trade-off:** More operational complexity than a traditional relational database for simple transactional workloads.

## Core Concepts

### Documents

Elasticsearch stores information as JSON documents.

A document represents an individual entity or record containing fields and their corresponding values.

Example:

```json
{
  "document_id": "DOC-001",
  "title": "Machine Learning in Healthcare",
  "content": "Machine learning models can support clinical decision-making.",
  "category": "research",
  "publication_year": 2024,
  "tags": ["machine learning", "healthcare", "AI"]
}
```

Documents can contain:
- Text
- Numbers
- Dates
- Boolean values
- Arrays
- Nested objects
- Geographical coordinates
- Vector embeddings

Unlike relational databases, Elasticsearch does not require a fixed table schema. However, mappings define how fields are interpreted and indexed.

### Indices

An index is a logical collection of documents.

It is conceptually similar to a table in a relational database, although its internal storage and querying mechanisms differ significantly.

Example:

```text
research_documents
│
├── DOC-001
├── DOC-002
├── DOC-003
└── DOC-004
```

An index defines:
- Document mappings
- Index settings
- Analysis configuration
- Number of primary shards
- Number of replica shards

Documents can be retrieved, inserted, updated, or deleted through the Elasticsearch REST API.

### Mappings

Mappings define how Elasticsearch stores and indexes document fields.

They specify:
- Field names
- Data types
- Indexing behavior
- Whether fields are analyzed
- Whether fields are stored as vectors

Example:

```json
{
  "mappings": {
    "properties": {
      "title": {
        "type": "text"
      },
      "category": {
        "type": "keyword"
      },
      "publication_year": {
        "type": "integer"
      },
      "published_at": {
        "type": "date"
      },
      "content": {
        "type": "text"
      }
    }
  }
}
```

Two particularly important field types are `text` and `keyword`.

| Field Type | Behavior | Typical Use |
|---|---|---|
| `text` | Analyzed and tokenized | Full-text search |
| `keyword` | Indexed as an exact value | Filtering, sorting, aggregations |
| `integer` | Numeric indexing | Numeric filters |
| `float` | Numeric indexing | Scores and measurements |
| `date` | Date-aware indexing | Time-based queries |
| `boolean` | Boolean values | Binary filters |
| `dense_vector` | Stores dense numerical vectors | Vector similarity search |
| `geo_point` | Geographic coordinates | Geospatial search |

A common pattern is to use multi-fields when the same field needs both full-text search and exact matching.

For example:

```json
{
  "title": {
    "type": "text",
    "fields": {
      "keyword": {
        "type": "keyword"
      }
    }
  }
}
```

This allows full-text searches on `title` and exact matching or sorting on `title.keyword`.

Mappings are important because incorrect field types can negatively affect search behavior and performance.

### Nodes and Clusters

Elasticsearch uses a distributed architecture.

A **node** is a running Elasticsearch instance. Multiple nodes can work together in a cluster.

A cluster distributes data and search operations across its nodes.

Typical node responsibilities include:

- Master-eligible nodes: Manage cluster-wide coordination and metadata.
- Data nodes: Store indexed data and execute search operations.
- Ingest nodes: Process documents through ingest pipelines.
- Coordinating nodes: Distribute requests and aggregate responses.

A node can fulfill multiple roles depending on the deployment configuration.

The distributed architecture allows Elasticsearch to scale horizontally by adding additional nodes.

## How Elasticsearch Works

### Inverted Index

The inverted index is the fundamental data structure behind Elasticsearch's full-text search capabilities.

Traditional document storage organizes information by document.

An inverted index instead organizes information by terms and records which documents contain each term.

Consider three documents:

| Document | Content |
|---|---|
| D1 | Machine learning improves healthcare |
| D2 | Machine learning enables automation |
| D3 | Healthcare data supports research |

An inverted index might look like this:

```text
Term           Documents
------------------------
machine        D1, D2
learning       D1, D2
improves       D1
healthcare     D1, D3
enables        D2
automation     D2
data           D3
supports       D3
research       D3
```

When searching for "machine learning", Elasticsearch does not need to scan every document individually.

Instead, it looks up the corresponding terms in the inverted index and retrieves documents containing them.

This makes full-text retrieval highly efficient.

### Text Analysis

Before text fields are indexed, Elasticsearch processes them using an analyzer.

An analyzer typically consists of three components:

1. Character filters: Modify the original text before tokenization.
2. Tokenizer: Splits text into individual tokens.
3. Token filters: Transform, remove, or modify tokens.

Example:

```text
Original text:
"The Quick Brown Foxes!"

        |
        v

Character Filters
        |
        v

Tokenizer
        |
        v

["The", "Quick", "Brown", "Foxes"]

        |
        v

Lowercase Filter
        |
        v

["the", "quick", "brown", "foxes"]
```

Additional token filters can:
- Remove stop words.
- Apply stemming.
- Normalize terms.
- Generate synonyms.
- Modify token positions.

For example, stemming may reduce related word forms to a common root.

The analyzer determines which terms are stored in the inverted index and therefore has a direct impact on search behavior.

### Relevance Scoring

Elasticsearch ranks search results according to their relevance to a query.

For standard full-text queries, the default similarity algorithm is BM25 (Best Matching 25).

BM25 estimates how relevant a document is to a search query based on factors such as:

- Term frequency (TF): How frequently a query term appears in a document.
- Inverse document frequency (IDF): How rare a term is across the document collection.
- Document length normalization: Adjusts for differences in document length.

A simplified conceptual formulation is:

\[
BM25(D,Q)=
\sum_{t \in Q}
IDF(t)
\cdot
\frac{f(t,D)(k_1+1)}
{f(t,D)+k_1\left(1-b+b\frac{|D|}{avgdl}\right)}
\]

Where:

- \(D\): Document
- \(Q\): Search query
- \(f(t,D)\): Frequency of term \(t\) in document \(D\)
- \(|D|\): Document length
- \(avgdl\): Average document length
- \(k_1,b\): Parameters controlling term-frequency saturation and length normalization

The resulting score is used to rank documents.

Higher scores generally indicate greater relevance, although scores should only be compared meaningfully within the context of the corresponding search setup.

## Query DSL

Elasticsearch provides a JSON-based query language called Query DSL.

It allows users to combine full-text searches, exact-match filters, numerical conditions, and more complex retrieval logic.

Queries are typically executed through the `_search` endpoint.

### Match Query

A `match` query performs full-text search on analyzed fields.

Example:

```json
{
  "query": {
    "match": {
      "content": "machine learning healthcare"
    }
  }
}
```

The search terms are analyzed using the analyzer associated with the field.

Documents matching the query are ranked according to their relevance scores.

### Term Query

A `term` query searches for an exact indexed value without analyzing the query text.

Example:

```json
{
  "query": {
    "term": {
      "category": "research"
    }
  }
}
```

Term queries are commonly used with `keyword`, numeric, and other non-analyzed fields.

Using a `term` query on an analyzed `text` field can produce unexpected results.

### Boolean Queries

Boolean queries combine multiple conditions.

The main clauses are:

| Clause | Behavior |
|---|---|
| `must` | Documents must match; contributes to relevance scoring |
| `should` | Matching documents receive a relevance boost |
| `filter` | Documents must match; does not contribute to relevance scoring |
| `must_not` | Documents matching the condition are excluded |

Example:

```json
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "content": "machine learning"
          }
        }
      ],
      "filter": [
        {
          "term": {
            "category": "research"
          }
        },
        {
          "range": {
            "publication_year": {
              "gte": 2020
            }
          }
        }
      ]
    }
  }
}
```

This query:
- Searches for documents related to machine learning.
- Restricts results to the research category.
- Only returns documents published from 2020 onward.

Filters are particularly useful for structured metadata because they can be evaluated without affecting relevance scores.

### Aggregations

Aggregations allow Elasticsearch to perform analytical calculations over indexed documents.

They are similar to SQL aggregation operations such as `GROUP BY`, `COUNT`, and `AVG`.

Common aggregation types:

| Aggregation | Purpose |
|---|---|
| `terms` | Group documents by field values |
| `avg` | Calculate the average |
| `sum` | Calculate the sum |
| `min` / `max` | Find minimum and maximum values |
| `date_histogram` | Group documents into time intervals |
| `range` | Group documents into numerical ranges |

Example:

```json
{
  "size": 0,
  "aggs": {
    "documents_per_category": {
      "terms": {
        "field": "category"
      }
    },
    "average_publication_year": {
      "avg": {
        "field": "publication_year"
      }
    }
  }
}
```

The query returns the number of documents per category and the average publication year.

Aggregations are useful for dashboards, exploratory data analysis, and search result faceting.

## Distributed Architecture

Elasticsearch distributes data across multiple shards to support scalability and fault tolerance.

### Shards

A shard is a self-contained Lucene index containing a subset of the documents belonging to an Elasticsearch index.

An index is divided into primary shards and may have additional replica shards.

**Primary Shards**

Primary shards hold the original partitioned data.

Every document belongs to exactly one primary shard.

The number of primary shards is defined when the index is created.

**Replica Shards**

Replica shards are copies of primary shards.

They provide:
- Fault tolerance
- High availability
- Additional search capacity

The number of replicas can be changed after index creation.

Example:

```text
Elasticsearch Cluster
│
├── Node 1
│   ├── Primary Shard 0
│   └── Replica Shard 1
│
├── Node 2
│   ├── Primary Shard 1
│   └── Replica Shard 0
│
└── Node 3
    └── Additional Cluster Workloads
```

When a node fails, Elasticsearch can promote an available replica to primary status if the cluster has a valid replica copy.

### Near Real-Time Search

Elasticsearch is a near real-time search engine.

Documents are not necessarily searchable immediately after indexing.

A refresh operation makes newly indexed documents available for search by opening new Lucene segments.

By default, Elasticsearch periodically refreshes active indices.

This distinction is important for applications that require immediate read-after-write visibility.

For example, a document may be successfully indexed but not yet appear in a subsequent search request.

### Bulk Indexing

For large datasets, Elasticsearch provides the Bulk API.

Instead of sending individual requests for every document, multiple indexing operations can be combined into a single request.

This reduces network overhead and improves indexing throughput.

Bulk indexing is particularly useful for:
- ETL pipelines
- Document ingestion
- Log processing
- Large-scale data migrations

## Python Integration

Elasticsearch provides an official Python client.

Install it using:

```bash
pip install elasticsearch
```

### Connecting to Elasticsearch

```python
from elasticsearch import Elasticsearch

es = Elasticsearch(
    "http://localhost:9200"
)

print(es.info())
```

For production deployments, configure authentication and TLS rather than exposing an unsecured HTTP endpoint.

### Creating an Index

```python
es.indices.create(
    index="research_documents",
    mappings={
        "properties": {
            "title": {"type": "text"},
            "content": {"type": "text"},
            "category": {"type": "keyword"},
            "publication_year": {"type": "integer"}
        }
    }
)
```

### Indexing Documents

```python
document = {
    "title": "Machine Learning in Healthcare",
    "content": "Machine learning models support clinical decision-making.",
    "category": "research",
    "publication_year": 2024
}

es.index(
    index="research_documents",
    id="DOC-001",
    document=document
)
```

### Searching Documents

```python
response = es.search(
    index="research_documents",
    query={
        "match": {
            "content": "machine learning healthcare"
        }
    }
)

for hit in response["hits"]["hits"]:
    print(
        hit["_source"]["title"],
        hit["_score"]
    )
```

The response contains the matching documents, their relevance scores, and the original indexed fields.

### Updating and Deleting Documents

```python
# Update a document
es.update(
    index="research_documents",
    id="DOC-001",
    doc={
        "category": "medical research"
    }
)

# Delete a document
es.delete(
    index="research_documents",
    id="DOC-001"
)
```

## Vector Search and Semantic Search

Traditional full-text search primarily matches terms and their statistical importance.

However, lexical search has limitations.

For example, a search for "car" might not retrieve a document containing only "automobile", even though both terms have similar meanings.

Semantic search addresses this limitation by representing text as numerical vectors called embeddings.

### Embeddings

An embedding model transforms text into a high-dimensional vector.

For example:

```text
"Machine learning in healthcare"
              |
              v
       Embedding Model
              |
              v
[0.12, -0.34, 0.87, ..., 0.21]
```

Texts with similar semantic meanings tend to have embeddings that are close to each other in vector space.

Elasticsearch supports dense vector fields and similarity-based retrieval.

Example mapping:

```json
{
  "mappings": {
    "properties": {
      "content": {
        "type": "text"
      },
      "embedding": {
        "type": "dense_vector",
        "dims": 384,
        "index": true,
        "similarity": "cosine"
      }
    }
  }
}
```

The vector dimensions must match the embedding model's output dimensions.

### k-Nearest Neighbors (kNN)

Vector search commonly uses approximate nearest neighbor (ANN) algorithms to retrieve vectors that are similar to a query vector.

Instead of comparing every vector against every other vector, ANN methods use specialized indexing structures to reduce search costs.

Example:

```json
{
  "knn": {
    "field": "embedding",
    "query_vector": [0.12, -0.34, 0.87],
    "k": 5,
    "num_candidates": 100
  }
}
```

This retrieves the five nearest vectors from the indexed documents.

The example assumes that the vector dimension matches the configured field mapping.

Vector similarity can be based on:
- Cosine similarity
- Dot product
- Euclidean distance

The appropriate similarity metric depends on how the embedding model generates and normalizes its vectors.

## Hybrid Search

Hybrid search combines traditional lexical search with semantic vector search.

The goal is to benefit from both approaches.

**Lexical Search**

- Matches exact terms and related token patterns.
- Works well for identifiers, technical terminology, and specific phrases.
- Can use BM25 for relevance ranking.

**Semantic Search**

- Retrieves conceptually similar documents.
- Can find relevant content even when the wording differs.
- Depends on the quality of the embedding model.

A hybrid retrieval pipeline might look like this:

```text
             User Query
                  |
          +-------+-------+
          |               |
          v               v
      BM25 Search     Vector Search
          |               |
          v               v
      Lexical Results  Semantic Results
          |               |
          +-------+-------+
                  |
                  v
            Score Fusion
                  |
                  v
             Final Ranking
                  |
                  v
             Search Results
```

A common score fusion approach is Reciprocal Rank Fusion (RRF).

RRF combines rankings rather than directly comparing raw relevance scores.

Its formula is:

\[
RRF(d)=\sum_{i=1}^{n}
\frac{1}{k+rank_i(d)}
\]

Where:
- \(d\): Document
- \(n\): Number of ranking systems
- \(rank_i(d)\): Rank of document \(d\) in ranking system \(i\)
- \(k\): Constant used to reduce the influence of lower-ranked documents

RRF is useful because BM25 scores and vector similarity scores are not necessarily on comparable scales.

Elasticsearch supports hybrid retrieval through its search and retriever capabilities.

## Elasticsearch in RAG Systems

Retrieval-Augmented Generation (RAG) combines information retrieval with large language models.

Elasticsearch can serve as the retrieval layer in a RAG application.

A typical RAG pipeline:

```text
         Source Documents
                 |
                 v
          Document Parsing
                 |
                 v
             Chunking
                 |
                 v
       Embedding Generation
                 |
                 v
         Elasticsearch
          (Indexing)
                 |
                 v
           User Query
                 |
                 v
        Query Embedding
                 |
                 v
         Hybrid Retrieval
                 |
                 v
          Retrieved Chunks
                 |
                 v
          Context Assembly
                 |
                 v
                LLM
                 |
                 v
             Answer
```

Elasticsearch can store:
- Original document text
- Document metadata
- Chunk identifiers
- Embeddings
- Access control attributes
- Source references

This allows lexical, semantic, and metadata-based retrieval within the same search infrastructure.

### Metadata Filtering

Metadata filtering is particularly important for enterprise RAG applications.

For example, documents can be filtered by:
- Document type
- Publication date
- Department
- Customer or case identifier
- User permissions
- Legal domain

Example:

```json
{
  "query": {
    "bool": {
      "must": [
        {
          "match": {
            "content": "termination agreement"
          }
        }
      ],
      "filter": [
        {
          "term": {
            "document_type": "contract"
          }
        },
        {
          "term": {
            "department": "legal"
          }
        }
      ]
    }
  }
}
```

In production systems, access-control filtering must be enforced server-side and consistently applied to every retrieval path, including vector search and hybrid search.

### Elasticsearch as a Vector Database

Elasticsearch can also function as a vector database.

This means that a separate vector database is not necessarily required for RAG applications.

However, Elasticsearch offers more than vector storage:
- Full-text search
- Metadata filtering
- Aggregations
- Distributed storage
- Vector retrieval
- Hybrid search

This makes it particularly interesting when applications need both traditional information retrieval and semantic search.

## Elasticsearch vs. Other Databases

Elasticsearch is optimized for search and analytics rather than general-purpose transactional workloads.

| Technology | Primary Purpose | Main Strength |
|---|---|---|
| PostgreSQL | Relational database | Transactions and structured queries |
| MongoDB | Document database | Flexible document storage |
| Elasticsearch | Search and analytics engine | Full-text and hybrid search |
| OpenSearch | Distributed search and analytics | Open-source search ecosystem |
| FAISS | Vector similarity search library | Efficient vector retrieval |
| Qdrant | Vector database | Vector search and metadata filtering |
| Milvus | Vector database | Large-scale vector retrieval |

Elasticsearch should not automatically replace a relational database.

A common architecture uses PostgreSQL as the system of record and Elasticsearch as a dedicated search index.

This separates transactional data management from search-oriented workloads.

## Advantages and Disadvantages

### Advantages

- **Fast full-text search:** Inverted indexes enable efficient retrieval across large document collections.
- **Relevance ranking:** BM25 provides sophisticated default ranking for lexical queries.
- **Horizontal scalability:** Data and search workloads can be distributed across multiple nodes.
- **Flexible data model:** JSON documents support different data structures.
- **Rich query capabilities:** Query DSL supports complex searches, filters, and aggregations.
- **Hybrid search:** Combines lexical and semantic retrieval.
- **Analytics:** Aggregations support real-time data exploration.
- **Ecosystem:** Integrates with Kibana, Logstash, Beats, and numerous programming languages.

### Disadvantages

- **Operational complexity:** Distributed clusters require monitoring, capacity planning, and maintenance.
- **Resource consumption:** Indexing, storage, and vector search can require substantial memory and disk resources.
- **Near real-time consistency:** Newly indexed documents may not immediately be searchable.
- **Schema management:** Incorrect mappings can cause indexing and query problems.
- **Not optimized for transactions:** Elasticsearch is not a replacement for a relational database with strong transactional guarantees.
- **Data duplication:** Maintaining a separate search index can introduce synchronization and consistency challenges.
- **Query complexity:** Advanced search and ranking behavior can require substantial tuning.

## Best Practices

- Define explicit mappings for important fields instead of relying entirely on dynamic mapping.
- Use `text` for analyzed full-text search and `keyword` for exact matching and aggregations.
- Design analyzers according to the language and characteristics of the indexed content.
- Use bulk indexing for large ingestion workloads.
- Avoid unnecessary refresh operations during bulk indexing.
- Choose shard counts based on expected data volume and workload characteristics.
- Monitor shard sizes, cluster health, indexing throughput, and search latency.
- Use replicas to improve availability and search capacity.
- Use filters for structured conditions that should not influence relevance scoring.
- Evaluate BM25 and vector retrieval independently before combining them.
- Use RRF or another score fusion method when combining different retrieval systems.
- Apply authentication, authorization, and TLS in production deployments.
- Plan index lifecycle management and snapshots for long-term data retention.

## Common Mistakes

| Mistake | Why It Is a Problem |
|---|---|
| Using `term` queries on analyzed text fields | Exact matching may not behave as expected |
| Using `text` fields for exact filtering | Analyzed values can produce unexpected matches |
| Relying entirely on dynamic mappings | Incorrect field types may be created |
| Creating too many shards | Increases cluster overhead |
| Assuming indexing means immediate search visibility | Elasticsearch is near real-time |
| Comparing raw BM25 and cosine similarity scores directly | Different scoring systems may have incompatible scales |
| Treating Elasticsearch as a transactional database | It is optimized for search, not general-purpose transactions |
| Ignoring access-control filters in RAG | Can expose documents to unauthorized users |
| Using vector search without evaluating retrieval quality | Similarity does not guarantee relevance |

## Further Topics

- [Apache Lucene](https://lucene.apache.org/)
- [Elasticsearch Official Documentation](https://www.elastic.co/docs/products/elasticsearch)
- [Inverted Index](https://www.elastic.co/guide/en/elasticsearch/reference/current/inverted-index.html)
- [BM25 Similarity](https://www.elastic.co/guide/en/elasticsearch/reference/current/index-modules-similarity.html)
- [Elasticsearch Query DSL](https://www.elastic.co/docs/explore-analyze/query-filter/languages/querydsl)
- [Elasticsearch Aggregations](https://www.elastic.co/docs/explore-analyze/query-filter/aggregations)
- [Vector Search](https://www.elastic.co/docs/solutions/search/vector)
- [Hybrid Search](https://www.elastic.co/docs/solutions/search/hybrid-search)
- [Elasticsearch Python Client](https://www.elastic.co/guide/en/elasticsearch/client/python-api/current/index.html)

## Summary

Elasticsearch is a distributed search and analytics engine built on Apache Lucene. Its core functionality is based on inverted indexes, enabling efficient full-text retrieval and relevance ranking using algorithms such as BM25.

Beyond traditional search, Elasticsearch supports structured filtering, aggregations, distributed storage, vector search, and hybrid retrieval.

For Data Science and AI Engineering, Elasticsearch is particularly valuable as a search infrastructure for document retrieval, semantic search, and RAG applications.

Its main strength is combining traditional information retrieval and vector-based search within one distributed system. However, it should be used where search-oriented workloads justify its additional operational complexity, rather than as a general replacement for transactional databases.