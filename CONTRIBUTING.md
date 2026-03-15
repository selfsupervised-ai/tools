# Contributing

Thanks for contributing to the Custom Tool Registry!

## Adding a New Tool

1. **Fork and clone** this repository
2. **Add your tool entry** to `registry.json` with all required fields:
   - `name` — Human-readable name
   - `slug` — URL-safe identifier (lowercase, hyphens)
   - `description` — What the tool does
   - `author` — Your name or organization
   - `tags` — Relevant keywords
   - `handlerType` — One of `http`, `shell`, `python`, or `file_read`
   - `definition` — Tool definition with `inputSchema`
   - `handlerConfig` — Handler-specific configuration
3. **Create a README** at `tools/<slug>/README.md` with:
   - What the tool does
   - Example usage
   - Prerequisites
4. **Open a pull request** with a clear description

## Guidelines

- Only submit tools you have tested and verified working
- Include clear input schemas with descriptions
- Document any prerequisites or dependencies
- Use template variables (`{{var}}`) in handler configs to reference input parameters
