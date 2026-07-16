# Style reference: example posts

These are real posts the user has written. Read the full example below before drafting
a new one — it's the ground truth for voice, structure, and pacing. Don't copy phrases
from it; match its *shape*, not its words.

## Example 1 — "Loop Engineering" (published)

Context: written the week Anthropic published a taxonomy of Claude Code loops. The user
builds AI systems for a healthcare/clinical AI platform.

```
Two days ago Anthropic published its official guide to Claude Code loops, categorizing them by trigger, stop criteria, and primitive.

That is the moment a buzzword becomes an engineering discipline.

A month ago loop engineering was a viral tweet. Stop prompting your agents, design loops that prompt them. The demos were incredible and the mockery was instant. Just a while loop with an LLM call, the critics said.

The critics were half right. The loop is trivial. What Anthropic's taxonomy makes official is the part that was always the actual work: trigger, stop criteria, verification. In other words, governance.

I learned this the expensive way before it had a name. I build AI systems for healthcare, where an unsupervised loop is not just a cost problem. It is a compliance problem. You do not get to move fast and revert when patient data is involved.

On the clinical AI platform I am building, agents run in loops inside three hard boundaries:

1. Routine decisions go through a deterministic, config driven router. Auditable, testable, and no tokens wasted reasoning through problems we already solved. The loop only thinks when thinking is required.

2. Evaluation is external and offline. A separate learning layer reviews agent trajectories after the fact and proposes routing updates. A loop grading its own output at runtime will hallucinate success every time. Ours never get the chance.

3. Agents propose. Humans promote. Our monitoring agents watch cost, latency, and hallucinations. They can recommend anything. They can ship nothing. Every change passes a human approval gate and lands in an append only audit log.

That design cut our most expensive inference calls by 60%. Not by making the loop smarter. By making it accountable.

The sharpest thing anyone has said in this whole discourse is five words: the verifier is the bottleneck. Not the model. Not the loop. The thing that decides whether the work is real.

The teams that win with loop engineering will not be the ones running the most autonomous agents. They will be the ones whose agents can prove their work.

What is your termination condition? A token cap, a test suite, or a human? Curious where people are drawing the line in production.

#AIEngineering #AgenticAI #LoopEngineering #ClaudeCode #HealthcareAI
```

## Why this post works (style traits to reuse)

1. **The hook is a dated, concrete news event**, not a generic opinion. "Two days ago X published Y" — specific actor, specific artifact, specific timeframe. It reads as someone plugged into the field in real time, which is exactly the signal a recruiter or hiring exec is scanning for.

2. **Rhythm: short line, short line, then one longer line.** Most paragraphs are 1-2 sentences. White space does the work a listicle would otherwise need bullet points for. Never write a dense paragraph block — LinkedIn's feed punishes it and it reads as less confident, not more.

3. **Steelman before pivot.** The post grants the critics' point ("The loop is trivial") before showing why it's incomplete. This is what separates thought leadership from a hot take — it signals the writer already thought through the counterargument.

4. **The credibility core is a numbered list of concrete practices**, not abstractions. Each item is a specific engineering decision with a one-line justification. This is the part a technical exec would screenshot.

5. **One hard, real metric tied to the user's own work.** "cut our most expensive inference calls by 60%" — specific, plausible, tied to a mechanism (accountability, not raw model quality). Never invent a number. If the user doesn't have one for this week's post, leave the metric out entirely rather than approximate one — a vague or fabricated stat is worse than no stat, and is a credibility risk if the user is ever asked about it in an interview.

6. **The recurring throughline is regulated-industry / healthcare AI governance.** Even when the news hook is generic (an agent framework, a new model release), the post should route back to this niche whenever there's a real, honest connection — this is the user's differentiator versus generic "AI engineer" content. Don't force it if the week's topic genuinely has no honest connection to healthcare/regulated work — a forced pivot reads as try-hard.

7. **Frame in governance/business language, not just engineering language.** "Auditable," "compliance problem," "append only audit log," "human approval gate" — these are words a compliance officer or CTO would nod at. A post that only talks about token efficiency or prompt design will attract other engineers, not the hiring audience this skill is optimizing for.

8. **Ends on a genuine open question**, not a call to action or a pitch. "What is your termination condition?" invites replies without asking for anything. No "DM me," no "I'm open to work," no self-promotion line. The post's job is to make the reader think the author is worth hiring — not to ask to be hired.

9. **3-5 hashtags, mixing broad reach with niche/searchable terms.** At least one broad tag (#AIEngineering, #AgenticAI) and at least one niche tag that a recruiter searching for this specific background would actually type (#HealthcareAI, #ClaudeCode).
