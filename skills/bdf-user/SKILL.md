---
name: bdf-user
description: Write, review, explain, run, and debug BDF quantum-chemistry inputs and calculations. Use for BDF .inp creation or review, method/basis/calculation-type choices, EasyInput/traditional/mixed input, runtime diagnosis, restart/convergence guidance, and BDF output analysis. Machine paths, project state, credentials, and installation locations must come from the active project/environment, not this skill.
---

# BDF User / BDF 输入文件使用

Skill implementation version / 技能实现版本：

```text
bdf-user 0.7.0-review
Updated: 2026-10-13
Status: REVIEW — structurally audited; runtime/version regression validation pending
Manual baseline: BDF-Manual, 2022-03-09 PDF build
```

Use this skill for user-facing BDF calculations and `.inp` files. Keep `bdf-autotest` for automated regression testing and multi-machine orchestration. Use a separate `bdf-qmmm` skill for BDF/QM-MM and `bdfqmmm` workflows.

本技能用于写、改、解释和诊断 BDF `.inp` 及计算；自动化回归测试使用 `bdf-autotest`，BDF/QM-MM 与 `bdfqmmm` 工作流使用独立的 `bdf-qmmm` Skill。

## Environment Resolution / 环境解析

This skill contains **no machine-specific BDF path, Python path, repository path, account, host, or project directory**. Resolve them from the active project and runtime environment.

Before running BDF, inspect the current project/environment for the selected runtime and verify `BDFHOME`, driver location, temporary/work directories, and executable Python where relevant. If multiple BDF installations exist and the project does not identify one, ask the user rather than choosing a remembered path.

If `bdfrc`, environment variables, and the explicitly selected runtime disagree, report the mismatch. Prefer an explicit current project configuration over historical or remembered locations. Never encode a newly discovered local path back into this reusable skill.

项目专属的 BDF 源码目录、安装目录、Python 环境、服务器、账号和工作目录均由当前项目提供，不写入通用 Skill。若存在多个安装且项目未指定，先询问用户，不根据历史记忆自行选择。

## Language / 语言

Respond in the user's language. For Chinese requests, explain chemistry choices and BDF syntax in Chinese while keeping BDF keywords, file paths, and commands literal.

按用户语言回答。中文问题用中文解释化学选择和 BDF 语法；BDF 关键词、路径和命令保持原样。

## First Moves / 首步

1. Determine whether the user wants EasyInput or traditional module-style input.
2. If not specified, prefer EasyInput for new user-facing inputs.
3. Ask only for missing chemistry facts:

```text
molecule or coordinates / 分子或坐标
charge and spin multiplicity / 电荷和自旋多重度
method and basis / 方法和基组
calculation type / 计算类型
special needs: solvent, excited states, SOC, optimization, scan, MCSCF active space
```

4. For examples or syntax, read `references/easyinput.md` first.
5. For manual-derived rules on input formats, runtime, restart, and SCF convergence, read `references/manual-notes.md`.
6. If the user mentions ORCA, PySCF, Gaussian, another quantum chemistry package, or asks to translate concepts/input, read `references/cross-software-mapping.md`.
7. If the user asks to analyze BDF output, orbitals, charges, bond orders, spectra, NCI/RDG, cube files, Molden files, or Multiwfn, read `references/multiwfn-analysis.md`.
8. For regression examples or advanced controls, read `references/traditional-input.md`.
9. For local documentation locations, read `references/manual-index.md`.
10. For running a prepared input, read `references/run-and-debug.md`.

## Input Style Decision / 输入风格选择

Prefer EasyInput when:

- The user asks for a new calculation input.
- The task is standard HF/DFT/TDDFT/MP2/CC/MCSCF energy, grad, opt, freq, optfreq, scan, or solvent setup.
- The user wants a compact readable file.

优先 EasyInput 的场景：

