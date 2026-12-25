# Later · A Quiet Shelf

> An AI-powered personal media collection skill for discovering, saving, and journaling films and TV shows.
>
> Version 1.0.0 · MIT License

**Later** is a ticket-style film & TV collection you keep with your AI assistant. Stories you want to watch are saved as tear-off tickets; once watched, you keep the stub — with your rating and your reflection. Adding a title takes seconds: type a name, and verified metadata plus the real poster are retrieved for you. You just check, swap the cover if you like, and note why you want to watch it.

Later 是一个票根风格的 AI 影视收藏空间：想看的存成可撕票根，看过的收起票根写评分与感想；只输入片名即可自动检索信息与真实海报，还能导出带感想的观影长图发朋友圈。


## Why Later

- **Search-first adding** — type 信号， get candidates with year, category, synopsis and real posters; same-name works are listed for you to pick, never silently chosen.
- **Honest retrieval** — metadata and posters come from real web sources with provenance links stored. No AI-generated posters, no fabricated facts; if a poster can't be found reliably, you get an honest placeholder and can upload your own cover.
- **Duplicate guard** — adding the same work twice (watchlist or watched) prompts 「已经有这张票了」with the existing ticket; same title, different year is not blocked.
- **Covers you control** — uploads go through a 2:3 crop/zoom/rotate step, so screenshots become clean covers.
- **Reflections worth writing** — a large, auto-growing writing area, half-star ratings, watched dates.
- **Shareable long image** — export a 1080px card: poster-tinted header, perforated ticket edge with notched shadow, your full reflection on white. Long-press to save on your phone.
- **Chat-native** — ask your assistant to add, mark watched, edit, or swap covers in natural language; the same rules (retrieval, duplicates, delete confirmation) apply.

## How it works

Later is an AI **Skill**: a playbook your assistant follows to build and maintain a persistent collection Space for you, plus published actions (`searchtitle`, `addtitle`, `listtitles`, `markwatched`, `setposter`, …) so the assistant can manage the collection from chat. Your data lives in your own Space — this repository contains no collection data and no poster artwork.

## Install

1. Add this skill to your assistant (clone the repo into your skills directory, or install from the skill catalog if available).
2. Ask: *"Build me a Later space for my film and TV collection."*
3. Add your first title by name — in the Space with the search button, or in chat: *"Add Signal (2016) to my Later watchlist."*

## Design notes

Cream / deep-blue / mustard ticket aesthetic. Slim header so tickets enter view immediately; symmetric bottom navigation （待看 / + / 票根） with an optically centered plus; category tabs appear only once a title of that category exists; ticket stubs tinted by each poster's accent color; the stubs page drops the Later header so titles don't fight, keeping only the date badge.

## Data & privacy

- One record per title: titles, year, category, genre, synopsis, your reason, status, dates, rating, reflection, poster (stored in your Space, never hotlinked), accent color, and provenance links.
- Examples in this repo use **fictional data only**. No real collections, ratings, reflections, personal information, private URLs, or keys.
- Poster artwork is retrieved per user at runtime and stored in that user's Space; it is not bundled or redistributed here.
- Deletion always requires explicit confirmation.

## Repository contents

| File | Purpose |
| --- | --- |
| `SKILL.md` | The skill playbook: product spec, design system, retrieval/poster/duplicate rules, assistant workflow |
| `skill.yaml` | Skill metadata for the platform |
| `examples.md` | Fictional example data and conversation flows |
| `ACCEPTANCE.md` | Fresh-install and feature acceptance checklist |

## Status

Built and iterated in daily use; packaged from the working product. Capabilities listed here are implemented and verified in the reference Space; anything not yet verified is labeled as such in `ACCEPTANCE.md`.

## License

MIT — see `LICENSE`. Poster artwork belongs to its respective rights holders and is not included.
