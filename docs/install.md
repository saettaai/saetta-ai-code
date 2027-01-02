# Install, update and remove Saetta AI Code

## What you need

| System | Tried on |
| --- | --- |
| Mac | macOS 12 or newer, Apple chip. Nobody has tried it on an Intel chip yet. |
| Linux | A usual 64-bit system |
| Windows | Windows 11 with an Intel or AMD chip. Nobody has tried Windows 10 or Arm yet. |

If you run it on one of the systems that nobody has tried, please [tell us how it goes](https://github.com/saettaai/saetta-ai-code/issues).

You also need a Saetta AI account with a paid plan. [Compare the plans](https://saettaai.com/plans.html?g).

## Mac and Linux

```sh
curl -fsSL https://saettaai.com/code/install.sh | bash
```

The program goes to `~/.local/bin/saettaai`. You can [read the script](https://saettaai.com/code/install.sh) first. It checks the download against our [checksums](https://saettaai.com/code/SHA256SUMS).

No `curl`? Use this:

```sh
wget -qO- https://saettaai.com/code/install.sh | bash
```

## Windows

In PowerShell:

```powershell
irm https://saettaai.com/code/install.ps1 | iex
```

The program goes to `%LOCALAPPDATA%\Programs\SaettaAI`. We recommend [Git for Windows](https://git-scm.com/download/win) with it. Without it, commands run in PowerShell and nearly every one asks you first.

If you download the file by hand, Windows may ask before the first start: choose **More info**, then **Run anyway**.

## Sign in

Start `saettaai` in a project and press Enter. Your browser opens: check that it shows the same code as your terminal and press Connect.

- No browser on this computer? Open the address on any other device and type the code.
- On a server or in a pipeline: `saettaai login --paste` takes an API key from your account page.

## Update

It looks for a newer version when you start a session, checks the signature and puts it in place for the next start.

```sh
saettaai update                        # get the newest version now
saettaai update --back                 # back to the version before
saettaai config set updates notify     # only tell me
saettaai config set updates off        # do not ask at all
```

`/changelog` in a session shows what is new.

Did you install it when it was called Saetta Code? Type `saetta update`, then `saetta`.

## Remove it

```sh
saettaai uninstall --dry-run     # shows what would go
saettaai uninstall
```

This removes the program, its settings, its conversations and your key. Your projects stay as they are.

## If something is wrong

- **`command not found: saettaai`**: open a new terminal window. If it is still not found, add `export PATH="$HOME/.local/bin:$PATH"` to the start file of your shell.
- **The browser does not open**: open the address on the screen yourself, on any device, and type the code.
- **The Mac Keychain is locked**, for example over ssh: `security unlock-keychain`.
- **Anything else**: `saettaai doctor` checks each part and says what to do.
