# Cloudflared Context

## Adoption Baseline

- Initial inspection on `K3S` on 2026-10-22 preceded adoption; live adoption and
  public reachability were subsequently verified during the manual rollout.
- Existing Deployment: `default/cloudflared`, three replicas, immutable selector
  `app: cloudflared`. Preserve the name, namespace, and selector during adoption.
- Existing ConfigMap: `default/cloudflared`, key `config.yaml`.
- Existing Secret: `default/tunnel-credentials`, key `credentials.json`.
  The chart references but does not manage this Secret. Vault credential comparison
  was performed in memory without printing or writing credential values to disk.
- Tunnel name in the mounted configuration: `k3s`; authentication uses a credentials
  JSON file, not a tunnel token. Despite the initial locally-managed assumption,
  connector logs show Cloudflare pushing configuration version 58 with explicit
  hostname routes. Do not assume the local wildcard is the sole route authority.
- Existing route: `*.dklair.io` to `http://my-traefik.default.svc.cluster.local:80`,
  followed by `http_status:404`. Cloudflare DNS and Access policies remain external.
- Pinned image digest was observed on all three existing pods across ARM64 and
  AMD64 nodes. Adoption does not intentionally upgrade the running binary.
- A local Helm chart avoids the community chart's incompatible immutable selector
  and additional certificate configuration. No database, persistence, Service,
  ingress resource, or controller is needed.
- The readiness probe and zero-unavailable rolling strategy gate replacement pods
  on an active Cloudflare connection. The existing liveness settings are retained;
  high historical restart counts were observed but not investigated in this adoption.

## Validation

- `helm lint charts/cloudflared -f values/cloudflared/values.yaml`: passed.
- Rendered Deployment and ConfigMap: Kubernetes server-side apply dry run passed
  against the existing resources on `K3S`.
- Application manifest: server-side dry run passed against the Argo CD CRD.
- Vault credential check on 2026-10-22: KV v2 mount `homelab`, path
  `cloudflare/tunnel`, property `credential_json` (singular). Its JSON contains the
  required nonempty fields and matches the existing Kubernetes credential.
  The previously suggested `cloudflared/tunnel` path does not exist.
- The proposed ExternalSecret mapping `homelab/cloudflare/tunnel` /
  `credential_json` to `default/tunnel-credentials` / `credentials.json`, using
  `vault-backend` and `creationPolicy: Orphan`, passed a server-side dry run.
  The ExternalSecret manifest is now present under `apps/external-secrets-config/`
  and was applied directly for the initial credential reconciliation. ESO reported
  `Ready=True`, reason `SecretSynced`, message `Secret was synced`, confirming
  authorization and retrieval from Vault. Commit and push the manifest so the
  `external-secrets-config` application can adopt it.
- `cloudflared tunnel --config /etc/cloudflared/config/config.yaml ingress validate`
  returned `OK` in the running Deployment. Helm-rendered configuration matches the
  validated live configuration. All three existing connector replicas were ready.
- The local Vault CLI address was stale (`192.168.4.102:8200`); a per-command
  override to the current `vault-ui` address `http://192.168.4.103:8200` allowed
  authenticated reads. No saved client settings were changed.
- Root and `external-secrets-config` automatic sync were disabled live before the
  initial ESO reconciliation, as requested for a manual rollout. Their manifests
  and the Cloudflared Application now omit automatic sync. Publish these changes
  before syncing root; otherwise the older Git revision can re-enable automation.
- Manual adoption completed: Cloudflared reported `Synced`, `Healthy`, and sync
  phase `Succeeded`; all three replacement replicas became available.

## Rollout Interruption

- During adoption, pod `cloudflared-869bdd77-9xfvs` returned HTTP 503 from `/ready`
  during startup. Kubernetes events confirm the inherited liveness probe killed
  and restarted it. That probe allows only one failure after ten seconds.
- A transient access interruption was reported during the rollout. The premature
  restart is confirmed, but was not proven to be the sole cause of the interruption.
