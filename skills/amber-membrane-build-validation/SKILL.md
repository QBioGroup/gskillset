---
name: amber-membrane-build-validation
description: Audit, construct, and validate atomistic membrane-protein systems for Amber, including Packmol-Memgen, LEaP, periodic geometry, molecular inventories, and stage gates. Use for membrane setup or debugging; verify installed tool behavior and current project inputs before recommending commands.
---

# Amber membrane build and validation (REVIEW candidate)

## Scope
Use for membrane-protein model preparation and validation. This skill does not assume a particular protein, lipid composition, server, directory, force field, box, solvent concentration, or software version. Consult project-specific configuration before choosing any of these. Read reference files only when relevant.

## Evidence-first operating procedure
1. Identify the exact target system, intended operation, project-specific invariants, and canonical inputs. If identity is ambiguous, ask rather than choose silently.
2. Inspect actual PDB/topology, current scripts, raw logs, tool versions and `--help`, file timestamps and hashes. Historical notes are leads, not current facts.
3. Establish a stage-specific inventory: protein/cofactor/lipid/water/ion counts, box dimensions and origin, coordinate frame, force fields, charge and ion bookkeeping. Do not assume that water/ions are absent or should be added.
4. Assess packing outcome independently of geometry. A nonconverged Packmol result is not automatically unusable, but must never be labeled converged or accepted without a documented geometry audit. A successful LEaP exit is not geometry acceptance.
5. Check minimum-image contacts with the correct periodic cell and topology-aware exclusions; verify whole-molecule continuity, cross-boundary overlaps, protein–lipid, lipid–lipid, solvent–solute and ion contacts. Report suspicious atom identities and distances, not only aggregate counts. See [PBC geometry](references/pbc-and-geometry.md).
6. Validate LEaP topology and coordinate consistency, parameter coverage, total charge, atom types, ion/water counts, box and expected molecular identities. See [LEaP](references/leap-topology.md).
7. Produce a concise evidence table: observed facts, interpretation, unresolved checks, and explicit pass/fail/unknown for each gate. Only then recommend the next step.

## Non-negotiable boundaries
- Read-only inspection is the default. Never delete or overwrite originals, modify shared project state, use privileged SSH, or launch expensive jobs without task-specific authorization. Do not embed credentials or connection routes in Skills.
- Respect a project-defined absolute-coordinate invariant when one exists; otherwise do not mistake coordinate-frame changes for changes in internal molecular geometry. Record transformations and compare atom maps before/after.
- Do not launch minimization/heating/MD based solely on successful file creation, or claim minimization convergence merely because `maxcyc` was reached. Define criteria and request authorization for new simulation stages.
- Do not invent universal distance cutoffs, concentration recipes, force-field selections, or software flags. Distinguish screening thresholds from physical acceptance; validate flags on the installed version.
- Do not diagnose the cause of a crash from `VDWAALS = *************`, SIGSEGV, or exit code alone. Correlate with inputs, geometry, energies, resource limits, and logs.

## Acceptance gates
Use [acceptance gates](references/acceptance-gates.md). A gate is PASS only with inspectable evidence; missing evidence is UNKNOWN, not PASS. A failed gate blocks automatic progression, but may be investigated read-only.

## Project history
Do not load or treat historical CP47–PsbH state as a general rule. The original history is archived separately in the delivered project-history folder, with provenance marked as *reported in the source skill, not independently reproduced*.

## Membrane pressure-coupling and box-shape checks

Before validating or continuing a membrane trajectory, explicitly establish the membrane plane and intended ensemble: fixed XY with normal-axis pressure control, coupled XY semi-isotropic pressure control, or independent XYZ anisotropic scaling. Do not assume that `ntp=2` holds the membrane plane fixed or couples its two axes. With the Monte Carlo barostat, inspect `baroscalingdir`: 1, 2, or 3 selects only X, Y, or Z scaling, respectively, while the default 0 permits scaling along the available axes. For an orthogonal membrane in the XY plane where XY must remain fixed and only Z is pressure-scaled, validate the installed Amber build and use `ntp=2, barostat=2, baroscalingdir=3`; this controls Z bidirectionally and does not mean one-way compression. If XY area may adjust while preserving its aspect ratio and Z is independent, evaluate the version-supported semi-isotropic `ntp=3` setup and its `csurften`, `gamma_ten`, and `ninterface` settings. No simple `mcbarint` value caps XY area changes; it sets the Monte Carlo barostat attempt interval.

Inspect NetCDF restart and trajectory cell lengths/angles over time, including model-build, equilibration, each completed segment, and active checkpoints. Compare X/Y ratio, XY area, volume, and area per lipid; stable total density alone can hide severe lateral box deformation. Interpret `PRESS` in the context of the selected barostat rather than treating a printed zero as proof that the target pressure is or is not met. Check each stage's actual MDIN and launcher, topology inventory/parameter provenance, and restart continuity. A nonempty restart file can be an in-progress checkpoint, so segment scripts must not use file existence alone as a completion test. For active jobs, default to read-only inspection; if the ensemble is inconsistent with the intended system, document an evidence-backed restart point and disposition of prior trajectory before recommending changes.
