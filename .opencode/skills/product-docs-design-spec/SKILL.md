---
name: product-docs-design-spec
description: 生成跨端产品设计规范文档，输出到 docs/产品设计规范/specs/
version: 2.0
last-updated: 2026-07-07
related-skills: product-docs-prd（PRD 以此为设计上下文）, product-docs-om（操作手册参考此规范）
dependencies:
  - scripts/generate-preview.js
  - node_modules 中的组件库变量文件
---

# 产品设计规范生成 Skill

## 1. 触发方式

| 关键词 | 说明 |
|--------|------|
| "生成设计规范" / "设计规范" / "design spec" | 全量生成 |
| "更新设计规范" / "刷新设计规范" | 增量更新（仅更新代码变更部分） |
| "输出组件规范" / "组件规范" | 仅生成第3章组件规范 |

## 2. 输入

### 2.1 端标识映射表

| 用户输入名称 | 标准标识 | 目录名 | 关联 references | 组件框架 |
|-------------|---------|--------|----------------|---------|
| 后台管理系统 / 管理后台 / Admin | Admin | admin | admin-fe, admin-api | Ant Design Vue 2.x |
| 商户后台 / 代理后台 / OEM | OEM | oem | oem-fe, oem-api | Ant Design Vue 2.x |
| 用户端 H5 / 移动端 / 小程序 | C-H5 | c-h5 | c-h5, c-api | Vant 2.x |
| 用户端 PC / Web端 / 官网 | C-PC | c-pc | c-pc, c-api | Ant Design Vue 1.x |
| 答疑端 / 客服端 | QA | qa | qa-fe | Element Plus |
| 项目管理中心 | PM | pm | pm-centre | Ant Design Vue 2.x |
| 公职选岗 | Position | position | position | Ant Design Vue 2.x |

### 2.2 代码仓库上下文

- 读取当前工作区路径，确认对应的前端仓库路径
- 读取 `package.json`，记录：
  - 组件库名称与精确版本号（如 `ant-design-vue: "2.2.8"`）
  - 其他关键 UI 依赖（如 `vant`, `element-plus`, `tailwindcss`）
- 扫描项目根目录下的全局样式/变量/主题配置文件：

| 端 | 扫描清单 |
|----|---------|
| Admin | `src/styles/variables.less`、`src/assets/styles/theme.less`、`tailwind.config.js`、`vue.config.js`（主题色配置） |
| OEM | 同上 |
| C-H5 | `src/assets/css/vant-var.less`、`src/style/var.scss`、`postcss.config.js`（rem/viewport） |
| C-PC | `src/styles/variables.less`、`src/assets/styles/theme.less` |
| QA | `src/styles/variables.scss`、`src/styles/element-variables.scss` |

### 2.3 增量更新输入

- 执行 `git diff --name-only {上次commit}..HEAD` 获取变更文件列表
- 根据变更文件路径匹配受影响的章节：

  | 变更文件模式 | 影响章节 | 处理方式 |
  |-------------|---------|---------|
  | `src/styles/variables.less` / `theme.less` 等变量文件 | 第2章（设计基础） | 若仅单个变量值变更（如某颜色值改了一个色号），只更新对应表格行；若新增变量则添加新行 |
  | `src/components/` 新增 `.vue/.tsx` 文件 | 第3章（组件规范） | 检查新组件是否引入新页面布局 → 若是，提示用户是否更新第4章 |
  | `src/layout/` / `src/router/` 变更 | 第4章（页面模式） | 重新推导布局模板和页面类型 |
  | `src/styles/` 非变量文件 | 第5章（命名规范） | 重扫命名模式 |

- 仅更新受影响章节，其他章节保留原内容
- 在修订记录中追加新行

## 3. 输出产物

### 3.1 主文档

**路径：** `docs/产品设计规范/specs/{端标识}产品设计规范.md`

格式严格按第4章模板。文件头加入：

> **自动生成，请勿手动编辑** | 生成于 {日期} | 基于代码版本 {commit_hash}

### 3.2 可选补充产物

| 产物 | 路径 | 说明 |
|------|------|------|
| HTML 预览 | `docs/产品设计规范/specs/{端标识}产品设计规范.html` | 通过 `scripts/generate-preview.js` 生成 |
| Design Tokens JSON | `docs/产品设计规范/specs/{端标识}design-tokens.json` | 符合 W3C Design Token 标准，可选输出 |

W3C Design Token JSON 格式示意：

