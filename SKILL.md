---
name: prompt-rewrite
description: Optimize and rewrite a user's prompt, then answer it after they approve the rewrite. Trigger this skill WHENEVER the user's message ends with the token "#rewrite" (case-insensitive, with or without a leading space). Also trigger if the user explicitly asks to "rewrite", "optimize", "improve", or "engineer" a prompt before answering it. This skill turns a rough request into a thorough, well-engineered prompt, shows it for review, and answers it only once the user approves or edits it. Do not skip this skill just because the underlying request looks simple — the "#rewrite" token is an explicit instruction to apply it.
---

# Prompt Rewrite

## Purpose

The user wants their raw prompt transformed into a thorough, optimized prompt,
shown for review, and answered only after they approve it. This skill exists
because the user is deliberately trading a little verbosity for a much
better-specified question — and wants a checkpoint to refine that question
before committing to an answer. Treat the rewrite as a visible review step:
seeing and being able to edit the reframed prompt is the core value.

## Trigger

Activate when the user's message ends with `#rewrite` (case-insensitive,
optionally preceded by whitespace or a newline). The token is always at the
**end** of the message. Everything before it is the raw prompt — call it
`[text]`.

If `#rewrite` appears but there is no substantive text before it, ask the user
what they'd like rewritten instead of inventing a prompt.

## Procedure

The skill spans two turns: a **rewrite turn** (steps 1–5) triggered by
`#rewrite`, then an **answer turn** (step 6) after the user approves. Follow
the steps in order.

1. **Isolate `[text]`.** Take the user's full message and remove the trailing
   `#rewrite` token (and any whitespace immediately before it). What remains is
   the raw prompt to optimize. Never treat the literal string `#rewrite` as
   part of the request.

2. **Switch into "prompt engineer" mode.** Internally adopt this instruction:
   *"Rewrite the following request into a thorough, optimized, unambiguous
   prompt. Make the task explicit, add the structure and success criteria a
   strong response needs, and preserve the user's original intent exactly —
   do not answer it yet, only improve it."* Apply it to `[text]`.

3. **Apply real prompt-engineering principles** when rewriting. A good
   optimized prompt typically:
   - States the task explicitly and unambiguously up front.
   - Assigns a useful role or expertise frame if it sharpens the answer.
   - Specifies the desired output format, depth, and length.
   - Surfaces implicit constraints and makes them explicit.
   - Adds success criteria — what a complete, correct answer must contain.
   - Breaks a compound request into clearly enumerated sub-questions.
   - Removes vagueness without inventing new requirements or changing scope.
   The rewrite must stay faithful to the user's intent. Do not add topics the
   user did not ask about; sharpen what is there.

4. **Calibrate to a technical/research audience.** This user does graduate-level
   physics (condensed matter, QFT, GR). When the raw prompt is technical, the
   optimized version should request appropriate rigor: ask for derivations or
   phenomenology where relevant, request analogies or worked examples for
   intuition, and request chronological bullet-point ordering for any
   process/experiment/reaction-style explanation. Don't force a technical frame
   onto a non-technical prompt.

5. **Display the optimized prompt and STOP.** Show it under a clear heading
   (`### Optimized prompt`) so the user can see and refine the transformation.
   Keep this section tight — the rewrite itself, optionally one sentence on the
   key change made, nothing more. Then **halt and ask for approval**. Do NOT
   answer the prompt in this turn. The user wants the rewrite to be a review
   checkpoint: they may approve it as-is, edit it, or reject it.

6. **Answer only after approval.** In a later turn, once the user approves
   (e.g. "yes", "go", "answer it", "looks good") or supplies an edited version,
   answer that approved/edited prompt. If the user edits it, answer their
   edited version, not your original rewrite. Treat any substantive change they
   request as the new prompt to answer.

## Output structure

ALWAYS use this exact structure when the skill triggers (the rewrite turn):

```
### Optimized prompt
<the rewritten prompt>
<optional: one line noting the main improvement>

---
Approve this prompt and I'll answer it — or edit it / tell me what to change.
```

Do not add preamble before `### Optimized prompt`. Do not explain that a skill
activated. Do not include an answer in this turn. The answer comes in a
subsequent turn, only after the user approves or edits the prompt.

## Examples

**Example 1 — vague technical prompt**

Input: `explain spontaneous symmetry breaking #rewrite`

Output (rewrite turn — no answer yet):
```
### Optimized prompt
Acting as a condensed-matter/QFT instructor, explain spontaneous symmetry
breaking (SSB). Cover: (1) a precise definition contrasting symmetry of the
Lagrangian vs. the ground state; (2) the canonical phenomenology via a
worked example (the Mexican-hat potential, and a ferromagnet for intuition);
(3) the role of Goldstone modes, stated as a theorem with its conditions;
(4) one explicit caveat (gauge case / Higgs mechanism). Use an analogy for
intuition and present any process-like reasoning as an ordered list. Target
a graduate physics reader.
(Main change: turned a one-liner into a scoped request with explicit
sub-questions, required example, and audience.)

---
Approve this prompt and I'll answer it — or edit it / tell me what to change.
```
(The full graduate-level explanation is produced in the *next* turn, only
after the user approves or edits the prompt above.)

**Example 2 — non-technical prompt**

Input: `give me tips for emailing a professor #rewrite`

Output (rewrite turn — no answer yet):
```
### Optimized prompt
Provide concrete, actionable guidance for writing a professional email to a
university professor (e.g., requesting a meeting or research opportunity).
Cover structure (subject, salutation, body, sign-off), tone, length, what to
include and avoid, and give one short annotated example email.

---
Approve this prompt and I'll answer it — or edit it / tell me what to change.
```

## Edge cases

- **Token in the middle, not the end:** If `#rewrite` appears mid-text, treat
  the user's message literally — they're probably discussing the skill itself,
  not triggering it. Only the trailing position triggers.
- **User pre-approves in the same message:** If the triggering message itself
  says something like "rewrite and just answer it" or "no need to wait",
  honor that — show the optimized prompt and answer it in the same turn.
  Explicit user instruction overrides the default halt-for-approval behavior.
- **Empty `[text]`:** Ask what they want rewritten.
- **Already-good prompt:** Still produce an `### Optimized prompt` section, but
  it's fine for the rewrite to be a light touch. Note that it was already
  well-specified rather than padding it artificially.
