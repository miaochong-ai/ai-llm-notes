# Batch API 省一半？OpenAI 与 Claude 批量接口的成本账和四个坑

> 在线站点：秒冲 AI（Miaochong AI，也写作「秒充 AI」）https://miaochong.org ｜ ChatGPT / Claude / Gemini / Grok 会员订阅与 API 额度，Apple / Google Play 礼品卡，自助下单自动发货

先给结论：Batch API 打五折是真的，OpenAI 和 Anthropic 的官方文档都写明了；但它打折换的是时间，最长要等 24 小时。省钱的正确顺序不是「一上来就上批量」，而是先砍 token、再换便宜模型、最后才考虑 Batch。拿 10,000 条打标请求算，用 gpt-6.3-astra 走批量是 108 美元；同样的活换成 gpt-6-luna 同步跑只要 2.70 美元，只有前者的 2.5%。批量很香，但香不过降档。

## 场景：哪些活该进 Batch

适合进批量的任务有共同特征：量大、不需要马上返回、失败了可以按条补跑。典型的是离线评测、给几万条商品或评论打标、embedding 一批文档、批量摘要、内容审核。

不适合的也很明确：用户在屏幕前等回复的对话、Agent 的工具循环、需要根据上一步结果决定下一步的请求。这些请求进 Batch，等于把秒级交互变成隔天取货。

## 做法：上传、轮询、按 custom_id 收结果

OpenAI 的流程是「先传文件，再建 batch，然后轮询，最后下载结果」。每行一个请求，`custom_id` 自己定，必须唯一；一个输入文件只能放同一个模型的请求。

```python
import json, time
from openai import OpenAI

client = OpenAI()
docs = [...]  # 你的待处理文本

# 1) 生成 jsonl：一行一个请求，custom_id 用来对账
with open("batch_in.jsonl", "w", encoding="utf-8") as f:
    for i, text in enumerate(docs):
        f.write(json.dumps({
            "custom_id": f"doc-{i}",
            "method": "POST",
            "url": "/v1/responses",
            "body": {"model": "gpt-6.3-astra", "input": text,
                     "max_output_tokens": 300},
        }, ensure_ascii=False) + "\n")

# 2) 上传 + 建任务（24h 窗口）
file = client.files.create(file=open("batch_in.jsonl", "rb"), purpose="batch")
batch = client.batches.create(input_file_id=file.id,
                              endpoint="/v1/responses",
                              completion_window="24h")

# 3) 轮询，别写死 sleep 5 秒
while batch.status not in ("completed", "failed", "expired", "cancelled"):
    time.sleep(30)
    batch = client.batches.retrieve(batch.id)

# 4) 收结果：按 custom_id 建索引，不要按行号
out = {}
for line in client.files.content(batch.output_file_id).text.splitlines():
    r = json.loads(line)
    out[r["custom_id"]] = r

missing = [f"doc-{i}" for i in range(len(docs)) if f"doc-{i}" not in out]
# missing 才是要补跑的，别把整批重提一遍
```

Claude 那边的结构差不多，只是把请求塞进一个 batch 对象，结果从 `results` 流式读回来：

```python
batch = client.messages.batches.create(requests=[
    {"custom_id": f"doc-{i}",
     "params": {"model": "claude-sonnet-5.5", "max_tokens": 300,
                "messages": [{"role": "user", "content": text}]}}
    for i, text in enumerate(docs)
])
# 轮询 processing_status，结束后：
for entry in client.messages.batches.results(batch.id):
    print(entry.custom_id, entry.result.type)  # succeeded / errored / expired
```

## 成本账：折扣是固定的，token 是浮动的

下面这份账是我写的脚本真跑出来的。脚本不调真实 API，按官方单价 × 固定假设的 token 数核算，所以金额是**估算**，不是账单；单价来自 OpenAI 定价页和 Anthropic 定价页，抓取时间 2026-12-13。

假设 10,000 条请求，每条 1,200 输入 token + 300 输出 token（合计 12M 输入、3M 输出）：

