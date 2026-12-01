# Network & Traffic Flow

## Ingress Architecture

All HTTP/HTTPS and gRPC traffic flows through a single internet-facing AWS Application Load
Balancer (ALB) that terminates TLS with the ACM certificate. STUN (UDP) cannot use the ALB, so it
has its own Network Load Balancer (NLB).

```mermaid
flowchart TD
    Client["Browser / NetBird client"]
    DNS["Route53 / your DNS"]
    ALB["AWS ALB<br/>(ACM TLS :443)"]
    NLB["AWS NLB<br/>(UDP 3478)"]
    Dash["NetBird Dashboard<br/>(port 80)"]
    Server["NetBird Server<br/>(port 80: management, signal, relay)"]
    Stun["STUN pod<br/>(UDP 3478)"]

    Client --> DNS
    DNS -->|"netbird.your-domain"| ALB
    DNS -->|"stun.netbird.your-domain"| NLB
    ALB -->|"/ (catch-all)"| Dash
    ALB -->|"REST, WebSocket and gRPC paths"| Server
    NLB --> Stun
```

## ALB Routing Configuration

The three Ingresses share one ALB (`alb.ingress.kubernetes.io/group.name: netbird`). Every NetBird
path goes to the server Service on port 80; the combined server multiplexes management, signal
and relay on that port.

| Path prefix | Service | Target group protocol |
|---|---|---|
| `/relay` | server :80 | HTTP/1 + WebSocket upgrade |
| `/ws-proxy` | server :80 | HTTP/1 + WebSocket upgrade |
| `/api` | server :80 | HTTP/1 |
| `/oauth2` | server :80 | HTTP/1 |
| `/signalexchange.SignalExchange/` | server :80 | HTTP/2 (gRPC) |
| `/management.ManagementService/` | server :80 | HTTP/2 (gRPC) |
| `/management.ProxyService/` | server :80 | HTTP/2 (gRPC) |
| `/` (catch-all) | dashboard :80 | HTTP/1 |

**Note on gRPC:** the gRPC Ingress sets `backend-protocol-version: HTTP2`, not `GRPC`. With
`GRPC`, older controllers (v2.6) treat health-check success codes as gRPC status codes, and the ALB fails to
create. gRPC still runs over HTTP/2 on this target group.

## STUN (UDP) Architecture

The ALB does not support UDP, so STUN is served separately:
- **Port**: 3478/UDP
- **Exposure**: the `netbird-stun` Service (type `LoadBalancer`), an internet-facing NLB with IP
  targets, health-checked over HTTP on the pod's health port.
- **DNS**: with `stun.host` set (e.g. `stun.netbird.<domain>`, a CNAME to the NLB), peers are told
  `stun:<stun.host>:3478` and a dedicated STUN pod serves it. See
  [README › STUN](../../README.md#stun-own-dns-name-nlb-udp-3478).
