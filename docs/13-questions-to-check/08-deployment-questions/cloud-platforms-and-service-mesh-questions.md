# Cloud Platforms and Service Mesh

## Article: docs/08-deployment/04-cloud-native/istio.md

### Question 1

What is a service mesh, and how do Istio's control and data planes separate configuration from traffic forwarding?

### Question 2

What role does an Istio sidecar proxy play in traffic management, security, and observability?

### Question 3

How do VirtualServices, Gateways, and DestinationRules partition routing, ingress, and endpoint policy?

### Question 4

How does Istio support retries, timeouts, mutual TLS, telemetry, and an mTLS or policy-based security model?

### Question 5

How does Istio complement Kubernetes networking, and what responsibilities remain with Kubernetes resources?

---

## Article: docs/08-deployment/04-cloud-native/gateways.md

### Question 6

What does an Istio Gateway configure, and how does it differ from a VirtualService?

### Question 7

How do gateway selectors, servers, hosts, and TLS termination determine which traffic a gateway accepts?

### Question 8

How do ingress gateways and egress gateways differ in their traffic direction and control purpose?

### Question 9

How can a Gateway and VirtualService work together with a Kubernetes Service to route requests?

### Question 10

How do Istio Gateway concepts relate to the Kubernetes Gateway API?

---

## Article: docs/08-deployment/04-cloud-native/virtual-service.md

### Question 11

What routing responsibilities does an Istio VirtualService express?

### Question 12

How do hosts, URI prefix or exact matches, regular expressions, and HTTP route rules interact?

### Question 13

How can traffic splitting and subsets support canary deployments or gradual traffic migration?

### Question 14

How can VirtualServices support header-based routing and A/B testing in a typical request flow?

### Question 15

How does a VirtualService differ from a Kubernetes Service and a DestinationRule?

---

## Article: docs/08-deployment/05-openshift/foundations.md

### Question 16

How does OpenShift extend Kubernetes with projects, an oc CLI, an image registry, and a web console?

### Question 17

What are Projects and Security Context Constraints, and how do they affect workload isolation and permissions?

### Question 18

How do OpenShift Routes and the OpenShift Router differ from Kubernetes Ingress resources?

### Question 19

How do Operators and Custom Resources change the deployment and management of complex platform capabilities?

### Question 20

How do OpenShift service accounts, RBAC, monitoring, secrets, ConfigMaps, and persistent storage support an application?

---

## Article: docs/08-deployment/05-openshift/openshift-ai.md

### Question 21

How does OpenShift AI use Kubernetes-native pipelines and a pipeline server to run machine-learning workflows?

### Question 22

What steps are involved in exposing a Kubeflow pipeline in OpenShift AI and registering a model?

### Question 23

How does the OpenShift AI model registry relate to pipeline runs and model artifacts?

### Question 24

How does OpenShift AI differ from standalone MLflow model tracking and registry use?

---

## Article: docs/08-deployment/06-cloud-platforms/02-gcp/foundations.md

### Question 25

How do GCP organizations, folders, projects, regions, and zones define resource hierarchy and location?

### Question 26

Why are APIs and services enablement, IAM, and billing relevant to a data-science workload?

### Question 27

How do gcloud named configurations and default project or region settings affect reproducible commands?

### Question 28

What authentication differences exist between a developer's interactive gcloud login and service or workload credentials?

### Question 29

How do GCP compute, storage, data, machine-learning, and container services map to a typical data-science architecture?

### Question 30

What aspects of security and operational responsibility remain shared between GCP and the customer?
