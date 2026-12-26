# MLOps

## Article: docs/09-mlops/01-ci-cd/github-actions.md

### Question 1

What is a GitHub Actions workflow, and how do events trigger it?

### Question 2

How do jobs separate units of execution in a workflow?

### Question 3

What role do steps and runners have in executing a workflow?

### Question 4

How do GitHub Actions events, jobs, and runners support a CI/CD pipeline for a machine-learning project?

---

## Article: docs/09-mlops/01-ci-cd/jenkins.md

### Question 5

What responsibilities do the Jenkins controller and agents have in distributed pipeline execution?

### Question 6

How do Jenkins jobs, pipelines, stages, steps, and workspaces organize a build?

### Question 7

How do manual, Git, and scheduled triggers initiate Jenkins work?

### Question 8

What happens during source checkout, build, testing, artifact collection, and build-status reporting in Jenkins?

### Question 9

How do declarative and scripted Jenkinsfiles, plugins, parallel execution, Docker, credentials, and environment variables affect a pipeline?

### Question 10

How does Jenkins support continuous integration, continuous delivery, and continuous deployment at different stages?

---

## Article: docs/09-mlops/01-ci-cd/sonarqube.md

### Question 11

What does SonarQube analyze, and how do code smells differ from security findings?

### Question 12

How does a SonarQube Scanner collect analysis data and send it to a SonarQube server?

### Question 13

What role does test coverage play in SonarQube reporting and quality gates?

### Question 14

How can a quality gate become a deployment decision in a CI/CD integration?

---

## Article: docs/09-mlops/02-experiment-tracking/mlflow.md

### Question 15

How do MLflow experiments, runs, parameters, and metrics organize machine-learning experiments?

### Question 16

What kinds of artifacts should be associated with an MLflow run?

### Question 17

How does model tracking differ from a general experiment run?

### Question 18

What role does the MLflow Model Registry play when a model moves toward deployment?

### Question 19

How can an MLflow Tracking Server and CI/CD system coordinate reproducible model registration or deployment?

---

## Article: docs/09-mlops/04-orchestration/argo-cd.md

### Question 20

What is GitOps in the context of Argo CD, and what is the desired-state repository?

### Question 21

How do desired state, live state, sync status, and health status differ?

### Question 22

What do automated sync, self-healing, pruning, and reconciliation do in Argo CD?

### Question 23

How does an Argo CD Application connect a Git repository or chart to a Kubernetes target?

### Question 24

How do Helm and Kustomize fit into an Argo CD deployment workflow?

---

## Article: docs/09-mlops/06-ml-pipelines/kubeflow-pipelines.md

### Question 25

What are pipelines, components, tasks, and pipeline runs in Kubeflow Pipelines?

### Question 26

How do pipeline parameters differ from artifacts, and how are they passed between tasks?

### Question 27

How does pipeline compilation turn a pipeline definition into an executable Kubernetes workflow?

### Question 28

How do caching and recurring runs affect experiment speed and workflow execution?

### Question 29

How does Kubeflow Pipelines execute tasks on Kubernetes and differ from Kubernetes itself or KServe?

---

## Article: docs/09-mlops/07-environments/deployment-stages.md

### Question 30

What is the purpose of development, QA or staging, pre-production, and production environments?

### Question 31

How does configuration or data access differ as a model moves through deployment stages?

### Question 32

What validation should occur in staging before a model reaches pre-production or production?

### Question 33

How should a promotion workflow and rollback plan handle a failed deployment in production?
