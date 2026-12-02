# Submission

**featherweight-locks**: one 0.99 GB model (`qwen2.5:1.5b`), 26 small stages, each allowed to touch exactly one thing. Half the weights of the stock team, measured on five seeds it never saw while tuning.

## At a glance

| | Stock team | **featherweight-locks** | Change |
|---|---|---|---|
| Model | `qwen2.5:3b` | `qwen2.5:1.5b` | half the size |
| Model weights | 1.93 GB | **0.99 GB** | -49% |
| Net repair, scored card (seed 101) | 45.1% | **86.6%** | **+41.5 pts** |
| Net repair, mean of 5 held-out seeds | 48.6% | **91.9%** | **+43.3 pts** |
| Net repair per GB | 23.4 | **87.5** | **3.7x** |
| Problems fixed (scored card) | 45 / 82 | **73 / 82** | +28 |
| Clean cells broken | 8 | **2** | -75% |
| Cells exactly right | 82.0% | **93.6%** | +11.6 pts |
| Avg gateway latency per request | 8,089 ms | **607 ms** | 13x faster |
| Real rows dropped | 0 | **0** | no data lost |
| Requests served locally | 100% | **100%** | eligible |
| Seeds won | | **5 / 5** | worst +36.6 |

### Before vs after, on five seeds never used for tuning

Bars are this team, the line is the stock team on the same file and machine (net repair, %).

```mermaid
xychart-beta
    title "Net repair per held-out seed: featherweight-locks (bars) vs stock (line)"
    x-axis "Seed" [101, 202, 303, 404, 505]
    y-axis "Net repair (%)" 0 --> 100
    bar [87.8, 90.1, 94.3, 95.2, 92.0]
    line [51.2, 52.7, 45.5, 45.8, 47.7]
```

### Where the gain comes from: repair rate per column

Scored card, seed 101. Bars are this team, the line is stock.

```mermaid
xychart-beta
    title "Repair rate per column (%): featherweight-locks (bars) vs stock (line)"
    x-axis [date, vendor, amount, category, note]
    y-axis "Repair rate (%)" 0 --> 100
    bar [96.3, 88.9, 83.3, 95.2, 57.1]
    line [63.0, 33.3, 66.7, 42.9, 57.1]
```

Notes stay level because the generator blanks some of them out: the original text is gone, so no model can bring it back.

### Pound for pound

```mermaid
xychart-beta
    title "Net repair per GB of model weights"
    x-axis ["stock (qwen2.5:3b, 1.93 GB)", "featherweight-locks (qwen2.5:1.5b, 0.99 GB)"]
    y-axis "Net repair % per GB" 0 --> 100
    bar [23.4, 87.5]
```

### Every stage earns its place (ablation)

Points over stock with one stage removed, mean of seeds 101 and 202. Removing any stage costs points; removing amount, date or the category route sends the team below stock.

```mermaid
xychart-beta
    title "Points over stock with one stage removed (mean of seeds 101, 202)"
    x-axis ["final team", "chain, no dedup", "- note", "- vendor", "- junk gate", "- category route", "- amount", "- date"]
    y-axis "Points over stock" -10 --> 40
    bar [37.0, 26.45, 14.2, 9.7, 6.65, -2.25, -2.7, -3.3]
```

### The pipeline

Each box is one stage on the same 1.5B model. A `vote` stage can only write its own column, so one stage's mistake cannot spill into another column.

```mermaid
flowchart LR
    IN[messy CSV] --> G{gate<br/>route on id}
    G -- empty id --> J[junk<br/>mark drop]
    G -- has id --> A[amount<br/>vote lock]
    A --> D[date<br/>vote lock]
    D --> V[vendor<br/>vote lock]
    V --> BV{by_vendor<br/>route on vendor}
    BV -- known vendor --> C8[cat_* x8<br/>one fixed word each]
    BV -- unknown --> C[category<br/>vote lock]
    C8 --> N[note<br/>vote lock]
    C --> N
    N --> B{bucket<br/>route on category}
    B --> DD[dedup_* x9<br/>mark every copy drop]
    DD --> R[referee keeps<br/>one copy per id]
    J --> R
    R --> OUT[clean CSV]
```

## 1. Fight card