- Subsequent public checks returned HTTP 200 for `argocd.dklair.io` and HTTP 302
  login redirects for `homepage.dklair.io` and `authentik.dklair.io`. Connector logs
  showed successful Cloudflare QUIC registrations.
- A startup probe now allows approximately three minutes to establish a connection
  before normal liveness checks begin. It uses the same `/ready` endpoint, so the
  zero-unavailable rollout still waits for connected replacements. This change is
  local only until committed, pushed, and manually synced; no recovery restart or
  automatic sync was performed.
- See the [adoption runbook](../../tutorials/cloudflare/argocd-tunnel-adoption.md)
  for the manual sync and verification workflow.

## Chronic CrashLoop Investigation (2026-12-03)

- `KubePodCrashLooping` fired for all three replicas; restart counts had reached
  585-758 over 37-40 days (~16-19/day), with a burst of 24 restarts in one hour
  during a morning incident.
- Confirmed failure chain: Cloudflare edge drops all tunnel connections
  (`datagram manager error: Application error 0x0 (remote)` or registration
  timeouts) so `/ready` returns 503; the liveness probe with `failureThreshold: 1`
  kills the container on the first failed check before cloudflared's own
  seconds-scale reconnect completes; the replacement container's initial
  registration can time out (`control stream error: context deadline exceeded`),
  which cloudflared treats as fatal (exit 1), producing CrashLoopBackOff.
- All three replicas were scheduled on `eldragon` with no anti-affinity, so a
  single node-level network blip dropped every connector at once and backoff
  overlap took the whole `*.dklair.io` tunnel down.
- Fixes applied in the chart: liveness `failureThreshold` raised from 1 to 3
  (30s of grace to self-reconnect), and preferred pod anti-affinity on
  `kubernetes.io/hostname` to spread replicas across nodes. The image digest is
  multi-arch and previously ran on ARM64 and AMD64 nodes, so spreading is safe.
- Validated: `helm lint` passed; rendered manifests passed a Kubernetes
  server-side dry run on `K3S`. The dry run reports a field-manager conflict on
  `livenessProbe.failureThreshold` with `kubectl-client-side-apply` from the
  adoption; it is informational only and Argo CD sync takes ownership normally.
- Known remaining contributor, intentionally deferred: node UDP buffers are too
  small for QUIC (`net.core.rmem_max` allows ~416 KiB vs the 7 MiB quic-go
  wants; it is a host-level, non-namespaced sysctl on `eldragon`). Options if
  flapping persists: raise `net.core.rmem_max`/`wmem_max` on the host, or set
  `protocol: http2` in the tunnel config to avoid QUIC.

## CLI Sync Verification (2026-12-03)

- Requested a manual Argo CD sync through the `K3S` Kubernetes API, bypassing the
  inaccessible UI, with both sources pinned to published revision
  `d431d8fb2c5ef05dffaa4e4bc63a1919f82fb808`. No pruning, force apply, or
  automatic sync was enabled.
- Argo CD reported operation `Succeeded`, application `Synced` and `Healthy`.
  The Deployment rollout completed with three ready replacement pods and zero
  restarts at verification. Two pods landed on `orangepi5` and one on `eldragon`;
  preferred anti-affinity does not guarantee three distinct nodes.
- Verified the live liveness failure threshold is 3 and preferred hostname
  anti-affinity is present. Every replacement logged four successful QUIC tunnel
  registrations. Long-term restart stability remains to be observed.
- The local Argo CD access issue persisted independently of this rollout:
  `argocd.dklair.io` resolves to the LAN Traefik address `192.168.4.100` on the
  inspecting Mac. Direct LAN HTTP with the Argo CD Host header returned 200,
  while HTTPS returned 404. The live Argo CD Ingress is restricted to the `web`
  entrypoint and has no TLS configuration. These checks do not test the public
  Cloudflare path; no Argo CD ingress changes were made during this sync.