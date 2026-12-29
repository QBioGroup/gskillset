# BDF AutoTest Configuration Reference / 配置参考

## Required File / 必需文件

Use `config/config.yaml`. If absent, copy from `config/config.yaml.example` and customize.

使用 `config/config.yaml`。如果不存在，从 `config/config.yaml.example` 复制并修改。

Do not run clone/build/test workflows against `config/config.yaml.example`; it contains placeholders.

不要用 `config/config.yaml.example` 直接运行 clone/build/test，因为里面是占位值。

## Required BDF Environment Values / 必需的 BDF 环境值

```yaml
git:
  remote_url: "<actual BDF remote repository URL>"
  branch: "<actual branch>"
  local_path: "<actual local or remote BDF source checkout path>"
build:
  build_dir: "build"
```

Interpretation / 含义：

- BDF source tree / BDF 源码目录: `git.local_path`
- BDF build tree / BDF 构建目录: `git.local_path/build.build_dir`
- BDF runtime root after install / 安装后 `BDFHOME`: `git.local_path/build.build_dir/bdf-pkg-full`
- Test working area / 测试工作区: `git.local_path/build.build_dir/check`
- Regression inputs / 回归输入: `git.local_path/tests/input`
- Regression references / 回归基准: `git.local_path/tests/check`

If values are missing, nonexistent for skip-build/test-only runs, or still placeholders, ask the user before proceeding.

如果配置缺失、路径不存在，或仍是占位值，先询问用户，不要继续运行。

## Sections / 配置段

### git

- `remote_url`: BDF repository URL / BDF 仓库地址。
- `branch`: branch to sync / 要同步的分支。
- `local_path`: BDF source tree / BDF 源码目录，是最重要的路径配置。

### build

- `build_dir`: build directory inside `git.local_path`, usually `build` / 源码目录下的构建目录。
- `build_command`: setup command, usually `./setup` / setup 命令。
- `compiler_set`: `gnu`, `intel`, or `llvm` / 编译器集合。
- `compilers`: selected set must define `fortran`, `c`, and `cpp` / 对应 Fortran/C/C++ 编译器。
- `use_mkl`: true means setup receives `--mkl <mkl_option>` / 是否使用 MKL。
- `math_library`: required when not using MKL; configure include/lib flags and BLAS/LAPACK paths / 自定义 BLAS/LAPACK。
- `build_mode`: `release` or `debug` / 构建模式。
- `preserve_build`: keep existing build directory / 是否保留已有构建目录。
- `always_use`: common setup flags, e.g. `--int64`, `--omp` / 常用 setup 参数。
- `additional_args`: extra setup args / 额外 setup 参数。
- `python_interpreter`: optional Python interpreter / 可选 Python 解释器。

Path normalization forces `build.source_dir = git.local_path`.

路径归一化会强制 `build.source_dir = git.local_path`。

### compile

- `command`: usually `make` / 通常是 `make`。
- `jobs`: integer, `auto`, or null / 并行编译数。
- `target`: usually `install` / 通常是 `install`。
- `extra_args`: appended to make / 追加 make 参数。
- `log_file`: relative paths are inside `compile.working_dir` / 编译日志。
- `environment`: extra env vars / 额外环境变量。

`compile.working_dir` is derived as `git.local_path/build.build_dir`.

`compile.working_dir` 由 `git.local_path/build.build_dir` 自动推导。

### tests

- `test_dir`: input directory relative to BDF source, usually `tests/input` / 输入目录。
- `reference_dir`: reference directory, usually `tests/check` / 基准目录。
- `input_pattern`: usually `test*.inp` / 输入匹配模式。
- `reference_pattern`: usually `test*.check` / 基准匹配模式。
- `check_pattern`: generated CHECKDATA files, usually `test*.check` / 生成的 check 文件。
- `test_command`: supports `{BDFHOME}`, usually `{BDFHOME}/sbin/bdfdrv.py` / 测试命令。
- `test_args_template`: supports `{input_file}`, usually `-r {input_file}` / 测试参数模板。
- `enabled_range`: numeric `testNNN` range / 测试编号范围。
- `profiles`: named ranges such as `smoke`, `core`, `full` / 命名测试范围。
- `profile`: active profile; CLI overrides it / 当前测试 profile。
- `max_parallel`: concurrent tests / 并行测试数。
- `tolerance_mode`: `strict` or `loose` / 容差模式。
- `env`: `BDF_TMPDIR`, `OMP_NUM_THREADS`, `OMP_STACKSIZE`, optional `BDF_WORKDIR` / 测试环境变量。

`TestRunner` sets `BDFHOME`, runs tests from `build/check`, and copies same-stem support files such as `test075.extcharge`.

`TestRunner` 会设置 `BDFHOME`，在 `build/check` 运行测试，并复制同名前缀辅助文件。

### llm

- `mode`: `local`, `remote`, or `auto` / 本地、远程或自动。
- `analysis_mode`: `simple` avoids LLM calls; `detailed` uses configured provider / 简单或详细分析。
- `remote.api_key_env`: environment variable name for API key / API key 环境变量名，不要把 key 写入配置文件。

### reporting and logging

- `reporting.output_dir`: usually `./reports` / 报告目录。
- `reporting.format`: `html`, `json`, or both / 报告格式。
- `reporting.save_error_events`: structured JSON events / 是否保存结构化错误事件。
- `logging.log_dir`: usually `./logs` / 日志目录。

## Useful Defaults / 常用默认值

Quick smoke / 快速 smoke：

```yaml
tests:
  profile: smoke
  max_parallel: 1
llm:
  analysis_mode: simple
```

Reuse existing build / 使用已有构建：

```bash
python3 -m src.orchestrator --config config/config.yaml --skip-git --skip-build --smoke
```

Debug setup / 调试 setup：

```yaml
build:
  build_mode: debug
  preserve_build: false
logging:
  level: DEBUG
```

Iterative make debugging / 反复调试 make：

```yaml
build:
  preserve_build: true
logging:
  level: DEBUG
```
