# NetBird on EKS

> **Step-by-step runbook:** Follow [DEPLOYMENT.md](DEPLOYMENT.md) for the complete end-to-end deployment, IdP SSO setup, verification, and teardown commands. Every environment-specific value uses a `REPLACE_ME_<NAME>` placeholder—run `scripts/placeholders.py init`, fill in the gitignored `*.local` overrides, and see [PLACEHOLDERS.md](PLACEHOLDERS.md).

This repository provisions AWS infrastructure (VPC, EKS, IAM/IRSA) with Terragrunt and deploys a self-hosted [NetBird](https://netbird.io) control plane on Amazon EKS via Helm, plus declarative NetBird mesh configuration with Terragrunt (`terragrunt/netbird-live`).

One combined server pod runs management, signal, and relay. A small STUN pod serves UDP 3478 on its own DNS name. A third pod serves the dashboard. Postgres is managed by CloudNativePG. Secrets are synced from AWS Secrets Manager via External Secrets. Public HTTPS is served by one Application Load Balancer (ALB), and STUN is exposed on a separate Network Load Balancer (NLB) on UDP 3478.

> **Scope:** This is a reference deployment: one NetBird server pod, one dashboard pod, and a single-instance Postgres. Only the `dev` Helm chart (`services/infra/core/netbird/dev`) exists today. Add replicas, Postgres HA, and backups before running production traffic on it.
>
> **Naming:** The AWS account folder is called `accounts/mlops` and the region folder `us-east-2`. Terragrunt derives remote-state keys from these paths, so renaming them on an existing deployment moves its state. Rename them for a new account or region before your first `apply`. If you rename `us-east-2`, also update the `../../../us-east-2` paths in `global/iam/role/terragrunt.hcl`.

## Repository Layout

| Path | What it is |
|---|---|
| [DEPLOYMENT.md](DEPLOYMENT.md) | End-to-end deployment, IdP SSO, verification, and teardown runbook |
| [PLACEHOLDERS.md](PLACEHOLDERS.md) | Reference for all `REPLACE_ME_*` placeholders and `*.local` overrides |
| [ARCHITECTURE.md](ARCHITECTURE.md) | High-level architecture principles and [docs/](docs/) links |
| `terragrunt/infrastructure-modules/`, `terragrunt/infrastructure-live/` | AWS infrastructure (VPC, EKS, IAM/IRSA, etc.) |
| `services/infra/core/` | Helm wrapper charts (`external-secrets`, `aws-alb-controller`, `cloudnative-pg`, `netbird`) |
| `netbird-terraform/modules/`, `terragrunt/netbird-live/` | Reusable Terraform modules and Terragrunt units for NetBird resources |
| `scripts/` | `placeholders.py` and helper scripts |

## Architecture

```mermaid
flowchart TD
    Client["Browser / NetBird Client"]
    ALB["Internet-facing ALB"]
    NLB["NLB (UDP 3478, stun.host, no certificate)"]
    Dash["NetBird Dashboard"]
    Server["NetBird Server (Management, Signal, Relay)"]
    Stun["STUN pod (netbirdio/relay, STUN only)"]
    PG["Postgres (CloudNativePG, database netbird)"]
    PVC["PVC (Embedded IdP, idp.db)"]

    Client -->|"HTTPS 443"| ALB
    Client -->|"UDP 3478"| NLB
    NLB -->|"UDP 3478"| Stun

    ALB -->|"/"| Dash
    ALB -->|"/api, /oauth2"| Server
    ALB -->|"/relay, /ws-proxy"| Server
    ALB -->|"gRPC paths (HTTP/2 target group)"| Server

    Server --> PG
    Server --> PVC
```

Users log in to NetBird. NetBird's own issuer stays `https://<domain>/oauth2`. Google, Keycloak, Entra, and the other providers in the dashboard list are login buttons behind that issuer. Do not point `oidc.authority` at Keycloak, and do not put an ALB `authenticate-oidc` rule in front of the Ingress. Clients, gRPC, the relay, and `/oauth2` call NetBird directly.

## Quick Start

1. **Populate local overrides** (never commit `*.local*` files):
   ```sh
   scripts/placeholders.py init    # creates every *.local.yaml / .envrc.local
   $EDITOR <files it lists>        # replace each REPLACE_ME_* with your value
   scripts/placeholders.py check   # exits non-zero until every placeholder has a value
   ```
   Helm installs pass `-f values.local.yaml`; Terragrunt merges `<name>.local.yaml` automatically. Supply runtime secrets only via environment variables (`NB_PAT`); see [CONTRIBUTING.md](CONTRIBUTING.md) for the toolchain and tests.
2. **Deploy, enable SSO, verify, and tear down:** Follow [DEPLOYMENT.md](DEPLOYMENT.md).

## Infrastructure & Chart Notes

### Tools

- AWS CLI, `kubectl`, `helm` 3, `terraform`, `terragrunt`
- `openssl`, `jq`, `python3`
- Access to the DNS host for your public domain (e.g., GoDaddy or Route53)

### Existing Cluster Requirements (if not using `terragrunt/infrastructure-live` VPC/EKS)

`terragrunt/infrastructure-live/accounts/mlops/` provisions the VPC, EKS cluster (`netbird`), and IRSA roles for you. If you deploy onto an existing EKS cluster instead:

- **Subnets:** Public subnets in at least two AZs need an IGW route and `kubernetes.io/role/elb=1` (keep any `kubernetes.io/cluster/netbird` tag). Do **not** put `elb=1` on private subnets; private subnets for internal load balancers use `kubernetes.io/role/internal-elb=1`.
- **IAM Roles:** `AWSLoadBalancerControllerRole` and `ESOControllerServiceAccountRole` must exist. The External Secrets role must be allowed to read `dev/netbird/keys` and `dev/netbird/postgresql`.
- **ALB Controller VPC:** `aws-load-balancer-controller.vpcId` must match the cluster VPC (`--aws-vpc-id` on the controller deployment args), or the controller will fail with `unable to resolve at least one subnet`.

### Key Helm Values (`services/infra/core/netbird/dev/values.yaml`)

| Field | What to set |
|---|---|
| `global.domain`, `global.protocol`, `global.publicPort` | Public HTTPS name (e.g. `netbird.<domain>`). Protocol `https`, port `443` |
| `secrets.awsSecretName`, `secrets.clusterSecretStoreName` | Secrets Manager name (`dev/netbird/keys`) and ClusterSecretStore (`aws-secretsmanager`) |
| `database.secretName`, `database.name` | Must stay `netbird-pg-app` and `netbird` unless CloudNativePG templates also change |
| `ingress.certificateArn` | ACM certificate ARN in the cluster region (e.g. `us-east-2`) |
| `idp.enabled` | `false` for initial install; set `true` after creating the first admin user and PAT |
| `idp.type` | One of `oidc`, `google`, `microsoft`, `entra`, `okta`, `zitadel`, `pocketid`, `authentik`, `keycloak`, `adfs`. Google and Microsoft leave `idp.issuer` empty; all others require HTTPS `idp.issuer` or Helm render fails |
| `oidc.authority` | Leave empty (`""` defaults to `https://<domain>/oauth2`) |
| `stun.host` | DNS name for STUN (e.g. `stun.netbird.<domain>`), a CNAME to the `netbird-stun` NLB. Empty keeps STUN in the server pod, where peers cannot reach it (see [STUN](#stun-own-dns-name-nlb-udp-3478)) |

Postgres for NetBird is created by `services/infra/core/cloudnative-pg/dev/templates/cluster.yaml` in the `netbird` namespace (1 instance, database `netbird`, owner `netbird`, password from `netbird-pg-app` synced from `dev/netbird/postgresql`).

### AWS Load Balancer Controller, Gateway API & HTTP/2 gRPC

- The wrapper chart `services/infra/core/aws-alb-controller/dev` vendors `aws-load-balancer-controller` `3.6.0` (controller `v3.6.0`), carries Gateway API `v1.6.3` standard CRDs in `crds/`, and the subchart carries `gateway.k8s.aws` CRDs.
- Apply the IAM policy in `terragrunt/infrastructure-live/accounts/mlops/global/iam/role/policy/AWSLoadBalancerController.json` (upstream `v3.6.0` `iam_policy.json`) before installing the chart.
- Helm installs `crds/` only once and never upgrades them. To upgrade Gateway API CRDs later:
  ```bash
  kubectl apply --server-side -f https://github.com/kubernetes-sigs/gateway-api/releases/download/<version>/standard-install.yaml
  ```
- **HTTP/2 vs `GRPC`:** The gRPC Ingress (`netbird-grpc`) uses `alb.ingress.kubernetes.io/backend-protocol-version: HTTP2` with an HTTP `200` health check on `/oauth2/.well-known/openid-configuration` port `80` (controller `v2.6` rejected `GRPC` with HTTP `200`).
- **ALB Target Groups & Health Checks:** All three Ingresses (`netbird-http`, `netbird-grpc`, `netbird-dashboard`) share one ALB (group name `netbird`). Healthy target groups are: dashboard on `/`, HTTP API on `/metrics` port `9090` (HTTP/1 only), and HTTP/2 gRPC on `/oauth2/.well-known/openid-configuration` port `80`.

### STUN: Own DNS Name (NLB UDP 3478)

`global.domain` is a CNAME to the **ALB**, which does not forward UDP, so STUN needs its own name. Set `stun.host` (e.g. `stun.netbird.<domain>`) and CNAME it to the `netbird-stun` NLB. With it set:

- The server config gets `stuns: [stun:<stun.host>:3478]`, so peers are told that name. NetBird's combined server turns off its built-in STUN whenever `stuns` is set, and it has no option to advertise another STUN host while keeping its own.
- A `netbird-stun` Deployment runs the NetBird relay image (`stun.image`, same version as the server) with `--enable-stun`. Its relay listener is bound to `127.0.0.1` and advertised only to itself, so `/health` passes and no peer is ever sent to it.
- The `netbird-stun` Service (the NLB, UDP `3478`, health check `/health` on `9000`) selects that pod instead of the server.

With `stun.host` empty the chart renders as before: STUN runs in the server pod and peers get `stun:<global.domain>:3478`, which does not work behind the ALB. Peers then rely on the relay when a direct connection fails.

### Imported ACM Certificate Renewal

ACM does not auto-renew imported certificates. Before expiration, split the leaf and intermediate chain and re-import passing the **same `--certificate-arn`** so the ARN (and ALB configuration) does not change.

## Day-2 Operations

| You want to | Where | Then |
|---|---|---|
| Change the public name | `global.domain`, ACM certificate, DNS CNAME, and IdP redirect URIs | Helm upgrade |
| Replace the certificate | `ingress.certificateArn` (or re-import onto the same ARN) | Helm upgrade |
| Switch identity provider | `idp.type`, `idp.name`, `idp.clientId`, `idp.issuer`, and `idp-client-secret` in `dev/netbird/keys` | Helm upgrade (Google/Microsoft: clear `issuer`) |
| Rotate the `idp-sync` API token | `idp-admin-token` in `dev/netbird/keys` | Force-sync `netbird-idp`, then Helm upgrade |

```bash
kubectl -n netbird annotate externalsecret netbird-idp force-sync="$(date +%s)" --overwrite   # only when rotating idp-* keys
cd services/infra/core/netbird/dev
helm upgrade netbird . --namespace netbird -f values.yaml -f values.local.yaml --timeout 8m
kubectl -n netbird rollout status deploy/netbird-server
kubectl -n netbird rollout status deploy/netbird-dashboard
kubectl -n netbird logs -l app.kubernetes.io/component=idp-sync --tail=20
```

## Troubleshooting

### `netbird up` ends with `DeadlineExceeded`

```text
Error: daemon up failed: login backoff cycle failed: rpc error: code = DeadlineExceeded desc = create connection: dial context: context deadline exceeded
```

Port `443` is open, and `/var/log/netbird/client.log` on the peer shows:

```text
tls: failed to verify certificate: x509: certificate signed by unknown authority
```

**Cause:** ACM was given only the leaf certificate without the intermediate chain, causing the ALB to send the leaf twice. Browsers download the missing intermediate automatically, so the dashboard opens while `netbird up` fails.

**Fix:** Split the full-chain bundle into `cert-1.pem` (leaf) and `chain.pem` (intermediates/root) and re-import onto the existing ACM certificate ARN from the repository root:

```bash
python3 - <<'PY'
from pathlib import Path
text = Path("netbird.REPLACE_ME_DOMAIN.crt").read_text()
parts = [p.strip() + "\n-----END CERTIFICATE-----\n" for p in text.split("-----END CERTIFICATE-----") if "BEGIN CERTIFICATE" in p]
Path("cert-1.pem").write_text(parts[0])
Path("chain.pem").write_text("".join(parts[1:]))
PY

aws acm import-certificate \
  --profile REPLACE_ME_AWS_PROFILE \
  --region REPLACE_ME_AWS_REGION \
  --certificate-arn arn:aws:acm:REPLACE_ME_AWS_REGION:REPLACE_ME_AWS_ACCOUNT_ID:certificate/REPLACE_ME_ACM_CERTIFICATE_ID \
  --certificate fileb://cert-1.pem \
  --certificate-chain fileb://chain.pem \
  --private-key fileb://netbird.REPLACE_ME_DOMAIN.key

rm -f cert-1.pem chain.pem
```

Verify the served certificate chain shows leaf -> intermediate(s) -> root (not the leaf repeated twice):

```bash
echo | openssl s_client -connect netbird.REPLACE_ME_DOMAIN:443 -servername netbird.REPLACE_ME_DOMAIN -showcerts 2>/dev/null \
  | awk '/s:|i:/'
```

### `idp-sync` Job Failures

The `idp-sync` post-upgrade job checks `https://<idp.issuer>/.well-known/openid-configuration` from inside the `netbird` namespace and requires the returned JSON `issuer` to match `idp.issuer` exactly. A failed job fails the Helm release; read `kubectl -n netbird logs -l app.kubernetes.io/component=idp-sync --tail=40` before re-running `helm upgrade`.

## Do not

- Commit `*.key`, `*.crt`, `*.cert`, `*.local*`, the client secret, the personal access token, or the Postgres password.
- Set `oidc.authority` to the external provider. The dashboard and clients trust NetBird's `/oauth2` issuer.
- Add `alb.ingress.kubernetes.io/auth-type` or `authenticate-oidc`. That inserts a login page in front of `/api`, `/oauth2`, `/relay`, and gRPC.
- Set `backend-protocol-version: GRPC` together with an HTTP `200` success code on the ALB target group.
- Expect the NLB to terminate HTTPS. Its only listener is UDP 3478.
