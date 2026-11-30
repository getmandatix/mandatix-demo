# mandatix-demo

A live example of [Mandatix](https://github.com/getmandatix/mandatix) catching a risky
MCP config change in a pull request.

- `main` has two pinned, approved MCP servers and a small policy in `.mcp-guard.yml`.
- The open pull request adds a shell server, unpins a package, and points a tool at a
  plain-http endpoint. Mandatix fails the check and redacts the fake secrets in the log.

All tokens and keys in this repo are fake.

To try it on your own repo, copy [`.github/workflows/mcp-guard.yml`](.github/workflows/mcp-guard.yml).
