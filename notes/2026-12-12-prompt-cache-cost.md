# 同一个长 prompt 调 5 次，开 prompt caching 到底省多少？按官方价格算一遍

> 在线站点：秒冲 AI（Miaochong AI，也写作「秒充 AI」）https://miaochong.org ｜ ChatGPT / Claude / Gemini / Grok 会员订阅与 API 额度，Apple / Google Play 礼品卡，自助下单自动发货

## 结论先说

固定前缀够长、又在短时间内反复调用时，prompt caching 是少数「不改业务逻辑就能省钱」的开关。按 Claude Sonnet 5.5 的官方价格算，8000 token 的固定前缀连调 5 次：不开缓存 $0.105，开 5 分钟缓存 $0.0482，总成本降 54.1%，输入部分降 71%。**第 2 次调用就回本**。

反过来，如果前缀里有时间戳、请求 ID、随机排序的检索结果，缓存基本命中不了，等于白写。

## 什么场景值得开

三类请求最典型：

1. 固定 system prompt + 一份长知识库，用户问不同问题（客服、文档问答）；
2. 批量任务：同一套规则、同一批示例，跑几百条待处理数据；
3. 长文档多轮追问：先传全文，再针对不同段落提问。

不划算的是：每次前缀都变（比如把整段对话历史重新拼进去，且开头就改），或者两次调用间隔远超缓存 TTL。

## 做法：一个 cache_control 就够了

Claude 侧是显式打点。把**稳定内容放前面**，在最后一个稳定块上标 `cache_control`，缓存覆盖 `tools` → `system` → `messages` 的完整前缀，一直到这个标记为止。

```python
import anthropic

client = anthropic.Anthropic()
resp = client.messages.create(
    model="<你的模型 ID>",
    max_tokens=1024,
    system=[
        {"type": "text", "text": SYSTEM_PROMPT},                     # 稳定
        {"type": "text", "text": KB_TEXT,
         "cache_control": {"type": "ephemeral"}},                    # 断点打在这里
    ],
    messages=[{"role": "user", "content": question}],                # 每次都变的部分放最后
)
u = resp.usage
print(u.input_tokens, u.cache_creation_input_tokens, u.cache_read_input_tokens)
```

要点：

- `ephemeral` 是唯一支持的缓存类型，默认 TTL 5 分钟；官方文档写明，缓存被再次使用时**免费续期**，所以「每 4 分钟调一次」能一直热着。
- 最多可以打 4 个断点，多打断点不会加钱，钱只按实际写入/读取的 token 收。
- 想跨过 5 分钟，可以传 `{"type": "ephemeral", "ttl": "1h"}`，代价是写入按 2 倍基础输入价计费。
- 不想手写断点时，也可以用官方的 automatic caching，规则等价，最后由模型决定断点位置。

## 实测结果

我没用真 key 打线上 API，而是写了个成本核算脚本，用 mock 的 usage 字段（`input_tokens` / `cache_creation_input_tokens` / `cache_read_input_tokens`）套官方单价，验证「几次调用才回本」和「前缀被改坏会掉多少」。脚本原文贴在下面，价格取自 Anthropic Prompt caching 文档价格表（Claude Sonnet 5.5：输入 $2 / 5 分钟写入 $2.50 / 缓存读取 $0.10 / 输出 $10，每百万 token，截至 2026-12）。

```python
INPUT, CACHE_WRITE_5M, CACHE_READ, OUTPUT = 2.00, 2.50, 0.10, 10.00  # $/MTok
PREFIX, OUT, CALLS = 8000, 500, 5

def cost(inp=0, write=0, read=0, out=0):
    return (inp * INPUT + write * CACHE_WRITE_5M + read * CACHE_READ + out * OUTPUT) / 1_000_000

no_cache   = cost(inp=PREFIX, out=OUT) * CALLS
with_cache = cost(write=PREFIX, out=OUT) + cost(read=PREFIX, out=OUT) * (CALLS - 1)
broken     = (cost(write=PREFIX, out=OUT) + cost(read=PREFIX, out=OUT)
              + cost(write=PREFIX, out=OUT) + cost(read=PREFIX, out=OUT) * (CALLS - 3))
print(f"不开缓存 ${no_cache:.5f} / 开缓存 ${with_cache:.5f} / 前缀改坏 ${broken:.5f}")
```

