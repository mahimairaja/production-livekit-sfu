# Production LiveKit SFU on DigitalOcean Kubernetes: Runbook

Verified toolchain, run end to end on a live cluster: helm 4.2.3, kubectl 1.36, doctl 1.164, lk (livekit-cli) 2.18.2, jq, chart `livekit/livekit-server` 1.9.0 (appVersion v1.9.0, the latest published), cert-manager v1.21.0, metrics-server chart 3.13.1 (app v0.8.1).
Config in this folder (`values.yaml`, `cluster-issuer.yaml`, `turn-cert.yaml`) was rendered against the real chart and asserted on, then deployed.

Replace every `example.com`, Redis host, and key with your own.

This guide uses **Cloudflare** for the domain's DNS, because the certificate step needs an ACME DNS01 challenge and Cloudflare is the most common host. If your domain is on DigitalOcean DNS instead, swap the cert-manager solver in `cluster-issuer.yaml` for the `digitalocean` provider and create the records with `doctl compute domain records create`; everything else is identical.

## 0. Requirements

**Accounts and access**

- A **DigitalOcean account with billing enabled** (DOKS, Managed Valkey, and Load Balancers are all paid).
- A **domain whose DNS is on Cloudflare**, for two subdomains: `livekit.example.com` (signal) and `turn.example.com` (TURN).
- A **Cloudflare API token** scoped to that zone with `Zone:DNS:Edit` **and** `Zone:Zone:Read`. The second permission is not in Cloudflare's "Edit zone DNS" template and is the one that silently breaks issuance if missing.
- An **email address** for Let's Encrypt registration.

**Local tooling**

```bash
brew install helm kubernetes-cli doctl livekit-cli jq
doctl auth init      # paste your DO API token
```

`jq` is not optional here: `doctl`'s `--format VPCUUID` returns `<nil>`, so the VPC lookup in step 3 reads the value out of JSON.

**Cluster requirement**

A **public** DOKS cluster. Private/VPC-only clusters add NAT that breaks WebRTC media. Hard requirement, not a preference.

**Rough monthly cost**

Two pools (2x `c-4` for LiveKit, 2x `s-2vcpu-4gb` for system), one Managed Valkey, two Load Balancers (Nginx Ingress and TURN), plus bandwidth. The HA control plane is on by default at Kubernetes 1.36+ and costs extra; `--ha=false` below turns it off. All-in this runs roughly $0.40/hr while up, so a test build costs cents, not dollars, if you tear down after.

## 1. Cluster with two node pools

LiveKit needs a dedicated compute-optimized pool, one pod per node. Nginx Ingress and cert-manager need somewhere else to live, or they land on the LiveKit nodes and contend for the CPU the SFU is sized for.

**Pick a region that actually sells `c-4`.** Compute-optimized droplets exist in only some regions (`ams3 blr1 lon1 nyc1 nyc3 sfo2 sgp1` at time of writing), and there are only two slugs, `c-2` and `c-4`. Toronto (`tor1`), for example, has no compute-optimized tier at all, only shared-CPU Basic droplets, which are the wrong shape for real-time media. If you request a size a region does not offer, the API returns `422 region has insufficient capacity for slug: c-4`, which reads like a transient stock issue but is permanent for that region. Pick a region near where your users (and your load generator) are: this guide uses `nyc3`.

```bash
doctl kubernetes cluster create livekit-prod \
  --region nyc3 --ha=false \
  --node-pool "name=livekit-pool;size=c-4;count=2;auto-scale=true;min-nodes=2;max-nodes=6" \
  --node-pool "name=system-pool;size=s-2vcpu-4gb;count=2"

doctl kubernetes cluster kubeconfig save livekit-prod
```

`max-nodes=6` must match `autoscaling.maxReplicas` in `values.yaml`. The HPA has no idea how many nodes exist: it just asks for replicas, they collide on host ports, and they sit `Pending` until the cluster autoscaler adds a node. At the pool ceiling they stay Pending forever.

**Verify, and check the CPU request will actually fit:**