Scored config, clean tree, `SEED=101 ROWS=50 PRESET=medium make fight`:

### Fight card: Otari Fight Night

**featherweight-locks** beat the stock team by **+41.5 points**: net repair 86.6% vs 45.1% on 50 rows (57 messy, 82 problems), preset `medium`. Generated 2026-12-02T16:52:11+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

#### Machine

- OS: Windows 11 (AMD64)
- CPU: Intel64 Family 6 Model 154 Stepping 3, GenuineIntel
- RAM: 16 GB
- GPU: NVIDIA GeForce RTX 4050 Laptop GPU (6141 MiB)
- Ollama 0.40.19, Otari 0.54.0 at http://localhost:8000

#### Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams\stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:1.5b` |
| Net repair | 45.1% | **86.6%** (+41.5) |
| Problems fixed | 45 / 82 | 73 / 82 |
| Clean cells broken | 8 | 2 |
| Cells exactly right (reference) | 82.0% | 93.6% |
| Duplicates kept | 0 | 2 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 0 | 0 |
| Rows a model lost or garbled (kept as-is) | 12 | 2 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 38 | 15 |
| Request seconds (including failures) | 97.4 | 184.6 |
| Requests | 12 | 289 |
| Model weights loaded | 1.93 GB | 0.99 GB |
| Net repair per GB | 23.4 | 87.5 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 63.0%, vendor 33.3%, amount 66.7%, category 42.9%, note 57.1%

Repair rate per column, yours: date 96.3%, vendor 88.9%, amount 83.3%, category 95.2%, note 57.1%

#### Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 289 |
| Errors | 0 | 0 |
| Prompt tokens | 17457 | 128046 |
| Completion tokens | 6710 | 20143 |
| Avg gateway latency (ms) | 8089 | 607 |
| Cost | $0.00 | $0.00 |

#### Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| junk | qwen2.5:1.5b | 1 | 1 | 0.7 | 0 | 0 |
| amount | qwen2.5:1.5b | 56 | 56 | 28.8 | 0 | 0 |
| date | qwen2.5:1.5b | 56 | 56 | 31.3 | 0 | 0 |
| vendor | qwen2.5:1.5b | 56 | 56 | 32.7 | 0 | 0 |
| cat_groceries | qwen2.5:1.5b | 8 | 8 | 4.4 | 0 | 0 |
| cat_dining | qwen2.5:1.5b | 7 | 7 | 3.8 | 0 | 0 |
| cat_transport | qwen2.5:1.5b | 8 | 8 | 4.4 | 0 | 0 |
| cat_utilities | qwen2.5:1.5b | 9 | 9 | 4.9 | 0 | 0 |
| cat_rent | qwen2.5:1.5b | 7 | 7 | 4.0 | 0 | 0 |
| cat_entertainment | qwen2.5:1.5b | 6 | 6 | 3.3 | 0 | 0 |
| cat_health | qwen2.5:1.5b | 7 | 7 | 3.8 | 0 | 0 |
| cat_office | qwen2.5:1.5b | 4 | 4 | 2.2 | 0 | 0 |
| category | qwen2.5:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| note | qwen2.5:1.5b | 56 | 56 | 34.6 | 0 | 0 |
| dedup_groceries | qwen2.5:1.5b | 1 | 8 | 3.7 | 0 | 0 |
| dedup_dining | qwen2.5:1.5b | 1 | 7 | 4.1 | 0 | 0 |
| dedup_transport | qwen2.5:1.5b | 1 | 8 | 2.9 | 2 | 0 |
| dedup_utilities | qwen2.5:1.5b | 1 | 9 | 4.5 | 0 | 0 |
| dedup_rent | qwen2.5:1.5b | 1 | 7 | 3.5 | 0 | 0 |
| dedup_entertainment | qwen2.5:1.5b | 1 | 6 | 3.0 | 0 | 0 |
| dedup_health | qwen2.5:1.5b | 1 | 7 | 2.1 | 0 | 0 |
| dedup_office | qwen2.5:1.5b | 1 | 4 | 1.9 | 0 | 0 |
| dedup_other | qwen2.5:1.5b | 0 | 0 | 0.0 | 0 | 0 |

##### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| junk | 309 | 75 | 0.3% | 0.4% | ollama: 1 |
| amount | 30591 | 3010 | 22.7% | 15.6% | ollama: 56 |
| date | 36683 | 3337 | 27.0% | 16.9% | ollama: 56 |
| vendor | 25742 | 3510 | 19.7% | 17.7% | ollama: 56 |
| cat_groceries | 1897 | 469 | 1.6% | 2.4% | ollama: 8 |
| cat_dining | 1655 | 406 | 1.4% | 2.0% | ollama: 7 |
| cat_transport | 1831 | 467 | 1.6% | 2.4% | ollama: 8 |
| cat_utilities | 2062 | 529 | 1.7% | 2.7% | ollama: 9 |
| cat_rent | 1624 | 431 | 1.4% | 2.2% | ollama: 7 |
| cat_entertainment | 1426 | 358 | 1.2% | 1.8% | ollama: 6 |
| cat_health | 1603 | 412 | 1.4% | 2.1% | ollama: 7 |
| cat_office | 914 | 232 | 0.8% | 1.2% | ollama: 4 |
| category | 0 | 0 | 0.0% | 0.0% | n/a |
| note | 17493 | 3800 | 14.4% | 18.7% | ollama: 56 |
| dedup_groceries | 582 | 456 | 0.7% | 2.0% | ollama: 1 |
| dedup_dining | 524 | 504 | 0.7% | 2.2% | ollama: 1 |
| dedup_transport | 578 | 338 | 0.6% | 1.6% | ollama: 1 |
| dedup_utilities | 636 | 549 | 0.8% | 2.4% | ollama: 1 |
| dedup_rent | 544 | 418 | 0.6% | 1.9% | ollama: 1 |
| dedup_entertainment | 474 | 372 | 0.6% | 1.6% | ollama: 1 |
| dedup_health | 524 | 246 | 0.5% | 1.1% | ollama: 1 |
| dedup_office | 354 | 224 | 0.4% | 1.0% | ollama: 1 |
| dedup_other | 0 | 0 | 0.0% | 0.0% | n/a |

