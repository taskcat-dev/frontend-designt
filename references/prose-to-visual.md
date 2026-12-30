# prose-to-visual — visuals-forward replacements for the hero + blurb tic

**What this is.** A catalog of forms that replace an explanatory paragraph with a picture. Load it when a layout has fallen into **hero one-liner + blurb paragraph** — the single most persistent Claude layout tic — or any time prose is carrying a relationship a visual could carry better.

**Scope.** `SKILL.md`'s `## Choosing a form` maps *data shape → form* for dashboards and status UI. This file maps *prose shape → form* for editorial surfaces: brochures, reports, one-pagers, landing pages, anything with headings and body copy.

**No stylesheets here, on purpose.** Each entry names the form and the decision behind it, plus the minimum structural note needed to build it. CSS goes stale and every project has its own tokens.

**Growth rule.** Entries enter this file only after shipping in a real artifact, with the before/after recorded. A catalog padded to a round number is worse than a short one, because a reader can no longer tell which entries were ever tested.

---

## The tell

A page whose body is a 29pt headline making a claim, followed by a 300-400 character paragraph explaining that claim, followed by the actual content. It reads as designed and skims as noise.

Two mechanical symptoms, both countable: a deck paragraph over ~250 characters, and a deck whose sentences map one-to-one onto the cards directly beneath it.

**Why it survives review.** The paragraph is usually well written. Nothing in it is wrong, so a copy pass polishes it instead of deleting it. The defect is structural — it is the wrong *organ*, not the wrong words — and only shows up when you ask what the paragraph is doing that the page below it is not.

---

## Triage before you build

Every deck is doing one of two jobs, and they take opposite treatments. Classify first; this step is worth more than any single pattern below.

**Job A — it restates the visual beneath it.** The cards, table, or timeline below already carry the content, in a more scannable form. Delete the paragraph outright. This is why readers skim it: they have correctly identified it as redundant, and they are right.

**Job B — it carries an argument with no picture.** The page asserts something the layout never shows. Build the visual, then delete the paragraph. The patterns below are the vocabulary for this half.

**Measured result of one such pass** (a program brochure, 2026-08-17): eight decks became five. Four were Job A and were cut to a single clause. Three were Job B and became the ladder, contrast, and split patterns below. Longest survivor fell from ~320 to 163 characters.

---

## Pattern 01 — Relationship glyph instead of an ordinal numeral

**When.** Any row of sibling containers currently numbered `01 / 02 / 03`, `i. / ii.`, or `Step One / Step Two`.

**The form.** Delete the numeral. Put a glyph *between* the containers naming the actual relationship: Lucide `arrow-right` for sequenced, `plus` for cumulative, nothing at all for parallel peers, and an axis with ticks for time-ordered. Structurally, make the grid `1fr auto 1fr auto 1fr` so each connector is its own column.

**Why it beats the numeral.** A numeral asserts sequence whether or not sequence is true, and asserts nothing else. The glyph states which of four different relationships actually holds, in the same space.

**The bonus that justifies it on its own.** Numbered containers almost always carry three label layers for one idea — numeral, small-caps tag, and name. Dropping the numeral collapses the stack to one label. In the cited pass this removed 28 redundant label elements across 14 cards.

**It also finds content bugs.** Committing to a relationship type forces the content to actually be that relationship. Marking one set cumulative exposed that its third card was not the sum of the first two and had to be rewritten; dropping the tag layer exposed two label collisions across pages that four prose reviews had missed.


## Pattern 02 — Divergence ladder

**When.** The claim is "an early decision determines a late outcome," or any two paths that share an axis and end differently.

**The form.** Two rows across a shared labelled axis. The privileged row is filled and bordered; the baseline row is unfilled and de-emphasized. The terminal cells differ — one is the prize, rendered in inverse (dark ground, accent text); the other is dashed or absent.

**Why it beats the paragraph.** The argument is a comparison across time, which prose can only deliver serially. The reader verifies it in one saccade instead of holding seven course names in working memory.

**Note.** This became the strongest single asset in its document, and it replaced the paragraph a reader was least likely to finish. When a page's core argument is being carried by its deck, that deck is the first candidate for this treatment.


## Pattern 03 — Comparison table

**When.** The headline names two things, especially in the form "X is not Y."

**The form.** Two columns, one per subject, with three or four keyed rows down the left naming the dimension being compared. De-emphasize the column the reader is being moved away from.

**Why it beats the paragraph.** A prose comparison alternates between subjects sentence by sentence, which is the most expensive possible arrangement for the reader — every switch costs a re-orientation. The table makes both subjects legible in either reading direction.

**Rule of thumb.** If the headline names two things, the page below it should show two things. A headline that sets up a contrast and is followed by a paragraph is a promise the layout breaks.


## Pattern 04 — State split