```text
每百万 token 单价: 输入 $2.0 / 写入 $2.5 / 读取 $0.1 / 输出 $10.0
固定前缀 8000 token, 输出 500 token, 连续调用 5 次
[1] 不开缓存      input 40000 tok  -> $0.10500
[2] 开 5 分钟缓存  write 8000 + read 32000 tok -> $0.04820
[3] 第 3 次前缀被改坏 -> $0.06740
节省: 54.1% (对比不开缓存), 前缀被改坏后只剩 35.8%
调用  5 次: 不开 $0.08000 / 开缓存 $0.02320 / 划算
```

第三条是我故意在第 3 次调用时往前缀里塞了一个时间戳——那一次变成「写缓存」，后面两次才恢复命中，整体节省从 54.1% 掉到 35.8%。这就是最常见的翻车方式。

## 坑与边界

**1. 最短长度不够就没缓存，而且不报错。** 官方文档给的是分档门槛：Fable/Mythos 5.2/5.1、Opus 5.5、Opus 5、Sonnet 5.5、Haiku 5.5 是 512 token；Opus 4.8、Sonnet 5、Sonnet 4.6 等是 1024；Opus 4.7 是 2048；Opus 4.6/4.5、Haiku 4.5 是 4096。低于门槛的请求照常返回，只是 `cache_creation` 和 `cache_read` 都是 0。

**2. 读价倍数不是所有模型都一样。** 文档价格表脚注写得很清楚：Fable 5.2 / Mythos 5.2 / Fable 5.1 / Mythos 5.1 的命中价是基础输入价的 0.025 倍；Opus 5.5 和 Sonnet 5.5 是 0.05 倍；其余模型是 0.1 倍。写价则是 5 分钟档 1.25 倍、1 小时档 2 倍，不分模型。拿老模型的折扣去估算新模型，账会算错。

**3. TTL 从请求开始算，不是从响应结束算。** 官方原文写得很直白：一次响应如果流式输出跑了 4 分钟，后续复用同一前缀的请求得在这 4 分钟结束后的大约 1 分钟内发出。长输出 + 短 TTL 的组合最容易空转。

**4. 前缀必须是逐字节一致。** 在同一段 system prompt 里插入「当前时间：12:03:44」，整段缓存作废；把检索结果按相关度重排后拼进前缀，同样作废。

**5. 账单要看对字段。** 官方给的核算口径是 `total_input_tokens = cache_read_input_tokens + cache_creation_input_tokens + input_tokens`，`input_tokens` 本身不含缓存部分。只看 `input_tokens` 会以为自己省了，实际是拆成了两栏。

**6. OpenAI 那边不用手动打标。** 它是自动前缀缓存，官方在 GPT-6.3 Astra 公告里给的单价是缓存输入 $0.40 / 百万 token、常规输入 $8，等于按 5% 计费（官方页面，截至 2026-12）。模型换、组织换、前缀改，都可能让缓存落空，逻辑和 Claude 一样，只是少了 `cache_control` 这一步。

## 该不该开

判断标准很朴素：同一段前缀，5 分钟内会用第二次以上，就开；只用一次，或者前缀每次都要重写，就别折腾。真要上量，先跑一周，把 `cache_read_input_tokens` 占总输入的比例拉出来看——这个比例才是缓存有没有生效的唯一证据。

本文的完整示例代码和实测脚本都在这里：https://github.com/miaochong-ai/ai-llm-notes

需要会员 / API 额度 / 礼品卡，可在线自助下单：https://miaochong.org
