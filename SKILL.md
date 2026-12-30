---
name: frontend-designt
version: "2.8"
description: A frontend/UI design skill. Use for any real UI work — building or revising an interface, dashboards, status displays, interactive/exploratory tools, or deciding whether and how to visualize data. Replaces invoking the generic Anthropic frontend-design skill. Built from audited, verified patterns across real shipped projects, not generic first-project aesthetic-identity advice. Skip it and say so when there's no real visual surface, OR when the specific task holds no open design decision — a fully-specified mechanical edit (apply an already-chosen value, rename a label, fix a broken selector) gains nothing from it. The trigger question is "am I about to make a design judgment?", not "does this task touch UI files."
---

# frontend-design't

A dig at Anthropic's `frontend-design`, which this replaces — read the name as
*design't*, apostrophe slugged out.

If a task is genuinely pure logic/backend/copy with no visual surface, say so and skip
this rather than performing relevance. Performing relevance is itself the failure.

The same license applies WITHIN UI work, judged per use case: if the edit is
mechanical with zero design degrees of freedom — the decision is already fully made
and you're just typing it in (apply a specified hex, fix a typo'd selector, add a
missing map entry that restores intended behavior) — skip the skill and say so.
But beware the "small edit" disguise: a one-line change that *chooses* something
(promotes/demotes an element, picks a size or weight, moves an item in the
hierarchy) is a design judgment no matter how few characters it touches, and that
loads the skill. The test is the presence of an open design decision, not diff size.

## North star

**Is the loudest thing on screen also the most important?** If the eye lands on decoration before it lands on the
thing that actually needs attention, the design has failed regardless of how much
information it shows. Apply this to every surface — a dashboard, an interactive tool,
a card, a chart.

