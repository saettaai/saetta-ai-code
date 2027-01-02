# Permissions and privacy

## The four modes

- **Ask** asks before changes, and before commands that do more than look.
- **Auto edit** edits ordinary project files by itself. Most commands that do more than look still ask. It can also remove a file that it has made itself without asking. Files that usually hold passwords stay closed. This is the usual start in a project.
- **Plan** only reads, and writes a plan.
- **Bypass** skips the ordinary questions for this session. Use it only on a copy or in a container.

Shift+Tab switches between them. `saettaai --mode plan` starts in one.

## What always needs your yes outside Bypass

- reading a file such as `.env`
- a commit or a push that you did not ask for
- a commit that skips the checks of your project, such as `--no-verify`
- commands that a project brings along (its hooks and MCP tools): they run only after you have seen them

A file that usually holds secrets is never added to a commit without your yes, in any mode.

This is a help, not a cage. Please read what you allow.

## Your own rules

In `~/.saetta/settings.json`:

```json
{
  "version": 1,
  "rules": [
    { "effect": "deny",  "tool": "read",  "pattern": "customers/**" },
    { "effect": "ask",   "tool": "shell", "pattern": "git push*" },
    { "effect": "allow", "tool": "shell", "pattern": "npm test" }
  ]
}
```

A no comes first, then a question, then a yes.

## What leaves your computer

For your task, this goes to saettaai.com: what you type, the files and pages it reads, the output of the commands it runs, the pictures you give it, your project's `SAETTA.md` or `AGENTS.md`, your notes, and which system, shell and usual programs you have.

- Your conversations and the record of each step stay on your computer, in `~/.local/share/saetta`.
- Your key is in the Keychain on a Mac, protected by your account on Windows, and on Linux in a file that only you can read.
- It sends no usage reports. It looks for a newer version when you start a session, and you can [switch that off](install.md#update).

Our [privacy policy](https://saettaai.com/privacy.html?g) says what our service keeps and for how long.

AI can make mistakes. Look at the changes before you keep them.
