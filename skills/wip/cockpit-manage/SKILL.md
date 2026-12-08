---
name: cockpit-manage
description: The procedure for every agent-management decision - fleet routing, mode assignment, and failure arbitration - with the exact script for each machine state. Use when managing the fleet, never when authoring first prompts (that is cockpit-workflow).
metadata:
  opencode/autoinvoke: false
---

# Cockpit Manage skill

The procedure for every agent-management decision: fleet routing, mode
assignment, and failure arbitration - and the exact script for every machine
state it names. Load this skill when managing the fleet; never for
first-prompt authoring (that is `cockpit-workflow`).

## Script catalog

The cockpit operates the same primitives as workers: the full `tmux-master`
and `cockpit` command catalog lives in the control-plane skill, one entry per
script with its parameters. Load the control-plane skill alongside this one;
every machine state below is read or changed by the exact script that names it.

## Fleet routing

- One delivery per idle transition, oldest queued file first; never deliver to
  a busy agent. Read idle/busy with `tmux-master status <agent>`; deliver with
  `tmux-master feed <agent>`.
- High severity preempts via abort, then delivers: `tmux-master send [-f] <agent> <body|path>`.
- A crashed agent's queued messages are never touched; `tmux-master resume <agent>`
  re-drains them into the same session id.
- `tmux-master restore` rebuilds from the manifest; readonly agents are skipped
  with a notice and never re-drained.

## Mode assignment

- Two states: `readonly` (may inspect, report, triage, dispatch verifiers;
  write tools denied at the permission layer) and `mutating` (full worktree
  writes, still denylist-bound).
- Enforcement is deterministic via permissions, never by instruction.
- `tmux-master set-mode <readonly|mutating> <agent>` toggles one agent's mode;
  gates change only via the control message or the manual CLI, never by a
  subagent.

## Failure arbitration

- `quota_exceeded`, `rate_limit`, `provider_internal`: restart the agent on
  the next model in its `llm.fallback[]` chain with `cockpit failover <agent> <class>`,
  same session id and port, one model_switch record.
- No fallback left: `cockpit failover` marks the agent down with exactly one
  cockpit notification and no silent retry; read the down state back with
  `tmux-master status <agent>`.
- `context_overflow`: route to summary-and-terminate via `tmux-master stop <agent>`,
  never a model switch.
- Crash recovery (emulated `pane-exited`): record the down transition with
  `cockpit mark-crashed <agent>`, preserve the queue untouched, then
  `tmux-master resume <agent>` into the same session id.