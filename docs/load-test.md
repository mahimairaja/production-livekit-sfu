# Load testing the SFU: voice-agent traffic shape

Verified against `lk` 2.17.0 and chart `livekit/livekit-server` 1.9.0.

The goal is to find the point where quality degrades on **your** hardware with **your** traffic shape. There is no published LiveKit figure for concurrent 2-party audio sessions per self-hosted node, and the widely-quoted 3,000 number is a benchmark subscriber count from a single large room on a 16 vCPU machine, not a limit.

## 1. Turn on the metrics the CLI cannot give you

The load tester measures no latency, no jitter, and no real packet loss. All of that lives on the server. `values.yaml` sets `livekit.prometheus_port: 6789` for this reason.

Add it **inside** the existing `livekit:` block. A second top-level `livekit:` key renders successfully while silently wiping your keys, redis, and turn config.

You do not need a Prometheus install to read it:

```bash
kubectl -n livekit port-forward svc/livekit-livekit-server 6789:6789
curl -s http://127.0.0.1:6789/metrics | grep "^livekit_room_total"
```

Most metric families do not appear until traffic has flowed, so a sparse scrape at idle is expected, not a misconfiguration.

Do not add 6789 to the node firewall. With `podHostNetwork: true` the chart binds it as a hostPort on the node's public IP, and it is also exposed on the NodePort Service. Port-forward only.

## 2. Generate load

`lk load-test` runs **one room per process**. `--room` is a single string with no loop over rooms, so N concurrent rooms means N processes.

Flags that matter, verified against `lk load-test --help` at 2.17.0:

```
--room NAME                  room name
--audio-publishers NUMBER    participants publishing audio
--subscribers NUMBER         participants subscribing
--duration TIME              1m, 10m
--identity-prefix PREFIX     participant identity prefix
--num-per-second NUMBER      testers started per second (silently clamped to 10)
```

**`--publishers` is an alias for `--video-publishers`, not audio.** Writing `--publishers 2` gives you two simulcast 720p video publishers and a meaningless capacity number.

A 2-participant audio room is `--audio-publishers 1 --subscribers 1`. There is no `--audio-bitrate` flag and no `--rooms` flag.

```bash
#!/usr/bin/env bash
# loadgen.sh N SESSION_SECONDS ROOMS_PER_SEC
set -euo pipefail
ulimit -n 65535
N=${1:-50}; DUR=${2:-600}; RATE=${3:-2}
OUT=$(mktemp -d); echo "logs: $OUT"
for i in $(seq 1 "$N"); do
  lk load-test \
    --room "voice-$(printf '%04d' "$i")" \
    --audio-publishers 1 --subscribers 1 \
    --identity-prefix "lt$i" \
    --duration "${DUR}s" \
    > "$OUT/room-$i.log" 2>&1 &
  sleep "$(echo "scale=3; 1/$RATE" | bc)"
done
wait
grep -hE "Total|could not connect|error" "$OUT"/room-*.log
```

Use `--duration 600s` or longer. A 20-second run tells you nothing about multi-minute voice sessions or the 5-hour drain behaviour.

**Run the generator from droplets outside the cluster, sharded across several boxes.** Measured on one machine, the tester costs roughly two thirds of what the server costs. On one box you will find the client's knee and publish it as the server's.

## 3. Watch the server, four panes

Two prerequisites. `kubectl top` needs **metrics-server**, which DOKS does not install (see the runbook step 11); without it you get `Metrics API not available`. And `watch` is not on macOS by default: either `brew install watch`, or swap `watch -n 5 '<cmd>'` for `while true; do clear; <cmd>; sleep 5; done`.

```bash
# 1. node and pod CPU (needs metrics-server)
watch -n 5 'kubectl top nodes | grep -E "NAME|livekit-pool"; kubectl top pods -n livekit'

# 2. HPA decisions
kubectl get hpa -n livekit -w

# 3. SFU counters: ground truth that the load landed
watch -n 5 'curl -s http://127.0.0.1:6789/metrics \
  | grep -E "^livekit_(room_total|participant_total|track_subscribed_total)\{"'

# 4. room distribution across nodes. DO Valkey is TLS-only on 25061, and its
#    private host is only reachable from inside the VPC (run this from a pod).
watch -n 10 'redis-cli --tls -h "$REDIS_HOST" -a "$REDIS_PASS" --no-auth-warning \
  HGETALL room_node_map | paste - - | awk "{print \$2}" | sort | uniq -c | sort -rn'
```

Pane 4 is the one people skip and need most. Placement is uniformly random by default and there is no rebalancing, so it tells you whether rooms are actually spreading across the pool or piling onto one node. If you can't reach Redis from outside the VPC, `kubectl top pods -n livekit` is a decent proxy: both pods carrying similar CPU means rooms are distributing. A single-node pile-up read as a cluster ceiling is the classic wrong conclusion.