**When.** The message is "X is handled, now Y" — a handoff, an upgrade tier, a phase transition, anything where one half is settled and the other is the subject.

**The form.** Two panels, the settled one desaturated to the faint ink token, the live one at full contrast, joined by the cumulative `plus` glyph. Each panel gets a small where/what label and a short list, not sentences.

**Why it beats the paragraph.** Greying does the work the paragraph's first sentence was spending itself on. In the cited pass a 361-character deck became eight words plus the contrast in weight.


## Pattern 05 — Open-ended vs closed sequence

**When.** A timeline or process whose last stage recurs or continues rather than terminating — "every summer," "ongoing," "and then it keeps going."

**The form.** Solid rule between ticks, then a **dashed** continuation past the final tick ending in a small chevron. A closed sequence stops at its last tick with no continuation.

**Why it matters.** Without it, a recurring final stage renders identically to a terminal one, and the layout quietly asserts that the process ends. This is a one-line CSS difference that changes what the page claims.


## Pattern 06 — Density as the section signal

**When.** One document contains two arms that need to feel distinct — a core offer and a premium tier, an overview and an appendix.

**The form.** Give each arm a different *density*, not just a different palette. Strip containers from the open-ended arm and let its type and leading grow into the recovered space; keep the bounded arm boxed and tight. Palette, ground tone, and accent inversion reinforce it, but density is what the eye reads first.

**Why it beats a palette swap.** Structure is read before hue. Two sections with identical grammar in different colors read as the same section painted twice — which is the failure mode to avoid when someone asks for a section to "look different."

**Counter-finding, learned the expensive way.** The tempting alternative — consolidating the airy arm into fewer, denser pages — breaks any per-page eyebrow or running-header system, because a merged sheet can only name one of its two topics and the header starts lying. Validate a merge on one page before committing to it. Related: `SKILL.md` → `## Material vs. message`.


---

## Craft notes these patterns depend on

Each of these cost a render cycle to find and will cost the next one too.

**A title box sized in `em` loses its padding under `border-box`.** Giving a card title `min-height: 2.1em` to align rules across a row silently fails when `box-sizing: border-box` is global, because the padding and border eat into that height. Size it as `calc(2.1em + <padding> + <border>)`. Symptom: a two-line title still pushes its underline below its one-line neighbours.

**Grid children need explicit `grid-column` to align semantically.** `justify-content: end` right-aligns the *track group*, not the items in it, so a row with fewer items than columns fills from column one and appears shifted. Pin each item to the column its meaning belongs to.

**Measure page fill in the browser, not by trimming a render.** Pixel-trimming a rasterized page counts the sheet's own bottom padding as empty space and overstates slack by that amount. Sum the children's `bottom` relative to the sheet top, add `paddingBottom`, divide by 96. Getting this wrong put a wrong number in front of the user before it was caught.

**Validate a treatment on the worst-case page before batch-applying.** A uniform scale-up overflowed the densest page while the lightest was still short by more than an inch. Find the extreme page first, prove the treatment there, then apply and damp per page. Holding *density* constant across a section matters more than holding type size constant.

**Removing prose costs vertical space.** A page that swaps a paragraph for a diagram usually gets shorter, not longer. Expect to re-tune fill afterwards, and expect the whole document's slack to move rather than disappear.

**Collapsing a type scale can push labels out of their columns.** Any global size or tracking change silently breaks the fixed-width cells that were sized around the old values — a row label that fit at 7.5pt/0.12em paints into the next cell at 8pt/0.18em. Audit for it immediately after any scale change, and fix it with shorter copy or a wider column, never by exempting the element from the scale.

**Reviewing your own render at low DPI does not count as looking at it.** Rasterizing a page at 100dpi to check page-fill is a *measurement*, and it will not surface a label touching a cell border. Open the real thing in a real browser and run this, which catches text painting outside its own box:

```js
document.querySelectorAll('*').forEach(el => {
  const cs = getComputedStyle(el);
  if (cs.display === 'none' || !el.getClientRects().length) return;
  const over = el.scrollWidth - el.clientWidth;
  if (over > 1 && cs.overflowX !== 'auto' && cs.overflowX !== 'scroll')
    console.log(over, el.className, el.textContent.trim().slice(0, 30));
});
```

Note what this catches that a naive check does not: a text-vs-text proximity test returns clean here, because the collision is text against a neighbouring element's *border*, not against its text. Overflow of an element past its own box is the correct predicate. Expect one class of false positive — rules and connectors deliberately drawn past their container to bridge to a sibling — so exclude those by class rather than raising the threshold.

---

## Related

`SKILL.md` → `## Choosing a form` (data shape → form), `## Every element stops needing an explanation`, `## Layout economy`.
`SKILL.md` → `## Verbalization leak` — the prose-layer sibling of this file's layout-layer problem.