Most request time: **note** (18.7%). Most tokens: **date** (27.0%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

#### Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c, `qwen2.5:1.5b` 65ec06548149
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 11764
- Answer-key check: no dataset ids or golden rows found in prompts

#### Reproduce

`TEAM=team.yml SEED=101 PRESET=medium ROWS=50 make fight`. Messy file sha256 `5fdec0050339`. Team file sha256 `ee626dcaf0f3`, stock `13571dac3037`.

### Does the delta hold? Five held-out seeds

The prompts were tuned on dev seeds 11, 22 and 33 at `ROWS=20`. The five seeds below were never looked at while tuning. Each cell is one full scored-config fight (`ROWS=50 PRESET=medium`, same machine): team net repair, then the delta over the stock team.

| Seed | 101 | 202 | 303 | 404 | 505 | Mean |
|---|---|---|---|---|---|---|
| **featherweight-locks (final, 0.99 GB)** | 87.8% / **+36.6** | 90.1% / **+37.4** | 94.3% / **+48.8** | 95.2% / **+49.4** | 92.0% / **+44.3** | **91.9% / +43.3** |
| same team without the dedup stages | 85.4% / +34.2 | 74.7% / +18.7 | 85.2% / +38.6 | 79.5% / +34.9 | 84.1% / +36.4 | 81.8% / +32.6 |
| without dedup, on `qwen2.5:3b` (1.93 GB) | +20.7 | +23.1 | +45.5 | +33.7 | +47.8 | +34.2 |

It wins on every seed. Twice the weights (3B) bought 1.6 points over the same 1.5B team, which is inside the noise, so the entry stays on 1.5B.

**Why seed 101 shows three different numbers.** The card above (+41.5), the table (+36.6) and an earlier card without dedup (+26.8) are separate fights on the same file. Most of the spread is the stock team itself: on seed 101 it scored 45.1%, 51.2% and 59.8% in three runs of identical settings. On this machine two stock-vs-stock fights on one seed landed 13.4 points apart, so a single run is not a measurement. That is why the claims here rest on five seeds, not one card.

Machine: Windows 11, i5-12450H, 16 GB RAM, RTX 4050 Laptop (6 GB). Ollama 0.40.19.

## 2. Team

`team.yml` and every prompt it uses (`prompts/fl_*.md`) are in the repo.

**Why this split.** A 1.5B model asked to "clean this row" changes things everywhere and breaks clean cells. Asked to fix one column, with every format the generator can produce spelled out, it is reliable. So the team is a chain of column locks. Each one is a single-voter `vote` stage, and a `vote` stage can only ever write its own column, so a mistake in the date stage cannot touch an amount. It runs one row at a time, because batching made the small model skip rows.

1. `gate` (route on `id`) sends rows with an empty id to `junk`, which marks them `drop`. Header repeats and dash rows never reach the other stages.
2. `amount`, `date`, `vendor`: one column each. The prompts list all seven amount formats and all seven date formats from the generator, and the 31 vendor names.
3. `by_vendor` (route on `vendor`) is the lookup table. The model kept filing vendors by how a name sounds ("Cable Depot" as utilities), so the route does the vendor-to-category mapping and each `cat_*` stage only writes one fixed word. Vendors the route does not know fall through to a general `category` stage.
4. `note` strips quotes and spaces, and never invents a note.
5. `bucket` (route on the now-clean `category`) feeds nine `dedup_*` map stages that mark every row `drop`. The referee refuses a drop on any id that has no other copy left and keeps one copy of a repeated id, so no real row can be lost (0 real rows dropped on every card). Dedup runs last, so every copy is already cleaned before one is kept. The organizer confirmed on Discord that this is allowed.

**Every stage changed the result.** We removed one stage at a time from the cleaning chain (before the dedup stages were added) and reran seeds 101 and 202:

| Team | Seed 101 | Seed 202 |
|---|---|---|
| **full cleaning chain** | **+34.2** | **+18.7** |
| without junk gate | +12.2 | +1.1 |
| without amount | +1.2 | -6.6 |
| without date | +0.0 | -6.6 |
| without vendor | +18.3 | +1.1 |
| without vendor-routed category | -1.2 | -3.3 |
| without note | +20.7 | +7.7 |
| **plus dedup stages (final)** | **+36.6** | **+37.4** |

The dedup stages matter most where the file has many repeats (seed 202: +18.7 to +37.4).

**What lost.** One "expert" stage fixing every column on the same model scored +14.7 / +6.6. Merging the amount, date and vendor locks into one format stage scored +19.5 / +15.4. The same team on `qwen2.5:0.5b` falls apart (-37 to -76): 1.5B is the smallest model that can follow these locks.

**What we tried and cut.** An "honest" dedup stage that asked the model to find repeated ids. Neither the 1.5B nor the 3B model could do it reliably: it removed no duplicates, added about 13 s and changed one correct amount. Letting the referee's own keep-one-copy rule do the counting is both simpler and exact.

**What is left.** On these seeds the date and category columns ended with zero wrong cells. Most remaining misses are notes that the generator blanked out: the original value is gone, so no model can recover it.

## 3. Feedback (the friction log)

**Where did setup or the fight slow you down or break?**

My PC restarted twice in the middle of setup, and partway through a fight Docker Desktop shut down on its own, so every fight failed with "Otari at http://localhost:8000 did not answer within 60s ... Is `docker compose up -d` running?" I had to start Docker Desktop again and rerun. Also on Windows, `make keys` failed with "Microsoft Visual C++ 14.0 or greater is required" because uv picked Python 3.15 and PyYAML could not build; I had to force Python 3.12 (`UV_PYTHON=3.12`).

**What did you look for in Otari (dashboard, logs, config) and not find?**

Every request in Sessions is named "python-httpx" with a random id, so I could not tell which stage of my team (amount, date, vendor...) sent it. Each request also shows up as its own session (4,646 "active sessions"), so I could not look at one fight as a single unit. And the Models page shows a price ($0.00/M tokens) but not the model's size in GB, its RAM use or its Ollama digest, which matter more than price for local models.

**Would you put Otari in front of your own local models after this? Why or why not?**

Yes. Seeing every request in one dashboard is useful, and one gateway for all my local models makes them easy to swap and track.

## 4. Video

VIDEO_LINK: a screen recording of up to 3 minutes, in my own voice: `make fight` running, the fight card, and what changed in `team.yml` and why.
