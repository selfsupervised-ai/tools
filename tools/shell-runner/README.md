# Shell Runner

Execute shell commands and return stdout/stderr output.

## Usage

Provide a shell command to execute, with optional working directory and timeout.

## Input Schema

- `command` (required) — The shell command to execute
- `cwd` — Working directory (optional)
- `timeout` — Timeout in seconds (default: 30)
