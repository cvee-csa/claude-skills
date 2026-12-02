# ASD-STE100 rule attribution

This file separates what comes from the actual standard from what this
skill adds on top. Use it when precision about "is this really STE"
matters — for example, when a user who knows the standard asks why a
particular rule is applied.

The official ASD-STE100 specification text is copyrighted by ASD and
distributed free only on request through asd-ste100.org or ASD-STAN — it
is not a page that can be scraped (asd-ste100.org returns HTTP 403 to
automated fetches), and it isn't reproduced here. Rules below marked
**(Wikipedia)** are a paraphrase sourced from the standard's own published
structure as summarized on Wikipedia's "Simplified Technical English"
article, not a quote of the official text. Rules marked **(Unwalla 2004)**
are confirmed, with a worked example, by Mike Unwalla FISTC's article
*"AECMA Simplified English"* in *Communicator* (the UK Society for
Technical Communication's journal), Winter 2004 — a named-author piece
that includes a dictionary figure explicitly "reproduced with the kind
permission of ASD," so it's a stronger secondary source than an
unattributed web summary, though still not the standard's own words. If
exact wording matters, request the free official copy from asd-ste100.org
directly.

As of Issue 9 (January 2025), ASD-STE100 contains 53 writing rules plus a
dictionary of roughly 900 approved words, split across word rules and
grammar/style rules, and distinguishes **procedural** writing (steps the
reader performs) from **descriptive** writing (explanation of how
something works).

## Rules that come from the standard itself

- **Sentence length targets (Unwalla 2004, confirms Wikipedia):** "the
  recommended maximum is 20 words in a procedural sentence and 25 words in
  a descriptive sentence" — quoted directly from the Communicator article.
  In this skill's default (80%) mode this is a *guideline for noticing
  bloated sentences*, not a hard cap — see
  [strict-mode.md](strict-mode.md) for when to enforce it literally.
- **One topic per paragraph; roughly six sentences per paragraph**
  (Wikipedia) before it should be split or turned into a list.
- **Write one instruction per sentence.** (Wikipedia) Don't chain "do X
  and check Y" into a single sentence — give the reader two sentences, or
  two steps.
- **Use vertical (numbered/bulleted) lists for complex material**
  (Wikipedia) rather than folding several parallel items into running
  prose. Unwalla separately confirms AECMA SE/STE's convention of
  introducing a dash-led list item.
- **Use approved words only, each with one part of speech and one
  meaning (Unwalla 2004, confirms Wikipedia).** The article states this
  directly: "For each word that you are allowed to use, AECMA SE
  specifies the meaning of that word. Generally, one word has just one
  meaning." Its worked example: *oil* is approved as a noun ("the oil is
  contaminated") but not as a verb ("oil the bearings"), even though
  everyday English uses both. A second example from the standard's own
  dictionary (Wikipedia): the verb "close" is approved (move together;
  operate a circuit breaker), but the adjective "close" ("near") is not —
  "do not go close to the landing gear" is not STE, "do not go near the
  landing gear" is.
- **Technical nouns and verbs outside the general dictionary are still
  allowed** (Wikipedia) when they are the genuine technical term for the
  thing (the standard's own examples: "grease," "propeller," "aural
  warning system," "to ream," "to drill"). STE restricts general
  vocabulary, not real technical terminology.
- **Approved verb forms (Wikipedia; Unwalla 2004 independently flags the
  same restriction):** infinitive, imperative, simple present, simple
  past, simple future, and the past participle used only as an adjective
  (e.g. "the changed file"). Unwalla's article specifically discusses STE
  disallowing the present perfect tense — his example: STE would reject
  "We have received reports that the engines are defective" in favor of
  "We received reports that the engines are defective" — and notes this
  is a rule he personally disagrees with, since the two forms carry a
  slightly different meaning in ordinary English. That's useful nuance:
  even an experienced practitioner finds this particular restriction
  debatable, which is part of why this skill treats it as a strict-mode
  rule rather than a default-mode one.
- **"-ing" forms are approved only as a technical noun, or as a modifier
  inside a technical noun** (Wikipedia; e.g. "the operating temperature")
  — not as a general substitute for a simple-tense verb.
- **Use the active voice; avoid the passive voice** (Unwalla 2004 lists
  this as one of AECMA SE's "best-practice guidelines that most technical
  communicators should be following anyway"; Wikipedia adds the
  exception). In descriptive writing, use the passive voice only when the
  actor genuinely is not known.
- **Don't build multi-word noun strings longer than three words
  (Unwalla 2004, confirms Wikipedia, with a worked example).** The
  article's own example: instead of "Runway light connection resistance
  calibration," write "Calibration of the resistance on a runway light
  connection."
- **Don't drop words (subject, verb, article) just to shorten a
  sentence.** (Wikipedia) "Files not backed up" omits grammar that "the
  files that are not backed up" keeps; STE prefers the complete form.
- **"Be as specific as possible."** (Unwalla 2004, listed alongside short
  sentences and active voice as one of AECMA SE's general best-practice
  rules.) This directly backs this skill's "explain instructions as
  precisely as possible" guidance in SKILL.md.

## Adaptations made specifically for AI communication (not in the standard)

These are this skill's own extensions, built for AI-generated prose rather
than aircraft maintenance manuals. They are reasonable extrapolations of
the standard's spirit, not claims about what ASD-STE100 itself says:

- Applying the rules above at a relaxed ~80% strength for ordinary
  explanations, research write-ups, and code review, reserving the full
  strictness for procedures/manuals or an explicit user request — the
  standard itself has no "80%" concept; it is written for one register
  (aerospace maintenance documentation) at one strictness.
- The task-by-task adaptation table in SKILL.md (learning, research,
  coding, code review, documentation, general conversation) — STE itself
  only distinguishes procedural vs. descriptive writing.
- Treating "explain an unfamiliar term on first use" as a rule — STE
  assumes a fixed, trained readership (aircraft maintenance crews) and a
  closed approved-word dictionary; general AI output has no equivalent
  fixed dictionary, so this skill substitutes "explain jargon" for
  "restrict to an approved list."
- Explicit guardrails against removing technical detail, inventing
  simplifications, or softening the severity of a code-review finding —
  these protect against *misusing* simplicity, which is a risk specific
  to applying a controlled-language style to open-ended AI writing, not a
  topic the standard itself needs to cover.
- The verb-substitution habit (prefer "use" over "utilize," "start" over
  "initiate," "check" over "verify/confirm/validate," and so on) reflects
  the standard's "one plain word over an impressive one" spirit applied to
  general English, not its actual approved-word dictionary, which is
  domain-specific and not reproduced here.

## What this skill deliberately does not claim

- It does not claim ASD-STE100 improves reasoning, factual accuracy, or
  coding ability — only how a correct answer is phrased.
- It does not claim full compliance with the official standard; "strict
  mode" (see [strict-mode.md](strict-mode.md)) applies the standard's
  *spirit* rigorously, but true ASD-STE100 compliance also requires the
  standard's full approved-word dictionary, which is not reproduced here.
