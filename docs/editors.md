# Saetta AI Code in your editor

Install `saettaai` first: [Mac, Linux and Windows](install.md).

## VS Code

Get [Saetta AI Code from the Marketplace](https://marketplace.visualstudio.com/items?itemName=saettaai.saetta-ai-code), or search for "Saetta AI Code" in the Extensions view. It opens beside your file, and you can ask about the lines you have selected.

On a Mac or on Linux you can also type `/vscode` in a session in the editor's own terminal. That adds the Saetta AI button without the Marketplace.

| Keys | Mac | Windows and Linux |
| --- | --- | --- |
| Open it | Cmd+Shift+' | Ctrl+Shift+' |
| Ask about the marked lines | Cmd+Option+' | Ctrl+Alt+' |

- **Another editor built on VS Code:** type `saettaai vscode` in its terminal, on a Mac or on Linux.
- **A remote project:** install the extension and the program on the computer where the project is.

## Zed

Saetta AI Code works in Zed's agent panel over the [Agent Client Protocol](https://agentclientprotocol.com). Open your settings as JSON and add:

```json
{
  "agent_servers": {
    "Saetta AI Code": { "type": "custom", "command": "saettaai", "args": ["acp"] }
  }
}
```

If you already have `agent_servers`, keep its other entries. If Zed cannot find the program, use its full path for `command`.

Open the agent panel, press **+**, choose **Saetta AI Code**, then **Sign in with Saetta AI**. Modes, effort and permissions work as in the terminal.

To carry on in a terminal, choose **Archive Thread** in Zed and run `saettaai --resume` in the project folder.

To bring a conversation from the terminal into Zed, leave it in the terminal and choose **Import Threads** in Zed's list of threads.

## Other editors

- An editor that speaks the Agent Client Protocol: the command is `saettaai acp`.
- Any editor with a terminal: type `saettaai` there.

## Using our model in another tool

The Saetta AI API speaks the usual chat completions form, so it works in many other coding tools. [Supported tools and their settings](https://saettaai.com/docs.html?g).
