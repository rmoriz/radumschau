# Lisa / Radumschau

**A newsroom that runs itself.**

From Monday to Friday, an AI journalist named Lisa Radieschen reads the official
municipal gazette of Munich, picks out everything related to cycling and
transport policy, comments on it with a clear point of view, and publishes the
result — as a social post, as a narrated podcast episode, as a YouTube video,
and on its own website. No editor in between. Since July 2025.

📖 [Deutsche Version](README.md)

---

## What happens automatically

One document goes in, four formats come out — Monday to Friday from 12:30,
unattended. The steps run in sequence, not in parallel: each one starts only
after the previous one has written its result.

| # | Step |
| --- | --- |
| 1 | **12:30** — The official gazette PDF is downloaded. It is often late, so the pipeline waits up to two hours and retries. |
| 2 | **then** — Layout analysis and OCR turn the PDF into structured Markdown; a language model turns that into JSON with a summary, the relevant items, upcoming dates, and a ready-to-publish social post. |
| 3 | **then** — A bot checks whether this issue has already been posted and publishes exactly once per issue to the Fediverse. |
| 4 | **then** — The post is cleaned up, rewritten as a spoken script, voiced by two speakers, mixed with music and stingers, and published as an episode with chapter markers. |
| 5 | **then** — The episode becomes a video with a static frame and the original audio, uploaded to YouTube. |
| 6 | **then** — RSS feed, podcast platforms, and the website follow automatically. |

Everything is repeatable: each step detects what is already done and only does
the rest. An interrupted run resumes where it stopped instead of starting over.

---

## The chain

```
Municipal gazette (PDF)
        │
        │  layout + OCR → Markdown → language model
        ▼
   structured JSON ──► social post (Fediverse)
        │
        │  rewrite → speech synthesis → mixing
        ▼
   podcast episode (AAC, chapters, cover) ──► RSS feed
        │                                     │
        │  static frame + original audio      │  episode list in the browser
        ▼                                     ▼
   YouTube video                        radumschau.de + podcast apps
```

One source, four outlets. Every episode links back to the post it came from.

---

## The stack

| Layer | Tool | Why |
| --- | --- | --- |
| Documents | **Docling** (layout analysis, tables, OCR) | A municipal PDF is not plain text. Columns, tables, and reading order must be understood before a model can do anything useful with it. |
| Text | **OpenRouter** with primary and fallback models | Model choice without vendor lock-in, resilience against rate limits, free models as the default. |
| Publishing | **Buntspecht** (Bun/TypeScript, Mastodon + Bluesky) | A bot framework with providers, middleware, dedupe, and cache — reusable for any topic. |
| Speech | **Gemini 3.8 Flash TTS** via OpenRouter, **ffmpeg** | Two speakers, 48 kHz, loudness normalisation, chapter markers, music bed — radio craft as code. |
| Storage | **S3-compatible object storage** | Publicly readable episodes, private writes, hard quota, no server maintenance. |
| Video | **Headless Chromium** + **ffmpeg** + **YouTube Data API** | One frame rendered once, looped into a video: four seconds instead of 86 per episode. |
| Website | **a single static HTML file** | No build, no framework, no tracking. The episode list reads the feed in the browser. |
| Operations | **Docker**, **systemd timers**, **Chef**, **nginx/Caddy**, **Let's Encrypt** | Reproducible containers, scheduled runs, declarative hosts, TLS without manual work. |
| Transparency | Bot flag, AI notice, synthetic-media flag | What is AI-made says so — in the profile, in every episode, in the video metadata. |

---

## The repositories

Six repositories, one result. Every block runs on its own and depends only on
the previous block's output, not on its code.

