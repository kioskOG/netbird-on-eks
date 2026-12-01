# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added
- Offline `terraform test` suites (mocked provider) for the group, policy, setup-key, dns-record,
  user, peer, identity-provider and reverse-proxy-service modules.
- CI: gitleaks, `terraform fmt`/`validate`/`test`, `terragrunt hcl format`, `helm lint`, ShellCheck.
- pre-commit configuration, Dependabot, issue and pull request templates.
- CONTRIBUTING, SECURITY and CODE_OF_CONDUCT documents.
- Terragrunt pre-flight hook that refuses to plan/apply when `NB_PAT` is missing or rejected.
- Setup-key module docs on key expiry and rotation.
- `REPLACE_ME_<NAME>` placeholders for every environment-specific value (AWS account ID, region,
  VPC ID, domain, ACM certificate, IAM roles, Keycloak credentials). Real values live in gitignored
  `*.local.yaml` / `.envrc.local` overrides layered on top by Helm (`-f values.local.yaml`) and by
  the Terragrunt YAML loaders.
- `scripts/placeholders.py` (`init`, `check`, `docs`) and the generated `PLACEHOLDERS.md`.
- `placeholders.py init` writes an `# e.g.` example beside every value and adds the first-deploy
  keys `idp.enabled: false` and `stun.host` to the NetBird `values.local.yaml`; `check` also flags
  any `REPLACE_ME_*` left in those extra keys.

### Changed
- NetBird provider constraint raised to `~> 0.0.11`; lock files regenerated for
  darwin/linux on amd64 and arm64.
- Terraform 1.16.5 and Terragrunt 1.1.6 pinned via `.terraform-version` / `.terragrunt-version`.
- Plugin-cache configuration in `netbird-live/root.hcl` consolidated into one block.
- `infrastructure-live`: removed `common.tfvars` (its only value, `region`, was already supplied
  as `TF_VAR_region` from `env.yaml`); availability zones derived from the region.
- Domain, peer name and IAM role names are read from YAML instead of being hardcoded in units.
- `create-netbird-token-to-secretsmanager.sh` requires `NB_MANAGEMENT_URL` / `--url` (no default).
- `.terraform-version` / `.terragrunt-version` moved to `terragrunt/` so both stacks use them.
- Architecture docs use Mermaid diagrams instead of ASCII art. `docs/architecture/networking.md`
  and `overview.md` were rewritten to match the chart: a single port-80 server Service behind the
  ALB, STUN on its own NLB, and the real Terragrunt/Helm deployment order.
- NetBird chart images: `netbirdio/netbird-server` 0.80.0 → 0.84.0, `netbirdio/dashboard`
  v2.94.0 → v2.100.0.

### Removed
- Unused Keycloak/Grafana units (`keycloak/grafana`, `secrets/grafana-auth`), the `keycloak-client`
  module, the Terraform `postgresql` unit/module (superseded by the CloudNativePG chart), the
  observability render script, internal audit docs, and the Keycloak `REPLACE_ME_*` placeholders.

### Fixed
- First `init` on a fresh checkout failed because the plugin cache directory did not exist.
- Teardown hung on `kubectl delete pvc` because the CNPG `Cluster` (a Helm hook resource) was never
  deleted; DEPLOYMENT.md now deletes it, its `ExternalSecret`, and the `ClusterSecretStore` explicitly.
- README referenced a `services/infra/core/netbird/prod` chart that does not exist.
- STUN was unreachable: peers were told `stun:<global.domain>:3478`, which resolves to the ALB (no
  UDP). New `stun.host` value (e.g. `stun.netbird.<domain>`, CNAME to the `netbird-stun` NLB) sets
  `server.stuns` and runs STUN in a separate `netbird-stun` pod (`netbirdio/relay` with
  `--enable-stun`), which the NLB now targets. Empty `stun.host` renders the chart unchanged.
  DEPLOYMENT.md adds the DNS record and an end-to-end STUN check.

### Security
- Removed a committed TLS private key, certificate and NetBird PAT; hardened `.gitignore`.
