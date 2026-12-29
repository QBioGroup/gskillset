# Cross-Software Mapping / 跨量子化学软件映射

> Environment placeholders such as `${BDF_SOURCE}` are resolved from the active project/environment. They are not defaults and must not be guessed or persisted as machine-specific paths.


Purpose: help translate user intent from ORCA, PySCF, Gaussian, and similar quantum chemistry tools into BDF input and BDF workflows.

This is a concept map, not a promise that every option has a direct BDF equivalent. Always verify final BDF syntax with `easyinput.md`, `traditional-input.md`, local examples, and the BDF manual.

Source references learned from:

```text
${OPTIONAL_QC_SKILLS}/pyscf/SKILL.md
${OPTIONAL_QC_SKILLS}/pyscf/VERSION_UPDATE.md
${OPTIONAL_QC_SKILLS}/gaussian/SKILL.md
${OPTIONAL_QC_SKILLS}/multiwfn/SKILL.md
${OPTIONAL_QC_SKILLS}/molecular-orbital-analysis-skill/SKILL.md
```

No standalone ORCA skill was found in that package. ORCA guidance here is only a high-level translation aid.

## Translation Principle / 翻译原则

Translate in this order:

1. Scientific intent: energy, optimization, frequency, TDDFT, spectrum, PES scan, active-space calculation, orbital analysis.
2. Molecular state: coordinates, charge, spin multiplicity, symmetry assumptions.
3. Method and basis: HF/DFT/MP2/CCSD/MCSCF/TDDFT and basis/ECP/relativistic needs.
4. Control details: roots, target state, solvent, SOC, convergence, memory, restart, parallelism.
5. BDF syntax: EasyInput first, mixed input when exact module control is needed, traditional input for regression-style or low-level module workflows.

中文：先翻译“化学任务”，再翻译软件语法。PySCF/ORCA/Gaussian 的关键词不能机械替换成 BDF 关键词。

## State And Spin / 电荷与自旋

| Concept | PySCF | ORCA/Gaussian habit | BDF |
|---|---|---|---|
| Charge | `charge=0` | charge in molecule block, e.g. `0 1` or `* xyz 0 1` | `charge 0` or `Charge 0` |
| Spin | `spin=2S` | multiplicity `2S+1` | `spinmulti 2S+1` |
| Closed-shell singlet | `spin=0` | multiplicity `1` | `spinmulti 1` |
| Doublet radical | `spin=1` | multiplicity `2` | `spinmulti 2` |
| Triplet | `spin=2` | multiplicity `3` | `spinmulti 3` |

Important: PySCF `spin` is the number of unpaired alpha-minus-beta electrons (`2S`), while BDF `spinmulti` is multiplicity (`2S+1`).

## Job Type Mapping / 任务类型映射

| User intent | PySCF pattern | Gaussian/ORCA-like phrase | BDF EasyInput |
|---|---|---|---|
| Single-point energy | `mf.run()` | `SP` or default single point | `<method>/<basis>` or `<method>/<basis> energy` |
| Geometry optimization | `geomopt` | `Opt` | `<method>/<basis> opt` |
| Frequency | `hessian` / frequency workflow | `Freq` | `<method>/<basis> freq` |
| Optimize then frequency | optimize + hessian | `Opt Freq` | `<method>/<basis> optfreq` |
| Gradient only | gradient API | force/gradient | `<method>/<basis> grad` |
| PES scan | loop over geometries or scan optimizer | `Scan` / relaxed scan | `<method>/<basis> scan` or `scanopt` |
| TDDFT vertical excitation | `tddft.TDDFT(mf)` / `TDA` | `TD(NStates=...)` | `tddft/<functional>/<basis>` or `tda/tddft/<functional>/<basis>` |
| Excited-state optimization | TDDFT gradient/opt workflow | `TD(Root=N) Opt` | TDDFT EasyInput plus `iroot`/module controls; verify examples |
| Solvent | model-specific module/API | `SCRF=(PCM/SMD,Solvent=...)` | `Solvent <name>` plus Module Setting for advanced PCM |

## Method Mapping / 方法映射

| Method family | PySCF | ORCA/Gaussian phrase | BDF |
|---|---|---|---|
| Restricted HF | `scf.RHF` | `RHF`/`HF` closed shell | `HF`, `RHF`, or `$SCF RHF` |
| Unrestricted HF | `scf.UHF` | `UHF` | `UHF` or `$SCF UHF` |
| Restricted DFT | `dft.RKS(xc=...)` | functional name, closed shell | `RKS/<functional>/<basis>` or `<functional>/<basis>` |
| Unrestricted DFT | `dft.UKS(xc=...)` | unrestricted Kohn-Sham | `UKS/<functional>/<basis>` |
| MP2 | `mp.MP2` | `MP2` | `MP2/<basis>` or `$MP2` workflow |
| CCSD | `cc.CCSD` | `CCSD` | `CCSD/<basis>` or CC module controls |
| CCSD(T) | `ccsd_t()` | `CCSD(T)` | `CCSD(T)/<basis>` when supported by EasyInput/examples |
| CASSCF/CASCI | `mcscf.CASSCF/CASCI` | `CASSCF(n,m)` | `MCSCF` with active space controls; ask for active electrons/orbitals |
| TDDFT/TDA | `tddft.TDDFT/TDA` | `TDDFT`, `TDA` | `TDDFT`, `TDA/TDDFT`, `$TDDFT` controls |

