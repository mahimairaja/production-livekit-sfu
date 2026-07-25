# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A tutorial-authoring project, not a system anyone operates. The subject is: deploy an open-source LiveKit SFU (`livekit-server`) on DigitalOcean Kubernetes, then scale it, then understand what actually limits concurrency.

There is no application code, no build system, no test suite, and no package manager (the `.gitignore` is a stock Python template and does not reflect the contents). Only `README.md`, `LICENSE`, and `.gitignore` are tracked. Anything untracked in the working tree is draft material: do not commit it, and do not treat it as repository structure.

## The bar for anything that goes in the tutorial

Readers copy-paste this into real clusters and get billed for real droplets, so the standard is higher than for personal notes.

- Run or render every command before publishing it. `helm template` exiting 0 is not validation; assert on the rendered output.
- Every number carries a primary source (LiveKit docs, `livekit/livekit` source, `livekit/livekit-helm`, or DigitalOcean docs) or it gets cut. Most "participants per node" figures in circulation are blog folklore.
- When no sourced number exists, say "benchmark your workload" rather than inventing one. That is LiveKit's own position.
- Version-check before asserting. Behavior differs across `livekit-server` app versions, and the tutorial pins chart v1.9.0.

## Verified live (2026-07-25 end-to-end deploy on nyc3)

The whole runbook was executed on a real cluster and torn down. What that run pinned down, and which the docs now reflect:

- **DNS/certs use Cloudflare DNS01, one issuer.** `cluster-issuer.yaml` is a single `letsencrypt-prod` with a `cloudflare` solver (no selector) serving both signal and TURN certs. DNS01 for both removes the cert/LB/install deadlock entirely. The Cloudflare token needs `Zone:DNS:Edit` AND `Zone:Zone:Read` (the second is not in the "Edit zone DNS" template and fails silently at challenge time if missing). A DO-DNS reader swaps the solver to `digitalocean`. Cert issues in 60-90s.
- **DOKS does not ship metrics-server.** Without it `kubectl top` is dead and the HPA reads `cpu: <unknown>/50%` and never scales. Install the sigs chart; DOKS kubelet certs validate so no `--kubelet-insecure-tls`. This is a required step, not optional.
- **`c-4` exists only in some regions** (`ams3 blr1 lon1 nyc1 nyc3 sfo2 sgp1`), and only `c-2`/`c-4` are compute-optimized. `tor1` has none. The API error `422 insufficient capacity for slug: c-4` reads transient but is permanent for a region without the tier.
- **Autoscaling can fail on cloud stock.** Even with pool headroom, the cluster autoscaler's node request can get `422 region has insufficient capacity for pool resize`. The pod stays Pending; the only place the reason surfaces is the `cluster-autoscaler-status` configmap. Compute-optimized is the scarce tier.
- **Measured numbers:** `c-4` allocatable is 3890m (cilium+coredns take ~410m, so ~3480m schedulable); a 3000m request fits, 4000m never schedules. Each concurrent 2-party audio room costs ~10 millicores, linear from 25 to 40 rooms, so ~300 sessions before this 2-node cluster scales. Placement is random and evens out with room count.
- **doctl gotchas:** `--format VPCUUID` returns `<nil>` (use `jq -r '.[0].vpc_uuid'`); `watch` is not on macOS (use a `while` loop); teardown droplet/firewall deletion is async (~1-2 min drain, not a leak).

## The invariant everything else follows from

Signal and media take different network paths:

- **Signal**: WebSocket on 7880, through the DigitalOcean load balancer and Nginx Ingress, TLS terminated there.
- **Media**: UDP 50000-60000, straight to each node's public IP, bypassing the load balancer entirely.

Downstream consequences, none of which should be "simplified" without understanding what breaks:

- **Any node can terminate signal.** A node that does not host the room acts as a signaling bridge and proxies to the node that does (docs.livekit.io/home/self-hosting/distributed). Round-robin L7 in front of 7880 is correct. Session affinity is not needed. Media still goes direct to the hosting node.
- **Public cluster only.** Private or VPC-only DOKS adds NAT in the media path. Clients ICE directly to node IPs, so those IPs must be routable.
- **`rtc.use_external_ip: true`.** Cloud nodes cannot see their own public IP, so LiveKit discovers it via STUN. Without it, signal looks healthy and media negotiation fails.
- **`podHostNetwork: true` is what pins one pod per node.** With `hostNetwork`, Kubernetes promotes every declared `containerPort` to the same `hostPort` (`SetDefaults_Pod` calling `defaultHostNetworkPorts`). The chart never writes a hostPort; the scheduler still treats 7880/7881/3478/5349 as claimed on that node. Host networking also puts the node firewall in the media path.
- **The UDP media range is invisible to the scheduler.** No hostPort is declared for `port_range_start/end`. One-pod-per-node rests entirely on the ports above. Disabling hostNetwork produces a bind-time failure inside the container, not a scheduling failure.
- **Firewall rules go on the node firewall, not the load balancer**: 7881/tcp, 3478/udp, 5349/tcp, 50000-60000/udp. (80 and 443 ride the LB to NodePort path DOKS already manages.) Omitting the UDP range is the signature failure: the call connects, then total silence.
- **DOKS reverts manual edits to its own `k8s-*` firewalls.** The supported path, in DigitalOcean's words, is to create a separate cloud firewall and associate it with the cluster; rules across firewalls are additive. Attach it by tag (`k8s:<cluster-id>`), never by droplet ID, or autoscaled nodes come up uncovered.
- **Outbound must stay open.** `use_external_ip` reaches a STUN server to discover the node's public IP. Blocked egress fails media negotiation in a way that looks identical to a missing inbound rule.
- **Managed Valkey on port 25061 is TLS-only**, and LiveKit dials plaintext unless `redis.tls.enabled: true` is set. The failure is silent (see below), so this one line is load-bearing.
- **The TURN certificate must use a DNS01 issuer.** HTTP01 cannot work: the pod mounts the TURN secret and will not start without it, but the TURN LoadBalancer that the domain must point at is only created by the install and exposes 443 with nothing on 80. Cert needs LB, LB needs install, install needs cert. DNS01 breaks the cycle because it validates with a TXT record regardless of where the A record points, so the cert can be issued before the LB exists. HTTP01 would also fail every renewal at day 60.
- **Embedded TURN needs its own LoadBalancer and its own certificate**, separate from the ingress cert, because LiveKit terminates TURN/TLS in-process.
- **UDP mux (`rtc.udp_port`) is the documented alternative** to the port range and collapses the firewall surface to one port. `port_range_start`/`end` must be unset for it to take effect. The tutorial does not use it; worth mentioning as the road not taken.

## What the chart actually renders

`livekit/livekit-server` 1.9.0 produces a Deployment, a ConfigMap, a **NodePort** Service for signal, a **LoadBalancer** Service for TURN, an Ingress, and an HPA. Signal is NodePort because it sits behind the Nginx Ingress, which brings its own load balancer. The two DigitalOcean load balancers on the bill are the Nginx one and the TURN one, not two LiveKit ones. Chart 1.9.0 is the latest published; the values schema is identical to master's 1.11.0, so key paths are stable.

Chart behaviors that bite silently:

- **The Ingress needs `loadBalancer.clusterIssuer` and `loadBalancer.tls[].hosts`.** The template emits `cert-manager.io/cluster-issuer` from the former and builds every rule by ranging over the latter. Omit them and the render is a null issuer annotation with `rules: null`: no host, no backend, no TLS, no certificate, and no error.
- **The chart does not validate config.** The ConfigMap is `toYaml .Values.livekit` with no filtering, so chart-only keys and typos are forwarded verbatim into `config.yaml`, and the Deployment runs with `--disable-strict-config`. Render *and* boot a pod after adding any key under `livekit:`.
- **A duplicate top-level `livekit:` key silently wins last**, wiping `keys`, `redis`, and `turn` while still rendering successfully and exiting 0. Always grep the rendered ConfigMap for the API key after editing.
- **`storeKeysInSecret.enabled: true` moves the key out of the ConfigMap but breaks rotation.** The pod's config checksum annotation hashes only the ConfigMap, so a key change produces a byte-identical Deployment and no rollout, and the key is mounted with `subPath`, which does not receive updates. Not used here: the shipped key is a published sample. If it is ever enabled, document that rotation needs an explicit `kubectl rollout restart` and that the restart drains over the 5 hour grace period.