```bash
kubectl get nodes -L doks.digitalocean.com/node-pool \
  -o custom-columns='NAME:.metadata.name,POOL:.metadata.labels.doks\.digitalocean\.com/node-pool,CPU:.status.allocatable.cpu,MEM:.status.allocatable.memory'
```

Expect 4 nodes across two pools. DOKS reserves CPU and memory for system components: a `c-4` advertises 4 vCPU but shows **3890m allocatable** (measured), and cilium plus coredns already claim ~410m of that, leaving ~3480m schedulable. `values.yaml` requests 3000m, which fits with headroom. A 4000m request never schedules and the pod hangs `Pending` with `Insufficient cpu`. If your allocatable is under 3000m, lower the request or move to `c-8`.

## 2. Firewall: a separate one, targeted by tag

DOKS auto-creates two `k8s-*` firewalls and **reverts any manual edit you make to them**. From DigitalOcean's own docs: "Any changes made to the default firewalls through the control panel do not persist and are reverted. If you need to open ports outside of the NodePort range, such as port 80, manually create a new DigitalOcean Cloud Firewall and associate it with the cluster."

Rules across multiple firewalls are additive, so a second firewall adds to the managed ones rather than replacing them.

```bash
CID=$(doctl kubernetes cluster get livekit-prod --format ID --no-header)

doctl compute firewall create --name livekit-media --tag-names "k8s:${CID}" \
  --inbound-rules "protocol:udp,ports:50000-60000,address:0.0.0.0/0,address:::/0 protocol:tcp,ports:7881,address:0.0.0.0/0,address:::/0 protocol:udp,ports:3478,address:0.0.0.0/0,address:::/0 protocol:tcp,ports:5349,address:0.0.0.0/0,address:::/0" \
  --outbound-rules "protocol:tcp,ports:all,address:0.0.0.0/0,address:::/0 protocol:udp,ports:all,address:0.0.0.0/0,address:::/0"
```

Target by **tag, never droplet ID**: autoscaled nodes are new droplets and would be uncovered. Leave 80 and 443 out, they ride the LB to NodePort path DOKS already manages. Keep outbound open, `use_external_ip` needs egress to STUN or the pod cannot discover its public IP.

**Verify:** `doctl compute firewall list --format Name,Tags,InboundRules | grep livekit-media`. Re-run after 10 minutes to confirm a separate firewall survives reconciliation.

## 3. Managed Valkey (start this early, it takes ~5 minutes)

```bash
# doctl's --format VPCUUID returns <nil>. The field only comes through JSON.
VPC=$(doctl kubernetes cluster get livekit-prod -o json | jq -r '.[0].vpc_uuid')

doctl databases create lk-redis --engine valkey --region nyc3 \
  --size db-s-1vcpu-1gb --num-nodes 1 --private-network-uuid "$VPC" --wait

DBID=$(doctl databases list --format ID,Name --no-header | awk '$2=="lk-redis"{print $1}')
doctl databases firewalls append "$DBID" --rule "k8s:${CID}"
doctl databases connection "$DBID" --private --format Host,Port,User,Password
```

Resolving the VPC from the cluster guarantees the database lands in the same network as the nodes. The `k8s:<uuid>` trusted-source rule auto-follows autoscaling, unlike per-droplet entries.

Copy the host, port, and password into `livekit.redis` in `values.yaml`. **Port 25061 is TLS-only**, which is why `values.yaml` sets `redis.tls.enabled: true`. Set `server_name` to the same private hostname.

Leave the eviction policy at the `noeviction` default. DigitalOcean recommends `allkeys-lru`, but LiveKit uses Redis for room state and node routing, not cache. Evicted keys mean rooms vanish.

**Verify:** `doctl databases firewalls list "$DBID"` shows the `k8s` rule, and the host from `--private` starts with `private-`.

## 4. Nginx Ingress

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo add jetstack https://charts.jetstack.io
helm repo add livekit https://helm.livekit.io
helm repo update

helm install nginx-ingress ingress-nginx/ingress-nginx \
  --set controller.publishService.enabled=true \
  --set controller.nodeSelector."doks\.digitalocean\.com/node-pool"=system-pool
