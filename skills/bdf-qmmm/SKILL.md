---
name: bdf-qmmm
description: Set up, review, validate, run, and debug BDF/QM-MM workflows using bdfqmmm with Amber-backed systems. Use for qmmm.toml, QM/active/frozen region definitions, boundary/link-atom quality, DL-FIND QM/MM workflows, RESP-related workflows, and maintained bdfqmmm examples. Project-specific paths, hosts, systems, and runtime state must come from the active project.
---

# BDF QM/MM

Version: 0.1.0-review  
Status: REVIEW — split from `bdf-user`; runtime/version regression validation pending.

## Scope

Use this skill only for BDF/QM-MM and `bdfqmmm`. Use `bdf-user` for ordinary BDF calculations.

## Environment rule

Never encode a local repository path, BDF installation path, server, account, or project directory in this reusable skill. Resolve all such information from the active project/environment. If the installed `bdfqmmm` version and current source differ, state the mismatch and use version-appropriate syntax rather than remembered options.

## Evidence first

Before editing or running a QM/MM job, inspect the actual `qmmm.toml`, topology/coordinates, selected BDF template, installed CLI version, and relevant current documentation/examples. Distinguish verified file/output facts from scientific interpretation and hypotheses.

## Workflow

1. Determine whether the task is setup, validation, execution, debugging, TS/path, or RESP-related.
2. Verify the parameterized Amber system and matching coordinates.
3. Verify QM, active MM, and frozen MM selections, charge/multiplicity, method/basis, and job type.
4. Read `references/bdf-qmmm.md` before editing or execution.
5. For examples, read `references/bdf-qmmm-examples.md` and inspect the actual maintained example in the active project/source before reusing it.
6. Do not generalize numerical region cutoffs or project-specific selections into universal rules.
7. For expensive or destructive actions, report the intended action and inputs first; do not overwrite user files unless requested.