For BDF MCSCF, never infer active space from formula alone for production input. Ask for active electrons, active orbitals, target symmetry/roots, or mark a clearly labeled placeholder.

## Functional And Basis Selection / 泛函与基组选择

Reusable heuristics from PySCF/Gaussian skills:

- Rapid testing: `sto-3g`, `3-21G`, or a small split-valence basis.
- Balanced organic-molecule DFT: `6-31G*`, `def2-SVP`, `cc-pVDZ`.
- Higher-accuracy single points: `def2-TZVP`, `cc-pVTZ`, larger correlation-consistent bases.
- Charge-transfer or long-range excited states: consider range-separated functionals such as `CAM-B3LYP` or `wB97X`-family if BDF support is confirmed.
- Correlated methods like MP2/CCSD generally pair better with correlation-consistent bases.
- Heavy atoms may require ECP/relativistic treatment; check BDF basis and Hamiltonian support before writing final input.

Do not promise a functional/basis exists in BDF until verified in local BDF basis files, examples, or manual.

## TDDFT And Spectra / 激发态与谱图

Concept mapping:

- PySCF `nstates` or Gaussian `NStates`: BDF often uses `nroots`/TDDFT module controls.
- Gaussian `root=N`: BDF often uses `iroot` for selected-state workflows, but verify context.
- TDA is distinct from full TDDFT; use `tda/tddft/...` when the user explicitly asks for TDA or when a more stable approximate excited-state treatment is appropriate.
- Absorption spectra require excitation energies and oscillator strengths; BDF output parsing should look for both.
- Emission workflows usually need an excited-state geometry or a state-specific TDDFT/solvent setup; ask whether geometry is S0, S1, or another state.
- SOC/spin-flip features are a BDF strength; prefer BDF examples such as `TDDFT-SOC`, `X-TDDFT`, `SpinAdapt`, `SpinFlip` when translating from a generic excited-state request.

## Orbital And Wavefunction Analysis / 轨道与波函数分析

Analogies:

- PySCF `molden.from_mo(...)`: BDF can export Molden-style orbital files via module controls such as `molden` in SCF where supported.
- PySCF checkpoint files: BDF uses `.chkfil` and `.scforb`; `.scforb` is useful for orbital restart and initial guesses.
- Multiwfn/PyMOL workflows can often consume Molden/cube-like files. When a user asks for HOMO/LUMO pictures, charges, bond orders, DOS/PDOS, RDG/NCI, or spectra, first generate or request Molden/cube-compatible output, then use analysis/visualization tools.

When writing BDF input for orbital analysis, consider mixed input:

```text
#! bdf.sh
B3lyp/6-31G*

Geometry
...
End geometry

$scf
molden
$end
```

Verify exact output filenames in the run directory before promising downstream visualization.

For detailed BDF-to-Multiwfn workflows, read `multiwfn-analysis.md`.

## Performance, Restart, And Parallelism / 性能、重启与并行

| Concept | PySCF/Gaussian/ORCA habit | BDF habit |
|---|---|---|
| CPU cores | PySCF BLAS threads, Gaussian `%nproc`, ORCA `%pal` | `OMP_NUM_THREADS`, scheduler cores |
| Memory | Python memory/DF, Gaussian `%mem`, ORCA `%maxcore` | module memory keywords plus shell environment; TDDFT may need `memjkop` |
| Checkpoint | PySCF `chkfile`, Gaussian `%chk`, ORCA GBW | `.chkfil`, `.scforb`, `.inporb` |
| Restart SCF | `init_guess='chk'`, old checkpoint/GBW | `guess/readmo` and copy `.scforb` to `.inporb` |
| Faster integrals | PySCF density fitting, ORCA RI/COSX | BDF RI/MPEC/COSX/Cholesky options where supported |

## Conversion Checklist / 转换检查清单

Before producing BDF input from another package:

- Confirm whether coordinates are Angstrom or Bohr.
- Convert PySCF `spin` to BDF `spinmulti`.
- Preserve charge and multiplicity exactly.
- Check whether the method is restricted/open-shell and whether BDF should use `RHF/UHF`, `RKS/UKS`, `ROHF/ROKS`, or a spin-adapted BDF feature.
- Map `nstates/root` to BDF `nroots/iroot` only after checking the relevant BDF example.
- For active-space methods, ask for active electrons/orbitals and state averaging details.
- For solvent, identify model and solvent name; use BDF solvent docs for exact model names and advanced keywords.
- For restart, identify what previous files exist, then choose `.scforb/.inporb` or other BDF-specific restart path.

## Limitations / 限制

- PySCF is a Python library; BDF is a compiled package driven by input files and modules. API patterns should become BDF input patterns, not Python code.
- ORCA has block syntax and `.gbw` restart conventions that do not directly map to BDF files.
- Gaussian route-section habits are useful for intent recognition but not for BDF keyword spelling.
- Always prefer BDF local tests and manual examples over cross-software analogy when they disagree.
