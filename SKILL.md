---
name: linkedin-weekly-post
description: Draft the user's weekly LinkedIn post in their established voice, aimed at attracting recruiters and C-suite/executive readers toward a fractional or full-time AI engineering role (healthcare AI, agentic systems, AI governance is the user's niche). Produces both the post text and a companion SVG diagram, since the user always posts with a visual. Use this whenever the user mentions their weekly LinkedIn post, asks to write/draft/do "this week's post," references a LinkedIn post they want help with, mentions a news item or work update they want to turn into a LinkedIn post, or asks for help with their job-search content/personal brand on LinkedIn — even if they don't say "skill" or name this skill explicitly.
---

# Weekly LinkedIn post

Draft a LinkedIn post plus a companion diagram, in the user's established voice, with
one goal: make recruiters and executives reading it conclude the user is worth hiring
for a fractional or full-time AI engineering role — without the post ever asking to be
hired. The post's job is to demonstrate judgment; the reader's job is to reach out.

Read `references/example_posts.md` in full before drafting. It contains a real published
post from the user plus nine extracted style traits. Match the *shape* of that post —
pacing, structure, tone — not its literal sentences or topic.

## Step 1: Get this week's raw material

Never invent the topic, the news hook, or the proof-point metric. If the user's request
already contains all three, skip straight to drafting. Otherwise ask for whichever is
missing:

- **The hook**: a specific, dated news item, release, or event this week's post should
  react to (e.g. "Anthropic published X two days ago"). Generic topics ("AI agents are
  interesting") don't work as hooks — push for the specific, recent thing.
- **The proof point**: a real detail from the user's own work — a metric, a decision, a
  lesson learned — that the post's numbered breakdown (Step 2) will be built around. This
  is the part that can't be fabricated: a made-up number is a credibility risk the user
  would have to defend in an actual interview. If the user doesn't have one this week,
  say so and draft the post without a hard metric rather than inventing one — a post
  that's honestly light on quantified proof is better than one with a fake stat.
- **Whether it connects to healthcare AI / regulated-industry work**: this is the user's
  differentiator niche and should be the throughline when there's an honest connection.
  If this week's hook has no real link to that niche, don't force one — ask the user
  what angle they *do* want to bring, rather than bending the topic until it fits.

## Step 2: Draft the post

Structure (see the reference file for why each piece matters):

1. **Hook** — one or two lines, dated and specific, stating the news/event.
2. **The turn** — one short line naming what that event actually means (why it matters
   now, not just what happened).
3. **Steelman then pivot** — grant the skeptical/critical take on the topic, then show
   what it misses. This is what separates the post from a hot take.
4. **Personal stakes** — one short paragraph grounding the topic in the user's own work
   (healthcare AI / regulated systems, when it honestly applies).
5. **Numbered breakdown (2-4 items)** — the credibility core. Concrete practices or
   decisions, each with a one-line justification. This is the part an executive reader
   would screenshot.
6. **The metric** — one line tying a real result to the practice above, framed as "not
   by X, but by Y" (mechanism over magic). Omit entirely if there's no real number this
   week — see Step 1.
7. **The sharp line** — a compressed, quotable insight (the "five words" move in the
   reference post: an aphorism that reframes the whole discourse).
8. **Close** — an open question inviting discussion. No call to action, no "open to
   work," no self-promotion. Thought-leadership only.
9. **Hashtags** — 3-5, mixing one or two broad tags (#AIEngineering, #AgenticAI) with
   one or two niche/searchable ones relevant to the user's target roles (#HealthcareAI,
   #ClaudeCode, or whatever fits this week's actual topic).

Write in short, single-idea paragraphs with generous line breaks — this is native
LinkedIn formatting, not prose. Avoid dense blocks; if a paragraph is more than 2-3
sentences, break it up.

## Step 3: Draft the companion diagram

The user always posts a diagram alongside the text — treat this as a required part of
the deliverable, not an optional extra. The diagram should visualize the core structure
from Step 2's numbered breakdown (e.g. an architecture, a decision flow, a before/after,
a taxonomy) — something a reader could understand in 3 seconds without reading the post.

1. Design a simple, clean SVG — favor a horizontal flow, a 3-box architecture, or a
   simple comparison layout over anything dense or data-heavy. This is a LinkedIn
   attachment meant to be legible as a small thumbnail in a feed, not a technical
   whitepaper figure. If the `dataviz` skill is available in this session, consult it
   for color/form guidance before drawing.
2. Save the SVG to a file (e.g. `~/Desktop/linkedin-post-<topic-slug>.svg` or the
   session's scratchpad if no Desktop access) and publish it with the `Artifact` tool
   so the user can preview and screenshot it directly.
3. Tell the user where the file lives so they can attach it to the LinkedIn post
   directly, or screenshot the artifact preview.

## Step 4: Present for review

Show the full post text and the diagram together, and ask if they want edits before
they post it themselves. Never publish or post anything on the user's behalf — LinkedIn
posting is always the user's own action, this skill only produces the draft.
