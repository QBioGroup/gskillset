# BDF EasyInput Reference / EasyInput 参考

> Environment placeholders such as `${BDF_SOURCE}` are resolved from the active project/environment. They are not defaults and must not be guessed or persisted as machine-specific paths.


Source docs / 来源文档：

```text
${BDF_SOURCE}/doc/easyinput_manual/
${BDF_SOURCE}/tests/easyinput/
${BDF_MANUAL_PDF}
```

## Basic Format / 基本格式

```text
#! bdf.sh
<method>/<basis> <calculation-type> [options]

Geometry
<Element>  <x>  <y>  <z>
...
End geometry
```

Manual rules / 手册规则：

- The first line starts with `#!` and is a reserved task/description line.
- The command control block starts on line 2 and ends before `Geometry`.
- Command keywords and BDF module keywords are case-insensitive; file names, shell commands, and environment variables are case-sensitive.
- Blank lines outside `Geometry ... End geometry` are optional, but useful for readability.
- `Geometry ... End geometry` can use Cartesian coordinates, internal/Z-matrix-style coordinates, or coordinates read from a separate file.
- Coordinate units default to Angstrom. Use `unit=Bohr` in EasyInput control lines when coordinates are in Bohr.

中文：

- 第一行以 `#!` 开头，是任务名或说明行。
- 第二行开始到 `Geometry` 前是控制行，可跨多行。
- BDF 关键词通常不区分大小写；文件名、shell 命令、环境变量区分大小写。
- `Geometry ... End geometry` 之外的空行可省略，但建议保留。
- 几何可以用 Cartesian、内坐标/Z-matrix 风格，或外部坐标文件。
- 坐标默认单位是 Angstrom；Bohr 坐标要在控制行写 `unit=Bohr`。

Examples / 示例：

```text
#! bdf.sh
HF/3-21G opt

Geometry
O  0.000000000   0.000000000    0.369372944
H  0.000000000  -0.783975899   -0.184686472
H  0.000000000   0.783975899   -0.184686472
End geometry
```

## Methods / 方法

Common method patterns:

```text
hf/sto-3g
rhf/sto-3g
uhf/sto-3g
b3lyp/6-31g*
rks/b3lyp/6-31g*
uks/b3lyp/6-31g*
tddft/b3lyp/6-31g*
tda/tddft/b3lyp/6-31g*
mp2/cc-pvdz
ccsd/cc-pvdz
ccsd(t)/cc-pvtz
mcscf/6-31g*
```

中文选择提示：

- 闭壳层单重态：`RHF` 或 `RKS/DFT`
- 自由基或开壳层：`UHF` 或 `UKS`
- 激发态：`TDDFT`、`TDHF`、`TDA`
- 高精度单点：`MP2`、`CCSD`、`CCSD(T)`
- 多参考问题：`MCSCF`

## Calculation Types / 计算类型

```text
energy   single point, default / 单点，默认
grad     gradient / 梯度
opt      geometry optimization / 几何优化
optts    transition-state optimization shortcut / 过渡态优化
freq     frequency / 频率
optfreq  optimize then frequency / 优化加频率
scan     potential-energy scan / 势能面扫描
scanopt  scan with optimization / 扫描优化
irc      intrinsic reaction coordinate / 反应路径
```

## Module Setting / 模块设置

Use this when EasyInput needs extra module keywords:

```text
Module Setting
  $SCF
    scfconv 1e-8
    maxscf 100
  $End
End Setting
```

TDDFT/SOC-style example:

```text
#! bdf.sh
B3lyp/TDDFT-SOC/3-21G nroots=10 nosymm

Geometry
O  0.000000000   0.000000000    0.369372944
H  0.000000000  -0.783975899   -0.184686472
H  0.000000000   0.783975899   -0.184686472
End geometry

$tddft-2
memjkop
 1024
$end

$tddft-3
imatsoc
 2
0 0 0 2 1 1
0 0 0 3 1 1
$end
```

When using `Module Setting`, prefer the documented wrapper format. Existing test examples may use older direct `$module` blocks; preserve that style when editing tests.

使用 `Module Setting` 时优先使用手册格式。已有测试例子可能直接写 `$module`，修改测试时保持原风格。

## Mixed Input / 混合输入

The full BDF manual also documents mixed input: keep the EasyInput header and `Geometry` block, then append one or more traditional `$module ... $end` blocks after `End geometry`.

Use mixed input when a concise file needs exact module-level controls:

```text
#! bdf.sh
B3lyp/3-21G iroot=4

Geometry
O 0.00000 0.00000 0.36827
H 0.00000 -0.78398 -0.18468
H 0.00000 0.78398 -0.18468
End geometry

$scf
Charge
1
molden
$end
```

Module keywords appended this way have the highest priority for that module. If a command-line option and a later module block disagree, treat the module block as the intentional override and mention it to the user.

混合输入适合“主体简单、局部精确控制”的任务。`End geometry` 后追加的 `$module ... $end` 对该模块优先级最高；如果它和控制行冲突，应把模块块视为有意覆盖，并在解释中说明。

## Read More / 继续阅读

Open these only when needed:

```text
02_basic_format.md
03_basis_sets.md
04_calculation_types.md
05_geometry.md
06_optional_parameters.md
07_module_setting.md
08_solvent_models.md
08_examples.md
09_advanced_options.md
10_troubleshooting.md
```

For users coming from PySCF, ORCA, Gaussian, or another quantum chemistry package, also read:

```text
cross-software-mapping.md
```

Use it to translate task intent, spin conventions, restart ideas, and analysis workflows into BDF style.

For BDF output analysis with Multiwfn, Molden, cube files, charges, bond orders, DOS/PDOS, spectra, or RDG/NCI, read:

```text
multiwfn-analysis.md
```
