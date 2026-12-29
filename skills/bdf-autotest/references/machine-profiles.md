# BDF AutoTest Machine Profiles / 机器配置档案

Use this when one BDF AutoTest workflow needs to support multiple machines: local macOS, remote Linux servers, HPC clusters, or separate build/test hosts.

当 BDF AutoTest 需要支持多台机器时使用：本机 macOS、远程 Linux 服务器、HPC 集群，或不同构建/测试主机。

## Concept / 概念

A machine profile is a small inventory entry describing where and how to run BDF AutoTest.

machine profile 是一条机器清单，描述 BDF AutoTest 在哪里、怎么运行。

```yaml
machine:
  name: "local-mac"
  kind: "local"        # local, ssh, scheduler
  role: "build-test"   # build-test, build-only, test-only, compare-only
  framework_path: "/path/to/BDFAutotest"
  bdf_source_path: "/path/to/bdf-pkg"
  python: "conda run -n hpc python"
  setup_command: "bash ./mysetup"
  config_path: "config/config.yaml"
  reports_path: "reports"
```

Remote example / 远程示例：

```yaml
machine:
  name: "remote-linux"
  kind: "ssh"
  ssh_target: "bdf-linux"
  role: "build-test"
  framework_path: "/path/on/server/to/BDFAutotest"
  bdf_source_path: "/path/on/server/to/bdf-pkg"
  env_setup: "source ~/.bashrc && conda activate hpc"
  python: "python"
  setup_command: "bash ./mysetup"
  config_path: "config/config.yaml"
  reports_path: "reports"
```

Scheduler example / 调度系统示例：

```yaml
machine:
  name: "hpc-cluster"
  kind: "scheduler"
  ssh_target: "hpc-login"
  scheduler: "sbatch"
  partition: "compute"
  framework_path: "/path/on/cluster/to/BDFAutotest"
  bdf_source_path: "/path/on/cluster/to/bdf-pkg"
  env_setup: "module load gcc openblas && conda activate hpc"
  python: "python"
```

These examples are templates. Do not commit real private hostnames, usernames, private repository URLs, or secrets to public repos.

这些只是模板。不要把真实私有主机、用户名、私有仓库地址或密钥提交到公开仓库。

## Selection Rules / 选择规则

Before running, decide:

运行前先确定：

- Which machine(s) / 哪些机器
- Which test profile on each machine / 每台机器跑哪个 profile
- Whether to rebuild or reuse existing build / 是否重编译
- Whether to pull latest code / 是否 pull
- Where reports are collected / 报告回收到哪里

Use conservative defaults:

保守默认值：

```text
first run on any new machine: --skip-git --skip-build --smoke
after smoke passes: --skip-git --skip-build --profile core
only after environment is trusted: full or rest profile
```

## Local Command Pattern / 本机命令模式

```bash
cd <framework_path>
<python> -m src.orchestrator --config <config_path> --skip-git --skip-build --smoke
```

macOS example with Conda / 使用 Conda 的 macOS 示例：

```bash
cd /path/to/BDFAutotest
conda run -n hpc python -m src.orchestrator --config config/config.yaml --skip-git --skip-build --smoke
```

## SSH Command Pattern / SSH 命令模式

Use SSH aliases from `~/.ssh/config`. Do not place passwords in commands.

使用 `~/.ssh/config` 里的 SSH alias，不要在命令里写密码。

```bash
ssh <ssh_target> 'cd <framework_path> && <env_setup> && <python> -m src.orchestrator --config <config_path> --skip-git --skip-build --smoke'
```

If `conda activate` is not available in non-interactive SSH, use `conda run` or source the conda shell hook.

如果非交互 SSH 中无法 `conda activate`，使用 `conda run` 或 source conda shell hook。

## Scheduler Command Pattern / 调度系统模式

For scheduler machines, generate a job script rather than running a long test directly in SSH.

调度系统机器上应生成作业脚本，而不是在 SSH 会话里直接跑长测试。

Minimal Slurm script:

```bash
#!/usr/bin/env bash
#SBATCH -J bdf-autotest
#SBATCH -o bdf-autotest.%j.out
#SBATCH -e bdf-autotest.%j.err
#SBATCH -N 1
#SBATCH -n 1
#SBATCH -c 8
#SBATCH -t 02:00:00

set -euo pipefail
cd <framework_path>
<env_setup>
<python> -m src.orchestrator --config <config_path> --skip-git --skip-build --profile core
```

Ask before submitting long jobs.

提交长作业前先确认。

## Report Collection / 报告收集

Collect reports per machine:

按机器收集报告：

```text
reports-collected/
  local-mac/
    report_*.json
    report_*.html
  remote-linux/
    report_*.json
    report_*.html
  hpc-cluster/
    report_*.json
    report_*.html
```

For each machine, summarize:

每台机器汇总：

```text
machine name
git commit
compiler/math library
test profile
total/passed/failed
failed test list
dominant failure classes
report path
```

When comparing machines, focus on differences:

比较多机器时重点看：

- Tests failing on all machines / 所有机器都失败的测试
- Tests failing only on one machine / 只在某台机器失败的测试
- Numeric-only differences / 纯数值差异
- Missing CHECKDATA or runtime fatal / 缺失 CHECKDATA 或运行 fatal
- Build/setup failures / 构建或 setup 失败

## Updating Skill Knowledge / 更新技能知识

When a new machine is successfully configured, add its reusable non-secret pattern to this reference:

当新机器配置成功后，把可复用且不含秘密的信息补到本文：

```text
machine nickname
OS/compiler family
Python invocation pattern
module/conda pattern
known caveats
safe first test command
```

Do not add passwords, private keys, tokens, or sensitive internal addresses unless the user explicitly wants a private local-only skill and understands it should not be published.

不要加入密码、私钥、token 或敏感内网地址，除非用户明确要维护一个只在本机使用且不会发布的私有 skill。
