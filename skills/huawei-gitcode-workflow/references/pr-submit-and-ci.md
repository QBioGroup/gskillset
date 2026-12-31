# 上游 PR 提交与 CI 门禁排查

## 提交与触发检查

1. 先查目标仓库的 `CONTRIBUTING` 和 PR 模板，确认是否需要先建 Issue、签署 CLA 或完成设计讨论。按用户授权创建或关联 Issue，使用目标仓库规定的模板和关联方式。
2. 在已授权的 fork 分支上提交变更。创建 PR 前核对源仓库与分支、目标仓库与分支、实际 diff，以及主机测试和 NPU 测试结果。PR 创建后检查关联的 Issue 和 CLA 状态。
3. 需要手动触发 CI 时，以该 PR 的机器人提示和仓库文档为准。例如，机器人要求 `/compile` 时，在获准评论后使用该命令。核对机器人是否返回运行入口。评审、批准和合并条件以各仓库的当前规则为准。[CANN 社区仓库贡献指南示例](https://gitcode.com/cann/ascend-transformer-boost/blob/master/docs/%E8%B4%A1%E7%8C%AE%E6%8C%87%E5%8D%97.md)

## 定位失败任务

1. 从 PR 的检查状态或机器人的门禁分析评论打开对应运行。核对运行记录里的 `head_sha` 与 PR 当前提交，区分首次失败和后续重跑。旧提交的通过状态不能代表最新提交。[流水线运行详情](https://atomgit-api-doc.atomgit.com/17.actions/256.get_pipeline_run_details.html)
2. 在 CI 页面查看失败 Job 和 Step。通过 API 调查时，Actions 接口使用 `/api/v8`，可用 `GET /api/v8/repos/{owner}/{repo}/actions/runs/{run_id}/jobs` 列出任务。日志通过平台提供的已授权入口查看或下载。[AtomGit Actions 文档](https://atomgit-api-doc.atomgit.com/17.actions/overview.html)
3. 如果 CodeCheck 日志只显示门禁失败或报告入口，在浏览器打开有权限访问的报告。openLiBing 报告通常可在「代码问题」列表中查看规则、严重级别、文件、行号和描述。记录影响本次变更的规则和位置；若报告不可访问，请有权限的人提供脱敏摘要。[GitCode CodeCheck 帮助](https://docs.atomgit.com/docs/help/home/org_project/codecheck/codecheck-intro/)

## 修复和复跑

- 先按失败类型修复。遇到函数过长等静态检查问题，以实际报告中的规则和阈值为准。提取职责明确的逻辑时，保留算子接口、边界条件及误差容限。涉及算子行为的改动按范围重跑主机测试与 NPU 回归。[ops-fft 构建与回归测试](ops-fft-build-test.md)
- 在同一 PR 的源分支提交修复。更新分支后按项目规则重跑 CI，逐项确认构建、测试、静态检查及合规结果对应最新提交。区分 CI 通过与评审已完成。
- 汇报时写清最新提交、失败规则、修复点、复跑结果及待完成的评审。分享日志或报告前，去除需要授权的下载链接、凭据、个人信息和非公开路径。
