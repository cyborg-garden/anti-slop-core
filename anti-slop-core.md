---
name: anti-slop-core
version: 1.7.0-public.1
dated: 2026-11-29
tracking: internal anti-slop-core at LATEST (operator ruling 2026-11-05: the public
  edition tracks the internal canonical file continuously, not at version boundaries;
  the internal canonical file is private)
review: quarterly, and on every newly documented failure mode, whichever comes first
maintainer: Cyborg Garden
provenance: genericised public edition of an internal, versioned guide. All named-person
  attributions, in-house incident records, and internal memory paths are removed here and
  remain in the private store. External citations are public research and carried in full.
---

# anti-slop core: the base layer every voice inherits

This is a versioned floor beneath brand and personal voices. Voices inherit it **by
reference, never by copy**, so updating this file updates every voice that depends on it
without touching a single voice file. Two kinds of content, with different override rules:

- **Constraints** are floors. No voice may relax one. Tightening is always allowed: a
  banned list stricter than C2 is the design working, not an exception.
- **Ideals** are defaults. A voice may override an ideal with something better, a
  developed alternative, never with nothing.

## The one idea to hold

AI writing sounds fake when the writer has no specific facts or real claim to stand behind. Stock AI phrases show up because there is nothing concrete to say. If you cut the buzzwords without putting real facts in their place, the prose still sounds vague and machine-made.

For example, "Our solution facilitates seamless collaboration across teams" is full of stock phrases. Cutting them to "Our tool helps teams work together" removes the buzzwords without adding a single fact. Put the fact in instead: "Two people can edit the same board at once, and the conflict log shows who changed what." That sentence could be wrong, which is how you know someone wrote it.

The corollary that keeps the whole discipline honest: a voice is not a list of bans. The
bans are the guardrails; the voice is a developed position (moves the writer would
defend, calibrated against real exemplars), arrived at by drafting, feedback, and
correction. A voice that exists only as "like the house voice but shorter" is not a voice
yet; it is a truncation.

---

## Constraints (the floors)

### C1 — Structural residue. The literal shape of paragraphs is where AI writing gives itself away.

Lexical bans are the easy half. These are not:

- **Uniform paragraph blocks** — 4–8 sentences each, all the same weight, burying the
  reader instead of moving.
- **The metronome cadence** — sentences that alternate long/short on a schedule, so the
  paragraph taps like a drum machine. Variance must come from meaning: long when the
  idea is, short when it lands.
  > *Metronome:* "The results were surprising to everyone on the team. They were clear.
  > We had not expected the effect to be this strong in the wild. It held."
  > *Following the thought:* "The results surprised all of us: the effect held in the
  > wild, and it was stronger than anything we had seen on the bench. That part was clear."
- **The essay-shaped response** — throat-clearing opening, dutiful body, a closing
  paragraph that restates what was just said. No summary paragraphs. Trust the reader to
  have read it.
- **Over-signposting** — "let's dive in," "here's what you need to know." The structure
  should be felt, not announced.
