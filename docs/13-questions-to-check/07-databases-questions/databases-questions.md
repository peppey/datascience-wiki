# Databases

## SQL Databases

### SQL Joins

#### Question 1

How do `INNER JOIN` and `LEFT JOIN` differ in which unmatched rows they preserve, and when would preserving all rows from the left table matter?

---

#### Question 2

What additional unmatched rows does a `FULL OUTER JOIN` preserve compared with an inner join?

---

#### Question 3

How does a `RIGHT JOIN` differ from a `LEFT JOIN` in which table's unmatched rows it preserves?

---

### Relational Model

#### Question 1

How do primary and foreign keys work together to identify records and enforce referential integrity between tables?

---

#### Question 2

Why is a junction table with a composite key a common way to represent a many-to-many relationship?

---

#### Question 3

How can normalization reduce redundancy and update anomalies, and why might a normalized design require more joins?

---

### SQL Window Functions

#### Question 1

How do window functions preserve individual rows while adding group-level calculations, unlike an aggregate query using `GROUP BY`?

---

#### Question 2

How do `ROW_NUMBER()`, `RANK()`, and `DENSE_RANK()` behave differently when ordering values are tied?

---

#### Question 3

How do `PARTITION BY`, ordering, and an explicit window frame affect a running or moving calculation, and why might a CTE be needed to filter its result?

## NoSQL Databases

### MongoDB

#### Question 1

How should access patterns and update requirements guide the choice between embedding related data and referencing another document?

---

#### Question 2

How does the order of aggregation-pipeline stages affect the documents that later stages group or transform?

---

#### Question 3

What performance and write costs accompany MongoDB indexes, and how can query plans help decide whether an index is useful?

## Vector Databases

### Vector Databases

#### Question 1

What responsibilities belong to the embedding model and what responsibilities belong to the vector database in a similarity-search workflow?

---

#### Question 2

How should the embedding model's properties guide the choice among cosine similarity, dot product, and Euclidean distance?

---

#### Question 3

How can metadata filters improve retrieval boundaries, and why must access restrictions be enforced by the backend rather than trusted from a user-supplied filter?

## Search Engines

### Elasticsearch

#### Question 1

How do Elasticsearch's `text` and `keyword` field mappings differ, and why can using a `term` query on analyzed text produce unexpected results?

---

#### Question 2

How do analysis and BM25 scoring affect full-text search, and how do boolean `filter` clauses differ from scoring query clauses?

---

#### Question 3

What roles do primary and replica shards play in a distributed index, and why might an indexed document not appear immediately in search results?

---

#### Question 4

Why might an application use Elasticsearch as a dedicated search index alongside a relational system of record instead of treating it as a transactional database?

## Data Warehouses

### Snowflake

#### Question 1

How does separating storage, compute, and cloud services allow Snowflake warehouses to serve different workloads against shared data?

---

#### Question 2

How does micro-partition metadata support partition pruning, and how can pruning reduce data scanned by a query?

---

#### Question 3

What operational and cost trade-offs should be considered when sizing or separating virtual warehouses for concurrent workloads?