```

**Verify:**

```bash
kubectl get svc nginx-ingress-ingress-nginx-controller \
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
```

Expect a bare IPv4 after 3 to 5 minutes. Still `<pending>` past 10 minutes means the load balancer failed to provision.

## 5. cert-manager and the Cloudflare issuer

```bash
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager --create-namespace --set crds.enabled=true \
  --set nodeSelector."doks\.digitalocean\.com/node-pool"=system-pool

# Wait for all three pods (cert-manager, webhook, cainjector) to be Running.
kubectl get pods -n cert-manager

# The Cloudflare token from step 0. Key name must be exactly api-token.
kubectl create secret generic cloudflare-api-token-secret -n cert-manager \
  --from-literal=api-token='<your-cloudflare-token>'

kubectl apply -f cluster-issuer.yaml
```

`cluster-issuer.yaml` ships **one** issuer, `letsencrypt-prod`, using a Cloudflare DNS01 solver with no selector, so it serves both the signal and TURN certificates. DNS01 for everything is the simplest robust choice: TURN can only ever use DNS01 (its load balancer has no port 80), and DNS01 needs no load balancer and no port 80, so both certs issue independently of install order. No deadlock.

**Verify:** `kubectl get clusterissuer letsencrypt-prod` shows `READY=True`. That only means the ACME account registered; the token gets its real test when the first certificate issues in step 7.

## 6. DNS, round one

Add the signal record **in the Cloudflare dashboard** (your zone → DNS → Records → Add record), or via API. Grab the Nginx LB IP first:

```bash
kubectl get svc nginx-ingress-ingress-nginx-controller \
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}'; echo
```

| Type | Name | Content | Proxy |
|---|---|---|---|
| A | `livekit` | the Nginx LB IP | **DNS only (grey cloud)** |

**Grey cloud is not optional.** A proxied (orange) record puts Cloudflare in the signal path, terminates TLS at Cloudflare instead of your cluster, and breaks the certificate flow. Grey means traffic goes straight to the Nginx load balancer where your Let's Encrypt cert terminates.

**Verify:** `dig +short livekit.example.com` returns the Nginx LB IP.

The TURN record comes later: that load balancer does not exist until LiveKit installs.

## 7. TURN certificate, before LiveKit exists

This also validates your Cloudflare token end to end, in isolation, before the install. The LiveKit pod mounts the `livekit-turn-tls` secret and will sit in `ContainerCreating` until it exists, so issue it now via DNS01 (which needs nothing that exists only after install).

```bash
kubectl create namespace livekit
kubectl apply -f turn-cert.yaml
kubectl get certificate -n livekit -w    # Ctrl-C when READY flips to True
```

It goes `READY=True` in roughly 60 to 90 seconds: cert-manager writes a TXT record to Cloudflare, Let's Encrypt validates it, then cleans it up. If it hangs `False` past ~3 minutes, `kubectl get challenge -n livekit` and `kubectl describe certificate livekit-turn-tls -n livekit`; a challenge stuck `pending` almost always means the token is missing `Zone:Read`.

## 8. Validate the config, then install

Render and assert before applying. `helm template` exiting 0 proves nothing: the chart forwards unknown keys verbatim and renders a headless Ingress without complaint.

```bash
helm template livekit livekit/livekit-server --version 1.9.0 \
  --namespace livekit --values values.yaml > /tmp/rendered.yaml

grep -A6 'kind: Ingress' /tmp/rendered.yaml   # rules must have a host, not "rules:" alone
grep 'cluster-issuer' /tmp/rendered.yaml      # must have a value, not a bare colon
grep -A3 'redis:' /tmp/rendered.yaml          # tls.enabled must be true
grep -A2 'keys:' /tmp/rendered.yaml           # must still list your API key
```

That last check matters: a second top-level `livekit:` key anywhere in the file silently replaces the first, wiping keys, redis, and turn while still rendering successfully.

Generate your own API keypair before installing:

```bash
echo "API$(openssl rand -hex 6): $(openssl rand -base64 36 | tr -d '\n/+' | head -c 40)"
```

```bash
helm install livekit livekit/livekit-server --version 1.9.0 \
  --namespace livekit --values values.yaml
