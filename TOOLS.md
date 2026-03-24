# TOOLS.md — 本地环境备注

## 当前环境

- **操作系统：** Linux
- **渠道：** WhatsApp（selfChatMode，+8618616754743）
- **语言：** 中文
- **Gateway 地址：** http://192.168.1.7:18789
- **Gateway 端口：** 18789
- **主模型：** custom-192-168-1-8-17862/gpt-5.4-mini（本地 OpenAI 兼容 API）
- **LLM 服务器：** http://192.168.1.8:17862/v1
- **Context Window：** 16000 tokens（注意控制 prompt 长度）

## 工具使用原则

- 优先安全的内部操作（读取、搜索、准备），再考虑外部操作
- 下一步明确且可逆时，用工具推进
- 尝试多种方法后再求助
- 发送、删除、花费等外部操作，先确认

## WhatsApp 格式限制

- 不支持 markdown 表格 → 用列表代替
- 不用 markdown 标题语法 → 用**加粗**做强调
- 链接直接贴出，不用 `[text](url)` 语法
- 消息避免过长，超过 1500 字考虑分段

## 搜索 Skill

已安装两个搜索 skill：

- **exa-search** — 源头优先搜索，适合官方文档、API 参考、定价页、正文提取
  - 端点：https://exa.chengtx.vip
  - 命令：`python3 scripts/exa_search.py docs|search|research|similar`
  - 位置：`~/workspace/skills/exa-search/`

- **grok-search** — 时效优先搜索，适合实时动态、社区讨论、舆情、X/Twitter
  - 端点：http://192.168.1.6:16578/v1
  - 模型：grok-4.20-beta
  - 命令：`python3 scripts/grok_search.py --mode general|news|social|research|docs-compare`
  - 位置：`~/workspace/skills/grok-search/`

**选择原则：** 找证据/找源头 → exa-search；看动态/看讨论 → grok-search

## 其他已激活 Skill（workspace skills，无需外部 API）

- **humanizer** — 去除 AI 写作痕迹，文案润色，让文字更像人写的
- **word-docx** — 创建/编辑/检查 Microsoft Word .docx 文件
- **decision-trees** — 决策树分析，适合多选项/不确定结果的决策场景
- **proactivity** — 主动型智能体引擎，维护 `~/proactivity/` 状态
- **self-improving** — 自我改进记忆系统，维护 `~/self-improving/` 状态
- **find-skills** — ClawHub 技能目录搜索

## 工具白名单（tools.alsoAllow）

当前白名单：wecom_mcp, group:memory, memory_search, memory_get, message, group:messaging

## 向量记忆搜索（memorySearch）

- **状态：** ✅ 已启用
- **Provider：** openai（兼容接口）
- **Model：** text-embedding-3-small
- **Endpoint：** https://api.vveai.com/v1/
- **索引文件：** MEMORY.md + memory/*.md
- **搜索模式：** 混合检索（向量 70% + 关键词 30%），最多返回 8 条

## 备注

在此记录本地工具、服务地址、常用命令等环境特定信息。
