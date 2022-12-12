# Overview

A canary deployment strategy means deploying new versions of an application next to stable, production versions.

## Canary release

A benefit of using canary releases is the ability to do capacity testing of the new version in a production environment with a safe rollback strategy if issues are found. By slowly ramping up the load, you can monitor and capture metrics about how the new version impacts the production environment.

# Tools
* istio: a service mesh tool that can dispatch traffic
* flagger: Progressive Delivery Operator for Kubernetes, which can control canary lifetime