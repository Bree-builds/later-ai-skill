# Later · A Quiet Shelf — AI Film & TV Collection Skill

Version 1.0.0. An AI-powered personal media collection skill for discovering, saving, and journaling films and TV shows.

Build the user a personal film/TV collection Space called **Later**, and maintain it with them in chat. The idea: stories you want to watch are saved as tear-off tickets; once watched, the ticket stub is kept with a rating and a reflection. Adding a title should take seconds — the user types a name, the system retrieves verified metadata and the real poster, and the user only checks, optionally swaps the cover, and adds why they want to watch it.

Later （中文说明）: 一个票根风格的影视收藏空间。想看的存成可撕票根，看过的收起票根并写评分与感想；只需输入片名即可自动检索信息与真实海报。

## Agree the setup first

- Confirm the name (default **Later**) and language of the UI. The reference design is Chinese-first with English accents; adapt labels to the user's language, keep the ticket metaphor.
- Start empty, or seed up to three starter titles the user names. Never seed with anyone else's collection, ratings, or reflections.
- Confirm the workflow: titles can be added inside the Space (search or manual) and from chat by natural language. Both paths must work and share the same duplicate guard.

## Build the Space

Create a fullstack Space with persistent data and public-web-read capability (runtime retrieval of title metadata and posters). It holds a personal collection: private by default, never share it or its data without the owner's explicit request.

### Data model — one record per title

- `titleZh` (display title), `titleOriginal`, `year`, `category` （电影 / 剧集 / 纪录片 / 动画 / 综艺 — movie / series / documentary / animation / variety), `genre`
- `synopsis` — one-line introduction; `reason` — the user's own "why I want to watch this" （想看理由）, shown in preference to the synopsis on the ticket
- `status` — `watchlist` （待看） or `watched` （已看 / 我的票根）
- `addedDate`, `watchedDate`, `rating` (half-star, 0.5–5, or null = unrated), `reflection` （感想， free text, may be long)
- `posterUrl` — poster stored in the Space's own blob storage, **never hotlinked**; `accentColor` sampled from the poster for tinting
- `sourceUrl`, `posterSourceUrl` — provenance links, stored for traceability, not shown as form fields

### Published actions (assistant-callable)

Publish lowercase actions so the assistant can maintain the collection from chat:

- `listtitles` — list titles, filterable by status and category; watchlist newest-added first, watched most-recently-watched first
- `searchtitle` — web search by name; returns up to 5 candidates (see Retrieval rules)
- `addtitle` — add to watchlist; accepts a real poster URL (downloaded into storage) and runs the duplicate guard; returns a duplicate result instead of writing when matched, unless forced
- `updatetitle` — update fields by id; null clears a nullable field
- `deletetitle` — permanently delete a title and its stored poster; **confirm with the user before calling — this cannot be undone**
- `markwatched` — 收起票根： move to watched with optional date (default today), rating, reflection
- `movetowatchlist` — move back to watchlist, keeping rating/reflection/date in case it is watched again
- `setposter` — replace poster from an uploaded image file or a real poster URL (downloaded into storage)

## Interface design

Cream / deep-blue / mustard ticket aesthetic, mobile-first, centered and width-capped on desktop.

- **Header (watchlist only):** compact — small eyebrow line (e.g. "A QUIET SHELF"), the word **Later**, one short subtitle line （把故事先放在这里，等生活空出来一点。), and a small circular date badge top-right. Keep it slim: tickets should enter view immediately, the header must not take half the screen.
- **Bottom navigation:** a floating symmetric pill — 待看 (watchlist) left, a round mustard **+** button exactly centered (draw the plus as SVG so it is optically centered; a text "+" glyph sits off-center), 票根 (stubs) right. Left/right tabs equal width, equal gaps to the + button, counts as small superscripts.
- **Category tabs:** All plus one tab per category **only once a title of that category exists** （电影/剧集/纪录片…). Small and quiet, in a single horizontally scrollable row that never wraps (hide the scrollbar; the selected tab scrolls into view) — a lone last category must never dangle on a second line.
- **Watchlist tickets:** each ticket is two parts split by a dashed perforation with semicircular notches bitten into both edges. Left: category tag, title, one-line synopsis or the user's reason (reason wins; max two lines), `Added YYYY.MM.DD`. Right: the real poster, fairly large within its stub, on a background tinted with the poster's accent color. Tickets are slim — several visible per screen.
- **Ticket tap (watchlist):** a sheet offering 收起票根 ("watched — keep the stub"), 删除这张票 (delete, with confirmation), keep-for-later, plus edit and change-cover entries.
- **收起票根 flow:** watched date (editable), half-star rating (clearable), and a **large reflection writing area** — starts around 40% of screen height, auto-grows with content (to ~60%, then scrolls inside), comfortable type, character count, sticky save button, keyboard-aware so input and save stay visible. All fields optional: a stub can be kept with no rating and no reflection.
- **我的票根 (stubs) page:** no Later header (it fights the page title); instead 我的票根 + one line （已经发生过的故事，先收在这里。), keeping the date badge top-right on the same row. Poster grid with title, 观看于 date, stars or 未评分. Tap opens detail: poster, category, titles, year, genre, watched date, stars, synopsis, reflection; edit reflection/rating, move back to watchlist, delete (confirm), change cover, and 保存长图 (export, below).

## Adding titles — search first, manual always available

