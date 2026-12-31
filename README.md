# GSkillSet · 科研 Codex 技能集

这是供学生在科研项目中复用的 Codex 技能集，汇集在 Codex 和 ZCode 中使用及维护的技能，涵盖计算化学、分子模拟、科学计算调优、数据分析、文献检索和科研写作。每个技能放在 `skills/` 下的独立目录中，包含 `SKILL.md`，并按需附有参考资料、脚本或模板。

当前发布版本为 **0.2**。如需在课程或实验中统一使用同一版本，可从 [GitHub v0.2 发布页](https://github.com/QBioGroup/gskillset/releases/tag/v0.2) 获取。

## 如何使用

1. 在终端克隆本仓库。

   ```bash
   git clone https://github.com/QBioGroup/gskillset.git
   ```

2. 将所需技能的**整个目录**复制到科研项目的 `.agents/skills/`。下面以 `bdf-user` 为例，把 `$PWD/my-research-project` 换成你的项目路径。源路径以刚执行 `git clone` 的目录为起点。

   ```bash
   project_dir="$PWD/my-research-project"
   mkdir -p "$project_dir/.agents/skills"
   cp -R gskillset/skills/bdf-user "$project_dir/.agents/skills/"
   ```

   Windows PowerShell 可使用 `New-Item -ItemType Directory -Force` 创建目标目录，再用 `Copy-Item -Recurse` 复制技能目录。希望在所有项目中使用时，也可以把技能复制到用户主目录下的 `.agents/skills/`。更新前先检查目标目录是否有同名技能或自己的修改。

3. 在 Codex 中打开科研项目并开始一个会话。在桌面应用的提示框中用 `$` 搜索技能，在 CLI 中也可以用 `/skills` 查看可用技能。选中技能后，说明任务、输入文件及所用软件版本。下面是两条可参考的提示词。

   ```text
   请用 $bdf-user 检查 water.inp 的 EasyInput 语法和基组设置，先说明需要改的地方。
   ```

   ```text
   请用 $statistical-analysis 检查 results.csv 的分组和缺失值，提出比较方案并说明应验证的假设。
   ```

可按技能中的说明配置运行环境。实际运行 BDF、BDF AutoTest、Amber 等工作流需要相应的软件和项目配置。Python 分析技能需要在项目环境中安装用到的包，部分数据库查询和制图脚本需要网络、API 凭据或额外工具。标有 `REVIEW` 的技能仍在试用，建议先用本地示例或小任务验证。[Codex 技能官方文档](https://developers.openai.com/codex/skills/)

## 技能目录

22 个技能按主要用途分为七类。每个技能在目录中列出一次，跨学科项目可以参考下方的任务组合。

### 量子化学与量子生物学应用

适用于研究生物分子局域电子结构、酶活性位点或光敏辅因子等问题。

| 技能 | 适用任务 |
| --- | --- |
| [`bdf-user`](skills/bdf-user/SKILL.md) | 编写、检查和解读 BDF 输入，处理计算运行、收敛、重启和输出分析。 |
| [`bdf-qmmm`](skills/bdf-qmmm/SKILL.md) | 配置和检查 `bdfqmmm` 工作流，包括 QM 区域、边界原子及 Amber 拓扑。 |
| [`multiwfn`](skills/multiwfn/SKILL.md) | 检查波函数与轨道，分析原子电荷和 ESP，验证 MK、CHELPG 和 RESP 拟合。 |

### 分子模拟与程序开发

| 技能 | 适用任务 |
| --- | --- |
| [`amber-membrane-build-validation`](skills/amber-membrane-build-validation/SKILL.md) | 使用 Packmol-Memgen 和 LEaP 搭建膜蛋白体系，检查分子数、电荷、拓扑与周期盒。 |
| [`md-dev-handbook`](skills/md-dev-handbook/SKILL.md) | 设计和审查 MD/AIMD 代码，包括积分器、能量与梯度、QM 接口、重启和并行通信。 |

### 高性能计算与回归测试

| 技能 | 适用任务 |
| --- | --- |
| [`huawei-hpc`](skills/huawei-hpc/SKILL.md) | 在鲲鹏 CPU 和昇腾 NPU 上移植科研应用，诊断 OpenMP/MPI、Ascend C 和推理性能。 |
| [`huawei-gitcode-workflow`](skills/huawei-gitcode-workflow/SKILL.md) | 在 GitCode 协作开发华为 CANN 算子，组织 host/NPU 回归和 `msprof` 性能对照，提交 PR 并排查 CI 门禁。 |
| [`bdf-autotest`](skills/bdf-autotest/SKILL.md) | 使用 BDF AutoTest 配置构建和回归测试，定位失败并比较测试报告。 |

### 生物信息学与单细胞分析

| 技能 | 适用任务 |
| --- | --- |
| [`anndata`](skills/anndata/SKILL.md) | 读写 `.h5ad`，整理 AnnData 矩阵、样本注释和数据层。 |
| [`scanpy`](skills/scanpy/SKILL.md) | 分析单细胞数据，包括质控、预处理、聚类、可视化和标记基因分析。 |
| [`biopython`](skills/biopython/SKILL.md) | 处理生物序列、比对、结构、系统发育树和常用生物数据库记录。 |

### 科研数据检索与统计分析

| 技能 | 适用任务 |
| --- | --- |
| [`database-lookup`](skills/database-lookup/SKILL.md) | 按问题选择科学数据库，查询 API 并记录数据来源。 |
| [`exploratory-data-analysis`](skills/exploratory-data-analysis/SKILL.md) | 对常见科研数据文件做格式识别、结构检查和质量概览。 |
| [`statistical-analysis`](skills/statistical-analysis/SKILL.md) | 选择统计检验、检查假设并报告效应量和不确定性。 |

### 文献检索、研究设计与论文写作

| 技能 | 适用任务 |
| --- | --- |
| [`literature-review`](skills/literature-review/SKILL.md) | 设计文献检索策略、组织证据并撰写综述。 |
| [`citation-management`](skills/citation-management/SKILL.md) | 检索和核验引文元数据，生成或整理 BibTeX。 |
| [`hypothesis-generation`](skills/hypothesis-generation/SKILL.md) | 从观察与文献提出可检验的假设，并设计验证方案。 |
| [`peer-review`](skills/peer-review/SKILL.md) | 从研究设计、统计、报告规范和可复现性等方面评审稿件。 |
| [`scientific-writing`](skills/scientific-writing/SKILL.md) | 撰写或修改论文和科研报告，组织方法、结果、讨论与图表。 |

### 科学制图与学术汇报

| 技能 | 适用任务 |
| --- | --- |
| [`scientific-schematics`](skills/scientific-schematics/SKILL.md) | 制作实验流程图、系统结构图和原理示意图。 |
| [`scientific-slides`](skills/scientific-slides/SKILL.md) | 组织组会、答辩及会议演示的内容，制作和检查科研幻灯片。 |
| [`ppt-photo-restore`](skills/ppt-photo-restore/SKILL.md) | 校正拍摄或扫描得到的幻灯片图片，按顺序合成为易读的 PDF。 |

### 按研究任务组合技能

| 研究任务 | 技能组合 |
| --- | --- |
| 研究膜蛋白辅因子的电子结构 | 用 `amber-membrane-build-validation` 检查膜体系，再用 `bdf-qmmm` 定义局域 QM 区。获得兼容的波函数文件后，可用 `multiwfn` 分析轨道与电荷。 |
| 在鲲鹏服务器上构建和调优 BDF | 用 `bdf-autotest` 建立构建和数值回归基线，用 `huawei-hpc` 定位性能瓶颈，改动后再跑回归测试。 |
| 分析单细胞表达数据 | 用 `anndata` 核对矩阵与样本注释，用 `scanpy` 做质控和聚类，再按研究设计用 `statistical-analysis` 规划组间比较。 |
| 从课题调研走到论文初稿 | 用 `literature-review` 整理证据，配合 `citation-management` 核验来源，用 `hypothesis-generation` 提出可检验的假设，再用 `scientific-writing` 组织稿件。 |

## 来源与更新

- `multiwfn`、`md-dev-handbook`、`huawei-hpc` 和 `huawei-gitcode-workflow` 来自 ZCode 的独立技能目录。学生版选用可迁移的工作流、示例和公开参考。昇腾与华为云的批量技能可按需从上游获取。[Ascend Agent Skills](https://gitcode.com/Ascend/agent-skills) · [HuaweiCloud DevKit](https://gitcode.com/huaweicloud/huaweicloud-devkit)
- 科研工具和文献写作技能中，标有 `skill-author: K-Dense Inc.` 的条目来自 [K-Dense Scientific Agent Skills](https://github.com/K-Dense-AI/scientific-agent-skills)。这些条目保留了作者信息和各自的许可证。`anndata`、`scanpy` 与 `biopython` 的许可名称按上游技能元数据整理，许可文本分别来自 [AnnData](https://github.com/scverse/anndata/blob/main/LICENSE)、[Scanpy](https://github.com/scverse/scanpy/blob/main/LICENSE) 和 [Biopython](https://github.com/biopython/biopython/blob/master/LICENSE)。
- `bdf-user` 的手册索引提供官方在线文档入口。实际输入语法请结合你的 BDF 版本和测试用例核对。[BDF 官方手册](https://bdf-manual.readthedocs.io/en/latest/)
- 本仓库更新后，可在克隆目录运行 `git pull`，再将需要更新的技能复制到使用它的科研项目。维护共享版本时，应在本仓库的 `skills/` 中修改完整技能目录，并同步更新上面的技能列表。
- 合并新技能前确认来源与分发许可，检查 `SKILL.md` 的 YAML、目录名、引用文件和脚本。共享版本应使用通用路径与示例，并排除真实凭据、私有日志、未公开项目资料和依赖本机目录的符号链接。[Agent Skills 规范](https://agentskills.io/specification)
