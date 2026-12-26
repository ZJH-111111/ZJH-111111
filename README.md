![ZJH-111111 · Agent reliability, Go backend and LLM inference](experiments.svg)

**计算机科学与技术 · 2028 届**　/　ICPC 亚洲区域赛银牌 × 2　/　`Go` `Python` `C++`

实习时，我参与了排障 Agent 开发和 C++ 服务向 Go 的迁移。下面三个项目用合成数据复现我感兴趣的工程问题，每个实验都保留了对照组和失效场景。

### [Traceproof](https://github.com/ZJH-111111/traceproof)　·　Agent 答对了，引用就一定有效吗？

5 次并发查询的 945 种合法时序中，**249 种**会让最后返回的查询给出正确答案，却引用了旧证据。用增量状态机在发布前检查引用，再用递推和穷举交叉验证。

[回放截图](https://github.com/ZJH-111111/traceproof/blob/main/docs/replay.png)　·　[补查实验与 288 个反例](https://github.com/ZJH-111111/traceproof/blob/main/docs/experiments.md)　·　[状态机](https://github.com/ZJH-111111/traceproof/blob/main/traceproof/core.py)

### [replaydiff](https://github.com/ZJH-111111/replaydiff)　·　迁移验收需要把全部响应放进内存吗？

按请求 ID 流式归并 JSONL，精确比较大整数和十进制数。25,000 对预排序响应的五轮本机测试中，峰值工作集中位数从 **232.02 降到 14.17 MiB**，两种模式均检出 250 个预置回归。

[规模对照图](https://github.com/ZJH-111111/replaydiff/blob/main/bench/scale.svg)　·　[逐轮测量](https://github.com/ZJH-111111/replaydiff/blob/main/bench/RESULTS.md)　·　[归并实现](https://github.com/ZJH-111111/replaydiff/blob/main/diff.go)

### [PrefixLab](https://github.com/ZJH-111111/prefixlab)　·　哪些前缀值得占用 KV 缓存？

用过去 8 次请求的复用量选择下一次写入策略。固定 8 个块、每块 16 个 token，在 3,456 条合成请求的 CPU 回放中，比 LRU 少预填充 **5,088 个 token**。放大预算后，部分场景出现负收益。

[预算热图](https://github.com/ZJH-111111/prefixlab/blob/main/results/study.svg)　·　[逐种子结果](https://github.com/ZJH-111111/prefixlab/blob/main/results/seeds.csv)　·　[在线策略](https://github.com/ZJH-111111/prefixlab/blob/main/prefixlab/cache.py)
