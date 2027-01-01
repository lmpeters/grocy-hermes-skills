# Grocy × Hermes Agent skills

A set of [Hermes Agent](https://github.com/NousResearch/hermes-agent) skills for standing up a personal
[Grocy](https://grocy.info) food-inventory server and living in it day to day: track purchases from
receipts, log what you eat, and keep stock honest.

Nothing here assumes anything about your network, host, dietary preferences, or grocery stores — the
setup skill asks you for those facts once and records them in a config note your agent can read in
every future session.

## What's included

| Skill | Does |
|---|---|
| `grocy-setup` | Bootstrap: install Grocy (Docker), create the API key, wire Hermes to it, verify with a round-trip test, collect your household facts |
| `grocy-stock-intake` | Book purchases into stock from email order confirmations or photos of paper receipts — matching, dedupe, product creation |
| `grocy-food-diary` | Conversational meal logging: parse what you ate, decrement stock, consume recipes ingredient-by-ingredient |

Each skill directory is self-contained (`SKILL.md` plus any `references/` or `assets/` it needs).

## Requirements

- Hermes Agent installed and working
- These skills are known to work when Hermes uses **Qwen4:35B-A3B** as its model. Other models
  should work — the skills are plain procedural markdown — but this is the configuration they've
  been exercised against.
- A machine that can run Docker (any Linux box, NAS, VM, or container host). Grocy is one container
  with an embedded SQLite database — no external database needed.
- Tested against the Grocy **4.7.1** REST API. Newer Grocy versions should be compatible; if an
  endpoint behaves differently, that's a bug worth reporting (see Contributing).

## Install

1. Copy the skill directories into your Hermes skills directory:

   **Linux / macOS:**

   ```bash
   cp -r skills/* ~/.hermes/skills/
   ```

   **Windows (PowerShell):**

   ```powershell
   Copy-Item -Recurse skills\* "$env:USERPROFILE\.hermes\skills\"
   ```

   (Or into a profile's skills directory instead: `~/.hermes/profiles/<name>/skills/` on
   Linux/macOS, `%USERPROFILE%\.hermes\profiles\<name>\skills\` on Windows.)

2. Start a Hermes session and say:

   > Set up a Grocy server for me and connect it to my stock tracking.

   The `grocy-setup` skill walks the agent through the rest — it will ask where Grocy should run,
    deploy it, create the API key, verify the connection, and record your household facts.

3. Day to day, just talk to your agent:
   - "Book my groceries from this receipt" (paste text, forward the email, or send a photo)
   - "I had eggs and coffee this morning"

## Privacy notes

- Your food diary, receipts, and stock data are personal. Keep the Grocy server LAN-only unless you
  deliberately expose it (and if you do, put it behind a reverse proxy with valid TLS and auth).
- The API key lives in `${HERMES_HOME}/secrets/grocy_api_key` (mode 600 on POSIX; ACL-restricted on
  Windows). Never commit it, never paste it into chat.
- These skills instruct the agent to ask before guessing on ambiguous matches and to surface stock
  drift rather than hide it — Grocy stock should stay trustworthy.

## Contributing

PRs welcome. If you hit an API quirk not covered here (especially on a Grocy version other than
4.7.1), please open an issue or PR — the `references/grocy-api.md` file in `grocy-setup` is the
place for verified endpoint behavior.

## License

MIT — see [LICENSE](LICENSE).
