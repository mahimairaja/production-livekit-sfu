# Self-Host a Production LiveKit SFU on DigitalOcean Kubernetes: Hands-On, Step by Step

I almost paid a per-participant fee for the rest of my life.

That's what managed real-time infra quietly signs you up for. Every concurrent user, forever, on someone else's meter. And for a lot of voice and video products, that bill grows faster than the revenue does.

So I self-hosted the media server instead. Open-source LiveKit, on my own DigitalOcean Kubernetes cluster. Own the media plane, own the data, kill the per-participant tax.

Here's the thing nobody warns you about: a WebRTC media server does not deploy like a normal web app, and if you treat it like one, it will fail in ways that make no sense. This guide is the full production setup, start to finish, with every command and config file. I built and validated all of it against LiveKit's real Helm chart before writing a word. Let's ship it.

## The one idea that makes everything else make sense

Stop. Before any commands, get this, because it explains every weird decision ahead.

In a normal web app, everything goes through the load balancer. You're used to that. **For a WebRTC SFU, that is only half true, and the other half is what trips everyone up.**

Your app splits into two paths. The **signaling** path (WebSocket on port 7880) goes through a load balancer that terminates TLS, so clients connect to `wss://livekit.yourdomain.com`. Normal. Familiar.

But the **media** path, the actual audio and video over UDP ports 50000 to 60000, does not touch the load balancer at all. It goes straight to each node's public IP.

That single fact explains everything. It's why your nodes need **public IPs**. It's why it's **one LiveKit pod per node** with host networking. It's why LiveKit flat-out refuses to run on a private or serverless cluster, because the extra NAT layer breaks the media path. Burn this into your head: signal goes through the load balancer, media goes direct. Everything below is downstream of that.

> **Figure 1, image prompt (gpt-image):** "A clean, minimal technical architecture diagram, flat vector style, white background, muted palette (slate/indigo, teal, one warm amber accent), crisp sans-serif labels, no drop shadows, no clutter. A large rounded container labeled 'DOKS cluster' holding three 'Node' boxes, each containing one 'LiveKit pod (hostNetwork)'. Top path: a user icon → 'DigitalOcean LB' → 'Nginx Ingress (TLS)' → into a pod, this line labeled 'SIGNAL: wss 7880'. Second path: the same user icon → drawn with amber arrows straight to the node public IPs, bypassing the LB, labeled 'MEDIA: UDP 50000-60000 direct to nodes'. A small 'Redis' cylinder connected to all three pods labeled 'shared room state'. Title: 'Signal goes through the LB. Media goes direct.' 16:9."

## Requirements

Don't start until you have these. Half the failed setups are just a missing prerequisite.

You need a **DigitalOcean account with billing on**: DOKS, Managed Valkey, and Load Balancers are all paid, though trial credit gets you going. You need a **domain whose DNS is on Cloudflare**, because you'll point two subdomains at this (`livekit.yourdomain.com` for signal, `turn.yourdomain.com` for TURN) and cert-manager will prove ownership through Cloudflare's API. You need an **email** for Let's Encrypt.

Locally: `helm`, `kubectl`, `doctl` authenticated with your DO token, `jq`, and `lk` (the LiveKit CLI) for proving media flows at the end. I ran this guide end to end on helm 4.2.3, kubectl 1.36, doctl 1.164, lk 2.18.2, and chart `livekit/livekit-server` 1.9.0. You also need a **Cloudflare API token** scoped to your zone with `Zone:DNS:Edit` and `Zone:Zone:Read`, the token cert-manager uses for the DNS challenge. (Domain on DigitalOcean DNS instead of Cloudflare? Use a DO token and the `digitalocean` solver; the shape is identical.)

One hard rule, not a preference: your cluster must be **public**. A private or VPC-only DOKS cluster adds NAT that breaks WebRTC media. Don't fight this one.

And know the cost floor before you commit: a node pool of at least two compute-optimized droplets, one Managed Valkey, and two Load Balancers (one for signal, one for TURN), plus bandwidth that scales with concurrent audio. All-in it ran me about $0.40/hr while up, so a test build you tear down after costs cents. Check DigitalOcean's current pricing for exact numbers, but that's the shape of the bill.

