# snowbitx's Skills

我的个人 Agent Skills 合集，适用于 Codex、Claude Code、Cursor 等支持 [Agent Skills](https://agentskills.io) 规范的编码助手。通过 Vercel [`skills`](https://github.com/vercel-labs/skills) CLI 一键安装。

## 技能列表

| Skill | 用途 |
| --- | --- |
| [`coding-guidelines`](skills/coding-guidelines/SKILL.md) | 稳妥优先的编码执行准则：先厘清需求、最小改动、简单优先、可验证验收 |
| [`vue3-best`](skills/vue3-best/SKILL.md) | 编写、审查和重构 Vue 3 + TypeScript 代码，遵循 Composition API 与生态最佳实践 |
| [`vitest-testing`](skills/vitest-testing/SKILL.md) | 使用 Vitest 编写、修复和审查单元测试与组件测试 |
| [`frontend-refactor`](skills/frontend-refactor/SKILL.md) | **前端代码规范、审查与重构**（Vue 3 / React / TS）：融合《重构（第 2 版）》、SOLID 与土豆姐（Lauren Tan）读者负担/减法重构原则，覆盖组件拆分、Composables/Hooks、Props 设计、状态管理、Code Judo 与严格审查 |
| [`git-commit`](skills/git-commit/SKILL.md) | 编写、改写与审查 Conventional Commits 提交信息，并把混合改动拆成小而有顺序、可独立验证的提交（先减法后塑形、测试先行、去 AI 腔） |
| [`bug-fix`](skills/bug-fix/SKILL.md) | 实证排障：真实界面复现、二分法淘汰假设、连续失败时攻击共同前提、按状态合法性追根因，回到原界面复验并留回归证据 |
| [`unslop`](skills/unslop/SKILL.md) | 去中英文 AI 腔与套话：清理空排比、模糊归因、黑话与客套句，改成直接、具体、保留证据强度的技术表达 |
| [`perf-check`](skills/perf-check/SKILL.md) | 性能数字核验与优化顺序：7 问排查假提速（瓶颈、调优、物理上限、错误计数、交替多轮、端到端占比、计时区间）及 7 级优化信条 |
| [`why`](skills/why/SKILL.md) | 只读设计溯源与代码讲解：从 commit/PR/issue 记录考证动机并区分事实与推断，结合运行链路和增量图讲解子系统 |
| [`verify-app`](skills/verify-app/SKILL.md) | 生成、实跑证明并维护项目级验收 skill（`.agents/skills/verify-<app>/`）：Launch/Doctor/Drive/Evidence/Cleanup + 功能地图 |

## 安装

查看仓库里所有可安装的技能：

```bash
npx skills add snowbitx/skills --list
```

安装单个技能（不带 `-g` 时默认装到当前项目）：

```bash
# 安装单个技能
npx skills add snowbitx/skills --skill vue3-best

# 只装给 Codex（可选 claude-code、cursor 等，或用 '*' 表示全部）
npx skills add snowbitx/skills --skill vue3-best --agent codex

# 全局安装，所有项目可用
npx skills add snowbitx/skills --skill vue3-best --global

# 一次安装全部技能并全局生效
npx skills add snowbitx/skills --skill '*' --global
```

不带 `--skill` 运行时会进入交互式选择界面，按提示勾选即可。

## 更新与卸载

```bash
# 更新技能
npx skills update vue3-best

# 卸载技能
npx skills remove vue3-best
```

## 使用

安装后在对话里直接描述任务，或者显式点名技能（Codex 中可用 `$技能名`）：

- “用 `$vue3-best` 帮我实现一个带搜索和分页的用户列表组件。”
- “用 `$vitest-testing` 给 `src/utils/date.ts` 补齐单元测试。”
- “用 `$frontend-refactor` 审查并拆分这个 800 行的 Vue/React 组件，要求页面行为不变、类型检查通过。”
- “用 `$frontend-refactor` 看看这组自定义 Hooks / Composables 有没有滥用 watch/useEffect 和违反 SOLID 的地方。”
- “用 `$git-commit` 把当前工作区的改动拆成几个独立的 commit 并提交，message 按仓库历史风格写。”
- “用 `$bug-fix` 排查这个偶发白屏，先在真实页面复现并定位根因，不要加没证据的兜底。”
- “用 `$why` 查一下 `src/request.ts` 里这个 50ms 延迟当初为什么这么写，顺便讲讲这块的请求链路。”
- “用 `$perf-check` 审一下这份压测报告，看看‘提速 60%’是不是压测端打满了或没 await Promise。”
- “用 `$verify-app` 给这个仓库生成一套 `.agents/skills/verify-web/` 验收技能，实跑一个功能证明可用。”
- “用 `$unslop` 把这份技术方案里的套话和 AI 味清掉，保留所有技术约束和数字。”

## 添加新技能

在 `skills/` 下新建一个目录，至少包含一个 `SKILL.md`：

```markdown
---
name: my-skill
description: 一句话说明这个技能做什么，以及什么时候应该触发它。
---

# My Skill

1. 具体步骤一
2. 具体步骤二
```

约定：

- 目录名必须和 frontmatter 里的 `name` 一致，使用小写字母、数字和连字符。
- `description` 写清楚“做什么 + 何时用”，Agent 主要靠它判断要不要触发。
- 篇幅较长的参考内容放到 `references/` 下，模板放到 `assets/`，`SKILL.md` 里用相对路径引用，保持入口精简。
- 可选：在 `agents/openai.yaml` 里配置 Codex 的展示名称、简介和默认提示词。
- 改完后在本地验证安装：`npx skills add ./skills --list`，并推送到 GitHub `main` 分支。仓库更新后，`npx skills add snowbitx/skills` 拉到的就是最新内容。

## License

[MIT](LICENSE)（部分技能借鉴了 Lauren Tan 的 [pstack](https://github.com/cursor/plugins/tree/main/pstack) 方法论，第三方许可声明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)）
