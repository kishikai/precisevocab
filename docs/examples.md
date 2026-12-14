# Examples

Each example shows a vague request, the entry the skill finds, and what Claude says back before building anything. The entries are quoted from the reference files; open the linked file to see the full domain.

## 1. Ambiguous phrase: Claude asks first

> **You:** `/precise-vocab:precise-vocab the modal animation should feel smoother`

Claude reads only [`ui-motion.md`](../skills/precise-vocab/references/ui-motion.md). The entry says `ambiguous: Q5`, so Claude asks before it guesses:

> **Claude:** Which kind of smooth: does it drop frames or stutter while it moves, or is the motion's shape wrong (it starts or stops too abruptly)?

> **You:** It stops too abruptly.

> **Claude:** Precise term: **ease-out easing**. Progress is fast at first and slows near the end.
> Spec: `transition: transform 250ms cubic-bezier(0.16, 1, 0.3, 1)`. The 250 ms is an example value, so change it if you like.
> Check (pass/fail): sampled progress at 70% of the duration is 99.6% for this curve.
> Source: MDN, `cubic-bezier()`.
> Shall I build to that check?

## 2. Clear phrase, measurable check

> **You:** `/precise-vocab:precise-vocab clean up this spaghetti code in billing.py`

From [`code-quality.md`](../skills/precise-vocab/references/code-quality.md):

> **Claude:** "Clean up" can mean three things (Q7). Since you said *spaghetti*, I'm reading it as control flow.
> Precise term: **guard clauses, shallow nesting, single-purpose functions**.
> Check (pass/fail): every changed function has cyclomatic complexity ≤ 10, except documented multiway dispatch. McCabe calls 10 a reasonable limit, not a magic one.
> Source: McCabe, NIST 500-235.

## 3. Outside software

> **You:** `/precise-vocab:precise-vocab my mix sounds muddy`

From [`audio.md`](../skills/precise-vocab/references/audio.md):

> **Claude:** Precise term: **low-mid buildup and masking**. First find which sources overlap. Then try subtractive EQ around 200–500 Hz (an example range), or high-pass non-bass tracks only where their fundamentals allow it.
> Check (pass/fail): in a level-matched bypass A/B, the buildup you identified drops and the sources you want don't get thinner.

## 4. No entry matches

If no reference file covers the phrase, Claude builds an entry in the same shape: candidate terms, a spec, and one check. If more than one candidate fits, it asks which you mean. If no honest measurement exists, the check reads `user confirms against <named reference>`.
