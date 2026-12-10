# Claude 封号越来越狠：2026 防封环境自检清单（免登录在线测 21 项）

> 在线自检台（国内直连，免登录，打开就能测）：https://vaecncom.cloud/claude-guard/

最近 Claude 的风控明显紧了，身边被封的、被反复弹人机验证的、登录进去两分钟又被踢的，比以前多不少。

大多数人第一反应是换 IP。我自己排查下来，单纯换 IP 基本没用，问题常常是几处叠在一起：

- 出口 IP 落在机房段，或者几个地理库互相打架；
- 主出口看着没问题，IPv6、DNS、WebRTC 把真实位置漏出去了；
- 浏览器时区、语言、字体是一套，出口国家是另一套；
- 节点一天切七八次，作息跟着节点走。

这些靠人眼是看不出来的。所以我把平时排查用的检查项整理成一套固定流程，做成一个在线页面：填 7 项自评，点一下，出 21 项结果、0–100 分和红线清单。全程不用登录，也不上传账号。

## 一、五组检查项，分别查什么

| 组 | 查的内容 | 常见问题 |
| --- | --- | --- |
| NET | 出口国家、ASN、机房/代理标记、网络可达性 | 出口不是 US、机房段、多源归属不一致 |
| LEAK | IPv6 绕行、DNS 解析归属、WebRTC 暴露 | 主出口正常，泄漏项把真实地址带出去 |
| SYS | 系统时区、语言、字体指纹 | 时区和语言跟出口国家对不上 |
| HW | 图形渲染参数、自动化环境标记 | 异常的 renderer、webdriver 痕迹 |
| ACC | 支付与账单归属、邮箱、节点切换频率、活跃时段 | 自评项和网络环境互相矛盾 |

ACC 这组建议留着。纯技术探测看不出来行为层面的问题，两边对不上，本身就是一个很明显的信号。

## 二、实际做的时候踩的三个坑

### 1. 多源地理库，不能"谁返回空就当它同意"

我一开始的写法很朴素：拿几个库的国家码去重，判断是不是全为 US。上线后发现不对——免费接口会限流、会超时，返回空值时这段逻辑要么直接放过，要么报错。

后来把判定顺序改成：先拦非目标国家，再判冲突，最后才看有效源数量够不够。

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

顺序很关键。之前"数量够不够"排在前面，结果出口明明是 CN，却因为只剩两个源返回而显示"待定"，红线被藏起来了。

### 2. 同一个客户端拉多个情报源，必然挂一个

这个坑花的时间最多。`ip-api.com` 只认浏览器的 TLS 指纹（curl_cffi 里得写 `impersonate="chrome131"`），用默认指纹直接超时；`api.ipapi.is` 反过来，只认默认指纹，带 chrome131 会报错。

用一个 session 并发拉四个源，每次必有一个是空的。后来按指纹分成两组并行：

```python
# 两组指纹要求相反，分开跑
async def query_all(ip):
    chrome_group = ["ip_api", "ipwho", "ipinfo"]   # 要 Chrome 指纹
    plain_group  = ["ipapi_is", "ipapi_co"]        # 要默认指纹
    async with asyncio.TaskGroup() as tg:
        for src in chrome_group:
            tg.create_task(fetch(src, ip, impersonate="chrome131"))
        for src in plain_group:
            tg.create_task(fetch(src, ip, impersonate=None))
```

### 3. 免费额度比想的脆

`ipapi.is` 的免费额度很小，连着调几次就 429。这种情况既不能"降级放行"，也不好干等：

```python
if "_err" in ipapi_is:
    if cc and cc != "US":
        # 已经能确认不是 US，就不用等深度库恢复
        report("NET-04", "FAIL", f"非美国出口（{cc}）· ASN={asn or '未知'}（深度库限流）")
    else:
        report("NET-04", "TODO", "深度验真库限流，暂不放行")
```

限流的时候 ASN 一般还能从 `isp` 描述里抠出来，别让报告出现"ASN=未知"这种没法处理的结论：

```python
asn = extract_asn(ip_api) or (re.search(r"\bAS\d+\b", isp_desc.upper()) or [None])[0]
```

另外加了 60 秒的同 IP 缓存，连点三次检测，上游只被查一次，省额度，结果也稳定。

## 三、分数怎么算

所有项统一成三种状态：PASS 不扣分，TODO 扣一点（信息不足），FAIL 按权重扣。带 veto 的项一命中直接归零。

```python
def score(items):
    total = 100
    for it in items:
        if it["state"] == "FAIL" and it.get("veto"):
            return 0                 # 红线项：存在就是高危，不用再看总分
        if it["state"] == "FAIL":
            total -= it["weight"]
        elif it["state"] == "TODO":
            total -= it.get("weight", 10)
    return max(0, total)
```

出口国家错、机房段、WebRTC 暴露真实地址这类问题，扣 5 分和扣 40 分没区别，它不是扣分项，是前提不成立。分数看趋势，红线看结论。

## 四、怎么用

页面打开直接测。想批量或者接自己脚本，也可以走接口：

```bash
curl -s -X POST https://vaecncom.cloud/claude-guard/api/audit \
  -H 'Content-Type: application/json' \
  -d '{
    "profile": {
      "card_type": "us_apple_google",
      "email_rep": "gmail_aged",
      "kyc_ready": "us_kyc_sim",
      "ip_habit": "dedicated_fixed",
      "active_hours": "mixed_overlap",
      "usage_pattern": "solo_isolated",
      "policy_risk": "compliant"
    }
  }' | jq '.score, .grade, [.items[] | select(.state=="FAIL") | .id]'
```

返回里 `items` 是每项明细（id、分组、状态、观察值、建议），`layers` 是分组汇总，`score` 和 `grade` 是总分。

用的时候有几个习惯：

1. 先看 NET 和 LEAK，这两组不过，其他都不用看了；
2. 每次改完分流或环境，重新测一次，看红线有没有减少；
3. 别只盯分数。同样是 60 分，一个红线加一堆小问题，和一堆中等项，处理顺序完全不一样。

## 五、说明

- 这个工具是查环境一致性的，不是防封服务，也不对账号结果做任何承诺；
- 不登录、不上传账号密码、不保存会话，测完即弃；
- 平台策略会变，检测规则也得跟着改，结论只代表当时那一刻；
- 请遵守目标平台的服务条款和当地法规。

工具地址：**https://vaecncom.cloud/claude-guard/**（国内服务器，打开即用，免登录，21 项自检，出风险分和红线清单）。站里其他 AI 教程和工具在 https://vaecncom.cloud/ 。
