# Submission

**featherweight-locks**: one 0.99 GB model (`qwen2.5:1.5b`), 25 small stages, each with one narrow job. Half the weights of the stock team, and it won all five fights on fresh seeds run after the last change to the team.

## Overview

**The problem.** The stock team asks a 3B model to clean ten whole rows at a time, then check whole rows again. On the five fresh files below it fixed about half of the damage, and it also broke 36 cells that were already right, because a model that rewrites a whole row can change any part of it.

**The idea.** Give a smaller model a much smaller job. Each cleaning stage sees one row and can write one column. Routes, which are exact lookups and not model calls, decide which stage a row goes to. The model never has to guess a category, and a mistake in one column cannot spread to another.

**What it costs.** One model, 0.99 GB of weights, 1.2 GB when loaded (`ollama ps`, 4096 context), so it fits easily in 16 GB. The price is time: one row per request means about 290 small requests and about 1.6x the stock team's request time.

**Rules.** 100% of requests served locally, a plain public Ollama tag, the referee and stock team untouched, no dataset ids or golden rows in any prompt. The prompts do use generator knowledge the rules allow: the vendor list, the vendor-to-category mapping and the date and amount formats. `check-card` passes on all five fresh cards.

## At a glance

| | Stock team | **featherweight-locks** | Change |
|---|---|---|---|
| Model | `qwen2.5:3b` | `qwen2.5:1.5b` | |
| Model weights | 1.93 GB | **0.99 GB** | -49% |
| Net repair, mean of 5 fresh seeds | 53.1% | **93.6%** | **+40.5 pts** |
| Seeds won | | **5 / 5** | smallest gap +34.7 |
| Net repair, scored card (seed 1010) | 55.1% | **94.4%** | **+39.3 pts** |
| Net repair per GB (scored card) | 28.5 | **95.4** | **3.3x** |
| Problems fixed (scored card) | 50 / 89 | **84 / 89** | +34 |
| Clean cells broken, total over 5 fresh seeds | 36 | **0** | |
| Duplicates kept, total over 5 fresh seeds | **0** | 8 | our weak spot |
| Request seconds, mean of 5 fresh seeds | **114.9** | 180.5 | 1.6x slower |
| Real rows dropped | 0 | 0 | |
| Requests served locally | 100% | 100% | |

### Before vs after, on five fresh seeds

Bars are this team, the line is the stock team on the same file and machine (net repair, %).

```mermaid
xychart-beta
    title "Net repair per fresh seed: featherweight-locks (bars) vs stock (line)"
    x-axis "Seed" [606, 707, 808, 909, 1010]
    y-axis "Net repair (%)" 0 --> 100
    bar [92.9, 92.0, 94.5, 94.1, 94.4]
    line [44.7, 55.7, 50.5, 59.4, 55.1]
```

### Where the gain comes from: repair rate per column

Scored card, seed 1010. Bars are this team, the line is stock.

```mermaid
xychart-beta
    title "Repair rate per column (%): featherweight-locks (bars) vs stock (line)"
    x-axis [date, vendor, amount, category, note]
    y-axis "Repair rate (%)" 0 --> 100
    bar [100.0, 93.8, 94.4, 92.3, 87.5]
    line [85.7, 56.2, 66.7, 19.2, 75.0]
```

Notes cannot always reach 100%: the generator blanks some of them out, and the original text is gone.

### Pound for pound

```mermaid
xychart-beta
    title "Net repair per GB of model weights"
    x-axis ["stock: 3B, 1.93 GB", "ours: 1.5B, 0.99 GB"]
    y-axis "Net repair % per GB" 0 --> 100
    bar [28.5, 95.4]
```

### Every stage earns its place (ablation)

These ablations were run before the dedup stages and the last two prompt fixes were added. We removed one stage at a time from the cleaning chain (+26.5 over stock, mean of seeds 101 and 202) and measured how many points the team lost. Every removal hurt. Without amount, date or the category route the team falls below stock; adding the dedup stages took it to +37.0.

```mermaid
xychart-beta
    title "Points lost when one stage is removed"
    x-axis [note, vendor, junk, category, amount, date]
    y-axis "Points lost vs full chain" 0 --> 35
    bar [12.3, 16.8, 19.8, 28.7, 29.2, 29.8]
```

### The pipeline

Each box is one stage on the same 1.5B model. A `vote` stage can only write its own column, so one stage's mistake cannot spill into another column.

```mermaid
flowchart TD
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
    B --> DD[dedup_* x8<br/>mark every copy drop]
    DD --> R[referee keeps<br/>one copy per id]
    J --> R
    R --> OUT[clean CSV]
```

## 1. Fight card

Scored config, clean tree, `SEED=1010 ROWS=50 PRESET=medium make fight`:

