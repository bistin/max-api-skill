# max-api-skill

A Claude Code skill for the [MAX Exchange](https://max.maicoin.com/) (MaiCoin)
REST API.

> **Disclaimer.** This is an unofficial, community-maintained project. It is
> not affiliated with, endorsed by, or supported by MaiCoin or MAX Exchange.
> Use at your own risk.

---

## What's in here

| Path | What it is |
|------|------------|
| `skills/max-api/` | The skill: 6 markdown files documenting the MAX V3 REST API with type definitions, enum values, JSON examples, and verified edge cases |
| `skills/max-api/evals/` | 3 grading prompts used to benchmark the skill via `skill-creator` |
| `.claude-plugin/` | Marketplace + plugin manifests so the skill installs via `/plugin marketplace add` |
| `LICENSE` | Apache-2.0 |

---

## Install

The skill teaches Claude (and other agents) how to call the MAX V3 REST API
correctly, including authentication signing and several quirks the official
docs don't mention.

### Claude Code (official plugin marketplace)

```bash
/plugin marketplace add bistin/max-api-skill
/plugin install max-api@bistin-plugins
```

### Universal installers (Cursor, Windsurf, Copilot, Codex, etc.)

```bash
npx skills add bistin/max-api-skill          # skills.sh
npx skillkit install bistin/max-api-skill    # skillkit
npx openskills install bistin/max-api-skill  # openskills
```

### Manual install

Copy the skill directory to your global Claude config:

```bash
mkdir -p ~/.claude/skills
cp -r skills/max-api ~/.claude/skills/
```

Or clone this repo and run Claude Code from inside it — the skill is
auto-discovered from `skills/max-api/` via the plugin manifest.

### What the skill covers

- Authentication: HMAC-SHA256 signing with the `X-MAX-PAYLOAD` /
  `X-MAX-SIGNATURE` headers — including the nonce requirement and the
  `path`-must-match-request rule (key sorting is optional, SDK-parity only)
- Public endpoints: markets, tickers, depth, k-lines, public trades,
  timestamp
- Private endpoints: account info, balances, orders (open/closed/history),
  trades, deposits, withdrawals, rewards, internal transfers, converts
- M-Wallet endpoints: debts, repayments, liquidations, interests, transfers
- Documented edge cases: negative precision currencies (SHIB), `order=asc`
  cursor requirement, millisecond timestamp validation, `/deposits`
  ignoring asc order, and more

---

## Background

This repo started as an experiment: could a single skill file teach Claude
enough to build a working MAX Exchange client in any language? The skill
was iteratively validated by implementing the same trade-history script in
Python, Go, Bash, C++, Java, and C# — and refined whenever an
implementation hit a wall on an undocumented edge case.

The resulting skill captures several quirks the official docs don't mention:

- `order=asc` returns an empty array on every paginated list endpoint
  unless a cursor (`from_id` or `timestamp`) is also provided
- The `timestamp` parameter must be a positive value in **milliseconds**;
  second-precision values are rejected with error `1001`
- `/deposits` ignores `order=asc` and always returns descending order
- The `RewardType` enum includes `savings_interest` (閒置資產收益), absent
  from the public API reference

---

## Contributing

Issues and PRs welcome. Particularly useful contributions:

- Additional verified edge cases for the skill
- New grading prompts in `evals/evals.json`
- Client libraries built on the skill

When reporting an API quirk, please include the minimal reproducer (which
endpoint, which params, which response) so the skill entry can be precise.

---

## License

Apache License 2.0 — see [LICENSE](LICENSE).
