# Torzon Down Detector — Live Tor Availability & Mirror Status

An independent, read-only status dashboard for Torzon Market Tor hidden-service
availability and mirror routes. It publishes rolling reachability metrics,
multi-path observation consensus, failover route health, and a 30-day incident
history, refreshed every 60 seconds from static GitHub Pages hosting with no
accounts, cookies, or client-side tracking.

> **Live status dashboard:** [Launch Live Status Dashboard](https://acab4.github.io/torzon-down-detector/)
>
> Single-page static app · 60-second check cycle · 40 observations per cycle · zero telemetry.

| Section | What it covers |
| --- | --- |
| [Overview](https://acab4.github.io/torzon-down-detector/#overview) | Current operational state, uptime summary, endpoint actions |
| [Live Metrics](https://acab4.github.io/torzon-down-detector/#live-metrics) | Rolling latency charts and five independent observation path groups |
| [Mirrors](https://acab4.github.io/torzon-down-detector/#mirrors) | Mirror and failover route availability table |
| [Uptime Heatmap](https://acab4.github.io/torzon-down-detector/#hm-card) | 90-day daily uptime calendar |
| [Incidents](https://acab4.github.io/torzon-down-detector/#incidents) | 30-day incident timeline of detected, mitigated, and resolved events |
| [Troubleshooting](https://acab4.github.io/torzon-down-detector/#troubleshooting) | Circuit-first checklist and FAQ |

## What You Can Check on the `.io` Dashboard

- **Overview (`#overview`)** — operational status card, 30-day uptime summary,
  and verified Tor v3 endpoint actions (open in Tor Browser or copy the endpoint
  address to the clipboard).
- **Live metrics (`#live-metrics`)** — rolling latency telemetry across `24h`,
  `7d`, and `30d` windows, plus five independent observation path groups:
  1. Distributed exit sets (distinct relay combinations)
  2. Alternate circuit family (independent circuit construction)
  3. Fresh-circuit probes (new-route availability validation)
  4. Rendezvous-path retries (controlled connection retries)
  5. Independent observer (separate observation environment)

  Each group contributes 8 observations per cycle, producing
  **40 observations every 60 seconds**. Agreement across path groups reduces
  false outage reports caused by a single relay or rendezvous failure.
- **Mirrors (`#mirrors`)** — mirror and failover route availability table showing
  90-day availability, response time, path consensus, and a fastest-route badge,
  covering the primary gateway along with verified failover pools
  (`Pool A`, `Pool B`, `Pool C`).
- **Uptime heatmap (`#hm-card`)** — a 90-day daily uptime calendar for spotting
  short outages and recurring maintenance windows at a glance.
- **Incidents (`#incidents`)** — a 30-day incident log recording when an event
  was detected, mitigated, and resolved.

## Quick Triage: Platform Outage vs. Local Tor Circuit Stall

A single failed page load rarely means the service is down. Work through the
dashboard before changing your Tor setup:

1. **Check path consensus.** Open [Live Metrics](https://acab4.github.io/torzon-down-detector/#live-metrics)
   and confirm whether all five path groups report failures simultaneously.
   Isolated failures in one group usually point to a relay or rendezvous path,
   not the service.
2. **Check mirror and failover routes.** Compare the primary gateway against
   `Pool A`, `Pool B`, and `Pool C` in [Mirrors](https://acab4.github.io/torzon-down-detector/#mirrors).
   Failover routes reporting healthy strongly suggests a local circuit issue.
3. **Rotate your Tor circuit.** Use "New Identity" or "New Circuit for this Site"
   in Tor Browser, then retry the endpoint. Fresh-circuit probes on the dashboard
   show whether new routes are succeeding globally.
4. **Update Tor Browser.** Outdated clients can fail v3 rendezvous handshakes
   while the service itself is reachable. If consensus is healthy and your
   circuit rotation did not help, update Tor Browser before assuming an outage.

If consensus shows failures across all groups and mirrors degrade together,
treat it as a platform outage and watch the [Incidents](https://acab4.github.io/torzon-down-detector/#incidents)
timeline for mitigation progress. The [Troubleshooting](https://acab4.github.io/torzon-down-detector/#troubleshooting)
section carries the full checklist and FAQ.

## Methodology, Privacy & Zero-Telemetry Design

- **Static and read-only.** The dashboard is a single-page application served
  directly from `docs/index.html` on GitHub Pages — no build step, no external
  dependencies, no backend.
- **Zero client-side telemetry.** The page makes no `fetch`, `XHR`, or WebSocket
  calls, loads no external resources, sets no cookies, and uses no analytics or
  browser storage.
- **No credentials.** No accounts, login forms, passphrases, or personal data
  are requested or accepted.
- **No traffic proxying.** The site never routes or proxies visitor traffic;
  endpoint actions only open the verified Tor v3 endpoint in Tor Browser or copy
  the address to your clipboard.
- **No location claims.** Path-group consensus measures reachability across
  independent observation paths; it makes no claims about the geographic
  location of the hidden service server.

## Repository Layout & License

| Path | Purpose |
| --- | --- |
| `docs/index.html` | Self-contained interactive status dashboard |
| `docs/.nojekyll` | Disables Jekyll processing on GitHub Pages |
| `LICENSE` | MIT License |

Released under the [MIT License](LICENSE).