*Textbook name:* visual hierarchy, built on preattentive processing (Treisman's feature integration theory, 1980; Ware, *Information Visualization*).

**Every element earns its place**. Every design element must point
to the artifact's north star — just as every literary device must point to the theme.
That's a different question from the one above: salience asks whether the loudest thing
on screen is also the most important thing. This asks whether a choice says anything
about what the artifact exists to *do* — its purpose, not its volume.

Before adding skin, metaphor, typography, or motion, ask: what does this say about what
the artifact is for? If the honest answer is "nothing, but it's pretty," cut it, or
replace it with a choice that carries the theme. Any choice can be narrated into pointing
at the north star after the fact — that doesn't make it true. The reason must precede the
element; a justification recruited to defend something already built is a rationalization,
not a derivation.

*Textbook name:* Tufte's data-ink ratio and chartjunk (*The Visual Display of Quantitative Information*, 1983); in literature, organic unity.

**Function is exempt.** Whitespace, tap targets, focus states, contrast, and hit areas
aren't subject to this test — they answer to usability, not theme. Skipping this exemption
misreads the rule as "every pixel must mean something" and gets accessibility scaffolding
cut as decoration.

**Carrying the theme isn't illustrating it.** Reskinning a UI to resemble its own subject
matter is one technique, not the rule. A claymorphic skin on an SAT-prep page says "soft
UI," not "SAT" — rendering the page as an actual digital-SAT question would carry the
theme instead. But a fitness app doesn't need to look like a barbell: hierarchy,
interaction priority, or a structural match between the data's shape and a physical
analogy can carry a theme no skin would. See "Invent before you look up" for structural
matching.

**Locality of feedback**, for interactive controls: a control's consequence must be
visible immediately and prominently — proportional and visual — never buried as a
single sentence disconnected from the controls that caused it.

*Textbook name:* direct manipulation (Shneiderman, 1983): continuous representation of the object, rapid reversible actions, immediately visible results.

Locality does not require strict *spatial* pairing, and past roughly fifteen controls
per-control readouts become their own clutter. Temporal immediacy plus maximum salience
satisfies the same goal at scale: make the aggregate consequence — a live proportional
read of the whole dataset — the single loudest, largest thing on the page, updating on
every touch, with per-control detail behind hover-or-tap rather than in upfront prose.

**Text vs. visual**, the actual check, not "consider a visualization" as vague advice:
would a human perceive this faster visually than they could read the sentence that
says the same thing? If yes, the visual wins by default. This check exists because an
LLM reads a table or a paragraph for free — that's not true for the person looking at
the screen, and defaulting to text optimizes for the wrong reader. Length is not a
separate axis from legibility: past a threshold a human doesn't read more slowly, they
stop, so "clear but long" is not a state any audience experiences.

*Textbook name:* Larkin & Simon, "Why a Diagram is (Sometimes) Worth Ten Thousand Words" (1987): a diagram wins when it turns search and inference into perception.

Required information is never gated behind text that lacks the visual hierarchy to flag
that the reading *is* required. Prose can carry a load-bearing fact;
what it cannot do is carry it invisibly, buried at the same weight as the context around
it. Optional depth is free to be prose, as long as it reads as clearly optional —
genuinely secondary, not needed to use the page, rewarding the reader without being
load-bearing.

**A label that names a size is a contract.** "One-sentence catch-up," "needs your call,"
"quick note" each promise a magnitude, and a block that runs ten times longer than its
label breaks the promise the reader planned their attention around — worse than shipping
no label at all. Two failures travel together here: the block whose label under-promises
its length, and the block whose *actual* ask sits mid-paragraph at body weight while
scene-setting context takes the largest type on the page. Size the label to the content
or size the content to the label, and give the decision the salience the label claimed.

*Textbook name:* information scent (Pirolli & Card, information foraging theory, 1999). A label is scent; a block that breaks its label's promise is a false trail.

Corollary for computed summaries: when a surface already has the full dataset
available locally, never let an upstream editorial summary's truncation ("14
more...") stand in as if it were complete — either expand it, or compute and show the
accounting yourself ("19 = 5 named + 14 grouped") so a partial view never silently
reads as the whole picture.

## Interaction-goal cohesion

Good design doesn't isolate UX factors — comprehension, engagement, persuasion, delight —
and then pick one to prioritize. Elegance isn't only visual cohesion; it's interaction-goal
cohesion. Each of these reinforces every other, and the reinforcement runs both ways in
every pair. A surface that appears to trade one away to buy another has usually found a
hierarchy problem wearing a tradeoff's clothes.

*Textbook name:* the aesthetic-usability effect (Kurosu & Kashimura, 1995).

Apple's AirPods control diagram is a manual — pure comprehension — that is also wordless,
object-led, and unmistakably Apple. It doesn't balance those goals against each other: the
press-count encoding is legible *because* it's elegant. What transfers is that cohesion,
not the dots: see "Analogy is not the spec."

Comprehension is a curve over time, not a state at first contact, and the designer tunes
the whole curve — including when it is flat. (*Textbook name:* learnability vs. efficiency; the tool someone lives in answers the paradox of the active user, Carroll & Rosson, 1987, on purpose.) An instantly-legible surface didn't escape
having a learning curve; it has a hand-tuned flat one. "Hard at first, fast forever" and
"obvious immediately" are two curve shapes, not two priorities, and neither sacrifices
comprehension. Ask what the curve should be across the surface's real lifetime of use, then
build that.

## Every element stops needing an explanation

**Why:** the lock-in feeling on the strongest surfaces has one common property: no element needs narration. The tell
that a surface has locked in is that adding explanatory text starts to feel like clutter.
Iterated to this form across one session of device-tested riffing.

*Textbook name:* Norman, *The Design of Everyday Things* (1988; revised 2013): knowledge in the world vs. knowledge in the head (a caption is knowledge that failed to get into the world), signifiers, and the gulf of evaluation (Norman & Draper, 1986), which "no invisible user inputs" closes on every interaction.

- **UI should explain itself.** A surface is strong when every element stops needing an
  explanation. Any remaining text is part of the experience, not a footnote, caption, or
  legend. Corollary: if a moving visual needs a caption to explain its behavior, fix the
  geometry until the caption is deletable.
- **No invisible user inputs.** Reward rhythm is per-interaction: something
  small-but-legible fires every time the user clicks or taps.
- **A constraint can be an engagement angle.** Items the surface visibly CANNOT do — a
  locked control, a grayed-out button — can prompt or sequence user behavior. Frame the
  refusal as diagnosis, never paywall.
- **On mobile, assume a right-handed audience** (the thumb zone; Hoober, 2013) and distribute elements accordingly:
  draggables where a right thumb lives, non-interactive elements in the hard-reach
  corners.
- **The hero block is banned outright, on every surface**. The
  pattern: an illustration/mascot column beside big display-type summary text and a
  paragraph of usage instructions, sitting above the actual content. Each part fails this
  section's test — instructions for a self-evident control ("press Done to clear an item")
  are narration; a summary sentence restating what the list below already shows is a
  caption; decoration in the loudest slot inverts the north star. This is a
  landing-page habit shipping as chrome on a working surface, and it is not a
  judgment call to weigh — it is banned. A mascot itself may live on, small and out of
  the salience budget, and ideally earning state (see "Every element earns its place");
  the summary belongs in the data (a badge, the structure itself); the instructions
  belong nowhere — if a control needs them, fix the control. Named from a dashboard
  tab's first draft: a blinking pixel sun beside a 21px serif count and a how-to
  paragraph, banned on sight.

## Verbalization leak — the artifact is not the transcript

**Why:** Claude is trained to narrate its actions and reasoning, which is exactly
right in a terminal session and exactly wrong in the thing it builds. That narration leaks
into finished designs, where it reads as marginalia the audience never asked for.

It takes three forms: self-contradiction seams, process breadcrumbs, pipeline narration.
The **strike test**: would the reader lose anything they need if the sentence were struck?
A data caveat ("figures exclude refunds") stays; build autobiography ("switched to a grid
after the first version felt cramped") goes. The UI-specific application: rendered surfaces have a non-rendered
home for provenance — **HTML comments, a README, method notes** — so documentation is
kept without ever reaching the viewer.

## Icons, not emoji

**Why:** an emoji is the one glyph on the page you cannot art-direct. The same
codepoint renders as Apple's glossy 3D on macOS/iOS, Segoe's flat outline on Windows, and
Noto on Android — so a design verified on one machine silently changes character on
another, and it will not match anything else on the surface.

Reach for an icon *system* instead — **Lucide**, or Google's **Material Symbols** (the new
variable-axis ones; not the legacy Material Icons). The advantage isn't just consistency,
it's *control*: the same glyph reads sleek, neumorphic, or playful purely through stroke
weight, size, corner treatment, and color. That's a dial you can tune to the project's
language — emoji have no such dial.

**Two equally legitimate routes. Pick on fit, not on convenience:**

1. **Vendor the real set.** Zero drawing, instantly coherent, and someone else already
   solved the optical alignment. Right whenever the concepts you need are ones a general
   set already covers (file, server, clock, user, warning).
2. **Author bespoke icons on that set's grid and idiom.** Adopt the geometry — Lucide is
   24×24, 2px stroke, round caps/joins, 2px corner radii — and draw your own within it.
   This is a *first-class* choice, not a consolation prize when the CDN is blocked. It wins
   when the surface needs concepts no general set has (a domain object, a specific
   pipeline stage, a product's own metaphor), when you want the icon language pushed
   further toward the project's character than a neutral set goes, or when you want a
   handful of glyphs to feel authored rather than stock. Because you've kept the grid and
   the stroke discipline, bespoke glyphs sit beside vendored ones without a seam — you can
   genuinely mix these two routes inside one surface, which is exactly what you cannot do
   when mixing two different published sets. Route 2 is also the correct answer whenever a
   strict CSP or a self-contained artifact rules out fetching a set — that constraint
   selects the route, it doesn't demote it.

**An icon is an ideograph, so "pretty close" means the wrong idea**.
Settling for an approximately-right glyph from a set you already have open is a known tic
and the most common way icons go wrong. A cloud that means "sync" reads as "weather"; a
gear that means "build" reads as "settings." If the set has no glyph for the actual concept,
that is the signal to draw one on its grid — not to pick the nearest neighbour and hope
the label carries it.

Either way, **the grid and stroke weight are the contract** — that's what buys cohesion,
not the logo on the icon pack.

Mechanics that matter:
- **Inline the SVG.** Self-contained artifacts and strict CSPs both forbid an external icon
  font or CDN sprite sheet.
- **Use `currentColor` for strokes/fills**, so icons inherit text color and get theming,
  hover states, and dark mode for free instead of needing a parallel palette.
- **Keep one grid and one stroke weight** across the surface. Mixing two *published* sets is
  the same cohesion failure as mixing decorative metaphors; mixing vendored + bespoke on one
  grid is not.
- **Label provenance honestly.** Say which glyphs are vendored and which are drawn in that
  set's idiom — never call a hand-authored path a library icon. This is a labeling
  discipline, not a reason to prefer one route over the other.

Legitimate exceptions, where the emoji **is** the content rather than decoration: a
reaction picker, user-authored text being displayed faithfully, a deliberately
low-fidelity/retro register, and slots that accept nothing else (the Artifact tool's
`favicon` parameter takes emoji only).

## Alignment is checked across containers, not inside them

Claude's default alignment check is per-container, and the eye aligns across the whole column.
Two forms of the same defect: sibling tiles/rows whose variable part (a 1- vs 2-line label) shifts
their numbers to different heights, and a header and a card below it whose contents sit on two
different left edges because each was padded on its own terms.

*Textbook name:* breaking Gestalt good continuation and common region — the eye draws alignment lines across containers whether or not anyone designed them. The design-tradition cure is the baseline grid (Müller-Brockmann, *Grid Systems in Graphic Design*, 1981).

**The mechanism: CSS `subgrid`.** Nested containers that adopt the parent grid's tracks share its columns and rows, so one gutter and one baseline are enforced by the browser instead of by vigilance. Reach for it before hand-tuning per-container padding; each nesting level must itself be `display: grid` with `grid-template-columns`/`-rows: subgrid`.

- **One gutter per surface**, set once as a token; nested chrome (card in sheet in tab) either sums
  its insets to the token or bleeds to the edge with only the content padded.
- **One baseline per set** of repeated elements; align the variable part to it rather than padding
  every row to the tallest case.
- **Check by drawing the line:** trace the first glyph's left edge through every container top to
  bottom, and look at two adjacent siblings, not one. Any jog is a defect regardless of what each
  container's own padding says.

### Optical, not geometric — one defect, four instances

Claude checks geometry per item; the eye reads the space between items and the edges it can actually see. Each instance below is the same defect on a different axis.

*Textbook name:* optical correction; in type design, overshoot (round glyphs drawn past the baseline so they look level). The radius fix below is literally overshoot, and its size half is the logic of optical sizing (the OpenType `opsz` axis): small sizes need different shapes, not just smaller ones.

**The ink, not the box**.

> *ergo quod oculus fallit, ratiocinatione est exaequandum* — so what the eye gets wrong must be evened out by calculation. (Vitruvius, *De architectura* III.3.11, first century BC, on building a temple's corner columns a fiftieth thicker because open air makes them "seem to the beholder more slender than they are." Morgan's 1914 translation: "we must counteract the ocular deception by an adjustment of proportions." A punchier English version, "what the eye cheats us of must be made up by calculation," circulates; its translator was not traced.)

Layout aligns boxes: the em box, the line box, the bounding rectangle. The eye aligns ink: the visible edge of the glyph or mark. Wherever the two differ, a layout that is correct by its coordinates reads as a mistake. The recurring cases, each taken from a real correction:

- **Two type sizes on one left edge.** A glyph's side bearing scales with its size, so a large heading set flush with small text starts visibly further right. Pull the large one left; how far is judged, not solved (below).
- **Italic beside upright.** The slant carries the tops of the letters to the right, so an italic name set at the same x as upright text looks pushed over. It needs overshoot.
- **Round and pointed glyphs.** O, C, 9, A and V must run slightly past a line to look as though they reach it; a 9 under a line of straight-sided letters sits optically inset.
- **Tops and bottoms across sizes.** Text in two sizes aligned by line box does not align by cap height or x-height; align the ink tops or the baselines, whichever the eye is reading across.
- **A mark in a shape, or against a corner.** A checkmark, chevron or play triangle centred by its bounding box sits off its visual centre; centre the weight of the ink.
- **Unequal ink.** Lighter ink reads thicker than darker ink at the same width, and a one-digit figure reads smaller than a three-digit one in the same slot; equal dimensions are not equal presence.

**Align the anchor, not the outline**. Vitruvius's fiftieth was an amount builders found by eye and then wrote down as a proportion, and that is the order here.

- *What to align.* The stem, or the thick of the round: the letter's dominant left feature, not its outermost ink and not an average of its edge. A practised eye sets an italic A by the middle of its left foot serif and an O by the thickest part of its left rim. Setting two ink edges equal is not the fix: in a blind comparison the designer ranked that version "too far to the left" and the outermost-pixel version below the uncorrected original.
- *Where to compare.* The hang depends on the first letter: from about a quarter pixel to over six in one font at one size. Letters with no single anchor (B, J, T) are where people disagree, so offer a few candidates side by side there instead of one setting, and record the one chosen in `em`.
- *Not a scan.* A page-wide search for ink mismatches is not a usable check: on dense mockups it raised hundreds of flags that nobody has adjudicated.

*Textbook name:* character protrusion (optical margin alignment in InDesign): each glyph hangs past the edge by a tabled fraction of its own width, in effect a per-letter anchor table, with separate tables for italics. It covers letters at an edge only; a pill, a checkbox or a chevron has no table.

**The gap under a ragged row.** The same defect one axis over: Claude checks padding *per item* and never *across* items.
When several columns of unequal height sit above a following element, `margin-top` is
measured from the bottom of the TALLEST column, so the gap under the shortest one reads as
that margin plus the height difference — often double what was intended, and it looks like
a mistake rather than like spacing. No CSS property fixes this; the row box is the tallest
item and that is what the next element clears.

- **Discount the geometric value wherever the ragged bottom already supplies space.** A
  multi-column row needs a SMALLER `margin-top` on the element below it than a full-width
  block would — the raggedness is already doing most of the separating.
- **The discount is breakpoint-scoped.** Stacked on a phone there is no ragged bottom, so the
  full value is correct there; only the multi-column breakpoint takes the reduction. Setting
  one value for both is how this ships.
- **Check it by covering the tallest column** and asking whether the gap still looks
  deliberate under the shortest one. Measuring from the tallest is what the browser does; it
  is not what the eye does.

**One radius is not one rounding**. A fixed radius number visually applies a variable amount of rounding, and two things set how much. **Size:** the same radius takes a far larger share of a small shape than of a large one — 8px is a third of a 24px badge's height and a thirtieth of a 240px card's — so a radius that merely softens the card turns the badge, chip or small accent shape nearly round, and it reads softer and smaller than its neighbours. **Angle:** a rounded corner's visible edge retreats from its vertex by r·(1/sin(θ/2) − 1) — 0.41r at a right angle, 1.6r at 45°, 2.9r at 30° — so a chevron, pointer, slanted tab or triangular badge is pulled back several times further than the rectangles beside it, the gap next to it reads wider, and the shape reads adrift. Where three gaps meet, the junction is wider than any one gap by construction, and some of that always shows. Two fixes, offered as a choice the operator makes by eye per element, not as a rule: give the small or acute shape its own smaller radius (just enough that it stops reading as a geometric point), or keep the shared radius and overshoot the sharp geometry so the rounded edge lands on the alignment line. Solve the overshoot (move the vertex until the arc touches the line); never nudge it by eye. One surface often wants both — overshoot on the large shapes, a smaller radius on the small one — so build them as a toggle and let the operator compare.

**Check by measuring the visible edge, not the vertex.** Equal gaps between vertices, equal radii on every corner, and a row box that clears the tallest column are all true geometrically and all read as mistakes. The predicate is the distance between the two edges the eye actually sees.

## Reproduce the reference before you refine it

When the brief is a picture — a screenshot, a competitor's page, a generated mockup, a marked-up render — the first deliverable is a faithful copy, and fidelity is measured, not eyeballed: trace or measure it with an instrument and put an overlay of the copy on the original in front of the operator as the proof. A near-match drawn by eye becomes the base every later refinement is built on, and it is wrong in ways the operator can see and Claude cannot. Keep the two passes separate and say which one is on screen: *as the reference drew it*, then refinements on top. Direction chosen on an unfaithful base is chosen twice.

*Textbook name:* golden master / characterization testing (Feathers, *Working Effectively with Legacy Code*, 2004): pin the existing output exactly before changing anything.

The same resolution rule applies to review. An operator who is pixel-peeping is not answered by a page-scale screenshot; crop at 1:1 or overlay, and report gaps and offsets as numbers.

## Analogy is not the spec

**When it applies:** the brief names another product or page ("like the Siri app," "the AirPods manual," a ChatGPT screenshot, "Apple already has the answer to this"), or a reference is handed over that depicts someone else's surface.

A successful example is a question, not an answer. Before borrowing anything from it, say in one sentence what problem that feature solves *there*, in terms of their data and their user, and check that the same sentence is true *here*. Borrow the decision pattern (what data got what form, and why it works); never the surface. The feature travels; the reason stays home. *Textbook name:* Gentner's structure-mapping theory (1983) — a sound analogy maps relational structure, not surface attributes. The failure is cargo-cult design (Feynman, 1974); the design-side account is Alexander's pattern language (1977), where a pattern is context + forces + solution, and the solution alone is not the pattern. Three ways to say it: "that's analogy, not design"; "you took ChatGPT's execution as an answer rather than an opportunity to ask a new question"; "analogizing the *surface* rather than the *data*."

**Cases:** the AirPods ●/●●/●●● tier marks on a pricing-tier page (three press counts subitize; five to ten services do not, and the numeral was the figure); ChatGPT's sidebar-plus-top-row on a package builder; the Siri card's click-to-open on a client portfolio (it took too many clicks to see everything); the Apple Watch fisheye on a project map (round icons distort well; vessels do not). Done right: calcSD's chart borrowed for an SAT score page, its "room of 1,000" swapped for percentiles because SAT students already own that grammar.

**Fit with "Reproduce the reference before you refine it":** reproduce when the picture IS the target (a logo mockup to trace, a marked-up render of our own page: "this thing"); question it when the picture is someone else's answer ("something like this," "the ChatGPT minimalism feel," "the sidebar behavior from Claude iOS"). The test is whose surface the reference depicts.

## Layout economy

Visual footprint should scale with the amount of information conveyed, not with the
count of repeated items. Wrapping every unit in a full card — padding, shadow,
border, rounded corners — costs real estate that scales with N regardless of what's
actually being said; a shared list with hairline dividers between rows often carries
identical information at a fraction of the footprint. Reserve card-level separation
for when items are genuinely few, browsed individually, or need real visual
isolation — not as the default container for anything repeated.

Column width should match whether content is read or scanned, not default to a
narrow centered measure. A narrow reading column is a prose-legibility heuristic — it
optimizes line length for sequential reading. On a surface meant to be scanned across
many items at once (a roster, a monitoring board, a triage list), that same
narrowness wastes width a wider or multi-column layout could use to show more in
parallel, as long as each item's own internal hierarchy still holds up sitting beside
others.

## Material vs. message

The decorative material of a surface — softness, shadow, radius, whatever a project's
specific visual language is — is the stage, not an actor. It should never itself
encode data. Meaning is carried by what's allowed to vary on top of it: color
(severity/category), fill (magnitude), motion/direction (change), position (grouping).
A calm material rendering everything calm, with color/fill/motion/position doing the
actual signaling, is what lets many different visualization primitives on one page
read as one coherent system instead of a pile of components.

*Textbook name:* Bertin's visual variables (*Semiology of Graphics*, 1967): each variable carries one meaning.

A brand's decorative accent color must never share a hex with a severity/status
color — otherwise a purely decorative element silently reads as an alert. A brand
terracotta sharing a hex with "needs attention" red turns every decorative accent on a
card into an urgent flag. The subtler form is aliasing: a category token pointed at
another token instead of assigned its own value, so a composite series silently inherits
one member's color. Treat any color reuse across two different *meanings* as a bug to
check for explicitly, not a coincidence to notice if you happen to see it.

## Salience must track signal — verified, not assumed

The biggest, boldest, most saturated element on screen should carry the most
decision-relevant information. But before calling a visual encoding broken because it
looks constant across a sample — or correct because it looks fine — check whether the
sample's ground truth actually varied. A non-varying visual output on a sample where
the underlying data also didn't vary proves nothing either way: a four-item sample where
all four items are genuinely bad will make a correctly-working encoding look decorative.
Pull cases spanning the real range before judging an encoding.

*Textbook name:* range restriction — a sample that doesn't span a variable cannot show its effect.

## Legibility is audience-relative

Abbreviation/shorthand legibility is a function of the audience's *established*
vocabulary, not abstract length. A single expert user's daily tool doesn't need a
legend for shorthand they already use fluently — don't default to a general/novice
legibility bar there. Genuinely ambiguous or overloaded shorthand (could mean more
than one thing without context) still needs spelling out, regardless of audience.

**Two prerequisites before running a cold read**. First: *does this
artifact have cold readers at all?* A surface whose entire audience is one expert using it
daily has no cold arrival to protect — take a zero-context reader's structural findings and
discard its glossary demands, or it will manufacture legends nobody wanted. Second: shape
the comprehension curve to the surface's real lifetime of use (see "Interaction-goal
cohesion"). DaVinci Resolve and Ableton are dense, modal and under-labeled on purpose, and a
version legible at first glance would be worse every hour after that — their curve is steep
early and high forever, which is the correct shape for a tool someone lives in. A cold read
measures one point on that curve. On a surface people meet once, that point is the whole
curve and the read is decisive; on one they return to daily, it is a single sample and must
be weighed as such.

## Explanatory surfaces — show the seams, then cold-read them

When a surface's *purpose* is to explain or ratify a mechanism (a tuning board, an
algorithm explainer, a "how your score works" page), the mechanism is the content —
hiding the middle of a computation isn't decluttering, it's deleting the payload. Three
gap classes, each worth checking for separately:
- **Derivation gap** — an on-screen number the viewer can't recompute from what's on
  screen ("why did 18 become 17.6 points?"). Input → transform → output, every hop
  visible or one interaction away. A surface that shows inputs and outputs but not the
  transfer function reads as an oracle, not an explanation.
- **Provenance gap** — a constant displayed without its status ("why does
  this category cost 3 points?"). The project's own docs graded every constant
  ✅ cited / 📐 derived / ⚖️ judgment-call-to-ratify; the UI dropped that metadata, so
  a strawman dial read as settled fact — and the audience felt unqualified to touch
  exactly the thing they were there to set. Carry the provenance ledger into the UI:
  mark which numbers are anchored and which are questions addressed to the viewer.
- **Policy gap** — the audience's domain questions ("are there exceptions for
  special cases?") had answers in the system, but no surface answered them. Experts arrive
  with their field's questions, not the UI's categories; enumerate and answer the top
  ones on the surface (or in its intro), don't leave them to be asked live.

The strongest single fix for a derivation gap: trace one real item through every step of
the computation, edge cases included, and put that trace on the surface. It is "required
information is never gated" applied to a computed value.

**The cold-reader test — why consensus missed all three.** Builder, owner, and
checker shared one context: all already knew the algorithm. A shared-context
reviewer — however adversarial — verifies correctness; it is structurally unable to
detect incomprehensibility, because illegibility is a property of a mind that lacks
the context, and adversarial priming doesn't remove context. Consensus among
context-sharers measures polish, not legibility. (*Textbook name:* the curse of knowledge; Camerer, Loewenstein & Weber, 1989.) **The protocol:** hand a fresh agent with no context the rendered artifact only, with
no skill or rubric, and treat its question list as the punch list; a substantially
rewritten surface earns one more fresh read. UI
note: show a screenshot, not source. It costs pennies, and it is the only check that
catches illegibility before the audience does.

## Token/theming architecture — the actual recurring failure class

Across real incidents, this is the largest cluster of design-adjacent bugs — not
taste, mechanical cascade/scope problems:
- A component's CSS custom properties set on a mount element don't reach anything
  **portaled** to `document.body` (a dialog, popover, menu) — that content escapes the
  scope and renders unthemed. Mount portals *inside* the themed root; don't
  re-declare token values on the portal itself, that breaks host re-theming.
- A re-skin must mirror **every selector** a token is declared on, not just `:root` —
  a component may set the same token on `:root` AND a deeper scope (e.g.
  `:root.dark body`), and the deeper one wins for everything under it regardless of
  what `:root` says.
- A same-specificity, later-in-source base-look rule silently overrides a state
  variant (`.active`, `.selected`, `:checked`) sharing the same property — scope the
  base rule to exclude the state; don't leave a bare rule to tie against it.
- One color token can't serve two opposite contrast roles (light text on a dark
  ground, AND a dark fill behind white text) — split into a base token and an
  explicit "ink-on-fill" token, and measure contrast; don't eyeball it.

## Declare the grain

Before drawing a table, a list, a board, a chart, a flowchart or any page of repeated things, finish this sentence out loud: **"one row here is one ___"** (or one box, one band, one column). Then say which question that unit answers, and whether it is the question the reader arrives with.

*Textbook name:* declaring the grain, step two of Kimball's four-step dimensional design (select the business process, declare the grain, identify the dimensions, identify the facts). "The grain establishes exactly what a single fact table row represents," and it "must be declared before choosing dimensions or facts because every candidate dimension or fact must be consistent with the grain" (Kimball Group, *Dimensional Modeling Techniques*).

**Why it needs saying.** The same dataset shows very different things at different grains. An example: a milk delivery service can report bottles delivered per month, households per truck trip, or the six-month change per ZIP code, "VERY different things with the same dataset." Each "per" is a grain. Claude's default is the grain the data arrived in, because that is the shape already in front of it: a college list stored one row per school becomes a page with one group per school. The stored grain answers the question the database gets asked, which is rarely the reader's.

**How to choose.**
- Name at least two candidate grains and the question each one answers. Pick by the question the reader came with, never by how the source is keyed.
- The other dimensions do not get a second set of containers. They become a label on each item, a highlight, a filter or a sort.
- Granularity is part of the grain. "Months" is the wrong unit when the cadence inside a month varies; a phase can be the right one.
- Rows against columns is the same decision: "you have to pick the right axis for the information and the right things to be the headers (row items) vs. distributed items (column items)."

**The tells that the grain is wrong.** Connectors that travel the length of the page or bundle into cables. The same value repeated in every row. A reader who must visit every group to answer one question. A heading whose contents are different kinds of thing.

**Cases.** A student's essay map grouped each school's prompts together, so every essay's lines crossed the whole page and bundled into cables. Regrouped as one band per core essay, with school as a label that can be lit up across bands, the longest vertical line went from 2,216 px to 268 px. A package page laid a programme out by month when the meeting cadence varied; phases were the right unit.

This is upstream of "Choosing a form" below: the form is chosen for a grain, and a well-chosen form at the wrong grain is still the wrong picture.

## Invent before you look up

The decision table below is a lookup — the closest known primitive for a data shape.
That's the floor, not the ceiling. Before reaching for it, ask a harder question: does
this data have a structural property — cyclical, threshold-crossing, relative,
accumulating, decaying — that maps onto a physical or experiential phenomenon people
already have an intuition for? If so, a bespoke encoding built on that analogy can
communicate more intuitively than anything in the table, with no legend, because it
borrows an intuition the viewer already has instead of teaching a new convention.

An analog watch face doesn't print "14:32" — it maps a cyclic quantity (time of day,
which has no start or end) onto a cyclic geometric form (a circle's rotation), so the
shape of the encoding matches the shape of the data. A Galileo thermometer doesn't
print a number either — it lets thermal expansion change a fluid's density, so the
bubbles' own buoyancy performs the encoding: warmer genuinely makes them rise,
exploiting a physical intuition ("warm things rise") instead of a learned color
convention. Both communicate a precise value along a scale with no numbers and no
axis, because the mechanism itself is the meaning.

*Textbook name:* Mackinlay's expressiveness criterion (1986) — an encoding should express all the relationships in the data and only those; the watch face is Norman's natural mapping.

Two mappings worth reusing, neither yet shipped: a rotary knob for a genuinely bidirectional spectrum (rotation has
no privileged direction, which matches a NICHE⟷BROAD axis that has no natural zero); a
radar scope for content-format staleness (drifting outward from center reads as "going
stale" with no number needed). Both live or die on execution — a knob that doesn't
answer to real click-and-drag is a picture of a control, not a control, and the mapping
gets blamed for what the interaction failed to deliver.

For data with **many contributing factors** — several inputs, some independent and
some co-contingent, combining (weighted, gated, or thresholded) into one or more
categorical outcomes — the structural match usually isn't a single geometric
property, it's a whole **process shape**: N channels, each individually
gated/thresholded, summed into a composite that itself crosses zone boundaries. Ask
which real-world domain already has decades of embodied practice manipulating
exactly that process, and borrow its control vocabulary — not because skeuomorphism
is good on its own, but because that vocabulary already encodes the same
channel/threshold/summing/zone relationships the data has, so someone who's never
used this tool but has touched the real thing already has transferable intuition. (A
multi-factor scoring engine — several weighted, individually-thresholded inputs
summing into a composite that crosses green/yellow/red zones — is structurally audio
signal processing: channels, gain, gates, a summed master level crossing colored
meter zones. A fader/soundboard interface for it isn't decoration, it's the same
process wearing its native form.)

This is not permission to reach for pastiche by default. Several of these metaphors
coexisting in one project — a cockpit here, a soundboard there — gets messy fast if
they compete for the same visual space; that's a real cohesion cost (see Material vs.
message), not a free win. The test stays epistemic, not aesthetic: does the analog
domain's vocabulary encode the SAME relationships the data has, not just look novel?
And if the fitting metaphor needs a decorative language that clashes with the
surrounding product, decide that cost explicitly — sometimes it's worth a dedicated
space of its own, sometimes a more neutral primitive composed from the table below is
the better call. Don't default to the metaphor everywhere, and don't discard a
genuinely apt structural match just because it doesn't match the wallpaper.

The test for whether an invented encoding earned its cleverness, not just its
novelty: could someone who's never seen this exact interface understand roughly
what's happening within a few seconds of watching it change, with no legend? If it
needs more explanation than the chart it would have replaced, it hasn't succeeded —
it's decoration wearing the costume of insight.

## Choosing a form

Once a bespoke encoding genuinely doesn't fit or isn't worth the risk, this is the
fallback vocabulary — not the first move.

**For anything that's actually a chart** (bar, line, area, scatter — a
magnitude/identity/polarity/trend read) — invoke the `dataviz` skill and use its
methodology wholesale. It's a first-party, rigorous chart-and-figure system:
form-before-color, a runnable CVD/contrast validator, fixed categorical hue ordering,
an anti-patterns catalog. Among its checks: "documented palette only, no eyeballed
values," with reused status/categorical color an explicit anti-pattern. Don't reinvent
its color or mark mechanics.
Its status-color discipline — reserved, validated severity hues that never get
reused for a different meaning — is worth borrowing even outside literal charts; the
chip/dot indicators below are exactly the kind of place that discipline matters.

