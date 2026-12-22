---
sidebar_position: 2
title: Private Data Plane Management Models
description: Compare the shared responsibility options for provisioning and operating a private data plane, from fully Choreo Cloud-managed to fully customer-managed.
keywords: [choreo integrator, choreo cloud, private data plane, pdp, management models, raci]
slug: /deploy-and-run/private-data-plane/management-models
---

# Private Data Plane Management Models

Choreo Cloud manages the full integration lifecycle from development through deployment. The data plane is the runtime where your integrations actually run. With a private data plane, you own that environment, so you can choose how much of its infrastructure and platform management you want to own as well.

Choreo Cloud offers three management models, ranging from fully Choreo Cloud-managed to fully customer-managed. Each model sets a shared responsibility boundary across infrastructure provisioning, Kubernetes management, platform component operations, and security monitoring, using a RACI breakdown (**R**esponsible, **A**ccountable, **C**onsulted, **I**nformed) for each task.

## Choreo Cloud-managed, Choreo Cloud subscription

Choreo Cloud owns the cloud subscription and manages all infrastructure and platform components. You only create and manage your integrations. This model is supported on Azure, AWS, and Google Cloud.

| Task | Task description | Responsible | Accountable | Consulted | Informed |
|---|---|---|---|---|---|
| Subscription prerequisites | Create subscriptions, check quota and service limits, run the compatibility prerequisite script | Choreo Cloud | Choreo Cloud | Customer (if required) | Customer (if required) |
| Remote access for installation | Provide owner access | Choreo Cloud | Choreo Cloud | Choreo Cloud | Choreo Cloud |
| Network management | Obtain customer backend CIDR for VPN/peering, check end-to-end connectivity | Choreo Cloud/Customer | Choreo Cloud/Customer | Customer | Customer |
| Firewall rules and access control | Set up firewall and required rules depending on the security tier | Choreo Cloud | Choreo Cloud | Customer | Customer |
| Infrastructure provisioning | Provision bastion and Kubernetes clusters | Choreo Cloud | Choreo Cloud | — | Customer (if required) |
| Kubernetes cluster management | Manage Kubernetes versions, increase node pool size | Choreo Cloud | Choreo Cloud | Customer | Customer |
| Infrastructure monitoring | Set up alerts | Choreo Cloud | Choreo Cloud | — | Customer (if required) |
| DNS management for platform system | Manage DNS infrastructure and SSL certificates for platform system components | Choreo Cloud/Customer | Choreo Cloud/Customer | Customer | Customer |
| Platform system components deployment | Set up PDP agents via Helm | Choreo Cloud | Choreo Cloud | — | — |
| Platform system components management | Upgrade, patch, and debug versions | Choreo Cloud | Choreo Cloud | — | Customer (if required) |
| Platform system components monitoring | Set up continuous 24x7 monitoring and provide monthly uptime reports | Choreo Cloud | Choreo Cloud | — | Customer |
| Platform system security monitoring | Basic tier: CSPM, security patches, supply chain security, security incident management. Standard/premium tier: adds runtime security alerts, SIEM alerts, compliance adherence | Choreo Cloud/Customer | Choreo Cloud/Customer | Choreo Cloud/Customer | Choreo Cloud/Customer |
| Integration creation and deployment | — | Customer | Customer | Customer | Customer |
| Integration management | — | Customer | Customer | Customer | Customer |
| Integration monitoring | — | Customer | Customer | Customer | Customer |
| Integration logs | — | Customer | Customer | Customer | Customer |

## Choreo Cloud-managed, customer subscription

You own the cloud subscription, but Choreo Cloud still manages infrastructure provisioning and all platform operations. You provide access to the subscription and own the integrations that run on it.

