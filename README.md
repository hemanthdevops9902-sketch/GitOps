# GitOps
===============================================
It is a automated tool for deploying infra and applications.
it is single source of truth

Principles of GitOps
1. # Declarative
   we can define the configuration i.e, how it is installed like that
   a) Declarative:
      we write like this i need k8 cluster of 2 worker node and application of 3 pods like this
   b) Imperative
      but in this we need to mention how to install and steps also

2. # Version Controlled

Your Kubernetes YAML, Helm charts, configuration, etc. are stored in Git.

Example:

Git Repository
│
├── deployment.yaml
├── service.yaml
├── values.yaml
└── Chart.yaml

You get:

History
Who changed it
What changed
Ability to roll back

3. # Continuously Reconciled
    if i change in infra file that i need 3 worker node insted of 2 or in pods in 3 instead of 2 ot should automatically change in cluster

4. # Pulled Automatically
    we are using ArgoCD for deployment
   it will continuously monitor git hub repo if it changed then automatically it will reflect in cluster
