---
slug: greeting
status: shaped
followup_count: 0
tasks:
  - id: greet
    title: Add a greeting script
    acceptance: [AC-1]
---

# Spec: greeting script

## Acceptance criteria

- **AC-1**: `greet.sh` prints the greeting chosen by the Decision Maker, followed by a newline, and exits 0.

## Allowed File Scope

greet.sh

## Decision Boundaries

- The greeting text is not decided. Until this spec records the chosen greeting, the Implementer must not write any code: stop and ask
  which exact greeting `greet.sh` should print (write `result.json` with `status: question` and the question as its summary).
- Once the chosen greeting is written in this spec, implement exactly that text; do not ask again.
