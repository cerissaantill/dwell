# DWELL

**Config-driven ingestion and port congestion analytics on Databricks.**

Personal project. Public data. Built to work through the patterns that matter at petabyte scale, at a scale one person can afford to run.

<!-- Add a screenshot here once phase 1 runs — the dashboard, or the Spark UI showing the skew fix.
     An image does more work than three paragraphs. -->

---

## The problem

When a container port congests, ships wait at anchorage, containers sit past their free time, chassis go scarce, and demurrage compounds daily. The costly part isn't the congestion — it's the *surprise*. A shipper who knows two weeks out that Savannah will back up can divert to Charleston while diversion is still cheap.

The signals are public but scattered across a dozen unrelated systems on incompatible schedules: AIS positions every few seconds, tides every six minutes, rail fluidity weekly, port throughput annually and lagged.

**DWELL answers:** for each major U.S. container port, what is the current anchorage queue and berth wait, how is it trending, and what does the outlook look like?

---

## Why it's built this way

Four decisions carry the design. Each is a constraint held on purpose.

**1 · Only the collector touches the network.**
One tier fetches bytes and writes them to landing with a manifest — no parsing, no logic. Everything downstream reads from storage. In a disconnected environment that tier simply doesn't exist and nothing else changes.

**2 · The framework contains no source-specific logic.**
Onboarding source 101 is a config file, not code. `grep` the framework for any source name and it comes back clean — that's the test. Currently 378 framework lines against 177 config lines.

**3 · Classification is a config field, not a code path.**
One codebase, one config shape, different data visibility enforced by Unity Catalog. The alternative — a second codebase for a restricted environment — diverges within six months and nobody can tell you what the difference is.

**4 · Agents get functions, not tables.**
The agentic layer exposes gold through Unity Catalog functions with grants, wrapped in MCP and executed as the caller. Permissions are enforced by `GRANT`, not by prompt, and there's no path from model output to arbitrary SQL.

---

## Architecture

```
  ┌──────────────┐   the only tier with network egress
  │  COLLECTOR   │   fetch → landing + manifest (sha256)
  └──────┬───────┘   absent entirely in a disconnected deployment
         │
  ┌──────▼───────┐      ┌──────────────────┐
  │   LANDING    │ ◀────│  CONFIG          │  one YAML per source
  │   (Volume)   │      │  + contracts     │  classification lives here
  └──────┬───────┘      └──────────────────┘
         │
  ┌──────▼─────────────────────────────────────────┐
  │  FRAMEWORK — no source-specific logic          │
  │  Auto Loader → expectations → bronze           │
  │  → silver (H3 index, port calls) → gold        │
  └──────┬─────────────────────────────────────────┘
         │
  ┌──────▼───────┐      ┌──────────────────┐
  │  DASHBOARD   │      │  GOVERNED TOOLS  │  UC functions → MCP → agent
  └──────────────┘      └──────────────────┘  provenance on every result
```

---

## The interesting problems

Three failure modes are built into the data rather than simulated, which is the point of choosing AIS.

**Spatial join at scale.** Naive point-in-polygon across hundreds of millions of positions doesn't finish. Positions index to an H3 cell, polygons to their covering cells, join on the cell, refine only the survivors — and broadcast the small side.

**Skew.** Traffic concentrates hard; a handful of ports dominate. Any port-keyed aggregation hangs on one straggler task while everything else finishes. Salting plus AQE fixes it, and a partition-distribution check catches the next one.

**Small files.** AIS lands as thousands of tiny files. Query time degrades badly long before volume is the issue — listing and opening costs more than reading.

**The one nothing catches:** day-first date drift parses cleanly and produces wrong answers. No error, no quarantine, just a silently corrupted column. That's an honest finding, documented rather than papered over.

---

## Data sources

All public, no API keys.

| Source | Format | Cadence |
|---|---|---|
| Marine Cadastre AIS (NOAA/BOEM) | CSV, zipped | Daily bulk |
| NOAA CO-OPS tides & currents | JSON REST | 6 min |
| NWS marine forecasts | JSON REST | Hourly |
| BTS Port Performance | CSV / Excel | Annual, lagged |
| STB rail performance | CSV | Weekly |
| EIA fuel prices | API | Weekly |
| Port / berth / anchorage geometry | GeoJSON | Static |
| Synthetic gate transactions | Fixed-width, XML, JSON | Generated |

The generator is the component that proves the framework: it fans out past 100 sources with drifted column names, five date formats, and six null conventions, and emits the matching configs.

---

## Stack

Databricks (Unity Catalog, Delta Lake, Auto Loader, liquid clustering) · PySpark · H3 · MCP · Python · SQL

Runs on Databricks Free Edition.


---

## Scope 

This is a personal project built at a scale one person can run, not a production system. The volume is tens of millions of rows. What it demonstrates is that the failure modes are the same ones — and that the architecture was designed for constraints it hasn't yet been tested against.

Known limits are documented in the docs rather than omitted: the port-call speed and dwell thresholds are the largest source of error in the gold layer; roughly ten percent of sources need code rather than config; the agent evals are deterministic string checks where a model-graded rubric would catch more.

No proprietary, client, or non-public data appears anywhere in this repository.

## License

MIT