## Scaling model

- **The unit of scale is the node**, because hostPort pinning makes replica count equal node count.
- **The HPA is capacity-blind.** It writes a replica count from a CPU metric knowing nothing about nodes, host ports, or pool limits. Surplus replicas conflict on host ports, go `Pending`, and the DOKS cluster autoscaler is what converts a Pending pod into a node. At the pool's max nodes they stay Pending forever. `autoscaling.maxReplicas` is meaningless unless the node pool's max node count matches it. This pairing is the single most important thing to explain in the scaling section.
- **HPA utilization is measured against the CPU request**, not the limit (`type: Utilization`).
- **DOKS reserves CPU and memory on every node**, so allocatable is well below the droplet's advertised size. A 4000m request never schedules on a `c-4` (pods sit `Pending` with `Insufficient cpu`). The shipped values request 3000m for this reason. Always check `.status.allocatable.cpu` on a live node before changing it.
- **Nginx Ingress and cert-manager need their own node pool.** A single-pool cluster puts them on the LiveKit nodes, contending for the CPU the SFU is sized for and defeating the dedicated-pool premise.
- **Placement is uniformly random by default.** Defaults are `kind: any` and `sort_by: random`; the selector filters on `State == SERVING` plus stats freshness, then picks a random node. Load is not consulted until `node_selector.kind` is set to `sysload`, `cpuload`, or `regionaware`. The `sysload_limit: 0.7` and `0.5` values shown in the config sample and distributed doc are examples, not defaults.
- **`sysload_limit` is a soft preference.** The filter keeps the low-load subset only if that subset is non-empty; otherwise it returns every node. Nothing rejects a room for load.
- **Rooms stick to their node and there is no rebalancing.** The selector runs only at room assignment. A newly added node receives new rooms only. That, plus multi-minute voice sessions and node warm-up time, is the real argument for scaling up early: existing load cannot be moved onto fresh capacity.
- **Draining is graceful.** On SIGTERM a node enters draining mode, keeps active rooms, still admits participants into those rooms, and stops receiving new rooms. `terminationGracePeriodSeconds: 18000` (5 hours) means `helm upgrade` runs old and new capacity side by side, so a rollout costs double capacity.
- **`replicaCount` is dead when autoscaling is enabled**; the template omits `replicas` entirely.

## Concurrency model

- **The unit of load is forwarded tracks, not participants.** LiveKit names three drivers: tracks published, number of subscribers, and data sent to each subscriber. Server accounting matches (`NumTracksIn`/`NumTracksOut`); `NumClients` feeds no limit at all.
- **Fan-out math.** With autosubscribe on, an N-person room where everyone publishes one track costs N in and N*(N-1) out. A 2-participant voice agent room is 2 in and 2 out: the quadratic term is absent, so node cost is roughly linear in concurrent sessions. This is the central point of the concurrency section, and it is why conference-room intuition misleads for voice agents.
- **No transcoding.** The SFU forwards packets without decoding, so cost is forwarding plus per-connection crypto, not media processing.
- **Audio gets nothing from the video optimizations.** Simulcast, dynacast, and adaptive stream are video-only. Congestion control never pauses an audio downtrack (the stream allocator returns early for non-video). Every subscribed audio track is forwarded at full rate.
- **The only thing that rejects a join is `room.max_participants`**, which defaults to unlimited. `limit.num_tracks` is not enforced by default despite the config sample's "400 tracks per CPU" comment, and when set it gates admission of new rooms to a node, not tracks inside existing rooms.
- **The binding tier is usually the agent workers, not the SFU.** LiveKit's guidance is roughly 4 cores and 8GB per agent server handling 10-25 concurrent jobs, and that measurement excludes STT, LLM, TTS, and turn detection. Agent workers register outbound and expose no inbound ports, so they belong on a separate pool. Putting them on the LiveKit pool would saturate node CPU first and make the whole SFU model irrelevant.
- **Metrics worth scraping**: `livekit_room_total` and `livekit_participant_total` for load, `livekit_rtt_ms`, `livekit_jitter_us`, and `livekit_packet_loss_percent` for quality. Despite the `_total` suffix the track counters are current-value gauges. Nothing is exported unless `livekit.prometheus_port` is set; `serviceMonitor` alone does nothing. Every metric carries `node_id` as a const label, so PromQL must aggregate (`sum by (le)`) or it returns one series per pod.
- **`lk load-test` numbers are optimistic by close to 2x.** Its publishers join with autosubscribe off and never subscribe, so a "2-participant room" is one uplink plus one unrelated downlink, not a two-way call. It also measures no latency at all (the per-track record has no timing field), its `Pkt. Loss` column is a client-side jitter-buffer eviction counter rather than network loss, and its `Bitrate` is RTP payload only, excluding about 16 kbps per stream of header overhead. See `load-test.md` for the full caveat list before publishing any figure from it.

