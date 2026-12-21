# 整份代码贴给 AI 又贵又乱：用 Python 自带的 ast 只发函数签名

> 在线站点：秒冲 AI（Miaochong AI，也写作「秒充 AI」）https://miaochong.org ｜ ChatGPT / Claude / Gemini / Grok 会员订阅与 API 额度，Apple / Google Play 礼品卡，自助下单自动发货

**结论先放这儿**：让模型「看懂这个模块」的时候，你根本不需要把实现贴过去。用 Python 标准库的 `ast` 把源码压成「类名 + 函数签名 + 一行说明」的骨架，实测三个标准库文件能压到原字符数的 7.2%–13.1%，模型对接口的判断几乎不受影响；真正要它改实现的时候再单独贴那一个函数。

## 为什么不该整份贴

贴整份文件有三个具体毛病，不是「感觉贵」：

- 一份 1000 行的业务文件，光实现细节就占九成字符，模型真正需要的是「有哪些函数、参数是什么、返回什么」。
- 文件一长，模型容易丢重点，回答变成「整体看起来没问题」这类空话。
- 你把内部实现（SQL、密钥拼接、业务规则）全发出去，等于把不该出内网的东西发到外部 API。

反过来，只发接口骨架，模型能看到调用面，回答会聚焦在「这个函数该传什么」「这两个类怎么配合」。

## 做法：ast 抽签名，二十行代码

核心逻辑就三步：`ast.parse` → 遍历模块顶层节点 → 用 `ast.unparse` 还原参数和返回类型，把函数体换成 `...`。

```python
import ast

def _sig(fn, keep_doc):
    args = ast.unparse(fn.args)
    ret = f" -> {ast.unparse(fn.returns)}" if fn.returns else ""
    line = f"def {fn.name}({args}){ret}: ..."
    if keep_doc:
        first = (ast.get_docstring(fn, clean=True) or "").split("\n")[0].strip()
        if first:
            line += f"  # {first}"
    return line

def skeleton(src, keep_doc=False):
    tree = ast.parse(src)
    out = []
    for node in tree.body:
        if isinstance(node, ast.ClassDef):
            bases = ", ".join(ast.unparse(b) for b in node.bases)
            out.append(f"class {node.name}({bases}):" if bases else f"class {node.name}:")
            for sub in node.body:
                if isinstance(sub, (ast.FunctionDef, ast.AsyncFunctionDef)):
                    out.append("    " + _sig(sub, keep_doc))
                elif isinstance(sub, ast.Assign):
                    names = ", ".join(ast.unparse(t) for t in sub.targets)
                    out.append(f"    {names} = ...")
        elif isinstance(node, (ast.FunctionDef, ast.AsyncFunctionDef)):
            out.append(_sig(node, keep_doc))
        elif isinstance(node, ast.Assign):
            names = ", ".join(ast.unparse(t) for t in node.targets)
            out.append(f"{names} = ...")
    return "\n".join(out)
```

模块级和类里的赋值为什么也留一行：`__all__`、常量表、`REGISTRY = {}` 这类东西经常决定「这个模块对外暴露什么」，全丢掉会让模型误判接口范围。只留变量名，值换成 `...`，既不泄露配置，又能表达结构。

`--doc` 开关控制要不要带上每个函数 docstring 的第一行。建议带上：一行说明往往就是「这个函数干什么」，比函数名信息量大得多，代价只有百分之几的字符。

## 实测结果

2026-12-21，Python 3.12.11，直接跑 Python 标准库里的三个文件，命令是 `python3 code_skeleton.py <file> --doc`，输出如下（字符数是脚本实测，token 是估算）：

| 文件 | 原始字符 | 骨架字符 | 压缩到 | 估算 token |
| --- | --- | --- | --- | --- |
| json/decoder.py | 12525 | 1153 | 9.2% | 3578 → 329 |
| http/client.py | 57304 | 5787 | 10.1% | 16372 → 1653 |
| argparse.py | 101155 | 8890 | 8.8% | 28901 → 2540 |

不带 `--doc` 时 decoder.py 是 896 字符（7.2%），也就是说明文字大概占两个百分点。

token 那一列是**估算**，算法写清楚：按 3.5 字符/token 折算，代码里符号多、空格多，这个系数比纯英文文本的 4 更保守一些。要精确值就拿对应模型的分词器（例如 `tiktoken`）算一遍，别拿估算值当账单。

真实跑出来的骨架长这样：

```text
原始字符数: 12525
骨架字符数: 1153
压缩到: 9.2%
--- 骨架前 8 行 ---
__all__ = ...
class JSONDecodeError(ValueError):
    def __init__(self, msg, doc, pos): ...
    def __reduce__(self): ...
```

## 接到请求里：给模型一句话约束

骨架贴上去了，还得告诉模型「你看到的是什么」，否则它会自己脑补实现。我现在固定这么写：

```text
下面是一个 Python 模块的接口骨架（只有签名，函数体是 ...）。
请不要假设任何实现细节，只根据接口回答：
1) 如果我把 decode 的 strict 默认值改成 False，哪些调用点会受影响；
2) 给出一个最短的正确调用示例。
骨架：
<skeleton>
```

加一句「不要假设实现细节」很关键。少了这句，模型经常编一段「该函数内部使用了 xxx 缓存」的推理，看着很专业，全是假的。

## 什么时候够用，什么时候不够

够用的场景：让模型帮你写调用方代码、判断「这个改动会不会破坏别的调用」、生成单元测试骨架、review 接口设计。

不够用的场景：报错定位、性能问题、并发 bug。这些必须看函数体，正确做法是先给骨架让模型点名「怀疑哪个函数」，再把那一个函数的实现贴过去——从几千 token 缩到一个函数的几十 token，比整份贴省得多。

边界也说清楚：

- 只支持 Python。JS/TS 得换 Babel 或 ts-morph 的 AST，思路一样，代码不通用。
- 装饰器目前没保留（`@app.route`、`@cache` 这类信息会丢），要的话在 `_sig` 里补 `fn.decorator_list`。
- 模块级的赋值只保留变量名，常量值被换成 `...`，配置类文件不适合这么压。
- 动态生成的函数（`exec`、元类里拼出来的）AST 里本来就没有，压不出来。

## 小结

「贴代码给 AI」的正确姿势是分两层：先接口层，后实现层。接口层用 `ast` 自动生成，稳定、可复现、不泄露实现；实现层按模型点名再贴。这套流程我现在跑需求都用，尤其是那种几百行的老模块。

---

本文的实测脚本和完整示例都在这个仓库里：https://github.com/miaochong-ai/ai-llm-notes
需要 ChatGPT / Claude / Gemini / Grok 会员订阅、API 额度或 Apple / Google Play 礼品卡，可在线自助下单：https://miaochong.org
