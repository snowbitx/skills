---
name: git-commit
description: 按仓库约定生成、改写或审查 Git commit message，并把未提交改动拆分成小而有序、每步可独立验证的提交（Conventional Commits、symbol 点名主题、减法/测试优先排序、去 AI 腔写作）。在用户要求写提交信息、整理提交历史、拆分 commit、提交代码时使用；只写 PR 标题/正文或 release notes 时不适用。
---

# Git Commit

目标：让每个 commit 都能独立成立、顺序本身能向 reviewer 证明改动逻辑，且 message 让疲惫的工程师一眼读懂。

优先级：用户明确指令 > 仓库 `AGENTS.md` / 提交规范文件 / 既有提交历史 > 本技能默认规则。

## 1. 先摸清仓库与现场

动手写 message 或暂存前先读现场，不凭猜测：

- `git status --short` 看已暂存、未暂存和未跟踪文件，确认哪些属于本次工作。
- 已有暂存内容时优先看 `git diff --staged`；用户要求提交未暂存改动或尚无暂存内容时看 `git diff`。
- 读 `AGENTS.md`、`CONTRIBUTING.md`、`COMMIT_CONVENTION.md`（含 `.github/` 下同名文件）中的提交约定。
- 运行 `git log --format=%s -n 20` 确认提交语言、header 格式和常用 scope。
- 确认当前分支：涉及改写历史前先判断该分支是否已推送到共享远端、是否可能被他人基于其工作。

## 2. 拆分提交：小而有序、每步可验证

一个 commit 只承载一个完整意图。当工作区混有多个独立意图（如功能改动夹带无关重构、格式化、依赖升级）时，主动建议拆分；用户要求提交时直接按拆分方案执行。

### 排序规则（顺序要能自证）

- **修 Bug**：先有失败测试，后有修复。测试提交自身的验证标准是“能按预期原因失败”（写好后实际跑一遍确认红在目标断言，而不是语法或环境错误），修复提交再让它变绿。
- **重构**：先减法（删死代码、去掉只被调用一次的薄封装）→ 再结构重塑 → 最后收尾清理。行为修复或新功能从重构里拆出去，不夹带在重构提交里。
- **内部接口迁移**：在仓库内能找全调用方的内部接口，调用方迁移与旧接口删除放在同一波，不留新旧双路径兼容壳；跨不可见包的公共 API 才拆 Expand-Contract 步骤。
- **互不相关的改动**：按模块或意图分开提交，用 `git add <路径>` 或 `git add -p` 精确暂存，不用 `git add .` 一把全收。

### 拆分安全边界

- **不破坏工作区**：拆分未提交改动只用暂存区操作，绝不使用 `git reset --hard`、`git checkout -- <file>` 或 `git stash drop` 清理现场。
- **不强拆同一行耦合改动**：如果两个改动在同一行/同一逻辑块内互相依赖，硬拆会产生无法编译或必然报错的中间态，就保留在同一个 commit，并在正文说明原因。
- **不擅自改写已推送历史**：rebase、squash、reword 已推送提交只在你明确确认分支为个人独占或用户明确要求时执行，推送只能使用 `--force-with-lease`。
- **`wip:` 仅用于保护现场**：仅在用户明确说“先存一下 / 收工 / 暂停”时打 `wip:` 提交，正文一行写明当前未完成或失败的状态；正式交付前把 wip 整理成正式提交（同样先确认分支可改写）。

## 3. 写 Header：`<type>(<scope>): <subject>`

### Type

从仓库约定与历史中选择；无特殊约定时用标准集合：

- `feat` 新功能、`fix` 缺陷修复、`perf` 性能优化、`refactor` 不改外部行为的重构
- `test` 测试、`docs` 文档与注释、`style` 纯格式、`build` 构建与依赖、`ci` CI 配置
- `chore` 其他杂项维护、`revert` 回滚既有提交

不要为了凑 type 把混合提交硬塞进单一类型——优先拆 commit，拆不开时取主导意图。

### Scope

- 优先用仓库规范明确列出的 scope。
- 没有明确列表时，取稳定的包、应用、模块或目录名（如 `api`、`auth`、`cli`），或沿用 `git log` 里反复出现的 scope。
- 改动跨多个模块且没有合适的上层 scope 时，省略 scope 写 `type: subject`，不要硬编一个空泛 scope。

