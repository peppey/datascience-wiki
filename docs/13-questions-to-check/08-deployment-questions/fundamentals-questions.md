# Deployment Fundamentals

### Question 1

What is the difference between **training a model** and **deploying a model**?

---

### Question 2

What does it mean to deploy a machine learning model to **production**?

---

### Question 3

What is the difference between **batch inference** and **online inference**?

---

### Question 4

When is **batch inference** preferable to online inference?

---

### Question 5

What is an **inference endpoint**?

---

### Question 6

What is the difference between a **model artifact** and a **serving application**?

---

### Question 7

Why does a deployed model need its **dependencies** to be packaged or otherwise available?

---

### Question 8

Why is **containerization** useful for deploying machine learning models?

---

### Question 9

What role does a **Docker image** play in model deployment?

---

### Question 10

What is the difference between a **Docker image** and a **running container**?

---

### Question 11

Why is it important to have a **reproducible inference environment**?

---

### Question 12

What are **environment variables**, and why are they commonly used in deployments?

---

### Question 13

What is the difference between **configuration** and **application code**?

---

### Question 14

What is a **health check**, and why is it important for a deployed service?

---

### Question 15

What is the difference between a **liveness probe** and a **readiness probe**?

---

### Question 16

What should happen when a model-serving application **crashes**?

---

### Question 17

Why are **logging and monitoring** important for deployed machine learning models?

---

### Question 18

What is the difference between **vertical scaling** and **horizontal scaling**?

---

### Question 19

What is **autoscaling**, and why can it be useful for model serving?

---

### Question 20

What is **inference latency**, and why does it matter?

---

### Question 21

What is **throughput**, and how does it differ from latency?

---

### Question 22

When is **CPU inference** sufficient, and when might **GPU inference** be beneficial?

---

### Question 23

Why can a model work locally but **fail after deployment**?

---

### Question 24

Why is **dependency management** particularly important in deployment environments?

---

### Question 25

Why should a deployed model have a clearly defined **input and output interface**?

---

### Question 26

What is **API versioning**, and why can it be important for model-serving APIs?

---

### Question 27

Why should **model versions** be tracked independently of the serving application?

---

### Question 28

What are **rolling deployments**, **blue-green deployments**, and **canary deployments**?

---

### Question 29

What is a **rollback**, and when should a deployment be rolled back?

---

### Question 30

What are the main differences between deploying a model **locally**, on a **virtual machine**, in a **container**, and in a **cloud/Kubernetes environment**?

---

## Article: docs/08-deployment/01-fundamentals/containerization.md

### Question 31

How do containers differ from virtual machines in terms of isolation and operating-system overhead?

### Question 32

What are container resource requests and limits, and how do they affect scheduling and runtime behavior?

### Question 33

How do liveness, readiness, and container lifecycle behavior help Kubernetes manage a container?

### Question 34

Why might a Pod contain multiple containers, and how do init containers differ from sidecar containers?

### Question 35

How does container filesystem behavior differ for application data, and what role do volumes or external storage play?

---

## Article: docs/08-deployment/01-fundamentals/deployment-repositories.md

### Question 36

What information belongs in an application repository versus a deployment repository?

### Question 37

How does a deployment repository represent environment-specific deployment configuration?

### Question 38

Why does the deployment repository commonly specify an exact container image version?

### Question 39

How can a deployment repository and Argo CD implement a GitOps workflow?

### Question 40

What responsibilities and audit benefits come from separating application source and deployment configuration?