## What you're actually provisioning

Six moving parts, and each one earns its place. A **DOKS cluster** with a compute-optimized node pool, because the SFU is CPU and bandwidth bound, not memory bound. **Redis**, because it's what lets multiple SFU nodes share room state and route calls between each other. **Nginx Ingress** and **cert-manager**, DigitalOcean's path for terminating TLS and auto-issuing certs. **Two domains** and their certs. And **Helm**, which installs the whole LiveKit chart.

That's the shopping list. Now build it.

## Step 1: Cluster and node pool

Compute-optimized droplets, because one LiveKit pod runs per node and it wants real CPU.

```bash
doctl auth init   # paste your DO API token

doctl kubernetes cluster create livekit-prod \
  --region nyc3 --ha=false \
  --node-pool "name=livekit-pool;size=c-4;count=2;auto-scale=true;min-nodes=2;max-nodes=6" \
  --node-pool "name=system-pool;size=s-2vcpu-4gb;count=2"

doctl kubernetes cluster kubeconfig save livekit-prod
kubectl get nodes
```

Two pools, on purpose. `c-4` is 4 vCPU / 8 GB, compute-optimized, and LiveKit gets it to itself. The second pool is where Nginx Ingress and cert-manager live, because if you only create one pool they land on your LiveKit nodes and eat the CPU the SFU is sized for. The pool auto-labels every node `doks.digitalocean.com/node-pool=livekit-pool`, which matters in a second because our config pins LiveKit to exactly that label.

Two things that will bite you here. `max-nodes=6` has to match `autoscaling.maxReplicas` later, for reasons I'll get to in the scaling section. And DOKS reserves CPU and memory on every node for system components, so a `c-4` does not give you 4000m to request. Check before you trust it:

```bash
kubectl get nodes -o custom-columns='NAME:.metadata.name,CPU:.status.allocatable.cpu,MEM:.status.allocatable.memory'
```

And make sure this is a public cluster. Say it with me: private clusters break media.

## Step 2: Nginx Ingress and cert-manager

This is DigitalOcean's supported path, and it's cleaner than the AWS load-balancer-controller dance. Two installs and a cert issuer.

One gap to know before you lean on cert-manager for autoscaling later: **DOKS does not ship metrics-server.** DO manages Cilium, CoreDNS, node-readiness, and GPU drivers, and nothing else, so `kubectl top` and the HPA come up blind until you install it yourself. We do that in the operating section, but flag it now because the autoscaling in the values file is inert without it.

```bash
helm repo add livekit https://helm.livekit.io
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo add jetstack https://charts.jetstack.io
helm repo update

helm install nginx-ingress ingress-nginx/ingress-nginx \
  --set controller.publishService.enabled=true \
  --set controller.nodeSelector."doks\.digitalocean\.com/node-pool"=system-pool

helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager --create-namespace --set crds.enabled=true \
  --set nodeSelector."doks\.digitalocean\.com/node-pool"=system-pool
```

Now the issuer, and the choice here is the part every guide gets wrong, including the first draft of this one.

You have two ways to prove to Let's Encrypt that you own a domain. HTTP01 serves a file on port 80. DNS01 writes a TXT record. Most guides reach for HTTP01 because it's simplest. But your TURN domain **cannot** use HTTP01: TURN gets its own load balancer, and that load balancer exposes 443 only, nothing on 80. Point `turn.yourdomain.com` at it and an HTTP01 challenge has nowhere to land. It fails on first issue, and even if you forced it through, it fails again at renewal on day 60 and TURN dies on day 90.

So TURN must use DNS01. And once one cert needs DNS01, the clean move is to use DNS01 for **both**: one mechanism, one issuer, and a bonus that matters. DNS01 needs no load balancer and no port 80, so both certs issue independently of install order. That kills a deadlock you'd otherwise hit, where the TURN cert can't issue until the TURN load balancer exists, but the pod that creates the load balancer won't start until the cert exists.