```json
{
  "color": {
    "primary": { "$value": "#1890ff", "$type": "color", "description": "品牌色" },
    "success": { "$value": "#52c41a", "$type": "color" },
    "warning": { "$value": "#faad14", "$type": "color" },
    "danger":  { "$value": "#ff4d4f", "$type": "color" }
  },
  "fontSize": {
    "body": { "$value": "14px", "$type": "fontSize" },
    "h1":   { "$value": "48px", "$type": "fontSize" }
  },
  "spacing": {
    "md": { "$value": "16px", "$type": "dimension" }
  }
}
```

### 3.3 索引文件

**路径：** `docs/产品设计规范/specs/README.md`

自动生成/更新，汇总各端规范链接：

```markdown
# 产品设计规范索引

| 端 | 规范文档 | 组件框架 | 版本 | 最后更新 |
|----|---------|---------|------|---------|
| Admin | [Admin](admin产品设计规范.md) | Ant Design Vue 2.x | v1.0 | 2026-07-07 |
| OEM | [OEM](oem产品设计规范.md) | ... | ... | ... |
| ... | ... | ... | ... | ... |
```

## 4. 文档模板

### 文件头

```markdown
# {项目名}{端}产品设计规范

> **自动生成，请勿手动编辑** | 生成于 {日期} | 基于代码版本 {commit_hash}
>
> **版本：** v{版本}（规则：全量生成 minor+1，增量更新 patch+1，初次生成 v1.0） | **适用范围：** {端全称} | **组件基础：** {框架}@{版本号}

---

## 修订记录

| 版本 | 日期 | 修订人 | 修订内容 | 涉及章节 | 代码版本 |
|------|------|--------|---------|---------|---------|

修订记录不参与正文标题编号。
- **全量生成：** 保留历史修订记录（不做重置），在末尾追加新行
- **增量更新：** 仅追加新行，保留历史
- **版本递增：** 全量生成 → minor+1（如 v1.0 → v1.1）；增量更新 → patch+1（如 v1.0 → v1.0.1）
```

### 第1章 设计价值观

#### 1.1 基础原则

| 原则 | 说明 | {端}场景示例 |
|------|------|-------------|

从代码中推断：全局样式注释、组件注释、项目 README 中提取设计意图。未提取到则标注 `[待确认]`。

#### 1.2 本产品设计原则

| 原则 | 说明 |
|------|------|

### 第2章 设计基础

#### 2.1 色彩体系

##### 品牌主色

| 色值 | Token | 用途 | 来源 |
|------|-------|------|------|
| `#1890ff` | `--color-primary` | 品牌色 / 主按钮 | `src/styles/variables.less:12` |

衍生梯度（自动生成）：

| 梯度 | 色值 | 用途 |
|------|------|------|
| primary-1 (light-5) | `#e6f7ff` | 浅色背景 |
| primary-3 (dark-1) | `#91d5ff` | 边框 |
| primary-5 (dark-3) | `#40a9ff` | hover |
| primary-7 (dark-5) | `#096dd9` | active |
| primary-9 (dark-7) | `#003a8c` | 深色背景 |

梯度生成规则：
1. 若项目中已明确定义梯度变量（如 `@primary-1` ~ `@primary-10`），直接读取，标注来源
2. 若未定义，使用组件库颜色函数算法（如 Ant Design 的 `tint()`/`shade()`）生成近似值，标注 `[计算值]`
3. 若既无变量也无算法可用，列出品牌色并标注 `[未定义梯度，请人工补充]`

##### 功能色板

| 色值 | Token | 用途 | 来源 |
|------|-------|------|------|
| `#52c41a` | `--color-success` | 成功 | `src/styles/variables.less:15` |
| `#faad14` | `--color-warning` | 警告 | ... |
| `#ff4d4f` | `--color-danger` | 危险/错误 | ... |
| `#1890ff` | `--color-info` | 信息 | ... |

##### 中性色板

| 色值 | Token | 用途 | 来源 |
|------|-------|------|------|
| `#ffffff` | `--color-white` | 纯白背景 | 框架默认 |
| `#fafafa` | `--color-bg` | 页面背景 | ... |
| `#f0f0f0` | `--color-bg-secondary` | 次级背景 | ... |
| `#d9d9d9` | `--color-border` | 边框 | ... |
| `#595959` | `--color-text-secondary` | 次要文本 | ... |
| `#262626` | `--color-text` | 主文本 | ... |

