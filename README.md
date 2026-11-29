![BLACKARCH OPS | Slow HTTP Defense](banner_style_cyberpunk_graphic_dark_red_black_th.png)

<h1 align="center">Slow HTTP Defense</h1>
<p align="center"><strong>BLACKARCH OPS | Research &amp; Investigation</strong></p>

<p align="center">
  <a href="https://blackarch.org/"><img alt="BlackArch" src="https://img.shields.io/badge/BlackArch-101015?style=for-the-badge&amp;logo=archlinux&amp;logoColor=E82127"></a>
  <a href="https://archlinux.org/"><img alt="Arch Linux" src="https://img.shields.io/badge/Arch_Linux-101015?style=for-the-badge&amp;logo=archlinux&amp;logoColor=E82127"></a>
  <img alt="HTTP" src="https://img.shields.io/badge/HTTP-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48Y2lyY2xlIGN4PSIxMiIgY3k9IjUiIHI9IjMiLz48Y2lyY2xlIGN4PSI1IiBjeT0iMTkiIHI9IjMiLz48Y2lyY2xlIGN4PSIxOSIgY3k9IjE5IiByPSIzIi8%2BPHBhdGggZD0iTTEwIDggNiAxNm04LTggNCA4TTggMTloOCIvPjwvc3ZnPg%3D%3D">
  <img alt="Defense" src="https://img.shields.io/badge/Defense-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNMTIgMmw5IDR2NmMwIDUtNCA4LTkgMTAtNS0yLTktNS05LTEwVjZ6TTggMTJsMyAzIDUtNiIvPjwvc3ZnPg%3D%3D">
</p>

[Español](README.es.md)

A defensive field guide to recognizing and investigating slow HTTP traffic using synthetic telemetry.

## Project at a glance

| Field | Details |
|:---| --- |
| Research focus | Defensive analysis of slow HTTP traffic |
| Evidence | [Synthetic one-minute telemetry](examples/telemetry.csv) |
| Method | Baseline comparison, triage and control evaluation |
| Scope | Educational, defensive research; no attribution of actors |

## Read the evidence

Open [synthetic telemetry](examples/telemetry.csv). Each row represents a one-minute observation. The connection count is a gauge at the end of the minute. Completed requests and header timeouts are counts during the minute.

1. Use the first two rows as the baseline.
2. Compare the third row. Connections awaiting headers and header timeouts rise while completed requests fall. Review edge and origin health to distinguish slow clients from a broader service issue.
3. Compare the final row. The counters return near baseline, which illustrates recovery in this example. The data supports triage but cannot identify a specific tool or actor.

## Evaluate controls

- Review header and body read timeouts at the HTTP edge. Use observations from legitimate clients and account for routes that accept large uploads.
- Review concurrent connection budgets. Consider clients sharing one public address before choosing per-client limits.
- Track timeouts, completed requests, successful uploads, and latency before and after a staged change. Roll back if legitimate traffic regresses.

## Technical reference

| Signal | Measurement | Defensive interpretation |
|:---|:---|:---|
| **Connections awaiting headers** | Snapshot of open connections that have not completed HTTP headers at the end of a minute | A sustained increase can suggest connection pressure; confirm against normal client behavior. |
| **Header timeouts** | Number of header-read timeouts during the minute | Rising counts may indicate slow or interrupted requests, not necessarily malicious traffic. |
| **Completed requests** | Number of requests completed during the minute | A simultaneous drop may suggest a service-capacity problem; correlate with latency and origin health. |
| **Recovery** | Inferred from the return of the other metrics toward baseline | Supports a recovery interpretation, but is **not** a separate field in the CSV. |

### Interpreting the synthetic sample

| Window (UTC) | Awaiting headers | Completed requests | Header timeouts |
|:---|---:|---:|---:|
| **12:00–12:01 / Baseline** | 4–5 | 216–220 | 0–1 |
| **12:02 / Anomalous interval** | 95 | 64 | 32 |
| **12:03 / Return toward baseline** | 7 | 208 | 2 |

The awaiting-headers value is a **point-in-time gauge**, while completed requests and timeouts are **per-minute counts**. Do not sum or interpret them as interchangeable measurements. This four-row synthetic example illustrates a pattern, not proof of a real incident.

## Defensive triage checklist

1. **Establish context.** Compare the same time windows at the reverse proxy, HTTP server, and application; check error rates, latency, and legitimate uploads.
2. **Correlate signals.** Investigate whether pending headers and timeouts rise while completions fall. Consider slow networks, overloaded infrastructure, and shared client addresses before drawing conclusions.
3. **Validate mitigations.** Test read timeouts and connection limits in a controlled environment. Measure impact on normal traffic and retain a rollback plan.

> **Evidence boundary:** Telemetry alone cannot identify an attacker, tool, intent, or root cause. Treat unusual behavior as an investigation lead until independently corroborated.

## Research scope and closing

This repository documents a **defensive, synthetic-data workflow**, not a live attack, production detection claim, or attribution result. Prefer measured baselines, reproducible observations, and reversible controls over assumptions.

**BLACKARCH OPS | Observe. Correlate. Validate. Preserve.**

[BLACKARCH OPS profile](https://github.com/Sylviomanuel-netizen) · [Dotfiles reference](https://github.com/Sylviomanuel-netizen/BlackArch-OPS-Dotfiles) · [Versión en español](README.es.md)
