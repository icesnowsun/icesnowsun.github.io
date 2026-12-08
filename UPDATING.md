# Updating this site

Notes to self for `icesnowsun.github.io`. Built on
[al-folio](https://github.com/alshedivat/al-folio) **v1.x**.

Edit files on github.com (pencil icon → commit). Every push to `main` triggers a
build that takes ~4 minutes and writes to the `gh-pages` branch. Never edit
`gh-pages` by hand.

---

## The CV lives in two places

This is the thing most often forgotten. The web CV and the PDF are **separate
files** and do not update each other.

| File                | What it is                                            |
| ------------------- | ----------------------------------------------------- |
| `_pages/cv.md`      | The `/cv/` page visitors read — hand-written Markdown |
| `assets/pdf/cv.pdf` | The file behind the "Download PDF" button             |

**When the CV changes, update both.** Updating only the PDF leaves the page
contradicting it, which reads worse than not updating at all.

The PDF is generated from the Word CV (`Xue_Yu_Stanford_DBDS_CV_*.docx`):
File → Save As → PDF, rename to `cv.pdf`, then upload to `assets/pdf/`
(overwrite). The filename must stay exactly `cv.pdf` — two places reference it:

- `_pages/cv.md` → `cv_pdf: /assets/pdf/cv.pdf`
- `_data/socials.yml` → `cv_pdf: /assets/pdf/cv.pdf`

---

## Adding a news item

Create `_news/announcement_N.md` with the next number:

```markdown
---
layout: post
date: 2026-12-08 09:00:00-0800
inline: true
related_posts: false
---

Short sentence. [[link]](https://example.com)
```

**Use today's date, never a future date.** Jekyll silently skips future-dated
content — the item will not appear and nothing will warn you. For an upcoming
event, date it the day you announce it and put the event date in the sentence:
"Upcoming: invited speaker at X, 18 November 2026."

The homepage shows the newest `limit:` items, set in `_pages/about.md` under
`announcements:`. Raise that number when you add items, or the oldest drop off.

---

## Adding a publication

Paste the BibTeX into `_bibliography/papers.bib`. Google Scholar exports it:
profile → click paper → Cite → BibTeX. Then add al-folio's extra fields:

```
abbr={JAMA Netw Open}     small tag on the left
selected={true}           show on the homepage
bibtex_show={true}        adds a "Bib" button
doi={10.xxxx/yyyy}        and html={https://doi.org/...}
pmid={38123456}           PubMed button
award={...}               highlighted note, markdown allowed
award_name={Short tag}    ribbon text
```

Ordering is automatic — newest first, grouped by year. Don't sort by hand.

Author names: write mine as `Yu, Xue` so the theme bolds it. The matching is
configured in `_config.yml`:

```yaml
scholar:
  last_name: [Yu]
  first_name: [Xue, X., Snow, S.]
```

That list covers both bylines I publish under. The match is on the name string,
not on ORCID — on a paper with another `X. Yu`, both get bolded. Check the
rendered page.

Manuscripts in preparation go in the hand-written block at the top of
`_pages/publications.md`, kept separate from published work.

---

## Where things live

| What                                     | File                       |
| ---------------------------------------- | -------------------------- |
| Homepage bio                             | `_pages/about.md`          |
| Web CV                                   | `_pages/cv.md`             |
| Publications page                        | `_pages/publications.md`   |
| Research project cards                   | `_projects/1–4_project.md` |
| News items                               | `_news/announcement_*.md`  |
| Social links, ORCID, Scholar ID, CV path | `_data/socials.yml`        |
| Site title, name, URL, citation style    | `_config.yml`              |

**Social links are in `_data/socials.yml`, not `_config.yml`.** al-folio v1.x
moved them. Most tutorials online predate this and will send you to the wrong
file; the icon just won't appear.

`_data/cv.yml` is unused — kept in case the card-style CV layout is ever wanted
back. Editing it changes nothing.

Project card images are optional. A `img:` line pointing at a file that doesn't
exist renders a **broken-image icon**, which looks worse than no image. If you
don't have a picture, delete the `img:` line.

---

## Identifiers

- GitHub: `icesnowsun`
- ORCID: `0000-0002-6051-3241`
- Google Scholar: `-yFgrd8AAAAJ`
- X: `Snow_XueYu`

---

## When a change doesn't show up

Work through these in order — they are different problems with different fixes.

**1. Is Pages even turned on?**
Settings → Pages. Source must be **Deploy from a branch**, branch
**`gh-pages`**, folder **`/ (root)`**.

This silently reset to `None` once (found December 2026), which made the whole
site 404 for an unknown stretch — the repo and `gh-pages` were untouched, Pages
just wasn't publishing. Nothing warns you. **Check this first.**

**2. Did the build actually publish?**
Compare the `gh-pages` branch head against `main`:

```
https://github.com/icesnowsun/icesnowsun.github.io/branches
```

The `gh-pages` commit message says which `main` commit it was built from
("Deploying to gh-pages from @ …"). If it is behind, the build ran but the push
didn't land — this happened once with a green checkmark in Actions. Fix: open
the Actions run → **Re-run all jobs**.

**3. Is it just cache?**
GitHub's CDN holds HTML for several minutes, and al-folio registers a service
worker that caches aggressively. Open the page in a private window — that
bypasses both and tells you whether the server content is actually new.

`view-source:https://icesnowsun.github.io/` also shows what the server sent,
not what the browser cached.

**4. Did the build fail?**
Actions tab → the **Deploy site** workflow. A red X with a permissions error
means Settings → Actions → General → Workflow permissions got set back to
read-only; it needs **Read and write permissions**.

---

## Known gotchas

- **Future-dated content is skipped silently.** See the news section above.
- **`baseurl:` in `_config.yml` must be present and empty.** Not `/`, not
  deleted. Wrong value breaks all CSS.
- **Repo must stay public.** GitHub Pages on a free account requires it. That
  also means everything here is public, including `cv.pdf`.
- **Don't touch** `third_party_libraries:` in `_config.yml` (CDN integrity
  hashes), the `al_folio:` block, `plugins:`, or `theme:`.
- **YAML is whitespace-sensitive** and its errors are unhelpful. A colon inside
  an unquoted value breaks the file: write
  `name: "LLMs for Statisticians: Fundamentals"` with quotes, or the build dies.
  Paste into yamllint.com if a build fails mysteriously.
