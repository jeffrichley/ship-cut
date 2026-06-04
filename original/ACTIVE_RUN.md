# ACTIVE RUN

This file answers **one question only**:

> **What are we shipping right now?**

If this file is unclear, stale, or argumentative, the project is drifting.

---

## Current Active Run

| Field       | Value                                          |
| ----------- | ---------------------------------------------- |
| **Run ID**  | `<yyyy-mm>_phase-##_short-name`                |
| **Path**    | `shipcut/v1/runs/<run-id>/`                    |
| **Status**  | `planning \| executing \| blocked \| shipping` |
| **Started** | `<YYYY-MM-DD>`                                 |
| **Owner**   | `<name or role>`                               |

> This run is the **only** run allowed to change.

---

## Canonical Documents (Single Source of Truth)

Do **not** restate content here. Always defer to the run files.

| Document       | Purpose                                  | Path                    |
| -------------- | ---------------------------------------- | ----------------------- |
| **DONE.md**    | Defines what “shipped” means             | `<run-path>/DONE.md`    |
| **TASK.md**    | Execution checklist derived from DONE    | `<run-path>/TASK.md`    |
| **RELEASE.md** | What actually shipped (or why it didn’t) | `<run-path>/RELEASE.md` |
| **notes.md**   | Non-canonical working notes              | `<run-path>/notes.md`   |

---

## Recent Runs (Context Only)

This table exists for orientation, not management.

| Run ID           | Outcome                | Release         |
| ---------------- | ---------------------- | --------------- |
| `<prev-run-id>`  | `shipped \| abandoned` | `<link or tag>` |
| `<older-run-id>` | `shipped \| abandoned` | `<link or tag>` |

Do not edit past runs.

---

## Rules for This File

* This file must fit on **one screen**
* No rationale, no planning, no history
* No duplication of DONE, TASK, or RELEASE content
* If something changes, update the **run**, not this file

This file is a pointer, not a brain.

---

## Drift Check

If any of the following are true, stop and cut again:

* Multiple runs feel “active”
* Status cannot be stated honestly
* Next action is vague
* You are tempted to explain instead of point

When in doubt, open `DONE.md` and cut further.
