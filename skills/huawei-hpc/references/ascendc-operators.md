# Ascend C 算子开发与迁移

1. **规格**。为算子写清形状、数据类型、广播、布局、对齐和数值边界。构建可重复的 CPU 或框架参考。用源码里实际使用的接口类型，查匹配目标 SoC 和 CANN 版本的 API 支持。
2. **拆分**。从最小正确实现开始，写清 Host 如何生成 Tiling 参数、核如何分配区间和处理尾块。检查偏移单位、缓冲区上限、非对齐搬运和跨核归约。先验证单核，再扩展多核和多块流水。
3. **测试**。覆盖小尺寸、跨块边界、非整除、目标精度与极值。检查越界、未初始化输出、同步和引用结果误差。若平台支持，先用 CPU 调试或模拟定位，再用目标设备复测。
4. **性能**。先区分计算、搬运、同步和主机调度的占比。根据实测比较块大小、缓冲深度、向量化或矩阵路径。较长链路要分别测冷启动与稳定阶段；将性能结果与精度回归一起记录。
5. **交付**。从原型移到 aclnn、图模式或框架集成时，核对形状推导、workspace 生命周期、设备/stream、并发调用和支持矩阵。跨代迁移时分开验证编译、载入、数值和性能。

文档中的平台特性随版本变化。沿公开指南定位到实际使用版本后再选定 API 或编译参数。[昇腾 Ascend C 开发学习路线](https://www.hiascend.com/en-sg/document/detail/en/CANNCommunityEdition/920/programug/Ascendcopdevg/asc-devkit/docs/en/guide/getting_started/ascend_c_overview_and_learning_path.md)
