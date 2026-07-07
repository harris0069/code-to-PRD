# code-to-prd

> 从代码仓库反推产品文档的 Opencode Skill 标准合集

## 项目简介

本仓库不包含任何业务代码，是一套**体系化的 Opencode Skill 集合**，用于从现有代码仓库自动/半自动生成产品文档，包括 PRD、操作手册、页面映射、设计规范等。

适用场景：
- 接手遗留系统，代码有但文档缺失 → 用 Skill 从代码反推补齐
- 多端产品（Admin/OEM/C-H5/C-PC/QA），统一文档产出标准
- 团队协作时，PRD 审查→修复→复检的闭环流程

## Skill 总览

| Skill | 描述 | 输入 | 输出路径 |
|-------|------|------|---------|
| **product-docs-prd** | 从代码反推生成 PRD | 端标识 + 功能模块 | `docs/prd/` |
| **product-docs-om** | 基于 PRD 生成用户操作手册 | PRD 文档 | `docs/om/` |
| **product-docs-page-map** | 生成页面字段/操作/接口映射 | 端标识 + 功能模块 | `docs/page-map/` |
| **product-docs-design-spec** | 生成跨端设计规范 | 端标识 | `docs/产品设计规范/specs/` |
| **product-docs-review** | 审查 PRD 代码溯源准确性 | PRD 文件 | `docs/prd-review/` |
| **product-docs-surgeon** | 基于审查报告精准修复 PRD | 审查报告 | `docs/prd-surgeon/` |
| **product-docs-logic-ux-sentinel** | 逻辑UX一致性巡检 | PRD + 代码 | `docs/logic-ux-review/` |

### Skill 关系图

```mermaid
graph LR
    A[代码仓库] --> B[product-docs-prd]
    A --> C[product-docs-page-map]
    A --> D[product-docs-design-spec]
    B --> E[product-docs-om]
    B --> F[product-docs-review]
    F --> G[product-docs-surgeon]
    G --> F
```

## 使用指南

### 快速开始

1. 将本仓库的 skills 复制到你项目的 `.opencode/skills/` 目录：

```bash
# 在你的项目根目录执行
cp -r path/to/code-to-prd/.opencode/skills .opencode/
```

2. 在项目根目录的 `opencode.json` 中配置 references，指向你的代码仓库：

```json
{
  "references": {
    "my-fe": { "path": "./", "description": "前端代码" },
    "my-api": { "path": "../api", "description": "后端代码" }
  }
}
```

3. 在 Opencode 对话中触发对应的 Skill（如"帮我从代码反推生成 PRD"）

### 依赖

- [Opencode](https://opencode.ai) — CLI / IDE 插件 / Web
- 你的项目需有 Git 仓库和基本的目录结构

## 目录说明

```
code-to-prd/
├── .opencode/
│   └── skills/               ← 7 个 Skill 定义文件（SKILL.md）
│       ├── product-docs-prd/
│       ├── product-docs-om/
│       ├── product-docs-page-map/
│       ├── product-docs-design-spec/
│       ├── product-docs-review/
│       ├── product-docs-surgeon/
│       └── product-docs-logic-ux-sentinel/
├── README.md                 ← 本文件
├── LICENSE                   ← MIT 协议
├── .gitignore
├── CHANGELOG.md              ← 版本更新记录
└── CONTRIBUTING.md           ← 贡献规范
```

## 贡献规范

欢迎提交 PR 改进 Skill。请阅读 [CONTRIBUTING.md](./CONTRIBUTING.md) 了解具体规范。

## License

MIT