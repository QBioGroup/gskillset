# BDF AutoTest Triage Reference / 排错参考

## Artifacts To Inspect / 需要检查的文件

- Setup failures / setup 失败: `<git.local_path>/<build.build_dir>/setup.log`
- Compile failures / 编译失败: `<git.local_path>/<build.build_dir>/make.log`
- Test logs / 测试日志: `<git.local_path>/<build.build_dir>/check/testNNN.log`
- Generated CHECKDATA / 生成结果: `<git.local_path>/<build.build_dir>/check/testNNN.check`
- Reference CHECKDATA / 基准结果: `<git.local_path>/tests/check/testNNN.check`
- Reports / 报告: `reports/*.html`, `reports/*.json`
- Structured events / 结构化错误事件: `reports/error_events/*.json`, `events_summary.json`

## Fast Failure Classification / 快速分类

1. Setup nonzero: inspect `setup.log`, compiler selection, math library flags, Python interpreter, and build-dir removal.
2. Make nonzero: inspect `make.log` for compiler, linker, missing library, undefined symbol, and generated file errors.
3. Test nonzero: inspect `testNNN.log`; find the last `Start running module ...` without a healthy end.
4. Command succeeds but comparison fails: compare generated and reference CHECKDATA.
5. Many tests fail: first check shared causes such as `BDFHOME`, `BDF_TMPDIR`, `OMP_STACKSIZE`, missing support files, executable path, or stale build.

中文：

1. `setup` 失败先看 `setup.log`、编译器、数学库、Python 和构建目录处理。
2. `make` 失败先看 `make.log` 里的编译、链接、缺库、未定义符号。
3. 单个测试失败看 `testNNN.log`，定位最后运行的 BDF module。
4. 程序成功但对比失败，比较生成和基准的 CHECKDATA。
5. 大量测试同时失败，优先怀疑共享环境或旧构建。

## Known Remote Linux/HPC Issues / 远程 Linux/HPC 已知问题

These notes come from configuring a remote GNU build on host `a8` for BDF commit `88130f0` in May 2026. Treat them as environment-specific lessons, not universal BDF requirements.

以下记录来自 2026 年 5 月在远程主机 `a8` 上为 BDF commit `88130f0` 配置 GNU 编译环境的过程。它们是环境经验，不是所有 BDF 安装的固定要求。

### oneAPI + MKL setup did not finish / oneAPI + MKL 未调通

Observed setup failure / 现象：

```text
source /opt/intel/oneapi/2025.1/oneapi-vars.sh
source /opt/intel/oneapi/mkl/2025.1/env/vars.sh
MKL_INCLUDE_DIR missing or oneAPI path unavailable
```

Action / 处理：

- Do not assume oneAPI/MKL paths from another server.
- Let each server owner provide the exact compiler and math-library setup script.
- Prefer keeping host-specific setup in `mysetup_*` and call it from AutoTest.

中文：

- 不要复用其他机器的 oneAPI/MKL 路径。
- 由服务器使用者自己确认编译器、MKL、LAPACK/BLAS 的加载方式。
- 建议把机器相关配置放在 `mysetup_*` 中，由 AutoTest 调用。

### OpenBLAS ILP64 caused a CBLAS symbol conflict / OpenBLAS ILP64 出现 CBLAS 符号冲突

Observed compile failure / 现象：

```text
Hmat.cpp: error: call of overloaded 'cblas_daxpby(...)' is ambiguous
```

Likely cause / 可能原因：

- The external OpenBLAS `cblas.h` declared `cblas_daxpby`.
- BDF also provides or declares a non-MKL `cblas_daxpby` compatibility function.
- With ILP64 flags, the two declarations can become ambiguous in C++ compilation.

Action / 处理：

- Check whether the selected `cblas.h` declares `cblas_daxpby`:

```bash
grep -R "cblas_daxpby" -n <mathlib>/include
```

- A clean netlib LAPACK/CBLAS/LAPACKE install that does not declare `cblas_daxpby` may avoid this conflict.

### netlib LAPACK ILP64 worked, but runtime library path was required / netlib LAPACK ILP64 可编译，但运行时需配动态库路径

Known working pattern on `a8` / `a8` 上已验证的方式：

```bash
export LAPACKHOME=/opt/lapack-3.12-ilp64
export INCMATH="-I${LAPACKHOME}/include"
export LIBMATH="-L${LAPACKHOME}/lib64 -llapack64 -lblas64 -lcblas64 -llapacke64"
./setup --fc=gfortran --cc=gcc --cxx=g++ --omp --int64 \
  --mathinclude-flags="${INCMATH}" \
  --mathlib-flags="${LIBMATH}"
```

If final linking fails, try dependency order / 如果最终链接阶段失败，可尝试依赖顺序：

```bash
export LIBMATH="-L${LAPACKHOME}/lib64 -llapacke64 -llapack64 -lcblas64 -lblas64"
```