### Fight card: Otari Fight Night

**featherweight-locks** beat the stock team by **+39.3 points**: net repair 94.4% vs 55.1% on 50 rows (58 messy, 89 problems), preset `medium`. Generated 2026-12-02T20:33:54+00:00.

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
| Net repair | 55.1% | **94.4%** (+39.3) |
| Problems fixed | 50 / 89 | 84 / 89 |
| Clean cells broken | 1 | 0 |
| Cells exactly right (reference) | 84.0% | 93.6% |
| Duplicates kept | 0 | 3 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 0 | 0 |
| Rows a model lost or garbled (kept as-is) | 10 | 8 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 53 | 41 |
| Request seconds (including failures) | 171.2 | 268.6 |
| Requests | 12 | 294 |
| Model weights loaded | 1.93 GB | 0.99 GB |
| Net repair per GB | 28.5 | 95.4 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 85.7%, vendor 56.2%, amount 66.7%, category 19.2%, note 75.0%

Repair rate per column, yours: date 100.0%, vendor 93.8%, amount 94.4%, category 92.3%, note 87.5%

#### Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 294 |
| Errors | 0 | 0 |
| Prompt tokens | 17531 | 134106 |
| Completion tokens | 7545 | 17556 |
| Avg gateway latency (ms) | 14226 | 835 |
| Cost | $0.00 | $0.00 |

#### Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| junk | qwen2.5:1.5b | 1 | 1 | 0.4 | 0 | 0 |
| amount | qwen2.5:1.5b | 57 | 57 | 48.1 | 0 | 0 |
| date | qwen2.5:1.5b | 57 | 57 | 50.2 | 0 | 0 |
| vendor | qwen2.5:1.5b | 57 | 57 | 49.0 | 0 | 0 |
| cat_groceries | qwen2.5:1.5b | 8 | 8 | 7.6 | 0 | 0 |
| cat_dining | qwen2.5:1.5b | 7 | 7 | 6.6 | 0 | 0 |
| cat_transport | qwen2.5:1.5b | 5 | 5 | 4.3 | 0 | 0 |
| cat_utilities | qwen2.5:1.5b | 11 | 11 | 10.4 | 0 | 0 |
| cat_rent | qwen2.5:1.5b | 7 | 7 | 8.6 | 0 | 0 |
| cat_entertainment | qwen2.5:1.5b | 5 | 5 | 4.5 | 0 | 0 |
| cat_health | qwen2.5:1.5b | 6 | 6 | 6.2 | 0 | 0 |
| cat_office | qwen2.5:1.5b | 8 | 8 | 7.1 | 0 | 0 |
| category | qwen2.5:1.5b | 0 | 0 | 0.0 | 0 | 0 |
| note | qwen2.5:1.5b | 57 | 57 | 55.2 | 0 | 0 |
| dedup_groceries | qwen2.5:1.5b | 1 | 8 | 1.2 | 3 | 0 |
| dedup_dining | qwen2.5:1.5b | 1 | 7 | 1.2 | 0 | 0 |
| dedup_transport | qwen2.5:1.5b | 1 | 5 | 1.1 | 0 | 0 |
| dedup_utilities | qwen2.5:1.5b | 1 | 11 | 2.1 | 0 | 0 |
| dedup_rent | qwen2.5:1.5b | 1 | 7 | 1.1 | 2 | 0 |
| dedup_entertainment | qwen2.5:1.5b | 1 | 5 | 0.9 | 2 | 0 |
| dedup_health | qwen2.5:1.5b | 1 | 6 | 1.2 | 1 | 0 |
| dedup_office | qwen2.5:1.5b | 1 | 8 | 1.4 | 0 | 0 |

##### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| junk | 300 | 31 | 0.2% | 0.2% | ollama: 1 |
| amount | 31220 | 3253 | 22.7% | 17.9% | ollama: 57 |
| date | 37428 | 3459 | 27.0% | 18.7% | ollama: 57 |
| vendor | 29068 | 3224 | 21.3% | 18.3% | ollama: 57 |
| cat_groceries | 1899 | 472 | 1.6% | 2.8% | ollama: 8 |
| cat_dining | 1676 | 429 | 1.4% | 2.4% | ollama: 7 |
| cat_transport | 1143 | 291 | 0.9% | 1.6% | ollama: 5 |
| cat_utilities | 2526 | 640 | 2.1% | 3.9% | ollama: 11 |
| cat_rent | 1630 | 430 | 1.4% | 3.2% | ollama: 7 |
| cat_entertainment | 1199 | 303 | 1.0% | 1.7% | ollama: 5 |
| cat_health | 1386 | 366 | 1.2% | 2.3% | ollama: 6 |
| cat_office | 1843 | 464 | 1.5% | 2.7% | ollama: 8 |
| category | 0 | 0 | 0.0% | 0.0% | n/a |
| note | 17842 | 3503 | 14.1% | 20.6% | ollama: 57 |
| dedup_groceries | 665 | 77 | 0.5% | 0.4% | ollama: 1 |
| dedup_dining | 619 | 77 | 0.5% | 0.4% | ollama: 1 |
| dedup_transport | 490 | 77 | 0.4% | 0.4% | ollama: 1 |
| dedup_utilities | 824 | 167 | 0.7% | 0.8% | ollama: 1 |
| dedup_rent | 626 | 77 | 0.5% | 0.4% | ollama: 1 |
| dedup_entertainment | 501 | 47 | 0.4% | 0.3% | ollama: 1 |
| dedup_health | 560 | 77 | 0.4% | 0.4% | ollama: 1 |
| dedup_office | 661 | 92 | 0.5% | 0.5% | ollama: 1 |