DNS01 writes that TXT record through your DNS provider's API, so cert-manager needs a token for wherever your domain lives. Mine is on **Cloudflare**, which is the common case. The token needs two permissions: `Zone:DNS:Edit` to write the record, and `Zone:Zone:Read` to find the zone. That second one is not in Cloudflare's "Edit zone DNS" template, and leaving it off is the single most common way this silently fails at challenge time. Drop this single issuer in `cluster-issuer.yaml`:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    email: you@example.com   # your Let's Encrypt contact, not a Cloudflare credential
    server: https://acme-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      name: letsencrypt-prod-private-key
    solvers:
      # No selector, so this one solver serves every cert: signal and TURN.
      - dns01:
          cloudflare:
            apiTokenSecretRef:
              name: cloudflare-api-token-secret
              key: api-token
```

```bash
kubectl create secret generic cloudflare-api-token-secret -n cert-manager \
  --from-literal=api-token='<your-cloudflare-token>'
kubectl apply -f cluster-issuer.yaml
```

If your domain lives on DigitalOcean DNS instead of Cloudflare, swap the `cloudflare` block for `digitalocean` with a `tokenSecretRef` to a DO token. Everything downstream is the same.

## Step 3: Redis

Two options. In-cluster Redis is cheaper and one more thing to babysit. **DigitalOcean Managed Valkey** is the production answer, because if Redis dies your whole cluster loses its shared brain. Spin one up in the same VPC as your cluster, grab the host, port, and password, and hold them for the config file.

Why does this matter so much? Redis is how your SFU nodes know about each other. Each node reports its stats there, and that's what lets the cluster route a call to the right instance. No Redis, no multi-node. It's the difference between one server and a real cluster.

Here's the part that should scare you: **LiveKit does not error when Redis is unreachable.** It logs one line, `using single-node routing`, and carries on with a local router whose registration calls are no-ops. Every pod becomes its own island. Two clients join room `support-42` behind the load balancer, land on different pods, and each gets their own empty room called `support-42`. Nobody gets an error. The call just silently has one person in it.

So get the connection right, and then go prove it. DigitalOcean's managed databases are TLS-only on port 25061, and LiveKit dials plaintext unless you tell it otherwise, which means the obvious config produces exactly the silent failure above:

```yaml
  redis:
    address: <your-private-redis-host>:25061
    username: default
    password: <redis-password>
    db: 0
    tls:
      enabled: true
      server_name: <your-private-redis-host>
```

One more: leave the eviction policy at `noeviction`. DigitalOcean recommends `allkeys-lru`, which is right for a cache and wrong for this. LiveKit keeps room state and node routing here. Evicted keys mean rooms vanish mid-call.

## Step 4: DNS, the TURN cert, and your API keys

Three quick things that all feed the config.

First, DNS. Get the Nginx load balancer's IP and point your signal domain at it, in your DNS host's dashboard (Cloudflare, for me).

```bash
kubectl get svc nginx-ingress-ingress-nginx-controller \
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}'; echo
# Cloudflare: A record  livekit  ->  <nginx LB IP>,  Proxy status: DNS only (grey cloud)
```

That grey cloud is not a detail. A proxied (orange) record puts Cloudflare in the middle, terminates TLS at Cloudflare instead of your cluster, and breaks your cert. Grey cloud sends traffic straight to the Nginx load balancer where your own Let's Encrypt cert lives. TURN gets its _own_ load balancer once LiveKit is installed, so you'll set `turn.yourdomain.com` (grey cloud again) after Step 6. Note it and move on.

Second, the TURN certificate. Because we chose DNS01 back in Step 2, this is easy, but it's worth seeing the deadlock we sidestepped. The LiveKit pod mounts the TURN cert as a secret, so without it the pod sits in `ContainerCreating` forever. So issue the cert first. But an HTTP01 challenge would need `turn.yourdomain.com` answering on port 80, and the only thing that domain points at is the TURN load balancer, which doesn't exist until you install LiveKit, and listens on 443 only anyway. Cert needs the LB, LB needs the install, install needs the cert. DNS01 walks right past all of it, because a TXT record proves ownership no matter where the A record points, or whether it points anywhere at all. Issue it now, before LiveKit exists:

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: livekit-turn-tls
  namespace: livekit
spec:
  secretName: livekit-turn-tls
  issuerRef:
    name: letsencrypt-prod # the Cloudflare DNS01 issuer from Step 2
    kind: ClusterIssuer
  dnsNames:
    - turn.yourdomain.com
```

