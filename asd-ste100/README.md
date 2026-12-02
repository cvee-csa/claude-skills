# asd-ste100

A [Claude Code](https://docs.claude.com/en/docs/claude-code) skill that
applies [ASD-STE100](https://asd-ste100.org) (Simplified Technical
English) writing principles to AI-generated explanations, technical
documentation, research write-ups, coding/debugging explanations, and
code-review feedback. Plain words, short direct sentences, active voice,
one idea at a time, consistent terminology, without cutting technical
depth or accuracy.

## What's here

- [`SKILL.md`](SKILL.md): the skill definition. Default (~80% STE)
  writing rules, how they adapt per task (learning, research, coding,
  code review, documentation, general conversation), when to switch to
  strict mode, and explicit limitations.
- [`reference/rules.md`](reference/rules.md): which rules come from the
  actual ASD-STE100 standard versus which are adaptations made for AI
  communication, with attribution.
- [`reference/strict-mode.md`](reference/strict-mode.md): the stricter,
  hard-constraint version of the rules, used for procedures/manuals or
  on explicit request for full ASD-STE100.
- [`reference/examples.md`](reference/examples.md): five real before/after
  rewrites, one per task type, from actually running the skill's own test
  prompts (a beginner API explanation, a debugging explanation, a research
  summary, a procedure, and a code-review finding).

## Why use this

AI answers are often correct but hard to use. Long sentences that pack in
two or three ideas, synonyms swapped in for variety instead of
consistency, jargon dropped in with no definition, warnings and caveats
buried in the middle of a paragraph instead of stated up front. None of
that makes an answer wrong, it just makes the reader work harder to get
the right idea out of it. ASD-STE100 exists because aerospace
manufacturers found exactly the same problem in maintenance manuals,
where a misread sentence is a safety issue, and solved it with a
controlled writing style rather than a smarter writer. This skill brings
that same fix to everyday AI output.

Concretely, writing that follows these rules is:

- **Faster to read and act on.** One idea per sentence means the reader
  doesn't have to re-read a sentence to untangle which clause modifies
  what.
- **Easier for non-native English speakers and non-experts.** Plain,
  consistent words carry the same meaning every time, instead of making
  the reader guess whether "verify," "confirm," and "check" mean the same
  thing here.
- **Less ambiguous.** Active voice states who or what does the action,
  instead of leaving the actor implicit ("the setting is changed," by
  what?).
- **More consistent across a long answer.** Picking one term per concept
  and sticking to it stops a reader from wondering whether "the handler"
  and "the callback" three paragraphs later are the same thing.
- **Easier to follow as instructions.** One action per step, steps in
  order, numbered when there are several. Exactly what a procedure or a
  debugging walkthrough needs.
- **Clearer where a finding actually is bad.** For code review, stating
  the problem, its impact, and the fix in that order, in plain sentences,
  stops a serious bug from reading like a minor style note.

It helps most when a response is explaining, documenting, instructing, or
reviewing. It does nothing for a one-line factual answer or a casual chat
reply, and it's designed to stay out of the way there. See "What this is
not" in [`SKILL.md`](SKILL.md).

## What it actually improves (and what it doesn't)

**Improves:** clarity, readability, consistency of terminology, and the
structure of explanations, documentation, instructions, and review
feedback. In other words, how understandable and usable a correct answer
is.

**Does not improve:** whether the answer is correct, how deep the
reasoning or research behind it is, or Claude's intelligence in general.
A simplified wrong answer is still wrong. This skill explicitly tells
Claude not to cut a technical detail, invent a simpler-sounding
explanation, or soften a serious finding just to sound cleaner. See the
"What this is not" section of [`SKILL.md`](SKILL.md) for the full list of
guardrails.

## Changing how strict it is

The skill ships with a default "~80% STE" mode. It's deliberately
loosened from the full standard so normal answers don't start reading
like aircraft manuals. You can change that strictness without editing
anything:

- **Ask for it stricter, per request.** Say "use strict ASD-STE100 for
  this" or "write this as a controlled-language procedure," and Claude
  switches to the hard-constraint rules in
  [`reference/strict-mode.md`](reference/strict-mode.md): fixed sentence
  length limits, one action per numbered step, a closed set of verb
  forms, and so on. This happens automatically anyway for anything that's
  actually a procedure, manual, or SOP.
- **Ask for it looser or different, per request.** Say "skip the
  ASD-STE100 style for this" or ask for a different tone (more casual,
  more formal, a specific house style). `SKILL.md` says explicitly that
  an explicit style request always wins over the skill's own defaults.
- **Change the default for every future use.** The "~80%" level isn't a
  hidden setting, it's just the bullet list under "Default mode: ~80%
  STE" in [`SKILL.md`](SKILL.md). Edit that list directly (add, remove,
  or loosen/tighten a rule) to permanently change what "default" means
  for your copy of the skill, the same way you'd edit any other Markdown
  instructions. Because the file lives in your own skills folder (or your
  own fork of this repo), that change only affects your installation.

## Install

Copy this repo into your Claude Code skills directory so Claude can
discover it:

```bash
# Personal skill (available in every project)
git clone https://github.com/<owner>/ASD-STE100.git ~/.claude/skills/asd-ste100

# Or, project-only skill
git clone https://github.com/<owner>/ASD-STE100.git <your-project>/.claude/skills/asd-ste100
```

Claude recognizes when it's relevant from the `description` in
`SKILL.md`'s frontmatter, no manual invocation needed. You can also ask
for it explicitly ("use ASD-STE100 for this", "explain that in Simplified
Technical English").

## Limitations

This skill changes how a response is phrased. It does not improve
Claude's reasoning, factual accuracy, or research quality, and it does
not guarantee a response is correct. See the "Limitations" section of
[`SKILL.md`](SKILL.md) for the full list of things it deliberately does
not do.

Two limitations worth calling out specifically, since they came up from
real use after launch:

- **It won't rename technical names.** A variable, function, flag, file
  path, error code, or API name is copied exactly, never swapped for a
  "simpler" word. The approved-word-only spirit of STE applies to general
  vocabulary, not to the names of real things in your code or system.
- **Don't use it on writing meant to sound like you.** Applying the same
  sentence-length and one-idea-per-sentence rules uniformly is exactly
  what makes text read as machine-generated. Real personal writing (a
  comment, a social post, a cover letter) varies in rhythm in a way a
  reference document doesn't. Use this skill for explanations and
  documentation, not for anything you want to sound like your own voice.

It's also worth knowing where the rule content in this repo actually
comes from. asd-ste100.org blocks automated fetches, and the official
specification is free but distributed only on direct request to
ASD/ASD-STAN, not as a scrapeable page. [`reference/rules.md`](reference/rules.md)
is transparent about this. Each rule is tagged with whether it comes from
a Wikipedia paraphrase or from a named, attributed secondary source
(Mike Unwalla's 2004 *Communicator* article, written with ASD's
permission), not from the standard's own text. If you need certified
ASD-STE100 compliance for a real aerospace/defense document, request the
official specification directly rather than relying on this repo alone.

## Contributing

Issues and PRs are welcome. Corrections to the rule attribution in
[`reference/rules.md`](reference/rules.md) are especially useful if you
have access to the official specification text and can point out where
this repo's paraphrase drifts from it. This repo is MIT-licensed (see
[`LICENSE`](LICENSE)); that license covers this repo's own writing, not
the ASD-STE100 standard itself, which stays ASD's copyright and trademark.
