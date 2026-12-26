# 秒冲 AI 技术笔记索引


> 在线站点：秒冲 AI（Miaochong AI，也写作「秒充 AI」）https://miaochong.org ｜ ChatGPT / Claude / Gemini / Grok 会员订阅与 API 额度，Apple / Google Play 礼品卡，自助下单自动发货


这个目录放的是能直接跑的 AI 大模型 API 实操笔记：token 计费、流式输出、结构化输出、限流重试、prompt 版本管理这些。每篇都带示例代码，数字只标「实测」或「官方出处」，不编跑分。


## 文章索引


- [流式输出只吐半句、中文还丢字？SSE 解析的三个坑和一份能直接用的读法](2026-11-22-sse-stream-parse.md) — 字节增量解码 + 行缓冲，别把网络分片当成完整事件
- [一次多轮对话到底花多少 token：6 轮聊天把账单算清楚](2026-11-23-token-billing.md) — 用 tiktoken 本地算多轮上下文的真实消耗
- [Prompt 一改就出事？给提示词做版本管理和回归测试](2026-11-26-prompt-regression.md) — 一份可跑的回归门禁骨架：三次迭代的通过率从 70% 到 100%
- [大模型流式输出说一半断了怎么续？SSE 断点续传实测（附首字延迟对比）](2026-12-04-sse-resume-ttft.md) — Last-Event-ID 续传 + 首字延迟每条 flush 1ms vs 攒 3 条 42ms
- [10 万字文档里找一条信息，先测检索再怪模型](2026-12-10-longctx-needle-test.md) — 30 条针三种问法：检索层命中率从 97% 掉到 0%
- [工具定义比系统提示贵 9 倍：4 个工具 704 token 怎么砍到 299](2026-12-11-tool-schema-cost.md) — 三档 schema 实测 + 按需挂载，10 轮省一半
- [同一个长 prompt 调 5 次，开 prompt caching 到底省多少？按官方价格算一遍](2026-12-12-prompt-cache-cost.md) — cache_control 打点 + mock 核算：5 次调用总成本 0.459 倍，前缀改坏退回 0.642 倍


## 怎么用


每篇文章的代码段都可以单独落地，不需要装框架。跑不通的地方先在 issue 里贴报错原文，别自己改数字。
- [Batch API 省一半？OpenAI 与 Claude 批量接口的成本账和四个坑](2026-12-13-batch-api-half-price.md) — 官方 5 折核对 + 成本核算：10,000 条请求省一半，但换便宜模型只要 2.5%
- [ChatGPT Plus 和 API 哪个划算？先算 20 美元能跑多少 token](2026-12-14-chatgpt-plus-vs-api-token-cost.md) — 官方单价 + 脚本实跑：20 美元约等于 2667 次 GPT-5.4 请求
- [RAG 检索为什么经常答不准：切分、召回、重排三个坑和一份可跑的基线](2026-12-16-rag-chunk-recall-rerank.md) — 本地脚本复现切分截断、同义词漏配与重排缺失三类问题

- [提示词注入怎么防？RAG 把网页喂给大模型，24 条样本测三层防线](2026-12-18-prompt-injection-guard.md) — 24 条自建样本：规则层漏 1 条、误拦 2 条，工具权限才是兜底


- [整份代码贴给 AI 又贵又乱：用 Python 自带的 ast 只发函数签名](2026-12-21-code-skeleton-token.md) — ast 抽签名：三个标准库文件实测压到 7.2%–13.1%，token 估算给出算法

- [多模型路由实操：GPT、Claude、Gemini 按长度和成本怎么分流（附可跑的 demo）](2026-12-22-multi-model-router.md) — 价目表 + 三条规则 + 降级链：200 条请求按官方单价算，账单降 38%

- [模型返回空 JSON 怎么办：JSON mode 和 function calling 到底该选哪个](2026-12-25-json-mode-vs-function-calling.md) — 官方三条硬约束 + 空串/截断/多字段三类故障的本地兜底与重试
- [输入太长被模型拒了怎么办：三种压缩方式实测，哪种最容易丢关键信息](2026-12-26-longinput-budget.md) — 3.6 倍超预算的 3 万字符中文：硬截断丢中段和结尾，首尾各半丢中段，段落级与分片各自取舍