##### 色彩对比度检测

- 对以下典型组合计算 WCAG AA 对比度（≥4.5:1）：
  - 中性文本色 × 页面背景色（最常见组合）
  - 品牌色 × 白色（按钮文字）
  - 功能色 × 白色（状态标签文字）
  - 禁用文字色 × 禁用背景色（边缘情况）
- 不符合项标注 `⚠️ 对比度不足（{实际值}:1），建议调整`，并提示目标值
- 注：仅检测了以上常见搭配，更多组合请人工抽检

##### 暗黑模式色板（如适用）

若代码中存在 `prefers-color-scheme: dark` 媒体查询、`.dark` CSS 类或暗黑主题配置文件，则提取暗黑色板：

| 色值 | Token | 明模式对应色 | 来源 |
|------|-------|------------|------|
| `#1f1f1f` | `--color-bg-dark` | `#ffffff` | `src/styles/dark.less:5` |
| ... | ... | ... | ... |

若未检测到暗黑配置，则标注 `[未检测到暗黑模式配置，无暗黑色板]`。

#### 2.2 字体与排版

##### 字体家族

```
font-family: {从代码中提取的 font-family 定义}
```

##### 字体加载方式

| 加载方式 | 来源 |
|---------|------|
| CDN 引入（如 Google Fonts / 阿里云 CDN） | `index.html` / `public/index.html` 的 `<link>` 标签 |
| `@font-face` 自托管 | CSS 中的 `@font-face` 规则 |
| 系统字体（无额外加载） | font-family 堆栈中仅含系统字体名 |

若未检测到明确加载方式，标注 `[未检测到字体加载配置，确认是否需要补充]`。

##### 字阶表

| 级别 | 字号 | 行高 | 字重 | 用途 | 来源 |
|------|------|------|------|------|------|
| h1 | 48px | 56px | 600 | 大标题 | `src/styles/variables.less:22` |
| h2 | 32px | 40px | 600 | 页面标题 | ... |
| h3 | 24px | 32px | 500 | 区块标题 | ... |
| body | 14px | 22px | 400 | 正文 | ... |
| caption | 12px | 20px | 400 | 辅助文字 | ... |

##### 段落间距与标题下边距

| 排版参数 | 值 | 来源 |
|---------|----|------|
| 段落间距 | 16px | `src/styles/variables.less:30` |
| h1 下边距 | 24px | ... |
| h2 下边距 | 16px | ... |
| 列表项间距 | 8px | ... |

##### 根字号 / 适配方案

- **PC 端：** 根字号固定 `14px`（默认）
- **移动端：** 从 `postcss.config.js` 提取 rem 基准值（如 `rootValue: 37.5`），viewport 配置（如 `designWidth: 375`）
- 计算公式：`实际 px = rem 值 × rootValue`

#### 2.3 间距与布局

##### 间距模度

| 模度 | 值 | 常用场景 | 来源 |
|------|----|---------|------|
| xs | 4px | 内边距/小间距 | `src/styles/variables.less:40` |
| sm | 8px | 组件间距 | ... |
| md | 12px | 表单间距 | ... |
| lg | 16px | 卡片间距 | ... |
| xl | 24px | 区块间距 | ... |
| xxl | 32px | 大区块间距 | ... |

若项目无明显模度系统，则从样式中抽样统计常用值并归纳，标注`[归纳]`。

##### 栅格系统参数

| 参数 | 值 | 来源 |
|------|----|------|
| 列数 | 24 | 框架默认 / `src/layout/` 配置 |
| 槽宽 | 16px | `src/styles/variables.less:45` |
| 容器最大宽度 | 1200px | `src/layout/MainLayout.vue:5` |

##### 页面结构

```
/--- 页眉 Header (高度: 64px, 包含 logo + 导航/用户信息) ---\
|                          |
|    /--- 内容区 ---\      |
|    |              |      |
|    |  主要内容     |      |
|    |              |      |
|    \--------------/      |
|                          |
\--- 页脚 Footer (高度: 48px, 版权信息) ---/
```

#### 2.4 阴影层级

| 层级 | 阴影值 | 适用场景 | 来源 |
|------|--------|---------|------|
| shadow-sm | `0 1px 2px rgba(0,0,0,0.06)` | 卡片悬浮 | 框架默认 |
| shadow-md | `0 4px 12px rgba(0,0,0,0.08)` | Modal/Dropdown | ... |
| shadow-lg | `0 8px 24px rgba(0,0,0,0.12)` | 通知/Toast | ... |

