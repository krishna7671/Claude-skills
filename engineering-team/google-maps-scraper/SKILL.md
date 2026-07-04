---
name: "google-maps-scraper"
description: "Google Maps business lead scraping via a local gosom/google-maps-scraper Docker service — job creation, polling, CSV cleanup, rate-limit and compliance guardrails."
version: 1.0.0
author: Alireza Rezvani
license: MIT
tags:
  - engineering
  - integration
  - scraping
  - lead-generation
agents:
  - claude-code
  - codex-cli
  - openclaw
---

# Google Maps Scraper

Drives a locally-run, open-source Google Maps scraper ([`gosom/google-maps-scraper`](https://github.com/gosom/google-maps-scraper) via Docker) to turn a business type + location into a clean lead list — name, phone, email, website, category, address, rating, and review count. Wraps the scraper's REST API with a create → poll → download → clean workflow and applies rate-limit and data-compliance guardrails automatically, since a chat AI hitting `maps.google.com` directly gets blocked by a consent wall and JS-rendered content.

## Capabilities

- Local setup guidance: run the scraper via `docker compose up -d`, binding the API to `127.0.0.1:8080` only (no public exposure without an auth proxy)
- Job creation against `POST /api/v1/jobs` with `keywords`, `lat`/`lon`, `depth`, `lang`, `zoom`, `radius`, and `email`/`proxies` options
- Status polling against `GET /api/v1/jobs/{id}` in the background (never a foreground `sleep` loop) until `Status` is `ok` or `failed`
- Result retrieval via `GET /api/v1/jobs/{id}/download` and reduction of the ~34-column raw CSV to lead-focused fields: `title, phone, emails, website, category, address, review_rating, review_count`
- Optional social-profile enrichment (Instagram/Facebook/LinkedIn) by regex-scanning each business's own website — never by fetching every site through the model's own web tools
- Rate-limit awareness: start at `depth 5`, run one job at a time, and rotate SOCKS5/HTTP proxies via a `proxies` array for large or repeated jobs
- Compliance guardrails: flags large/high-volume jobs and reminds about GDPR/CCPA/CAN-SPAM handling of scraped emails and phone numbers; refuses individual-surveillance, spam, or harassment use cases

## Usage

Describe the lead list you want — e.g. "scrape coffee shops in Austin, TX" or "find gyms in Miami with phone numbers and websites." Make sure the scraper container is running first (`docker compose up -d` against the `gosom/google-maps-scraper` image, port 8080 bound to localhost). The skill then creates the job, polls for completion, downloads the CSV, and returns a cleaned lead table with row counts and a sample of results rather than dumping the full file into chat. Treat output as leads to verify, not a redistributable dataset.

Credit: this skill documents how to drive the open-source [`gosom/google-maps-scraper`](https://github.com/gosom/google-maps-scraper) (MIT licensed, © Georgios Komninos) responsibly. It does not bundle or redistribute that project's code.
