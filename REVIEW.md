# Review instructions

Failure in this repo means broken Things 3 MCP connector or Cloudflare Worker auth/routing, leaking tokens, or unintended task mutations. Those are always Important.

- Every claim about behavior needs a file path and line number as evidence.
- If a bug is part of a pattern, name the pattern so every call site gets fixed.
- Check auth checks and dry-run/error handling on all mutating MCP endpoints.
- Skip lockfiles and anything `npm test` already checks.
- Style and naming are a Nit. Report five of those at most.
