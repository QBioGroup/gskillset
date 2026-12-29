# 来源与适用范围

学生版整理了原 Zcode 技能中可迁移的分子动力学和科学计算开发方法。示例里的类型名和输入参数用于说明接口，不保证与某个软件版本的内部实现一致。

- 力场、约束、时间积分与周期静电可对照 [OpenMM 理论手册](https://docs.openmm.org/latest/userguide/theory.html)、[GROMACS 参考手册](https://manual.gromacs.org/current/reference-manual.html) 和 [Tinker 文档](https://tinkerdoc.readthedocs.io/en/latest/)。
- BDF 的输入和运行行为以所用版本的文档和示例为准。[BDF 官方手册](https://bdf-manual.readthedocs.io/en/latest/)
- 并行 I/O、集合通信和 RMA 的同步规则以运行环境支持的 MPI 标准为准。[MPI 4.1](https://www.mpi-forum.org/docs/mpi-4.1/mpi41-report/)