```

**Verify:**

```bash
kubectl -n livekit get pods -o wide     # 2 Running, on DISTINCT nodes
kubectl -n livekit logs -l app.kubernetes.io/name=livekit-server | grep -i "single-node routing"
```

That grep must return nothing. If it matches, Redis is unreachable and every pod is its own island: two clients joining the same room name land on different pods and each gets their own empty room, with no error.

## 9. DNS, round two

Grab the TURN LB IP, then add the record **in Cloudflare**, grey cloud again:

```bash
kubectl -n livekit get svc livekit-livekit-server-turn \
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}'; echo
```

| Type | Name | Content | Proxy |
|---|---|---|---|
| A | `turn` | the TURN LB IP | **DNS only (grey cloud)** |

Grey cloud matters even more here: TURN runs TLS directly on 443, and a proxied record makes Cloudflare intercept it and break TURN entirely. And it must point at the **TURN** LB, not the Nginx one: LiveKit hardcodes `turns:<domain>:443` in what it advertises to clients regardless of `tls_port`, so a wrong target fails every client behind a restrictive firewall while your own network works fine.

**Verify:**

```bash
dig +short turn.example.com    # must be the TURN LB IP, not the Nginx one
openssl s_client -connect turn.example.com:443 -servername turn.example.com </dev/null 2>&1 \
  | grep -E 'subject=|Verify return'
```

## 10. Prove media actually flows

A Running pod proves nothing. Run this from outside the cluster.

```bash
export LIVEKIT_URL=wss://livekit.example.com
export LIVEKIT_API_KEY=APIxxxxxxxxxxxx
export LIVEKIT_API_SECRET=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

lk load-test --room media-proof --audio-publishers 1 --subscribers 1 --duration 30s
```

Pass condition, against the real column names: the `Total` row shows `Tracks` as `1/1` (not `0/1`), a non-zero `Bitrate`, and `Total Pkt. Loss` at `0 (0%)`. Bitrate is bytes a subscriber actually received, which is the only thing that proves the UDP path is open.

## 11. Install metrics-server (or autoscaling is inert)

**DOKS does not ship metrics-server.** It is a marketplace add-on, not a managed component (DO manages only Cilium, CoreDNS, node-readiness, and GPU drivers). Without it, `kubectl top` returns `Metrics API not available` and, more importantly, your HPA reads `cpu: <unknown>/50%` and never scales. The autoscaling you configured in `values.yaml` does nothing until this is installed.

```bash
helm repo add metrics-server https://kubernetes-sigs.github.io/metrics-server/
helm repo update

helm install metrics-server metrics-server/metrics-server \
  --namespace kube-system \
  --set nodeSelector."doks\.digitalocean\.com/node-pool"=system-pool
```

DOKS kubelet certs validate, so **no `--kubelet-insecure-tls` is needed** (confirmed on a live cluster). If your `kubectl top nodes` still errors after 90 seconds, some managed clusters do need it: `helm upgrade metrics-server metrics-server/metrics-server -n kube-system --reuse-values --set 'args={--kubelet-insecure-tls}'`.

**Verify** (wait ~60 to 90 seconds for the first scrape):

```bash
kubectl top nodes                    # CPU/mem for all 4 nodes
kubectl get hpa -n livekit           # <unknown> flips to a real percentage
```

## 12. Load test

See `load-test.md` for the full procedure, the trip-wires, and the list of things this tool cannot measure. In short: ~10 millicores per concurrent 2-party audio room (measured), so roughly 300 sessions before this two-node cluster scales, and the SFU is almost never the bottleneck for voice agents.

## 13. Teardown

Delete the Kubernetes Services first, so the cloud controller releases both load balancers. Deleting a load balancer while the cluster still runs just gets it recreated, and you keep paying.

```bash
helm uninstall livekit -n livekit
helm uninstall nginx-ingress
kubectl get svc -A --field-selector spec.type=LoadBalancer    # expect none

doctl kubernetes cluster delete livekit-prod --dangerous -f

# NOT removed by --dangerous. Both bill independently.
doctl databases delete "$DBID" -f
doctl compute firewall delete \
  "$(doctl compute firewall list --format ID,Name --no-header | awk '$2=="livekit-media"{print $1}')" -f
