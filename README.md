# Ultimate Debugger — Claude Code Skill

A [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills) that guides a structured `predictions → investigation → root cause → fix` flow for debugging runtime errors, stack traces, and crashes.

Adapted from the [NeuraCerebra-AI Ultimate Debugging Prompt for Claude 3](https://github.com/NeuraCerebra-AI/Ultimate-Debugger-Prompt-for-Claude-3) — converted into Claude Code skill format so it auto-loads when you share an error with Claude Code.

## Install

Drop the whole folder into your personal skills directory:

```bash
git clone https://github.com/eamonsullivan85/claude-skill-ultimate-debugger.git ~/.claude/skills/ultimate-debugger
```

Or scope it to a single project:

```bash
git clone https://github.com/eamonsullivan85/claude-skill-ultimate-debugger.git .claude/skills/ultimate-debugger
```

Restart Claude Code (or run `/context`) and the skill will be picked up automatically.

## Usage

Once installed, it auto-triggers when you say things like:

- "Getting this error: `TypeError: ...`"
- "Why is my script crashing?"
- "Help me debug this traceback"
- "This test is failing, can you figure out why?"
- "My build is broken"

Or invoke it explicitly with `/ultimate-debugger`.

Claude will emit six named sections — `<predictions>`, `<scratchpad>`, `<problematic_code>`, `<step_by_step_reasoning>`, `<explanation>`, `<debug_instructions>` — instead of jumping to a guess.

## Files

- [`SKILL.md`](SKILL.md) — skill definition and methodology (the thing Claude actually reads)
- [`prompt.txt`](prompt.txt) — original NeuraCerebra-AI prompt, preserved verbatim
- [`example.md`](example.md) — worked example output (Flask async streaming bug)

## Credits

Original prompt: [NeuraCerebra-AI / Ultimate-Debugging-Prompt-for-Claude-3](https://github.com/NeuraCerebra-AI/Ultimate-Debugger-Prompt-for-Claude-3)
