# Architecture Overview

## Components

The architecture consists of the following major components running on AWS EKS (`us-east-2`):

1. **NetBird Server** (`netbirdio/netbird-server`): the combined control plane and relay
   - Management API (REST/gRPC)
   - Signal Service (gRPC/WebSocket)
   - Relay Service (WebSocket)
2. **STUN pod** (`netbirdio/relay`, STUN only): UDP 3478 behind an NLB, on its own DNS name
   when `stun.host` is set (see [README › STUN](../../README.md#stun-own-dns-name-nlb-udp-3478)).
3. **NetBird Dashboard** (`netbirdio/dashboard`): the web UI.
4. **PostgreSQL** (CloudNativePG): the datastore for NetBird configuration and state.

Image versions are pinned in `services/infra/core/netbird/dev/values.yaml`.

## State and Layer Separation

Each Terragrunt unit has its own state. The deployment order (see [DEPLOYMENT.md](../../DEPLOYMENT.md)) is:

```mermaid
flowchart TD
    subgraph TG["Terragrunt: infrastructure-live (AWS)"]
        VPC["vpc<br/>(VPC, subnets, routing)"]
        EKS["eks<br/>(cluster, node groups)"]
        IAM["global/iam/role<br/>(IRSA roles for ALB controller and ESO)"]
    end
    ACM["ACM certificate<br/>(imported or requested, Step 2)"]
    SM["Secrets Manager<br/>(NetBird keys, Step 5)"]
    subgraph Helm["Helm: services/infra/core"]
        PLAT["external-secrets, aws-alb-controller,<br/>cloudnative-pg"]
        NB["netbird<br/>(server, STUN pod, dashboard, Postgres cluster)"]
    end
    LIVE["Terragrunt: netbird-live<br/>(groups, policies, setup keys, routes via NetBird API)"]

    VPC --> EKS --> IAM --> PLAT --> NB --> LIVE
    ACM --> NB
    SM --> NB
```

## Production Evolution Path

This is a reference deployment at "POC" scale (1 replica, in-cluster PostgreSQL). Moving toward
production involves:
- Scaling `netbird-server` replicas.
- Migrating PostgreSQL to AWS RDS (updating the DSN secret only).
