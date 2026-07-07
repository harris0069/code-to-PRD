# Contributing

## Skill 修改规范

1. **一个 Skill 对应一个目录**，所有文件放在 `.opencode/skills/<skill-name>/` 下
2. **SKILL.md 必须包含 YAML frontmatter**，字段：
   - `name` — 小写字母数字 + 连字符，与目录名一致
   - `description` — 1-1024 字符，准确描述 skill 的触发条件和产出物
3. **路径占位符** — Skill 中不要硬编码绝对路径，使用 `{项目根路径}`、`{代码仓库根路径}` 等占位符

## PR 提交流程

1. Fork 本仓库
2. 从 `main` 创建分支：`feat/<技能名>` 或 `fix/<技能名>`
3. 修改后本地验证 skill 可被 Opencode 正常加载
4. 提交 PR，描述修改内容和对齐的版本
5. 维护者 review 后合并至 main

## 新增 Skill 检查清单

- [ ] 目录名符合命名规范（`^[a-z0-9]+(-[a-z0-9]+)*$`）
- [ ] YAML frontmatter 包含 `name` 和 `description`
- [ ] 没有硬编码的绝对路径
- [ ] 没有业务敏感信息
- [ ] README 中的 Skill 总览表已更新