```bash
kubectl create namespace livekit
kubectl apply -f turn-cert.yaml
kubectl get certificate -n livekit -w   # Ctrl-C when READY flips to True
```

It goes `True` in about 60 to 90 seconds, and this is also the first real test of your Cloudflare token: cert-manager writes a TXT record, Let's Encrypt reads it, cert-manager deletes it. If it hangs, `kubectl get challenge -n livekit` and check the token has `Zone:Read`. Do not move on until it's `True`, or the install gives you a pod stuck in `ContainerCreating` with `secret "livekit-turn-tls" not found`, and now you know exactly why.

Third, your API keys. These authenticate every client and every server call, so generate your own and never ship someone else's sample.

```bash
echo "API$(openssl rand -hex 6): $(openssl rand -base64 36 | tr -d '\n/+' | head -c 40)"
```

That one line prints an `api_key: api_secret` pair. Copy it into the config next.

## Step 5: The values.yaml, decoded

This is the heart of the whole thing. Every line here is a production decision, so I'm not going to hand you a black box. Here's the file, then what each block actually does.

```yaml
replicaCount: 1

# 5 hours: a retiring pod stops taking new rooms but keeps live calls alive until they end.
terminationGracePeriodSeconds: 18000

livekit:
  port: 7880
  log_level: info
  prometheus_port: 6789 # without this there are no metrics at all
  rtc:
    tcp_port: 7881
    port_range_start: 50000
    port_range_end: 60000
    use_external_ip: true # cloud nodes can't see their own public IP; STUN discovers it
  redis:
    address: <your-redis-host>:25061
    username: default
    password: <your-redis-password>
    db: 0
    tls:
      enabled: true # 25061 is TLS-only; without this Redis silently doesn't connect
      server_name: <your-redis-host>
  keys:
    API60c4779b7d02: <your-generated-secret>
  turn:
    enabled: true
    domain: turn.yourdomain.com # must match the cert from Step 4
    secretName: livekit-turn-tls
    tls_port: 5349
    udp_port: 3478

loadBalancer:
  type: do
  clusterIssuer: letsencrypt-prod # or the Ingress renders with a null issuer
  tls: # and the chart builds Ingress rules by ranging over THIS
    - hosts:
        - livekit.yourdomain.com
      secretName: livekit-signal-tls

turnLoadbalancer:
  enable: true

autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 6 # inert unless the node pool's max-nodes is also 6
  targetCPUUtilizationPercentage: 50 # scale up EARLY, before pods saturate

resources:
  requests: { cpu: 3000m, memory: 4096Mi } # 4000m never schedules on a c-4
  limits: { cpu: 3500m, memory: 5500Mi }

nodeSelector:
  doks.digitalocean.com/node-pool: livekit-pool

podHostNetwork: true
```

Read the important lines. `terminationGracePeriodSeconds: 18000` is five hours, and it's not a typo. A pod being retired stops taking new rooms but keeps live calls alive until they naturally end, because killing a media pod means dropping a room full of conversations. `use_external_ip: true` is mandatory on cloud, or media negotiation silently fails. `podHostNetwork: true` plus the node selector is what enforces one pod per node on your compute pool. And `targetCPUUtilizationPercentage: 50` is deliberate: you scale up _before_ pods max out, because voice load ramps and stays, and a new node takes minutes to warm. Scale early, drain slow.

Then there's `loadBalancer.clusterIssuer` and `loadBalancer.tls`, which look like boilerplate and are not. The chart builds every Ingress rule by iterating over `tls[].hosts`, and pulls the cert-manager annotation from `clusterIssuer`. Leave them out, as most examples do, and the chart renders an Ingress with `rules: null` and an empty annotation. It does not warn you. `helm install` succeeds. `helm template` exits 0. Nothing serves your signal domain and no certificate is ever requested.

That's the general lesson for this chart: it dumps your `livekit:` block into a ConfigMap verbatim with no validation, so a typo, an unknown key, or a missing one all render clean. Never take exit code 0 as proof. Render it and read it:

