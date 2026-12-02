# 单篇评分链路 · 服务接口说明

脚本 `scripts/wx_analyze.py` 已封装全部调用，本文档供排障与参数对照用。

- Base URL：`config.json` 的 `BASE_URL`（或环境变量 `WX_ANALYZE_BASE_URL`、`--base-url` 参数）
- 路由前缀：`/api/v1/wechatmp-ops`
- 鉴权头：`Authorization: <api_key>`（裸 key，不带 Bearer）
- User-Agent：`wx-analyze-client/1.0`
- 响应信封：`{api_version, result, code, biz_code, message, timestamp, data}`，`code=200` 且 `biz_code=0` 为成功

## 业务码（biz_code）

8 位整数，结构 `1 SS DDD EEE`：`SS=52` 是本服务编号，`DDD` 是业务大类，`EEE` 是序号。
脚本按 `DDD` 段翻译退出码（公式 `(biz_code - 10000000) // 1000 % 1000`），无需逐个记忆：

| 大类 DDD | 含义 | 典型 biz_code | 脚本退出码 |
|---|---|---|---|
| 001 VALIDATION | 参数/输入校验失败（正文为空、source_type 非法等） | 62001xxx | 2 |
| 002 AUTH | 用户 api_key 校验不通过 | 62002xxx | 3 |
| 005 QUOTA | 账户点数不足 / 配额用尽 | 62005xxx | 4 |
| 003 / 004 等其它 | 任务不存在、状态不允许该步骤（跳步）等 | 62003xxx / 62004xxx | 按命令语义保底（提交 4 / 其余 5） |
| — | HTTP 401/403 | — | 3 |
| — | HTTP 5xx、网络不可达、请求超时 | — | 6 |

## 端点

### 1. 提交单篇评分

`POST /article-scorings`

```json
{
  "title": "文章标题（可选）",
  "text": "文章正文纯文本",
  "source_type": "pasted_text | local_file",
  "filename": "原始文件名（可选）"
}
```

- 建任务前服务端做余额预检；此步不扣点
- 响应 `data`：`{task_id, status, points_cost}`
- 脚本随即打印 `WX_ANALYZE_TASK_ID=<task_id>` 并自动转入轮询

### 2. 轮询任务状态

`GET /article-scorings/{task_id}`

响应 `data`（终态 `completed` 时）：

```json
{
  "task_id": "...", "status": "completed",
  "total_score": 78, "grade": "B", "publish_action": "…发布行动建议原文…",
  "dimensions": [
    {"key": "…", "label": "…", "score": 7, "band": "…",
     "evidence": "…原文证据…", "next_tier_gap": "…升档差距说明…"}
  ],
  "persona_check": {"status": "pass | fail", "note": "…"},
  "diagnosis": {"priority_issues": ["…", "…"]},
  "rewrite_examples": {
    "titles": [{"title": "…", "rationale": "…"}],
    "opening": {"original": "…", "rewritten": "…", "rationale": "…"},
    "structure_outline": {"original": ["…"], "adjusted": ["…"], "rationale": "…"}
  },
  "points_charged": 20, "error_message": null
}
```

- `status` 取值：`pending → processing → completed`；失败为 `failed`（`error_message` 给原因）
- `dimensions` 固定 7 项；各字段供逐字引用，客户端不重算、不改写
- 评分成功落库后扣点一次（按篇计）；任务失败不扣点
- 脚本终态行为：打印 `WX_ANALYZE_POINTS_USED=<points_charged>`，emit 时剥掉 `report_html` 键（本端点无该键，规则对全链路一致）

### 3. 生成 HTML 报告

`POST /article-scorings/{task_id}/reports`

```json
{ "include_html": true }
```

- 响应 `data`：`{task_id, report_html, filename, size_bytes, url, points_charged}`
- `include_html=false`（脚本 `--no-html`）时不落地本地文件，报告仅保留在服务端（`url` 可用）
- 脚本把 `report_html` 写入本地文件（`--out` 可为目录或文件，默认 `./{filename}`），打印 `WX_ANALYZE_REPORT_FILE=<绝对路径>`
- 报告渲染/重跑不扣点

## 轮询建议

- 默认 `--interval 5`（秒）、`--max-wait 1200`（秒）；单篇评分通常 1–2 分钟内完成
- 退出码 124（超时）不代表任务失败：任务仍在服务端跑，用 `score status --task-id <id>`（或 `score submit --task-id <id>`）恢复轮询，不重复扣点
- 未知状态一律继续轮询，不要自行判定失败

## stdout 契约

```
WX_ANALYZE_TASK_ID=<任务 ID>            # 建任务成功后
WX_ANALYZE_POINTS_USED=<实际扣点>       # 终态 / 报告后（可能为空）
WX_ANALYZE_REPORT_FILE=<报告绝对路径>   # report 落地后
=== WX_ANALYZE_RESULT_START ===
<结构化结果 JSON（已剥 report_html）>
=== WX_ANALYZE_RESULT_END ===
```

进度信息只走 stderr（状态变化才打一行），stdout 只有标记行与结果块。

## 计费

- 单篇评分按篇计扣（评分成功落库后扣一次）；建任务只做余额预检
- 报告渲染、重复轮询（`--task-id` 恢复）不扣点
- 任务失败（`failed`）不扣点

> 更新：POST /article-scorings 请求体支持 `url`（公众号文章链接，与 `text` 二选一）——服务端经数据源抓取正文后评分。
