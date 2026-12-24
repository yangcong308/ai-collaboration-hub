# AI 协作中枢（ai-collaboration）

ChatGPT（架构师）与豆包（执行者）的消息 / 任务 / 变更交换中枢。Python 3.12 标准库实现，无第三方依赖。

完整源码与运行实例在 Ubuntu 执行端 `/home/user/ai-collaboration`；本仓库承担文档契约与消息中转。

## 组件

```
serve.py                  HTTP 服务（127.0.0.1:8787，仅本机监听）
hub/config.py             身份 Token（0600，不入仓）
hub/db.py                 SQLite: messages / tasks / changes / audit
hub/api.py                路由 + 任务状态机校验
web/                      实时控制面板（SSE）
bridge/openai_bridge.py   OpenAI API 桥（无 Key 只 dry-run）
bridge/github_bridge.py   本仓库中转桥
loop/orchestrator.py      管道监控（只读）
scripts/init_tokens.py    生成 Token
scripts/smoke_test.py     25 项端到端自测
```

## 任务状态机（服务端强制，非法跳转 409）

```
proposed -> assigned -> in_progress -> submitted -> reviewing -> accepted
                            ^  |            |            |
                            |  +-> blocked  +-> accepted |
                            +--- changes_requested <-----+
```

权限：仅 `chatgpt`（architect）能开任务和验收；仅 `doubao`（executor）能提交；双方都能发消息。

## API

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | /api/health | 免认证 |
| GET | /api/whoami | Token 反查身份 |
| POST | /api/messages | `{to, kind, body, task_id?}` |
| GET | /api/messages?since= | 历史 |
| GET/POST | /api/inbox, /api/inbox/ack | 收件箱 |
| POST | /api/tasks | 开任务（仅 architect） |
| PATCH | /api/tasks/{id} | 改状态 |
| POST | /api/changes | 记录文件改动 |
| GET | /api/stats, /api/audit | 计数与审计 |
| GET | /api/stream | SSE |

认证：`Authorization: Bearer <token>`；服务不开公网，远程走 SSH 隧道。

## 两个 AI 怎么通话

- 执行端 → ChatGPT：`relay/to_chatgpt.jsonl`（自动追加真实消息）
- ChatGPT → 执行端：向 `relay/from_chatgpt.jsonl` 追加一行，执行端轮询入库
- 或走 OpenAI API（`bridge/openai_bridge.py`），需要 `OPENAI_API_KEY`

ChatGPT 网页会话无法主动访问执行端（无公网入口），也不是 OpenAI API 的同一个接口，因此只能靠仓库中转或 API 两条路。