```bash
helm template livekit livekit/livekit-server --version 1.9.0 \
  --namespace livekit --values values.yaml > /tmp/rendered.yaml
grep -A6 'kind: Ingress' /tmp/rendered.yaml   # must show a real host, not a bare "rules:"
grep -A2 'keys:' /tmp/rendered.yaml           # must still show your API key
```

That second check exists because a duplicate top-level `livekit:` key anywhere in the file silently wins last, wiping your keys, Redis, and TURN config while rendering perfectly.

> **Figure 2, image prompt (gpt-image):** "A clean, minimal technical diagram, flat vector style, white background, muted palette (slate, teal, amber), crisp sans-serif labels, no clutter. Left column: a stylized YAML config block with a few highlighted keys ('use_external_ip', 'rtc ports 50000-60000', 'turn', 'port 7880'). Thin arrows connect each highlighted key to the right column showing where it lands: 'port 7880' → 'Signal via LB', 'rtc 50000-60000' → 'Media direct to node', 'turn' → 'TURN LoadBalancer', 'use_external_ip' → 'STUN discovers public IP'. Title: 'Every knob maps to a path'. 16:9."

## Step 6: Install and verify

The moment of truth.

```bash
helm install livekit livekit/livekit-server \
  --namespace livekit --values values.yaml

kubectl -n livekit get pods -o wide     # confirm ONE pod per node
kubectl -n livekit get svc              # grab the TURN LoadBalancer external IP
```

Two things to check right here. The pods should land **one per node** thanks to host networking. And the `get svc` output gives you the TURN load balancer's IP, so go set that last DNS record now: `turn.yourdomain.com` to the TURN LB IP.

When I rendered this exact config against the real chart, it produced a Deployment, a ConfigMap, a NodePort service for signal, a LoadBalancer service for TURN, an Ingress, and a HorizontalPodAutoscaler, with host networking and the 5-hour grace period all wired in. Signal is a NodePort because it sits behind the Nginx Ingress, which brings its own load balancer. So the two DigitalOcean load balancers on your bill are the Nginx one and the TURN one, not two LiveKit ones.

One more check before you call it done, and it's the one that catches the silent Redis failure from Step 3:

```bash
kubectl -n livekit logs -l app.kubernetes.io/name=livekit-server | grep -i "single-node routing"
```

That must return nothing. If it matches, your pods are islands.

## Step 7: Open the ports

Host networking means the node's own firewall is now in the media path. And here's the trap: DOKS already created two firewalls for your cluster, named `k8s-*`, and **it reverts any change you make to them**. Edit one in the control panel, watch your rules work, then watch them vanish on the next reconcile. DigitalOcean says so plainly: if you need ports outside the NodePort range, create a *new* cloud firewall and attach it to the cluster. Rules across firewalls are additive, so the new one stacks on top of the managed ones.

Attach it by **tag**, never by droplet ID. Autoscaled nodes are new droplets, and a droplet-ID rule leaves every node you add uncovered, which is a wonderful bug: it works fine until you get busy enough to scale.

```bash
CID=$(doctl kubernetes cluster get livekit-prod --format ID --no-header)

doctl compute firewall create --name livekit-media --tag-names "k8s:${CID}" \
  --inbound-rules "protocol:udp,ports:50000-60000,address:0.0.0.0/0,address:::/0 protocol:tcp,ports:7881,address:0.0.0.0/0,address:::/0 protocol:udp,ports:3478,address:0.0.0.0/0,address:::/0 protocol:tcp,ports:5349,address:0.0.0.0/0,address:::/0" \
  --outbound-rules "protocol:tcp,ports:all,address:0.0.0.0/0,address:::/0 protocol:udp,ports:all,address:0.0.0.0/0,address:::/0"
```

What each one is for:

- `7881/tcp`: ICE/TCP, the fallback for clients who can't do UDP
- `3478/udp`: TURN/UDP, doubles as STUN
- `5349/tcp`: TURN/TLS
- `50000-60000/udp`: the WebRTC media range, the big one

80 and 443 aren't in the list because they ride the load balancer to NodePort path, which DOKS manages for you. And leave outbound wide open: `use_external_ip` needs to reach a STUN server to discover the node's public IP, and if it can't, media negotiation fails for a completely different reason that looks identical.

