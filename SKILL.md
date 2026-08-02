---
name: onescholar
description: Query journal rankings (CAS/JCR/IF, EI, CiteScore, 180+ fields) and university rankings via OneScholar API. Data JCR 2026. Use when user says "查期刊", "影响因子", "JCR分区", "中科院分区", "期刊排名", "大学排名", "EI收录", or wants latest academic journal metrics.
---

# OneScholar 期刊/大学排名查询

通过 OneScholar API（scigreat.com）查询期刊等级、影响因子、分区、EI 收录及大学排名。
**数据：JCR 2026.6 / 中科院 2025.3 / 新锐 2026.3**。

## 推荐用法：MCP 工具（优先）

已注册 MCP server `onescholar`（stdio）。直接调用工具即可，**无需生成查询代码**：

- `query_journal(issn, journal)` — 期刊 JCR 分区、IF、EI 收录、中科院分区、CiteScore
- `query_university(name)` — 大学 QS / US News / THE / 软科 / 985 / 211 排名

```bash
# 注册位置
~/.claude.json -> mcpServers.onescholar
# server 源码
C:\Users\18859\.claude\mcp-servers\onescholar\onescholar_mcp.py
```

若 MCP 不可用（server 未启动/新会话未加载），才回退到下方脚本方式。

## 回退用法：脚本方式

**必须使用 `curl_cffi` 模拟 Chrome TLS 指纹**，普通 curl/requests/urllib 均被 Cloudflare 拦截。从环境变量 `ONESCHOLAR_API_KEY` 读取 Key。

```python
import json, os
from curl_cffi import requests
HEADERS = {
    'Authorization': f'Bearer {os.environ["ONESCHOLAR_API_KEY"]}',
    'Content-Type': 'application/json',
    'Origin': 'https://www.scigreat.com',
    'Referer': 'https://www.scigreat.com/s/app/?t=oneapi-info',
}
data = [{"issn": ["0028-0836"], "journal": ["Nature"]}]  # 或 {"journal": ["Optik"]} / {"university": ["北京大学"]}
resp = requests.post('https://api.scigreat.com/v1/getrank',
    json=data, headers=HEADERS, impersonate='chrome131', timeout=15)
print(json.dumps(resp.json(), indent=2, ensure_ascii=False))
```

## 配置

- **API_KEY**: 从 https://www.scigreat.com/s/app/?t=oneapi-info 登录获取，格式 `sk_xxxxxxxx`，设环境变量 `ONESCHOLAR_API_KEY`
- **API_URL**: `https://api.scigreat.com/v1/getrank`
- **RATE**: 1 req/s，1000 次/天，≤10 条/次

## 查询类型

| 查询 | QUERY_JSON |
|------|-----------|
| 按 ISSN | `{"issn": ["0030-4026"]}` |
| 按期刊名 | `{"journal": ["Optik"]}` |
| 大学排名 | `{"university": ["北京大学"]}` |
| 批量（≤10） | 多个对象并列 |

## 数据字段字典（MCP 只格式化部分，其余用此表解读）

### 期刊核心指标

| 字段 | 含义 | 字段 | 含义 |
|------|------|------|------|
| `imf` | 影响因子 (JCR 2026.6) | `if5` | 5年 IF |
| `jcr` | JCR 分区 (Q1-Q4) | `jcr_small` | JCR 小类学科分区 |
| `jif_rank` | JIF 排名 (如 1/140) | `jscr` | 自引率 |
| `wos_core` | WOS 子集 (SCIE/ESCI) | `onhold` | WOS On Hold |
| `ei` | EI 收录 (2026.7) | `citescore` | Scopus CiteScore |
| `sjr` | SJR (2026.5) | `gsh5` | GS h5-index 2025 |
| `jci` | 期刊引文指标 | `nij` | Nature Index |

### 分区/榜单

| 字段 | 含义 | 字段 | 含义 |
|------|------|------|------|
| `cas` | 中科院分区 (2025.3) | `cas_cat` | 中科院大类 |
| `cas_top` | 中科院 Top | `xr` | 新锐分区 (2026.3) |
| `xr_top` | 新锐 Top | `xr_small` | 新锐小类 |
| `cscd` | CSCD (核心库) | `pku` | 北大核心 |
| `cssci` | CSSCI | `doaj` | DOAJ OA 期刊 |
| `ccf` | CCF 推荐 (T1) | `istic` | 中信所分区 |
| `kjhx` | 科技核心 | `megaj` | 巨型期刊 |

### 诚信/风险

| 字段 | 含义 |
|------|------|
| `jcar_index` | JCAR 指数 |
| `jcar_risk` | 诚信风险 (低/中/高) |

### 大学排名

| 字段 | 含义 | 字段 | 含义 |
|------|------|------|------|
| `u985` | 985 工程 | `u211` | 211 工程 |
| `usyl` | 双一流 | `uc9` | C9 |
| `uqs`/`uqscn` | QS (国际/中国) | `usn`/`usncn` | US News |
| `uthe`/`uthecn` | THE | `urk`/`urkcn` | 软科 |

## 结果展示参考

```
**Nature** (SCIE) | IF: 56.1 | 5年IF: 56.7 | JCI: 10.84
JCR: Q1 (1/140) | 中科院: 1区 Top | 新锐: 1区 Top
大类: 综合性期刊 | 自引率: 1.4% | 诚信风险: 低
CiteScore: 77.7 | SJR: 19.713 | GS h5: 490
```

## 错误处理

| code | 含义 | 处理 |
|------|------|------|
| 200 | success | 正常展示 |
| 400 | invalid_request_body | 检查参数拼写 |
| 403 | invalid_api_key_provided | Key 无效，去控制台更新 |
| 413 | too_many_items | 减少到 ≤10 条 |
| 429 | rate_limit_exceeded | 等 2 秒重试 |
| 520 | Cloudflare | 临时故障，等几秒重试，不连续超 2 次 |

## 已知网络注意

- `api.scigreat.com` 属大陆可直连服务。**若开启 TUN/强制代理**，CLI 会因走境外代理出口被 Cloudflare 返回 520（浏览器因"自动绕开大陆"直连所以正常）。
- 解决：在代理客户端（v2rayN sing-box）的 `binConfigs/config.json` 给 `scigreat.com` 域名加 `direct` 路由规则，或关 TUN 后 CLI 直连。
- Edge 浏览器插件的查证结果（onescholar 数据源）可作为 CLI 不可达时的可信 fallback。