| Task | Task description | Responsible | Accountable | Consulted | Informed |
|---|---|---|---|---|---|
| Subscription prerequisites | Create subscriptions, check quota and service limits, run the compatibility prerequisite script | Customer | Customer | Choreo Cloud | — |
| Remote access for installation | Provide access | Customer | Customer | Choreo Cloud | Choreo Cloud |
| Network management | Obtain customer backend CIDR for VPN/peering, check end-to-end connectivity | Choreo Cloud/Customer | Choreo Cloud/Customer | Customer | Customer |
| Firewall rules and access control | Set up firewall and required rules depending on the security tier | Choreo Cloud/Customer | Choreo Cloud/Customer | Customer | Customer |
| Infrastructure provisioning | Provision bastion and Kubernetes clusters | Choreo Cloud | Choreo Cloud | Customer | Customer |
| Kubernetes cluster management | Manage Kubernetes versions, increase node pool size | Choreo Cloud | Choreo Cloud | Customer | Customer |
| Infrastructure monitoring | Set up alerts | Choreo Cloud | Choreo Cloud | — | Customer (if required) |
| DNS management for platform system | Manage DNS infrastructure and SSL certificates for platform system components | Choreo Cloud/Customer | Choreo Cloud/Customer | Customer | Customer |
| Platform system components deployment | Set up PDP agents via Helm | Choreo Cloud | Choreo Cloud | Customer | — |
| Platform system components management | Upgrade, patch, and debug versions | Choreo Cloud | Choreo Cloud | — | Customer (if required) |
| Platform system components monitoring | Set up continuous 24x7 monitoring and provide monthly uptime reports | Choreo Cloud | Choreo Cloud | — | Customer |
| Platform system security monitoring | Basic tier: CSPM, security patches, supply chain security, security incident management. Standard/premium tier: adds runtime security alerts, SIEM alerts, compliance adherence | Choreo Cloud/Customer | Choreo Cloud/Customer | Choreo Cloud/Customer | Choreo Cloud/Customer |
| Integration creation and deployment | — | Customer | Customer | Customer | Customer |
| Integration management | — | Customer | Customer | Customer | Customer |
| Integration monitoring | — | Customer | Customer | Customer | Customer |
| Integration logs | — | Customer | Customer | Customer | Customer |

## Customer self-managed

You own the subscription and manage all infrastructure and platform operations yourself. Choreo Cloud supplies the installation script, Helm charts, and ongoing updates, and is available for consultation. This model gives you the most control.

| Task | Task description | Responsible | Accountable | Consulted | Informed |
|---|---|---|---|---|---|
| Subscription prerequisites | Create subscriptions, check quota and service limits, run the compatibility prerequisite script | Customer | Customer | Choreo Cloud | Choreo Cloud |
| Remote access for installation | Provide owner access | Customer | Customer | Choreo Cloud | — |
| Network management | Obtain customer backend CIDR for VPN/peering, check end-to-end connectivity | Customer | Customer | Choreo Cloud | Choreo Cloud |
| Firewall rules and access control | Set up firewall and required rules depending on the security tier | Customer | Customer | Choreo Cloud | Choreo Cloud |
| Infrastructure provisioning | Provision bastion and Kubernetes clusters | Customer | Customer | Choreo Cloud | Choreo Cloud (if required) |
| Kubernetes cluster management | Manage Kubernetes versions, increase node pool size | Customer | Customer | Choreo Cloud | Choreo Cloud (if required) |
| Infrastructure monitoring | Set up alerts | Customer | Customer | Choreo Cloud | — |
| DNS management for platform system | Manage DNS infrastructure and SSL certificates for platform system components | Customer | Customer | Choreo Cloud | — |
| Platform system components deployment | Set up PDP agents via Helm | Customer | Customer | Choreo Cloud | — |
| Platform system components management | Upgrade, patch, and debug versions | Customer | Customer | Choreo Cloud | — |
| Platform system components monitoring | Set up continuous 24x7 monitoring and provide monthly uptime reports | Customer | Customer | Choreo Cloud | — |
| Platform system security monitoring | Basic tier: CSPM, security patches, supply chain security, security incident management. Standard/premium tier: adds runtime security alerts, SIEM alerts, compliance adherence | Choreo Cloud/Customer | Choreo Cloud/Customer | Choreo Cloud/Customer | Choreo Cloud/Customer |
| Integration creation and deployment | — | Customer | Customer | Customer | Customer |
| Integration management | — | Customer | Customer | Customer | Customer |
| Integration monitoring | — | Customer | Customer | Customer | Customer |
| Integration logs | — | Customer | Customer | Customer | Customer |

## What's next

- **[Private data plane security levels](security-levels.md)** — Compare the basic, standard, and premium security tiers.
