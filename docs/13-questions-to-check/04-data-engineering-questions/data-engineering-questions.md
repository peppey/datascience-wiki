# Data Engineering

## ELT

### Question 1

What does ELT mean, and how does its Extract-Load-Transform sequence differ from ETL?

---

### Question 2

Why can ELT retain raw data for auditing and repeated transformation?

---

### Question 3

What advantages do modern data warehouses or lakes provide for in-target transformations?

---

### Question 4

Which transformations can be performed efficiently inside the target system after raw data is loaded?

---

### Question 5

When might ELT be more suitable than ETL, and what constraints might favor ETL instead?

---

## Batch Processing

### Question 6

What is batch processing, and how does processing batches differ from one-record-at-a-time or streaming processing?

---

### Question 7

How do batch size, memory use, throughput, and processing overhead trade off?

---

### Question 8

How can failure isolation, retries, logging, and batch identifiers make a batch pipeline reproducible?

---

### Question 9

What does idempotency mean in batch processing, and how can batch IDs or upserts enforce it?

---

### Question 10

How can independent batches be processed in parallel while controlling memory, database load, concurrency, and ordering?

---

### Question 11

When is batch processing preferable to streaming, and when is low-latency event processing more appropriate?

---

## Argo Workflows

### Question 12

What role does Argo Workflows play in orchestrating Kubernetes-native, multi-step jobs?

---

### Question 13

How do Workflow resources, templates, steps, DAG tasks, and Pods map to one another in Argo?

---

### Question 14

When should a workflow use sequential steps instead of a DAG?

---

### Question 15

How can workflows pass parameters and artifacts between tasks, and why is artifact storage useful?

---

### Question 16

What is a CronWorkflow, and what lifecycle or data tasks is it well suited to schedule?

---

### Question 17

How does Argo Workflows differ from a Kubernetes Job and from Argo CD?

---

## Mean Imputation

### Question 18

How does mean imputation replace missing values, and what assumptions does it make about the feature distribution?

---

### Question 19

Why can mean imputation reduce variance and distort correlations?

---

### Question 20

Why is mean imputation especially sensitive to outliers and skewed distributions?

---

### Question 21

When is mean imputation appropriate as a simple baseline, and when might another method be preferable?

---

## KNN Imputation

### Question 22

How does KNN imputation estimate a missing value using nearby observations?

---

### Question 23

How do the choice of distance metric and the value of k affect an imputation result?

---

### Question 24

Why is feature scaling important for KNN imputation, and what happens if features use different scales?

---

### Question 25

What advantages can KNN imputation offer over mean imputation when features are correlated?

---

### Question 26

Why can KNN imputation be computationally expensive for large datasets?

---

### Question 27

In which situations is KNN imputation appropriate, and in which situations might a simpler or model-based method be preferable?

---

