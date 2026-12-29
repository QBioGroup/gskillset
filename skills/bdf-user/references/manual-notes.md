# BDF Manual Notes / BDF 手册摘记

> Environment placeholders such as `${BDF_SOURCE}` are resolved from the active project/environment. They are not defaults and must not be guessed or persisted as machine-specific paths.


These notes summarize the 2022 edition of the BDF manual. Check syntax against the examples and documentation for the selected BDF version. Use `BDF_MANUAL_PDF` if the user supplies a local copy, or consult the [online BDF manual](https://bdf-manual.readthedocs.io/en/latest/).

Manual version label:

```text
BDF-Manual, 2022-03-09 PDF build
```

The PDF does not state a semantic version number on the first page or in metadata. Use the PDF date/build label when citing or comparing manual revisions.

## Input Formats / 输入格式

BDF has three input styles:

- Easy input: recommended for beginners and most standard calculations.
- Advanced input: explicit `$MODULE ... $END` blocks with exact module control.
- Mixed input: EasyInput header and geometry plus advanced module blocks after `End geometry`.

Keyword case rule:

- BDF module names, keywords, and most keyword values are case-insensitive.
- File names, shell commands, and environment variables are case-sensitive.

## Easy Input Blocks / EasyInput 三段结构

```text
#! task-name-or-description
method/basis calculation-type options

Geometry
...
End geometry
```

- First block: a single `#!` line.
- Second block: command control lines before `Geometry`; keywords may span multiple lines and comments may follow `#`.
- Third block: molecular geometry between `Geometry` and `End geometry`.

Default coordinate unit is Angstrom. Use `unit=Bohr` in EasyInput or `Unit / Bohr` in `COMPASS` when coordinates are in Bohr.

## Advanced And Mixed Input / 高级与混合输入

Advanced input is module-driven:

```text
$compass
...
$end

$xuanyuan
$end

$scf
...
$end
```

Mixed input appends module blocks after an EasyInput `Geometry` block. Module-level keywords appended this way have the highest priority for the target module. Use this style for concise files needing exact controls such as SCF convergence settings, `molden`, TDDFT memory, SOC submodule settings, restart, or solvent details.

Lines beginning with `%` are shell commands. They are often used to copy `.scforb`, `.inporb`, or other intermediate files between `BDF_WORKDIR`, `BDF_TMPDIR`, and the current `BDFTASK`.

## Molecular Structure / 分子结构

Supported geometry styles:

- Cartesian coordinates: `Element x y z`.
- Internal coordinate / Z-matrix style.
- External coordinate file, when supported by the selected input mode.

When generating new input, keep geometry formatting simple and explicit. Do not guess coordinates unless the user asks for a template or a placeholder.

## Runtime / 运行

Required or important environment variables:

- `BDFHOME`: installed BDF directory.
- `BDF_TMPDIR`: temporary/cache directory for runtime files.
- `BDF_WORKDIR`: execution/work directory, often automatic or `./`.
- `BDFTASK`: task stem inferred from the input file.
- `OMP_NUM_THREADS`: OpenMP thread count.
- `OMP_STACKSIZE`: OpenMP stack per thread; total stack-like memory scales with thread count.

Typical direct command:

```bash
$BDFHOME/sbin/bdfdrv.py -r case.inp
```

The manual examples redirect standard output to `.out`; in this Codex setup, prefer the existing `bdf-autotest` single-input wrapper when running user cases.

## Output Files / 输出文件

For a simple SCF job, expect files such as:

- `.out`: readable standard output.
- `.chkfil`: binary checkpoint/inter-module data.
- `.scforb`: readable SCF orbital information, useful for restart and initial guesses.

## Restart / 断点续算

- SCF: use `guess/readmo` in `$scf` and reuse previous orbitals.
- TDDFT: use SCF `guess/readmo` plus TDDFT `iguess` only when excitation vectors were saved in the interrupted run.
- Geometry optimization: add `restart` in `$compass`.
- Numerical frequency: add `restarthess` in `$bdfopt`.

## SCF Convergence / SCF 收敛排查

Do not accept an unconverged SCF energy as a final result. The output may continue to print energy/orbital data after a non-convergence warning; treat it as diagnostic only.

Common causes:

- Small HOMO-LUMO gap causing occupation or orbital oscillation.
- DFT grid or integral threshold too loose, causing small numerical oscillations.
- Near-linear-dependent basis set, often visible as unrealistic energy or occupation.

Escalation order:

- Try better initial guess: `guess=Hcore`, `guess=readmo`, or a related converged system.
- Add modest `vshift`, then increase gradually if needed.
- Add `damp` below `1.0`; increase `maxiter` when using strong damping/shift.
- Try `NoDIIS` or `NoSMH` only after simpler controls fail.
- For DFT grid noise, use a finer grid and rerun all compared cases with the same grid.
- For basis linear-dependence issues, adjust `checklin/tollin` cautiously.

Mixed-input example for convergence controls:

```text
#! bdf.sh
B3lyp/def2-SVP

Geometry
...
End geometry

$scf
vshift
0.2
damp
0.7
maxiter
200
$end
```

## Memory And Stack / 内存与栈

Segmentation faults are often caused by stack limits. Check:

```bash
ulimit -s
```

and set, when allowed:

```bash
ulimit -s unlimited
export OMP_STACKSIZE=1024M
```

If `KMP_STACKSIZE` or `GOMP_STACKSIZE` is set, it may override `OMP_STACKSIZE`.
