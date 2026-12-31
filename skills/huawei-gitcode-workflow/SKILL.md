---
name: huawei-gitcode-workflow
description: >-
  Develop and validate Huawei CANN operators hosted on GitCode or AtomGit. Use for
  fork and pull request workflows, CLA and CI gate troubleshooting, HiDevLab test setup,
  ops-fft host and NPU tests, or reproducible msprof experiments on an Ascend device.
metadata:
  source: ZCode personal skill
  edition: student
  status: REVIEW
---

# 华为 GitCode 与昇腾算子开发工作流

1. 在当前项目核对仓库、fork、上游、目标分支与待验证的提交。先从 `README`、`CONTRIBUTING` 和实际构建脚本确认依赖与测试入口。用户只要求调查时，从只读检查开始。
2. 需要远程测试时，先确认 HiDevLab 实例、登录身份、CANN 版本、分配的 NPU 和测试目录。使用用户明确选定的会话或平台提供的受支持入口。[HiDevLab 远程环境](references/hidevlab-remote.md)
3. 先用主机测试验证接口、索引、边界和数值，再在获准使用的目标设备上回归。记录提交、构建选项、实际测试范围和跳过原因。[ops-fft 构建和测试](references/ops-fft-build-test.md)
4. 优化实验先建立相同输入的正确性与性能基线。将算子级耗时与应用整体耗时分开报告，并保留前后两组原始结果。[msprof 与优化实验](references/optimization-experiment.md)
5. 需要发布时，核对目标仓库、分支和变更内容。以用户对具体目标和操作的授权为准，包括推送、创建或评论 Issue/PR、合并及删除分支。完成后核实实际远程状态并返回对应入口。[GitCode API 与 MCP](references/gitcode-api-and-mcp.md)
6. 跟进上游 PR 时，核对 Issue 关联、CLA 和最新提交的门禁状态。失败时从 PR 的运行记录定位失败 Job；若 CodeCheck 日志只给出汇总结果，打开授权可访问的报告定位具体规则。[PR 提交与 CI 门禁排查](references/pr-submit-and-ci.md)

发布报告前检查日志和附件，去除认证信息、非公开主机标识、个人路径及未获准公开的测试数据。通用 Ascend C API、Tiling 设计和平台调优可参考本技能集的 `huawei-hpc`。
