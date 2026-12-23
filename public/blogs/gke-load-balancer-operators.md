---
title: "Wiring Up Multi-Cluster GKE: Placement, Operators, Service Discovery, and VPC Peering"
date: "2025-06-24"
description: "How four separate components handled multi-cluster GKE placement, cloud load balancers, hybrid Kubernetes/EC2 service discovery, and CIDR allocation without overlapping responsibilities."
author: "Pranav Nedungadi"
tags: ["Go", "Kubernetes", "GKE", "Networking", "Architecture"]
---

# Wiring Up Multi-Cluster GKE: Placement, Operators, Service Discovery, and VPC Peering

Getting a Deployment to `Available` in Kubernetes only tells you the pods started. If a caller on an EC2 instance needs to send traffic to that service in another cloud or VPC, four separate layers still have to line up: cluster placement, load balancer provisioning and routing, name resolution across Kubernetes and VMs, and non-overlapping VPC peering.

At Dream11, I worked across all four pieces: a Karmada-based deployment setup for multi-cluster GKE, two Go operators for load balancers and routing, a hybrid service-discovery system called Fabric, and a network API for CIDR allocation and cross-account peering on AWS and GCP. Keeping those four boundaries clean ended up mattering more than any single controller.

```mermaid
flowchart TD
    D[Workload + PropagationPolicy] --> K[Karmada]
    K --> A[GKE cluster A]
    K --> B[GKE cluster B]
    A --> L[LB operator]
    B --> L
    L --> R[Routing operator]
    R --> E[Serving endpoints]
    E --> F[Fabric discovery]
    V[EC2 ASG instances] --> F
    F --> C[Cluster and VM callers]
    N[CIDR ledger + VPC peering] -. network path .-> C
    N -. network path .-> E
```

## Cluster placement with Karmada

Before Karmada, deploying to multiple GKE clusters meant running `kubectl apply` against each cluster in CI. That drifted quickly: a hotfix would land on one cluster, someone would patch the other by hand, and losing a cluster still required a human to scale up replicas elsewhere.

Moving to Karmada let teams declare a workload once and pair it with a `PropagationPolicy` that picked eligible clusters and replica weights. Cluster-specific differences (ingress hostnames, node pools, regional secrets) went into an `OverridePolicy`. Anything that varied per cluster without an override eventually got hand-edited and overwritten on the next sync.

One thing we had to be explicit about was what "failover" actually responded to. Karmada watches cluster health from the API server and node status. It knows when a cluster control plane goes unreachable or nodes drop out, not when an application starts returning 500s. Treating both as the same failure mode leads to false expectations during incidents, so we documented the exact signal each layer reacted to.

Placement also stops at scheduling pods. Once a workload lands in cluster A and cluster B, each cluster still needs cloud load balancers and routing entries before any external client can talk to it.

## Splitting load balancers and routing into two Go operators

We built two separate Go operators instead of one big networking controller: one reconciled cloud load balancers, and the other reconciled routing configuration.

Keeping them separate avoided shared-state races. When two control loops write to the same routing object, one reconciler can overwrite changes the other just applied. With one owner per resource, each operator computed desired state from current cluster inputs, checked whether cloud state already matched, and only called the cloud API when there was a real diff. Receiving a Kubernetes watch event did not automatically trigger a cloud write.

We batched related routing updates to stay under GCP API quotas, while making sure the full desired route table could be reconstructed from Kubernetes resources after an operator restart. Any pending update that lived only in an in-memory queue would disappear if the pod restarted mid-rollout.

Retry behavior also had to be designed in one place. Combining client-go workqueue requeues with automatic retries inside the cloud SDK multiplied request volume right when the API started throttling. Bounding in-flight writes and owning retries at a single layer kept rollouts from amplifying rate limits.

## Fabric: one name for Kubernetes and EC2

Part of the fleet ran on GKE and part stayed on EC2. In-cluster DNS (`*.svc.cluster.local`) does not know about EC2 instances, and VMs do not run kube-proxy. We built Fabric in Go so callers could look up a service by a short logical name without knowing where it ran.

Fabric maintained a single `(name, backends, health)` view built from two watchers:

- On Kubernetes, it watched `EndpointSlice` objects.
- On EC2, it watched Auto Scaling group instance states filtered by an explicit Fabric tag. Instances without that tag were ignored so unrelated VMs in the same VPC could never accidentally register under a service name.

Each backend entry carried its `IP:port` along with its source (`k8s` or `ec2`), which made debugging bad endpoints much faster. Because cloud instance state frequently reports "running" while the process inside is dead, Fabric actively probed ports before serving them.

Callers could query Fabric over DNS for standard clients or over an HTTP API if they wanted the full backend list for client-side selection. DNS TTLs stayed short so a dead VM did not stay cached in callers for minutes.

Fabric only resolves names to addresses; it cannot make an unroutable address reachable. Publishing an internal `ClusterIP` to an EC2 caller just shifts the error from DNS resolution to a TCP timeout. Every address Fabric served had to sit on a network path that callers could actually reach.

## CIDR allocation and cross-account peering

Teams spinning up services in new AWS or GCP accounts needed a VPC peered back to the rest of the network without colliding with existing routes. Previously that ran through tickets, where people routinely requested `10.0.0.0/16` because they could not see what was already taken.

The network API automated the full sequence: reserve a CIDR block, create the VPC, peer it, and install the routes. Calling the AWS and GCP SDKs was straightforward; the real piece of state was the CIDR ledger.

Every allocation per region and account went through a single locked ledger rather than scanning live cloud VPCs, since cloud APIs lag behind in-flight provisioning and miss reserved blocks. New requests defaulted to `/24`, requiring justification for larger blocks like `/22`, because IPv4 space ran out faster than anything else.

We also made releases conservative. A prefix was only returned to the pool once the VPC and all routes pointing at it were verified gone, because handing an in-use range to another team breaks live traffic.

AWS and GCP model VPC peering differently, so the API exposed a single `peer(src, dst)` call backed by cloud-specific adapters. Overlap checks rejected conflicts outright, route propagation was explicit rather than assumed, and the API returned the actual allocated CIDR since it could differ from a caller's suggestion. Tracking reservation, provisioning, and route propagation as distinct states also meant partial failures left clear state to clean up or resume.

## Separate status per boundary

Across all four systems, collapsing status into a single "deployed" flag hid where things broke. Keeping placement, load balancer provisioning, routing, and service discovery as separate checkable states meant an operator could immediately tell a healthy workload missing a route apart from a missing workload behind a working load balancer. It also kept recovery localized: rebuilding routes did not require redeploying pods, and rotating an EC2 instance did not require updating callers.
