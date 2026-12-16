---
sidebar_position: 0
sidebar_label: Requirements and Architecture
title: Private Data Plane
description: Run your integrations on customer-dedicated infrastructure in your own cloud account or on-premises, instead of the shared Choreo Cloud data plane.
keywords: [choreo integrator, choreo cloud, private data plane, pdp, data residency, dedicated infrastructure, persistent volumes]
slug: /deploy-and-run/private-data-plane
---

# Private Data Plane

By default, Choreo Cloud runs your integrations on the **cloud data plane**: shared, multi-tenant infrastructure operated by Choreo Labs. A **private data plane (PDP)** is infrastructure dedicated to your organization instead, while your organization continues to manage everything through the same Choreo Cloud control plane. See [Data planes](https://choreolabs.com/documentation/cloud-console/cloud/concepts/architecture/data-planes/) for how the control plane and data plane relate.

## When to use a private data plane

Consider a PDP if you need:

- Your builds and workloads to run in a specific cloud account or region
- Logs and other observability data to stay within your own infrastructure
- Dedicated capacity that isn't shared with other tenants

A PDP can run on **AWS, Azure, Google Cloud, or on-premises**, and connects to the Choreo Cloud control plane using outbound connections only, secured with TLS, so no inbound ports need to be opened to Choreo Cloud.

:::note
A PDP is still part of Choreo Cloud and is managed through the same control plane. Deploying an integration works the same way as on the cloud data plane. See [Deploy Your Integration](../deploy-to-wso2-cloud/deploy-to-wso2-cloud.md).
:::

The rest of this page covers the one-time infrastructure setup, which is a platform administrator task. Setting up a PDP provisions and registers a customer-dedicated private data plane on your chosen platform, covering networking, cluster bootstrap, outbound control-plane connectivity, data-plane registration, routing, upgrades, and operational onboarding.

## Infrastructure requirements

- An upstream-compatible Kubernetes cluster
- A container registry
- A key vault (secret store)
- A logging service or log storage

## System components

Setting up a PDP involves a Helm installation on your organization's Kubernetes infrastructure. The following components are installed:

- Cilium CNI and service mesh
- Choreo Cloud API gateways and related components
- Choreo Cloud PDP agent
- Observability and logging APIs, along with observability agents
- Flux controller

All components receive automatic updates through the Flux controller, which is connected to the Choreo Cloud Update Management System.

## Connectivity with the control plane

All traffic from the PDP to the control plane is outbound, so no inbound IP:Port needs to be opened. If your organization restricts outbound traffic, allow access to the public IP range of the Choreo Cloud control plane. All communication is secured with TLS.

| Data plane component | Endpoint | Direction | Protocol |
|---|---|---|---|
| PDP agent | Choreo Cloud control plane (mizzen server) | Outbound | WSS |
| PDP agent | Kubernetes API server | Outbound (cluster internal) | HTTPS, WS |
| APIM / local adaptor | Global adaptor | Outbound | HTTPS |
| APIM / local adaptor | Azure Service Bus (control plane) | Outbound | AMQP |
| APIM / enforcer | Event hub (control plane) | Outbound | AMQP |
| Secret resolver | Cloud secret store | Outbound (VPC internal) | HTTPS |
| Container registry | Container registry (public) | Inbound | HTTPS |
| Container registry | Container registry | Outbound (VPC internal) | HTTPS |
| Certificate manager | Azure DNS service | Outbound | HTTPS |
| Certificate manager | Let's Encrypt | Outbound | HTTPS |
| Flux source controller | GitHub | Outbound | HTTPS |
| Flux Helm controller | Choreo Integration Platform container registry | Outbound | HTTPS |

## Persistent storage

PDPs support persistent, writable storage for components that need it, including:

- **Storage-class selection** — choosing the underlying storage class available in your cloud account
- **Capacity** — sizing a persistent volume for the component using it
- **Access mode** — read-write-once or read-write-many, depending on the component
- **Mount paths** — where a volume is mounted inside the component
- **Volume lifecycle** — how a volume is created, retained, and cleaned up as the component it's attached to is deployed, redeployed, or removed

## Request a private data plane

Setting up a PDP is a one-time infrastructure provisioning task. To set up a private data plane, contact [Choreo Cloud support](https://choreolabs.com/documentation/cloud-console/cloud/reference/support/).

## What's next

- **[Private data plane management models](management-models.md)** — Understand the shared responsibility options for infrastructure and platform management.
- **[Private data plane security levels](security-levels.md)** — Compare the basic, standard, and premium security tiers.
