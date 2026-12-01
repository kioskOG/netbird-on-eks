# End-to-End Deployment, SSO & Teardown Guide

This guide walks through deploying, testing, enabling IdP SSO, and tearing down the NetBird on EKS stack from scratch.

> **Scope:** This is a reference deployment (single server pod, single-instance Postgres). Add replicas, Postgres HA, and backups before running production traffic on it.

All commands assume you start from the **repository root** (`netbird-on-eks/`). Every environment-specific value uses a `REPLACE_ME_<NAME>` placeholder—see [PLACEHOLDERS.md](PLACEHOLDERS.md) for definitions and never commit `*.local*`, `*.key`, `*.crt`, or `*.tfstate*` files.

---

## Prerequisites

- **Tools:** `aws` CLI, `kubectl`, `helm` (v3), `terraform`, `terragrunt`, `jq`, `python3`, `openssl`
- **AWS:** An AWS account, an IAM/SSO session with permissions to provision VPC/EKS/IAM/Secrets Manager/ACM, and an S3 bucket matching `<aws_account_name>-<env_name>-terraform-state` (defined in `terragrunt/infrastructure-live/root.hcl` and `terragrunt/netbird-live/root.hcl`)
- **DNS & TLS:** A base domain (e.g. `example.com`) and either an existing TLS certificate + private key for `netbird.<domain>` or permissions to validate an ACM certificate via DNS

---

## Part 1: Initial Deployment (Local Login)

### Step 1: Set Shell Environment & Verify AWS Identity

If you are redeploying into an environment with leftover resources or stale remote state, back up and clean any stale state keys or orphaned IAM/EC2 resources before applying.

```bash
export AWS_PROFILE="REPLACE_ME_AWS_PROFILE"          # e.g. dev-admin
export AWS_REGION="REPLACE_ME_AWS_REGION"            # e.g. us-east-2
export AWS_DEFAULT_REGION="REPLACE_ME_AWS_REGION"    # e.g. us-east-2
# Leave empty to use your active AWS_PROFILE directly, or set to your Terraform IAM role ARN
export TERRAGRUNT_IAM_ROLE=""

aws sts get-caller-identity
```

---

### Step 2: Import (or Request) TLS Certificate in ACM

Your ALB and ACM certificate must live in the same AWS region (`REPLACE_ME_AWS_REGION`).

#### Option A: Import an existing full-chain certificate (`.crt` / `.pem`) and private key (`.key`)

Split the certificate file so `cert-1.pem` contains only the leaf certificate and `chain.pem` contains the intermediate/root chain (the NetBird client fails TLS verification if the chain is omitted):

```bash
awk '
  /-----BEGIN CERTIFICATE-----/ {n++; f=sprintf("cert-%d.pem", n)}
  f {print > f}
  /-----END CERTIFICATE-----/ {close(f); f=""}
' netbird.REPLACE_ME_DOMAIN.crt

# Combine all remaining chain certs (adjust if your bundle has more or fewer intermediates)
cat cert-2.pem cert-3.pem > chain.pem

ACM_ARN=$(aws acm import-certificate \
  --profile "$AWS_PROFILE" \
  --region "$AWS_REGION" \
  --certificate fileb://cert-1.pem \
  --certificate-chain fileb://chain.pem \
  --private-key fileb://netbird.REPLACE_ME_DOMAIN.key \
  --query 'CertificateArn' --output text)

rm -f cert-1.pem cert-2.pem cert-3.pem chain.pem
echo "ACM_ARN=$ACM_ARN"
export ACM_CERT_ID="${ACM_ARN##*/}"
echo "ACM_CERT_ID=$ACM_CERT_ID"
```

#### Option B: Request a new DNS-validated certificate from ACM

```bash
ACM_ARN=$(aws acm request-certificate \
  --profile "$AWS_PROFILE" \
  --region "$AWS_REGION" \
  --domain-name "netbird.REPLACE_ME_DOMAIN" \
  --validation-method DNS \
  --query 'CertificateArn' --output text)

aws acm describe-certificate \
  --profile "$AWS_PROFILE" \
  --region "$AWS_REGION" \
  --certificate-arn "$ACM_ARN" \
  --query 'Certificate.DomainValidationOptions[].ResourceRecord'
```

Create the returned validation `CNAME` record in your DNS provider, wait for validation (`aws acm wait certificate-validated --certificate-arn "$ACM_ARN"`), and export `ACM_CERT_ID="${ACM_ARN##*/}"`.