- 用户要新写输入文件。
- 常规单点、梯度、优化、频率、激发态、溶剂、扫描等任务。
- 用户希望输入文件简洁易读。

Prefer traditional module input when:

- The user provides or asks about `$COMPASS`, `$XUANYUAN`, `$SCF`, `$MCSCF`, `$TDDFT`, `$GRAD`, `$BDFOPT`, etc.
- The task needs exact regression-test compatibility.
- The user needs low-level module keywords not expressible in EasyInput.

优先传统模块式输入的场景：

- 用户给出或询问 `$COMPASS/$SCF/$TDDFT` 等模块。
- 需要和回归测试输入完全一致。
- 需要 EasyInput 暂不覆盖的底层关键词。

Prefer mixed input when:

- The calculation is naturally EasyInput but needs one or two exact module controls.
- The user wants concise input plus precise SCF, TDDFT, solvent, SOC, memory, restart, or convergence settings.
- You need to override an EasyInput setting with a module keyword intentionally.

优先混合输入的场景：

- 计算主体适合 EasyInput，但需要少量模块级精确控制。
- 用户既要简洁输入，也要控制 SCF、TDDFT、溶剂、SOC、内存、重启或收敛参数。
- 需要有意识地用模块关键词覆盖 EasyInput 控制行设置。

## EasyInput Skeleton / EasyInput 骨架

```text
#! bdf.sh
<method>/<basis> <calculation-type>

Geometry
<Element>  <x>  <y>  <z>
...
End geometry
```

`energy` is default and may be omitted. Other calculation types should be explicit: `grad`, `opt`, `optts`, `freq`, `optfreq`, `scan`, `scanopt`, `irc`.

`energy` 是默认计算类型，可省略。其他类型如 `grad/opt/freq/optfreq/scan` 应明确写出。

## Traditional Module Skeleton / 传统模块式骨架

```text
$COMPASS
Title
 ...
Basis
 ...
Geometry
 ...
End geometry
$END

$XUANYUAN
$END

$SCF
RHF
$END
```

Traditional inputs are powerful but fragile. Preserve module order and keyword spelling when editing existing regression examples.

传统输入功能强但更脆弱。修改回归测试例子时尽量保持模块顺序和关键词拼写。

## Mixed Input Skeleton / 混合输入骨架

```text
#! bdf.sh
<method>/<basis> <calculation-type> [options]

Geometry
...
End geometry

$SCF
  <module keyword>
  <value>
$END
```

In mixed input, module blocks after `End geometry` have the highest priority for their module. Use this deliberately and explain any override.

混合输入中，`End geometry` 后面的模块块对相应模块具有最高优先级。使用覆盖时要明确说明原因。

## Safety / 安全边界

- Treat current project files, installed-version help/output, and current BDF documentation/examples as stronger evidence than remembered syntax or this skill.
- Separate verified observations from interpretation and unverified hypotheses when diagnosing failures.
- Do not persist project-specific paths or transient environment state into this reusable skill.

- Do not invent coordinates, charge, multiplicity, active spaces, or excited-state settings when they matter scientifically; ask or mark assumptions.
- Do not overwrite user input files unless requested.
- If generating a runnable file, include a short explanation of method, basis, charge/spin assumptions, and expected command.
- For expensive calculations, suggest a smaller basis or smoke test first.
- When translating from ORCA, PySCF, Gaussian, or another package, translate the chemistry intent first and then verify the BDF syntax against BDF manuals/examples. Do not assume option names are one-to-one.

中文：

- 不要随意编造坐标、电荷、自旋、多组态活性空间或激发态设置。
- 不要擅自覆盖用户输入文件。
- 生成可运行输入时，说明方法、基组、电荷/自旋假设和运行命令。
- 对昂贵计算，先建议小基组或小算例试跑。
- 从 ORCA、PySCF、Gaussian 等软件迁移时，先翻译化学意图，再用 BDF 手册和例子确认语法；不要假设关键词一一对应。
