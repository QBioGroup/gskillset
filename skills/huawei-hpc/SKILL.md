---
name: huawei-hpc
description: >-
  Profile, port, and tune scientific applications on Kunpeng CPUs or Ascend NPUs.
  Use for Kunpeng C, C++, and Fortran builds, NUMA and OpenMP/MPI scaling,
  Ascend C operators and tiling, CANN compatibility, or MindIE and vLLM-Ascend inference.
metadata:
  source: Zcode personal skill
  edition: student
  status: REVIEW
---

# 鲲鹏与昇腾 HPC 优化

1. 确认目标场景、硬件型号、编译器、数学库或 CANN/驱动版本。远程场景以作业实际运行节点和分配的资源为准。优先读取项目配置、构建日志和用户提供的性能摘要。
2. 先在固定输入上记录正确性与性能基线。保持版本、构建参数、线程数、亲和性、并行规模和测量窗口一致，每轮改变一个因素。
3. 按任务打开相应参考。API、编译选项、数据类型和资源规格以目标硬件及对应版本的公开文档为准。没有上板结果时，将性能判断标为待验证。
4. 汇报改动、性能指标、数值误差和测量条件。使用用户指定的输出位置，分享前移除日志里的个人路径和连接信息。集群配置、驱动和服务的修改以用户授权和平台规则为准。

| 任务 | 参考 |
| --- | --- |
| 移植 Fortran/C/C++、定位访存、向量化、NUMA 或 OpenMP/MPI 扩展性 | [CPU 和并行调优](references/cpu-and-parallel.md) |
| 开发、调试或迁移 Ascend C 算子，检查 Tiling、尾块、数据布局和 API 兼容性 | [Ascend C 算子](references/ascendc-operators.md) |
| 对比 MindIE 或 vLLM-Ascend 的精度、吞吐、时延和显存 | [推理部署与性能](references/inference.md) |

学生版将原技能的调优流程整理为可在本地项目应用的检查项。平台细节由对应版本的公开文档提供。
