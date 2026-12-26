# 005 — Slow Scan vs sigwood: Pattern Beats Rate

**Tools:** `netrecon --delay` (offense) · `tcpdump` + `Zeek` (capture) · `sigwood` (defense)
**ATT&CK:** [T1046 — Network Service Discovery](https://attack.mitre.org/techniques/T1046/)
**Date:** 2026-12-25

---

## Objective
Write-up #003 showed that throttling a scan defeats my rate-based Sigma rule
(`port_scan_burst`). This tests the same throttled scan against sigwood's
pattern-based scan detector — does it still fire?

**Answer: yes.**

## Environment
- **Attacker:** Kali Linux (`10.0.2.15`)
- **Target:** `scanme.nmap.org` (`45.33.32.156`)
- **Scan:** 100 ports, `-d 3` (3 seconds between attempts, ~5 minutes total)
- **Capture:** `tcpdump` on `eth0`
- **Detection:** sigwood 1.2.1 (Docker)

## The scan

```bash
python3 netrecon.py scanme.nmap.org -p 1-100 -d 3 -o ~/purple-loop/slow-scan.json
```
Throttled to one port every 3 seconds. In any 1-minute window, only ~20
ports are touched — right at the port_scan_burst threshold, mostly under it.

Result
sigwood's scan detector fired:
```bash
scan - 1 finding · 1 high
high    10.0.2.15  → 45.33.32.156  vertical  100% no normal close seen  100 ports
```
Same finding shape as the fast scan in write-up #004: vertical scan, 100%
no normal close, 100 ports. The throttling did not evade it.

Why sigwood caught it but the Sigma rule didn't
Detector	Design	Throttled scan
port_scan_burst (Sigma)	Rate-based: >20 ports in 1m	 Missed
slow_scan (Sigma)	Total-based: >50 distinct ports in 10m	 Caught
sigwood scan	Pattern-based: connection shape (vertical, no normal close)	 Caught
The lesson: detector design matters more than thresholds. A rate-based
rule is trivially evaded by pacing. A pattern-based detector looks at the
shape of the traffic — one source hitting many ports with no completed
handshakes — and pacing doesn't change that shape.

What I'd improve
Evasion side: randomize the delay (1–6s) and shuffle port order.
Pattern-based detection may still catch it, but it's worth testing whether
the "vertical" classification depends on sequential port numbers.

Detection side: combine rate + total + pattern into a single rule with
multiple conditions — catch fast scans, slow scans, and shape-based scans
in one place.

Capture side: run the capture from the target's ingress perspective to
see what the defender actually sees in conn.log, not what the attacker sends.

Files
Offense: rogonzo/netrecon

Detection tool: sigwood

Prior write-ups: #003 slow-scan evasion, #004 real scan detection

## Follow-on — custom sequential detector

The built-in `scan` detector catches scan *shape* (vertical, no normal close).
To catch scan *ordering* — ports visited in near-sequential order — I added a
custom detector to a fork of sigwood:

- Fork: [rogonzo/sigwood](https://github.com/rogonzo/sigwood)
- Detector: `sigwood/detectors/sequential.py`
- Logic: for each (src, dst) pair, sort distinct destination ports and check
  that ≥80% of consecutive pairs are within 2 ports of each other. A sequential
  scanner (netrecon 1-100) trips this; a randomized scan does not.
- Result on the slow-scan capture: **fires** on `10.0.2.15 → 45.33.32.156`
  (100 ports, sequential ratio ≈ 1.0).

This is the third detector design in the portfolio:
rate-based (`port_scan_burst`), total-based (`slow_scan`), shape-based
(sigwood `scan`), and now order-based (`sequential`).
