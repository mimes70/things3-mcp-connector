---
name: verify
description: Run targeted local verification for things3-mcp-connector changes before committing.
---

# Verify things3-mcp-connector

Run targeted checks for what changed before committing or handing off.

## Steps

1. Run the project checks:
   ```bash
   npm test
npx wrangler deploy --dry-run
   ```
2. If the companion app UI changed, run `npm run build:app` and verify the output.
3. Report the exact commands run, exit codes, and observed output.