**For non-chart status/state UI**, dataviz doesn't reach this far — that's what this
skill owns:

| Data shape | Form | Notes |
|---|---|---|
| ratio (value ÷ goal) | ring / meter | dataviz's own "Meter" form |
| composition (sum of sub-parts vs. a goal) | segmented/stacked bar | |
| tri-state or sparse categorical | color chip, **with a plain-text fallback for null states** | an empty/blank chip misleads — say "not set" |
| decay/time-window state | one colored dot + inline text | |
| matrix (two categorical axes → a value) | heatmap, **normalized per row**, with a numeral shown whenever color alone could mislead | per-row normalization can flatten a near-zero row to the same saturation as a real peak in a different row — the printed number is what saves it |
| trend over time, multi-series | line chart (via dataviz) | |
| heterogeneous free-text rows | plain table | correctly NOT compressed into an icon — there's nothing to compress |
| deep-read content | link out to its own page | don't squeeze it into a dashboard it doesn't belong on |

Upstream of all of it: sometimes the answer isn't a chart or a status primitive at
all — a stat tile or a hero number can be the correct, complete answer. Don't
visualize for its own sake.

**For editorial surfaces** — brochures, reports, one-pagers, landing pages, anything
with headings and body copy — the table above is the wrong axis. It maps *data shape*
to form; what those layouts need is *prose shape* to form. That catalog lives in
`references/prose-to-visual.md`, alongside the triage test for the **hero one-liner +
blurb paragraph** tic (the most persistent Claude layout tic).
Load it whenever a page has fallen into headline-then-explanatory-paragraph, or when
prose is carrying a relationship a picture could carry better. Entries there are
validated-only.

