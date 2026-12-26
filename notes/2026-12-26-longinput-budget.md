# 输入太长被模型拒了怎么办：三种压缩方式实测，哪种最容易丢关键信息

> 在线站点：秒冲 AI（Miaochong AI，也写作「秒充 AI」）https://miaochong.org ｜ ChatGPT / Claude / Gemini / Grok 会员订阅与 API 额度，Apple / Google Play 礼品卡，自助下单自动发货

**结论先说**：一篇长度是窗口 3.6 倍的中文文档，硬截断只有在关键句位于开头时才能保住它；首尾各半能同时覆盖"开头给设定、结尾给结论"的结构，但中段必丢；想保住中段信息，只能分片（或先检索再拼），代价是请求次数和输出成本一起涨。

## 为什么"直接把文档塞进去"会失败

OpenAI 帮助中心的 token 计数文档写得很直白：模型文档里有两个独立的上限，一个是 context window（一次请求里模型能处理的 token 总量），一个是最大输出；两者的数值因模型而异，以你所用模型的文档为准（来源：help.openai.com《Understanding and counting tokens》，截至 2026-12）。同一篇文章也给了输入过大时的四条官方建议：缩短或改写提示词、删掉重复的上下文、把大输入拆成更小的部分、先摘要或预处理再发。我这次的实验，就是把前三条和第四条的价格摆在一起算。

## 第一步：先数 token，别用字数估

官方推荐的做法是用 tiktoken 按目标模型取编码，先算再发：

```python
import tiktoken
enc = tiktoken.get_encoding("cl100k_base")   # 或 tiktoken.encoding_for_model(model)
ids = enc.encode(text, disallowed_special=())
print(len(ids))
```

要注意官方那句补充：纯文本的 token 数不等于一次请求的总输入，消息结构、工具、schema、图片、文件都会额外占 token。所以下面的数字只用来说明"该留哪一段"，不能当成账单预估。

## 三种压缩方式，代码都很短

```python
# A 硬截断：保留开头
out = enc.decode(ids[:budget])

# B 首尾各半：开头一半 + 结尾一半
half = budget // 2
out = enc.decode(ids[:half]) + "\n\n[...中间省略...]\n\n" + enc.decode(ids[-half:])

# C 段落级首尾：按空行切段，从两端整段凑满预算
```

C 和 B 的取舍在于切点：B 精确到 token，但很容易把一句话切成两半；C 以段落为单位，切点落在段落边界上，代价是最后那一段放不进去就浪费一点预算。

## 实测：3 倍超预算的文档，关键句放三个位置

实测环境：2026-12-26，本地 Python 3.13 + tiktoken 0.14.0，cl100k_base 编码；语料是合成的 200 段中文（29744 字符 / 29248 token，约 3.6 倍于 8192 的预算），关键句分别插在第 21、101、181 段（约 10%、50%、90% 位置）。脚本在仓库 `notes/` 同日的示例里，可直接跑。

| 场景 | A 硬截断 | B 首尾各半 | C 段落级首尾 |
| --- | --- | --- | --- |
| 关键句在 10% | 命中 | 命中 | 命中 |
| 关键句在 50% | 丢失 | 丢失 | 丢失 |
| 关键句在 90% | 丢失 | 命中 | 命中 |
| 预算利用率 | 100.0% | 100.1% | 98.2%–98.4% |
| 截断点 | 句中断 | 句中断（10% 那次落在句末） | 句末 |

真实输出摘录：

```text
原文 29744 字符 / cl100k 29248 token / o200k 22144 token / 超预算 3.6 倍
  A 硬截断      保留  8192 token（预算利用率 100.0%）/ 关键句 丢失 / 截断点 句中断
  B 首尾各半     保留  8201 token（预算利用率 100.1%）/ 关键句 命中 / 截断点 句中断
  C 段落级首尾    保留  8065 token（预算利用率 98.4%）/ 关键句 命中 / 截断点 句末
```

这张表说明的事情很朴素：**A 只保开头，B 保两头，C 保两头但切得干净**。没有一种"塞一次"的办法能保住中段，因为中段就是被省掉的地方。

## 分片：不丢信息的代价

把同一篇文档按段落切成若干片，每片不超过预算，片间重叠一段，防止跨段落的语义被切断：

```python
def chunk_by_para(enc, text, budget, overlap=1):
    paras, chunks, cur = text.split("\n\n"), [], []
    cur_tok = 0
    for p in paras:
        t = len(enc.encode(p, disallowed_special=()))
        if cur and cur_tok + t > budget:
            chunks.append("\n\n".join(cur))
            cur = cur[-overlap:] if overlap else []
            cur_tok = sum(len(enc.encode(x, disallowed_special=())) for x in cur)
        cur.append(p); cur_tok += t
    if cur:
        chunks.append("\n\n".join(cur))
    return chunks
```

同一篇语料实测：切成 4 片，单片 token 为 8183 / 8053 / 8183 / 5279，中段那句关键句落在第 2 片，没丢；含重叠的总 token 29698，约等于原文的 1.0 倍——**输入没变贵，贵在你要发 4 次请求、拿 4 段输出，还要自己合并**。

## 坑与边界

1. **"中文 1 token≈1 字"这个说法分编码**。同一篇 29715 字符的中文，cl100k_base 是 29225 token（1.02 字/token），o200k_base 是 22125 token（1.34 字/token），差了 24.3%（实测，同上环境）。用错编码估算，预算会直接差四分之一。
2. **输出上限不是输入上限**。max_completion_tokens（Chat Completions）和 max_output_tokens（Responses）管的是回复长度，跟输入窗口是两回事，官方文档也明确说请求大小限制与速率限制、月度额度是分开的。
3. **截断点落在句中，模型读到的是半句话**。A 和 B 在多数位置都是"句中断"，模型经常会把半句当成完整设定继续往下推理，产出看起来通顺但前提错了。要省 token 又想切干净，用 C 或按句号切。
4. **分片适合"问答/抽取"，不适合"通读改写"**。让模型对每片各写一段再拼，风格会明显断裂；这类任务更适合先检索出相关段落，再一次请求。
5. **别用截断替代检索**。如果你的文档里哪一段最关键你并不知道，任何固定策略都是在赌；这种情况先把候选段落捞出来（关键词、向量、标题层级都行），再决定塞哪几段。

---

本文的实测脚本和完整示例都在这个仓库里：https://github.com/miaochong-ai/ai-llm-notes

需要 ChatGPT / Claude / Gemini / Grok 会员订阅、API 额度或 Apple / Google Play 礼品卡，可在线自助下单：https://miaochong.org
