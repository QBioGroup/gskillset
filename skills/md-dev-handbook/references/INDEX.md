# 分子动力学开发任务索引

| 任务 | 参考 |
| --- | --- |
| 新增模块、核查 Fortran 接口和数值验证 | [C01 新模块](checklists/C01-new-module.md) |
| 状态、配置和检查点 | [F01 对象与状态协议](foundations/F01-object-protocol.md) |
| 坐标所有权、数组视图和生命周期 | [F02 视图与内存](foundations/F02-view-memory.md) |
| 参数容器与力场文件 | [F03 参数容器](foundations/F03-parameter-container.md)、[D17 参数文件](domain/D17-参数文件.md) |
| 按阶段测性能 | [F04 计时器](foundations/F04-计时器.md) |
| 积分、控温控压和几何约束 | [D01 Velocity Verlet](domain/D01-积分器.md)、[D02 控温控压](domain/D02-控温控压.md)、[D03 SHAKE/RATTLE](domain/D03-约束.md) |
| 组织能量与梯度、实现键合或非键项 | [P01 能量分派](playbook/P01-energy-dispatch.md)、[D13 键合项](domain/D13-键合项.md)、[D14 非键项](domain/D14-非键项.md) |
| 周期静电和构型优化 | [D09 Ewald](domain/D09-Ewald.md)、[D12 优化器](domain/D12-优化器.md) |
| 选择 QM 接口、验证输出与对接 AIMD | [P02 QM 接口选择](playbook/P02-qm-interface-choice.md)、[D05 QM 后端](domain/D05-QM后端接口.md)、[D11 AIMD 驱动](domain/D11-AIMD驱动.md) |
| 分片均衡和邻域通信 | [D15 负载均衡](domain/D15-负载均衡.md)、[D16 ghost/halo 交换](domain/D16-ghost交换.md) |
