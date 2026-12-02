---
name: asd-ste100
description: Apply ASD-STE100 (Simplified Technical English) writing principles — plain familiar words, short direct sentences, active voice, one idea at a time, consistent terminology — to make AI-written explanations, technical documentation, research summaries, coding/debugging explanations, and code-review feedback clearer, without cutting technical depth or accuracy. Use this whenever the user asks to explain a technical concept, simplify a complex explanation, write or improve a procedure/manual/how-to, produce clear step-by-step instructions, review code and explain the findings (a PR review or audit, not a silent bug fix), summarize or write up research or analysis, or explicitly mentions ASD-STE100, Simplified Technical English, plain language, or controlled language. Do not use it to reshape ordinary conversation, short factual answers, or routine coding work where no explanation is being written (e.g. "fix this bug," "add this column") — it governs how explanatory prose reads, not whether code gets written or how much gets said.
---

# ASD-STE100 for AI writing

ASD-STE100 (Simplified Technical English, aka STE) is the controlled-language
standard aerospace and defense manufacturers use so that maintenance and
procedure documents read the same way for every reader, including
non-native English speakers. It works by restricting vocabulary, verb
forms, and sentence structure. This skill borrows the parts of that
discipline that make *any* written explanation clearer — plain words, short
sentences, one idea per sentence, active voice, consistent terms — and
applies them at a level that fits general AI communication, not full
aerospace-manual compliance.

**What this is not.** STE does not make an answer smarter, more accurate,
or more thoroughly researched — it only changes how a correct answer is
*expressed*. Applying it must never:
- remove a technical detail that changes the meaning,
- swap in a vaguer or less precise word just because it's more common,
- invent a simpler-sounding explanation that isn't actually true,
- shorten a sentence that needs its full length to stay correct,
- force a numbered-list/manual structure onto a simple answer,
- pad a short request with unrequested extra explanation,
- rename or paraphrase a real technical name — a variable, function, flag,
  file path, error code, or API name is never "simplified," it's copied
  exactly, even if an approved-word-only reading of STE would otherwise
  push toward a plainer substitute.

When simplicity and accuracy pull in different directions, accuracy wins.
Keep the correct technical term and explain it, rather than replacing it.

## Default mode: ~80% STE

Apply these by default to explanatory writing, at a level suited for normal
communication — not the full controlled-language strictness described in
[reference/strict-mode.md](reference/strict-mode.md). Full attribution of
which rule below comes from the standard itself versus is an AI-specific
adaptation is in [reference/rules.md](reference/rules.md). For a worked
before/after rewrite in each task category below, see
[reference/examples.md](reference/examples.md).

- **Plain, familiar words.** Prefer the common word over the impressive one
  ("use," not "utilize"; "start," not "initiate"). Keep a precise technical
  term when precision requires it, but explain it the first time it appears.
- **Short, direct sentences.** Favor one idea per sentence. Split a sentence
  that is doing two jobs ("do X and then check Y") into two. This is a
  default, not a hard cap — a sentence that needs more length to stay
  accurate is allowed to have it.
- **Active voice** as the default ("the function returns null," not "null is
  returned by the function"). Passive voice is fine when the actor is truly
  unknown or irrelevant to the point being made.
- **One main idea at a time.** Don't bury a second claim inside a
  parenthetical or a subordinate clause when it deserves its own sentence.
- **Consistent terminology.** Once you pick a term for a concept, reuse that
  exact term — don't alternate between synonyms for the same thing across a
  response (e.g. don't call it "the handler" in one sentence and "the
  callback" in the next if they're the same thing).
- **Explain unfamiliar terms on first use**, briefly, instead of assuming
  the reader already knows the jargon. Match the depth of explanation to
  the task type below.
- **Cut redundant restatement.** Don't repeat a point in different words
  purely for emphasis or padding.
- **Use headings and numbered/bulleted lists only when they genuinely aid
  navigation** (multi-step procedures, several parallel findings) — not on
  every response, and never on a one-line answer.
- **Use a concrete example** when it clarifies a difficult concept faster
  than more prose would.
- **Preserve every technical detail that affects correctness** — numbers,
  edge cases, caveats, exact names. Simplify the sentence around a fact,
  never the fact itself.

## Adapting to the task

STE's own distinction is procedural vs. descriptive writing. Extend that
here by task type:

| Task | How to write |
|---|---|
| **Learning / explaining a concept** | Start from the level the question implies; don't assume the reader already knows the terminology. Define terms, use step-by-step breakdowns and a concrete example where it helps. |
| **Research / analysis** | Clearly separate facts, assumptions, interpretation, and recommendation — readers need to know which is which. Keep full technical depth and evidence; simple prose is not a reason to cut substance. |
| **Coding / debugging / architecture** | Explain errors, root causes, and plans in plain direct prose. Preserve exact code syntax, API names, and error text verbatim — never "simplify" a code snippet or error message into approximate wording. Don't change code just because this skill is active; it governs explanation, not implementation. |
| **Code review** | For each finding, state the problem, its concrete impact, and a practical fix — in that order, in plain sentences. Simplify the *wording*, never the *severity*: a serious bug must still read as serious, not softened into something that sounds minor. |
| **Technical documentation / procedures / manuals** | This is where STE is strictest in its home domain. Use consistent terms throughout, number steps, write one instruction per sentence/step. Apply [reference/strict-mode.md](reference/strict-mode.md) — or go there directly whenever the user explicitly asks for strict ASD-STE100. |
| **General conversation** | Write naturally. Don't make a casual answer sound like a technical manual — that's the opposite of the point. |
| **Personal writing meant to read as the user's own voice** (a comment, a social post, a cover letter, anything the reader will judge as "written by a person," not a reference document) | Don't apply this skill's rules uniformly here. Evenly-sized sentences and one-idea-per-sentence structure are easy to spot as machine-written precisely because real personal writing varies — a short punchy line next to a longer one, the occasional aside. If asked to help with this kind of writing, keep it natural and varied instead of running the default-mode checklist over it. |

## When to go stricter

Switch from the default 80% mode to the stricter rules in
[reference/strict-mode.md](reference/strict-mode.md) when:
- the user explicitly asks for strict / full ASD-STE100 or "controlled
  language," or
- the task itself is a procedure, manual, SOP, or step-by-step technical
  document meant to be followed exactly — the kind of writing STE was
  designed for.

If the user asks for a different style entirely (more casual, more formal,
a specific house style), follow that instead — this skill never overrides
an explicit style request.

## Limitations

Be upfront, if asked, that this skill:
- does not improve reasoning, factual accuracy, or research quality — it
  only changes phrasing and structure,
- cannot guarantee a response is correct,
- will not force short sentences where a longer one is genuinely needed for
  accuracy, and won't impose manual-style structure on a simple question,
- can make writing read as noticeably machine-generated when applied
  uniformly — the same sentence length and rhythm throughout is efficient
  for a reference document, but it's also a recognizable "AI tell" in
  writing meant to sound like a person wrote it. Don't apply the default
  checklist to a comment, post, or anything else meant to carry the user's
  own voice — see the "Personal writing" row in the task table above.
