<p align="center">
  <a href="https://youtu.be/bPrsetcdMeI"><img src="assets/hero.svg" width="100%" alt="Featherweight Locks: 93.6% mean net repair against 53.1% for the stock team, with a 0.99 GB local model"></a>
</p>

<p align="center">
  <a href="https://youtu.be/bPrsetcdMeI"><img src="https://img.shields.io/badge/Watch_the_demo-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch the demo"></a>
  <a href="https://featherweight-locks.vercel.app"><img src="https://img.shields.io/badge/Results_website-f97316?style=for-the-badge&logo=vercel&logoColor=white" alt="Results website"></a>
  <a href="../SUBMISSION.md"><img src="https://img.shields.io/badge/Full_submission-12110f?style=for-the-badge&logo=readme&logoColor=white" alt="Full submission"></a>
  <a href="../team.yml"><img src="https://img.shields.io/badge/team.yml-3f3b35?style=for-the-badge&logo=yaml&logoColor=white" alt="team.yml"></a>
</p>

<p align="center">
  My entry for <b>Mozilla Otari Jam Sesh #1: Fight Night</b>.<br>
  A team of local models cleans a deliberately terrible spreadsheet. Mine uses half the model weights of the stock team and won all five fresh sheets.
</p>

## The idea

The stock team hands a 3B model ten whole rows at a time. It fixes a lot, but a model that rewrites whole rows can also break cells that were already right. Over five sheets it broke 36.

**I did not use a bigger model. I gave a smaller model smaller jobs.** Each cleaning stage sees one row and can write one column. Lookups are done by routes, not guessed by the model.

## The result

<img src="assets/results.svg" width="100%" alt="Net repair on five fresh sheets. Stock: 44.7, 55.7, 50.5, 59.4, 55.1. Mine: 92.9, 92.0, 94.5, 94.1, 94.4">

| | Stock team | **Featherweight Locks** |
|---|---|---|
| Model | `qwen2.5:3b`, 1.93 GB | **`qwen2.5:1.5b`, 0.99 GB** |
| Net repair, mean of 5 fresh sheets | 53.1% | **93.6%** (+40.5 points) |
| Net repair, official card (seed 1010) | 55.1% | **94.4%** (+39.3 points) |
| Good cells broken, 5 sheets | 36 | **0** |
| Real rows dropped | 0 | 0 |
| Requests served locally | 100% | 100% |
| Duplicates kept, 5 sheets | **0** | 8 |
| Request time, mean | **115 s** | 180 s |

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0.

## Watch it

<p align="center">
  <a href="https://youtu.be/bPrsetcdMeI"><img src="assets/video.png" width="720" alt="Watch the demo video on YouTube"></a><br>
  <b><a href="https://youtu.be/bPrsetcdMeI">Play the demo on YouTube</a></b>: <code>make fight</code> on my laptop, the fight card, and what I changed and why.
</p>

## How it works

<img src="assets/pipeline.svg" width="100%" alt="Pipeline: gate, amount lock, date lock, vendor lock, category route, note lock, dedup">

1. **Gate.** A route sends rows with no id to a junk stage.
2. **Amount, date and vendor locks.** Each is a `vote` stage, and a vote stage can only write its own column.
3. **Category lookup.** The model kept guessing from how a name sounds, so a route looks up the vendor and the next stage writes one fixed word.
4. **Note lock.** Strips quotes and spaces, and never invents a note.
5. **Dedup.** Every row is marked `drop`, and the referee keeps one copy of each id. The organizer confirmed on Discord that this is allowed.

The full flowchart and the reason for every stage are in [SUBMISSION.md](../SUBMISSION.md#2-team).

## Every stage earns its place

<img src="assets/ablation.svg" width="100%" alt="Removing any cleaning stage loses points; without category, amount or date the team falls below stock">

## Pound for pound

<img src="assets/weight.svg" width="100%" alt="Model weights 1.93 GB vs 0.99 GB, net repair per GB 28.5 vs 95.4">

On an earlier version without dedup, the 3B model (twice the weights) added only 1.6 points, which is inside the noise. A 0.5B model fell apart. 1.5B is the smallest size that could follow the locks.

## Screenshots

| `make fight` on my laptop | A fight card from the same team |
|---|---|
| <img src="assets/make-fight.png" alt="Terminal running make fight"> | <img src="assets/fight-card.png" alt="Fight card: 94.4% vs 56.2%, 0 clean cells broken vs 3"> |

<a href="https://featherweight-locks.vercel.app"><img src="assets/website.png" width="100%" alt="The results website"></a>

The card in the screenshot is the one in the video: a second full run of seed 1010, 94.4% vs 56.2%. The official card is in [SUBMISSION.md](../SUBMISSION.md#1-fight-card).

## Run it yourself

You need Docker, Ollama, uv and make. Setup details are in the [starter kit README](../README.md).

```bash
git clone https://github.com/parthpawar1117/otari-fight-night-featherweight.git
cd otari-fight-night-featherweight
SEED=1010 ROWS=50 PRESET=medium make fight
```

On Windows, if `uv` picks Python 3.15 and PyYAML fails to build, set `UV_PYTHON=3.12` first.

## Honest limits

- About **1.6x slower** than stock, because it sends about 290 small requests.
- **1 to 3 duplicates** still get through on each sheet.
- A few amounts with commas, such as `2,336.39`, are sometimes left unchanged.
- Notes that the generator blanked out cannot be recovered.

## Rules check

| Rule | This entry |
|---|---|
| Local models only | 100% of requests served locally |
| Plain public Ollama tag | `qwen2.5:1.5b` |
| Fits in 16 GB | 0.99 GB of weights, run on a 16 GB laptop |
| Scored settings | `PRESET=medium`, `ROWS=50` |
| Referee and stock team untouched | `check-card` passes |
| No golden rows or dataset ids in prompts | answer-key check is clean |

## Files

| File | What it is |
|---|---|
| [`team.yml`](../team.yml) | The team: 25 stages, one model |
| [`prompts/fl_*.md`](../prompts) | Every prompt it uses |
| [`SUBMISSION.md`](../SUBMISSION.md) | Fight card, design, tests and friction log |
| [`README.md`](../README.md) | Mozilla's starter kit guide, unchanged |

---

<p align="center">
  <img src="assets/logo.png" width="72" alt="Featherweight Locks logo"><br>
  Built by <a href="https://github.com/parthpawar1117">Parth Pawar</a> on <a href="https://github.com/mozilla-ai/otari">Otari</a> by Mozilla.ai, from the <a href="https://github.com/mozilla-ai/otari-fight-night">Fight Night starter kit</a>.
</p>
