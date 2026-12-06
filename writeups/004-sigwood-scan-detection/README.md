# 004 — Real Scan Detection with sigwood

**Tools:** `netrecon` (offense) · `tcpdump` + `Zeek` (capture) · `sigwood` (defense)
**ATT&CK:** [T1046 — Network Service Discovery](https://attack.mitre.org/techniques/T1046/)
**Date:** 2026-12-06

---

## Objective
Run a port scan with my own tool, capture the traffic, convert it to Zeek
logs, and verify that sigwood's `scan` detector fires on the real capture —
not synthetic data.

This is the same purple-team loop as write-up #001, but with a real
network capture instead of ufw logs.

## Environment
- **Attacker:** Kali Linux (`10.0.3.15`)
- **Target:** `scanme.nmap.org` (`45.33.32.156`) — a host that explicitly
  allows authorized scans
- **Capture:** `tcpdump` on `eth1`
- **Log conversion:** Zeek (Docker container)
- **Detection:** sigwood 1.2.0 (Docker container)

## Step 1 — Capture the scan
```bash
Terminal 1:
sudo tcpdump -i eth1 -w ~/netrecon_capture.pcap

Terminal 2:
python3 netrecon.py scanme.nmap.org -p 1-100 -o ~/scan.json
```
After the scan, stop the capture (Ctrl+C). Result: 225 packets, 19 KB pcap.

Step 2 — Convert to Zeek logs
```bash
docker run --rm -v /home/kali:/data -w /data zeek/zeek:latest \
  zeek -C -r netrecon_capture.pcap
```
This produces conn.log (165 connection records) and dns.log.

Step 3 — Detect with sigwood
```bash
mkdir -p ~/zeek-logs
cp ~/conn.log ~/dns.log ~/zeek-logs/
docker run --rm -it -v /home/kali/zeek-logs:/logs python:3.11-slim \
  bash -c "pip install sigwood && sigwood /logs"
```
Result
```bash
scan - 2 findings · 2 high
high    45.33.32.156  → 10.0.3.15     vertical  100% no normal close seen   60 ports
high    10.0.3.15     → 45.33.32.156  vertical  98% no normal close seen   100 ports
```
sigwood detected vertical scanning in both directions:

My scan (10.0.3.15 → 45.33.32.156): 100 ports, 98% no normal close
(SYN with no response — the scan signature)

The target's responses (45.33.32.156 → 10.0.3.15): 60 ports,
100% no normal close

The "no normal close" pattern is what separates a scan from normal
traffic: real connections complete a TCP handshake and close cleanly;
scan attempts hit closed ports and never establish.

Why this matters
This is the same loop as write-up #001, but with a real pcap instead of
synthetic logs. The detector saw the actual network traffic my tool
generated and flagged it as a scan — no assumptions, no simulated data.

What I'd improve
Attack side: run netrecon -d 3 (throttled) and see if sigwood
still catches it. The scan detector uses port-count thresholds, so
a slower scan may evade it — same question as write-up #003.

Detection side: add a custom detector for sequential port scans
(ports 1,2,3,4...) rather than just "many ports in a window."

Capture side: run the capture from the target's perspective
(ingress) rather than the attacker's, to see what the defender
actually sees in conn.log.

Files
Offense: rogonzo/netrecon

Detection tool: sigwood
