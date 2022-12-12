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
## istio

We can use Istio's traffic management capabilities:

* [Virtual Service](https://istio.io/latest/docs/concepts/traffic-management/#virtual-services): Virtual Service describes how traffic flows to a set of destinations. Using Virtual Service you can configure how to route the requests to a service within the mesh. It contains a bunch of routing rules that are evaluated, and then a decision is made on where to route the incoming request (or even reject if no routes match).
* [Gateway](https://istio.io/latest/docs/concepts/traffic-management/#gateways): Gateways are used to manage your inbound and outbound traffic. They allow you to specify the virtual hosts and their associated ports that needs to be opened for allowing the traffic into the cluster.
* [Destination Rule](https://istio.io/latest/docs/reference/config/networking/destination-rule/): This is used to configure how a client in the mesh interacts with your service. It's used for configuring TLS settings of [your sidecar](https://istio.io/latest/docs/reference/config/networking/sidecar/), splitting your service into subsets, load balancing strategy for your clients etc.

## flagger
[flagger](https://flagger.app/) is a Progressive Delivery Operator for Kubernetes, which can control canary lifetime

<img width="989" alt="image" src="https://user-images.githubusercontent.com/260126/206946846-ee36b585-fd78-4b3c-b69c-52d2fd55609f.png">
