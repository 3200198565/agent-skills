---
name: memory_hygiene
description: Audit and slim an agent long-term memory: back up first, find duplicates, contradictions, and stale status, compress the core to current conclusions with pointers, protect safety and approval rules, then read back and search-verify.
---

# Memory hygiene

Adapted 2026-12-20 from an X post by @lwssfxhj about periodically
auditing long-term memory. The post stated no licence, so this is an
original rewrite of the general method, not copied wording. Its
"monthly" cadence and comment-section context thresholds are
unverified and are not rules here.

## Principle

Core memory is what gets carried into ordinary conversations, so it
should hold only current, high-signal conclusions: identity, hard
rules, live status, open decisions, and pointers. Detail belongs in
topic files, daily notes, project docs, and skills. Slimming means
moving old process out of the core, not destroying history.

## Layers

- Core (`MEMORY.md`, `USER.md`, `AGENTS.md`, `SOUL.md`): current
  conclusions, boundaries, commitments, pointers.
- Topic/project files: mechanisms, prices at a date, troubleshooting,
  iteration history.
- Daily notes: what happened, with dates; never let an old daily
  status masquerade as current.
- Skills: reusable method only; no personal facts, no secrets.

## Audit before touching anything

1. Snapshot first and verify the backup is readable (file list and
   hashes). Restoring overwrites newer memory, so restoring needs
   the user's explicit go-ahead and a fresh snapshot first.
2. Read-only pass. Classify each item: keep in core, compress to a
   conclusion, sink to a topic/daily pointer, or delete as expired
   or superseded. Check specifically for duplicates, contradictions,
   stale status, one-off instructions hardened into permanent rules,
   and rules so broad they fight other rules.
3. Number findings with location, evidence date, impact, suggested
   action, and误删 risk. Report sensitive material only by category
   and location; never restate secret values.
4. The user authorizes scope. A general "slim it" authorizes
   compressing and sinking detail inside the agreed scope; explicit
   forgetting of personal information uses the `forget` flow instead.

## Protected list — compress wording, never drop the boundary

Fund safety, hard risk controls, account/server boundaries,
approval gates for spending/publishing/deleting, age and compliance
limits, the user's explicit process gates (for example approval before
generating media or publishing), live commitments, and unresolved
items that must not be reported as done. An old rule replaced by a
new one leaves the core; if kept for history it is marked superseded
with its date and never sits beside the new rule as if both apply.

## Execute and verify

- Before sinking or deleting a detail, confirm the topic, daily, or
  project file actually holds it, or that the backup does.
- Rewrite the core, then read it back whole. Check the protected
  list item by item and spot-check pointers exist.
- Search memory for key facts, preferences, commitments, and project
  status to confirm they are still findable.
- Report before/after character counts, what class of material left
  the core, backup location, and anything left unresolved. Never
  claim history was destroyed when it was archived, and never claim
  the model is now "smarter"; at most, conflicts and stale context
  were reduced.

## Triggers

Run a light audit when the user asks for memory slimming or says
rules conflict, when core memory passes its agreed warning line,
after a burst of status changes in one project, or when the same
detail gets corrected twice. Warn early as the core grows instead
of waiting for a large cleanup. Do not schedule automatic deletion;
at most, remind.
