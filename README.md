![ZJH-111111 · Agent 可靠性、Go 后端与推理系统](experiments.svg)

**计算机科学与技术 · 2028 届**　/　ICPC 亚洲区域赛银牌 × 2　/　`Go` `Python` `C++`

在排障 Agent 开发和 C++ 服务向 Go 迁移的实习中，我经常思考，测试通过究竟能证明什么？下面三个项目用合成数据复现工程中的判断难题，附源码、对照实验和失败案例。

### [Traceproof](https://github.com/ZJH-111111/traceproof)　·　告警解除，服务就恢复了吗？

用 SQLite 模拟人工审批、执行前重验和变更后复核。**8 个工作线程并发提交同一操作，只写入 1 次变更**。把告警阈值从 80 调到 100 ms 后，95 ms 的延迟不再触发告警，却仍未达到服务目标。

评测按任务独立计数。同一结论重复 9 次时，按结论的覆盖率为 75%，实际只解决了 **1/4** 的任务。

[评测报告](https://github.com/ZJH-111111/traceproof/blob/main/docs/replay.png)　·　[审批状态机](https://github.com/ZJH-111111/traceproof/blob/main/traceproof/review.py)　·　[并发与回滚测试](https://github.com/ZJH-111111/traceproof/blob/main/tests/test_review.py)

### [replaydiff](https://github.com/ZJH-111111/replaydiff)　·　新旧服务都漏了同一条请求，谁能发现？

用 Go 将独立请求清单和两份响应按 ID 三路归并，核对运行完成状态与数据快照。在 **25,000 对响应**上，四种配置各自检出 **250/250** 个预置回归，逐条核对了请求 ID、字段路径和变化前后的值。

单独测量双文件模式，预排序后流式处理的峰值工作集中位数由 **243.81 降至 14.69 MiB**。该组测量不含上游排序和清单校验成本。

[完整性验收](https://github.com/ZJH-111111/replaydiff/blob/main/docs/plan.md)　·　[全量核验脚本](https://github.com/ZJH-111111/replaydiff/blob/main/bench/verify.py)　·　[性能记录](https://github.com/ZJH-111111/replaydiff/blob/main/bench/RESULTS.md)

### [PrefixLab](https://github.com/ZJH-111111/prefixlab)　·　多复用一些 token，值得多花多少索引维护开销？

固定准入策略，把通用缓存换成有界的纯键 LRU 索引。两组各 3,456 条请求，自适应策略的 **CPU 模拟耗时分别降低 46.79% 和 46.49%**。三种策略合计 275,328 次逐请求对照均一致。

再固定纯键索引。第一组中，自适应策略比普通 LRU 少预填充 5,088 个 token，但模拟多花 15.56 ms。实际 GPU 收益仍需在推理引擎上验证。

[原始计时](https://github.com/ZJH-111111/prefixlab/blob/main/results/index-bench.json)　·　[纯键索引](https://github.com/ZJH-111111/prefixlab/blob/main/prefixlab/index.py)　·　[预算热图](https://github.com/ZJH-111111/prefixlab/blob/main/results/study.svg)
