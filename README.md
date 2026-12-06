# Texas legislature: 89th Legislature, 2nd Called Session (2025), raw scrape (archived)

**Archived. Nothing runs here.** This repo holds the raw output of the one OpenStates scrape of this finished
session, run on 2026-12-05 after the session had ended. It is not the data most people want:
**for the bills, votes and text, use [`govbot-archive/tx-892`](https://github.com/govbot-archive/tx-892)**, which was formatted from this scrape.
Its README lists what is missing; its [PROVENANCE.md](https://github.com/govbot-archive/tx-892/blob/HEAD/PROVENANCE.md) says how the
scrape was run, formatted and checked.

## What this repo is
- The scrape: run [47579579365](https://github.com/govbot-archive/tx-892-scraper/actions/runs/47579579365), 2026-12-05, on Govbot's home runner (Ida): OpenStates' `tx` scraper, `bills votes`. Its output is commit [`67b769bd`](https://github.com/govbot-archive/tx-892-scraper/tree/67b769bdd8f464bd3c6ac6ff2fc733b228c1fb69); nothing was scraped after it.
- It was `govbot-openstates-scrapers/tx-892-scraper` until 2026-12-06, when it moved here with the data repo.
  Its workflows were removed before the move; they stay in the git history.
- Kept as the source the data repo was built from, so the formatting can be checked or redone.

## Layout
- `_data/tx/`: the scraper's JSON files, as OpenStates wrote them (one file per bill, vote event and so on).
- `.windycivi/`: the pipeline's own bookkeeping from the scrape (warning history).

Part of [Govbot](https://github.com/chihacknight/govbot) (Chi Hack Night).
