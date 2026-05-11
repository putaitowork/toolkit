---
name: ai-copy-fingerprint-audit
description: Reviews a piece of written copy for the surface fingerprints of LLM-generated text and produces a clean rewrite. Catches vocabulary fingerprints (delve, leverage, robust, tapestry, multifaceted, navigate, foster), structural fingerprints (negative parallelism like "It's not X, it's Y", bullet-everything, Title Case headings, adjective triads), tone fingerprints ("Great question", "I'd be happy to help", "In conclusion"), and punctuation fingerprints (em-dash overuse, knowledge-cutoff disclaimers). Use when checking written copy before it goes to a customer, board, or anywhere with your name on it. Trigger phrases include "humanise this draft", "humanize this", "does this sound like ChatGPT", "make this less AI", "edit this draft", "edit this for AI tells", "remove the AI smell", "remove the machine smell", "is this AI-y", "does this read AI", "make this read more human", "polish this draft", "sanity-check this writing", "review this for AI tells", "audit this draft", "is this draft too AI", "run a fingerprint audit", "run an ai-copy fingerprint audit", "audit fingerprints", "scan for fingerprints", "check the copy for AI fingerprints".
---

# AI-copy fingerprint audit

A second-pass checker for text that came out of a language model.
Flags the patterns that signal machine authorship to anyone with a
reading habit, and produces a clean rewrite without losing your
voice or substance.

Use it on any draft attributable to you that will be read outside
the team: customer comms, board pre-reads, performance reviews,
external memos, anything with your name on it. Skip it for
working notes, scratch summaries, and internal triage. The risk
is reputational, not analytical; if there is no audience, there
is no risk.

## Modes

1. **Audit.** List every tell with category and a proposed
   replacement. No rewrite.
2. **Audit and rewrite.** Same audit, plus a clean version of the
   draft that preserves intent, structure, and voice.

Default to audit and rewrite unless the user asks for one mode.

## What to scan for

Organised by reviewer action, not by tell type. Each pass takes a
different kind of attention.

### Pass 1. One-pass scans

Words and phrases that appear at AI-anomalous frequency. Run a
search-and-replace, then rewrite any sentence that still reads
machine-written rather than swapping a single word for a synonym.

**High-confidence markers.** A cluster of three in a paragraph
counts as a fingerprint. Watch for:
delve, tapestry, multifaceted, pivotal, intricate, robust,
vibrant, meticulous, nuanced, leverage, foster, navigate,
underscore, showcase, ensure, realm, garner, bolster, enduring,
elevate, unwavering, testament, journey, landscape, ecosystem,
paradigm.

**Context-dependent.** Not flags on their own. Treat a cluster of
three or more in a paragraph as a tell:
crucial, key, vital, significant, essential, comprehensive,
holistic, seamless, dynamic, innovative, transformative,
cutting-edge, state-of-the-art, harness, embrace, embark, dive
into, dive deep.

**Promotional language.** Cut on sight in any external prose
attributable to a person or business:
boasts a, nestled in, in the heart of, renowned for, exemplifies,
stands as a testament, serves as a reminder, represents a shift,
marks a turning point, indelible mark, deeply rooted, rich,
profound, enhancing, showcasing, commitment to excellence.

The test for each: is there a plainer word that means the same
thing? If yes, swap it. If no, keep it.

### Pass 2. Read-aloud checks

Openers that sound like an eager intern when read out loud. Test:
if the sentence still works without the opener, delete the
opener. If the sentence collapses without it, the sentence is
filler. Delete the whole sentence.

**Sycophantic openers.** Cut.
"Great question." "Absolutely." "Certainly." "Of course."
"I'd be happy to help." "I'd love to help." "I'm here to help."
"What a wonderful question." "I love this prompt."

**Hedge-padded transitions.** Cut.
"It is important to note that...", "It is worth noting that...",
"It should be noted that...", "Interestingly,", "In conclusion,",
"In summary,", "To summarise,", "To wrap up,", "Furthermore,",
"Moreover,", "Additionally,", "However," used as the opener of
back-to-back paragraphs.

### Pass 3. Structural patterns

Shapes that read clean but reveal the outline a model filled in.
These need a slow read; search-and-replace will not catch them.

**Negative parallelism.** The most overused AI structure right
now. "It is not X, it is Y." "You are not an X, you are a Y."
"Not just A, but B." "It is not about A. It is about B."
Cut every instance unless the line is a direct quote from a
real human source.

**Adjective triads.** "Strategic, scalable, and impactful."
"Creative, thoughtful, and deeply considered." Used for false
comprehensiveness. Cut to one or two specific adjectives.
Specific verbs and concrete nouns do the work that adjective
lists pretend to.

**Outline-style conclusions.** Final paragraphs that read
"Despite [challenges], [subject] continues to [vague positive
outlook]." Replace with a sharp specific kicker, or no
conclusion at all.

**Title Case headings.** Where sentence case is the convention
(modern editorial writing), Title Case headings read as
machine-generated. Convert.

**Skipped heading levels.** H2 directly to H4 with no H3.
Fix the hierarchy.

**Inline-header lists used non-mechanically.** Bullet, then bold
term, then colon, then description, repeated down the page. Use
only for genuine definition lists. Otherwise convert to prose.

