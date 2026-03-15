# Custom Tool Registry

Community-curated registry of custom tool configurations for [Cowork](https://github.com/selfsupervised-ai/agent-cowork).

## How It Works

The `registry.json` file contains ready-to-use custom tool definitions. Cowork fetches this file and displays the tools in the Tool Marketplace, enabling one-click installation.

## Adding a Tool

1. Fork this repo
2. Add your tool config to `registry.json`
3. Create a `tools/<slug>/README.md` with usage instructions
4. Open a pull request

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

## Registry Format

```json
{
  "name": "Tool Name",
  "slug": "tool-name",
  "description": "What it does",
  "author": "Your Name",
  "tags": ["tag1", "tag2"],
  "handlerType": "http",
  "definition": {
    "inputSchema": { ... }
  },
  "handlerConfig": { ... }
}
```

## Handler Types

- `http` — Make HTTP requests
- `shell` — Execute shell commands
- `python` — Run Python scripts
- `file_read` — Read file contents

## License

MIT