Observed test runtime failure after successful compile / 编译成功后测试运行时曾出现：

```text
error while loading shared libraries: liblapack64.so.3: cannot open shared object file
```

Fix by adding the math library runtime path to `tests.env` / 在 `tests.env` 中补充动态库路径：

```yaml
tests:
  env:
    LD_LIBRARY_PATH: "/opt/lapack-3.12-ilp64/lib64:$LD_LIBRARY_PATH"
```

### MCSCF may require KMP_STACKSIZE, not only OMP_STACKSIZE / MCSCF 可能需要 KMP_STACKSIZE

Observed failures in `test015`, `test016`, `test019`, and `test020` / 曾在这些测试中观察到：

```text
FATAL ERROR in BASIC_FUNC::get_mem_total: does not get stacksize!
BDF module mcscf failed. Program stop!
```

Cause / 原因：

- The MCSCF memory helper reads `KMP_STACKSIZE` through `bdf_stacksize("KMP_STACKSIZE", ...)`.
- Setting only `OMP_STACKSIZE` is not enough for this code path.

Fix / 修复：

```yaml
tests:
  env:
    OMP_STACKSIZE: "512M"
    KMP_STACKSIZE: "512M"
```

After adding `KMP_STACKSIZE`, the failed core cases passed on `a8`.

加入 `KMP_STACKSIZE` 后，`a8` 上原先失败的 core 算例通过。

### Build cache can preserve old math-library choices / 构建缓存可能保留旧数学库选择

When changing compiler or math library, clear the BDF build directory before judging the new setup.

切换编译器或数学库时，先清空 BDF 的 `build` 目录，再判断新配置是否生效。

```bash
rm -rf <bdf-source>/build
```

Only do this after the user confirms the build directory can be removed.

只有在用户确认可以删除构建目录后才能执行。

## CHECKDATA Rules / CHECKDATA 对比规则

`src/result_comparator.py` implements BDF-specific comparisons.

`src/result_comparator.py` 实现 BDF 专用数值对比。

- Whitespace is normalized / 忽略冗余空白。
- Known prefixes use absolute tolerances / 已知 CHECKDATA 前缀使用绝对容差。
- Multi-value gradient, geometry, Hessian, frequency keys compare all floats / 多值项比较所有浮点数。
- `CHECKDATA:ELECOUP:*` uses relative tolerance / ELECOUP 使用相对容差。
- `CHECKDATA:XUANYUAN:SO2EINT` differences are ignored / SO2EINT 差异被忽略。
- Unknown lines require exact match after whitespace normalization / 未知行要求规范化后完全一致。

Do not loosen tolerances just to make a regression pass; require a BDF-domain reason.

不要为了让测试通过随意放宽容差，必须有 BDF 领域理由。

## BDF Module Hints / BDF 模块提示

Look for / 查找：

```text
Start running module <name>
End running module <name>
```

Use these markers to identify likely failed modules. A downstream `grad` failure may be caused by upstream MCSCF issues.

用这些标记定位可能失败的模块。下游 `grad` 失败可能由上游 MCSCF 问题引起。

## Structured Error Events / 结构化错误事件

When enabled, JSON events include:

启用后 JSON 错误事件包含：

- `event_id`, `timestamp`
- `error_type`: setup, compilation, linker, timeout, runtime, test execution, test comparison
- `severity`, `category`
- `message`, `details`, optional `location`
- `context`: command, working directory, compiler, test name, environment
- `failed_modules`
- `metadata`: exit code, duration, build dir, test case

Use these files for concise summaries or AI-agent integration.

这些文件适合快速总结或接入 AI agent。

## Report Comparison / 报告比较

```bash
python3 -m src.orchestrator compare --reports-dir ./reports -n 2
```

The comparison summarizes new failures, fixed tests, still failing tests, still passing tests, new tests, and removed tests.

比较报告会总结新增失败、已修复、持续失败、持续通过、新增测试和删除测试。

## Good Debugging Sequence / 推荐排查顺序

Single regression / 单个回归测试：

```bash
python3 -m src.orchestrator run-test testNNN --config config/config.yaml
```

Inspect / 检查：

```bash
sed -n '1,220p' <source>/build/check/testNNN.log
sed -n '1,220p' <source>/build/check/testNNN.check
sed -n '1,220p' <source>/tests/check/testNNN.check
```

Arbitrary input / 任意输入文件：

```bash
python3 -m src.orchestrator run-input /absolute/path/case.inp --config config/config.yaml
```

`run-input` rejects non-`.inp` files, resolves common `/User` vs `/Users` mistakes, copies same-stem support files, and writes `<stem>.log` plus `<stem>.err`.

`run-input` 会拒绝非 `.inp` 文件，修正常见 `/User`/`/Users` 路径错误，复制同名前缀辅助文件，并写出 `<stem>.log` 和 `<stem>.err`。
