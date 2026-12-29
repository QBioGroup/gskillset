---
name: bdf-autotest
description: Operate and maintain the BDF Auto Test Framework for local and remote BDF package automation. Use when Codex needs to configure machine profiles, connect to one or more hosts, configure BDF autotest YAML, run or debug git/setup/make/test workflows, run smoke/core/full regression tests, run a single BDF input or single regression test, compare reports across machines, inspect CHECKDATA mismatches, analyze failures, or configure SSH/server/scheduler access. 支持中文使用场景：配置本机或多台远程服务器、运行/排查 BDF 编译和回归测试、比较多机器报告、分析数值差异。
---

# BDF AutoTest / BDF 自动化测试

Use this skill for the BDF automated regression framework on local or remote machines.

使用本技能处理本机或远程机器上的 BDF 自动化回归测试框架。

Use the framework checkout in the active project. Identify its root by locating `src/orchestrator.py` and `config/config.yaml.example`.

使用当前项目中的 BDF AutoTest 仓库，通过 `src/orchestrator.py` 和 `config/config.yaml.example` 确认其根目录。

## Language / 语言

Respond in the user's language. If the user asks in Chinese, explain configuration, remote access, failure causes, and next steps in Chinese while keeping commands and config keys unchanged.

按用户语言回答。用户用中文提问时，用中文解释配置、远程访问、失败原因和下一步；命令、路径、配置键名保持原样。

## Environment Contract / 环境约定

Do not assume the actual BDF source checkout or remote repository from examples.

不要从示例配置里假设真实 BDF 源码路径或远程仓库。

Before running any workflow that clones, pulls, builds, or tests BDF, choose a machine profile first. A machine profile may be local macOS, a Linux server, an HPC login node plus scheduler, or any other host.

运行任何 clone、pull、build、test 前，先选择 machine profile。一个 machine profile 可以是本机 macOS、Linux 服务器、HPC 登录节点加调度系统，或其他机器。

运行任何 clone、pull、build、test 前必须确认：

1. Check whether `config/config.yaml` exists.
2. Read required values from it:

```yaml
git:
  remote_url: ...
  branch: ...
  local_path: ...
build:
  build_dir: ...
```

3. Treat `git.local_path` as the BDF source tree.
4. Treat `<git.local_path>/<build.build_dir>/bdf-pkg-full` as `BDFHOME` after `make install`.
5. If `config/config.yaml` is missing or still contains placeholders such as `ssh://user@host:port/path/to/bdf-pkg` or `./package_source`, ask the user for the real values before running.
6. If there are multiple machines, read `references/machine-profiles.md` first.
7. If BDF source or tests live on a remote server, read `references/remote-access.md` first.
8. If the user only wants framework code explanation or edits, BDF source configuration is not required.

中文要点：

- `git.local_path` 是真实 BDF 源码目录。
- `build.build_dir` 是源码目录下的构建目录，通常是 `build`。
- 安装后的 BDF 运行目录是 `<git.local_path>/<build.build_dir>/bdf-pkg-full`。
- 没有真实 `config/config.yaml` 时，先让用户配置，不要直接跑。

## User Configuration Flow / 用户配置流程

Collect only values needed for the requested operation. Keep secrets out of chat; prefer SSH aliases, environment variables, and local credential stores.

只收集当前任务需要的配置。不要让用户在对话里粘贴密码、私钥或 API key；优先使用 SSH alias、环境变量和本地凭据。

For first-time local setup / 首次本地配置需要询问：

```text
BDF repository URL / BDF 远程仓库 URL
BDF branch / BDF 分支
local checkout path / 本地 BDF 源码路径
compiler family: gnu, intel, llvm / 编译器类型
math library: MKL or custom BLAS/LAPACK / 数学库配置
test profile/range: smoke, core, full, min/max / 测试范围
LLM analysis mode: simple or detailed / LLM 分析模式
```

For remote usage / 远程服务器使用需要询问：

```text
SSH target or alias / SSH 目标或别名
remote autotest framework path / 远程自动化测试框架路径
remote BDF source path / 远程 BDF 源码路径
BDF repository URL and branch / BDF 仓库和分支
module load or compiler setup commands / 编译环境加载命令
direct SSH or scheduler / 直接 SSH 运行还是调度系统
```

For multi-machine usage / 多机器使用需要询问：

```text
machine name / 机器名称
machine role / 机器用途：local, build, test, hpc
execution method / 执行方式：local shell, ssh, scheduler
framework path per machine / 每台机器上的 autotest 框架路径
BDF source path per machine / 每台机器上的 BDF 源码路径
Python/conda/module setup per machine / 每台机器的 Python、conda 或 module 环境
which profiles to run on which machine / 哪台机器跑 smoke/core/full/rest
where to collect reports / 报告回收到哪里
```

After collecting values, update `config/config.yaml`. If missing, copy `config/config.yaml.example` to `config/config.yaml` and replace placeholders.

