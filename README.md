# FL Client Update Monitor

A small, privacy-respecting anomaly detector for federated learning — flags potentially malicious client updates using only statistical properties of the update itself, without ever inspecting raw client data.

## What it does

In federated learning, clients send model updates (not raw data) to a central server for aggregation. This project simulates a mix of normal and malicious clients, then tests whether a lightweight statistical monitor can distinguish between them — using only the update values, respecting the core privacy guarantee of FL.

Three checks are used:
- **Magnitude** — is the update unusually large?
- **Variance** — is the update suspiciously uniform (no natural variation)?
- **Distance from group median** — does the update sit far from where most other clients land?

## Key finding #1 — mean-based comparison is broken by design

The first version compared each update to the **mean** of all client updates. This failed badly: a single extreme malicious update was enough to drag the mean itself off-center, causing 7 of 8 genuinely normal clients to be wrongly flagged as suspicious.

**Fix:** switched to **median**, which resists being pulled by outliers. After the fix, all normal clients were correctly classified, and all injected attacks (oversized, shifted, artificially uniform) were correctly flagged.

## Key finding #2 — the monitor has a real, measurable blind spot

Stress-testing the fixed monitor against progressively subtler attacks (a small, deliberate shift in the update's center) found a clear detection boundary:

| Shift size | Result |
|---|---|
| 1.5 | Correctly flagged |
| 1.0 | **Missed** |
| 0.75 | **Missed** |
| 0.5 | **Missed** |
| 0.25 | **Missed** |

Extending the monitor to track clients across **multiple rounds** (checking for consistent drift rather than a single snapshot) did **not** resolve this — the same subtle attack (shift = 1.0) still went undetected even when repeated consistently across 5 rounds, since the average distance never crossed the detection threshold.

## Honest conclusion

This is a working first-pass detector, not a complete solution. It reliably catches large, obvious attacks but has a real, demonstrated blind spot for small, deliberate, persistent bias — a genuinely open problem, not a bug to be trivially patched. This mirrors known limitations in simple statistical approaches to Byzantine-robust federated learning more broadly.

## Possible next directions
- More sophisticated aggregation methods (e.g. Krum, trimmed mean) as a comparison baseline
- Testing against real FL-EVO update data rather than simulated random values
- Investigating whether smaller, more sensitive thresholds trade off against false-positive rates on genuinely normal clients

## Built with
- Python, NumPy

## Background
Built as a follow-up exploration alongside a federated learning research paper (swarm intelligence weighting for EEG-based BCI systems), and informed by testing discipline developed through an earlier [cross-tool prompt injection benchmark](https://github.com/yashhh004/cross-tool-prompt-injection-benchmark).
