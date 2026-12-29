# BDF/QM-MM Workflow

> Environment placeholders such as `${BDF_SOURCE}` are resolved from the active project/environment. They are not defaults and must not be guessed or persisted as machine-specific paths.


Use this reference for the `bdfqmmm` package and `bdf-qmmm` CLI. For ordinary
BDF-only `.inp` work, return to the main `bdf-user` workflow.

## Authoritative Local Sources

Prefer current code and examples over remembered syntax:

```text
${BDFQMMM_SOURCE}
${BDFQMMM_SOURCE}/README.md
${BDFQMMM_SOURCE}/docs/selection-language.md
${BDFQMMM_SOURCE}/docs/system-conversion.md
${BDFQMMM_SOURCE}/docs/qmmm-boundary-quality.md
${BDFQMMM_SOURCE}/docs/dlfind-ts-path-qmmm.md
${BDFQMMM_SOURCE}/docs/molden2resp-integration-plan.md
${BDFQMMM_SOURCE}/example/README.md
${BDFQMMM_SOURCE}/example
```

Read `docs/project-status.md` before describing experimental or deferred
features. Do not present internal plumbing as public `qmmm.toml` syntax.
Read `references/bdf-qmmm-examples.md` when choosing or explaining a maintained
example.

## First Decisions

Determine:

1. Whether the user wants setup, input generation, validation, inspection,
   execution, or debugging.
2. Whether an Amber `prmtop/parm7` and matching `rst7/crd` already exist.
3. QM atoms, active MM atoms, frozen MM atoms, charge, multiplicity, BDF method,
   basis, and job type.
4. Whether the job is energy/optimization, DL-FIND TS/path, or RESP-related.

Do not hand-write nontrivial Amber topologies. Ask for a parameterized system
or use an established Amber conversion/preparation tool.

## Installation And BDF Configuration

Check the installed package and CLI first:

```bash
python -m pip show bdfqmmm
bdf-qmmm --version
bdf-qmmm config show
bdf-qmmm config check
```

Do not assume a fixed `bdfqmmm` version or locally built artifact set. Verify the installed CLI/package and current project source before using version-specific options. Never infer the active CLI version from the
repository checkout; compare `bdf-qmmm --version` with
`src/bdfqmmm/__init__.py`. If the installed CLI is older, use an explicit
current environment or `PYTHONPATH=src` for development checks rather than
attributing missing options to the input.

Configure BDF through its generated `bdfrc` when needed:

```bash
bdf-qmmm config set-bdfrc /path/to/bdfrc
```

Configuration priority is environment variables, then the bdfqmmm user config,
then `bdfrc`. Apply the main skill's moved-BDF-tree checks when `BDFHOME` and
the selected runtime directory disagree.

## Input Pair

A general run uses:

```text
qmmm.toml        system, regions, job, and output
bdf-method.inp   optional BDF method template
```

Generate starter files with `bdf-qmmm init <directory>`. A minimal structure is:

```toml
[system]
format = "amber"
topology = "system.parm7"
coordinates = "system.rst7"
disable_symmetry = true

[qm_region]
selection = ":REA"

[active_region]
selection = "(qm :< 6.0) & ~qm"

[mm_region]
coupling = "RC Coupling"

[bdf]
template = "bdf-method.inp"

[job]
type = "energy"
minimizer = "lbfgs"

[output]
directory = "qmmm_output"
prefix = "qmmm"
```

Resolve all relative paths from the input file's directory. Preserve matching
atom count and atom order between topology, initial coordinates, endpoint files,
and selections.

## Region Selection

Prefer the supported ChimeraX-like selection language and verify it against
`docs/selection-language.md`. Common forms include:

```text
:REA
/A:30
(:REA :< 8.0) & ~:REA
(qm :< 8.0) & ~qm
none
```

Explain the three regions explicitly:

- QM region: evaluated by BDF.
- Active MM region: optimized with the QM region.
- Inactive MM region: fixed by the runner.

Never assume atom indices are zero- or one-based. Read `index_base` and use
`check --load-system` to validate bounds.

## QM/MM Boundary Quality

For any covalently cut QM region, or whenever the user asks whether a QM region
is chemically reasonable, run the current diagnostic after the basic checks:

