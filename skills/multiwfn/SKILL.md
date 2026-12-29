---
name: multiwfn
description: Analyze quantum-chemistry wavefunctions with Multiwfn. Use for orbitals, charges, MK/CHELPG/RESP fitting, spectra, topology, and real-space grids when the user intends to use Multiwfn or provides a suitable wavefunction file.
---

# Multiwfn 波函数分析

使用 Multiwfn 对波函数文件做可复现的分析。先确认用户目标、输入文件类型、Multiwfn 版本和输出目录，再运行与目标对应的菜单流程。菜单提示和选项可能随版本变化；批处理前先从当前版本说明书或一次交互运行中确认完整按键序列。

## 首步检查

1. 确认输入文件存在并识别格式；常见格式包括 Molden、fchk/fch、wfn/wfx、cube/cub、xyz。不同功能要求不同信息，不能只凭扩展名断言可用。
2. 确认可执行文件：`command -v Multiwfn`、`command -v multiwfn`，以及用户明确给出的路径。不要把其它机器上的安装路径当成本机路径。
3. 从启动横幅读取实际版本，按[安装与手册定位](references/manual-and-runtime.md)核实功能和菜单。
4. 将新输出写到单独目录，避免覆盖波函数、Molden、cube 或已有分析日志。
5. 记录输入文件、程序版本、关键菜单选项和生成文件。报告数值时说明电荷/自旋、方法、基组和网格设置等对结果有影响的上下文。

## 常见主菜单功能

以下为主菜单编号速查，不代表子菜单按键固定：

| 功能 | 主菜单 |
|---|---:|
| 结构与轨道信息 | 0、6 |
| 空间网格与 cube | 5 |
| 原子电荷/布居分析 | 7 |
| 轨道成分 | 8 |
| 键级 | 9 |
| DOS/PDOS | 10 |
| 光谱 | 11 |
| 分子表面性质 | 12 |
| 激发态分析 | 18 |
| 弱相互作用/RDG-NCI | 20 |

不要仅凭旧的菜单速查直接跑流程；打开相应版本的菜单提示核实子菜单，尤其是自动化和电荷拟合。

## BDF 文件

Multiwfn 通常不直接读取 BDF 的 `.chkfil` 或 `.scforb`。优先让 BDF 在 `$SCF` 中输出 Molden 文件，例如：

```text
$SCF
RHF
molden
$END
```

若需要更详细的轨道打印，可按 BDF 当前手册或测试例加入 `iprtmo 2`。检查实际生成的 `*.molden` 文件，将与目标计算状态对应的文件作为 Multiwfn 输入。不同模块可能生成不同后缀，例如 `.exporb.molden` 或 `.mcscf.molden`，以当前运行的输出清单为准。

Molden 输入可能受球谐/Cartesian AO、基组分量约定及文件写出精度影响。涉及 ESP 或电荷比较时，应检查 Multiwfn 的读取诊断、原子/基函数数目和电子数，确认文件表示符合预期。

## ESP、MK、CHELPG 与 RESP

电荷拟合必须明确用户要的是哪一种模型；Mulliken/Hirshfeld 等布居电荷不等同于 ESP 拟合电荷。

本技能的 RESP 基准按官方手册第 3.9.16 节处理，具体菜单交互应从当前安装版再次确认：

- 标准两阶段 RESP：第一阶段全原子自由拟合；第二阶段固定第一阶段中未选中的原子，只重拟合规定的 sp3/亚甲基碳及其氢，并对相应 CH3/CH2 氢施加等价约束。
- 手册参考参数：第一阶段超双曲 restraint `a=0.0005`，第二阶段 `a=0.001`，`b=0.1`；标准拟合的分子总电荷约束要与用户给定净电荷一致。
- MK 与 CHELPG 是不同的 ESP 点网格方法。MK 使用 vdW 半径倍数的分层表面网格；CHELPG 使用空间网格和自己的筛点规则。记录所选方法、半径、点密度/间距和约束选项。
- Multiwfn 可将 ESP 拟合点及势值导出，也可从外部点/ESP 数据进行普通 ESP 拟合或用给定电荷计算误差；这类接口不自动等价于标准两阶段 RESP。详见 `references/resp-validation.md`。
- 进行对照时必须确保比较的是相同几何、电子密度、网格点、总电荷、原子顺序、半径表和拟合约束。先比较同点 ESP，再比较完整拟合电荷；不能把不同网格得到的电荷差异直接归因于拟合器。

## 自动化

Multiwfn 可交互运行，也支持静默/命令行和批处理方式；按官方手册第 5.2、5.3 节构造输入。菜单子选项会变，先交互确认，再保存按键序列或脚本。将 stdout/stderr 保存到独立日志；检查正常退出、预期输出文件、拟合收敛状态以及原子电荷总和，不能只看退出码。

生成大 cube、密集网格或批量任务前，先估计输出规模和运行时间；避免意外覆盖已有结果。对只读的分子分析可直接运行，对昂贵或大量写文件任务按用户指定范围执行。

## 引用

若将 Multiwfn 结果用于报告或论文，按官方手册建议引用：

- Tian Lu and Feiwu Chen, *J. Comput. Chem.* **33**, 580–592 (2012), DOI: 10.1002/jcc.22885.
- Tian Lu, *J. Chem. Phys.* **161**, 082503 (2024), DOI: 10.1063/5.0216272.

同时按实际计算引用 BDF、电子结构方法及所用基组/网格来源。

## 参考文件

- [安装与手册定位](references/manual-and-runtime.md)
- [RESP、MK 与 CHELPG 的参数和验证方法](references/resp-validation.md)