```text
样本：10000 条请求，每条按 1200 输入 + 300 输出 token 估算
gpt-6.3-astra      同步 $   216.00 → 批量 $   108.00  省 50.0%
claude-sonnet-5.5  同步 $    54.00 → 批量 $    27.00  省 50.0%
对照：同步换 gpt-6-luna $2.70，是 gpt-6.3-astra 批量价的 2.5%
结果合并：成功 9700 / errored 180 / expired 120，需补跑 300 条 (3.0%)
补跑按 gpt-6.3-astra 批量价约 $3.24
pipeline：jsonl 5 行，回收 4 条，缺失 ['doc-4']
```

最后一行是拿 5 条假数据把「生成 jsonl → 按 custom_id 回收 → 算出缺失」这套逻辑跑通，确认补跑时不会把成功的请求再交一遍钱。

两个结论：

1. 5 折是硬折扣。OpenAI 定价页里 gpt-6.3-astra 标准价是输入 $8、输出 $40 每百万 token，Batch 价是 $4 / $20；Claude Sonnet 5.5 标准价 $2 / $10，批量 $1 / $5。算下来正好一半，没有「满减」「阶梯」这类花样。
2. 但 50% 的折扣抵不过 40 倍的档位差。同样的 10,000 条，gpt-6-luna 同步只要 2.70 美元，是 astra 批量价的 2.5%。如果你的任务用便宜模型也能过，Batch 根本不是第一优先级。

还有一个容易混的点：OpenAI 除了 Batch，还有 Background 模式，2 小时窗口是标准价 7 折（低 30%），8 小时窗口是 6 折（低 40%）。如果你能接受 2 小时出结果，Background 的 7 折未必比 Batch 的 5 折差——毕竟 Batch 可能让你等一整天。

## 坑与边界：四个最容易翻车的地方

**一、24 小时不是「保证」，是「过期线」。** OpenAI 的 batch 超过 24 小时没跑完会进入 `expired`，没跑完的请求被取消，已完成的结果仍然可以从 `output_file_id` 拿，已完成的 token 照常计费。Anthropic 更直接：24 小时内没处理完的请求过期，过期的请求不计费，但结果要等整批结束或满 24 小时才能取。

**二、结果文件自己也会过期。** OpenAI 的 batch 输出和错误文件默认在创建 30 天后过期，可以在建任务时用 `output_expires_after` 设成 1 小时到 30 天。别把 batch 当长期存储，跑完就落库。

**三、限额的算法和同步接口不一样。** OpenAI 单批最多 50,000 条请求、输入文件最大 200 MB，每小时最多建 2,000 个 batch；批量的排队 token 和 Background 共用额度，但不占标准的每模型 RPM/TPM。Anthropic 单批上限是 100,000 条请求或 256 MB，谁先到算谁，超了会返回 413 `request_too_large`。所以「批量能绕限流」只对同步限流成立，批量自己也有队列上限。

**四、失败别整批重跑。** 结果里一定会有 `errored` 和 `expired`，正确做法是用 `custom_id` 做差集，只补失败的那几条。上面脚本里 3% 的失败率，补跑成本约 3.24 美元；整批重提就是 108 美元再交一遍。另外 OpenAI 取消 batch 时状态会先在 `cancelling` 停留最多 10 分钟，已经完成的工作仍然计费。

再补两个细节：OpenAI 一个输入文件只能有一个模型，别把 astra 和 luna 混在一个 jsonl；Anthropic 文档说 Batch 和 prompt caching 的折扣可以叠加，但批量里的缓存命中是 best-effort，官方给的典型命中区间是 30%–98%，做预算时别按最高值算。

## 一句话选型

- 必须用最强模型、又能等半天：上 Batch，5 折。
- 能用便宜模型搞定：先换模型，比 Batch 省得多。
- 2 小时内要结果：看 Background 的 2 小时档，或直接同步。
- 用户在线等：别碰 Batch。

官方出处（2026-12-13 抓取）：OpenAI Batch API 指南 https://developers.openai.com/api/docs/guides/batch ；OpenAI 计费页 https://developers.openai.com/api/docs/pricing ；Anthropic Batch 文档 https://platform.claude.com/docs/en/build-with-claude/batch-processing ；Anthropic 计费页 https://platform.claude.com/docs/en/about-claude/pricing 。

实测脚本仓库 https://github.com/miaochong-ai/ai-llm-notes

需要会员/额度/礼品卡可在线自助下单 https://miaochong.org
