---
name: security_review
description: Review code, services, or third-party skills for security: map entry points, trust boundaries, and assets, enumerate realistic abuse paths, check secure-coding bug classes, and report severity-ranked findings with evidence and smallest fixes.
---

# Security review

Adapted 2026-12-20 after auditing OpenAI's `security-best-practices`
and `security-threat-model` skills in the deprecated `openai/skills`
catalog (each directory carries Apache-2.0 `LICENSE.txt`). This is an
original, text-only rewrite: no upstream scripts, references,
or Codex-specific tooling were copied or run. It merges the two ideas —
secure-coding review and threat modeling — into one pass, sized to the
risk instead of performed at full ceremony every time.

## When to use

- The user asks for a security review, threat model, or secure-by-default
  help.
- Before launching anything that touches the user's funds, accounts, servers,
  customer data, payments, or public endpoints (standing rule: fund safety first, audit before launch).
- When a third-party skill, plugin, MCP server, or script is proposed
  for installation: audit source, scripts, network calls, credential
  handling, and update channel before anything runs.

Do not turn every small script or page tweak into a full audit. Match
depth to blast radius: a local throwaway gets a quick scan; a public
service or anything near money gets the full pass.

## Pass 1 — map what actually exists

Ground every claim in the repo/system in front of you, not in generic
checklists. Identify, with file or config evidence:

- Entry points: HTTP routes, uploads, parsers, webhooks, bot commands,
  admin panels, scheduled jobs, CI/build steps.
- Trust boundaries: where untrusted input crosses into trusted code —
  browser→server, user→admin, public→internal network, third-party
  API→local state, prompt/tool output→agent action.
- Assets worth stealing or breaking: credentials, API keys, session
  tokens, customer records, chat history, balances, withdrawal or
  order-placement ability, server shell access, backups.
- Existing controls, as evidenced: auth checks, rate limits, input
  validation, parameterized queries, secret storage, least-privilege
  users, firewall rules, audit logs. "Probably handled by the
  framework" is an assumption; label it as one.

Separate runtime behavior from dev/test/example code so findings are
not inflated by code that never ships.

## Pass 2 — abuse paths, not vulnerability bingo

For each boundary, write the realistic abuse path in one line:
who attacks, through which entry point, to reach which asset, with
what impact. Prefer a short list of paths that could actually happen
over a long list of theoretical issues.

Calibrate the attacker to the exposure: a public unauthenticated
endpoint faces the whole internet; a LAN-only tool faces whoever is
already inside. State non-capabilities too (e.g. "attacker has no
valid account") so severity is not inflated.

Rank by likelihood × impact, adjusted for controls already present.
Typical high: pre-auth remote code execution, auth bypass, cross-user
data access, key/token theft, anything that can move money. Medium:
targeted denial of service, partial data exposure, rate-limit bypass
with real cost. Low: minor information leaks, issues needing unlikely
preconditions.

## Pass 3 — secure-coding checks that catch real bugs

While reviewing or writing code, check the classes that repeatedly
cause real incidents in typical small stacks (Python/JS web apps, bots,
small servers):

- **Injection**: SQL/NoSQL/command/template injection; user input in
  shell commands, file paths, or `eval`-like sinks.
- **AuthN/AuthZ**: every state-changing route checks identity *and*
  ownership; admin routes are not merely hidden; session cookies are
  HttpOnly/SameSite, and Secure only when actually served over TLS
  (setting Secure on plain HTTP breaks login — flag the missing TLS,
  not the cookie flag, and do not recommend HSTS casually).
- **Secrets**: keys never in frontend code, repos, logs, pages, or
  chat; server-side only, least privilege, withdrawal permission off
  for trading keys, IP allowlists where supported.
- **IDs and enumeration**: public resource IDs are unguessable
  (random UUID/hex), not small auto-incrementing numbers.
- **Uploads and parsers**: type/size limits, no execution from upload
  dirs, archive extraction cannot escape its folder.
- **SSRF and outbound calls**: user-supplied URLs cannot reach
  internal addresses or cloud metadata endpoints.
- **Rate limits and cost abuse**: login, redemption, generation, and
  other expensive or guessable actions are throttled; failure refunds
  quota where the product promises it.
- **Dependencies and third-party code**: pin versions, check what a
  new package/skill script actually does before running it, treat
  install scripts and post-install hooks as code execution.
- **Logs and errors**: no secrets or personal data in logs; error
  pages do not leak stack traces, paths, or SQL.

## Reporting and fixing

- Lead with the one-line verdict, then findings ordered by severity,
  each with: ID, impact in plain words, evidence (file:line or config),
  and the smallest fix that closes it.
- Distinguish confirmed findings from assumptions and from things not
  checked. Never claim a system is "safe"; say what was reviewed and
  what remains unverified.
- Fix one finding at a time, keep behavior intact, run the project's
  normal tests, and re-check the specific abuse path after the fix.
- If a best practice is deliberately bypassed for a product reason,
  record why next to the code/config so the next review does not
  re-litigate it — but never bypass the user's fund-safety rules
  (no withdrawal permission, no keys in pages/chat, audit before
  launch) without the user's explicit decision.
- For money-adjacent systems, also verify the failure mode: on
  disconnect or error the program stops and alerts rather than
  guessing, and every fill/payment/notification is accounted for,
  including bad news.

## Boundaries

This skill is review guidance, not authorization. It does not permit
penetration testing of systems the user does not own, running
untrusted code "to see what happens", or changing production
servers/accounts beyond what the user approved. Findings that need
the user's decision (spending, downtime, rule changes) go back to
the user with cost and options.