#### 2.5 图标规范

| 维度 | 值 | 来源 |
|------|----|------|
| 图标库 | `@ant-design/icons-vue` / `vant-icon` / SVG sprite | `package.json` / `src/plugins/` |
| 引用方式 | 组件引用（`<Icon type="xxx" />`） | `src/components/` 扫描 |
| 默认尺寸 | `16px`（内联）/ `1em`（跟随字体） | 代码抽样 |
| 颜色覆盖 | 支持 `color` prop 继承文本色 | 代码扫描 |
| 是否自定义图标 | 是/否，自定义图标路径：`src/assets/icons/` | 文件扫描 |

#### 2.6 圆角规范

| 级别 | 圆角值 | 适用组件 | 来源 |
|------|--------|---------|------|
| sm | 2px | 按钮/输入框 | `src/styles/variables.less:50` |
| md | 4px | 卡片/Modal | ... |
| lg | 8px | 图片/弹窗 | ... |
| xl | 16px | 大卡片 | ... |
| round | 50% | 头像/标签 | ... |

#### 2.7 边框规范

| 类型 | 值 | 用途 | 来源 |
|------|----|------|------|
| 基础边框 | `1px solid #d9d9d9` | 卡片/表格边框 | 框架默认 |
| 分割线 | `1px solid #f0f0f0` | 内容分割 | ... |
| 高亮边框 | `1px solid #1890ff` | 选中/激活态 | ... |
| 虚线边框 | `1px dashed #d9d9d9` | 拖拽区域 | ... |

#### 2.8 响应式断点

| 设备 | 逻辑宽度 | 适配方式 | 来源 |
|------|---------|---------|------|
| 手机 | < 768px | 单列/堆叠 | `src/styles/variables.less` 或布局组件 |
| 平板 | 768px - 992px | 双列/侧边栏折叠 | ... |
| 桌面 | 992px - 1200px | 完整布局 | ... |
| 宽屏 | > 1200px | 内容居中 | ... |

#### 2.9 动效基础

| 动效参数 | 值 | 适用场景 | 来源 |
|---------|----|---------|------|
| duration-fast | 0.2s | hover/点击反馈 | `src/styles/variables.less:60` |
| duration-normal | 0.3s | 页面切换/Modal 出入 | ... |
| duration-slow | 0.5s | 加载动画 | ... |
| easing-in | `cubic-bezier(0.4, 0, 1, 1)` | 入场 | ... |
| easing-out | `cubic-bezier(0, 0, 0.2, 1)` | 出场 | ... |
| easing-in-out | `cubic-bezier(0.4, 0, 0.2, 1)` | 交互动画 | ... |

预定义动效列表（从代码中提取）：

| 动效名 | 触发场景 | 参数 | 来源 |
|--------|---------|------|------|
| `fade-in` | 页面加载 | 0.3s ease-in-out | `src/styles/animation.less:5` |
| `slide-up` | Modal 打开 | 0.3s ease-out | ... |
| `scale-in` | 按钮点击 | 0.2s ease-in | ... |

### 第3章 组件规范

#### 3.1 通用规范

- **全局样式覆盖：** 列出项目中所有覆盖的框架 CSS 变量（如 `--ant-primary-color`），附来源
- **框架默认 props 覆盖：** 列出项目中通过 `ConfigProvider` 或全局注入覆盖的默认 props
- **表单校验消息样式：** 全局校验消息的位置、颜色、动画
- **空数据组件（Empty）：** 全局空状态插图、文案模板

#### 3.2 导航组件

| 组件 | 该端使用情况 | 定制覆盖 | 来源 |
|------|------------|---------|------|
| NavBar | 顶部导航，固定高度64px | 背景色 `#001529`，Logo 居左 | `src/layout/Header.vue` |
| Sidebar | 侧边栏，宽度220px可折叠 | 折叠后80px，子菜单缩进24px | `src/layout/Sidebar.vue` |
| Breadcrumb | 面包屑导航 | 分隔符 `>`，字号12px | 框架默认 |
| TabBar | 底部 Tab（仅C端移动端） | 选中色 `#1890ff`，图标+文字 | `src/layout/TabBar.vue` |

#### 3.3 数据展示组件

