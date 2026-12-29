# BDF AutoTest Remote Access Reference / 远程访问参考

Use this when BDF source, compilers, build machine, or regression tests are on a remote server.

当 BDF 源码、编译器、构建机器或回归测试在远程服务器上时使用。

For more than one machine, first define machine profiles in `machine-profiles.md`, then use this file for the SSH details of each remote machine.

如果涉及多台机器，先按 `machine-profiles.md` 定义 machine profile，再用本文处理每台远程机器的 SSH 细节。

## Principles / 原则

- Do not ask the user to paste passwords or private keys into chat.
- Prefer an SSH alias from `~/.ssh/config`, e.g. `ssh bdf-server`.
- Keep remote autotest framework path and remote BDF source path explicit.
- Keep one remote config per machine; do not reuse a local macOS config on Linux/HPC without checking paths, compiler, Python, and math libraries.
- Confirm before long remote builds or regressions.
- If using Slurm/PBS/LSF, ask for scheduler details before running.

中文：

- 不要让用户在对话里粘贴密码或私钥。
- 优先使用 `~/.ssh/config` 中已有的 SSH 别名。
- 明确区分远程测试框架路径和远程 BDF 源码路径。
- 每台机器保留自己的配置；不要把本机 macOS 的配置直接套到 Linux/HPC 上。
- 长时间远程编译或测试前先确认。
- 如果需要调度系统，先询问队列、核数、时间限制等规则。

## Information To Collect / 需要收集的信息

```text
SSH target/alias / SSH 目标或别名:
Remote autotest framework path / 远程测试框架路径:
Remote BDF source checkout path / 远程 BDF 源码路径:
BDF remote repository URL / BDF 远程仓库:
BDF branch / BDF 分支:
Compiler setup commands / 编译环境加载命令:
Math library setup / 数学库配置:
Run mode: direct SSH or scheduler / 运行方式:
Preferred test profile/range / 测试范围:
Report collection path / 报告回收路径:
```

For direct SSH, the remote framework path must contain `src/orchestrator.py` and `config/config.yaml` or `config/config.yaml.example`.

直接 SSH 运行时，远程框架目录必须包含 `src/orchestrator.py` 以及 `config/config.yaml` 或 `config/config.yaml.example`。

## Safe Remote Checks / 安全远程检查

Use read-only checks first / 先运行只读检查：

```bash
ssh <target> 'pwd'
ssh <target> 'test -f <framework>/src/orchestrator.py && echo framework-ok'
ssh <target> 'test -f <framework>/config/config.yaml && echo config-ok || echo config-missing'
ssh <target> 'test -d <bdf-source>/.git && git -C <bdf-source> remote -v'
ssh <target> 'test -d <bdf-source>/build/bdf-pkg-full && echo bdfhome-ok || echo bdfhome-missing'
ssh <target> 'cd <framework> && test -f config/config.yaml && python3 -m src.orchestrator --help >/dev/null && echo orchestrator-ok'
```

Replace placeholders before running. Do not expand an SSH alias into password-bearing commands.

运行前替换占位符。不要把 SSH alias 展开成包含密码的命令。

## Remote Config Creation / 远程配置创建

If `config/config.yaml` is missing remotely / 如果远程缺少配置：

1. Copy `config/config.yaml.example` to `config/config.yaml`.
2. Replace `git.remote_url`, `git.branch`, and `git.local_path`.
3. Set compiler and math library fields for the remote environment.
4. Use conservative first-run defaults:

```yaml
tests:
  profile: smoke
  max_parallel: 1
llm:
  analysis_mode: simple
```

Do not write API keys into config. Use `llm.remote.api_key_env` and set the environment variable on the remote host.

不要把 API key 写入配置。使用 `llm.remote.api_key_env`，并在远程主机环境变量中设置 key。

## Remote Run Patterns / 远程运行模式

Validate config / 验证配置：

```bash
ssh <target> 'cd <framework> && python3 - <<'"'"'PY'"'"'
from src.config_loader import ConfigLoader
cfg = ConfigLoader("config/config.yaml").load()
print("config ok")
print("source:", cfg["build"]["source_dir"])
print("workdir:", cfg["compile"]["working_dir"])
PY'
```

Run smoke against existing build / 用已有构建跑 smoke：

```bash
ssh <target> 'cd <framework> && python3 -m src.orchestrator --config config/config.yaml --skip-git --skip-build --smoke'
```

Run full workflow / 完整流程：

```bash
ssh <target> 'cd <framework> && python3 -m src.orchestrator --config config/config.yaml'
```

With environment modules / 需要加载模块时：

```bash
ssh <target> 'cd <framework> && module load <compiler> <mathlib> && python3 -m src.orchestrator --config config/config.yaml --smoke'
```

## Scheduler Mode / 调度系统模式

If direct SSH execution is inappropriate, ask for:

如果不能直接 SSH 执行，询问：

```text
scheduler command: sbatch/qsub/bsub/other
queue or partition / 队列或分区:
walltime / 时间限制:
core count / 核数:
module load commands / 环境加载命令:
log output path / 日志路径:
```

The job script should `cd` into the framework directory, load compiler/math environment, then run `python3 -m src.orchestrator ...`.

作业脚本应进入框架目录，加载编译器和数学库环境，然后运行 `python3 -m src.orchestrator ...`。

## Pulling Results Back / 拉取结果

Prefer reports and focused logs over full build trees.

优先拉取报告和关键日志，不要复制整个构建目录。

```bash
scp <target>:<framework>/reports/*.html .
scp <target>:<framework>/reports/*.json .
scp <target>:<framework>/reports/error_events/*.json .
```

For diagnosis, copy `make.log`, `setup.log`, `testNNN.log`, generated `testNNN.check`, and reference `testNNN.check`.

排查时只复制 `make.log`、`setup.log`、`testNNN.log`、生成的 `testNNN.check` 和基准 `testNNN.check`。

When comparing multiple machines, store reports under a local machine-named directory:

多机器比较时，建议按机器名保存报告：

```bash
mkdir -p reports-collected/<machine>
scp <target>:<framework>/reports/report_*.json reports-collected/<machine>/
scp <target>:<framework>/reports/report_*.html reports-collected/<machine>/
```
