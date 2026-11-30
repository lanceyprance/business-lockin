# Business Lock-In

Cram notes and a practice site for the **Business in Society** final exam (UCD, autumn 2026).

**Practice site:** https://lanceyprance.github.io/business-lockin/ (once GitHub Pages is on: Settings → Pages → branch `main`, folder `/ (root)`).

---

## The exam

- **Closed book.** Essay answers.
- **No past papers** exist for this module.
- You must know the **four Steiner and Steiner (2011) frameworks**.
- Bring **one company** you know well in your head. These notes use **Apple**, with **Patagonia** as the contrast.
- Date and layout weren't in the slides. The mocks assume **2 hours, 2 essays**.

---

## Where to start

1. [TOPICS.md](TOPICS.md): the 17 topics, weights and your progress.
2. [PLAN.md](PLAN.md): day by day, light around your Maths, DE and SSD exams.
3. [Essay toolkit](formula-sheet.md): everything to learn by heart, on one page.

---

## What's in the repo

| Folder / file | What |
|---|---|
| `notes/` | One file per topic. Slide snippets, 📐 Concept boxes, 🧠 checks, an "Apply it to your company" section and an essay method. |
| `questions/` | One end-of-topic test per topic. **Part A:** the lecturer's slide questions and the two exam-type questions. **Part B:** true/false, multiple choice and short essay tasks. |
| `mock/` | Three mock finals, two essays each, with model plans, model paragraphs and a marking guide. |
| `formula-sheet.md` | The essay toolkit: every learn-by-heart list on one page. (The file name stays the same as the other subjects' repos, for the hub.) |
| `questions-asked.md` | Your confusion questions, logged under each topic. |
| `img/` | Slide snippets, cut from the lecture decks. |
| `site/`, `index.html` | The practice site. It reads the markdown at runtime. Progress is saved in your browser (prefix `bis:`). |
| `tools/` | Checks: links, site parsing, slide crops. |

---

## About the answers

There are **no official answers**. Every model answer, plan and paragraph here is **mine**, written from the slides and checked against them. Where the slides had a slip, there's a ⚠️ note.

**Concept numbers** (📐 Concept 1 to 55) are global across the repo. "Topic 3 Concept 7" jumps to Mendelow's matrix.

**Topic 16 (taxes)** is built from general knowledge, because the deck only had the cover slides.

---

## Copyright

The `img/` folder holds snippets of the lecture slides. If this repo is public, the slides are visible to anyone. Consider making it private if that's a concern.

---

## Checks

```bash
python3 tools/check_links.py
```

```bash
node tools/check_site_parse.js .
```