- **"Not just X, it's Y" as a reflex (a.k.a. the DiGiorno construct)** — the shape that
  inflates whatever follows, named after the pizza slogan *"It's not delivery, it's
  DiGiorno."* Once is rhetoric; every other paragraph is a tic.
  > "It's not just a tool, it's a collaborator." → "It plays a bar, you answer it."
  (Cataloged as a stereotypical AI sign by Wikipedia's guide; the "DiGiorno construct"
  name is featured in Marcus Olang's *New York Times Opinion* video.)
- **The automatic trio** — three items where two would do, the third added for the
  rhythm, not the content. (Same guide: "LLMs overuse the rule of three.")
  > "The rewrite is faster, clearer, and more robust." What does robust add that faster
  > and clearer didn't? If the answer is nothing, the third item was there for the beat.
- **The hedging seesaw** — qualifiers stacked on qualifiers: "could potentially possibly."
  One honest limit ("we tested this on two projects") replaces all of them.
- **Manufactured short-fragment drama** — a one-word sentence dropped in for suspense the
  paragraph never earned. "We shipped the fix. Finally." Finally according to whom?
- **Elegant variation** — calling the same thing by a new name each time to avoid
  repeating a word: the tool, the system, the platform, the framework. The reader loses
  track of whether these are four things or one. Repeat the honest name. (Attributed in
  the research to repetition penalties.)
- **List-itis** — bolded-pseudo-header bullet lists where prose should be; converting an
  argument into an inventory.
- **Symmetry theater** — "on one hand / on the other" when one hand has the evidence.
  > "On one hand, the rewrite cuts load times by half; on the other, change is always
  > a little uncomfortable." Those are not two sides. Ship the number.
  False balance is a lie of shape, not of content.
- **The pre-emptive defense** — writing to deflect anticipated criticism instead of to
  communicate. Defensive writing is legible as defensive.
- **Apology-as-punctuation** — "sorry, this is getting long." The fix for long is
  shorter, not sorry.
- **The victory lap** — ending on the best-sounding line. End on weight: what the reader
  can rely on or do next.

### C2 — The lexical floor. Flag clusters, not singletons.

One em-dash is not a crime; a single formal word is fine. The disease is density —
Originality.ai's own 10M-word study concludes the frequency gap for single AI words is
small. Singleton words don't convict; clusters do.

- **Generic residue:** delve, tapestry/landscape (as abstractions), testament,
  pivotal/crucial, intricate, underscore, leverage/utilize, seamless(ly), robust/holistic
  as filler, empower, unlock, "it's important to note," "at its core," "in conclusion,"
  "navigate the complexities of," "in today's fast-paced world," paradigm shift, journey.
- **Throat-clearing:** "it's worth noting" (if it's worth noting, note it), "honestly / to
  be honest" (implies the surrounding text was something else).
- **Hedging and adverb stacking:** "might potentially," "truly really," "to some extent."
- **Chatbot artifacts:** "as an AI," "I hope this helps," "would you like me to."

### C3 — Corny metaphors are first-class violations.

The overwrought image is as loud a tell as any banned word: "the forge glows red-hot"
over a code contribution. Earn the image or cut it. The same ban covers theory
name-dropping as decoration — concepts stacked without grounding read as showing off,
not explaining. A metaphor earns its place when the thought needed it; it never earns its
place by being vivid.

### C4 — The em-dash recompose rule.

In public-facing text, near-eliminate em-dashes. Not because measurement crowns it the
top tell (no study does) but because it is the internet's most-litigated AI tell: readers
accuse posts of being AI over em-dashes, writers answer "I used it before AI," and the
discourse is documented enough to be a publishing risk on its own — the Washington Post
covered the accusation wave, and OpenAI itself has acknowledged and shipped fixes for
ChatGPT's em-dash overuse. The mechanism: models reach for the em-dash where an
interjection set off with commas would suffice, and would not be the tell (Wikipedia's
catalog: LLMs use em dashes where humans would use commas, parentheses, or colons). So the
fix is never deleting the dash and leaving a gap or a comma splice. **Recompose the
sentence so it never wanted the dash.** "Mostly," not "zero": one genuinely earned dash
in a long piece is fine and keeps the text from reading as conspicuously scrubbed.

### C5 — Audience residue. The draft keeps the context that made it, not the context the reader has.

Public copy fails when it keeps the private conversation that produced it instead of giving a newcomer a starting point. It reports on the writer's internal process rather than telling the reader what this is and why they should care. Ethan Mollick names the mechanism directly: "Work products
often include information that only matters to the creator and is irrelevant or confusing
to users, like references to previous drafts or problems solved in earlier iterations."

**Why it happens:** the drafting context travels with the draft. When public copy is
generated from internal material — a thread, a spec, a session transcript, a prompt
stuffed with background — the model faithfully summarizes what it was handed, and what
it was handed was addressed to insiders. Nobody re-aimed it.

- **Deliberation narration** — "after a lot of back and forth we landed on X." The reader
  did not know there was a fork, and gains nothing from learning one existed.
- **Wrong-audience address** — second person that means the team. "You'll want to migrate
  before the freeze." Whose freeze?
- **Timeline residue** — "originally slated for June." A release note that dates its own
  delay.
- **Fix memorialization** — the artifact celebrating its own repair history: UI copy that
  announces "now with improved loading," a landing page noting a bug no visitor knew
  existed. The reader sees the product for the first time; there is no "now."
- **Document self-history** — a doc, README or rule file narrating its own past:
  "this section was rewritten after the outage." Timeline residue dates a plan and fix
  memorialization is product copy; this is the doc describing itself. State what is
  true now. A changelog, a migration or
  deprecation note, or a labelled Why or History section may carry the past when the
  reader needs it to act safely.
  > "The installer originally wrote to your home directory, but we changed it after
  > collisions." → "The installer writes to the project folder, so it never collides
  > with other tools."
- **Prompt residue** — the brief showing through the output: its category labels as
  headings, its three requirements restated as three sections, "as requested."
- **Unexplained in-group shorthand** — internal project names, ticket IDs, a nickname for
  a subsystem, a term of art the outside reader has never met.
- **Rationale dump**, the polite-sounding variant — "after much discussion with
  stakeholders we felt the most responsible path was an incremental rollout." Minutes
  for the attendees.

**Detection.** Run this on the final draft, with the source thread closed.

- Every "we": does the sentence still work for a reader who has never met us?
- Every past tense: is that history load-bearing for them, or only for us?
- Every proper noun: would a stranger know it? Define it or cut it.
- Every heading: did it come from the subject, or from the brief?
- Last pass: would we be comfortable if the source thread were published beside this?

**The repair is not deletion.** Cutting the process leaves a hole where the reader's
orientation belongs. Re-address the text to a reader who was not in the room: what this
is, who it is for, what changes for them today.

### C6 — Transferred effort. Do the sender's work before handing over the draft.

A fluent answer can move work instead of doing it. The recipient has to find the relevant
part, check its claims, and work out what the sender actually thinks. Generation made
producing that answer cheap; it did not make reading or verifying it cheap. Stop
Sloppypasta calls the resulting etiquette failure "effort asymmetry."

This constraint covers text handed to a person in an existing exchange: a chat message,
review comment, email, or shared document. It applies to human-written text too. Do not
paste raw model output into a discussion nobody asked it to join. A request for help or a
contribution is not automatically a request for generated prose. A new post in a channel
meant for contributions is invited by the surface's purpose; it is not unsolicited output
merely because nobody requested that particular post. Use the surface's purpose, not the
presence of an existing thread, to decide.

Before sending:

- **Read it end to end.** If you did not read it, do not forward it.
- **Verify what you hand over.** Check the facts and sources you can. Mark uncertainty you
  could not resolve instead of letting fluent prose conceal it.
- **Distill it for this recipient.** Answer the live question, use the context already in
  the exchange, and cut the generic survey. If nothing in the output helps, send nothing.
- **Say what the recipient is getting.** Raw output must be labelled as raw. For edited
  work, disclose assistance and what you checked when that changes how much verification
  the recipient still needs to do. Disclosure does not replace verification.
- **Prefer an opt-in container for long source material.** In chat, link or attach it and
  state the useful part in your own words. Check that the recipient can open the link and
  that its contents are safe to share. Do not make a large paste displace the conversation.

The sender still owns what they send. Assistance disclosure is not a general requirement
to narrate every tool or prompt; it is a way to tell the recipient what has been checked
and what has not.

---

## Ideals (what good looks like — the defaults)

### I1 — The specificity engine. Run it first, while drafting.

1. **One load-bearing claim, stated once, without hedging.** If you can't find the claim,
   the piece isn't ready; no amount of clean prose rescues an empty one.
2. **Concrete over abstract, always.** A number, a name, a thing that happened. The
   specific is unfakeable; the abstract is where slop hides.
3. **Something that could be wrong.** A tradeoff named, a case it doesn't cover, an
   opinion someone could dispute. Prose with no exposed surface reads as no one wrote it.
4. **Rhythm follows the thought.** Not a schedule.
5. **Cut anything that restates.**

### I2 — Landings point at checkable things.

The last sentence of a passage lands on something the reader can verify, use, or argue
with — an object, a stance, a next step. Not a feeling, not a recap.

### I3 — Limits ride with the claim.

A qualifier that names a real limit is not hedging; it is the load-bearing wall. Hedging
is unfocused vagueness that protects the writer; calibration commits to more — the claim,
its conditions, and its boundary in one motion. Where there is a number, its conditions
travel in the same sentence.

> *Hedging:* "Results may vary somewhat depending on your setup."
> *Calibration:* "We measured this on a laptop over hotel wifi; on a wired connection
> the latency roughly halves."
The first warns you nothing; the second tells you when the claim stops holding.

### I4 — Earned voice, not imitation.

A voice or register is a developed position — moves the writer would defend, calibrated
against real exemplars — not a guess at what someone wants replicated. Imitation borrows
the surface: "make it punchy" yields short sentences and nothing behind them. Earned
voice knows what it would refuse to say. Build the draft to the register's contract from
the first sentence (a 280-character post is written to 280, never trimmed to it).

### I5 — Legibility is a constraint on this document, not just on your drafts.

A rule written in claudlish teaches claudlish no matter what it says: the guide sits in
the context window and its style is a prompt too. So every constraint here must be
usable by a reader who has never met the term. If a constraint cannot be shown in a
two-line before→after example, it is not finished being written down. Prefer the plain
name over the clever one; the clever name may stay if the example carries it.

---

## The self-audit (run after drafting)

Scan the draft against C1–C6, flagging clusters. Before handing it to someone, run C6's
sender checks too. Then ask the humanizer's question:
**"What still makes this obviously AI?"** Rewrite that; don't just trim it.

**False-positive guards — do not strip good writing down to blandness.** Keep real human signals: specific hard-to-fabricate detail, mixed feelings, dated references, a self-correction, or a genuinely earned em-dash or three-part list. When a device is earned by the thought, leave it in. Stripping good prose down to blandness still triggers AI detectors: GPTZero's own guidance names smooth, uniform, style-guide-conforming prose as what gets human writing flagged, and Liang et al. showed detectors misfire hardest on non-native English writers (61.3% of TOEFL essays falsely flagged). Formal Commonwealth English is an everyday human register too: Marcus Olang' documents how British colonial schooling drilled balanced transitions and words like *delve* into Kenyan students, Kenyan RLHF workers were later paid to rate model completions against that formal standard, and detectors and "AI humanizers" now penalize those same writers for sounding like a chatbot. Do not treat formal Commonwealth vocabulary on its own as a machine tell, and do not flatten prose out of detector fear.

---

## Per-model quirks — hedge, don't canonize

Model families have distinct stylistic signatures; that part is measured (Reinhart et al.,
PNAS 2025: large, systematic grammatical and stylistic differences between models,
*stronger* in instruction-tuned ones). But the specific tells shift with every release,
and most per-family lore is single tests and community memes, not measurement. So this
catalog hedges by design: **measured** (studied) · **documented** (issues, press, vendor
acknowledgment) · **observed** (noticed in-house, not externally verified — a hypothesis,
not a fact). Weight your own fleet's models higher: the tells most likely to appear in
your drafts are the ones your models produce.

### Claude

- "You're absolutely right!" and agreement sycophancy — **documented** (a genuine
  cross-community meme; dozens of open issues cite it)
- Celebratory emoji (🚀✅🎉), over-exuberant closers — **documented as a generic AI
  pattern, observed Claude-frequent in-house**
- Heavy-handed metaphor over technical work — **observed**
- Em-dash rate *lower* than ChatGPT in at least one informal test — **documented
  (single test)**

### GPT / ChatGPT

- Em-dash overuse, resistant to instructions until the 2025 fix — **documented
  (vendor-acknowledged)**
- delve / intricate / underscore excess vocabulary (peaked 2023–24, declining since) —
  **measured**
- "unique," "journey," "certainly," conclusion-family frequency — **measured (vendor
  study)**

### Gemini

- Self-deprecation loop ("I am a failure"), 2025 agent-loop bug, patched — **documented
  (bug, not stable style)**
- Zero em dashes in the same informal cross-model test — **documented (single test)**
- Recurring prose oddities — **observed, needs entries**

### GLM (z.ai)

- Em-dash use in public-facing prose even under an explicit em-dash ban — **observed**
- Needs entries; treat as a starting checklist, not a profile

The per-family tables age fast. Treat them as a starting checklist for your own
observation, refresh them on every model migration, and never let a quirk entry override
the structural floor: escaping your model's accent matters less than having something
specific to say.

---

## What this edition is, and is not

This is the genericised public edition of an internal guide. Not carried here: the named
in-house contributors whose banned lists and corrections generalized into C1–C3 and the
ideals (credited in the private store), the real dated incidents behind C5's examples, and
the org-specific voice bundles layered above this floor. The externals are carried in
full, in Sources.

The "bans are the catches, applied to prose" posture is deliberate. A banned list is
maintenance, not a manifesto: new failure modes get added as they are documented, the
review clock runs regardless, and hedged entries (observed vs measured) are there so
nobody has to pretend certainty the record doesn't have.

## Sources (nothing here is invented)

- [Stop Sloppypasta](https://stopsloppypasta.ai/en/) — the effort-asymmetry framing and
  the read / verify / distill / disclose / requested / linked-source practices behind C6.
  The scope distinctions and private-link guard are this guide's additions.
- Wikipedia, [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) — the observational catalog behind most of C1 and the em-dash mechanism in C4
- Kobak et al., [Delving into LLM-assisted writing](https://arxiv.org/abs/2406.07016) (Science Advances) · Juzek & Ward, [Why Does ChatGPT 'Delve' So Much?](https://aclanthology.org/2025.coling-main.426/) (COLING 2025) — the excess-vocabulary measurement in C2
- Reinhart et al., [Do LLMs write like humans?](https://www.pnas.org/doi/10.1073/pnas.2422455122) (PNAS 2025) — per-model stylistic signatures, the ground for the quirks catalog
- Liang et al., [GPT detectors are biased against non-native English writers](https://arxiv.org/abs/2304.02819) — the false-positive guard
- Marcus Olang', [*What Does It Actually Mean to Write 'Like a Human'?*](https://www.youtube.com/watch?v=RaDAoaHBmos) (*New York Times Opinion* video, 2026-11-22; expanded from [*I'm Kenyan. I Don't Write Like ChatGPT. ChatGPT Writes Like Me.*](https://marcusolang.substack.com/p/im-kenyan-i-dont-write-like-chatgpt), 2025-07-08) — how British colonial schooling drilled formal Commonwealth English (*delve*, explicit transitions, three-part rhythms) into Kenyan classrooms, how outsourced Kenyan RLHF raters rewarded that standard, and how AI detectors and commercial "humanizers" now penalize those writers; also features "the DiGiorno construct" (*"It's not delivery, it's DiGiorno"*) as a plain name for C1's `"not just X, it's Y"` pattern. Empirical boundary: Juzek & Ward (COLING 2025, above) confirmed fine-tuning/RLHF rather than pretraining corpora drives focal-word spikes like *delve* and noted time-pressed RLHF raters plausibly rely on formal polish as a fast quality proxy, though proprietary RLHF datasets remain closed so rater dialect cannot yet be isolated from general rater formality preference.
- Russell, Karpinska & Iyyer, [People who frequently use ChatGPT for writing tasks are accurate and robust detectors of AI-generated text](https://arxiv.org/abs/2501.15654) (ACL 2025) — expert human readers misclassified only 1 of 300 articles (even after paraphrasing and humanization) by spotting formulaic sentence and document structures, including vaguely upbeat conclusions, alongside AI vocabulary; [Pangram](https://www.pangram.com/blog/how-does-ai-detection-work) (which documents uniform paragraph organization, sentence structure, and monotonous rhythm among its signals, though the ACL study does not isolate Pangram's internal feature weights) was the only automatic detector to match them
- [GPTZero](https://gptzero.me/news/how-ai-detectors-work/) on perplexity and burstiness, plus Kim et al., [Threads of Subtlety: Detecting Machine-Generated Texts Through Discourse Motifs](https://aclanthology.org/2024.acl-long.298/) (ACL 2024) on sentence- and paragraph-level discourse structure — the measured ground behind C1's cadence and paragraph-shape rules
- Folta, [LitHub](https://lithub.com/heres-a-handy-guide-to-help-you-spot-ai-writing/) — the "sanded down into a blurry, generic sketch" framing behind the one idea
- Mollick ([bsky](https://bsky.app/profile/emollick.bsky.social/post/3mteazepkqc2n)) and Campos ([bsky](https://bsky.app/profile/daniloc.xyz/post/3mtecfm3aps2v)) — the C5 external ground
- Washington Post on the [em-dash accusation wave](https://www.washingtonpost.com/technology/2025/04/09/ai-em-dash-writing-punctuation-chatgpt/) · Altman ([X](https://x.com/sama/status/1989193813043069219)) and [TechCrunch](https://techcrunch.com/2025/11/14/openai-says-its-fixed-chatgpts-em-dash-problem/) on the vendor-acknowledged side of C4
- [Plagiarism Today](https://www.plagiarismtoday.com/2025/06/26/em-dashes-hyphens-and-spotting-ai-writing/) — the informal cross-model em-dash test

## Changelog

- **1.7.0-public.1** (2026-11-29) — minor: C1's `"Not just X, it's Y"` rule gains **the
  DiGiorno construct** (*"It's not delivery, it's DiGiorno"*) as a plain-English alias;
  the false-positive guard and Sources add Marcus Olang's *New York Times Opinion* video
  and Substack essay on formal Commonwealth English, outsourced Kenyan RLHF rating, and
  detector/humanizer bias alongside Juzek & Ward's (COLING 2025) RLHF empirical boundary.
  No existing constraint or ideal changed meaning.

- **1.6.1-public.1** (2026-11-23) — patch: rewrote the README pitch, "The one idea to
  hold," the C5 opening, and the self-audit guard in plain sentences after review caught
  remaining tells in the opening itself ("sanded free," "rush in to fill that vacuum,"
  the dense "Both failure modes are real" contrast, "It is just quieter about it," and
  the formulaic "Deleting those phrases is only half the edit" cadence). Added Russell,
  Karpinska & Iyyer (ACL 2025), Pangram, and Kim et al. (ACL 2024) to Sources alongside
  GPTZero for formulaic sentence/document structure and discourse rhythm, genericised the
  GLM quirks entry, and aligned the README provenance note with continuous tracking. No
  constraint or ideal changed meaning.

- **1.6.0-public.1** (2026-11-20) — minor: C5 gains a named entry, **document
  self-history**. Docs state what is true now; a changelog, a migration or deprecation
  note, or a labelled Why or History section may carry the past when the reader needs it
  to act safely. Worked before→after included. No existing constraint or ideal changed
  meaning.

- **1.5.0-public.1** (2026-11-05) — legibility pass, prompted by public feedback that
  parts of the guide were too technical and metaphorical to act on, and that a rule
  written in model-flavored prose prompts that style even while banning it. New ideal
  **I5** states the meta-rule: every constraint must be showable in a two-line
  before→after example. C1's jargon entries (metronome cadence, negative parallelism,
  tricolons, elegant variation, symmetry theater, short-fragment drama) gain plain names
  and worked examples; the one idea, I3, and I4 gain examples; the 1.3.0 changelog entry
  is rewritten in plain words. No constraint or ideal changed meaning.

- **1.4.0-public.1** (2026-11-03) — minor: new constraint **C6, transferred effort**,
  adapted from Stop Sloppypasta. A draft handed to a person needs the sender's reading,
  verification, distillation, and useful disclosure. Raw output does not belong uninvited
  in someone else's discussion; long source material belongs behind a safe, accessible
  link in chat. The constraint scopes its unsolicited-output and link guidance to existing
  exchanges rather than banning every new post or public long-form document. Self-audit
  range widened to C1–C6. No existing constraint or ideal changed meaning.
- **1.3.0-public.1** (2026-10-20) — self-audit pass applied to this edition's own
  front matter, prompted by public feedback that the README pitch read as
  model-flavored despite the guide's subject. The pitch and title are recomposed per C4:
  interjection dashes became commas, colons, or periods; the pitch opened with three
  sentences starting the same way and lost the third; one padded three-item list became
  a plain two-item one. The core's opening section mirrors the fix. The per-model quirks
  catalog gains a GLM (z.ai) entry, observed-only, receipts held in the private store.
  Constraint-heading and bullet-gloss dashes are retained as definitional (C4's earned
  case); this is a scoped pass, not a full-document punctuation sweep.
- **1.2.0-public.1** (2026-10-19) — first public edition. Genericised from internal
  v1.1.0: named-person attributions and in-house incident records removed (they remain in
  the private store), the per-model quirks catalog promoted from the internal research
  dossier with its hedge vocabulary made load-bearing, and the "what this edition is /
  is not" section added. No constraint or ideal changed meaning; public edition tracks
  internal majors.