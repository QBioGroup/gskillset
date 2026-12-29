# BDF Manual Index / BDF 手册索引

> Environment placeholders such as `${BDF_SOURCE}` are resolved from the active project/environment. They are not defaults and must not be guessed or persisted as machine-specific paths.


Use local docs first. Open only the files relevant to the user's task.

优先使用本地文档。只打开和任务相关的文件。

## EasyInput Manual / EasyInput 手册

```text
${BDF_SOURCE}/doc/easyinput_manual/README.md
${BDF_SOURCE}/doc/easyinput_manual/01_introduction.md
${BDF_SOURCE}/doc/easyinput_manual/02_basic_format.md
${BDF_SOURCE}/doc/easyinput_manual/03_basis_sets.md
${BDF_SOURCE}/doc/easyinput_manual/04_calculation_types.md
${BDF_SOURCE}/doc/easyinput_manual/05_geometry.md
${BDF_SOURCE}/doc/easyinput_manual/06_optional_parameters.md
${BDF_SOURCE}/doc/easyinput_manual/07_module_setting.md
${BDF_SOURCE}/doc/easyinput_manual/08_examples.md
${BDF_SOURCE}/doc/easyinput_manual/08_solvent_models.md
${BDF_SOURCE}/doc/easyinput_manual/09_advanced_options.md
${BDF_SOURCE}/doc/easyinput_manual/10_troubleshooting.md
${BDF_SOURCE}/doc/easyinput_manual/11_best_practices.md
${BDF_SOURCE}/doc/easyinput_manual/12_reference.md
```

## Full User Guide / 完整用户手册

Edition summarized in [manual-notes.md](manual-notes.md) / 摘记对应的手册版本：

```text
Title: BDF-Manual
Authors: 索兵兵, 王聪 等
PDF date shown on first page: Mar 09, 2022
PDF metadata CreationDate: 2022-03-09 03:00:31 UTC
Pages: 338
Semantic version: not stated in PDF metadata or first page
Skill manual label: BDF-Manual, 2022-03-09 PDF build
```

```text
${BDF_MANUAL_PDF}
${BDF_SOURCE}/doc/userguide.pdf
${BDF_SOURCE}/doc/userguide.tex
```

Prefer the documentation for the selected BDF runtime. If no matching local copy is available, consult the [online BDF manual](https://bdf-manual.readthedocs.io/en/latest/) and verify any version-sensitive syntax against local examples.

Use `rg` on `userguide.tex` for keywords and module names:

```bash
rg -n "TDDFT|MCSCF|MRCI|COMPASS|SCF|BDFOPT|solvent|SOC|nroots" "${BDF_SOURCE}/doc/userguide.tex"
```

If searching a local PDF, extract its text into a temporary file with a tool such as `pdftotext`. Set `BDF_MANUAL_TEXT` to the extracted file before searching:

```bash
rg -a -n "Input format of BDF|Easy input|Mixed input|Program operation|SCF non-convergence|Restart" "$BDF_MANUAL_TEXT"
```

Chapter references for the 2022 PDF:

- Chapter 2.3 Program operation: environment variables, standalone, PBS, and Slurm run scripts.
- Chapter 3.1 Input format: easy, advanced, and mixed input rules.
- Chapter 3.2 Molecular structure input: Cartesian, internal coordinates, coordinate files, and coordinate units.
- Chapter 4.1 Quick Start: RHF water example and output files.
- Chapter 4.6 SCF techniques: initial guesses, `guess=Hcore`, `guess=readmo`, convergence strategies.
- Chapter 10 FAQ: restart, stack memory, OpenMP, TDDFT memory, SCF non-convergence.

When answering, summarize manual content in your own words and avoid long verbatim quotations.

## Examples / 示例目录

```text
${BDF_SOURCE}/tests/easyinput/
${BDF_SOURCE}/tests/input/
${BDF_SOURCE}/tests/newtest/
```

Use examples as the primary source for runnable syntax.

优先以测试例子作为可运行语法来源。

## Cross-Software Skill Sources / 跨软件技能来源

These external skill notes were used to improve BDF intent mapping. Use them only for analogy and workflow design, not as authoritative BDF syntax.

```text
${OPTIONAL_QC_SKILLS}/pyscf/SKILL.md
${OPTIONAL_QC_SKILLS}/pyscf/VERSION_UPDATE.md
${OPTIONAL_QC_SKILLS}/gaussian/SKILL.md
${OPTIONAL_QC_SKILLS}/multiwfn/SKILL.md
${OPTIONAL_QC_SKILLS}/multiwfn/references/benzene-analysis.md
${OPTIONAL_QC_SKILLS}/molecular-orbital-analysis-skill/SKILL.md
```

Current cross-software BDF mapping:

```text
${BDF_USER_SKILL}/references/cross-software-mapping.md
${BDF_USER_SKILL}/references/multiwfn-analysis.md
```

No standalone ORCA skill was found in `${OPTIONAL_QC_SKILLS}` during the 2026-05-06 update.
