# prompt-rewrite

A [Claude Skill](https://docs.claude.com) that intercepts a `#rewrite` token at
the end of a prompt, reframes the request into a thorough, well-engineered
prompt, presents it for review, and answers it only after explicit approval.

## What it does

Append `#rewrite` to any message. The skill then:

1. Strips the `#rewrite` token and isolates the raw request.
2. Reframes it into an optimized prompt — explicit task, success criteria,
   role framing, enumerated sub-questions — with a calibration pass for
   technical/research audiences (requests derivations, analogies, and ordered
   process lists where relevant).
3. Displays the rewritten prompt and **halts for approval**.
4. Answers the approved (or user-edited) prompt in a later turn.

## Design notes

The original goal was an *upstream interceptor*: silently rewrite the prompt
before the model ever sees the raw version. This is architecturally impossible
with Skills, and understanding why is the interesting part:

- A Skill is a **conditionally-loaded prompt module**, not a pre-processing
  hook. It activates *during* the model's processing of a message, not before
  it. By the time the skill is consulted, the raw prompt is already in context.
- The resolution was to make the rewrite a **visible, approval-gated
  checkpoint** within the conversation rather than a hidden substitution.
  Functionally this preserves the goal (a better-specified prompt gets
  answered) while being transparent and giving the user an edit point.

This is a small instance of a general systems lesson: when a hidden-mutation
design is infeasible, an explicit checkpoint is often a *better* design — it
surfaces the transformation for inspection instead of obscuring it.

## Files

- `SKILL.md` — the skill definition (YAML frontmatter + instructions).
- `prompt-rewrite.skill` — packaged, installable bundle.

## Installation

In the Claude app: Settings → Capabilities → Skills → upload
`prompt-rewrite.skill`.

## Status

Working draft. Triggering on the `#rewrite` token is reliable but
probabilistic (Skills are consulted at the model's discretion), which is a
known property of the Skills mechanism rather than a bug in this skill.