```bash
bdf-qmmm inspect qmmm.toml \
  --reaction-center 123,124,208 \
  --min-boundary-bonds 4 \
  --charged-group-cutoff 4.0 \
  --check-link-atom-clashes \
  --link-clash-scale 0.70 \
  --report-json qmmm_region_check.json
```

Reaction-center indices use `qm_region.index_base`; the default is zero-based.
If no reaction center is known, omit `--reaction-center` and state that the
topological-distance check was skipped. Do not invent a reaction center merely
to obtain a complete-looking report.

Interpret the report as follows:

- `FAIL`: at least one error; revise the region before production work.
- `REVIEW`: warnings but no errors; inspect the chemistry and embedding.
- `PASS`: no detected errors or warnings; this is not proof of physical
  adequacy.

Prefer ordinary non-ring, nonconjugated single-bond boundaries. Standard
protein `CA-C` or `CA-CB` cuts can pass when pDynamo component templates recover
their bond type. Peptide `C-N` cuts are strong warnings, not automatic errors.
Multiple, aromatic, ring, conjugated, metal-coordination, and internally split
functional-group boundaries require severe review. With the default minimum
distance, a boundary at two or fewer covalent bonds from the reaction center is
an error, three is a strong warning, four is a warning, and more than four
passes.

Nearby charged MM groups and link-H clashes add warnings. Link-H positions are
predictions along the QM-to-MM bond direction and are preflight diagnostics,
not optimized coordinates. Missing Amber bond orders are recovered from
pDynamo standard residue templates when possible; unknown nonstandard residues
remain uncertain. Do not infer aromaticity or double bonds solely from bond
length, and do not automatically add or remove QM atoms.

## Mandatory Validation Sequence

Use the cheapest checks first:

```bash
bdf-qmmm check qmmm.toml
bdf-qmmm check --load-system qmmm.toml
bdf-qmmm inspect qmmm.toml
```

For region review, optionally generate PyMOL, rendered-image, or VMD output:

```bash
bdf-qmmm inspect qmmm.toml --pymol
bdf-qmmm inspect qmmm.toml --render-image
bdf-qmmm inspect qmmm.toml --vmd
```

For a covalent boundary, include the boundary-quality options above rather than
stopping at region counts or a rendered image. Read `boundary_quality.txt` and
the JSON report before recommending production execution.

Run only after topology, coordinates, selections, BDF configuration, and output
paths pass validation:

```bash
bdf-qmmm run qmmm.toml
```

For costly jobs, begin with a small basis, one iteration, or an existing smoke
fixture. Report whether a command only validates reachability or supports a
chemical conclusion.

## DL-FIND Optimization And TS/Path Jobs

Read `docs/dlfind-ts-path-qmmm.md` and the corresponding example before writing
these inputs. Public TS/path job types are:

```toml
[job]
type = "dlfind_prfo"  # or dlfind_dimer / dlfind_neb
minimizer = "dlfind_lbfgs"
```

- P-RFO needs a TS-like starting geometry.
- Dimer requires `[dlfind].mode` with exactly the active Cartesian vector length.
- NEB requires one of `endpoint` or `endpoint_file`, never both.
- Prefer a full-system Amber restart for `endpoint_file`; it must match the
  topology atom count and atom order.
- QM plus active-MM atoms form the active DL-FIND Cartesian vector; inactive MM
  atoms are excluded and fixed.

Treat compact NH3 and HCN/HNC examples as interface/reachability fixtures unless
their chemistry has been independently validated.

## RESP Boundary

The bundled `molden2resp` wrapper and internal BDF RESP backend can generate and
parse fitted charges. Before exposing settings in a user input, inspect
`docs/molden2resp-integration-plan.md` and current source. Do not invent public
`qmmm.toml` keys for RESP or microiterative optimization: those surfaces may
remain deferred even when internal Python APIs and smoke tests exist.

Distinguish clearly between BDF Mulliken charges, CHELPG-like queries, and
charges fitted by the external Molden-to-RESP executable.

## Debugging Order

Diagnose failures in this order:

1. Package/CLI version and BDF runtime configuration.
2. File existence, path resolution, format, atom count, and atom order.
3. QM/active/inactive selections and index base.
4. Charge, multiplicity, BDF method/template, and QM/MM coupling.
5. Job-specific DL-FIND mode or endpoint dimensions.
6. BDF output, external-charge files, optimizer logs, and saved structures.

Preserve the failing input and outputs. Do not silently change scientific
settings merely to make a calculation run.
