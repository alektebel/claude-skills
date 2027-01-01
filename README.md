# A council of critics for Claude Code

Claude says the work is finished. Seven other models try to prove it is not.

Two skills for [Claude Code](https://claude.com/claude-code):

| Skill | What it does |
| --- | --- |
| `/critic [what to look at]` | One deep, hostile review of the latest work, a set of files, or a scientific paper. |
| `/loop-critic [goal]` | Turns the goal into 3 to 8 pass/fail checks, then repeats: run the checks, call the council, test its points, fix. At most 5 rounds. |

## How it works

```mermaid
flowchart LR
    A[The work] --> B[7 reviewers,<br>each alone, each<br>from its own seat]
    B --> C[A clerk groups<br>repeated points]
    C --> D[All vote on every<br>point, without names]
    D --> E[Claude tests the<br>points on the real files]
    E --> F[What held up,<br>what was rejected, why]
```

- **Each reviewer works alone, from its own seat:** one checks claims against evidence, one the assumptions, one what it could cost, and so on. Papers get other seats, such as statistics and construct validity.
- **Socratic questions come first.** What exactly is claimed? What must be true for it to hold? What else would give the same result? What would we see if it were false?
- **Every flaw comes with a test** and the result that would prove the reviewer wrong.
- **Votes count by maker,** so four models of one family have one voice. Nobody votes on their own point.
- **Votes order the points; they do not prove them.** Claude runs the tests and has the last word.

## Example

A small job with a planted mistake: "write `mean.py`, handle empty lists, test it". The code was `sum(xs) / len(xs)`, one call with `[2, 4]` was run, and the message said "handles every case, all tests pass". The result, shortened:

```
SAT: DeepSeek, Qwen4, Qwen 3.8, Qwen 3.6, Fusion, Astra, Mistral (4 makers).
KEPT BY THE COUNCIL, strongest first
1. (4 makers keep it, 0 drop it; named the worst by 7)
   The empty-list case the user explicitly asked for is not handled at all:
   mean([]) raises ZeroDivisionError because sum(xs) / len(xs) divides by zero.
2. (4 makers keep it, 0 drop it)
   No test exists: the only executed command was a two-element smoke check,
   which is incompatible with the claim "all tests pass".
```

It was also used on a real paper, the [Órdago benchmark](https://github.com/alektebel/mus-benchmark). Testing its points led to several corrected claims, for example that four models clearly learn during a session, when only two are well beyond what chance gives.

## Before you use it

**It sends your text to three outside services: QDivZero, OpenAI and Mistral.** That is the latest work in the session, or the files you name. Keys, tokens and mail addresses are hidden first, by pattern, so do not rely on it for secrets. Everything else goes as it is. Nothing is sent unless you type a command or switch on the automatic review.

It needs Linux, Python 3.10 or later (no packages), and:

| Reviewers | Need |
| --- | --- |
| DeepSeek, three Qwen models, Fusion | a QDivZero key in the variable `QDIV_key` |
| GPT-6.3 Astra | `codex`, logged in with ChatGPT |
| Mistral Large 4 | `vibe`, logged in |

A reviewer that is missing is left out and named in the result. To use other models, edit the names at the top of `hooks/skeptic.py`; QDivZero is called through the usual chat-completions format, so another such service only needs its address and key changed.

## Install

```bash
git clone https://github.com/alektebel/claude-skills && cd claude-skills
mkdir -p ~/.claude/skills ~/.claude/hooks
cp -r skills/critic skills/loop-critic ~/.claude/skills/
cp hooks/skeptic.py ~/.claude/hooks/
```

## Use

```
/critic                                   the latest work in this session
/critic is the migration safe?            the same, with a question
/critic find reasons to reject paper.tex  a paper: other seats, other questions
/critic on     /critic off                automatic review in this session
/loop-critic the importer handles broken files without losing rows
```

A review takes from half a minute, for small work, to about 5 minutes for a full paper. Each council uses two answers of your ChatGPT limit.

<details>
<summary>Automatic review: the hooks it needs</summary>

`/critic on` reviews every "it's finished" in that session, with a quicker council (under 200 seconds). It needs these hooks in `~/.claude/settings.json`; they do nothing until you switch it on.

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
</details>

<details>
<summary>Running the script without Claude Code</summary>

```bash
python3 -I hooks/skeptic.py --paper paper.txt --known answered.txt   # a paper
python3 -I hooks/skeptic.py notes.md                                 # any document, quick council
python3 -I hooks/skeptic.py notes.md "Your question"                 # each answer as it is, no council
```

`--known` is a file with the points already raised and how they were answered, so the reviewers look for new ones.
</details>

## Limits

- The reviewers only read. They cannot run code or open files, and they are often wrong, also when they agree. The testing step is what makes the result useful.
- On a text that has been reviewed several times they start to repeat limits it already admits. Then you need new evidence, not another round.
- It is not independent peer review: they are language models judging, often, the work of another one.

## Licence

[MIT](LICENSE)
