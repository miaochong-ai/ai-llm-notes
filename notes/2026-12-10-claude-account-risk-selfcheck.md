# Claude 封号越来越狠：2026 防封环境自检指南（免登录在线测 21 项）

> 2026 年 Claude 的风控是真的紧了。我身边被封的、被反复弹人机验证的、登录进去两分钟又被踢出来的，比去年多不少。
>
> 这篇不讲"包过封号"。我只是把平时排查的那套动作固定下来，做成了一个页面：免登录、不上传账号，21 项过一遍，出 0–100 分和红线清单。
>
> 页面在这（国内服务器，打开就能测）：https://vaecncom.cloud/claude-guard/

---

## 📑 目录

- [1. 先说现象](#1-先说现象)
- [2. 我一开始也以为是 IP 的问题](#2-我一开始也以为是-ip-的问题)
- [3. 五组东西在打架](#3-五组东西在打架)
- [4. 21 项，具体查什么](#4-21-项具体查什么)
- [5. 写这套检测踩的三个坑](#5-写这套检测踩的三个坑)
- [6. 分数怎么定](#6-分数怎么定)
- [7. 怎么用](#7-怎么用)
- [8. 被问最多的几个问题](#8-被问最多的几个问题)
- [9. 最后几句](#9-最后几句)

---

## 1. 先说现象

过去风控主要卡注册这一道，现在订阅、登录、一直用到后面，全程都在打分。

几个变化比较明显：

- **KYC 从"偶发"变成"高频"**：新号上来就高频调用、邮箱一看就是一次性的、IP 在几个国家之间跳，很容易被拉进人工审核；
- **支付端收得更紧**：Stripe 那套 fraud score 会看卡的 BIN、付款时 IP 的 ASN、注册和充值是不是同一个 IP。虚拟卡被批量拒之后还会追溯撤销，钱交了也可能连带封号；
- **共享号基本活不过一个月**：多 IP、多设备、多并发登录，Anthropic 直接按账号倒卖处理，一锅端；
- **代充号跑路**：黑卡套现卡被撤销，账号跟着关联封禁，客服直接失联。

还有一类是最容易被忽略的：**环境本身不自洽**。出口国家、DNS 归属、浏览器时区语言字体、硬件指纹，这几样只要互相打架，账号就会被标记进去。

---

## 2. 我一开始也以为是 IP 的问题

被封那会儿，我的第一反应就是换节点。

换了三个，没用。有的能登进去，用十几分钟又被踢；有的直接卡在验证码上转圈。后来把请求抓下来一条条对，才发现不是某一条线的问题，是一堆小东西叠在一起。

![换节点就像拿创可贴补漏水管](https://vaecncom.cloud/img/claude-guard-pipe.png)

*图：换节点这件事，像拿创可贴去补漏水管——洞还在*

我这边实测出来的组合大概是这样：

- 出口 IP 落在机房段，而且几个地理库互相打架——一个说 US，一个说 CN；
- 主出口看着没问题，但 IPv6 是直连的，DNS 还是本地解析，WebRTC 直接把内网地址报上去了；
- 浏览器时区是 UTC+8，语言是简体中文，出口却在美国；
- 节点一天切七八次，作息时间跟着节点时区漂。

单看每一条都不算什么，凑在一起就很像"非自然用户"。

所以我把这些检查动作固定成了 21 项，做成一个在线页面。填 7 项自评，点一下，剩下 14 项自动测。全程不用登录，也不上传账号密码。

---

## 3. 五组东西在打架

这 21 项我分成五组：NET、LEAK、SYS、HW、ACC。分组不是为了好看，是因为这五组的排查顺序真的不一样——网络和泄漏先看，环境特征再看，账号行为最后自评。

![五组各管一摊](https://vaecncom.cloud/img/claude-guard-groups.png)

*图：五组各管一摊，缺一组就会互相打架*

**NET**：出口本身干不干净。Anthropic 后端会拿请求 IP 去查 ASN 归属，数据中心段、被大量人共用的 VPN 出口池，都是高风险名单上的常客。判断的时候别只看一家地理库，我遇到过三家里面两家说 US、一家说 CN 的情况，这种就是线路不干净。

**LEAK**：主出口正常，但真实位置漏出去了。代理只代理了 HTTP，IPv6 照样直连；DNS 解析走本地；WebRTC 把内网和公网候选地址都报上去。这三条里任意一条成立，等于主动把真实网络环境交上去了。

![主出口干净不代表没漏](https://vaecncom.cloud/img/claude-guard-leak.png)

*图：墙挡住了正门，IPv6 / DNS / WebRTC 把侧门开着*

**SYS**：系统和浏览器自己的特征。时区、语言、字体、区域格式这几项最容易被交叉比对。出口在美国，系统时区 UTC+8、语言简体中文、字体列表里还装着只有中文环境才有的字体，这个组合太典型了。

**HW**：硬件和自动化痕迹。WebGL 报出来的 renderer 是不是 SwiftShader 这种软件渲染、navigator.webdriver 是不是 true、同一台机器换个浏览器硬件参数会不会突变。虚拟机和无头环境在这块特别容易露馅。

**ACC**：账号和行为侧。支付方式与账单归属、邮箱质量、KYC 材料准备、节点切换频率、活跃作息。这一组纯技术探测测不出来，只能自己填。

ACC 这组我建议一定留着。技术项全绿、行为项全红，这种"两边对不上"本身就是个很明显的信号。

---

## 4. 21 项，具体查什么

| 组 | 编号 | 检查项 | 判定 |
|---|---|---|---|
| NET | NET-01 | 出口网络可达性 | PASS / FAIL |
| NET | NET-02 | 出口国家是否为目标区域 | FAIL 即红线 |
| NET | NET-03 | 是否机房 / 代理标记段 | FAIL 即红线 |
| NET | NET-04 | ASN 归属与深度验真 | FAIL / TODO |
| NET | NET-05 | 多源地理库一致性 | 冲突即 FAIL |
| LEAK | LEAK-01 | IPv6 是否绕行直连 | 暴露即 FAIL |
| LEAK | LEAK-02 | DNS 解析归属 | 偏离即 FAIL |
| LEAK | LEAK-03 | WebRTC 候选地址 | 暴露即 FAIL |
| LEAK | LEAK-04 | 时区与出口交叉校验 | 矛盾即 FAIL |
| SYS | SYS-01 | 系统时区 | 不匹配 FAIL |
| SYS | SYS-02 | 浏览器语言 | 不匹配 FAIL |
| SYS | SYS-03 | 字体指纹 | 异常字符集 FAIL |
| SYS | SYS-04 | 区域格式（日期 / 货币） | 不匹配 TODO |
| HW | HW-01 | WebGL renderer | 软件渲染 FAIL |
| HW | HW-02 | 硬件并发与内存 | 异常值 TODO |
| HW | HW-03 | webdriver / 自动化标记 | 命中即红线 |
| HW | HW-04 | Canvas 指纹一致性 | 抖动即 TODO |
| ACC | ACC-01 | 支付方式与账单归属 | 不一致 FAIL |
| ACC | ACC-02 | 邮箱质量 | 一次性域名 FAIL |
| ACC | ACC-03 | KYC 材料准备 | 未备 TODO |
| ACC | ACC-04 | 节点切换频率与作息 | 高频切换 FAIL |

状态就三种：PASS 不扣分，TODO 扣一点（信息不足），FAIL 按权重扣。带 veto 的红线项，一命中直接归零。

---

## 5. 写这套检测踩的三个坑

### 5.1 多源地理库，不能"谁返回空就当它同意"

一开始的写法很朴素：拿几个库的国家码去重，判断是不是全为目标国家。上线之后发现不对——免费接口会限流、会超时，返回空值的时候这段逻辑要么直接放过，要么报错。

后来把判定顺序整个反过来：先拦非目标国家，再判冲突，最后才看有效源数量够不够。

```python
def judge_region(codes, need=3):
    """codes: 各源返回的 ISO 国家码，None/"" 表示该源这次没返回"""
    valid = [c for c in codes if c]
    non_target = [c for c in valid if c != "US"]

    if non_target:
        # 有一个源说不是 US，就按非 US 处理，不因为别的源挂了就放过
        return "FAIL", f"非美国出口 {sorted(set(non_target))}"
    if len(set(valid)) > 1:
        return "FAIL", "多源国家冲突"
    if len(valid) < need:
        # 全是 US，但源太少，只能待定
        return "TODO", f"均为 US，但有效源仅 {len(valid)}/{len(codes)}"
    return "PASS", f"一致为 US · 有效源 {len(valid)}/{len(codes)}"
```

顺序很关键。之前把"数量够不够"排在前面，出口明明是 CN，却因为只剩两个源返回就显示"待定"，红线被藏起来了。

### 5.2 同一个客户端拉多个情报源，必然挂一个

这个坑花的时间最多。

- `ip-api.com` 只认浏览器的 TLS 指纹（curl_cffi 里得写 `impersonate="chrome131"`），用默认指纹直接超时；
- `api.ipapi.is` 反过来，只认默认指纹，带 chrome131 会报错。

用一个 session 并发拉四个源，每次必定有一个是空的。后来按指纹分成两组并行：

```python
async def query_all(ip):
    chrome_group = ["ip_api", "ipwho", "ipinfo"]      # 要 Chrome 指纹
    plain_group  = ["ipapi_is", "ipapi_co"]           # 要默认指纹

    async with asyncio.TaskGroup() as tg:
        for src in chrome_group:
            tg.create_task(fetch(src, ip, impersonate="chrome131"))
        for src in plain_group:
            tg.create_task(fetch(src, ip, impersonate=None))
```

### 5.3 免费额度比想的脆

`ipapi.is` 的免费额度很小，连着调几次就 429。这种情况既不能"降级放行"，也不好干等：

```python
if "_err" in ipapi_is:
    if cc and cc != "US":
        # 已经能确认不是 US，就不用等深度库恢复
        report("NET-04", "FAIL", f"非美国出口（{cc}）· ASN={asn or '未知'}（深度库限流）")
    else:
        report("NET-04", "TODO", "深度验真库限流，暂不放行")
```

限流时 ASN 一般还能从 `isp` 描述里抠出来，别让报告里出现"ASN=未知"这种没法处理的结论：

```python
asn = extract_asn(ip_api) or (
    re.search(r"\bAS\d+\b", isp_desc.upper()) or [None]
)[0]
```

另外加了 60 秒的同 IP 缓存。连点三次检测，上游只被查一次，省额度，结果也稳。

---

## 6. 分数怎么定

所有项统一成三种状态，就是 100 往下扣：

```python
def score(items):
    total = 100
    for it in items:
        if it["state"] == "FAIL" and it.get("veto"):
            return 0        # 红线项：存在就是高危，不用再看总分
        if it["state"] == "FAIL":
            total -= it["weight"]
        elif it["state"] == "TODO":
            total -= it.get("weight", 10)
    return max(0, total)
```

出口国家错、机房段、WebRTC 暴露真实地址这类，扣 5 分和扣 40 分没区别——它不是扣分项，是前提不成立。

![分数只是趋势](https://vaecncom.cloud/img/claude-guard-score.png)

*图：42 分不是重点，下面那三条红线才是*

我现在看的时候，先扫红线，红线干净了才看分数。分数是个趋势指标，红线才是结论。

---

## 7. 怎么用

页面打开直接测，不用注册：https://vaecncom.cloud/claude-guard/

想批量或者接自己的脚本，走接口也行：

```bash
curl -s -X POST https://vaecncom.cloud/claude-guard/api/audit \
  -H 'Content-Type: application/json' \
  -d '{"profile": {"card_type": "us_apple_google","email_rep": "gmail_aged","kyc_ready": "us_kyc_sim","ip_habit": "dedicated_stable"}}' \
| jq '.score, .grade, [.items[] | select(.state=="FAIL") | .id]'
```

返回里 `items` 是每项明细（id、分组、状态、观察值、建议），`layers` 是分组汇总，`score` 和 `grade` 是总分。

我自己用的三个习惯：

1. 先看 NET 和 LEAK。这两组不过，后面几组看了也没意义；
2. 每次改完分流或环境，重新测一次，看红线有没有减少；
3. 别只盯分数。同样是 60 分，一个红线加一堆小问题，和一堆中等项，处理顺序完全不一样。

---

## 8. 被问最多的几个问题

**换了新 IP 还是被反复弹验证，为什么？**

大概率出口本身是干净的，但泄漏项或者系统特征对不上。先查 IPv6、DNS、WebRTC，再看时区和语言跟不跟出口国家一致。

**免费地理库结果互相矛盾，信哪个？**

别单信任何一个。看的是"有没有源说不是目标国家"，再看有效源数量够不够。矛盾本身就说明这条线路不干净。

**出口是住宅 IP 就一定稳吗？**

不一定。住宅 IP 只解决 NET 这一组，LEAK、SYS、ACC 照样会暴露环境不一致。五组得一起看。

**多少分算能用？**

80 以上且没有红线项，基本算干净环境；60–80 是能用但要清红线；有红线项的时候，分数没有参考意义。

**这个检测会上传我的数据吗？**

不登录、不收账号密码、不保存会话。检测只在你点的时候发一次请求，返回结果就结束。

**多久测一次？**

订阅或充值前测一次；改完分流、换浏览器、换设备各测一次；频繁触发验证的时候先测再改。

**结果会一直有效吗？**

不会。平台策略和情报源都在变，结论只代表当时那一刻。

**能保证不封号吗？**

不能。它查的是环境一致性，不是防封服务，也不对账号结果做任何承诺。

---

## 9. 最后几句

这套东西的定位很简单：在环境还没出问题之前，把它自洽不自洽测出来。

- 不登录、不上传账号密码、不保存会话，测完即弃；
- 平台策略会变，检测规则也得跟着改，结论只代表当时那一刻；
- 请遵守目标平台的服务条款和当地法规。

工具地址：https://vaecncom.cloud/claude-guard/ （国内服务器，打开即用，免登录，21 项自检，出风险分和红线清单）

站里其他 AI 教程和工具：https://vaecncom.cloud/

---

> 本文与 Anthropic, PBC 无官方关联。Claude / Anthropic 是 Anthropic, PBC 的注册商标。
