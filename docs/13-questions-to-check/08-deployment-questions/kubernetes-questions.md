# Kubernetes

## Article: docs/08-deployment/03-kubernetes/foundations.md

### Question 1

What responsibilities do the Kubernetes control plane, API server, etcd, scheduler, and controllers have in maintaining a cluster?

### Question 2

How do worker nodes, kubelet, Pods, and container runtimes cooperate to run application workloads?

### Question 3

What do Deployments, ReplicaSets, Services, Labels, and Selectors contribute to a typical Kubernetes application architecture?

### Question 4

How do desired state and reconciliation let Kubernetes recover or maintain resources when their live state changes?

---

## Article: docs/08-deployment/03-kubernetes/pods.md

### Question 5

What is a Pod, and why is it the Kubernetes unit of scheduling rather than a container alone?

### Question 6

How do Pod networking, shared storage, ports, and multi-container layouts differ from those of a standalone container?

### Question 7

What are init containers and sidecars, and how do they support or extend a primary application container?

### Question 8

How do liveness, readiness, and startup probes affect Pod lifecycle decisions and traffic routing?

---

## Article: docs/08-deployment/03-kubernetes/deployments.md

### Question 9

How do replicas, Pod templates, labels, and selectors define a Deployment?

### Question 10

How do rolling-update settings such as maxSurge and maxUnavailable control availability during a rollout?

### Question 11

How does a Deployment interact with ReplicaSets and Services?

### Question 12

What do Progressing, Available, and Failed or Degraded Deployment statuses indicate?

---

## Article: docs/08-deployment/03-kubernetes/manifest.md

### Question 13

What is the purpose of apiVersion, kind, metadata, and spec in a Kubernetes manifest?

### Question 14

How does declarative configuration differ from imperative kubectl commands when managing Kubernetes resources?

### Question 15

How can labels and namespaces organize and isolate resources across manifests?

### Question 16

What are the trade-offs between plain manifests, Helm charts, and GitOps workflows?

---

## Article: docs/08-deployment/03-kubernetes/namespaces.md

### Question 17

What does a Namespace isolate logically, and how does it differ from a separate Kubernetes cluster?

### Question 18

How are Namespaces useful for separating development, staging, and production workloads?

### Question 19

How do fully qualified Service names allow communication across Namespaces?

### Question 20

How can RBAC, ResourceQuotas, and NetworkPolicies be applied through Namespaces?

---

## Article: docs/08-deployment/03-kubernetes/configmaps.md

### Question 21

What is a ConfigMap, and what kinds of application configuration should it store?

### Question 22

How can a ConfigMap be consumed as environment variables, a complete environment source, or mounted files?

### Question 23

How does a ConfigMap differ from a Secret and from configuration bundled in a container image?

### Question 24

What operational considerations arise when a ConfigMap is updated after a Deployment is already running?

---

## Article: docs/08-deployment/03-kubernetes/secrets.md

### Question 25

What is a Kubernetes Secret, and why should sensitive values be stored separately from a container image?

### Question 26

How can Secrets be supplied to containers through environment variables or mounted files?

### Question 27

What differences exist between data and stringData, and what encoding is required for Secret data?

### Question 28

How do Secret types and lifecycle practices affect security and configuration management?

---

## Article: docs/08-deployment/03-kubernetes/ingress.md

### Question 29

What are the roles of an Ingress resource and an Ingress controller?

### Question 30

How do host-based and path-based routing rules direct external traffic?

### Question 31

How does Ingress use Services and TLS certificates to expose an application securely?

### Question 32

How does Ingress differ from a Service and a LoadBalancer when exposing workloads?

---

## Article: docs/08-deployment/03-kubernetes/jobs.md

### Question 33

How does a Kubernetes Job differ from a Deployment in workload purpose and completion behavior?

### Question 34

What are completions, parallelism, and backoffLimit in a Job?

### Question 35

How do Never and OnFailure restart policies affect retries and Pod lifecycle?

### Question 36

How should a Job interact with a Pod, and how do Jobs differ from CronJobs?

---

## Article: docs/08-deployment/03-kubernetes/stateful-sets.md

### Question 37

How does a StatefulSet differ from a Deployment for stateful workloads?

### Question 38

What stable Pod identity and persistent-storage behavior does a StatefulSet provide?

### Question 39

Why are headless Services and ordered operations important to StatefulSets?

### Question 40

When should StatefulSets be used for databases or other stateful applications?

---

## Article: docs/08-deployment/03-kubernetes/helm-charts.md

### Question 41

What is a Helm chart, and how do Chart.yaml and values.yaml describe and configure it?

### Question 42

How do Helm templates, template expressions, conditionals, loops, and helper templates render Kubernetes manifests?

### Question 43

How do value overrides and environment-specific values files control development and production deployments?

### Question 44

What is the Helm release lifecycle, and how do install, upgrade, rollback, and repositories work?

### Question 45

How do chart dependencies and GitOps practices change the use of Helm in Kubernetes?

---

## Article: docs/08-deployment/03-kubernetes/inference-services.md

### Question 46

What is a KServe InferenceService, and what does its predictor component represent?

### Question 47

How are model storage and an inference endpoint connected to an InferenceService?

### Question 48

What role can a transformer perform before or after model prediction?

### Question 49

How does an InferenceService relate to a Kubernetes Deployment and to its status information?

---

## Article: docs/08-deployment/03-kubernetes/kserve.md

### Question 50

What is KServe, and how does it build model-serving capabilities on Kubernetes?

### Question 51

How do Predictor, Transformer, and Explainer components divide responsibilities in KServe?

### Question 52

How do serverless and standard KServe deployments differ in scaling and infrastructure behavior?

### Question 53

How does a KServe request flow through an InferenceService, and how does KServe integrate with OpenShift?
