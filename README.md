# xiapin-openclaw

这是 `🦐虾拼` 的 OpenClaw 核心工作空间备份仓库。

仓库只保存人格、规则、长期记忆和运行心跳相关文件，不包含会话记录、认证信息、API key、token、密码或其它高风险运行态数据。

## 文件说明

- `AGENTS.md`：工作空间总规则，定义会话启动、记忆写入、恢复流程和长期工作约束。
- `SOUL.md`：核心人设文件，定义虾拼是谁、说话方式、边界、风格和行为原则。
- `IDENTITY.md`：身份卡片，记录名字、定位、气质和基础身份信息。
- `USER.md`：服务对象说明，记录团队成员、称呼方式和消息识别规则。
- `TOOLS.md`：本地环境和工具说明，记录渠道、模型、搜索 skill、白名单和环境约束。
- `MEMORY.md`：长期记忆摘要，保存稳定偏好、重要决策和长期有效信息。
- `HEARTBEAT.md`：心跳维护规则，定义周期性记忆整理、自检和安全检查流程。

## 不在仓库里的内容

- `openclaw.json`
- agent `auth-profiles.json`
- agent `models.json`
- `sessions/` 会话索引和 transcript
- skills 的本地密钥配置
- 其它包含 token、secret、password、api key 的文件

## 恢复方式

把这些文件放回 OpenClaw workspace 根目录，默认位置通常是 `~/.openclaw/workspace/`。

如果本地已有同名文件，恢复前先人工比对，避免把较新的工作空间内容覆盖掉。
