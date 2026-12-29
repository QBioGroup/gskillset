# BDF Output Analysis With Multiwfn / 用 Multiwfn 分析 BDF 输出

> Environment placeholders such as `${BDF_SOURCE}` are resolved from the active project/environment. They are not defaults and must not be guessed or persisted as machine-specific paths.


Purpose: use Multiwfn concepts and workflows to analyze BDF-generated wavefunction/orbital outputs.

Source references learned from:

```text
${OPTIONAL_QC_SKILLS}/multiwfn/SKILL.md
${OPTIONAL_QC_SKILLS}/multiwfn/references/benzene-analysis.md
${OPTIONAL_QC_SKILLS}/molecular-orbital-analysis-skill/SKILL.md
```

Local BDF examples that mention Molden/orbital output:

```text
${BDF_SOURCE}/tests/input/test013.inp
${BDF_SOURCE}/tests/input/test071.inp
${BDF_SOURCE}/tests/input/test080.inp
${BDF_SOURCE}/tests/input/test086.inp
${BDF_SOURCE}/tests/input/test139.inp
${BDF_SOURCE}/tests/input/test150.inp
```

## First Rule / 首要规则

Multiwfn does not normally read BDF `.chkfil` or `.scforb` directly. For BDF workflows, prefer exporting Molden-compatible files from BDF, then feed `.molden` into Multiwfn.

中文：不要默认把 BDF 的 `.chkfil` 或 `.scforb` 直接交给 Multiwfn。优先让 BDF 生成 `.molden`，再用 Multiwfn 分析。

## Check Multiwfn Availability / 检查 Multiwfn

The external Multiwfn skill records a likely local path:

```text
${MULTIWFN_EXECUTABLE}
```

Before running, verify in the current machine/session:

```bash
command -v Multiwfn
command -v multiwfn
ls -l ${MULTIWFN_EXECUTABLE}
```

If not found, ask the user for the installed path or analyze only the BDF-side preparation.

## BDF Side: Generate Molden / BDF 侧生成 Molden

For normal SCF orbital analysis, add `molden` to the `$scf` block, often with `iprtmo 2` if detailed orbital printing is desired:

```text
$scf
RHF
iprtmo
2
molden
$end
```

Mixed EasyInput pattern:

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

For orbital expansion, localized orbitals, or MCSCF workflows, BDF examples show filenames such as:

```text
$BDFTASK.exporb.molden
$BDFTASK.vcmoorb.molden
$BDFTASK.local.molden
$BDFTASK.mcinp.molden
$BDFTASK.mcscf.molden
```

After a run, always discover actual files:

```bash
find <workdir> -maxdepth 1 -iname "*.molden" -o -iname "*.cub" -o -iname "*.cube"
```

Use the discovered filename in the Multiwfn command.

## Analysis Goal Map / 分析目标映射

| User goal | BDF preparation | Multiwfn input | Multiwfn menu idea |
|---|---|---|---|
| View HOMO/LUMO energies | SCF with orbital output; preferably `molden` | `.molden` | Function `0` or `6` |
| Generate HOMO/LUMO cube | SCF `molden` | `.molden` | Function `0` or grid/cube generation via Function `5` |
| Mulliken/Hirshfeld/ADCH charge | SCF `molden`; check basis/spherical convention | `.molden` | Function `7` |
| Orbital composition | SCF/MCSCF `molden` | `.molden` | Function `8` |
| Bond order | SCF `molden` | `.molden` | Function `9` |
| DOS/PDOS | SCF `molden` with orbital energies | `.molden` | Function `10` |
| UV-Vis spectrum | BDF TDDFT output with excitation energies/oscillator strengths; Multiwfn may need supported excited-state data format | `.out`, `.molden`, or transformed data depending on content | Function `11`; verify compatibility |
| Excited-state hole-electron/CT analysis | Need transition density or supported excited-state information; BDF support must be verified case by case | supported file, possibly transformed | Function `18`; do not promise without checking files |
| NCI/RDG weak interaction | Need wavefunction/density grid compatible with Multiwfn | `.molden` or cube | Function `20` |

## Useful Multiwfn Menu Shortcuts / Multiwfn 菜单速查

From the external Multiwfn skill:

```text
0  structure and orbital viewing
5  spatial grid data / cube generation
7  population analysis
8  orbital composition analysis
9  bond order analysis
10 DOS/PDOS
11 spectra
18 excited-state analysis
20 RDG/NCI weak interaction visualization
```

Common charge/bond analyses:

```text
7 -> Mulliken/Hirshfeld/ADCH charges
8 -> orbital composition by atom/fragment
9 -> Mayer/Wiberg bond order
10 -> DOS/PDOS
20 -> RDG/NCI
```

Exact menu prompts can vary by Multiwfn version; if automating, test interactively once and save the keystroke sequence.

## Automation Pattern / 自动化模式

Use a generated input file or piped menu commands only after confirming the menu sequence:

```bash
Multiwfn case.molden
```

Example skeleton for a non-interactive charge analysis:

```bash
printf "7\n1\n1\nq\n" | Multiwfn case.molden > mulliken.log 2>&1
```

Example skeleton for bond order:

```bash
printf "9\n1\n1\nq\n" | Multiwfn case.molden > bondorder.log 2>&1
```

Do not run long Multiwfn jobs or huge cube generation without confirming target orbitals, grid spacing, and output directory.

## Orbital Index Caution / 轨道编号注意

HOMO/LUMO indices depend on electron count, spin treatment, and whether the file stores alpha/beta orbital sets. For closed-shell RHF/RKS:

```text
HOMO roughly = number_of_electrons / 2
LUMO roughly = HOMO + 1
```

For UHF/UKS, open-shell, SOC, MCSCF, or localized orbital files, do not infer blindly. Inspect orbital list/occupations first in Multiwfn or BDF output.

## BDF TDDFT And Spectra / BDF TDDFT 与光谱

BDF TDDFT outputs can contain excitation energies, oscillator strengths, SOC/spin-flip information, and root labels, but Multiwfn compatibility depends on the exact file produced.

For a robust workflow:

1. Run BDF TDDFT and save the text output.
2. Parse excitation energies and oscillator strengths from BDF output if Multiwfn cannot read them directly.
3. Use Multiwfn Function `11` only when the input file contains a format Multiwfn recognizes for spectrum plotting.
4. For hole-electron, charge-transfer, NTO, or excited-state density analysis, first verify whether BDF produced a Molden/cube/transition-density-like file Multiwfn can read.

If direct Multiwfn ingestion fails, still use BDF output parsing plus a small plotting script for UV-Vis spectra.

## Citation / 引用

When reporting Multiwfn-based analysis, remind the user to cite Multiwfn:

```text
Tian Lu, Feiwu Chen, J. Comput. Chem. 33, 580 (2012).
Tian Lu, J. Chem. Phys. 161, 082503 (2024).
```

Avoid overclaiming: also cite BDF and the underlying electronic-structure method as appropriate.

## Safety / 安全

- Never overwrite `.molden`, `.cube`, `.cub`, or analysis logs unless requested.
- For large systems, cube/RDG/NCI generation may be slow and disk-heavy; ask before running.
- If the user asks for publication-quality plots, keep raw analysis logs and generated cube files traceable to the BDF input and BDF version.