| Repository | Job |
| --- | --- |
| **rubot** | PDF in, structured JSON out: download, layout analysis, OCR, language model, cache, retries. |
| **buntspecht** | The publishing bot: providers, middleware, dedupe, cache, multiple platforms. Lisa uses just one provider out of many. |
| **lisa-podcast** | The podcast factory: script, two voices, music, mixing, upload, RSS feed. |
| **lisa-video-podcast** | The video factory: static frame, original audio, YouTube upload with state and duplicate protection. |
| **radumschau.de** | The website: one static file, subscribe links, episode list, infrastructure page. |
| **Operations** | Infrastructure as code: containers, scheduled runs, reverse proxy, TLS, deployment. |

Plus two projects beyond these six: **radlschau** places Lisa's posts next to
those of Munich's cycling reporting service — same source, different surface.
And this overview itself.

All projects are licensed under **AGPL-3.0**. The source code is currently not
public; access and reuse are arranged per project.

---

## The engineering behind it

**Idempotence instead of hope.** Every run first checks what already exists: a
key per issue prevents double posts, text hashes prevent unnecessary
re-recording, upload markers prevent duplicate uploads, and a local state plus
a check in the target channel prevent duplicate videos. A restart is a normal
operating condition, not an emergency.

**Visible failure.** An exit code and an intact old file beat a half-overwritten
state. If only the rewrite fails, an episode is still produced with fixed text —
the failure stays visible instead of silently disappearing.

**Cost awareness.** Text models run free or cheap; only rewriting and speech
synthesis are paid for. The website makes zero third-party requests, episodes
live in own storage rather than a podcast host.

**Editorial guardrails.** The persona has an attitude but no freedom with
facts: sources are linked, dates are validated deterministically against a
window, uncertain items go into a review state instead of into the episode. A
model may phrase, not invent.

**Privacy by default.** No analytics, no cookies, no external fonts, no embeds.
What is not needed is not built in.

**Traceability.** Every run writes a log, every state lives in a file, every
stage can be run on its own and inspected with `--dry-run`.

---

## Numbers

| | |
| --- | --- |
| In production | since July 2025, Monday to Friday |
| Fediverse posts | more than 460 |
| Podcast episodes | 5 (since late November 2026), 3–4 minutes each |
| Video episodes | 5, public on YouTube |
| Distribution | Fediverse, RSS, Spotify, Apple Podcasts, Deezer, Amazon Music, YouTube, Castbox, Overcast, AntennaPod, Pocket Casts |
| Repositories | 6, each block runnable on its own |
| Website | 1 HTML file, 0 third-party requests |
| Editorial effort per day | 0 minutes |

---

## Limits

This is an experiment, and it says so:

- **Nobody reviews before publication.** That is why the AI notice appears in
  every episode and in the profile.
- **No archive, no transcripts, no full-text search.** The feed carries the
  latest 14 episodes.
- **Video uploads run in a controlled way**, not hourly — the YouTube quota
  allows six uploads per day.
- **One topic, one city.** The mechanics transfer; the prompt does not.

---

## Transferable

The same building blocks carry other topics: association newsletters, regulatory
publications, product announcements, urban planning, funding programmes,
committee minutes. Wherever a PDF or a web page appears regularly and should
become text, audio, video, and a feed, the chain works unchanged.

Relevant for anyone who wants to

- reliably extract structured data from documents with difficult layouts,
- publish automatically but with a clear editorial line,
- produce podcasts or videos without manual editing,
- run a pipeline that simply continues after an interruption,
- label AI-generated content transparently.

Contact and more: [roland.io](https://roland.io/) · [github.com/rmoriz](https://github.com/rmoriz)

---

## Provenance

All projects are licensed under AGPL-3.0; the source code is currently not
public. Episodes are published under CC BY-NC-SA 4.0. All content is
AI-generated and not editorially reviewed.

- Profile: <https://social.entrypoint.sh/@lisa_radieschen>
- Podcast: <https://radumschau.de/>
- Feed: <https://dl.radumschau.de/podcast/feed.rss>
- YouTube: <https://www.youtube.com/@Radumschau>