## Verification

```bash
helm repo add livekit https://helm.livekit.io && helm repo update
helm template lk livekit/livekit-server --namespace livekit \
  --version 1.9.0 --kube-version 1.31.0 -f <values-file> > /tmp/rendered.yaml
```

Then assert, because the chart accepts almost anything:

- Ingress `spec.rules` is not null and the `cert-manager.io/cluster-issuer` annotation is not null.
- Deployment has `hostNetwork: true` and the intended `terminationGracePeriodSeconds`.
- No API key appears in ConfigMap `data["config.yaml"]`.
- Every key added under `livekit:` is a real field in `livekit/livekit` `pkg/config/config.go`.

Live cluster checks:

```bash
kubectl -n livekit get pods -o wide                              # one pod per node
kubectl -n livekit get hpa                                       # current vs target utilization
kubectl -n livekit get events --field-selector reason=FailedScheduling
kubectl -n livekit logs <pod> | grep -i "single-node routing"    # must return nothing
doctl kubernetes cluster node-pool list <cluster>                # max nodes must cover maxReplicas
```

Routing state, from inside the VPC: `HGETALL room_node_map` (room to node) and `HKEYS nodes` (one entry per live node). A one-entry `nodes` hash means the replicas are islands.

For any per-node capacity figure: `lk load-test` shaped like production (many 2-participant audio rooms, real Opus bitrate, both sides unmuted) against the actual pool. Nothing else yields a defensible number.

## Claims that are false, and must not be published

These are all in circulation and several appear in LiveKit's own docs or config comments:

- **"Around 3,000 participants per room" is not a limit.** It is a benchmark subscriber count from one audio-only room on a 16 vCPU machine (10 publishers, 3000 subscribers). The number appears nowhere in the source as a bound, the benchmark page is undated and tied to no server version, its own reproduction command says 1000, and a LiveKit contributor states "there are no artificial limits and the 3k number may be out of date." Cite it as a benchmark result with those caveats, or omit it.
- **No published LiveKit figure exists for concurrent 2-party sessions per self-hosted node.** The benchmark measures one large room, which is the opposite traffic shape.
- **There is no `livekit_node_load` Prometheus metric.** Node load exists only inside an internal protobuf published to Redis for routing. Any dashboard or autoscaler keyed on it is keyed on nothing.
- **"400 tracks per CPU, up to 8000" is not implemented.** It is a stale comment in the config sample describing behavior the server does not have.
- **Missing Redis does not error.** It silently downgrades to a local router whose registration methods are no-ops. Two clients joining room X behind the load balancer land on different pods and each gets its own room X, with no error at join time. This is the most dangerous misconfiguration in a multi-replica deploy and deserves its own callout in the tutorial.
- **The default node selector does no load balancing.** Random over available nodes.
- **`node_selector.algorithm` does not exist at app version v1.9.0.** Setting it does nothing or fails config parse.
- **Live migration, multi-home sessions, and SFU-to-SFU relay are LiveKit Cloud only.** None of that machinery is in the open-source server. A room cannot span nodes: it must fit on one.
- **Open-source multi-region places whole rooms in a region.** It never routes participants to a nearest edge, so a single-region deploy is not missing per-participant edge routing. It never existed in OSS.