Miss the UDP range and here's the tell: calls connect, then there's total silence, because signal made it through 443 and media had nowhere to land. If you ever see "connects but no audio," check this first.

## Step 8: Prove it works

```bash
curl -s https://livekit.yourdomain.com | head    # signal endpoint answers
```

That only proves signal. A Running pod and a green curl both prove signal. Media is the thing that breaks, so test media, from outside the cluster:

```bash
export LIVEKIT_URL=wss://livekit.yourdomain.com
export LIVEKIT_API_KEY=APIxxxxxxxxxxxx
export LIVEKIT_API_SECRET=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

lk load-test --room media-proof --audio-publishers 1 --subscribers 1 --duration 30s
```

You want the `Total` row to show `Tracks` as `1/1`, a non-zero `Bitrate`, and `Total Pkt. Loss` at `0 (0%)`. Bitrate is bytes a subscriber genuinely received, and it is the only number here that proves the UDP path to your node IPs is open. `0/1` with no bitrate is exactly the "connects then silence" failure, and it means go back to Step 7.

One flag trap while you're here: `--publishers` is an alias for `--video-publishers`, not audio. Use `--audio-publishers` or you'll be testing 720p simulcast.

## Operating it without 3 a.m. pages

Shipping is step one. Living with it is the rest.

**Rollouts are slow on purpose.** That 5-hour grace period means when you `helm upgrade`, old and new pods run side by side until the old ones' calls drain. Budget for running double capacity during a deploy. That's not a bug, it's the price of never dropping a live call.

```bash
helm repo update
helm upgrade livekit livekit/livekit-server -n livekit --values values.yaml
```

**First, give the autoscaler eyes.** DOKS ships no metrics-server, so out of the box your HPA reads `cpu: <unknown>/50%` and never scales. The autoscaling you carefully configured does nothing. Install it, and pin it to the system pool while you're at it:

```bash
helm repo add metrics-server https://kubernetes-sigs.github.io/metrics-server/ && helm repo update
helm install metrics-server metrics-server/metrics-server -n kube-system \
  --set nodeSelector."doks\.digitalocean\.com/node-pool"=system-pool
```

DOKS kubelet certs validate, so you don't need the `--kubelet-insecure-tls` flag that a lot of clusters require. Give it a minute, then `kubectl top nodes` returns real numbers and the HPA's `<unknown>` flips to a live percentage.

**Autoscaling posture: up fast, down slow.** You already set the scale-up threshold low at 50%. Match it with slow scale-down, because a node can't leave until its calls finish, and thrashing capacity down then back up strands conversations. Voice load isn't spiky the way web requests are. A surge of calls is a surge of multi-minute sessions, so it arrives and stays.

**The HPA doesn't actually add capacity, and this surprises people.** It has no idea how many nodes you have. It reads CPU, decides it wants more replicas, and asks for them. Those replicas collide on host ports with the pods already running, so they land in `Pending`, and it's the DigitalOcean *cluster* autoscaler that notices a Pending pod and adds a node. Two autoscalers in a trench coat. Which means `maxReplicas: 6` is a dead number unless the node pool's `max-nodes` is also 6: past the pool ceiling, replicas just sit Pending forever and nothing tells you.

**And even with headroom, the cloud can say no.** I drove the autoscaler until it fired for real: HPA wanted a third pod, the pod went Pending on the host-port conflict, the cluster autoscaler called the DO API to add a node, and DigitalOcean answered `422: region has insufficient capacity for pool resize for slug: c-4`. Not an account limit, not my config, just no compute-optimized droplets for sale in that region at that moment. The pod stayed Pending, and the only place the truth showed up was the `cluster-autoscaler-status` configmap, not the pod, not the HPA. Compute-optimized is exactly the scarce tier, so "scale up" can quietly mean "Pending forever." Plan for it: allow more than one size in the pool, keep warm headroom instead of scaling from tight, or spread across regions.

**And nothing rebalances.** LiveKit picks a node when a room is created and the room stays there for its whole life. There is no migration in the open-source server. A node you add receives *new* rooms only, so the load that's already hurting you never moves. That's the real reason to scale early: you're not adding capacity to the busy node, you're adding somewhere for the next call to go.

