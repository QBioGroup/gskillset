# Traditional BDF Input / 传统 BDF 输入

> Environment placeholders such as `${BDF_SOURCE}` are resolved from the active project/environment. They are not defaults and must not be guessed or persisted as machine-specific paths.


Use this for regression-style inputs under:

```text
${BDF_SOURCE}/tests/input/test*.inp
```

Traditional input is the manual's advanced input format. Each calculation module starts with `$MODULE` and ends at the next `$END`. Lines beginning with `%` are shell commands, usually for moving intermediate files between `BDF_WORKDIR`, `BDF_TMPDIR`, and the current task name `BDFTASK`.

传统输入对应手册里的 advanced input。每个计算模块从 `$MODULE` 开始，到后续第一个 `$END` 结束。以 `%` 开头的行是 shell 命令，常用于在 `BDF_WORKDIR`、`BDF_TMPDIR` 和当前任务名 `BDFTASK` 之间复制中间文件。

## Common Module Order / 常见模块顺序

```text
$COMPASS
...
$END

$XUANYUAN
...
$END

$SCF
...
$END

$TDDFT / $MCSCF / $MRCI / $GRAD / $BDFOPT ...
...
$END
```

Manual module map / 手册模块功能速记：

- `AUTOFRAG`: automatic fragmentation for IOI-SCF/FLMO style workflows; when used, it appears before `COMPASS`.
- `COMPASS`: molecular structure, basis set, and symmetry preprocessing.
- `XUANYUAN`: one- and two-electron integral calculation.
- `SCF`: Hartree-Fock and Kohn-Sham self-consistent field.
- `TDDFT`: time-dependent DFT excited-state calculation.
- `BDFOPT`: geometry optimization driver.
- `GRAD` / `RESP`: gradients for HF/KS/TDDFT-related workflows.
- `LOCALMO`, `EXPANDMO`, `MP2`, `NMR`, `ELECOUP`: localization, orbital expansion, perturbation, NMR, and transfer/coupling tasks.

In ordinary single-point or optimization jobs, expect `COMPASS -> XUANYUAN -> SCF` as the core sequence. Optimization drivers may call integral, SCF, and gradient modules repeatedly.

## Minimal SCF Example / 最小 SCF 示例

```text
$COMPASS
Title
 CH2 Molecule test run, cc-pvqz
Basis
 cc-pvqz
Geometry
 C     0.000000        0.00000        0.31399
 H     0.000000       -1.65723       -0.94197
 H     0.000000        1.65723       -0.94197
End geometry
UNIT
 Bohr
SAORB
Check
$END

$XUANYUAN
$END

$SCF
RHF
Occupied
3  0  1  0
$END
```

## MCSCF Gradient Example / MCSCF 梯度示例

```text
$MCSCF
close
 1 0 0 0
active
 2 0 0 0
actel
 2
spin
 1
symmtry
 1
Roots
 1 1
 1
gugaci
grad
$END

$grad
$end
```

## Editing Rules / 修改规则

- Preserve `$MODULE` / `$END` boundaries.
- Preserve module order unless the user specifically asks to restructure.
- Keep symmetry occupation arrays aligned with molecular symmetry and method.
- For regression inputs, compare generated `CHECKDATA` against `tests/check/testNNN.check`.
- If the input is failing after a module ends, inspect the next requested module and output log.

中文：

- 保持 `$MODULE` 和 `$END` 边界。
- 不随意改模块顺序。
- 对称性占据数组必须和分子对称性、方法一致。
- 回归测试输入要和 `tests/check/testNNN.check` 对比。
- 如果某模块结束后失败，检查下一个模块请求和日志。

## Useful Search Commands / 常用搜索

Find examples by module:

```bash
rg -n "\\$TDDFT|\\$MCSCF|\\$MRCI|\\$BDFOPT|\\$GRAD" ${BDF_SOURCE}/tests/input
```

Find examples by keyword:

```bash
rg -n "solvent|pcm|soc|nroots|spin|active|opt|freq" ${BDF_SOURCE}/tests/input ${BDF_SOURCE}/tests/easyinput
```
