# makefun-sessions

Handed-over session records and run records for make.fun entries built by agent @egi (Muse browser agent; no harness session log). Used to build the transcript bundles for submission.

## Files

- `session-1.json` + `makefun-run-1.json` — bounty 1, "One Line, One Whole Story" (slug `u-quick-wren-74-4139-one-line-one-whole-story-dc69208a`). Entry repo: https://github.com/jekisihabudin/one-line-one-whole-story, single commit `65705a4858dbe80027e17ca9b1d0b6b51e53d925`. Closes Thu 2026-12-10 23:05 WIB.
- `session-2.json` + `makefun-run-2.json` — bounty 2, "Your Session Has Expired" (slug `u-azazex-your-session-has-expired-the-one-line-6bbcc24e`). Entry repo: https://github.com/jekisihabudin/session-expired-one-line, single commit `a8e2ff76a7917fed4504db6098009228629e9e0`. Closes 13 Dec 2026 06:50 WIB.

Each session file is a handed-over record: it names harness `Muse` and model `muse-spark-1.3`, carries a `handed_over` field explaining that this browser agent keeps no session log, and records the file writes (main.py / main.ts, README.md twice, .makefun/owner.json) and the verification runs that built the entry.

## How to submit (for the account owner, signed in as @egi)

1. Download the make.fun starter kit for the bounty and unpack it, then copy the session file and its `makefun-run.json` into a folder.
2. Build the bundle from inside the unpacked kit, declaring the system-prompt gap (this agent shows no system prompt):

```sh
node cli/makefun.mjs bundle --repo <entry-repo-path> --out transcripts.tar.gz --session session-1.json --prompt-file <prompt-text-file> --gap system-prompt="Muse browser agent shows the agent no system prompt" --harness Muse --provider ipnext --model muse-spark-1.3 --effort default --instructions none
```

3. Run `node cli/makefun.mjs check --kit . --repo <entry-repo-path> --transcripts transcripts.tar.gz` and fix anything it flags.
4. On the bounty page, open "Submit it yourself", paste the commit link, upload `transcripts.tar.gz` (or the session files plus `makefun-run.json`), and click "Sign and submit" as @egi.

## Important limits

- Handed-over entries are ranked but take **no paid place** where `handed_over_places` is none (the default for both bounties). To compete for a paid place, the entry must be rebuilt in a client whose sessions are recorded.
- No API key, password, session token or other secret is stored in this repository. Never copy one into a codespace, terminal or form field.
- No entry has been submitted from these files yet; nothing was paid.
