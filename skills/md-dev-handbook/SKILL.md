---
name: md-dev-handbook
description: >-
  Design, implement, and review molecular-dynamics and computational-chemistry code.
  Use for force and energy kernels, integrators, thermostats, constraints, QM backends,
  state and checkpoints, parameter containers, or MPI decomposition, especially in Fortran.
metadata:
  version: '0.2.6'
  source: Zcode personal skill
  edition: student
  status: REVIEW
---

# 分子动力学与科学计算开发手册

1. 根据[任务索引](references/INDEX.md)打开相关条目。先从当前项目确认能量和力的约定、内部单位、数组布局、并行所有权和实际调用的软件版本。
2. 要新增模块时，先写出输入、输出、失败语义和验收条件，再参考[新模块开发清单](references/checklists/C01-new-module.md)。对于已有代码，沿用项目的模块命名、接口和测试入口。
3. 用代表性小体系验证物理行为。对能量梯度做中心差分；对可重启的积分器比较连续运行和分段运行；对并行路径对照串行。Fortran 骨架按项目的精度模块和工具链编译，再用边界检查和显式接口诊断验证。
4. QM/AIMD 依赖外部程序时，保存每一步的诊断，验证本步输出、收敛、原子顺序和单位。只有通过校验的候选状态才能进入轨迹和检查点。[QM 后端接口](references/domain/D05-QM后端接口.md) · [AIMD 驱动](references/domain/D11-AIMD驱动.md)

实现中的文件、路径、软件可用性和历史验证结论以当前项目为准。通用参考与公开材料见[来源和适用范围](references/README.md)。