| 组件 | 该端使用情况 | 定制覆盖 | 来源 |
|------|------------|---------|------|
| Table | 列表页核心 | 斑马纹、固定表头、操作列宽度120px | `src/components/JTable.vue` |
| Card | 详情页/卡片列表 | 无边框模式、padding 16px | `src/views/` 组件扫描 |
| Tag | 状态标签 | 状态色映射（启用/禁用/待审核） | `src/components/StatusTag.vue` |
| Badge | 消息红点 | 位置`top-right`，溢出显示`99+` | 框架默认 |

#### 3.4 数据录入组件

| 组件 | 该端使用情况 | 定制覆盖 | 来源 |
|------|------------|---------|------|
| Form | 新增/编辑页面 | 标签居左，宽度100px，间距16px | `src/views/` 组件扫描 |
| Input | 通用输入 | 高度32px，圆角4px，清空按钮 | 框架默认 |
| Select | 下拉选择 | 远程搜索、最大高度200px | 框架默认 |
| Picker | 级联选择（移动端） | 自定义 toolbar | `src/components/JPicker.vue` |
| Radio / Checkbox | 选项组 | 垂直/水平排列 | 框架默认 |

#### 3.5 反馈组件

| 组件 | 该端使用情况 | 定制覆盖 | 来源 |
|------|------------|---------|------|
| Dialog / Modal | 确认/编辑弹窗 | 宽度520px，可拖拽，遮罩色`rgba(0,0,0,0.45)` | 框架默认 |
| Toast / Message | 操作反馈 | 持续时间3s，最多显示1条 | `src/plugins/message.js` |
| ActionSheet | 操作列表（移动端） | 取消按钮，安全区域适配 | `src/components/JActionSheet.vue` |
| Popconfirm | 删除确认 | 文案"确定要删除吗？" | 框架默认 |
| Drawer | 侧边详情 | 宽度400px，从右侧滑入 | `src/components/JDrawer.vue` |

#### 3.6 业务组件

列出该端特有的业务组件，附代码路径：

| 组件名 | 功能简述 | Props | 代码路径 |
|--------|---------|-------|---------|
| JUpload | 图片上传+裁剪 | `action`, `maxCount`, `accept` | `src/components/JUpload.vue` |
| RichEditor | 富文本编辑器 | `value`, `height`, `toolbar` | `src/components/RichEditor.vue` |
| AddressPicker | 地址级联选择 | `initValue`, `onChange` | `src/components/AddressPicker.vue` |

### 第4章 页面模式

#### 4.1 列表页模式

```
/--- 搜索区（1行 ~ 3行，每行3-4个筛选项） ---\
| 关键词输入 + 状态选择 + 时间范围 + 搜索/重置按钮 |
| 高级搜索（展开/折叠）                      |
\------------------------------------------/
/--- 操作栏 ---\
| 新增按钮 + 批量操作 + 导出                 |
\--------------/
/--- 表格区 ---\
| 序号 | 字段A | 字段B | 状态 | 操作(编辑/删除) |
| 斑马纹，固定表头，支持排序/筛选             |
\--------------/
/--- 分页 ---\
| 每页10/20/50条，显示总数，跳页输入          |
\-------------/
```

#### 4.2 表单页模式

- **单列表单：** 标签居左，内容区自适应，提交/取消按钮居右
- **双列表单：** 两列等宽，间距24px，适用于信息类页面
- **分组表单：** 按模块分组，每组有标题+分割线，更多设置可折叠

#### 4.3 详情页模式

```
/--- 基础信息区 ---\
| 标题 + 状态标签 + 操作按钮（编辑/删除/返回） |
\------------------/
/--- 详情卡片1 ---\
| 字段A | 字段B | 字段C |
| 字段D | 字段E | 字段F |
| 每行3列，标签加粗，值居左                |
\------------------/
/--- 详情卡片2（关联数据表格） ---\
| 关联列表 Table（可展开）               |
\------------------/
```

#### 4.4 空态与加载

| 状态 | 组件 | 文案/样式 | 来源 |
|------|------|----------|------|
| Loading | `a-spin` / `van-loading` | 全屏或局部 loading，图标+文字 | 框架默认 |
| Skeleton | `a-skeleton` | 首次加载骨架屏，3行/5行变体 | `src/views/` 扫描 |
| Empty | `a-empty` / 自定义 | 插图+文案"暂无数据"，建议操作 | 全局配置 |
| Error | 自定义 | 错误提示+重试按钮 | `src/components/ErrorBoundary.vue` |

#### 4.5 常见异常流模式

