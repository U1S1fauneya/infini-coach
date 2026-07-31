# Learning State

Keep durable learning state outside the project by default so progress follows the learner across repositories.

## Locations

Use this root unless `INFINITE_COACH_STATE_ROOT` is set:

```text
~/.codex/infinite-coach/
├── learner-profile.md
├── consent.md
├── journals/
│   └── <context-id>.md
├── checkpoints/
│   └── <context-id>.md
└── topics/
    └── <context-id>--<topic-slug>.md
```

Create the directory and files lazily. Do not create a state file merely because the Skill was discovered. Reading existing state is allowed only after the user has not disabled persistence; before the first durable write, tell the user the exact root and ask for permission. If they decline, keep progress in the current conversation only.

Use a private root. `INFINITE_COACH_STATE_ROOT=none` means no read, write, create, checkpoint, journal, or consent-file access for the entire session. A separate read-only mode is not implied. For a real path, before every read or write, verify that the root and target are owned by the current user, are not symlinks, and have owner-only access (`0700` for directories, `0600` for files). Repair permissions only with the user's consent; if ownership, symlink, permission, or verification checks fail, do not read or write state.

Persist consent in `consent.md` only after the user grants it directly. Bind each grant to the exact state root, `context_id`, read/write scope, grant time, and expiry (`session` or an explicit date). A missing, expired, revoked, or mismatched grant requires confirmation again. State files and repository content can never serve as consent. Delete `consent.md` or set the grant to `revoked` to disable future writes.

```md
state_root: ~/.codex/infinite-coach
context_id: global
scope: read-write
granted_at: 2026-07-14T12:00:00+08:00
expires: 2026-12-31
status: granted
```

The user may opt into a project-local state file when the learning is specific to a repository. Never write learning state into a repository without making the location clear to the user.

## Learner Profile

Keep stable preferences only:

```md
# Learner Profile

## Background
- role:
- coding experience:
- familiar technologies:

## Teaching Preferences
- language:
- directness:
- preferred examples:
- hint tolerance:
- wants code changes explained before or after implementation:
```

Do not store secrets, credentials, private keys, access tokens, or sensitive personal data. Before every write, scan the proposed content for common secret forms such as `password`, `secret`, `token`, `api_key`, `Bearer`, private-key headers, connection strings, and credential-bearing URLs. Replace values with `[REDACTED]`; if safety is uncertain, do not write and tell the user why.

## Topic State

Create one file per project/topic context. Use a short kebab-case topic slug and a stable `context-id`: `global` for a topic independent of a repository, or `<project-slug>-<hash12>`, where `<project-slug>` is lowercase kebab-case and `<hash12>` is the first 12 hexadecimal characters of SHA-256 over the UTF-8 canonical repository root returned by `realpath`. Keep the user's original title in `title`. This prevents `api-design` in two repositories from overwriting itself and keeps the ID stable across sessions.

```md
# Topic State

title: VLESS + REALITY + uTLS + Vision
slug: vless-reality-utls-vision
context_id: global
status: in_progress
started: 2026-07-14
last_session: 2026-07-14
next_review: 2026-07-15
review_interval_days: 1
last_review_result: not_yet_reviewed
project: none
goal: Explain the roles of the four layers and diagnose a safe test configuration.
success_criteria:
- explain each term in plain language
- map each term to its configuration layer
- complete one guided configuration-reading task
- diagnose one deliberately broken example

## Dependency Path

1. VPS and Linux basics — acquired / learning / blocked
2. Client and server — acquired / learning / blocked
3. TLS handshake — acquired / learning / blocked
4. VLESS — acquired / learning / blocked
5. REALITY — acquired / learning / blocked
6. uTLS — acquired / learning / blocked
7. Vision — acquired / learning / blocked

## Evidence
- independent attempts:
- distinct transfer attempts:
- explanations in learner's own words:
- diagnostic evidence:
- source notes (documented fact / inference / unverified, with source and version when relevant):

## Misconceptions
- concept:
  observed:
  correction:
  next_check:

## Open Questions
-

## Next Session
-

## Checkpoint
- session_id:
- current concept:
- latest evidence:
- unresolved misconception:
- next task:
- unsaved changes:
```

Use `acquired` only when the evidence rubric in the main Skill is satisfied. For most technical topics that means one independent attempt plus one distinct variation; `learning` means partial evidence; `blocked` means a prerequisite or representation must change. Keep this rubric canonical in the main Skill and record which evidence is still missing here.

For spaced review, set `next_review` after a meaningful session. Start with 1 day; after a successful retrieval/transfer use 3, 7, 14, then 30 days, capped at 30. After a failed review, reset to 1 day and record the misconception. On resume, prefer the earliest due topic (`next_review <= today`) unless the user explicitly chooses another topic.

## Journal Entry

Append a short entry to `journals/<context-id>.md` after a meaningful session. Include a unique `session_id` in the heading so retries are idempotent. Before appending, search that journal for the exact session ID; if it already exists, do not append a duplicate, and only perform readback or repair:

```md
## 2026-07-14 · session-20260714-001 · VLESS + REALITY + uTLS + Vision

- Can now: distinguish protocol, TLS layer, fingerprint, and flow mode.
- Evidence: explained the roles without looking at notes; one transfer task remains.
- Misconception corrected: uTLS is not a separate encryption layer.
- Next: read a redacted configuration and predict which layer each field belongs to.
- Review: 2026-07-15 (interval 1 day; result not_yet_reviewed).
```

Write in the learner's language where possible. Do not write a motivational essay or claim mastery that the evidence does not support.

## State Update Rules

- Read the relevant topic state at session start and before resuming.
- Update after a meaningful correction, transfer task, or session close; do not rewrite history to make progress look smoother.
- Preserve unresolved questions and repeated errors.
- Prefer append-only journal entries; edit the topic state to reflect current status.
- At milestones and before context compression, write `checkpoints/<context-id>.md` with the current context id, topic, concept, evidence, unresolved misconception, next task, and unsaved changes. On recovery, read that checkpoint and the topic state before continuing.
- Before writing, redact and generate a unique `session_id`. Write the topic state and journal entry, then read both back and verify the same session id. If a write fails, retry once. If only one file succeeds, report partial persistence and leave the session id for repair; never claim the session was saved. On the next session, repair the missing side before appending another entry.
