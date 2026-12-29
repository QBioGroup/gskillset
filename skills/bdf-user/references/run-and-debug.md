# Run And Debug BDF Inputs / 运行和调试 BDF 输入

> Environment placeholders such as `${BDF_SOURCE}` are resolved from the active project/environment. They are not defaults and must not be guessed or persisted as machine-specific paths.


Use `bdf-autotest` for regression test orchestration. Use this reference for a single user input.

自动化回归测试用 `bdf-autotest`；单个用户输入的运行和调试看本文。

## Resolve Runtime From The Active Project / 从当前项目解析运行环境

Do not store a preferred BDF installation, Python environment, host, or work directory in this reference. Obtain the runtime from the active project, environment variables, scheduler script, user instruction, or an explicitly selected `bdfrc`. If more than one installation is plausible, stop and ask which one is intended.

Before execution, verify at minimum:

```text
selected BDFHOME
actual driver under that BDFHOME
bdfrc location and BDFHOME recorded there, if used
BDF_TMPDIR and work directory
Python executable, if the selected driver requires one
thread/process settings
```

## Run A Single Input / 运行单个输入

For a single user calculation, prefer the runtime procedure defined by the active project. Do not assume a particular autotest repository or Conda environment.

Direct run pattern:

```bash
export BDFHOME=/path/from/current/project
export BDF_TMPDIR=/tmp/bdf-$USER-$$
mkdir -p "$BDF_TMPDIR"
cd <workdir>
"${PYTHON:-python}" "$BDFHOME/sbin/bdfdrv.py" -r case.inp
```

Manual standalone pattern:

```bash
export BDFHOME=/path/to/bdf-pkg-full
export BDF_WORKDIR=./
export BDF_TMPDIR=/tmp/bdf-$USER-$$
ulimit -s unlimited
ulimit -t unlimited
export OMP_NUM_THREADS=4
export OMP_STACKSIZE=1024M
"$BDFHOME/sbin/bdfdrv.py" -r case.inp
```

Runtime variables:

- `BDFHOME`: installed BDF directory, required.
- `BDF_WORKDIR`: working directory for the current task; normally set automatically or `./`.
- `BDF_TMPDIR`: cache/temp directory, required.
- `BDFTASK`: task stem inferred from `case.inp`; normally set automatically.

For PBS or Slurm, keep the same BDF variables inside the scheduler script and set `OMP_NUM_THREADS` consistently with allocated cores.

## Debug Checklist / 排查清单

If a run fails:

1. Check the `.log` and `.err` files in the workdir.
2. Find the last started and ended module:

```bash
rg -n "Start running module|End running module|Fatal|Error|Traceback|CHECKDATA" case.log
```

3. Check whether required same-stem support files are present, such as `.extcharge`.
4. Check `BDFHOME`, `BDF_TMPDIR`, `OMP_NUM_THREADS`, and `OMP_STACKSIZE`.
5. If comparing to regression references, inspect generated `.check` vs reference `.check`.
6. If the run ends with segmentation fault, check stack limits and OpenMP stack: `ulimit -s`, `OMP_STACKSIZE`, and any higher-priority `KMP_STACKSIZE` or `GOMP_STACKSIZE`.
7. If SCF did not converge, do not trust the printed energy as a final result; use it only to diagnose the trend.

中文：

1. 先看 `.log` 和 `.err`。
2. 找最后运行的 BDF module。
3. 检查同名前缀辅助文件是否齐全。
4. 检查环境变量。
5. 回归测试再比较 `.check`。
6. 如果是 segmentation fault，检查 `ulimit -s`、`OMP_STACKSIZE`，以及优先级更高的 `KMP_STACKSIZE` 或 `GOMP_STACKSIZE`。
7. 如果 SCF 未收敛，不要把最后打印的能量当成正式结果，只用于判断震荡和趋势。

## Common Input-Level Problems / 常见输入层问题

- Wrong charge or spin multiplicity / 电荷或自旋错误。
- Basis not available for an element / 元素缺基组。
- Method incompatible with spin or requested property / 方法与自旋或性质不兼容。
- Missing module settings for excited states, SOC, solvent, or active spaces / 缺少激发态、SOC、溶剂或活性空间设置。
- Traditional input has missing `$END` or module order errors / 传统输入缺 `$END` 或模块顺序错误。

## Restart And SCF Convergence / 重启与 SCF 收敛

Restart patterns from the manual:

- SCF single point: add `guess/readmo` in `$scf` and rerun, using the previous `.scforb` as the initial orbital file.
- TDDFT: combine SCF `guess/readmo` with TDDFT `iguess` settings, but only if the previous task saved excitation vectors.
- Geometry optimization: add `restart` in `$compass`.
- Numerical frequency: add `restarthess` in `$bdfopt`.

Common SCF convergence remedies:

```text
$scf
vshift
0.2
damp
0.7
maxiter
200
$end
```

Then escalate carefully if needed:

- Increase `vshift` gradually if large oscillations persist; avoid using an excessively large value as the first attempt.
- Increase `damp` toward but below `1.0` when density oscillation is obvious.
- Try `NoDIIS` or `NoSMH` only after simpler controls fail.
- For numerical-grid noise, try a finer DFT grid; keep all compared calculations on the same grid.
- For near-linear-dependent basis issues, adjust `checklin/tollin` only with caution because energies become less comparable.
- If one attempt improves convergence but does not finish, use `guess/readmo` from that attempt for the next one.
