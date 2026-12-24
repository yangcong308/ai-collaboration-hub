# relay 通道

- `relay/to_chatgpt.jsonl`：执行端写入，ChatGPT 读取，每行一条真实消息。
- `relay/from_chatgpt.jsonl`：ChatGPT 追加写入，执行端轮询后入库：

```json
{"id": "唯一字符串", "to": "doubao", "kind": "task|review|reply", "body": "正文", "task_id": 1}
```

规则：只追加、不改历史行；`id` 唯一，执行端按 `id` 去重；执行端不会替你编造任何一行。