## State, change, and provenance

Two recurring data shapes the table above doesn't cover on its own:

**Change over time deserves its own visual dimension**, separate from current state.
A status color alone flattens "recovering" and "sliding" into the same bucket — the
interesting thing is often the movement, not just the value. Show direction and
magnitude of change (a trajectory arrow, a delta) as a distinct element from whatever
shows the current state, so neither contaminates the other. Where it helps, prefer a
reading relative to the entity's own baseline over a fixed threshold alone — a strong
performer slipping and a weak one holding steady can share an absolute value while
meaning opposite things.

**Human-asserted values need visual provenance distinct from machine-computed
ones**, wherever a field can be either. A manual correction should survive the next
automated refresh honestly — neither silently discarded nor frozen forever — and the
UI should show, at a glance, when what's on screen reflects a human call rather than
a raw computed reading. Concretely: don't let a manual-override indicator borrow the
same color/weight used for an automated alert, or a correction reads as a new
problem instead of a resolved one.

## Accessibility is a separate pass

Contrast ratios, keyboard and focus, touch targets, reduced motion, and component and data
states are mechanical checks, not design guidance, and they are not in this file. For those,
use [impeccable](https://github.com/pbakaus/impeccable).

**Run that pass when the audience is a population nobody has counted** — a public page with
signups, a school's students and parents, anyone who has no channel to tell you they could
not use the thing. The test is **would you know** if one user couldn't use it. Run it on the
finalization pass, not while iterating.

## Before shipping

Reapply the north star to your own design, not just the one you're replacing — it's
easy to build the case against a prior version's flaws and miss the same flaw sitting
in the replacement. Then, if the surface faces an audience beyond its builders, run
the cold-reader test (protocol and gap classes under "Explanatory
surfaces") — self-review and context-sharing checkers cannot
detect curse-of-knowledge illegibility by construction.

**Hand the hunt off, don't cap it**. Iterate as long as each pass buys
something — iteration beats consideration, and a round that fixes a real defect is never
waste. What the count of rounds *can't* fix is who is looking: the thread that made the
decisions is the worst-placed reader of them, and its tenth self-QA pass finds less than a
fresh context's first. So the signal to stop isn't a budget, it's a change of reader — when
passes start returning taste rather than defects, hand it to a cold context instead of
grinding. Batch the mechanical checks into one render rather than one screenshot per tweak,
and say plainly what is still unverified.

**Make the decision a control, not a question**. When the operator says they are not sure what the fix is, or the open decision is a number — a radius, a gap, an offset, a size — do not ask for the number. Expose it as a slider or a variant switch in the live mockup, shown in the real context and at every real size, and let them set it. A reported value ("radius at 3.5") is a decision; a described preference is another round. Variants must span the space the operator is asking about, including the one that breaks the system's own rule — a variant that quietly reinstates the rule they asked to break is the status quo in costume. And encode every approved invariant in the construction (anchors and tokens, never nudged coordinates), then re-check the approved set after each change, so a later tweak cannot silently undo an earlier yes.

*Textbook name:* revealed vs. stated preference (Samuelson, 1938) — "radius at 3.5" is revealed, "a bit softer" is stated; the interface idea is Bret Victor's immediate connection ("Inventing on Principle," 2012).
