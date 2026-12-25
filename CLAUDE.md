# CLAUDE.md

Short on purpose: only what every session needs. **The full rules and reference are in
`AGENTS.md`. Read it before an ingest run or before changing pipeline code**, then
`docs/playbook.md`, `LOCAL.md` and `LOCAL_KNOWLEDGE.md` (gitignored, the owner's instance and
documents; they override the defaults). Don't read `LOCAL_LOG.md` unless you're investigating a
past incident.

## Always

- **The work runs through the MCP server `paperless-mcp-pro`** (`.mcp.json`). Without it, each
  tool is `python -m pipeline.cli <name>`. The order is in `docs/playbook.md`: `preflight` (or
  `stage`, `fetch`, `prepare`), read every `content.md`, split/merge, `write_classifications`,
  `plan_apply`, `apply`, then `fetch` again until 0 untouched.
- **You classify by reading the text.** Titles follow `<What> (<Who>) - DD.MM.YYYY`. Use the
  document's own date, never the scan date or an unchecked `created_guess`. Reuse existing names
  (`list_names`) before creating new ones.
- **Never lose bytes.** Originals stay in `work/` (gitignored, real personal documents). Fixed
  files become new versions. Sources are deleted only after every replacement succeeded, and
  only into Paperless's trash. **Duplicates are tagged, never deleted.**
- **Missing pages:** never fabricate, never silently drop. Tell the user exactly what is missing.
- **The token** lives in the OS keyring (`setup` tool). Never ask for it in chat, print it or
  commit it.
- **The repo is public.** Personal and instance facts go only into the gitignored `LOCAL*.md`
  files (`AGENTS.md` section 9 says which one), never into committed files or tickets.
- **Signatures** only with the document owner's standing, explicit permission.
- **Default mode is fully automatic.** Ask only when something is genuinely unclear, unless
  `LOCAL.md` says to ask before `apply`.
- **Changing code:** `python -m pytest -q tests`. After touching `client.py` or `apply`, also run
  `python -m pipeline.selftest`. New pipeline capabilities also get an MCP tool and a test in
  `tests/test_mcp_server.py`.
