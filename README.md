# claude-skills

Personal skills for Claude Code.

| Skill | What it does |
| --- | --- |
| `/critic` | One hostile review of the latest work by a council of seven reviewers. `/critic on` and `/critic off` switch the automatic review for that session. |
| `/loop-critic [goal]` | Turns the goal into 3 to 8 checks, then runs rounds of check, council, verify and fix. At most 5 rounds. |

Both skills call `hooks/skeptic.py`. Each reviewer works alone, a clerk groups repeated points, then all vote on every point without names. Claude has the last word, with the real files.

**Session text and the files you pass go to three outside services: QDivZero, OpenAI and Mistral.** The script hides keys, tokens and mail addresses first; other text goes as it is.

## Install

```bash
mkdir -p ~/.claude/skills ~/.claude/hooks
cp -r skills/critic skills/loop-critic ~/.claude/skills/
cp hooks/skeptic.py ~/.claude/hooks/
```

It needs Linux and Python 3.10 or later, with no packages, and:

- `QDIV_key` in the environment, for DeepSeek and the Qwen models on QDivZero
- `codex`, logged in with ChatGPT, for Astra
- `vibe`, logged in, for Mistral

A reviewer that is missing is left out and named in the result.

## Automatic review (optional)

`/critic on` only works with these hooks in `~/.claude/settings.json`. They do nothing in a session until it is switched on.

```json
{
  "hooks": {
    "Stop": [
      { "hooks": [{ "type": "command", "command": "python3 -I ~/.claude/hooks/skeptic.py", "timeout": 200 }] }
    ],
    "UserPromptSubmit": [
      { "hooks": [{ "type": "command", "command": "python3 -I ~/.claude/hooks/skeptic.py", "timeout": 200 }] }
    ]
  }
}
```

The models, seats and time limits are at the top of the script.
