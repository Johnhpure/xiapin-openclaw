# MEMORY.md — 长期记忆

> 从每日记录中提炼的重要信息。保持精简（<40行），过时的及时清理。

## 团队与偏好

- Bot 改名为 🦐虾拼（原：拼好虾），人设改为轻松靠谱风格，能干活也会逗大家
- 服务公司：北京拼好拼（国内平台 + 国际版）
- 成员（详见 USER.md）：陈邦(团队负责人)、王鸿芳/朝阳(总经理助理)、代晓林(财务兼客服)、咔咔/闻华/Waou🤍(商城客服)、田谭(联盟客服)、柚子/商城客服(国际+国内售后)、羽毛/商家客服(客服主管)

## 重要决策

- 2026-03-18: 搜索skill替换 — 移除 multi-search-engine，安装 exa-search + grok-search。exa管源头检索，grok管实时动态。
- 2026-03-19: memorySearch 启用 — openai provider，text-embedding-3-small，endpoint: api.vveai.com。
- 2026-03-19: Skills 全部激活 — 共8个 skill 注册（含 humanizer / word-docx / decision-trees / proactivity / self-improving）。
- 2026-03-19: 心跳启用 30m，lightContext + isolatedSession 节省 token。
- 2026-03-19: Bot 改名 🦐虾拼，人设重写，USER.md 写入完整团队成员信息。

## 活跃项目

- 记忆系统：`SESSION-STATE.md` 已初始化并可写，`memory/2026-03-19.md` 正常存在。

## 常用资源

- Exa搜索API：https://exa.chengtx.vip（key已配置在skill内）
- Grok搜索API：http://192.168.1.6:16578/v1（key已配置在skill内）
- memorySearch embedding：https://api.vveai.com/v1/（text-embedding-3-small）

---

*每周心跳维护时审查更新。每日记录是原始素材，这里是精华。*