- The add form leads with the title name and a **搜索 (Search)** button beside it. The user types just a name (e.g. 信号） and taps search; the form auto-fills original title, year, genre, category, one-line synopsis, and the real poster preview. The user then only checks, optionally changes the cover or synopsis, and writes their reason.
- Same-name works return a **candidate list** (title + year + category + small poster, marking ones already in the collection as 已加入）; the user picks — never silently choose among same-name works.
- Everything auto-filled stays editable. A reason the user already typed is never overwritten by search.
- Search shows a loading state; failure or no reliable result says so plainly and keeps manual entry. Manual add (with optional cover upload) always works.
- Source/provenance links are stored silently; do not show link input fields in the form.

## Retrieval and poster rules (non-negotiable)

- **Real metadata only.** Title, original title, year, category, genre, and synopsis come from actual web retrieval. If something cannot be found, label it missing — never fabricate facts or image URLs.
- **Real posters only.** The poster must be the work's actual released poster/cover art. Never use an AI-generated image as a poster, and never substitute a lookalike. If no reliable poster is found, leave the cover empty (placeholder) and let the user upload one — an honest placeholder beats a fake poster.
- **Verify the match.** Check the downloaded poster actually belongs to that work (title/ artwork consistent with the candidate) before attaching it. Download it into the Space's own storage; keep the source URL for provenance. Hotlinks break and are not acceptable as the stored cover.
- **Adopt the preview.** The poster downloaded for search preview is the exact image saved on add — do not re-download at save time. A ticket and its cover appear together; if a cover cannot be saved, tell the user at that moment instead of silently showing a placeholder.
- Search quality varies by source: a candidate may occasionally arrive without a poster. Say so; the user can upload a cover. Do not paper over gaps.

## Duplicate guard

Check for the same work at three moments: while typing in the add form, when picking a search candidate, and on submit — across **both** watchlist and watched. A match is: same display title (normalized for spaces/punctuation/full-half width) with same year (or either year missing), or same source URL, or same original title with same year.

- On a match, prompt **「已经有这张票了」** showing the existing ticket (small poster, title, year, category, status, added/watched date) with options: view the existing ticket, add anyway (only on the user's insistence), or cancel.
- Same title, different year (remakes, different seasons/works) must not be blocked — show the year in the prompt so the user can judge.
- The `addtitle` action enforces the same guard server-side: on match it returns the duplicate and existing record without writing; a force flag is required to add anyway. Chat-based adds follow the same rule — list/search first, never create a duplicate silently.

## Covers: upload with crop adjustment

- Any cover upload (add form, edit, change-cover) opens a crop step first — never upload raw. Fixed 2:3 frame matching ticket display, area outside dimmed with rule-of-thirds guides; drag to position, pinch/slider/wheel to zoom, optional 90° rotate; Cancel / 使用这张封面. Confirm exports the framed region (e.g. 800×1200) and saves that. Screenshots with black bars or extra content must be fixable by drag/zoom. What is in the frame is exactly the final cover.

## Export: 保存长图 (shareable long-image card)

From a watched stub's detail, generate a long image (1080px wide; height grows with the reflection) for sharing (e.g. Moments):

- Top section: poster, category tag, display title, original title · year · genre, watched date, stars — on a **pale tint of the poster's accent color**, pale enough that text stays clearly readable.
- Dashed perforation with semicircular notches bitten into both card edges. The card, notches included, is one silhouette: its shadow follows the notch curve (shadow indents along the arc) — never a straight shadow line across the notch, never full circles stuck on the edges.
- Reflection text directly on the white card (no inner tinted panel, no 「我的感想」 heading — readers can tell), **without** the synopsis line, source links, or buttons. A small footer line (e.g. "Later · 已经发生过的故事") is fine.
- The white card must visibly float on the cream outer background: a clearly readable warm-toned shadow (layered: wide soft + tight edge), outer background deep enough to separate.
- Preview first, then save: on phones the reliable path is **long-press the preview image to save to the photo album** — show that as a hint line on an opaque bottom bar (never transparent over page content). Do not rely on share/download buttons inside an in-app webview; they may silently fail. The preview must be a real image element with the long-press menu enabled.
- No reflection yet: the reflection area is simply omitted.

## Assistant workflow in chat

- "Add X" → `searchtitle` first; if one clear candidate, confirm the essentials with the user when ambiguous, then `addtitle` with the retrieved metadata and poster; read back with `listtitles` and report what was added. If several same-name candidates, present them and let the user pick.
- "I watched X" → find it (watchlist or new), `markwatched` with date/rating/reflection as given; ask only for what's missing and worth recording.
- Edits, cover swaps, moving back to watchlist: use the actions, then verify by reading back.
- **Deletion always needs the user's explicit confirmation in this conversation**, naming the title. Inside the Space, deletes require a second confirmation.
- Report honestly: what was retrieved, what was missing (e.g. no poster found), what remains unverified. A delivered build is not user acceptance; invite the user to check the exact spot that changed.

## Privacy and safety

- The collection, ratings, reflections, and reasons are the user's private data. They live in the Space — not in this skill, examples, templates, or shared packages. Examples must use clearly fictional data.
- Never bundle or redistribute poster artwork in the skill package; posters are retrieved per-user at runtime and stored in that user's Space, with provenance links kept.
- No keys, tokens, private Space URLs, or personal information in any shipped file.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
