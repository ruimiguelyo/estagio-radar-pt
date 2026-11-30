# Estágio Radar PT

> The source code is private. This page describes the project; I'm happy to walk through the code in an interview.

![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-3776ab)

An async Python pipeline that watches company career pages directly and tells me within minutes when a new software, AI or data internship opens in Portugal.

I built it because job boards are slow and noisy. Most good entry-level roles are posted on the company's own ATS first (Greenhouse, Lever, Workday...) and reach LinkedIn hours or days later, mixed in with senior roles and listings that were closed long ago. This tool skips the middle layer: it reads the ATS APIs directly, filters hard, and only notifies me about roles that are actually new.

## What it does

- **Pulls from 75+ company ATS boards directly**: Greenhouse, Ashby, Lever, SmartRecruiters, Recruitee, Teamtailor, Workday, Avature, SuccessFactors and Oracle HCM, plus LinkedIn, ITJobs, Teamlyzer, EURAXESS and a few community trackers.
- **Polls cheaply**: requests use HTTP ETags, so an unchanged board comes back as `304 Not Modified` and costs almost nothing. That is what makes polling every few minutes reasonable.
- **Filters and ranks**: location (Setúbal / Lisbon / remote in PT by default), seniority, stale or ghost postings, duplicates across sources. Each job gets a transparent score instead of a black-box ranking.
- **Stores everything in SQLite** and only alerts on jobs it has not seen before.
- **Notifies** through ntfy (phone push), Discord, Telegram or email.
- **Local dashboard** at `127.0.0.1:8765` to filter results and track status (saved, applied, interview) with notes.

## How it works

```
 config/sources.yaml
        │
        ▼
 ┌──────────────┐   async httpx / curl_cffi    ┌──────────────┐
 │  scrapers/   │ ───────────────────────────▶ │   ATS APIs   │
 │ (one per ATS)│ ◀─────── 200 or 304 ──────── │ & job boards │
 └──────┬───────┘                              └──────────────┘
        ▼
 normalize → dedup → filter_engine → scoring
        │
        ▼
   SQLite (storage.py) ──▶ notifiers (only new jobs)
        │
        ▼
   dashboard (local web UI)
```

Each source is a small scraper that maps its API into one shared Pydantic model, so adding a new ATS means writing one adapter and adding entries to `config/sources.yaml`.

## Testing and CI

The code has a pytest suite that runs on GitHub Actions on every push. A second scheduled workflow runs the scanner itself during the day.

Most of this project was written with AI coding agents. The tests are what let me move fast with them: the agent can change a scraper or the filter rules, and the suite tells me whether real job postings are still parsed, filtered and deduplicated the same way.

## Project layout

```
src/estagio_radar/
  scrapers/        one adapter per ATS / job board
  notifiers/       ntfy, Discord, Telegram, email
  pipeline.py      orchestrates a scan
  filter_engine.py location, seniority and freshness rules
  scoring.py       ranking
  storage.py       SQLite persistence
  dashboard.py     local web UI
tests/             pytest suite
config/            sources and company lists
```