**Excessive boldface.** Cap at roughly two instances per section.
Bold is for phrases the reader needs to find by skimming, not for
mechanical emphasis.

**Bullet-everything.** A 1 to 3 sentence answer broken into
bullets, or a markdown header used for a paragraph response.
Convert to flowing prose. Bullets are for genuinely parallel
items at three or more.

**Copula avoidance.** The model has been trained to dodge "is"
and "are". Watch for substitutes that read as evasive: "serves
as a", "marks", "represents", "features", "boasts", "offers".
Use the plain copula when it would read more directly.

**Elegant variation.** Synonym chains for the same subject in the
same passage (subject name, then protagonist, then key player,
then eponymous character). Reuse the proper noun.

### Pass 4. Verify or delete

Claims that need a source check before they leave the desk.

**Vague attribution.** "Many experts say...", "Studies have
shown...", "Industry reports suggest...", "It is widely believed
that...", "Modern researchers treat as...". Cite a specific
source or delete the claim.

**Quantification inflation.** Presenting a one-source claim as
widely held; implying a non-exhaustive list when the sources are
exhaustive. Add the specific count or delete the implication.

**Superficial -ing analysis.** "highlighting their significance",
"emphasising their role", "underscoring their importance",
"reflecting their commitment", "ensuring continued growth". Cut
the whole clause. Newer models attach these to named sources
falsely; verify before quoting.

**Hallucinated citations.** Fabricated DOIs and ISBNs, URLs that
do not resolve, citations to articles that do not exist, named-
source attributions for quotes the source never said. If a model
gives you a source, verify it before pasting into a board pack
or memo. Newer models hallucinate sources more confidently than
older ones, not less.

**Hedge stacking.** "May potentially possibly suggest." Pick the
strongest verb that is still accurate.

**Filler hedges.** "Somewhat", "relatively", "arguably",
"perhaps", "potentially". Cut where the claim still holds. If
the claim does not hold without the hedge, the claim is too
weak. Sharpen or delete.

**Knowledge-cutoff disclaimers.** "As of my knowledge cutoff...",
"I may not have current information...". Cut from final output.
The reader does not need a model self-reflection.

### Punctuation

**Em-dash overuse.** More than two or three per 500 words, or
em-dashes appearing at every clause boundary. Replace most with
commas, full stops, or hyphens with spaces. Genuine asides can
keep theirs.

**Curly quotation marks in plain-text contexts.** Markdown, code,
ATS systems, technical documentation. The surrounding ecosystem
uses straight quotes; the model leaks curly quotes from its
prose-training defaults. Convert.

## Currency

Tells shift quarterly as model trainers patch the most-mocked
ones and new ones emerge. Knowing the patterns matters more than
catching any single one. The notes below are dated to the last
review.

**Active right now (current as of May 2026).**
Negative parallelism. Bullet-everything in markdown. "I would be
happy to help" openers. Title Case section headings. The animal-
name family (goblin, gremlin, raccoon, troll, ogre, pigeon),
which OpenAI hard-banned in May 2025; if any of these appears in
a 2026 model draft, treat it as a leak from older training
weights and rewrite.

**Mostly trained out, kept on the watch list because tells are
cyclical.**
"Delve" (peak April 2024). Em-dashes at every clause boundary
(peak February 2025; an OpenAI fix shipped November 2025).
"Tapestry" (peak 2023). Didactic "As an AI, I cannot..."
disclaimers (suppressed by post-2024 instruction tuning).

## Workflow

1. Read the draft fully without editing.
2. Run pass 1 (vocabulary search-and-replace).
3. Run pass 2 (read-aloud opener check).
4. Run pass 3 (structural patterns).
5. Run pass 4 (verify or delete on any factual claim).
6. Score density: tells per 100 words. Light is under 3, heavy is
   3 to 6, unsalvageable is over 6.
7. If light or heavy, edit. If unsalvageable, redo from a fresh
   outline rather than editing the draft you have. The time-cost
   of cleaning a heavy draft is usually higher than the time-cost
   of redoing it.
8. Self-audit the rewrite. Read it once and ask what still feels
   machine-written. Fix it. Repeat until clean.

## Output format

When asked to audit, return three blocks:

1. **Audit.** Bulleted list of tells:
   `[pass] "exact phrase" -> "replacement"`.
2. **Density score.** Tells per 100 words and band: light, heavy,
   or unsalvageable.
3. **Clean rewrite** (if not asked for audit-only). Preserve
   intent, structure, and voice. Do not substitute one set of AI
   tells for another. The rewrite should sound like a human, not
   like a different model.

If the score is unsalvageable, skip the rewrite. Recommend a
fresh-outline redo.

## What this is not

**Not an AI detector.** Third-party AI detectors are unreliable;
OpenAI discontinued its own classifier for low accuracy. This
skill cleans drafts; it does not verify provenance.

**Not a substitute for human editing.** The catalogue catches
surface tells. It cannot detect hollow thinking, missing voice,
or unsupported claims that happen to be phrased without tells.
Pair the review with a human read for substance.

**Not a voice guide.** Produces absence of AI style, not the
presence of yours. The voice on the page comes from a different
practice: reading, writing, and editing your own work over time.

## Source and currency

Pattern catalogue grounded in Wikipedia's "Signs of AI writing"
essay (en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), a
living document maintained and reviewed monthly by editors.

Last reviewed 2026-05-08.
