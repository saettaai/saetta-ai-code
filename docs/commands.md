# Commands

Type `/` in a session for the whole list, and `?` in an empty input for the shortcuts.

## In a session

| Command | What it does |
| --- | --- |
| `/init` | writes a first `SAETTA.md` with what it should know about your project |
| `/diff` | the files that the last task changed, with their diffs |
| `/undo` | takes back what the last task changed in your files |
| `/rewind` | goes back to an earlier message, with the files as they were |
| `/review` | looks for mistakes in your changes, or in your branch against the main one |
| `/security-review` | the same, for what an attacker could use |
| `/mode` | Ask, Auto edit, Plan or Bypass. Shift+Tab switches too. |
| `/effort` | Quick, Normal, High or Ultra |
| `/agents` | agents that read the project side by side |
| `/mcp` | your MCP servers |
| `/preview` | shows a page it made in your browser and loads it anew when it changes |
| `/phone` | a code to scan: watch and answer from your phone |
| `/remote` | shows this session on the devices you have linked |
| `/bring` | carries on with a conversation from another coding tool |
| `/compact` | shortens a long conversation |
| `/resume` | earlier conversations of this project |
| `/btw` | a question beside the task, also while it works |
| `/usage` | your plan and how much of the week is used |
| `/settings` | common settings |
| `/help` | everything else |

## Keys

- **Esc** stops the work. What it wrote so far stays.
- **Shift+Tab** switches the mode.
- **@** opens a list of your files. `@shot.png` shows it a picture.
- **!** runs a command yourself: `! npm test`.
- **#** keeps a note for yourself: `# prefer small changes`.
- **Alt+Enter**, or `\` and Enter, starts a new line.
- **Ctrl+O** shows all details of the last steps.
- **Ctrl+R** looks through your earlier tasks.

Write while it works: your message reaches it at the next step.

## How hard it thinks

- **Quick** skips the thinking step. For small things.
- **Normal** is good for most work.
- **High** is for hard bugs and bigger changes.
- **Ultra** thinks longest and uses more of your weekly amount. For big jobs across many files.

## Your project's own instructions

Saetta AI Code reads `SAETTA.md` in your project. Where there is none, it reads `AGENTS.md`, so a project that is set up for other coding agents needs nothing new.

## Your own commands

Put a text file in `~/.saetta/commands/`, or in `.saetta/commands/` to share it with the project. The file `fix-tests.md` becomes `/fix-tests`:

```markdown
---
description: Check the tests
words: part of the project
---
Find out why the tests for $WORDS fail.
```

Then type `/fix-tests cart`.

## Agents

```text
Use three agents to trace the checkout, its tests and its error messages.
@explore Where do we save a draft and what reads it back?
@review Check the changes since the last commit.
@security Check how we handle the uploaded files.
```

Agents only read. They report back, and Saetta makes the changes. Your own go in `.saetta/agents/NAME.md`.

## More tools over MCP

```sh
saettaai mcp add notes https://example.org/mcp
saettaai mcp add files -- my-server --folder docs
saettaai mcp login notes
```

If the service needs a key, `--token-env NOTES_TOKEN` takes it from your environment. Each tool asks the first time you use it.

An example with every step: [memory across sessions with Hindsight](hindsight.md).