| 异常 | 页面布局 | 处理方式 | 来源 |
|------|---------|---------|------|
| 404 | 居中插图+文案"页面不存在"+返回首页 | 路由 `*` 通配 | `src/router/index.js` |
| 403 | 居中插图+文案"无权限访问"+联系管理员 | 路由守卫拦截 | `src/router/permission.js` |
| 500 | 居中插图+文案"服务器开小差"+重试 | 全局错误边界 | `src/App.vue` |
| 网络断开 | Toast "网络连接失败" + 重试按钮 | Axios 拦截器 | `src/api/request.js` |

### 第5章 命名规范

#### 5.1 样式方案

| 维度 | 项目采用方案 | 来源 |
|------|------------|------|
| 样式作用域 | `scoped`（Vue SFC） | 组件扫描 |
| BEM 使用程度 | 部分使用（如 `__header`、`--active`） | 样式文件扫描 |
| CSS Modules | 未使用 | - |
| CSS in JS | 未使用 | - |
| 全局样式 | 在 `src/styles/` 中集中管理 | 文件扫描 |

#### 5.2 样式类名命名约定

从代码中总结实际使用的命名模式：

| 模式 | 示例 | 使用场景 |
|------|------|---------|
| 小写+连字符 | `page-header`, `search-bar` | 布局组件 |
| 小驼峰 | `userAvatar`, `orderTable` | 业务组件 |
| BEM 风格 | `card__header--active` | 局部样式 |

#### 5.3 CSS 变量 / Token 命名

| 变量名 | 值 | 命名规则 | 来源 |
|-------|----|---------|------|
| `--color-primary` | `#1890ff` | `--{类别}-{属性}` | 全局 CSS 变量 |
| `@primary-color` | `#1890ff` | `@{类别}-{属性}` | Less 变量 |
| `$font-size-base` | `14px` | `${类别}-{属性}` | SCSS 变量 |

## 5. 工作流程

### Step 0: 获取代码版本与上下文

- 在项目根目录执行 `git log --oneline -1`，记录 commit hash
- 读取 `package.json`，记录组件库版本号
- 扫描项目目录结构，确认 `src/components`、`src/views`、`src/styles`、`src/layout` 等关键目录存在
- 检测是否存在多端代码混合，判断依据（满足任一即触发）：
  - `package.json` 中同时依赖多个 UI 框架（如 `ant-design-vue` + `vant` + `element-plus`）
  - 路由模块中包含多个端的命名空间（如 `src/router/admin/` + `src/router/oem/`）
  - 目录结构中同时存在 `src/views/admin/` + `src/views/oem/` 或类似特征目录
  - `src/layout/` 下存在多套布局文件（如 `AdminLayout.vue` + `OemLayout.vue`）
- 若存在多端混合，暂停并向用户提示，提供选项：选择其中一个端，或分别生成
- 扫描组件库二次封装层：遍历 `src/components/` 下的 `.vue` / `.tsx` 文件，检测是否包装了 UI 框架组件（如模板中包含 `a-button`、`van-button`、`el-input` 等），同时收集其 Props 覆盖作为组件规范的数据源。按自定义前缀（如 `J`、`App`、`Base` 等）分类输出。
- 分析页面路由配置，提取所有页面路径和布局模板（`src/router/`、`src/layout/`）

### Step 1: 确认范围

- 向用户确认目标端和组件框架（如果无法自动推断）
- 展示检测到的关键信息：组件库版本、自定义组件列表、路由页面数
- 确认是全量生成还是增量更新

### Step 2: 提取设计 Token

#### 2.1 颜色 Token 提取

1. 扫描指定文件列表中的颜色变量：

   | 端 | 扫描文件 |
   |----|---------|
   | Admin/OEM | `src/styles/variables.less`、`src/assets/styles/theme.less`、`vue.config.js`（主题色） |
   | C-H5 | `src/assets/css/vant-var.less`、`src/style/var.scss` |
   | C-PC | `src/styles/variables.less`、`src/assets/styles/theme.less` |

2. 归类规则：

   | 类别 | 识别规则 |
   |------|---------|
   | 品牌色 | 变量名含 `primary`、`brand`、`theme`、`main` |
   | 功能色 | 变量名含 `success`、`warning`、`danger`、`error`、`info`、`link` |
   | 中性色 | 变量名含 `white`、`black`、`gray`、`grey`、`bg`、`background`、`border`、`text`、`disabled` |
   | 文本色 | 变量名含 `text`、`font`、`heading` |
   | 背景色 | 变量名含 `bg`、`background`、`body`、`page` |

