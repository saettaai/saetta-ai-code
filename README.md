# Saetta AI Code

**An AI coding agent for your terminal, VS Code and Zed.** You say what you want done. It reads your project, changes the files, runs the tests and shows you every change as a diff. It runs on Mac, Linux and Windows.

[Website](https://saettaai.com/code.html?g) · [Install](docs/install.md) · [Commands](docs/commands.md) · [Editors](docs/editors.md) · [Scripts and CI](docs/scripts.md) · [Permissions and privacy](docs/permissions.md) · [Report a problem](https://github.com/saettaai/saetta-ai-code/issues)

<img src="images/terminal.png" width="620" alt="Saetta AI Code in a terminal: it reads two files, rounds a total to whole cents, adds a test, asks before it runs pytest, and both tests pass">

## Install

Mac and Linux:

```sh
curl -fsSL https://saettaai.com/code/install.sh | bash
```

Windows, in PowerShell:

```powershell
irm https://saettaai.com/code/install.ps1 | iex
```

Then start it in a project:

```sh
cd your-project
saettaai
```

Press Enter to sign in, and say what you want done:

```text
The tests in tests/test_dates.py fail. Find out why and fix it.
```

No password and no administrator needed. [More about installing, updating and removing it](docs/install.md). [What is new in each version](CHANGELOG.md).

## What it does

- **Shows every change.** `/diff` lists what the last task changed, `/undo` takes it back, `/rewind` goes back to an earlier message with the files as they were.
- **Asks first.** Four modes: Ask, Auto edit, Plan and Bypass. Shift+Tab switches. [What it asks](docs/permissions.md).
- **Knows your project.** It reads `SAETTA.md`, or the `AGENTS.md` you already have.
- **Uses your tools.** MCP servers over HTTP or as a program on your computer ([an example: memory with Hindsight](docs/hindsight.md)), your own commands, and hooks.
- **Reviews code.** `/review` looks for mistakes in your changes, `/security-review` for what an attacker could use. Both only read.
- **Thinks as hard as the job needs.** Quick, Normal, High or Ultra. On a big job, Ultra can send agents that read the project side by side.
- **Works in scripts.** `saettaai -p "fix the failing test"` does one task and stops, with exit codes and JSON for your pipeline. [Scripts and CI](docs/scripts.md).
- **Shows on your phone.** `/phone` and `/remote` let you watch a task, answer its questions and write to it from your phone. What goes through is locked between your computer and your device.
- **Takes over a job.** `saettaai bring` carries on with a conversation that another coding tool left half done.

## In your editor

<img src="images/undo.gif" width="820" alt="A change to cart.js in VS Code, made by Saetta AI Code and taken back with /undo. A small example project, played a little faster.">

- **VS Code:** [Saetta AI Code in the Marketplace](https://marketplace.visualstudio.com/items?itemName=saettaai.saetta-ai-code)
- **Zed:** works in the agent panel over the Agent Client Protocol. [The five lines for your settings](docs/editors.md#zed)
- **Any other editor:** in its terminal.
- **Another coding tool:** your key also works in Goose, oh-my-pi, Crush and GitHub Copilot CLI. [The settings for each](docs/other-tools.md)

## What it costs

Saetta AI Code is part of every paid Saetta AI plan, from Basic at US$15 a month. [Compare the plans](https://saettaai.com/plans.html?g). How it does in public coding tests is on our [results page](https://saettaai.com/results.html?g).

## About this repository

This is the guide to Saetta AI Code and the place to report problems and ask for things. The program itself is closed source, so there is no source code here. You get it from [saettaai.com](https://saettaai.com/code.html?g).

- **Something is broken or missing?** [Open an issue](https://github.com/saettaai/saetta-ai-code/issues/new/choose). Please leave out keys, passwords and private code.
- **About your account or a payment?** Write to [support@saettaai.com](mailto:support@saettaai.com).
- **A security problem?** Please [tell us by mail](SECURITY.md), not in an issue.

We are not connected with other projects that use the name Saetta.