Most request time: **note** (20.6%). Most tokens: **date** (27.0%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

#### Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c, `qwen2.5:1.5b` 65ec06548149
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 12209
- Answer-key check: no dataset ids or golden rows found in prompts

#### Reproduce

`TEAM=team.yml SEED=1010 PRESET=medium ROWS=50 make fight`. Messy file sha256 `c11501df30f4`. Team file sha256 `0cb25f424980`, stock `13571dac3037`.

### Does the delta hold? Five fresh seeds

After the last change to `team.yml` and the prompts, we ran five seeds we had never generated before. We decided beforehand that the last one, 1010, would be the scored card whatever it showed. Nothing was changed afterwards. Each column is one full fight (`ROWS=50 PRESET=medium`, same machine).

| Seed | 606 | 707 | 808 | 909 | 1010 | Mean |
|---|---|---|---|---|---|---|
| stock team (1.93 GB) | 44.7% | 55.7% | 50.5% | 59.4% | 55.1% | 53.1% |
| **featherweight-locks (0.99 GB)** | 92.9% | 92.0% | 94.5% | 94.1% | 94.4% | **93.6%** |
| **delta** | **+48.2** | **+36.3** | **+44.0** | **+34.7** | **+39.3** | **+40.5** |
| clean cells broken (stock / ours) | 9 / 0 | 8 / 0 | 12 / 0 | 6 / 0 | 1 / 0 | 36 / 0 |
| duplicates kept (ours) | 2 | 1 | 1 | 1 | 3 | 1.6 |
| request seconds (stock / ours) | 97.5 / 158.0 | 102.1 / 158.9 | 107.7 / 161.4 | 96.0 / 155.8 | 171.2 / 268.6 | 114.9 / 180.5 |

On seed 1010 both teams ran about 1.7x slower than on the other four, so the laptop was probably busy. We kept the card anyway because we had committed to it.

### How we got here: development seeds

The first version was tuned on seeds 11, 22 and 33 at `ROWS=20`, then measured on the five seeds below. We then read its wrong cells on 101, 303, 404 and 505 to find the last two fixes, so **these seeds are development seeds, not held-out ones, and the improved row is optimistic**. The fresh seeds above are the fair test.

| Seed | 101 | 202 | 303 | 404 | 505 | Mean |
|---|---|---|---|---|---|---|
| without the dedup stages | 85.4% / +34.2 | 74.7% / +18.7 | 85.2% / +38.6 | 79.5% / +34.9 | 84.1% / +36.4 | 81.8% / +32.6 |
| plus dedup stages | 87.8% / +36.6 | 90.1% / +37.4 | 94.3% / +48.8 | 95.2% / +49.4 | 92.0% / +44.3 | 91.9% / +43.3 |
| plus the last two fixes | 95.1% / +43.9 | 93.4% / +41.8 | 95.5% / +47.8 | 98.8% / +55.4 | 97.7% / +50.0 | 96.1% / +47.8 |
| without dedup, on `qwen2.5:3b` (1.93 GB) | +20.7 | +23.1 | +45.5 | +33.7 | +47.8 | +34.2 |

The "last two fixes" row was run with two example ids in the dedup prompt, which the answer-key check rejects. We removed them before the fresh seeds, and every fresh card passes `check-card`.

The last two fixes:

1. **Vendor.** The lock rewrote a correct "Print Hub" as "Desk Depot", because "Desk Depot" was one of its examples. New examples fixed it: 0 wrong in 130 single-row checks.
2. **Dedup.** These stages copied every value of every row and sometimes garbled the reply, so copies survived. Now they return only the id and `"drop": true`, with far fewer tokens. We also removed a `dedup_other` stage that had never received a row.

Twice the weights (3B) bought 1.6 points over the same 1.5B team, which is inside the noise, so the entry stays on 1.5B. Noise is large: two stock-vs-stock fights on one seed landed 13.4 points apart on this machine, which is why the claims here rest on five seeds and not one card.

Machine: Windows 11, i5-12450H, 16 GB RAM, RTX 4050 Laptop (6 GB). Ollama 0.40.19.

## 2. Team

`team.yml` and every prompt it uses (`prompts/fl_*.md`) are in the repo.

**Why this split.** A 1.5B model asked to "clean this row" changes things everywhere and breaks clean cells. Asked to fix one column, with every format the generator can produce spelled out, it is reliable. So the team is a chain of column locks. Each one is a single-voter `vote` stage, and a `vote` stage can only ever write its own column, so a mistake in the date stage cannot touch an amount. It runs one row at a time, because batching made the small model skip rows.

1. `gate` (route on `id`) sends rows with an empty id to `junk`, which marks them `drop`. Header repeats and dash rows never reach the other stages.
2. `amount`, `date`, `vendor`: one column each. The prompts list all seven amount formats and all seven date formats from the generator, and the 31 vendor names.
3. `by_vendor` (route on `vendor`) is the lookup table. The model kept filing vendors by how a name sounds ("Cable Depot" as utilities), so the route does the vendor-to-category mapping and each `cat_*` stage only writes one fixed word. Vendors the route does not know fall through to a general `category` stage. It is a safety net and rarely runs: one row on one of the five fresh seeds, none on the scored card.
4. `note` strips quotes and spaces, and never invents a note.
5. `bucket` (route on the now-clean `category`) feeds eight `dedup_*` map stages that mark every row `drop`. The referee refuses a drop on any id that has no other copy left and keeps one copy of a repeated id, so no real row can be lost (0 real rows dropped on every card). Dedup runs last, so every copy is already cleaned before one is kept. The organizer confirmed on Discord that this is allowed.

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
| **plus dedup stages** | **+36.6** | **+37.4** |

The dedup stages matter most where the file has many repeats (seed 202: +18.7 to +37.4).

**What lost.** One "expert" stage fixing every column on the same model scored +14.7 / +6.6. Merging the amount, date and vendor locks into one format stage scored +19.5 / +15.4. The same team on `qwen2.5:0.5b` falls apart (-37 to -76): 1.5B is the smallest model that can follow these locks.

**What we tried and cut.** An "honest" dedup stage that asked the model to find repeated ids. Neither the 1.5B nor the 3B model could do it reliably: it removed no duplicates, added about 13 s and changed one correct amount. Letting the referee's own keep-one-copy rule do the counting is both simpler and exact.

**What is left.** Over the five fresh seeds, the rows we kept had zero wrong dates, vendors or categories. The misses were blanked notes (unrecoverable), one note with trailing spaces, a few amounts the model left as they were ("2,336.39"), and 1 to 3 duplicates per file where the dedup reply skipped a row. Speed is the other cost: one row per request keeps a 1.5B model accurate, but the team takes about 1.6x the stock team's request time.

## 3. Feedback (the friction log)

**Where did setup or the fight slow you down or break?**

My PC restarted twice in the middle of setup, and partway through a fight Docker Desktop shut down on its own, so every fight failed with "Otari at http://localhost:8000 did not answer within 60s ... Is `docker compose up -d` running?" I had to start Docker Desktop again and rerun. Also on Windows, `make keys` failed with "Microsoft Visual C++ 14.0 or greater is required" because uv picked Python 3.15 and PyYAML could not build; I had to force Python 3.12 (`UV_PYTHON=3.12`).

**What did you look for in Otari (dashboard, logs, config) and not find?**

Every request in Sessions is named "python-httpx" with a random id, so I could not tell which stage of my team (amount, date, vendor...) sent it. Each request also shows up as its own session (4,646 "active sessions"), so I could not look at one fight as a single unit. And the Models page shows a price ($0.00/M tokens) but not the model's size in GB, its RAM use or its Ollama digest, which matter more than price for local models.

**Would you put Otari in front of your own local models after this? Why or why not?**

Yes. Seeing every request in one dashboard is useful, and one gateway for all my local models makes them easy to swap and track.

## 4. Video

**https://youtu.be/bPrsetcdMeI** (2:41)

It shows `make fight` running on my laptop, the fight card, and what changed in `team.yml` and why. The live run is only the start of a fight. The card shown is a complete run of the same command and file from earlier that night: 94.4% vs 56.2%. The official card in section 1 is a separate run of that file, 94.4% vs 55.1%: my score was the same and stock's moved.

It is a real screen recording of my laptop with my own voice. There is one cut, where a terminal window is replaced by footage of the fight card from the same recording.

Results website: https://featherweight-locks.vercel.app