Measured reference from a live run: 25 then 40 concurrent 2-party audio rooms cost ~10 millicores of pod CPU each, linear, split evenly across two nodes. Extrapolated, ~300 rooms before the 50% HPA target trips. Note you cannot reach that from one laptop: at ~40 rooms the generator is already taking two thirds of the server's CPU on the same machine, so to find the real knee you drive from separate droplets, or lower the HPA target to watch the scale-up chain fire (HPA to Pending pod to cluster autoscaler), which is subject to compute-optimized stock actually being available in your region.

## 4. Stopping conditions

Stop at the **last step where all four hold**.

**Quality below EXCELLENT, over 1%.** The enum is POOR=0, GOOD=1, EXCELLENT=2, LOST=3 with histogram buckets `{0,1,2}`. Buckets are cumulative, so the fraction below EXCELLENT is the `le="1"` bucket:

```promql
sum by (le) (rate(livekit_quality_rating_bucket{le="1"}[2m]))
  / sum(rate(livekit_quality_rating_count[2m])) > 0.01
```

Do not use `1 - bucket{le="2"}/count`. That is the LOST fraction, which only trips once connections are being dropped outright, far past the knee.

**p95 outgoing audio packet loss over 1%.** LiveKit spends six histogram buckets between 0 and 1 and then jumps to 5, so their own instrumentation stops caring above 1%.

```promql
histogram_quantile(0.95, sum by (le) (
  rate(livekit_packet_loss_percent_bucket{direction="outgoing",type="AUDIO",source="MICROPHONE"}[2m])))  > 1
```

**p95 outgoing jitter over 30 ms.** For a voice agent this shows up as clipped words and bad turn detection before anything else does.

```promql
histogram_quantile(0.95, sum by (le) (
  rate(livekit_jitter_us_bucket{direction="outgoing",type="AUDIO"}[2m]))) > 30000
```

**Sustained per-node CPU over 60%, or the HPA pinned at maxReplicas.** LiveKit's own benchmark quotes capacity at 80 to 92% CPU. Do not adopt that as an operating point: `targetCPUUtilizationPercentage: 50` exists because voice load arrives as long sessions and a new DOKS node takes minutes to warm.

Every metric carries `node_id` as a const label, so all of these return one series per pod unless you aggregate. Decide whether you are reporting worst-pod or fleet-aggregate and say which. They give different knees.

## 5. Procedure

1. Ramp in steps: 25, 50, 100, 200 concurrent rooms, `--duration 600s` each, five minutes of quiet between steps so the HPA settles.
2. At each step record `livekit_room_total`, `livekit_participant_total`, the four trip-wires, `kubectl top nodes`, HPA replica count, and the room distribution from pane 4.
3. The knee is the last step where all four conditions hold. Report it **per node, with the replica count and droplet size beside it**. A capacity number without the instance type is not a number.
4. Re-run the winning step for 30 minutes or more.

## 6. What this tool cannot tell you

Publish these caveats alongside any number, or do not publish the number.

1. **Publishers never subscribe, so a "2-participant room" is not a call.** Publishers join with autosubscribe off and never subscribe to anything. A real two-way conversation is uplink and downlink on both sides; this models one uplink plus one unrelated downlink. The SFU does roughly **half** the forwarding work of a real call per room, so any per-room capacity number is optimistic by close to 2x. No flag fixes this.
2. **It measures no latency at all.** The per-track record has six fields and none of them is a timestamp. Any published latency figure sourced from this tool is invented. Get latency from `livekit_rtt_ms` and `livekit_forward_latency` server-side.
3. **The `Pkt. Loss` column is not network loss.** It is a client-side jitter-buffer eviction counter that moves when the *tester* is starved of CPU. Use `livekit_packet_loss_percent`.
4. **The `Bitrate` column is RTP payload only.** It excludes 40 bytes of RTP, UDP, and IP headers per packet, about 16 kbps per stream at voice packet rates. Egress-cost projections built on it run roughly 44% low.
5. **The audio is not what your clients send.** Measured around 20 kbps from embedded Opus speech clips, with no RED and no DTX, against a browser default of 48 kbps with both on. The bitrate is a property of the embedded files; there is no flag. LiveKit's docs describing blank synthetic packets are stale, that code path is dead.
6. **`Tracks n/m` under-reads above six publishers.** With the default `--layout speaker` each subscriber subscribes to at most 6 remote participants while the denominator counts all of them. Invisible in a 1-publisher test, which is exactly why it bites the first person who deviates. Cross-check against `livekit_track_subscribed_total`.
7. **The `Error` column is subscriber-side only.** Publisher failures are printed as loose stdout lines and never reach the table, so a room where the publisher never published shows zero errors.
8. **`--num-per-second` silently clamps to 10.** Enforce ramp rate in the driver loop.
9. **A clean-network test cannot find the failure this architecture actually has.** Media goes UDP straight to node public IPs. A test from one region on a good link returns 0% loss and tells you nothing about whether the firewall range is open. Capacity testing and media-path testing are different exercises.
