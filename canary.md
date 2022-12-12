# Overview

A canary deployment strategy means deploying new versions of an application next to stable, production versions.

## Canary release

A benefit of using canary releases is the ability to do capacity testing of the new version in a production environment with a safe rollback strategy if issues are found. By slowly ramping up the load, you can monitor and capture metrics about how the new version impacts the production environment.

## Steps

1. prepare canary version 
2. canary deployment start
3. start to switch traffic
4. continuously increase traffic
5. Promotion approve
6. rolling update primary
7. switch all traffics to primary
8. scale down canary

# Tools
* istio: a service mesh tool that can dispatch traffic
* flagger: Progressive Delivery Operator for Kubernetes, which can control canary lifetime

<img width="989" alt="image" src="https://user-images.githubusercontent.com/260126/206946846-ee36b585-fd78-4b3c-b69c-52d2fd55609f.png">