3. 从 `node_modules` 中读取组件库的 Less/SCSS 默认变量文件（如 `node_modules/ant-design-vue/es/style/themes/default.less`），提取框架默认值作为对照。

4. Token 命名推断：当变量名不规范时，依据值反推通用 Token 名并形成对照表：

   ```
   #1890ff → --color-primary
   @green-6 → --color-success
   ```

5. 隐式值处理：对于未在变量中定义的硬编码颜色值：
   - 使用正则 `#[0-9a-fA-F]{3,8}` / `rgb\(` / `rgba\(` 扫描组件样式文件
   - 按出现频率降序排列，取 Top 10 高频值
   - 高频值列入文档并标注 `[抽样]`，低频值忽略
   - 若高频值与已提取的变量值重复，则去重

#### 2.2 字体 Token 提取

1. 从 `font-family` 定义中提取字体栈
2. 从字号变量中提取各级别字号、行高、字重，生成字阶表
3. 从布局样式中提取段落间距、标题下边距、列表间距等排版参数
4. 移动端适配方案：从 `postcss.config.js`、`rem` 基准值、`viewport` 配置中推导根字号设置和计算公式

#### 2.3 间距 Token 提取

1. 从间距变量中提取常用值
2. 若项目没有明显模度，从样式中抽样统计常用间距值（padding、margin），尝试归纳模度系统，标注 `[归纳]`
3. 从布局组件中提取栅格系统参数（列数、槽宽、断点）和容器最大宽度

#### 2.4 阴影/圆角/边框 Token 提取

从变量中提取阴影层级、圆角值、边框样式，标注对应层级和适用场景。

#### 2.5 图标 Token 提取

1. 扫描项目中的图标引入方式（SVG sprite / iconfont / 组件库自带图标）
2. 提取默认尺寸、颜色覆盖方式
3. 扫描 `src/assets/icons/` 是否存在自定义图标

#### 2.6 动效 Token 提取

1. 从 SCSS 变量或动画代码中提取 duration 和 easing 曲线
2. 列出典型使用场景（hover、modal 出入、页面切换）

### Step 3: 生成设计基础章节（第2章）

- 按 §4 模板格式生成第2章所有小节
- 所有表格中的示例值附带代码引用定位（`来源：{文件路径}:{行号}`）
- 对每个文本色+背景色组合计算 WCAG AA 对比度，不符合项标注警告
- 色彩梯度自动生成完整色阶
- 第2章各小节生成后，同步输出 `design-tokens.json`

### Step 4: 生成组件规范（第3章）

- 扫描该端使用的所有组件，按类别分类
- 每个组件标注：
  - 使用情况（哪里用到、频率）
  - 定制覆盖（全局样式覆盖、默认 props 覆盖）
  - 变体与状态（type、size、ghost、loading、disabled 等）
  - 代码来源路径
- 检查项目中的默认 props 覆盖（`ConfigProvider`、`provide/inject`）
- 标注该端特有的业务组件，附代码路径
- 每个组件引用组件库官方文档链接

### Step 5: 生成页面模式（第4章）

- 从路由和布局文件反向推导页面模板
- 自动识别页面布局类型（侧边栏+内容、顶部导航、Tab 切换等）
- 生成布局示意（ASCII 图）
- 异常流模式（404/403/500/网络断开）扫描策略：
  1. 搜索路由配置中 `path: '*'` 或 `path: '/404'`、`path: '/403'`、`path: '/500'`，提取对应组件
  2. 搜索路由守卫（`router.beforeEach` / `middleware/`）中的 `next('/403')` / `next({ name: 'Forbidden' })` 跳转
  3. 搜索全局错误边界组件（`ErrorBoundary.vue` / `error.vue`）
  4. 若以上均未找到，使用通用模板并标注 `[未从代码中提取，使用通用模式]`
- 生成空态与加载三态规范

### Step 6: 生成命名规范（第5章）

- 从样式文件中提取实际采用的命名约定
- 总结 BEM 使用程度、scoped 或 module 样式方案
- 列出所有 CSS 变量/Token 命名规则

### Step 7: 生成 HTML 预览