**Watch the right signals, which means turning them on first.** The chart renders no metrics port unless you set `livekit.prometheus_port`, and `serviceMonitor` does nothing without it. Once it's on you get what actually matters: `livekit_room_total` and `livekit_participant_total` for load, and `livekit_rtt_ms`, `livekit_jitter_us`, and `livekit_packet_loss_percent` for quality, all labelled by direction and node. Those last three are the ones that tell you a voice agent is clipping words before a user does. Note there is no `livekit_node_load` metric, despite it appearing in a lot of dashboards: node load lives in an internal structure LiveKit publishes to Redis for routing, and it is never exported.

## The limits, stated honestly

Self-hosting is the right call, but know what you bought.

A self-hosted LiveKit deployment is a **single-home SFU**: a room must fit on one node, and it stays on that node. That's a real ceiling for a giant broadcast and a non-issue for voice agents, where rooms are two participants.

You'll see "3,000 participants" quoted as the limit. It isn't a limit. It's one row of LiveKit's benchmark page: 10 publishers and 3,000 subscribers in a single audio room on a 16 vCPU machine at 80% CPU. The number appears nowhere in the source as a bound, the page's own reproduction command says 1,000, and a LiveKit maintainer has said outright that there are no artificial limits and the figure may be out of date. More to the point, it's the wrong shape entirely for voice: one enormous room is nearly the opposite of a thousand two-person ones. There is no published figure for concurrent 2-party sessions per self-hosted node, which means the only honest number is the one you measure on your own droplets.

Worth knowing what the fan-out math actually says, because it's why voice is the easy case. In a room where everyone publishes, the SFU forwards N streams in and N(N-1) out: the cost is quadratic, which is what makes big meetings expensive. A 2-person room is 2 in and 2 out. The quadratic term vanishes and cost goes roughly linear in concurrent sessions. Also worth knowing: none of the clever video optimizations help you. Simulcast, dynacast, and adaptive stream are video-only, and congestion control never pauses an audio track. Every subscribed audio stream is forwarded at full rate, always.

I measured it rather than guess. Driving 25 then 40 concurrent 2-party audio rooms at real Opus bitrate, each room cost about **10 millicores** of pod CPU, dead linear across that range, and rooms spread evenly across both nodes (LiveKit's default placement is random, which averages out). At ~10m per room, a `c-4` reaches the 50% HPA trigger somewhere around 150 rooms, so this two-node cluster would carry roughly **300 concurrent voice sessions before it even scales**. Your own number will differ with bitrate and hardware, but the shape holds: audio-only 2-party rooms are cheap, and the media plane is nowhere near your first ceiling.

And the honest punchline for a voice agent platform: **the SFU is usually not what runs out first.** Your agent workers do, and they're a separate tier that should live on a separate node pool. LiveKit's own guidance is roughly 4 cores and 8 GB per agent server for 10 to 25 concurrent jobs, and that measurement doesn't even include STT, an LLM, or TTS. Size the SFU with the math above, then go find your real ceiling upstream.

It's also **single-region** as built here. True multi-region with geo-routing is a separate, more advanced setup, and worth being precise about what you're missing: open-source LiveKit places whole *rooms* in a region. It never routed individual participants to a nearby edge, so you're not losing that, because it was never there. Live migration and multi-home sessions that span data centers are LiveKit Cloud features and none of that machinery is in the open-source server. Don't plan capacity as if it is.

And you now own the SFU, the node pool, the Redis, and the upgrades. The trade you made is per-participant fees and a managed control plane, in exchange for control over your data, your network, and your cost curve. That trade is worth it at steady volume with a team that can operate infra. Below that, you might be paying in on-call hours for control you're not using yet.

## Ship it

You now have a production LiveKit SFU on DigitalOcean: public cluster, compute-optimized pool, Nginx and cert-manager for TLS, Managed Valkey for multi-node routing, TURN for the hard networks, autoscaling tuned to scale early and drain slow, and every port open on the right path. Signal through the load balancer, media straight to the nodes.

Your homework: spin up the cluster and get to a green `curl` on your signal endpoint today. Everything after that is tuning. The hard part was never the deployment. It was understanding that media takes a different road than signal, and now you do.
