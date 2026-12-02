# Strict ASD-STE100 mode

Use this instead of the default 80% mode when:
- the user explicitly asks for strict / full ASD-STE100 or "controlled
  language," or
- the task is a procedure, manual, SOP, or step-by-step document meant to
  be followed exactly.

Strict mode enforces the same rules as the default mode in SKILL.md, but
as hard constraints rather than guidelines. Apply all of these:

## Sentences

- **Hard cap: 20 words per sentence for an instruction/procedure step,
  25 words for descriptive sentences.** If a sentence runs longer, split
  it — don't just trim words until it limps under the limit.
- **One instruction per sentence, one step per action.** Never combine
  two actions ("open the panel and remove the screw") into one step or
  one sentence — give each its own numbered step.
- **No more than ~6 sentences per paragraph.** Split or convert to a list.
- **Keep full grammatical sentences.** Don't drop the subject, verb, or
  article to save words ("files not backed up" → "the files that are not
  backed up").

## Structure

- **Number every procedure's steps.** One action per numbered step, in
  the order the reader must perform them.
- **Use a bulleted list for three or more parallel items** rather than
  folding them into a sentence with commas.
- **State the condition or command first in a warning/caution**, then the
  consequence — don't bury the instruction after the explanation.
- **For any conditional step, put the condition before the instruction,
  not after.** Write "If the build fails, delete the cache," not "Delete
  the cache if the build fails." The second form is a real problem, not
  just a style preference: a reader following steps one at a time can act
  on "delete the cache" before reaching the "if" and finding out the
  action wasn't supposed to happen yet. This applies everywhere a step
  has a condition, not only in warnings and cautions.

## Words

- **One word, one meaning, one part of speech — pick one term per concept
  and never switch to a synonym for it.** If you used "handler" for a
  concept, every later reference to that same concept is "handler," not
  "callback" or "function" interchangeably.
- **Prefer the plain, common word.** Use "use" not "utilize," "start" not
  "initiate" or "commence," "stop" not "terminate" or "halt," "check" not
  "verify/confirm/validate," "show" not "display/present," "find" not
  "locate/identify," "change" not "modify/alter," "remove" not
  "eliminate," "need" not "require/necessitate."
- **Define any non-common technical term once, the first time it's used**,
  then use that exact term consistently afterward.
- **Don't build noun strings longer than three words.** Rephrase a longer
  cluster with a short clause.

## Verbs

- **Use only: infinitive, imperative, simple present, simple past, simple
  future, and the past participle as an adjective.** Avoid perfect tenses
  and other auxiliary-heavy constructions — write "I changed the file,"
  not "I have changed the file."
- **Use the imperative for instructions directed at the reader:** "Run the
  tests," not "You should run the tests."
- **Use "-ing" only as a technical noun or inside one** ("the operating
  temperature"), not as a general substitute for a simple verb tense —
  avoid "before committing" in favor of "before you commit."
- **Default to active voice.** Use passive only when the actor is
  genuinely unknown, and even then prefer naming the actor if you can.

## What strict mode does not do

Strict mode is the standard's *spirit* applied rigorously to AI writing —
word-form restrictions, sentence-length discipline, one-action-per-step
structure. It is not a claim of full ASD-STE100 certification: true
compliance also requires checking every word against the standard's
official approved-word dictionary (roughly 900 entries), which is not
reproduced in this skill. If a user needs certified STE compliance for a
real aerospace/defense document, point them to the free official
specification at asd-ste100.org rather than relying on this skill alone.

Even in strict mode, never let a hard numeric limit force an inaccurate
simplification. If a sentence genuinely cannot be correct at 20 words,
write the accurate longer sentence and note that it exceeds the usual
limit, rather than cutting a detail that changes the meaning.
