# Port_scanner

A tiny Python port scanner - one of the first things I wrote while
teaching myself networking and cybersecurity.

> **Note:** this standalone script is also part of the current QuantumCat SOC Toolkit v1.4, built and available for $25 one-time, source included.

## What it does

Run it, type in an IP address or hostname, and it does a TCP connect
scan, printing each port's service name, whether it's **open**,
**closed**, or **filtered**, and how long the answer took. Three scan
profiles: **quick** (25 well-known ports), **standard** (top 100), and
**deep** (top 1000), or use `--full` for every port from 1 to 65535, backed by a service-name table of about 285
entries. Standard library only - no dependencies. Still readable in
one sitting, which makes it a decent learning artifact.

```bash
python3 Port_scanner                     # it asks for a target (quick profile)
python3 Port_scanner 127.0.0.1           # or give it one directly
python3 Port_scanner 127.0.0.1 --banner  # also grab service banners
python3 Port_scanner 127.0.0.1 --profile standard   # top 100 ports
python3 Port_scanner 127.0.0.1 --profile deep       # top 1000 ports
python3 Port_scanner 127.0.0.1 --full    # all ports 1-65535, threaded, progress, Ctrl+C cancels, open ports only
```

**Full scan.** `--full` scans every port from 1 to 65535 with 256 threads. Progress is shown while it runs, Ctrl+C cancels and lists the open ports found so far, and the final report lists open ports only (closed and filtered ports are counted in the summary). Full scans do not retry silent ports, so a filtered result in a full scan is less certain than in a profile scan.

**Only scan machines you own or have explicit permission to test.**
Start with `127.0.0.1` - your own machine is the intended target.

## October 2026 script update (current toolkit: v1.4)

This script is part of the current QuantumCat SOC Toolkit v1.4, which is built and includes the full-port scan described above. What changed in this script in the October 2026 round:

- **Scan profiles.** Quick 25 / standard 100 / deep 1000 instead of
  one fixed list of 25, with service names for everything scanned.
- **"Filtered" has to be earned now.** A port that doesn't answer
  gets one retry at a longer timeout before it's labelled filtered.
  The old single quick pass could mislabel slow or firewalled
  services; a refusal (closed) still answers instantly and never
  retries.
- **Per-port latency.** Every result shows how long the port took to
  answer, in milliseconds - fast-refused and slow-refused are
  different stories, and now you can see which one you're looking at.
- **Risky-port callouts.** When an open port is one that's commonly
  abused (FTP, Telnet, SMB, RDP, VNC, Redis, Docker, MongoDB, and
  friends - 12 in total), the output says so, with a plain-English
  reason under the result.
- **Wider banner set.** `--banner` now also probes the extra web-alt
  ports (8888, 9000). TLS ports are never sent a plaintext probe.

## Updated

The original (May 2026) was about 25 lines: sequential, 11 ports,
open ports only. It worked, but it was slow and it only told a third
of the story. This version keeps the same simple idea and fixes that:

- **Threaded.** Up to 32 workers instead of one port at a time - a
  firewalled host no longer costs a full second per port, serially.
- **Open / closed / filtered as three distinct states.** The original
  only reported *open*; closed and filtered were both just silence,
  even though those are different answers in reality.
- **Optional passive banner grab** (`--banner`) - it reads the banner
  a service volunteers, nothing more aggressive than that.
- **Friendly input validation** instead of tracebacks: empty targets,
  unresolvable hostnames, and CIDR ranges get a plain-English
  explanation of what to enter instead.

## QuantumCat SOC Toolkit

This script is one of three free originals. The current QuantumCat SOC Toolkit v1.4 is built and puts all three tools in one local app, including a full-port scan of all 65535 ports in the scanner. It is $25 one-time, source included, with no account, subscription, or telemetry: https://quantumcatsoc.gumroad.com/l/quantumcat-soc-toolkit

The other originals: [Network-Monitor](https://github.com/Quantumcat-py/Network-Monitor) and [Snapshot-Report](https://github.com/Quantumcat-py/Snapshot-Report).
