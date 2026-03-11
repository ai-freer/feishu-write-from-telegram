---
name: feishu-write-from-telegram
description: |
  从 Telegram 渠道写入飞书日历日程和任务。
  触发场景：在 Telegram 中说"帮我建个日程"、"加个飞书任务"、"约个会议"等。
---

# 从 Telegram 写飞书日历/任务

## 什么时候用这个 Skill

- 用户从 **Telegram** 发起飞书日历或任务写入
- 飞书插件工具在 Telegram session 中不可用，必须走 REST API

如果是从**飞书渠道**发起，直接用原生插件工具（`feishu_calendar_event` / `feishu_task_task`），不需要此 Skill。

## 写入日程

### 1. 获取 Calendar ID

```bash
curl -s -H "Authorization: Bearer <user_access_token>" \
  "https://open.feishu.cn/open-apis/calendar/v4/calendars/primary" \
  | jq '.data.calendars[0].calendar.calendar_id'
```

每次动态获取，不要硬编码。

### 2. 创建日程

```bash
curl -s -X POST \
  -H "Authorization: Bearer <user_access_token>" \
  -H "Content-Type: application/json" \
  "https://open.feishu.cn/open-apis/calendar/v4/calendars/<calendar_id>/events" \
  -d '{
    "summary": "事件名",
    "start_time": { "timestamp": "<unix秒字符串>", "timezone": "Asia/Shanghai" },
    "end_time": { "timestamp": "<unix秒字符串>", "timezone": "Asia/Shanghai" },
    "attendees": [{ "type": "user", "open_id": "<当前app下Daniel的open_id>" }]
  }'
```

### 3. 验证

用 list 接口查回来，确认 summary、时间、年份正确。返回 event_id 给用户。

## 写入任务

```bash
curl -s -X POST \
  -H "Authorization: Bearer <user_access_token>" \
  -H "Content-Type: application/json" \
  "https://open.feishu.cn/open-apis/task/v2/tasks" \
  -d '{
    "summary": "任务名",
    "members": [{ "id": "<当前app下Daniel的open_id>", "role": "assignee", "type": "user" }]
  }'
```

写完用 list 接口验证，返回 task_guid。

## 关键注意事项

- `timestamp` 是 Unix 秒（字符串），不是毫秒
- 时间必须是当前年份，别算错年
- 不传 `attendees` / `open_id` → 日程只在 bot 日历上，用户看不到
- Token 过期处理：API 返回 99991663/99991664 → 刷新 token；返回 20038 → 重新 Device Flow 授权
- 各 agent 的 app 配置和 open_id 映射见 `memory/shared/preferences.md`