---

### Step 3: Initialize & Populate `*.local` Override Files

Generate all gitignored local override files:

```bash
python3 scripts/placeholders.py init
```

Each generated file already contains every key to set, an `# e.g.` example next to each value, and the optional first-deploy keys (`idp.enabled: false`, `stun.host`). Existing override files are never overwritten. Replace each `REPLACE_ME_*` with your environment values:

1. `terragrunt/infrastructure-live/accounts/mlops/.envrc.local`
   ```sh
   export TERRAGRUNT_IAM_ROLE="arn:aws:iam::REPLACE_ME_AWS_ACCOUNT_ID:role/REPLACE_ME_TERRAFORM_ROLE_NAME" # e.g. arn:aws:iam::123456789012:role/terraform-admin
   # Or set to "" if running directly with your current AWS_PROFILE:
   # export TERRAGRUNT_IAM_ROLE=""
   ```
2. `terragrunt/infrastructure-live/accounts/mlops/env.local.yaml`,
   `terragrunt/infrastructure-live/accounts/mlops/global/common.local.yaml`,
   `terragrunt/infrastructure-live/accounts/mlops/us-east-2/common.local.yaml`, and
   `terragrunt/netbird-live/accounts/netbird/account.local.yaml`
   ```yaml
   aws_account_id: "REPLACE_ME_AWS_ACCOUNT_ID" # e.g. 123456789012
   aws_region: "REPLACE_ME_AWS_REGION"         # e.g. us-east-2
   ```
3. `terragrunt/infrastructure-live/accounts/mlops/us-east-2/deploy.local.yaml`
   ```yaml
   domain: "REPLACE_ME_DOMAIN"                                         # e.g. example.com
   sso_admin_role_name: "REPLACE_ME_SSO_ADMIN_ROLE_NAME"               # e.g. AWSReservedSSO_AWSAdministrator_0123456789abcdef
   cicd_role_name: "REPLACE_ME_CICD_ROLE_NAME"                         # e.g. github-actions-deploy
   ```
4. `services/infra/core/external-secrets/dev/values.local.yaml`
   ```yaml
   aws:
     region: "REPLACE_ME_AWS_REGION" # e.g. us-east-2
   external-secrets:
     serviceAccount:
       annotations:
         eks.amazonaws.com/role-arn: "arn:aws:iam::REPLACE_ME_AWS_ACCOUNT_ID:role/ESOControllerServiceAccountRole" # e.g. 123456789012
   ```
