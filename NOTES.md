# Notes

## What I put in CLAUDE.md, and what I left out

I included a one-line description, the commands used most often (including how to run a single test), four conventions, and a short architecture section. The conventions are the places where Claude could reasonably guess wrong, such as using ES modules instead of CommonJS, or Jest instead of `node:test`. The architecture notes cover things that are easy to miss, such as why `server.js` only listens when run directly, and that tests in the same file share the store's data.

I left out a full file listing, a list of endpoints, and general advice like "write clean code", because Claude can see those in the code or doesn't need them. I also left out the course instructions, since they are a one-off task, and anything secret.

## Which permission rules I added, and why

- **Allow:** `npm test` and `npm run lint`. They are safe and run often, so a prompt each time would only slow things down.
- **Ask:** `git push`, because it changes the shared repository and I want to confirm it each time.
- **Deny:** reading `.env`, and force-pushing with `--force` or `-f`.

The command rules are listed for both Bash and PowerShell, because Claude Code can use either on Windows.

Without the deny rules, Claude could read real secrets from `.env` into a conversation, or a force-push could overwrite commits on the remote. The force-push rule only matches when the flag comes straight after `git push`. A command like `git push origin main --force` is caught by the ask rule instead, so I still need to read push prompts carefully.

## Verification

TODO: run these in a fresh session, then replace this section with what you saw.

- `claude --version`:
- `/memory` shows `CLAUDE.md` loaded:
- `/permissions` shows the allow, ask and deny rules:
- Asked "How do I run the tests here?" and Claude answered from `CLAUDE.md`:
