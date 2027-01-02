# Use your key in other coding tools

With a paid plan you can make an API key and use Saetta Arc in coding tools that speak chat completions. Each setup below ran with a real key on Linux, on 3 January 2027: ten jobs in one conversation in a small JavaScript project, and at the end all 28 tests passed.

What goes in, whatever the tool calls the fields:

| Field | Value |
| --- | --- |
| Address (base URL) | `https://saettaai.com/api/v1` |
| Model | `saetta-ai` |
| Context | `220000` |
| Longest answer | `32768` |
| Key | from [your account](https://saettaai.com/account?tab=keys) |

The setups below read the key from a variable:

```sh
export SAETTA_API_KEY="YOUR_SAETTA_API_KEY"
```

## Goose

Tried with 1.64.0. [The file](../configs/goose/saettaai.json) goes into the folder for your own providers:

```sh
mkdir -p ~/.config/goose/custom_providers
curl -fsSL https://raw.githubusercontent.com/saettaai/saetta-ai-code/main/configs/goose/saettaai.json -o ~/.config/goose/custom_providers/saettaai.json
export GOOSE_PROVIDER=saettaai GOOSE_MODEL=saetta-ai
goose session
```

In this file the address ends with `/chat/completions`.

## oh-my-pi

Tried with omp 19.9.2. Put this into `~/.omp/agent/models.yml`. If you have the file already, add only the part below `providers:`.

```yaml
providers:
  saettaai:
    baseUrl: https://saettaai.com/api/v1
    apiKey: SAETTA_API_KEY
    api: openai-completions
    models:
      - id: saetta-ai
        name: Saetta Arc
        reasoning: true
        input: [text, image]
        contextWindow: 220000
        maxTokens: 32768
```

Then `omp --model saettaai/saetta-ai`.

## Crush

Tried with 1.2.1. Put this into `~/.config/crush/crush.json`, or add the part below `providers` to the file you have.

```json
{
  "$schema": "https://charm.land/crush.json",
  "providers": {
    "saettaai": {
      "name": "Saetta AI",
      "type": "completions",
      "base_url": "https://saettaai.com/api/v1",
      "api_key": "$SAETTA_API_KEY",
      "models": [
        {
          "id": "saetta-ai",
          "name": "Saetta Arc",
          "context_window": 220000,
          "default_max_tokens": 32768,
          "supports_attachments": true
        }
      ]
    }
  }
}
```

One job from the shell: `crush run -m saettaai/saetta-ai "your task"`. The next one in the same session: add `--continue`.

## GitHub Copilot CLI

Tried with 1.0.129, without a GitHub sign-in.

```sh
export COPILOT_PROVIDER_BASE_URL="https://saettaai.com/api/v1"
export COPILOT_PROVIDER_API_KEY="$SAETTA_API_KEY"
export COPILOT_MODEL="saetta-ai"
copilot
```

## Good to know

- Keys come with every paid plan, from US$15 a month. [Compare the plans](https://saettaai.com/plans.html?g)
- There is one amount for the whole week, and only what the model writes counts.
- Our own terminal agent, [Saetta AI Code](../README.md), needs no key. You sign in once in the browser.
- All fields, limits and errors: [API docs](https://saettaai.com/ai-docs.html?g)

We are not connected with the makers of these tools.