```

The two A records live in **Cloudflare**, not DigitalOcean, so delete them in the Cloudflare dashboard (or leave them, they cost nothing and save setup on a rebuild). The Cloudflare token is likewise yours to keep.

**Verify nothing is still billing:**

```bash
doctl kubernetes cluster list --format Name    # empty
doctl compute load-balancer list --format Name # empty
doctl databases list --format Name             # empty
doctl compute droplet list --format Name       # empty
doctl compute firewall list --format Name      # no k8s-* or livekit-media
```

Deletion is async: after `cluster delete` returns, the worker droplets and the `k8s-*` firewalls take up to a minute or two to actually disappear, so a `droplets=4 firewalls=2` reading right after the delete is drain lag, not a leak. Re-run until all read empty. The Valkey cluster is the expensive one to forget, and `doctl databases delete` works even while it is still `creating`. Your own `livekit-media` firewall is not cluster-owned and must be deleted explicitly, as above.

## Upgrade and rollout note

`terminationGracePeriodSeconds` is 18000 (5 hours): a retiring pod stops accepting new rooms but keeps live calls until they finish. Old and new capacity run side by side for the duration, so budget for double capacity during a rollout.

```bash
helm repo update
helm upgrade livekit livekit/livekit-server --version 1.9.0 -n livekit --values values.yaml
```

There is no rebalancing. A new node only receives newly created rooms, so existing load never moves onto fresh capacity.

The two DOKS-managed `k8s-*` firewalls are removed with the cluster on the same drain lag; do not delete them by hand unless they persist past a couple of minutes.

## Failure signatures

**Call connects, then silence.** Signal works, media does not.

```bash
doctl compute firewall list --format Name,InboundRules | grep 50000-60000
kubectl -n livekit logs -l app.kubernetes.io/name=livekit-server | grep -i "could not resolve external IP"
```

Missing UDP range, or blocked egress to STUN so `use_external_ip` never resolved.

**Pods Pending.** `kubectl -n livekit describe pod -l app.kubernetes.io/name=livekit-server | grep -A10 Events`

- `Insufficient cpu`: the CPU request exceeds node allocatable. See step 1.
- `didn't have free ports for the requested pod ports`: more replicas than nodes. Pool `max-nodes` must be at least `autoscaling.maxReplicas`.
- `didn't match Pod's node affinity/selector`: pool name is not `livekit-pool`.
- `ContainerCreating` with `secret "livekit-turn-tls" not found`: you ran step 8 before step 7.

**HPA reads `cpu: <unknown>/50%` and never scales.** metrics-server is not installed (step 11), so nothing feeds the HPA. `kubectl top nodes` returning `Metrics API not available` confirms it. This is silent: the autoscaling looks configured and does nothing.

**Pod Pending under autoscaling, but no new node ever appears.** The scheduler and both autoscalers are working; the cloud has no droplets to sell. The pod itself only shows `didn't have free ports`, so read the autoscaler instead:

```bash
kubectl -n kube-system get configmap cluster-autoscaler-status \
  -o jsonpath='{.data.status}' | grep -A4 backoffInfo
```

`errorMessage: region has insufficient capacity for pool resize for slug: c-4` means DigitalOcean is out of compute-optimized stock in your region. Nothing in your config is wrong: your scale-up is blocked on external capacity. Mitigations are a pool that allows multiple sizes, warm headroom instead of scaling from tight, or a second region. This is a real production risk with compute-optimized tiers, which are the scarce ones.

**Certificate stuck pending.** `kubectl get challenge -n livekit` and `kubectl describe certificate <name> -n livekit`. A DNS01 challenge stuck `pending` almost always means the Cloudflare token is missing `Zone:Read`. Note a certificate goes `READY=True` only after the challenge clears, which takes 60 to 90 seconds; that is normal, not a hang.

**Two clients in the same room cannot see each other.** Redis is unreachable, usually the TLS setting. Check the `single-node routing` grep from step 8 and `doctl databases firewalls list "$DBID"`.

**Media works from one network but not another.** Restrictive NAT. The client should fall back to ICE/TCP 7881 then TURN/TLS 443. Test both: `nc -vz <node-public-ip> 7881` and the `openssl s_client` check from step 9.
