# Agent messaging test

**Task id:** task-jsizchkh9f

**Execution id:** exec-md05o0apzc

**Contract digest:** 05bb079bd7011bb3bb848d51e179451958b9cdd55830e6b8011a25409931468c

**Read first:** `AGENTS.md`, in the same folder as this file.

## Objective

Create docs/messaging-test.md. The operator chooses its heading and supplies one sentence for it, so ask for both before writing the file.

## Description

Before delivering anything, reply with one Gitana message block holding two messages. First, a DECIDE with ref d1 asking which heading to use, with the choices Alpha and Beta. Second, an ASK with ref q1 asking for one sentence to put under the heading. Then wait for the operator's reply block. Do not guess either answer. When you have both, deliver the file: the chosen heading as a level 1 Markdown heading, a blank line, then the operator's sentence exactly as written. Add nothing else.

## Files to deliver

| Path | Type | Required | Validator | Limit |
|---|---|---|---|---|
| `docs/messaging-test.md` | text/markdown | yes | markdown-basic | 2000 |

## Success criteria

- The agent asked for both answers before delivering
- The level 1 heading is the choice the operator tapped
- The line under the heading matches the operator's sentence exactly

## Rules

- Write only the files that are listed above, at exactly these paths.
- Add no other file and rename nothing.
- You may not: merge, bypass_checks, change_policy.
- You may not write into: .git/, .github/workflows/, .bbranch/.
- The contract digest above identifies the contract. Quote it when you hand the files in.
