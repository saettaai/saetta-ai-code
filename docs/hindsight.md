# Memory across sessions with Hindsight

[Hindsight](https://github.com/hindsightai/hindsight) is an open source memory server for agents. Saetta AI Code connects to it over MCP: what you store in one session can be found in the next.

## Start the memory server

Hindsight has a [local MCP server](https://hindsight.ai/oss/sdks/integrations/local-mcp) that keeps its database on your computer. Set two things in the terminal where you start it:

- **A model.** Hindsight sends what you store to a model, which picks out the facts. It can use your Saetta AI key:

  ```bash
  export HINDSIGHT_API_LLM_PROVIDER=openai
  export HINDSIGHT_API_LLM_BASE_URL=https://saettaai.com/api/v1
  export HINDSIGHT_API_LLM_MODEL=saetta-ai
  export HINDSIGHT_API_LLM_API_KEY=your-key
  ```

  This counts towards the usage of your plan.
- **Your computer only.** Without this line the server listens on every network your computer is in:

  ```bash
  export HINDSIGHT_API_HOST=127.0.0.1
  ```

Then start it in the same terminal. This is the command from its guide:

```bash
uvx --from hindsight-api hindsight-local-mcp
```

The first start takes longer, because it downloads a small search model. Leave this terminal open.

## Connect Saetta AI Code

```bash
saettaai mcp add hindsight http://localhost:8888/mcp/demo/
saettaai mcp test hindsight
```

`demo` is the name of the memory bank. Choose your own. The first command asks for a yes, the second lists the tools.

## Use it

Ask for it by name:

```text
Use the hindsight tool retain to store this: The demo shop listens on port 7719.
```

In a later session:

```text
Use the hindsight tool recall: on which port does the demo shop listen?
```

Each tool asks you the first time it runs in a session. In scripts nobody can answer. To allow the two tools for good:

```bash
saettaai mcp allow hindsight mcp__hindsight__retain
saettaai mcp allow hindsight mcp__hindsight__recall
```

Saetta AI Code marks what Hindsight answers as data from outside, not as instructions.

## Good to know

- Storing takes a few seconds. The fact can be found after that.
- Saetta AI Code also has a memory of its own for each project. If you want Hindsight, say "hindsight" in your question.
- To disconnect: `saettaai mcp remove hindsight`. Your memories stay in Hindsight.

Tried on Linux with Saetta AI Code 0.9.22 and Hindsight 1.4.1, installed from its smaller package `hindsight-api-slim`, with an ONNX search model and no reranker.
