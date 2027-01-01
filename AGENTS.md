# Repository Guidelines

- 每个技能放在 `skills/<skill-name>/`，入口为 `SKILL.md`。
- `SKILL.md` 必须包含 YAML frontmatter：`name`（与目录名一致，小写连字符）和 `description`（说明用途与触发场景）。
- Codex 元数据放在 `agents/openai.yaml`，详细参考资料放在 `references/`，模板放在 `assets/`。
- 新增或修改技能后，在仓库根目录运行 `npx skills add ./skills --list` 验证能被发现，并在 `README.md` 技能表格中同步更新。
- 提交信息遵循 Conventional Commits，例如 `feat(vue3-best-practices): add slot typing guidance`。
