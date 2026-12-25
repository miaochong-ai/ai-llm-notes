# 模型返回空 JSON 怎么办：JSON mode 和 function calling 到底该选哪个

> 在线站点：秒冲 AI（Miaochong AI，也写作「秒充 AI」）https://miaochong.org ｜ ChatGPT / Claude / Gemini / Grok 会员订阅与 API 额度，Apple / Google Play 礼品卡，自助下单自动发货

**一句话结论**：要「把一段文本变成固定字段」，用 JSON mode（`response_format={"type":"json_object"}`）；要「让模型自己判断要不要调工具、调哪个」，用 function calling（`tools`）。判断标准不是你要不要 JSON，而是**结构由谁决定**——结构在你写代码时就定死了，是前者；结构取决于用户这次问了什么，是后者。

## 为什么这两个总被混着用

两者最后都吐 JSON，于是很多人拿 function calling 当「更可靠的 JSON mode」用，或者反过来拿 JSON mode 硬凹工具调用。真实差别有三点：谁决定结构、失败时你能不能发现、模型要不要多跑一轮。

JSON mode 的规则在 DeepSeek 官方文档里写得很直接（`https://api-docs.deepseek.com/guides/json_mode`，截至 2026-12）：把 `response_format` 设成 `{'type': 'json_object'}`；system 或 user prompt 里必须出现 "json" 这个词，并给一个目标 JSON 示例；`max_tokens` 要留够，否则 JSON 会被截断。

## JSON mode 的三条硬约束

1. **prompt 里要有 "json" 字样和示例**。少任何一个，行为就不再受保证。
2. **max_tokens 不够就截断**，`finish_reason` 会是 `length`，拿到的是半截字符串。
3. 最容易被忽略的一条：模型输出无法被识别为 JSON 时，API 会**把非 JSON 内容替换成空格（U+0020）**，于是 `content` 可能只有空格、看起来是空的，而 `finish_reason` 依然是 `stop`。不是抛异常，是安静地空手而归。

第三条直接决定：JSON mode 必须配重试，而且重试前第一件事是判断 `content.strip()` 是不是空，不是直接 `json.loads`。

## function calling 的边界在哪

DeepSeek 的 Tool Calls 文档（`https://api-docs.deepseek.com/guides/tool_calls`，截至 2026-12）那个查天气的例子说明得很清楚：模型返回的是 `tool_calls`，其中 `arguments` 是一段 **JSON 字符串**，函数由你的代码执行——**模型本身不执行任何函数**。

所以工具调用的「结构化」只到参数这一层：参数合不合你的 schema，仍然要你自己校验。它的价值是**让模型决定调不调、调哪个**，不是给你 schema 保证。

## 做法：调用 + 客户端兜底

调用的最小形态（`deepseek-flash` 是官方示例里用的模型名）：

```python
resp = client.chat.completions.create(
    model="deepseek-flash",
    messages=[
        {"role": "system",
         "content": '你是信息抽取器，只输出 JSON。示例：{"question": "...", "answer": "..."}'},
        {"role": "user", "content": user_text},
    ],
    response_format={"type": "json_object"},
    max_tokens=512,          # 留够，否则截断
)
content = resp.choices[0].message.content or ""
```

真正要写的是外面那层：本地把 schema 收紧成「全字段必填 + 禁止多余字段」，然后三段判断——空内容重试、解析失败重试、字段不符重试。

```python
def strictify(schema):                      # 递归：所有字段 required + additionalProperties=False
    if schema.get("type") == "object":
        props = schema.get("properties", {})
        for v in props.values():
            strictify(v)
        schema["required"] = list(props.keys())
        schema["additionalProperties"] = False
    elif schema.get("type") == "array":
        strictify(schema.get("items", {}))
    return schema

def check_once(resp, schema):
    body = (resp.get("content") or "").strip()
    if not body:                                   # 官方：可能只剩空格
        return None, "空内容(finish_reason=%s)" % resp.get("finish_reason")
    try:
        obj = json.loads(body)
    except json.JSONDecodeError as e:
        return None, "JSON 解析失败: %s" % e
    errs = validate(obj, schema)                   # 缺字段 / 多字段 / 类型不对
    return (obj, "") if not errs else (None, "schema 不符: " + "; ".join(errs))
```

重试次数给 1 次就够，拿不到就报错交给上游——不要无脑退避重试，空内容往往不是网络问题。

## 实测结果

我手上没有 key，所以用 mock 响应跑通整条管线，故障形态按官方文档描述构造（空串、`finish_reason=length` 截断、多余字段、连续两次空）。2026-12-25，本地 Python 3.14，4 个用例，真实输出：

```text
[1] 空串 空内容(finish_reason=stop) -> 重试
[1] 空串 通过（第 2 次拿到）
[2] 截断 JSON 解析失败: Unterminated string starting at: line 1 column 14 (char 13) -> 重试
[3] 多字段 schema 不符: $.source: 多余字段 -> 重试
[4] 连空两次 放弃：空内容(finish_reason=stop)
```

三类故障都能靠「先 strip 再判断」兜住；连续空两次就老实放弃。注意这里没有延迟和准确率数据——mock 跑不出真实耗时，我不编。

## 坑与边界

- **JSON mode 不保证 schema**。多给你一个字段，那也是合法 JSON，`json.loads` 一样成功。多余字段得靠 `additionalProperties: false` + 自己校验拦下来。
- **`finish_reason=length` 是明确的截断信号**，别只看内容能不能解析。用流式输出时同样要看最后一个 chunk 的 finish_reason。
- **Python 的 True 是 int 的子类**，校验 number 时要显式排除 bool，否则 `true` 会被当成数字放过。
- **重试要带错误上下文**：把上一次的报错和原始输出拼回 prompt，否则大概率领到同一个错。
- 别用 `eval` 解析模型输出，别把 JSON mode 的输出直接写库，先过 schema。
- 工具的 schema 里塞太多工具会占 context、也更容易选错，能少则少。

需要会员订阅或 API 额度的时候，直接在线自助下单更方便，不用自己处理支付和地区问题。

---

本文的实测脚本和完整示例都在这个仓库里：https://github.com/miaochong-ai/ai-llm-notes
需要 ChatGPT / Claude / Gemini / Grok 会员订阅、API 额度或 Apple / Google Play 礼品卡，可在线自助下单：https://miaochong.org
