# 昇腾推理部署与性能

- **版本配套**。记录模型版本、权重精度、驱动、固件、CANN、引擎版本和设备型号。按该引擎版本的安装文档核对配套；用独立测试进程或用户批准的测试环境运行。[vLLM Ascend 安装说明](https://docs.vllm.ai/projects/ascend/en/latest/getting_started/installation.html)
- **精度基线**。固定分词器、解码设置、种子及输入输出长度。先用公开或合成样本比较高精基准和目标精度。若量化导致差异，比较首个偏离的 token 或层，记录量化方式、校准集范围和回退到高精度后能否复现差异。
- **性能基线**。分别统计首 token 时延、输出 token 间隔、吞吐和峰值显存。固定并发、请求长度分布和采样窗口。确认瓶颈在 prefill、decode、调度、主机或设备，再评估批大小、缓存和并行策略。[vLLM Ascend 性能基准](https://docs.vllm.ai/projects/ascend/en/latest/developer_guide/performance_and_debug/performance_benchmark.html) · [MindIE 服务化调优工具](https://www.hiascend.com/document/detail/zh/mindie/20RC1/mindieservice/servicedev/mindie_service0326.html)
- **材料与权限**。日志尽量保留聚合耗时、错误分类和版本信息。分析前确认采样文件是否包含用户提示、生成内容或模型内部数据。服务部署、网络暴露和外部上传按用户授权执行。
