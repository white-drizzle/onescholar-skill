---
name: onescholar
description: Query journal rankings (CAS/JCR/IF, 180+ fields) and university rankings via OneScholar API. Data JCR 2026. Use when user says "查期刊", "影响因子", "JCR分区", "中科院分区", "期刊排名", "大学排名", or wants latest academic journal metrics.
argument-hint: [query]
---

# OneScholar API 期刊/大学排名查询

通过 SCI Great 的 OneScholar API 查询期刊等级、影响因子、分区及大学排名。
**数据：JCR 2026.6 / 中科院 2025.3 / 新锐 2026.3**。

## 调用方式

**必须使用 `curl_cffi` 模拟 Chrome TLS 指纹**，普通 curl/requests/urllib/Node.js 均被 Cloudflare 拦截。

# 单条期刊查询（从环境变量 ONESCHOLAR_API_KEY 读取 Key）

```bash
python -c "
from curl_cffi import requests; import json, os
HEADERS = {
    'Authorization': f'Bearer {os.environ[\"ONESCHOLAR_API_KEY\"]}',
    'Content-Type': 'application/json',
    'Origin': 'https://www.scigreat.com',
    'Referer': 'https://www.scigreat.com/s/app/?t=oneapi-info',
}
data = [{QUERY_JSON_PLACEHOLDER}]  # 替换这里的查询对象
resp = requests.post('https://api.scigreat.com/v1/getrank',
    json=data, headers=HEADERS, impersonate='chrome131', timeout=15)
print(json.dumps(resp.json(), indent=2, ensure_ascii=False))
"
```

### Haskell 脚本（批量/结构化输出）

对复杂查询，写到 `_tmp/onescholar_query.py` 再用 Bash 执行。脚本模板：

```python
import sys, json, os
from curl_cffi import requests

HEADERS = {
    'Authorization': f'Bearer {os.environ["ONESCHOLAR_API_KEY"]}',
    'Content-Type': 'application/json',
    'Origin': 'https://www.scigreat.com',
    'Referer': 'https://www.scigreat.com/s/app/?t=oneapi-info',
}

def query_one(data: list[dict]) -> dict:
    resp = requests.post('https://api.scigreat.com/v1/getrank',
        json=data, headers=HEADERS, impersonate='chrome131', timeout=15)
    resp.raise_for_status()
    return resp.json()

# Usage: pass query JSON as first argument or inline below
data = [{"issn": ["0028-0836"], "journal": ["Nature"]}]
result = query_one(data)
print(json.dumps(result, indent=2, ensure_ascii=False))
```

### 查询类型

| 查询方式 | QUERY_JSON |
|---------|-----------|
| ISSN | `{"issn": ["0028-0836"]}` |
| 期刊名 | `{"journal": ["Nature"]}` |
| ISSN + 名称 | `{"issn": ["0028-0836"], "journal": ["Nature"]}` |
| 大学排名 | `{"university": ["北京大学"]}` |
| 批量（≤10） | `{"issn": ["0028-0836"]}, {"journal": ["Cancers"]}` |

## 配置

- **API_KEY**: 从 https://www.scigreat.com/s/app/?t=oneapi-info 登录后获取，格式为 `sk_xxxxxxxx`。设置为环境变量 `ONESCHOLAR_API_KEY`。
- **API_URL**: `https://api.scigreat.com/v1/getrank`
- **RATE**: 1 req/s, 1000 次/天, ≤10 条/次

## 响应结构

```json
{
  "code": 200, "status": "success",
  "total": 1, "matched": 1,
  "results": [{
    "query": {"issn": ["0028-0836"], "journal": ["Nature"]},
    "data": {
      "abbr": "Nature",           // 期刊缩写 (ISO LL 2024)
      "imf": 56.1,                // 影响因子 JCR 2026.6
      "if5": 56.7,                // 5年IF
      "jci": 10.84,               // 期刊引文指标
      "jcr": "Q1",                // JCR 分区
      "jcr_small": {"...": "Q1"}, // JCR 小类学科
      "jif_rank": "1/140",        // JIF 排名
      "jscr": "1.4%",             // 自引率
      "wos_core": "SCIE",         // WOS 子集
      "cas": "1区",               // 中科院分区 2025.3
      "cas_cat": "综合性期刊",     // 中科院大类
      "cas_top": "中科院 Top",     // Top 标记
      "xr": "1区",                // 新锐分区 2026.3
      "xr_top": "新锐 Top",       // 新锐 Top
      "xr_small": {},             // 新锐小类
      "jcar_index": "4.34%",      // JCAR 指数
      "jcar_risk": "低风险",      // 诚信风险 (低/中/高)
      "citescore": 77.7,          // Scopus CiteScore 2026.6
      "sjr": 19.713,              // SJR 2026.5
      "gsh5": 490,                // GS h5-index 2025
      "nij": "Nature Index",      // 自然指数 2026
      "ei": "EI",                 // EI 收录 2026.7
      "cscd": "核心库",           // CSCD 2025-2026
      "pku": "核心",              // 北大核心 2023
      "cssci": "CSSCI",           // 南大核心 2025-2026
      "megaj": 1,                 // 巨型期刊
      "onhold": "",               // WOS On Hold
      "doaj": "DOAJ",             // OA 期刊 2026
      "ccf": "T1",                // CCF 推荐 2025-2026
      "fms": "A",                 // FMS 管理科学 2025
      "ajg": "4*",                // AJG/ABS 商学 2024
      "ft50": "FT50",             // FT50 收录
      "utd24": "UTD24",           // UTD24 收录
      "caa": "A+",                // 自动化学会 2024
      "ami": "权威",              // 社科院 AMI 2022
      "istic": "Q1",              // 中信所分区 2024
      "istic_warning": "",        // 中信所预警 2025
      "kjhx": "核心",             // 科技核心 2025
      "ujif": 2.5,                // 知网复合IF 2025
      "msjif": 1.8,               // 知网综合IF 2025
      "hust": "A",                // 华中科大学报分级
      "sjtu": "A+",               // 上海交大学报分级
      "nju": "综合顶级",          // 南京大学学报分级
      // ... 40+ 大学分级、60+ 学会分级
    },
    "message": "Get info by ISSN: 0028-0836"
  }],
  "last_updated": "2026-07-21"
}
```

### 大学排名 data 字段

`u985`, `u211`, `usyl`, `uc9`, `uqs`/`uqscn`, `usn`/`usncn`, `uthe`/`uthecn`, `urk`/`urkcn`, `location`

## 结果展示

期刊查询格式化展示：

```
**Nature** (SCIE) | IF: 56.1 | 5年IF: 56.7 | JCI: 10.84
JCR: Q1 (1/140) | 中科院: 1区 Top | 新锐: 1区 Top
大类: 综合性期刊 | 自引率: 1.4% | 诚信风险: 低
CiteScore: 77.7 | SJR: 19.713 | GS h5: 490
```

## 错误处理

| code | status | 处理 |
|------|--------|------|
| 200 | success | 正常展示 |
| 400 | invalid_request_body | 检查参数名拼写 |
| 403 | invalid_api_key_provided | Key 无效，提示用户去控制台更新 |
| 413 | too_many_items | 减少到 ≤10 |
| 429 | rate_limit_exceeded | 等 2 秒重试 |
| 520 | (Cloudflare) | 可能是临时故障，等几秒重试，不要连续重试超过 2 次 |