5. `services/infra/core/netbird/dev/values.local.yaml` (keep `idp.enabled: false` for the initial install)
   ```yaml
   global:
     domain: "netbird.REPLACE_ME_DOMAIN" # e.g. netbird.example.com
   idp:
     enabled: false
     issuer: "https://keycloak.REPLACE_ME_DOMAIN/realms/netbird" # e.g. https://keycloak.example.com/realms/netbird
   ingress:
     certificateArn: "arn:aws:acm:REPLACE_ME_AWS_REGION:REPLACE_ME_AWS_ACCOUNT_ID:certificate/REPLACE_ME_ACM_CERTIFICATE_ID" # e.g. arn:aws:acm:us-east-2:123456789012:certificate/11111111-2222-3333-4444-555555555555
   gateway:
     certificateArn: "arn:aws:acm:REPLACE_ME_AWS_REGION:REPLACE_ME_AWS_ACCOUNT_ID:certificate/REPLACE_ME_ACM_CERTIFICATE_ID" # e.g. arn:aws:acm:us-east-2:123456789012:certificate/11111111-2222-3333-4444-555555555555
   stun:
     host: "stun.netbird.REPLACE_ME_DOMAIN" # e.g. stun.netbird.example.com (CNAME to the STUN NLB, Step 8)
   ```
   *(`stun.host` gives STUN its own DNS name: `netbird.<domain>` points at the ALB, which cannot carry UDP. See [README › STUN](README.md#stun-own-dns-name-nlb-udp-3478).)*
6. `terragrunt/netbird-live/accounts/netbird/dev/env.local.yaml` (update `devops_peer_name` after enrolling a peer)
   ```yaml
   domain: "REPLACE_ME_DOMAIN"                   # e.g. example.com
   management_url: "https://netbird.REPLACE_ME_DOMAIN" # e.g. https://netbird.example.com
   devops_peer_name: "REPLACE_ME_PEER_NAME"      # e.g. devops-bastion
   ```
7. `terragrunt/netbird-live/accounts/netbird/prod/env.local.yaml`
   ```yaml
   domain: "REPLACE_ME_DOMAIN"                   # e.g. example.com
   management_url: "https://netbird.REPLACE_ME_DOMAIN" # e.g. https://netbird.example.com
   ```

*(You will populate `services/infra/core/aws-alb-controller/dev/values.local.yaml` immediately after creating the VPC in Step 4a.)*

---

### Step 4: Provision AWS Infrastructure (VPC -> EKS -> IRSA Roles)

#### 4a. Create the VPC

```bash
pushd terragrunt/infrastructure-live/accounts/mlops/us-east-2/vpc
terragrunt apply
export VPC_ID=$(terragrunt output -raw vpc_id)
echo "VPC_ID=$VPC_ID"
popd
```

Update `services/infra/core/aws-alb-controller/dev/values.local.yaml`:

```yaml
aws-load-balancer-controller:
  vpcId: "REPLACE_ME_VPC_ID"      # e.g. vpc-0123456789abcdef0 (output from Step 4a)
  region: "REPLACE_ME_AWS_REGION" # e.g. us-east-2
  serviceAccount:
    annotations:
      eks.amazonaws.com/role-arn: "arn:aws:iam::REPLACE_ME_AWS_ACCOUNT_ID:role/AWSLoadBalancerControllerRole" # e.g. 123456789012
```

Verify every placeholder is now populated:

```bash
python3 scripts/placeholders.py check
```

#### 4b. Create the EKS Cluster

```bash
pushd terragrunt/infrastructure-live/accounts/mlops/us-east-2/eks
terragrunt apply
popd

aws eks update-kubeconfig --name netbird --region "$AWS_REGION" --profile "$AWS_PROFILE"
kubectl config current-context
kubectl get nodes
```

#### 4c. Create / Refresh IRSA Roles

Applies `AWSLoadBalancerControllerRole` and `ESOControllerServiceAccountRole` with the cluster's OIDC trust policy:

```bash
pushd terragrunt/infrastructure-live/accounts/mlops/global/iam/role
terragrunt apply
popd
```

---

### Step 5: Create Secrets in AWS Secrets Manager

Create both secrets before installing External Secrets / CloudNativePG / NetBird (keep temporary JSON files outside the git checkout):

```bash
mkdir -p "$HOME/netbird-bootstrap"

jq -n \
  --arg auth "$(openssl rand -base64 32)" \
  --arg data "$(openssl rand -base64 32)" \
  --arg session "$(openssl rand -base64 32)" \
  '{
    "auth-secret": $auth,
    "datastore-encryption-key": $data,
    "session-cookie-encryption-key": $session
  }' > "$HOME/netbird-bootstrap/keys.json"

jq -n \
  --arg password "$(openssl rand -base64 32)" \
  '{"username": "netbird", "password": $password}' > "$HOME/netbird-bootstrap/pg.json"

aws secretsmanager create-secret \
  --profile "$AWS_PROFILE" --region "$AWS_REGION" \
  --name dev/netbird/keys \
  --secret-string "file://$HOME/netbird-bootstrap/keys.json"

aws secretsmanager create-secret \
  --profile "$AWS_PROFILE" --region "$AWS_REGION" \
  --name dev/netbird/postgresql \
  --secret-string "file://$HOME/netbird-bootstrap/pg.json"

rm -f "$HOME/netbird-bootstrap/keys.json" "$HOME/netbird-bootstrap/pg.json"
```

*(If a secret already exists, use `aws secretsmanager put-secret-value` or verify keys with `aws secretsmanager get-secret-value ... --query SecretString --output text | jq 'keys'`.)*

---

### Step 6: Install Platform Helm Charts

```bash
# 1. External Secrets + ClusterSecretStore (aws-secretsmanager)
pushd services/infra/core/external-secrets/dev
helm dependency update
helm upgrade --install external-secrets . \
  --namespace external-secrets \
  --create-namespace \
  -f values.yaml -f values.local.yaml \
  --wait
popd

# 2. AWS Load Balancer Controller (with Gateway API CRDs)
pushd services/infra/core/aws-alb-controller/dev
helm dependency update
helm upgrade --install aws-load-balancer-controller . \
  --namespace kube-system \
  -f values.yaml -f values.local.yaml \
  --wait
popd

# 3. CloudNativePG Operator + netbird-postgresql Cluster
pushd services/infra/core/cloudnative-pg/dev
helm dependency update
kubectl create namespace netbird --dry-run=client -o yaml | kubectl apply -f -
helm upgrade --install cnpg . \
  --namespace cnpg-system \
  --create-namespace \
  -f values.yaml \
  --wait
popd
```

Confirm platform readiness before installing NetBird:

```bash
kubectl -n external-secrets get pods
kubectl -n kube-system get pods -l app.kubernetes.io/name=aws-load-balancer-controller
kubectl -n netbird get externalsecret netbird-pg-credentials
kubectl -n netbird get secret netbird-pg-app
kubectl -n netbird get cluster netbird-postgresql
```

Wait until `netbird-postgresql` is healthy and secret `netbird-pg-app` exists.

---

### Step 7: Deploy NetBird Helm Chart (`idp.enabled: false`)

```bash
pushd services/infra/core/netbird/dev
helm upgrade --install netbird . \
  --namespace netbird \
  -f values.yaml -f values.local.yaml \
  --timeout 8m \
  --wait
popd
```

Verify pods, ExternalSecret, Ingress, and ALB/NLB target health:

```bash
kubectl -n netbird get pods,externalsecret,svc,ingress -o wide

ALB_HOSTNAME=$(kubectl -n netbird get ingress -o jsonpath='{.items[0].status.loadBalancer.ingress[0].hostname}')
echo "ALB_HOSTNAME=$ALB_HOSTNAME"

ALB_ARN=$(aws elbv2 describe-load-balancers \
  --profile "$AWS_PROFILE" --region "$AWS_REGION" \
  --query 'LoadBalancers[?Type==`application`].LoadBalancerArn' --output text)

for tg in $(aws elbv2 describe-target-groups --profile "$AWS_PROFILE" --region "$AWS_REGION" \
  --load-balancer-arn "$ALB_ARN" --query 'TargetGroups[].TargetGroupArn' --output text); do
  echo "=== $tg ==="
  aws elbv2 describe-target-health --profile "$AWS_PROFILE" --region "$AWS_REGION" --target-group-arn "$tg" --output table
done
```

---

### Step 8: Configure DNS & Verify HTTPS / TLS Chain

Get the STUN NLB hostname:

```bash
STUN_NLB_HOSTNAME=$(kubectl -n netbird get svc netbird-stun -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
echo "STUN_NLB_HOSTNAME=$STUN_NLB_HOSTNAME"
```

In your DNS provider (e.g., GoDaddy or Route53), create two records under your base domain:

| Type | Name | Value |
|---|---|---|
| `CNAME` | `netbird` | `<ALB_HOSTNAME>` (from Step 7) |
| `CNAME` | `stun.netbird` | `<STUN_NLB_HOSTNAME>` (must match `stun.host`) |

Wait for DNS propagation, then verify the certificate chain and endpoints:

```bash
# Confirm the chain includes leaf + intermediate + root (the leaf must NOT repeat twice)
echo | openssl s_client -connect "netbird.REPLACE_ME_DOMAIN:443" -servername "netbird.REPLACE_ME_DOMAIN" -showcerts 2>/dev/null | awk '/s:|i:/'

# Expect HTTP 200 for both
curl -fsS -o /dev/null -w "dashboard %{http_code}\n" "https://netbird.REPLACE_ME_DOMAIN/"
curl -fsS -o /dev/null -w "oidc %{http_code}\n" "https://netbird.REPLACE_ME_DOMAIN/oauth2/.well-known/openid-configuration"
```

---

### Step 9: Bootstrap First Admin User, PAT, & Apply `terragrunt/netbird-live`

1. Open `https://netbird.REPLACE_ME_DOMAIN/` and create the initial admin (owner) user via local login.
2. In the NetBird Dashboard: **Settings -> Personal Access Tokens -> Create Token**, and copy the token.
3. Export `NB_PAT` in your shell (never commit it):
   ```bash
   export NB_PAT="<your-personal-access-token>"
   ```
4. Apply the NetBird configuration units under `terragrunt/netbird-live/accounts/netbird/dev/`:
   > **Note:** `peers/terragrunt.hcl` governs an **already-registered** peer (`devops_peer_name`), and `policies` depends on `peers`. Apply `groups` and `setup-keys` first if you haven't enrolled a peer yet.
   ```bash
   pushd terragrunt/netbird-live/accounts/netbird/dev/groups
   terragrunt apply
   popd

   pushd terragrunt/netbird-live/accounts/netbird/dev/setup-keys
   terragrunt apply
   popd
   ```
   Once a test peer is registered and its name is set as `devops_peer_name` in `terragrunt/netbird-live/accounts/netbird/dev/env.local.yaml`, run the remaining units:
   ```bash
   pushd terragrunt/netbird-live/accounts/netbird/dev
   terragrunt run --all plan
   terragrunt run --all apply
   popd
   ```

---

### Step 10: End-to-End Verification

1. **API & auth check:**
   ```bash
   ./terragrunt/netbird-live/scripts/check-netbird-auth.sh "https://netbird.REPLACE_ME_DOMAIN"
   curl -fsS -H "Authorization: Token ${NB_PAT}" "https://netbird.REPLACE_ME_DOMAIN/api/groups" | jq '.[].name'
   curl -fsS -H "Authorization: Token ${NB_PAT}" "https://netbird.REPLACE_ME_DOMAIN/api/peers" | jq '.[].name'
   ```
2. **STUN check (UDP 3478):**
   ```bash
   # Pod is Ready and the NLB targets it (not the server pod)
   kubectl -n netbird get deploy,pods -l app.kubernetes.io/component=stun
   kubectl -n netbird logs deploy/netbird-stun --tail=20
   kubectl -n netbird get endpoints netbird-stun

   # Peers are told the STUN name, not netbird.<domain>
   kubectl -n netbird get configmap netbird-config -o jsonpath='{.data.config\.yaml\.tmpl}' | grep -A3 'stuns:'

   # Send a real STUN binding request over the internet; expect "STUN OK"
   python3 - "stun.netbird.REPLACE_ME_DOMAIN" <<'PY'
   import os, socket, struct, sys
   s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
   s.settimeout(5)
   s.sendto(struct.pack("!HHI12s", 0x0001, 0, 0x2112A442, os.urandom(12)), (sys.argv[1], 3478))
   kind = struct.unpack("!H", s.recvfrom(2048)[0][:2])[0]
   print("STUN OK" if kind == 0x0101 else f"unexpected STUN reply 0x{kind:04x}")
   PY
   ```
   A `timed out` error means UDP is not reaching the pod: check the `stun.netbird` CNAME, NLB target health, and that `stun.host` matches the DNS name.
3. **Peer enrollment & mesh connectivity (on a test client):**
   ```bash
   sudo netbird up --management-url "https://netbird.REPLACE_ME_DOMAIN" --setup-key "<SETUP_KEY>"
   netbird status -d
   ```
   Confirm the peer connects to Management, Signal, and Relay over `https://netbird.REPLACE_ME_DOMAIN:443` and appears as `Connected` in the dashboard. In `netbird status -d`, the `stun:stun.netbird.REPLACE_ME_DOMAIN:3478` entry should be `Available`, and peers that can reach each other should show connection type `P2P` rather than `Relayed`.
4. **Module unit tests (offline CI check):**
   ```bash
   pushd netbird-terraform/modules/group
   terraform init -backend=false && terraform validate && terraform test
   popd
   ```

---

## Part 2: Enable IdP SSO (Keycloak / OIDC / Google / Microsoft)

> **Note on Identity Provider Sync (SCIM):** Automated background SCIM sync (**Integrations -> Identity Provider Sync**) is a NetBird Cloud / commercial licensed feature and is not available on the open-source self-hosted server (`0.80.0`). On self-hosted deployments, you can still enable OIDC SSO login (below) and sync Keycloak groups at login time via **JWT Groups Sync** (`Settings -> Groups -> Enable JWT group sync`, or `jwt_groups_enabled = true` in `account-settings`).

### Step 1: Create the Admin PAT & OIDC Client

1. Use an admin Personal Access Token (`idp-admin-token`) from NetBird Dashboard (**Settings -> Personal Access Tokens**).
2. In your IdP (e.g. Keycloak, Google, Entra, Okta), create a **confidential** OpenID Connect client with Authorization Code flow:
   - **Redirect URI:** `https://netbird.REPLACE_ME_DOMAIN/oauth2/callback/*` *(or update with the exact URI printed by the `idp-sync` job below if wildcards are disallowed)*
   - **Post-logout Redirect URI:** `https://netbird.REPLACE_ME_DOMAIN/oauth2/logout/callback`
   - Copy the **Client ID** and **Client Secret**.

### Step 2: Store `idp-admin-token` and `idp-client-secret` in Secrets Manager

Merge both keys into `dev/netbird/keys` without overwriting the existing encryption/auth keys:

```bash
export IDP_ADMIN_TOKEN='<paste-netbird-pat-here>'
export IDP_CLIENT_SECRET='<paste-idp-client-secret-here>'

aws secretsmanager get-secret-value \
  --profile "$AWS_PROFILE" --region "$AWS_REGION" \
  --secret-id dev/netbird/keys \
  --query SecretString --output text \
| jq --arg token "$IDP_ADMIN_TOKEN" --arg secret "$IDP_CLIENT_SECRET" \
  '. + {"idp-admin-token": $token, "idp-client-secret": $secret}' \
  > "$HOME/netbird-keys.json"

aws secretsmanager put-secret-value \
  --profile "$AWS_PROFILE" --region "$AWS_REGION" \
  --secret-id dev/netbird/keys \
  --secret-string "file://$HOME/netbird-keys.json"

rm -f "$HOME/netbird-keys.json"
unset IDP_ADMIN_TOKEN IDP_CLIENT_SECRET

# Confirm all 5 key names exist (prints keys only, not values)
aws secretsmanager get-secret-value \
  --profile "$AWS_PROFILE" --region "$AWS_REGION" \
  --secret-id dev/netbird/keys \
  --query SecretString --output text | jq 'keys'
```

*(Do **not** annotate `externalsecret/netbird-idp` before the upgrade below—it does not exist until `idp.enabled` is `true`.)*

### Step 3: Update `services/infra/core/netbird/dev/values.local.yaml`

Keep `oidc.authority` empty in `values.yaml` so NetBird remains the token issuer (`https://netbird.REPLACE_ME_DOMAIN/oauth2`).

- **For Keycloak / OIDC / Entra / Okta / Authentik / Zitadel / PocketID / AD FS:**
  ```yaml
  idp:
    enabled: true
    type: "keycloak" # or oidc, entra, okta, authentik, zitadel, pocketid, adfs
    name: "Keycloak" # button label shown on the login screen
    clientId: "<your-client-id>"
    issuer: "https://keycloak.REPLACE_ME_DOMAIN/realms/netbird"
  ```
- **For Google or Microsoft** (`idp.issuer` **must** be `""`):
  ```yaml
  idp:
    enabled: true
    type: "google"   # or "microsoft"
    name: "Google"
    clientId: "<your-client-id>"
    issuer: ""
  ```

### Step 4: Verify OIDC Discovery Reachability (Skip for Google/Microsoft)

Confirm `netbird-server` pods can reach your IdP discovery endpoint and that `issuer` matches `idp.issuer` exactly:

```bash
kubectl -n netbird run issuer-check --restart=Never --rm -i \
  --image=curlimages/curl:8.10.1 -- \
  sh -c 'curl -fsS "https://keycloak.REPLACE_ME_DOMAIN/realms/netbird/.well-known/openid-configuration" | grep -o "\"issuer\":\"[^\"]*\""'
```

### Step 5: Upgrade NetBird & Verify `idp-sync`

```bash
pushd services/infra/core/netbird/dev
helm upgrade netbird . \
  --namespace netbird \
  -f values.yaml -f values.local.yaml \
  --timeout 8m \
  --wait
popd

kubectl -n netbird get externalsecret netbird-idp
kubectl -n netbird logs -l app.kubernetes.io/component=idp-sync --tail=30
```

Expected log output:

```text
created <type>-<id>
redirect https://netbird.REPLACE_ME_DOMAIN/oauth2/callback/<type>-<id>
```

If your IdP disallows wildcards, add that exact `redirect` URL to your IdP client.

*(Keep `NB_ENABLE_IDP_TF=false` when running `terragrunt/netbird-live` so Terraform does not duplicate the Helm-managed IdP.)*

### Step 6: Test SSO End-to-End

1. **API check:**
   ```bash
   curl -fsS -H "Authorization: Token ${NB_PAT}" "https://netbird.REPLACE_ME_DOMAIN/api/identity-providers" | jq .
   ```
2. **Browser login:** Log out of `https://netbird.REPLACE_ME_DOMAIN/` (or open an incognito window), click your IdP button (`idp.name`), and verify SSO login succeeds.
3. **Peer SSO enrollment:**
   ```bash
   sudo netbird down
   sudo netbird up --management-url "https://netbird.REPLACE_ME_DOMAIN"
   ```
   Complete the browser SSO login and confirm `netbird status -d` shows `Connected`.

---

## Part 3: Clean Stack Teardown

Always tear down in **reverse order** (Helm workloads -> EKS -> VPC) while AWS Load Balancer Controller and EBS CSI Driver are still running, so load balancers, target groups, ENIs, and EBS volumes are deleted cleanly before `vpc` destruction.

### Step 1: Ensure `kubectl` Targets the Cluster

```bash
export AWS_PROFILE="REPLACE_ME_AWS_PROFILE"
export AWS_REGION="REPLACE_ME_AWS_REGION"
export AWS_DEFAULT_REGION="REPLACE_ME_AWS_REGION"
export TERRAGRUNT_IAM_ROLE=""

aws eks update-kubeconfig --name netbird --region "$AWS_REGION" --profile "$AWS_PROFILE"
```

### Step 2: Uninstall NetBird, Postgres & Delete PVCs

The CloudNativePG `Cluster`, its `ExternalSecret`, and the `ClusterSecretStore` are Helm hook resources, so `helm uninstall` leaves them running. Delete them explicitly; otherwise the Postgres pod keeps its PVC mounted and `kubectl delete pvc` hangs.

```bash
helm uninstall netbird -n netbird
kubectl -n netbird delete cluster.postgresql.cnpg.io netbird-postgresql --ignore-not-found --wait
kubectl -n netbird delete externalsecret netbird-pg-credentials --ignore-not-found
kubectl -n netbird delete pvc --all
```

Wait until both the ALB and STUN NLB are deleted in AWS (usually 1–3 minutes):

```bash
aws elbv2 describe-load-balancers --profile "$AWS_PROFILE" --region "$AWS_REGION" \
  --query 'LoadBalancers[].LoadBalancerName'
```

### Step 3: Uninstall Platform Helm Charts & Namespaces

```bash
helm uninstall cnpg -n cnpg-system
helm uninstall aws-load-balancer-controller -n kube-system
kubectl delete clustersecretstore aws-secretsmanager --ignore-not-found
helm uninstall external-secrets -n external-secrets

kubectl delete namespace netbird cnpg-system external-secrets --ignore-not-found
```

Confirm no load balancers or orphaned `available` EBS volumes remain:

```bash
aws elbv2 describe-load-balancers --profile "$AWS_PROFILE" --region "$AWS_REGION" --query 'LoadBalancers[].LoadBalancerName'
aws ec2 describe-volumes --profile "$AWS_PROFILE" --region "$AWS_REGION" --filters Name=status,Values=available --query 'Volumes[].VolumeId'
```

### Step 4: Destroy EKS & VPC via Terragrunt

```bash
pushd terragrunt/infrastructure-live/accounts/mlops/us-east-2/eks
terragrunt destroy
popd

pushd terragrunt/infrastructure-live/accounts/mlops/us-east-2/vpc
terragrunt destroy
popd
```

*(Optionally run `terragrunt destroy` in `terragrunt/infrastructure-live/accounts/mlops/global/iam/role` if you also want to delete `AWSLoadBalancerControllerRole` and `ESOControllerServiceAccountRole`.)*

### Step 5: Optional Final Cleanup

- **Client:** `sudo netbird down`
- **DNS:** Delete the `netbird` and `stun.netbird` CNAME records from your DNS zone.
- **Secrets Manager & ACM** (only if you do not plan to redeploy):
  ```bash
  aws secretsmanager delete-secret --secret-id dev/netbird/postgresql --force-delete-without-recovery --profile "$AWS_PROFILE" --region "$AWS_REGION"
  aws secretsmanager delete-secret --secret-id dev/netbird/keys --force-delete-without-recovery --profile "$AWS_PROFILE" --region "$AWS_REGION"
  aws acm delete-certificate --certificate-arn "arn:aws:acm:${AWS_REGION}:REPLACE_ME_AWS_ACCOUNT_ID:certificate/REPLACE_ME_ACM_CERTIFICATE_ID" --profile "$AWS_PROFILE" --region "$AWS_REGION"
  ```
