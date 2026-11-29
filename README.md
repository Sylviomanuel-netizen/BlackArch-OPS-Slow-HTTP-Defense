![BLACKARCH OPS | Slow HTTP Defense](banner_style_cyberpunk_graphic_dark_red_black_th.png)

<h1 align="center">Slow HTTP Defense</h1>
<p align="center"><strong>BLACKARCH OPS | Research &amp; Investigation</strong></p>

<p align="center">
  <a href="https://blackarch.org/"><img alt="BlackArch" src="https://img.shields.io/badge/BlackArch-101015?style=for-the-badge&amp;logo=archlinux&amp;logoColor=E82127"></a>
  <a href="https://archlinux.org/"><img alt="Arch Linux" src="https://img.shields.io/badge/Arch_Linux-101015?style=for-the-badge&amp;logo=archlinux&amp;logoColor=E82127"></a>
  <img alt="HTTP" src="https://img.shields.io/badge/HTTP-101015?style=for-the-badge&amp;logoColor=E82127">
  <img alt="Defense" src="https://img.shields.io/badge/Defense-101015?style=for-the-badge&amp;logoColor=E82127">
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
