# Project Status — Superseded by CallQA

**This fork is retained for reference only. Active development moved to
CallQA** (the `callqa` pipeline in the `jesu-devs/Anlprov` repository).

## What this repository was

This is our fork of [Callytics](https://github.com/bunyaminergen/Callytics),
an open-source call analytics project by Bunyamin Ergen. It was **phase 1**
of our call-quality initiative: we used it to validate the core idea —
that call recordings could be automatically turned into speaker-separated
transcripts, analyzed by AI, stored in a database, and reviewed on a
dashboard. No changes of our own were made to the upstream code.

## Why we moved on

Callytics proved the concept but was the wrong foundation for our
production system:

- **Hardware:** it requires a dedicated GPU server (12–24 GB VRAM) running
  self-hosted ML models (NeMo diarization, Whisper, Llama). Our
  infrastructure is standard cPanel shared hosting.
- **Focus:** it does generic call-center analytics (sentiment, profanity,
  topic, conflict detection). We needed scoring of *education sales calls*
  against our own rubric, with evidence for coaching.
- **Missing pieces for our workflow:** no automatic ingestion from agents'
  phones, no CRM integration, no multi-user manager/agent web apps
  (single-analyst SQLite + Grafana instead).

## What replaced it

**CallQA** (in `jesu-devs/Anlprov`) was built from scratch around cloud LLM
APIs (Google Gemini) instead of self-hosted models, runs entirely on cPanel
cron jobs + PHP apps, and covers the full business loop: an Android app
uploads recordings from agents' phones → the pipeline transcribes,
summarizes, and scores each call → summaries are pushed to LeadSquared and
surfaced in supervisor/agent dashboards.

For the full story and architecture, see **`PROJECT_OVERVIEW.md` in the
Anlprov repository**.