### Subject

- **点名真实 symbol**：当核心改动集中在一个函数、组件、hook、类、命令或 flag 上时，在 subject 中直接写出它的真实名字。
  - 好：`fix(useRequest): cancel stale request on unmount`
  - 差：`fix: 修复请求竞态问题`（`useRequest` 承载了改动却没出现）
- **具体动词 + 结果**：说清改了什么、带来什么效果，禁止 `update`、`fix bug`、`optimize code`、`修改代码`、`优化逻辑`、`调整一下` 这类空话。
- **短而完整**：中文 subject 控制在 50 字以内、英文控制在 72 字符以内（仓库历史另有明确习惯时从历史）。结尾不加句号。
- **语言跟随仓库**：与最近提交历史的主导语言一致；历史混杂、无提交历史或无法读取时默认用英文（`AGENTS.md` 另有规定除外）。

## 4. 去水与去 AI 腔（Body 和 Subject 通用）

- 删掉不做功的词。用日常动词：写“添加 / 删除 / 修复 / 重命名”，不写“进行了……的操作 / 实现了……的能力 / 对……进行了优化”。
- 写真实的名字（函数名、prop、命令、错误码、配置项），不用“相关逻辑”“部分场景”“一些边界”糊弄过去；确实只覆盖部分场景时写出具体条件。
- 一句一个意思。一句话里塞了两件事就拆成两句。代词（“这 / 它 / 该”）必须只指向一个明确对象，有歧义就重写名词。
- 不堆 AI 套话与黑话：避免“赋能、抓手、闭环、鲁棒性（能写‘重试 3 次后报错’就写具体行为）、无缝、强大、显著提升”等无信息量修饰词。
- 不贴流水账：不写逐文件 diff 清单、全量测试日志、commit SHA 列表或大段 benchmark 表格；需要引用时给命令、路径或 PR 链接。

## 5. 什么时候写 Body

Header 已能说清的小改动**不写 body**。只有 header 装不下关键信息时才写，空行隔开，用简短列表，每条只讲一件事：

- **Why**：触发本次改动的根因、约束或用户可感知的问题。
- **取舍**：被拒绝的替代方案、兼容性影响、为什么放在这一步而不是下一步。
- **Breaking Change**：外部契约破坏性变化与迁移方式（仓库遵循 Conventional Commits 时用 `BREAKING CHANGE:` footer）。
- **混合提交兜底**：用户明确要求把多个类型改动放进一个 commit 时，按 `- type: 说明` 列点，并在正文开头一句话说明无法干净拆开的原因。

不添加用户未要求的 trailer（如 `Co-authored-by`），用户或仓库规范明确要求时除外。

### 示例

```text
fix(useRequest): ignore response after unmount

- unmount 后将请求序号置为失效，晚到的响应不再写入 state，避免覆盖下一次请求的 loading 状态
```

重构拆成三条的顺序示意（具体语言跟随仓库）：

```text
1. refactor(table): remove unused legacyWidthCache
2. refactor(table): extract column resize state into useColumnResize
3. refactor(table): drop obsolete width fallback helper
```

## 6. 执行边界

- 用户只说“写一下 / 改一下 commit message”时，只输出 message（拆分场景按建议提交顺序逐条列出），不执行 `git add` 或 `git commit`。
- 用户明确说“帮我提交 / commit”时，先跑项目要求的快速检查（如 `AGENTS.md` 规定的 lint / typecheck / test，改动很小时按项目约定取舍），再精确暂存并执行 `git commit`；提交后运行 `git status --short` 汇报剩余未提交文件。
- 不主动执行 `git push`、`git rebase` 或历史改写，除非用户明确要求。

---

方法论提炼自 Lauren Tan（poteto）的 [pstack](https://github.com/cursor/plugins/tree/main/pstack)（MIT）：`principle-sequence-verifiable-units`（可验证单元排序）、`refactoring` / `feature` / `pause-safely` / `opening-a-pr` playbooks（先减法后塑形、测试先行、`wip:` 保护、`type(scope): subject`），以及 `technical-writing` / `unslop`（短句、真实名字、去套话）。
