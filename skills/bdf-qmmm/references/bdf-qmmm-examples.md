# Maintained BDF/QM-MM Examples

> Environment placeholders such as `${BDF_SOURCE}` are resolved from the active project/environment. They are not defaults and must not be guessed or persisted as machine-specific paths.


Use this reference when a user asks for a sample input, tutorial, similar
system, or explanation of examples. The authoritative files are under:

```text
${BDFQMMM_SOURCE}/example
```

Read `example/README.md` and the selected example's README and TOML before
answering. Do not copy remembered syntax when the repository is available.

## Selection Guide

| User need | Start from | What it demonstrates |
| --- | --- | --- |
| Small ordinary QM/MM optimization | `1qmmm_water/qmmm.toml` | Three-atom QM water and active MM solvent |
| Minimal DL-FIND callback check | `1qmmm_water/qmmm-dlfind-prfo.toml` | One-step P-RFO runner reachability only |
| Ligand ground-state optimization | `2qmmm_BPH/ground.toml` | Residue-selected benzophenone QM region |
| Excited-state QM/MM optimization | `2qmmm_BPH/s1.toml` | TDDFT S1 optimization with a BDF template |
| Large protein/membrane setup | `3qmmm_menprotein/qmmm.toml` | 86,442 atoms and alternating QM/MM optimization |
| Covalent peptide boundary review | `4qmmm_bondary/qmmm.toml` | `CA-C` PASS, peptide `C-N` WARNING, link-H checks |
| P-RFO or dimer TS smoke | `5dlfind_ts_path/qmmm-nh3-*.toml` | Closed-shell NH3 plus fixed water shell |
| Double-ended NEB smoke | `5dlfind_ts_path/qmmm-hcn-neb.toml` | Same-topology HCN/HNC-style endpoint restart |

The directory name `4qmmm_bondary` keeps a historical misspelling for path
compatibility. Use it exactly as stored.

## Recommended Workflow

Always use the numbered directories. The `test1_*`, `test2_*`, and `test3_*`
trees are legacy provenance fixtures with direct pDynamo scripts, old scheduler
configuration, trajectories, and outputs.

```bash
bdf-qmmm --version
bdf-qmmm config check
bdf-qmmm check --load-system example/<directory>/<input>.toml
bdf-qmmm inspect example/<directory>/<input>.toml
bdf-qmmm run example/<directory>/<input>.toml
```

For covalent QM/MM boundaries, add:

```bash
bdf-qmmm inspect example/4qmmm_bondary/qmmm.toml \
  --check-link-atom-clashes \
  --report-json /tmp/5ala-boundary.json
```

The peptide example resolves 62 total atoms, 12 QM atoms, 18 active MM atoms,
and two boundary bonds. Without a reaction center, the expected chemistry is
one standard backbone `CA-C` PASS and one peptide `C-N` WARNING. The checked-in
geometry also yields two predicted link-H proximity warnings, so the overall
assessment is `REVIEW`. It is a diagnostic teaching example, not a recommended
production QM region.

## Example-Specific Caveats

- Water: `qmmm.toml` is the maintained optimization input. The P-RFO input is
  intentionally limited to one iteration and has no meaningful TS chemistry.
- Benzophenone: ground and S1 inputs are real, potentially expensive BDF
  optimizations. Use reduced iterations for reachability tests.
- Membrane protein: the maintained input selects 21 QM and 870 active MM atoms.
  It has two covalent boundaries and a noninteger active-MM partial-charge sum;
  require boundary and charge review before production.
- NH3 and HCN/HNC-style TS/path: these validate callbacks, mode/endpoint
  plumbing, and closed-shell BDF reachability. Do not report their paths or
  energies as validated barriers.
- HCN NEB: the endpoint is a full-system restart with the same 210-atom
  topology and atom order. Never substitute the separately generated HNC
  topology as an endpoint without rebuilding a consistent pair.

When adapting an example, preserve topology/restart atom count and order, make
selections chemical rather than merely index-valid, run `check --load-system`,
and explain every change in QM charge, multiplicity, active region, BDF method,
and TS/path controls.
