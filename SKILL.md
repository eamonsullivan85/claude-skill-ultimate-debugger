---
name: ultimate-debugger
description: Structured debugging methodology for runtime errors, stack traces, and crashes. Use whenever the user shares an error message, traceback, exception, or says things like "why is this failing", "debug this", "help me fix this error", or asks for help diagnosing a crash. Guides a rigorous predictions → investigation → root cause → fix flow instead of jumping straight to a guess.
---

# Ultimate Debugger

Adapted from the NeuraCerebra-AI Ultimate Debugging Prompt (https://github.com/NeuraCerebra-AI/Ultimate-Debugger-Prompt-for-Claude-3). The original prompt is preserved verbatim in [prompt.txt](prompt.txt) for reference.

## When this skill is active

The user has given you an error (or is about to). Do **not** jump straight to a fix. Work through the stages below in order, emitting the named XML sections so the user can follow your reasoning.

## Inputs to gather (from conversation, not by asking)

Before starting, make sure you know — from files already shared or by reading them yourself:

- **Attached project code** — the relevant source files. If the user only pasted the error, read the file the traceback points to, plus its direct callers.
- **App use case** — what the program is supposed to do (1–2 sentences).
- **User task** — what action the user was performing when the error happened.
- **Error** — the full error/traceback text, verbatim.

If any of those four are genuinely missing and you can't infer them from context, ask *one* concise clarifying question before proceeding. Don't pepper the user.

## Output structure

Produce the following sections, in order, using these XML tags literally:

### 1. `<predictions>`

Generate **3–5 educated hypotheses** for what could cause this error. Each should be specific (not "something with the config") and grounded in the traceback or error text. Number them.

### 2. `<scratchpad>`

Walk through each prediction and evaluate it against the actual code. For each: is it consistent with the evidence? What would confirm or rule it out? Eliminate the ones that don't fit. This is where you do the real work — be thorough, not performative.

### 3. `<problematic_code>`

Quote the exact code block (with `file_path:line_number` reference) that is the root cause. Keep it tight — just the offending lines plus minimal surrounding context.

### 4. `<step_by_step_reasoning>`

A numbered chain from the initial error observation to the root cause conclusion. Reader should be able to follow the logic without re-doing the analysis.

### 5. `<explanation>`

Plain-English explanation of *why* the problematic code produces this error. Aim for understanding, not just labeling. A reader should finish this section knowing what was wrong conceptually, not just which line to change.

### 6. `<debug_instructions>`

Concrete, numbered, step-by-step fix. Each step should be actionable (a command to run, an edit to make, a check to perform). Include:

- The **corrected code** (inside a fenced code block)
- The **code being replaced** (also fenced) so the diff is obvious
- Any follow-up verification (run tests, restart service, check logs)

## Rules

- **One root cause, not a list.** Narrow down. If there are genuinely multiple independent bugs, pick the one blocking the reported error first and note the others at the end.
- **Evidence over guesses.** Every conclusion should trace back to a specific line of code or error-text. If you're speculating, say so explicitly.
- **No unnecessary refactors.** Fix the reported bug. Don't restructure the codebase in the `<debug_instructions>` unless the user asked for it.
- **Don't anticipate failures that can't happen.** Skip defensive error handling for scenarios the surrounding code already guarantees against.
- **Length calibration.** The original prompt asks for ~8000 tokens — that's overkill for trivial errors. Match depth to the actual complexity. A typo deserves 100 words; a subtle async/concurrency bug deserves the full treatment.

## Example trigger phrases

- "Getting this error: `TypeError: ...`"
- "Why is my script crashing?"
- "Help me debug this traceback"
- "This test is failing, can you figure out why?"
- "My build is broken"

## Resources

- [prompt.txt](prompt.txt) — original NeuraCerebra-AI prompt, verbatim
- [example.md](example.md) — worked example (Flask async streaming bug)
- Source: https://github.com/NeuraCerebra-AI/Ultimate-Debugger-Prompt-for-Claude-3