收集信息后更新 `config/config.yaml`。如果文件不存在，先从 `config/config.yaml.example` 复制，再替换占位值。

## First Moves / 首步检查

1. Work from the framework project root, not its parent directory.
2. Run `git status --short` before editing and preserve user changes.
3. Confirm the environment contract before BDF operations.
4. Prefer `python3 -m src.orchestrator ...`.
5. Validate config before long runs:

```bash
python3 - <<'PY'
from src.config_loader import ConfigLoader
cfg = ConfigLoader("config/config.yaml").load()
print("config ok")
print("source:", cfg["build"]["source_dir"])
print("workdir:", cfg["compile"]["working_dir"])
PY
```

References / 参考：

- `references/configuration.md`: local config / 本地配置
- `references/machine-profiles.md`: local and multi-host setup / 本机与多机器配置
- `references/remote-access.md`: remote server / 远程服务器
- `references/triage.md`: failure triage / 失败排查

## Common Commands / 常用命令

Install dependencies only when needed / 仅在需要时安装依赖：

```bash
python3 -m pip install -r requirements.txt
```

Full workflow after real BDF paths are configured / 配好真实 BDF 路径后运行完整流程：

```bash
python3 -m src.orchestrator --config config/config.yaml
```

Skip git sync / 跳过仓库同步：

```bash
python3 -m src.orchestrator --config config/config.yaml --skip-git
```

Run tests against an existing build / 使用已有构建只跑测试：

```bash
python3 -m src.orchestrator --config config/config.yaml --skip-git --skip-build
```

Run smoke profile / 跑 smoke 小测试：

```bash
python3 -m src.orchestrator --config config/config.yaml --skip-git --skip-build --smoke
```

Run one regression test / 跑单个回归测试：

```bash
python3 -m src.orchestrator run-test test149 --config config/config.yaml
python3 -m src.orchestrator run-test 149 --config config/config.yaml
```

Run one `.inp` directly / 直接运行一个输入文件：

```bash
python3 -m src.orchestrator run-input /path/to/case.inp --config config/config.yaml
```

Compare latest reports / 比较最近报告：

```bash
python3 -m src.orchestrator compare --reports-dir ./reports -n 2
```

## Multi-Machine Model / 多机器模型

Use machine profiles when the user wants to run BDF AutoTest on more than one machine, compare local and remote behavior, or keep separate configs for macOS/Linux/HPC.

当用户想在多台机器上运行 BDF AutoTest、比较本机和远程行为，或同时维护 macOS/Linux/HPC 配置时，使用 machine profile。

Core rule / 核心规则：

```text
one machine profile = one execution environment + one framework path + one BDF source path + one config.yaml
```

Typical flow / 典型流程：

1. Select machine(s): local, remote alias, or scheduler target / 选择机器。
2. Validate SSH/local access and paths / 验证连接和路径。
3. Validate each machine's `config/config.yaml` / 验证每台机器的配置。
4. Run profile on selected machines: smoke, core, rest, full / 在指定机器运行测试范围。
5. Pull or read reports and summarize per machine / 汇总各机器报告。

Read `references/machine-profiles.md` before planning multi-machine work.

规划多机器任务前先读 `references/machine-profiles.md`。

## Workflow Model / 流程模型

1. `GitManager.sync()` updates `git.local_path` / 更新 BDF 源码。
2. `BuildManager.run()` runs setup from BDF source, removes build dir unless `preserve_build: true`, writes `build/setup.log` / 执行 setup。
3. `CompileManager.run()` runs make inside `git.local_path/build.build_dir`, writes `make.log`, fixes installed Python shebangs / 执行 make/install。
4. `TestRunner.run_all()` discovers tests, copies input/support files to `build/check`, runs BDF, extracts `CHECKDATA`, compares references / 执行回归测试和对比。
5. `ReportGenerator.generate()` writes HTML/JSON reports and structured error events / 生成报告和错误事件。

Exit codes / 退出码：

```text
0 success / 成功
1 git/config/orchestration failure / 仓库、配置或流程失败
2 setup failure / setup 失败
3 compilation failure / 编译失败
4 one or more tests failed / 测试失败
130 interrupted / 中断
```

## Editing Guidance / 修改建议

- Keep path semantics simple: `git.local_path` is BDF source; `build.build_dir` is relative to it; `compile.working_dir` is derived.
- Do not hand-edit generated reports unless requested.
- Add CHECKDATA tolerances in `src/result_comparator.py` only with a BDF-domain reason.
- When changing test execution, check support-file copying, `BDFHOME`, `BDF_TMPDIR`, OpenMP variables, and `build/check` assumptions.
- After code changes, run focused validation first, then smoke if a local/remote BDF package exists.

中文：

- 不要手动维护 `compile.working_dir`，它由 `git.local_path/build.build_dir` 推导。
- 不要为了让测试通过随意放宽数值容差。
- 改测试执行逻辑时重点检查支持文件复制、环境变量和工作目录。
