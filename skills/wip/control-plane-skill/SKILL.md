---
name: control-plane-skill
description: The global script catalog for the tmux-based control plane - every tmux-master and cockpit command with its parameters. Use when you must interact with or inspect other agents; the cockpit loads it too for its own fleet operations.
metadata:
  opencode/autoinvoke: false
---

# Control-plane skill

The global script catalog for the tmux-based control plane. A worker loads
this skill only when it must interact with or inspect other agents; the
always-on invariants never duplicate any of these signatures. The cockpit
loads it alongside `cockpit-manage` for every agent-management decision.

## tmux-master commands

- `list`: no parameters - print the fleet manifest, one entry per line.
- `show` <agent>: print one manifest entry, one field=value per line.
- `spawn` --ticket <t> --worktree <p> --branch <b> --model <m[:f1[:f2...]]> [--title <x>] [--id <n>]: create a workstream (agent dir, serve state, manifest, pinned port).
- `queue` <agent> <body> [--from <f>]: enqueue a low-severity message, delivered on the next idle transition.
- `feed` <agent>: deliver the oldest queued message to an idle agent.
- `send` [-f] <agent> <body|path>: preemptive high-severity delivery (abort a busy agent, then deliver; -f stores a path reference as the body).
- `pause` <agent>: stop the current generation at a clean boundary without losing the session.
- `stop` <agent>: graceful two-message shutdown of an idle agent (persist a summary artifact, then terminate).
- `stop-all`: stop every running agent.
- `full-teardown`: stop every agent, then stamp the emulated opencode-DB WAL checkpoint marker (byte-zero verified live in the walkthrough tier).
- `resume` <agent>: relaunch a crashed/down/stopped agent from its manifest and re-drain its queued work.
- `resume-all`: resume every manifest agent.
- `restore`: rebuild the whole fleet from the manifest (worktrees, serve state, queued re-drain).
- `set-mode` <readonly|mutating> <agent>: toggle one agent's write authorization at the permission layer.
- `status` <agent>: print busy= and session_id= from the agent's serve state.

## cockpit commands

- `up` [--session <name>] [--port <port>] [--model <m>] [--base <path>] [--dir <path>] [--opencode <path>]: launch the cockpit agent as a fleet session (compose AGENTS.md from base + invariants + system prompt, start `opencode serve` in a tmux session, create the cockpit session, write the manifest entry).
- `cycle`: run one poll cycle (every agent, then the cockpit's own inbox).
- `watch`: run poll cycles every COCKPIT_POLL_SECS seconds.
- `drain` <agent>: poll one agent's queued mail while idle.
- `mark-crashed` <agent>: emulate a pane-exited crash for one agent.
- `failover` <agent> <class>: route one failure class (quota_exceeded|rate_limit|provider_internal|context_overflow).
- `failure` <from> <body>: emulate the in-process plugin's control notification into the cockpit inbox.
- `first-prompt` <agent> <graph>: render a worker's first prompt (identity, graph, named skills) for queuing verbatim.

## denylist

Worktree writes are denied for: .env, auth/, secrets/, credentials/.