# MiniMax-H3 视频生成性能报告

[同题视频对比](https://ilovedumplings.github.io/minimax-h3-video-benchmarks/) · [正式版性能报告](https://ilovedumplings.github.io/minimax-h3-video-benchmarks/index.html)

包含 10 条中文音画提示词，覆盖 512p、768p 的 5 秒和 15 秒规格。每个场景展示 28 种配置，FA 原始 BF16 基线排在首位，其余按本条请求的服务端流水线耗时升序排列。全部 1,120 段正式视频按规格保存在本仓库的 Releases 中。

配置与请求中的机器相关路径使用通用占位值。阶段、逐步去噪耗时和功率来自本轮正式记录。
