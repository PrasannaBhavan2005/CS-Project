# Frame-Aware Multipath QUIC (MPQUIC) for Low-Latency Live Video Streaming

A deadline- and decode-aware **Multipath QUIC (MPQUIC)** live video streaming system built in **Rust** on top of [TQUIC](https://github.com/Tencent/tquic). Instead of scheduling packets blindly across heterogeneous links, the sender operates at **video frame boundaries**—predicting per-path completion times, splitting large frames across paths for simultaneous arrival, and triggering `1x-PTO` rescue retransmissions when a path stalls.

> **TL;DR:** Across **576 paired experiments** streaming a 2.6 Mbit/s 720p live lecture over asymmetric links, completion-synchronized frame splitting (**F2**) cuts video freeze duration by **7–10 percentage points** over standard **MinRTT** and **ECF** schedulers (winning **8/8 paired runs** per scenario, Holm $p = 0.023$) and achieves **95.8%–98.8% on-time frame delivery** within a 250 ms live playout deadline.

![Cross-scenario results](analysis/plots/fig1_cross_scenario_ontime.png)

---

## Project Artifacts & Documentation

| Deliverable | Location |
| :--- | :--- |
| **Technical Report** (problem, related work, method, results, analysis) | [`docs/Team7-final-report.pdf`](docs/Team7-final-report.pdf) · [`docs/report.md`](docs/report.md) |
| **Presentation Deck** (13 slides, including live demo walkthrough) | [`docs/slides/Team7-final.pdf`](docs/slides/Team7-final.pdf) (`docs/slides/deck/`) |
| **Experimental Design & Hypotheses (`H1–H5`)** | [`docs/proposal.md`](docs/proposal.md) |
| **Testbed Calibration & Engineering Log** | [`docs/calibration.md`](docs/calibration.md) · [`docs/PROGRESS.md`](docs/PROGRESS.md) |
| **Aggregated Dataset & Result Tables** | [`analysis/summary_final.csv`](analysis/summary_final.csv) · [`analysis/tables/`](analysis/tables) |
| **Raw Per-Run Telemetry (576 paired runs)** | `results/` (`frames.csv`, `paths.csv`, `meta.json`, and `results/batches/`) |

---

## System Architecture

Standard MPQUIC schedulers (**MinRTT**, **Round-Robin**, **ECF**) assign individual packets to paths without awareness of application-layer frame boundaries—causing head-of-line tail latency when a frame's packets split unevenly, and bufferbloat (~90–130 ms standing queues) on lower-RTT links.

Our **F2** scheduler runs directly in the application-layer Rust streamer (`streamer/`) using lightweight transport hooks in `third_party/tquic` (branch `team7`):

1. **Per-Path Finish-Time Prediction:** Models expected arrival time on each path $p \in \{A, B\}$ from queued/in-flight bytes $W_p$, smoothed ACK delivery rate $R_p$, and one-way delay $d_p$:
   $$T_p(S_p) = \frac{W_p + S_p}{R_p} + d_p$$
2. **Completion-Synchronized Frame Splitting:** Solves $T_A(S_A) = T_B(S - S_A)$ to partition large frames across both paths so both pieces arrive simultaneously, or places smaller frames wholly on the earlier-finishing path. Each frame segment maps to an independent QUIC stream to eliminate cross-frame head-of-line blocking.
3. **1x-PTO Stall Rescue:** Monitors unacknowledged frame segments and duplicates stalled segments onto the alternate path if no ACK progress occurs within $1 \times \text{PTO}_p$.

---

## Key Experimental Results (576 Paired Runs)

Evaluated on a calibrated Linux `tc`/`netem`/`htb` dual-path testbed (`testbed/`) streaming a 60 s 720p25 lecture (`2.6 Mbit/s`, `250 ms` live deadline, `190 ms` freeze threshold) across **8 paired runs** per configuration:

| Network Scenario | Single Path (`S0`) | MinRTT (`S1`) | ECF (`S4`) | Round-Robin (`S2`) | **Frame Split `F2` (Ours)** | Two-Conn `A1` | Ideal Link (`R1`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Symmetric** (`1.6+1.6 Mbps`, `40/40 ms`) | 0.4% | 88.7% | 88.2% | 98.7% | **98.8%** | 99.0% | 98.9% |
| **Bandwidth Asymmetric** (`2.0+1.2 Mbps`, `40/60 ms`) | 0.8% | 88.1% | 88.5% | 91.7% | **96.3%** | 95.7% | 99.0% |
| **RTT Asymmetric** (`1.6+1.6 Mbps`, `30/150 ms`) | 0.4% | 83.8% | 83.7% | 98.1% | **95.8%** | 96.5% | 99.0% |
| **Periodic 2s Outages** (`1.8+1.8 Mbps`, every 15s) | 0.5% | 66.2% | 31.1% | **75.2%** | 62.5% | 55.6% | — |

*Values show **on-time frame delivery ratio** ($\le 250\text{ ms}$).*

### Highlights & Insights
* **Asymmetric Link Gains:** On RTT-asymmetric (`30/150 ms`) and bandwidth-asymmetric (`2.0/1.2 Mbps`) links, `F2` reduces video freeze time from **14.9% $\rightarrow$ 4.4%** and **10.8% $\rightarrow$ 3.8%** respectively over MinRTT/ECF (`8/8` pairs, Holm $p = 0.023$).
* **Queue Control:** `F2` holds bottleneck queueing delay to **9–11 ms** on symmetric and bandwidth-asymmetric links (vs. **93–102 ms** under MinRTT/ECF) by accounting for in-flight bytes before dispatching new frames.
* **Usable Capacity Under RTT Asymmetry:** Under `30/150 ms` asymmetry, MinRTT and ECF exceed the `1%` freeze bar above **1.0 Mbit/s** (38% of ideal link capacity), whereas `F2` sustains **96–98%** on-time frames at **2.2–2.6 Mbit/s**.
* **Edge Regimes:** Lightly loaded links (`1.0–1.6 Mbit/s`) expose single-connection sender pacing delays (resolved by dual-connection `A1`), while multi-second link blackouts highlight the need for hysteresis on `1x-PTO` rescue retransmissions.

---

## Repository Layout

```text
├── streamer/          # Rust frame-aware MPQUIC sender & receiver (F1, F2, A1, R2 policies + unit tests)
├── third_party/tquic/ # TQUIC fork (branch team7): per-path metric hooks, stream steering, ECF scheduler, stall fix
├── testbed/           # Calibrated Linux netem/htb dual-path network emulator (<0.4 ms delay error, <0.2% rate error)
├── scripts/           # One-command experiment runner (run.sh), batch sweeps, and live demo (demo.sh)
├── analysis/          # Deadline- & decode-aware playout model, Wilcoxon/Holm stats, figure generation (15 unit tests)
├── workload/          # Video encoding scripts and frame-level trace metadata
├── results/           # Raw per-run telemetry (frames.csv, paths.csv, meta.json) across 576 paired runs
└── docs/              # Technical report (docs/Team7-final-report.pdf), slides (docs/slides/Team7-final.pdf), calibration
