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

Flagger can run automated application analysis, testing, promotion and rollback for the following deployment strategies:

* Canary (progressive traffic shifting)

  - [Istio (opens new window)](https://docs.flagger.app/tutorials/istio-progressive-delivery), [Linkerd (opens new window)](https://docs.flagger.app/tutorials/linkerd-progressive-delivery), [App Mesh (opens new window)](https://docs.flagger.app/tutorials/appmesh-progressive-delivery), [Open Service Mesh (opens new window)](https://docs.flagger.app/tutorials/osm-progressive-delivery), [Kuma Service Mesh(opens new window)](https://docs.flagger.app/tutorials/kuma-progressive-delivery)
  - [Contour (opens new window)](https://docs.flagger.app/tutorials/contour-progressive-delivery), [Gloo (opens new window)](https://docs.flagger.app/tutorials/gloo-progressive-delivery), [NGINX (opens new window)](https://docs.flagger.app/tutorials/nginx-progressive-delivery), [Skipper (opens new window)](https://docs.flagger.app/tutorials/skipper-progressive-delivery), [Traefik(opens new window)](https://docs.flagger.app/tutorials/traefik-progressive-delivery)

* A/B Testing (HTTP headers and cookies traffic routing)

  - [Istio (opens new window)](https://docs.flagger.app/tutorials/istio-ab-testing), [App Mesh (opens new window)](https://docs.flagger.app/tutorials/appmesh-progressive-delivery#a-b-testing), [Contour (opens new window)](https://docs.flagger.app/tutorials/contour-progressive-delivery#a-b-testing), [NGINX(opens new window)](https://docs.flagger.app/tutorials/nginx-progressive-delivery#a-b-testing)

* Blue/Green (traffic switching and mirroring)

  - [Kubernetes CNI (opens new window)](https://docs.flagger.app/tutorials/kubernetes-blue-green), [Istio (opens new window)](https://docs.flagger.app/tutorials/istio-progressive-delivery#traffic-mirroring), Linkerd, App Mesh, OSM, Kuma, Contour, Gloo, NGINX, Skipper, Traefik

Flagger's application analysis can be extended with metric queries targeting Prometheus, Datadog, CloudWatch, New Relic, Graphite, Dynatrace, InfluxDB and Google Cloud Monitoring (Stackdriver).

Flagger can be configured to [send notifications (opens new window)](https://docs.flagger.app/usage/alerting)to Slack, Microsoft Teams, Discord and Rocket. It will post messages when a deployment has been initialised, when a new revision has been detected and if the canary analysis failed or succeeded.

[gitops](https://flagger.app/#gitops):

<img width="989" alt="image" src="https://user-images.githubusercontent.com/260126/206946846-ee36b585-fd78-4b3c-b69c-52d2fd55609f.png">
