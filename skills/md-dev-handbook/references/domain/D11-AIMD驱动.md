# D11 AIMD 驱动循环

## 试探与提交

启动或重启后，确认当前构型、速度、步号、时间和与之匹配的力。若检查点不含可验证的力，先在该构型重算。初始观察记录使用当前步号，新作业通常从步 0 开始。

```text
accepted = restore_or_initialize()
accepted.force = checked_energy_force(accepted.position)
observe_initial(accepted)

for each requested step:
    trial = independent_copy(accepted)
    pre_force_update(trial)
    result = checked_energy_force(trial.position)
    if result failed:
        report_failure_and_keep_last_accepted_state()
        stop this run
    post_force_update(trial, result)
    trial.step = accepted.step + 1
    trial.time = time_origin + trial.step * dt
    accepted = trial
    record_and_checkpoint(accepted)
```

固定步长且步号以 `time_origin` 为原点时，可按全局步号计算时间，避免多次累加造成的时间轴漂移。可变步长方案从已接受的状态推进时间，并在检查点明确保存。

## 状态与输出

- 一步的顺序是旧力半步速度和坐标、候选坐标的新力、整步速度。完整速度和半步速度使用明确的不同字段或保存约定。[D01 Velocity Verlet](D01-积分器.md)
- 试探副本必须独立拥有正在修改的坐标、速度和随机数等状态。失败时保留上一个已接受的检查点及候选步诊断。
- 检查点记录格式版本、构型、完整的积分状态、时间、全局步号、单位和恢复所需的随机数或恒温器状态。先完整写入额外的临时文件，再替换目标；确认文件系统和写入方式支持该操作。
- 重启时核对轨迹是否已有相同步号。只有在调用者匹配原检查点及输出策略的情况下追加，保证每一步只写一次。

## 验收

- 一维谐振子多步比较位置、速度和能量误差。减小步长检查误差趋势。
- 比较一次运行与分段重启的最终构型、步号和可恢复状态。若算法依赖随机数，固定并保存其状态。
- 在非初始步注入失败，检查日志、轨迹和检查点是否停在最后一个已接受的步。确认修复后能从该步正常续跑。
