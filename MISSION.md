# Mission — systemctl

## Why

Build enough practical knowledge to administer and troubleshoot services on Linux, from checking what a machine is running to installing a service and diagnosing why it failed.

## Success looks like

- Find the right unit and explain its current state, enablement, and recent logs.
- Start, stop, reload, and enable a service deliberately, then verify the outcome.
- Write and test a service for a program, run it under the appropriate manager, and override settings when needed.
- Diagnose a failed service, reason about activation and dependencies, and use `systemctl` reliably in scripts.

## Constraints

- Cover `systemctl` comprehensively, from fundamentals through advanced workflows.
- Include exercises with feedback in every lesson. Use examples that can be completed offline when a live Linux session is unavailable.
- Use read-only commands for introductory practice and disposable units for exercises that change service state.

## Out of scope

- Developing systemd itself. Cover systemd internals where they explain an observable command or unit behavior.
