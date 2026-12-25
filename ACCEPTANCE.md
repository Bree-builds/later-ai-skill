# Fresh-install & feature acceptance checklist

Run this in a **brand-new Space** built only from this skill (no data carried over from any existing collection), on a real phone where noted. Every item must pass before publishing a release. Record date, device, and pass/fail for each.

## Install

- [ ] Skill installs/loads without errors; assistant can describe what Later does from `SKILL.md` alone.
- [ ] New Space builds with persistent storage and public-web-read capability; empty state renders cleanly (no sample data, no one else's collection).
- [ ] Published actions exist with lowercase names: `listtitles`, `searchtitle`, `addtitle`, `updatetitle`, `deletetitle`, `markwatched`, `movetowatchlist`, `setposter`.

## Search & add

- [ ] Type only a name (e.g. 信号）, tap 搜索： candidates return with title/year/category/genre/synopsis and real poster previews; same-name works are listed, none auto-chosen.
- [ ] Pick a candidate: form auto-fills original title, year, genre, category, synopsis, poster; source links are stored but no link fields show in the form.
- [ ] A reason typed before searching is not overwritten.
- [ ] Save: ticket and cover appear together (no placeholder flash, no re-download gap); poster is served from Space storage, not hotlinked.
- [ ] Search a nonsense title: clear "not found" message, manual entry still works, nothing fabricated.
- [ ] Search a title with no reliable poster: cover left as honest placeholder with a plain explanation; no generated/lookalike image.
- [ ] Manual add without search works, with and without an uploaded cover.

## Duplicate guard

- [ ] Re-add an existing watchlist title: 「已经有这张票了」prompt with existing ticket details; cancel adds nothing; view opens the existing ticket; add-anyway only after explicit choice.
- [ ] Re-add a watched title: same prompt, showing watched status/date.
- [ ] Same title, different year: not blocked.
- [ ] Chat add of an existing title: assistant detects the duplicate and asks instead of writing.

## Watchlist & stubs

- [ ] Header is slim; tickets visible immediately; bottom nav symmetric （待看 / + / 票根）, plus optically centered, counts as superscripts.
- [ ] Category tabs show only categories that exist, in one horizontally scrollable row that never wraps; adding the first documentary/animation makes its tab appear.
- [ ] Ticket: category tag, title, reason-over-synopsis (max two lines), Added date, poster large in a poster-tinted stub, dashed perforation with semicircular notches.
- [ ] 收起票根： date editable, half-star rating settable/clearable, reflection area large and auto-growing, keyboard does not cover input or save; saving with no rating/reflection works.
- [ ] 票根 page: no Later header, date badge kept top-right; grid shows poster, title, watched date, stars/未评分； detail shows full reflection; edit, move-back, delete (second confirmation) all work.

## Cover upload & crop

- [ ] Upload a screenshot with black bars: crop step opens (2:3 frame, dimmed outside, guides); drag + pinch/slider zoom + rotate work on a real phone (pinch must be verified on device — it cannot be simulated in desktop probes).
- [ ] Confirm: saved cover matches the framed region exactly; cancel keeps the previous cover.

## Long-image export

- [ ] Export from a stub with a long reflection: 1080px wide, full text, no truncation; header on pale poster tint with readable text; no synopsis line, no 「我的感想」heading, reflection directly on white.
- [ ] Perforation notches are semicircular bites; shadow follows the notch arc (no straight line across, no full circles); white card clearly floats on the cream background.
- [ ] Preview bottom bar is opaque with a legible 「长按图片保存到相册」hint; long-press on a real phone saves to the photo album.
- [ ] Export with no reflection: reflection area omitted, layout still clean.

## Chat workflow & safety

- [ ] "Add X" / "I watched X" / edit / cover swap via chat all land correctly and are verified by reading back.
- [ ] Delete via chat asks for explicit confirmation naming the title before deleting.
- [ ] No real collection data, reflections, personal info, private URLs, keys, or bundled poster artwork anywhere in the package (grep before release).
- [ ] README screenshot (if any) uses fictional data from a fresh install.