- 使用 `scripts/generate-preview.js` 生成 `.html` 预览文件
- 同名输出到 `specs/` 目录
- 脚本接口：`node scripts/generate-preview.js <端标识> <md路径> [tokens-json路径]`
- 预览应包含：色彩展示、字阶表、组件示例、暗黑模式切换（如果代码中有暗黑主题配置）
- **失败处理：** 若 `scripts/generate-preview.js` 不存在或执行失败，跳过预览生成并提示用户，不中断整个流程

### Step 7.5: 样本输出预览（新增）

在生成完整规范前，先输出一份**样本摘要**供用户快速验证关键设计 Token 是否正确：

```markdown
## 样本预览（确认关键 Token 后继续完整生成）

### 品牌色
| 色值 | Token | 用途 |
|------|-------|------|
| #1890ff | --color-primary | 品牌色 |

### 字阶
| 级别 | 字号 | 行高 |
|------|------|------|
| body | 14px | 22px |

### 核心间距
| 模度 | 值 |
|------|----|
| md | 12px |

> 确认以上关键 Token 无误后，继续生成完整规范。
```

向用户展示样本摘要，用户确认 Token 正确后再执行 Step 3-8，降低返工率。

### Step 8: 更新索引文件

- 更新 `docs/产品设计规范/specs/README.md` 索引文件
- 若新增端，添加对应行
- 若已有则更新版本号和最后更新日期

## 6. 错误处理与边缘情况

### 6.1 变量缺失或不规范

- 降级处理：生成建议模板并标注 `[未提取到，请手动补充]`
- 不中断流程，继续生成其他章节

### 6.2 多端混合仓库

- 检测到多端代码混合时，暂停并向用户提示
- 提供选项：选择其中一个端，或分别生成
- 确保输出文件路径不冲突（不同端文件名不同）

### 6.3 组件库版本不一致

- 校验 `package.json` 中的实际安装版本与声明的框架是否匹配
- 在文档头部明确记录版本号
- 若版本差异可能影响规范，标注 `[注意：版本差异]`

### 6.4 无法获取代码上下文

- 若项目无 git 仓库，记录当前日期作为版本标识
- 若无 `package.json`，提示用户提供组件框架信息
- 若无样式变量文件，从组件样式中抽样统计，标注 `[抽样]`

## 7. 验证清单

生成完成后，输出以下验证清单供人工确认：

| # | 检查项 | 状态 |
|---|--------|------|
| 1 | 品牌色是否与设计稿一致？ | ⬜ |
| 2 | 功能色是否覆盖所有状态？ | ⬜ |
| 3 | 字体加载策略是否确定（CDN/自托管/系统字体）？参见 §2.2 字体加载方式 | ⬜ |
| 4 | 图标库授权是否合规？ | ⬜ |
| 5 | 所有 `[待确认]` 项是否已人工确认？ | ⬜ |
| 6 | 对比度不符合项是否已调整？ | ⬜ |
| 7 | 组件版本与代码实际使用的版本一致？ | ⬜ |
| 8 | 自定义组件是否全部覆盖？ | ⬜ |
| 9 | 暗黑模式色板（如有）是否已确认？ | ⬜ |
| 10 | 梯度色值（计算值）是否与设计稿一致？ | ⬜ |

## 8. 编写规范

### 8.1 格式规范

- 标题最多4级（# → ####），修订记录不参与正文编号
- 所有表格必须有表头
- 数据来源统一 `{文件路径}:{行号}`
- 未确认项用 `[待确认]`，归纳推断用 `[归纳]`，抽样统计用 `[抽样]`
- 所有流程图用 ASCII 图（不使用截图）

### 8.2 准确度要求

- 色值、字号、间距等数值与源代码完全一致
- 组件 Props 名、事件名与代码完全一致
- 版本标注：必须注明基于哪个代码版本生成

### 8.3 可追溯性

- 每个表格的值附带来源列，标注精确行号
- 自定义组件标注代码路径
- 框架默认值标注来源（框架版本号+变量名）

## 9. 交互规则

- 代码逻辑不清晰 → **停止并向用户提问确认**，不自行推断
- 多端选择 → 向用户展示可选端列表，让用户选择
- 第一次生成某一端规范 → 先出样本，让用户审核后再完整生成
- 批量确认模式：积累一批 `[待确认]` 项后一次性列出，避免频繁打断

## 10. 引用仓库

- 对应端的 references（`{端}-fe`）
- 对应端的 API references（`{端}-api`）— 用于确认后端接口与前端设计的关系
- 所有 references 路径在 opencode.json 中配置