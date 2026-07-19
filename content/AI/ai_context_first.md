Title: Working with AI, ~4 months in
Date: 2026-07-18 12:00
Slug: ai-4-months-in
Status: draft

*Everyone writes one of these notes eventually — here is mine: what has crystallized after four months of living with AI, and what hasn't yet.*

---

First, a caveat on scope: by *working with AI* I mean more than an editor or CLI session — Cursor, Claude Code, pick your flavor. I mean the deeper integration: AI on the desktop, working across multiple project contexts at once, scheduled jobs that run without me, personal skills it picks up along the way, and more. Four months in, some methods and techniques have started to crystallize; others I'm still trying to drive home. Consider this a work in progress — I plan to return to a few themes in more depth later. Credit where due: this note was nudged into existence by Matthew Rocklin's [Updated Thoughts on AI](https://matthewrocklin.com/ai-2026-06/), which is worth reading in full.

> **ED:** "personal skills it picks up along the way" — a general reader won't know what a "skill" is in this sense. One appositive would fix it: "…personal skills — small written procedures it learns to follow — …". Or leave it as intrigue; your call.

## How it actually feels

The honest summary: the work got much wider before it got deeper. Rocklin [puts it sharply](https://matthewrocklin.com/ai-2026-06/#breadth-beats-depth) — the surprising value of AI isn't super-human depth, it's super-human breadth — and in my experience the breadth is contagious: the model's reach pulls my own work wide too. Explorations I would have postponed indefinitely now simply happen. Experiments multiply. So does context switching — every idle model is a quiet reproach, and I catch myself feeding it another task the way one feeds a parking meter.

> **ED:** "wider before deeper" is a strong claim with no example. Name one exploration you'd have postponed forever that actually happened — one clause is enough, and it makes the sentence land.

For better or worse, my work is arguably different from a classic software developer's. As an Applied Scientist I juggle three kinds of it: experiments, abstract enquiries ("is this even true?"), and the properly serious, production-ready kind. These differ less in effort than in blast radius — and the binding constraint is my review capacity, not the model's throughput. So that is what I allocate: one *serious* job at a time, with full attention. Experiments are cheap to be wrong about, so they may churn in the background — an analysis the model generates and iterates on unattended used to cost a full afternoon and now costs an occasional glance. Enquiries sit in between: the model explores freely, but its claims don't count until verified.

A few lines are fixed, whatever the workload: nothing merges without me reading it, and every piece of work carries an explicit boundary — AI-authored, AI-edited, or fully mine to vet. The rest is negotiable; these aren't.

> **ED (the big one):** This section is the piece's differentiator and it's still abstract. Give me one concrete, anonymized day: what the serious job was, what churned in the background, and — most valuable — what you had to *double-check* when you came back. The verification detail is what separates this note from the hype genre. Without it, this section promises more than it shows.

The net effect is strange: I am clearly more productive, and clearly more tired at the end of the day. Supervising three streams of work turns out to be work. Which is why my most reliable technique so far isn't a prompt at all: more walks and more sport while the models are churning. They don't need me watching. (Rocklin, again, arrives at the same prescription — "just go on a walk" — which I choose to read as independent replication.)

## Preferences, written down

That context matters as much as the model — often more — is, by now, conventional wisdom. What's discussed less is what a working setup actually looks like, and which parts refuse to settle. And one more thing is clear: the ground keeps moving under us. Models leapfrog one another; harnesses and editors churn faster still. So I try to stay away from specifics and hold on to tool-agnostic, overarching approaches — the ones I expect to survive the churn. It is no accident that everything below is plain text in a repo, readable by whichever model comes next.

My own setup amounts to a stack of preferences, written down where the model can't miss them. Even this site has its rules file: the note you're reading was drafted under instructions like *"first person, warm and a little wry — not self-deprecating"* and *"don't invent technical detail; flag anything uncertain."* The model writes better code than I ask it to; the rules are what make it write *mine*.

> **ED:** Two things here. (1) The meta-admission — this sentence tells readers the note itself was AI-drafted under your rules. I think it's a strength (it demonstrates the thesis and matches your provenance philosophy), but it's a one-way door for this page; confirm you want it. (2) The closing line "writes better code than I ask it to" is slightly muddled — do you mean "the model brings the quality; the rules bring the fit"? If so, say that.

Three setups, from the lightest to the least settled.

### Scheduled runs on the desktop

The cheapest to set up, and the one that flips the usual direction: instead of me feeding context to the model, the model curates context for me. Standing, scheduled jobs that investigate on my behalf: a weekly sweep of corporate buzz (what got announced, mandated, or quietly deprecated), a digest of the feeds I actually care about — ML research above all — and a periodic look at how my services behave. Each of these is a chore I always meant to do and rarely did; as a scheduled run it costs nothing and arrives as a short brief, on schedule, whether I remembered to care or not.

```text
<!-- PLACEHOLDER: replace with one of your real scheduled-task prompts, e.g.: -->
Weekly, Monday 7am:
Scan <announcement channels / release notes> for changes affecting <my stack>:
new mandates, deprecations, anything worth adopting or retiring.
Compare against last week's brief; call out trends. One page max.
```

> **ED:** "a periodic look at how my services behave" is the vaguest clause in the piece. What does the run actually check — error rates, data freshness, cost? One concrete signal (no internal names needed) would do it. Also consider: what's one thing a scheduled run caught that you'd have missed? A single catch-story is worth a paragraph of description.

### In-repo context recipes

Everything the model needs to work on a project should live in the project. A few recipes, in increasing order of payoff.

**Versioning rules and a changelog.** Explain your versioning scheme and changelog conventions once, and the model will track them better than you do. Better than *I* do, certainly. Releases stop being an afterthought: every change lands in the changelog, versions get bumped for the right reasons, and nothing depends on my memory of what "we usually do."

```markdown
<!-- PLACEHOLDER: replace with your real AGENTS.md / CLAUDE.md fragment -->
## Versioning & releases
- SemVer. Patch = fixes; minor = features; major = breaking (needs an ADR).
- Every user-facing change gets a line under [Unreleased] in CHANGELOG.md.
- Release = tag vX.Y.Z; CI builds and attaches artifacts.
  Never tag without a changelog entry.
```

> **ED:** Needs its receipt: paste the actual rules snippet you use (your CV repo's tag-v* → release-with-PDF flow is a tidy public example), plus one line about a release step the model caught. As written, this paragraph is the most generic in the note. The block above is my sketch — replace, don't keep.

**Docs and notebooks.** In-repo docs earn a new reader: the model actually consults them, so they finally repay the writing. For my kind of work notebooks count too — past analyses kept in the repo are a record of what was already tried, and the model reads them before proposing to try it again.

> **ED:** Potentially the most original recipe in the section — the genre is written by SWEs and never covers notebooks-as-context. Two sentences on your actual practice (how notebooks are named/annotated/summarized so the model finds and trusts them) would make this the quotable bit. Right now it's a sketch.

**Above all, ADRs.** Architecture Decision Records are short, numbered notes that capture a single decision: the context, the choice, and the consequences. Martin Fowler has a good [recent overview](https://martinfowler.com/bliki/ArchitectureDecisionRecord.html); the term itself goes back to Michael Nygard's 2011 essay, [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions).

Here is why they earn their place: ADRs are the only spot in the entire codebase — code or docs — that records not just what was done, but what was *not* done, and why. That is exactly the information a model cannot infer from the code itself. With ADRs in the repo, the model won't keep proposing the alternative you already rejected — and better, it will put it in your face when you yourself contradict a prior decision. Or when that decision no longer holds and deserves to be revisited. I've started writing them even for small solo projects, [pyCombo included](/pycombo/), and the payoff is immediate: the next rebuild starts from the reasoning, not from archaeology.

```markdown
<!-- PLACEHOLDER: replace with a real ADR excerpt — the alternatives section is the point -->
# ADR-0007: build backend

Status: accepted

## Decision
scikit-build-core + CMake.

## Alternatives considered
- setuptools + custom build.py — rejected: distutils removed in 3.12,
  and I refuse to maintain build logic again.
- meson-python — viable; rejected for ecosystem familiarity, revisit
  if scikit-build-core stalls.
```

> **ED:** Quote a real pyCombo ADR — specifically the alternatives-considered/rejected lines, since "records what was NOT done" is the whole argument. The block above is a sketch in your pycombo post's spirit; swap in the real one. A margin note would suit the theme: excerpt in the margin, argument in the spine.

### The shared cache — a knowledge base

And then there is the knowledge base — the piece I use daily and am least settled on.

The philosophy first, because it shapes everything else: this is a **human-readable, human-curated shared cache**. It is not documentation. It faces no external audience — and, largely, no internal one either. It exists so that neither I nor the model re-derives what we already figured out once. The idea has good company by now — Karpathy's [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f), where the agent doesn't just retrieve from your notes but actively maintains them, and Google's [Open Knowledge Format](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing/) ([spec](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md)), a vendor-neutral convention for exactly such directories of markdown-with-frontmatter concepts.

<div class="marginnote"><img src="/static/ai/kb_obsidian.png" alt="PLACEHOLDER: Obsidian (or Quartz) view of a KB note — AI-authored insert visibly boxed as a callout">
<strong>PLACEHOLDER — screenshot.</strong> A KB note in Obsidian/Quartz: AI-authored insert boxed as a callout, ownership tag visible. Show, don't describe.</div>

The mechanics, briefly. Notes are plain markdown with OKF-style frontmatter, and **linters run as a pre-check**: frontmatter validated, every wikilink required to resolve, before anything lands. The bundle publishes with Quartz; Obsidian integration is there but strictly **optional** — a viewer over the files (via `obsidian-cli`), never the source of truth. And **skills are how the model tends the garden**: dedicated, written-down procedures for capturing knowledge as a work session concludes, healing stale notes, and reconciling local notes with the shared main before a merge. The model doesn't get free rein over the KB; it gets a documented job description.

```yaml
<!-- PLACEHOLDER: replace with a real note's frontmatter -->
---
type: runbook
author: philipp          # or: ai — ownership is explicit
last_reviewed: 2026-07-01
tags: [ownership/ai-edited]
---
```

```markdown
<!-- PLACEHOLDER: replace with an excerpt from a real KB skill -->
# kb-log — capture knowledge as a session concludes
1. Filter first: nothing secret, personal, or opinionated lands in the KB.
2. Find the existing note on the subject; update in place — no duplicates.
3. Mark AI-authored additions as callouts; keep every wikilink resolving.
4. Run the linter before commit. Never push on your own.
```

> **ED:** (1) You wrote "Quartz5" earlier — I left it as "Quartz"; confirm version/link. (2) "Documented job description" is my phrasing, not yours — keep or replace. (3) This section would carry the piece's one full-width figure or a margin-note screenshot beautifully: a KB page with an AI-authored callout visibly boxed, or the page-color-by-ownership experiment. Show the ownership problem instead of describing it.

Which brings me to where I part ways with both references. Karpathy's wiki wants the agent to maintain the notes; OKF deliberately doesn't care who authored a concept. My position is provenance-first — because the last thing I want is to reread the AI's hallucinations a year later and mistake them for my own thinking. (Others have landed on [the same worry](https://natesnewsletter.substack.com/p/your-ai-re-derives-everything-it) independently.)

Three problems remain open:

**Ownership.** How should authorship actually look on the page? I'm experimenting with tags, with admonition-based inserts — AI additions boxed into callouts inside my notes, visibly foreign — and with page color driven by an ownership tag, so a machine-written note *looks* different before you read a word. None of these feels final yet.

**Staleness.** A cache needs invalidation. Two candidate mechanisms so far: plain timestamps (age as a proxy for doubt), and a dedicated tag the model — or I — can slap on a note that smells outdated. Probably both; neither has fully earned its keep.

**The personal–team boundary.** I keep going back and forth between team-level knowledge and my personal vault. I'm all for sharing — and for leveraging others' experience — and want it surfaced as much as it can be. But I don't want the transparency and correctness a shared space rightly demands to constrain my personal, opinionated notes — nor the reverse. Where exactly that line sits is still moving.

This one is very much still a work in progress — likely its own note later.

And one theme I deliberately left out: using LLMs to revive old projects — the archaeology itself. Nik Malykhin's recent [The Archaeologist's Copilot](https://martinfowler.com/articles/archaeologist-copilot.html) maps that terrain well — evidence over optimism, containment before repair; I have a couple of my own digs that deserve their own write-up.

> **ED:** The teaser names no projects on purpose — calmer, and it doesn't promise a specific piece before you've written it. If you'd rather commit publicly, add "(dfschema, most likely)". My recommendation stands: make the revival story its own note with dfschema as the spine; it's your best follow-up material.

---

> **ED, overall:** Structure is right and the arc works (feel → settled → unresolved → provenance close). Balance check: "How it actually feels" is ~15% of the piece but carries the persona — after you add the concrete day, consider whether it deserves a margin note too (the theme expects one by now). The dek says "living with AI" while the title says "working with" — intentional? Finally: once filled, delete every one of these quotes; search for "**ED" to catch them all.
