# AntdUI Skill for Antigravity / AI Agent

这是一个为 **Google Antigravity / AI Agent** 定制打造的 **[AntdUI](https://github.com/AntdUI/AntdUI)** 专业技能（Skill）知识库，已同步至 **AntdUI `2.4.24`（支持 `.NET Framework 4.0+` 至 `.NET 10 / 11.0`）**。

> **AntdUI** 是一款基于 Ant Design 5.0 设计语言的现代 WinForms 界面库，使用纯 GDI 矢量绘图、无需图片资源、支持深浅主题与 `.NET 10` 跟随系统、高 DPI 自适应以及原生 AOT 发布。

---

## 📖 目录
- [🎯 这个 Skill 能帮你做什么？](#-这个-skill-能帮你做什么)
- [🆕 最新同步亮点（AntdUI 2.4.x）](#-最新同步亮点antdui-24x)
- [🚀 怎么在项目中使用该 Skill？](#-怎么在项目中使用该-skill)
  - [方式一：作为工作区技能使用（当前项目推荐）](#方式一作为工作区技能使用当前项目推荐)
  - [方式二：安装到全局技能（所有项目通用）](#方式二安装到全局技能所有项目通用)
  - [方式三：安装到你自己的 WinForms 项目中](#方式三安装到你自己的-winforms-项目中)
- [💡 提示词（Prompt）提问示例](#-提示词prompt提问示例)
- [📂 技能仓库文件结构](#-技能仓库文件结构)
- [📚 文档导航](#-文档导航)

---

## 🎯 这个 Skill 能帮你做什么？

当你让 AI 编写 WinForms 代码时，AI 默认往往会输出传统 WinForms 控件或编造错误的旧属性。安装或激活此 Skill 后，AI 会作为 **AntdUI 专家**，严格按照最新官方源码与文档为你生成可编译、规范的现代 WinForms 代码：

1. **纯正 Ant Design 风格**的现代化 WinForms 界面（`BaseForm` / `Window` / `BorderlessForm`、`PageHeader`、圆角、阴影、波纹与水波动画）。
2. **WinForms 标准三文件规范（强制铁律）**：创建窗体与 `UserControl` 时自动拆分为标准的 `*.cs` + `*.Designer.cs` + `*.resx` 三件套（含 `InitializeComponent()`、`Dispose()` 与 XML 资源头），直接兼容 Visual Studio 设计器。
3. **全方位自适应布局（强制铁律）**：拒绝死板固定坐标，正确使用 `Dock`、`Anchor`、`GridPanel`（`Span` 栅格语法）、`FlowPanel`、`StackPanel`、`VirtualPanel`、`DockPanel` 与 `AutoScroll`。
4. **高分屏（DPI）硬件级自适应**：覆盖 `ApplicationHighDpiMode` / `PerMonitorV2`、`TextRenderingHighQuality`、`SetCorrectionTextRendering`、AntdUI `2.2.10+` 设计器自适应与 `DpiMode.Compatible`。
5. **全量 60+ 控件精准 API**：彻底对齐最新源码与官方文档（修正了旧版 `WindowBar` 移除、`Select.SelectedValue`、`Progress.Value (0F-1F)`、`GridPanel.Span`、`SvgDb` 图标字符串传入方式等；按 2.4.24 修正 `Column` 无 `GetValue/SetValue`、`SelectMultiple.Items` 为 `BaseCollection`、`Notification.Config` 构造签名、`TMode` 枚举、`PageHeader` 用 `ColorScheme` 等）。
6. **内置 SVG 图标与 `.NET 10` 跟随系统深色模式**代码（`Style.SetPrimary` 智能色卡、`Application.SetColorMode(SystemColorMode.System)`）。
7. **企业级实战模板（18 大场景 + 标准三文件骨架）**：CRUD、行级 `EditableTable`、`Chart` / `AxisChart` 图表、`Markdown` + `ChatList` AI 流式对话、`Descriptions` + `Statistic` 看板、`TreeSelect` 树形下拉、`Table` 列宽/行列拖拽事件、`AntItem` AOT 零反射绑定等。

---

## 🆕 最新同步亮点（AntdUI 2.4.x）

* **窗口与标题栏**：`WindowBar` 已移除并由 `PageHeader`（支持 `ShowButton`、`DragMove`、`Loading`）替代；窗口基类废弃 `Dark` 属性，统一改用 `Mode = TAMode.Auto / Light / Dark`。
* **2.4.24 新增**：`AxisChart` 数值坐标图（线性/log10/log2 坐标、优先数系刻度、折线/注释/选择十字线）、`TreeSelect` / `TreeSelectMultiple` 树形下拉（2.4.23+，支持搜索与 `LoadData` 异步加载）；`Table` 新增 `ColumnWidthChanged` 与 `RowBeginDragging`/`RowEndDragging`/`ColumnBeginDragging`/`ColumnEndDragging`；`Config` 新增 `ApplicationThreadException`、`BorderHighPrecision`；`Modal` 支持自定义宽度；`SelectMultiple` 重构并支持 `SelectItem.Sub` 多层级、`MaxTagCount`/`MaxTagTextLength`/`TagPlaceholder` 等标签属性；`Battery`/`Alert`/`LabelLed`/`Switch` 新增 `AutoSize`；`Steps` 新增 `Type`（Dot/Milestone）与 `TitlePlacement`；`Descriptions` 支持 Badge Processing 动画；`Tree` 支持拖拽（`Draggable`/`Drop`/`DropDone`）。
* **新增数据与可视化控件**：`Chart`（16 种图表）、`Markdown`（支持流式追加 `Append`/`CompleteStreaming` 与代码高亮）、`ChatList` / `MsgList`、`EditableTable`（行级编辑校验）、`Descriptions`、`Statistic`（内嵌折线/饼图）。
* **新增布局与导航控件**：`VirtualPanel`（虚拟化瀑布流/卡片）、`DockPanel`（多窗格停靠持久化）、`Ribbon`、`OutlookBar`、`Collapse` / `CollapseGroup`。
* **新增录入与反馈控件**：`SelectMultiple`、`SelectNumber`、`SliderRange`、`PuzzleCaptcha`、`HyperlinkLabel` / `HyperlinkCheckbox`、`LabelLed` / `LabelTime`、`Tour`、`Watermark`、`UploadDragger`、`ContextMenuStrip`、`Battery` / `Signal` / `Shield`、`Preview` / `Image3D`。
* **框架与主题升级**：支持 `.NET 11.0`、`NET 10` 原生系统颜色模式联动及无 `WinFormsComInterop` 的内置 AOT；`Table` AOT 零反射绑定使用 `AntItem[]` / `AntList<T>`（`Column` 无 `GetValue/SetValue`）。

---

## 🚀 怎么在项目中使用该 Skill？

### 方式一：作为工作区技能使用（当前项目推荐）

该仓库根目录下的结构为：
```text
.agents/
└── skills/
    └── antdui/
        ├── SKILL.md
        └── references/
```

在 Antigravity 中直接打开包含 `.agents/skills/antdui` 的仓库根目录（如 `Antd-Skill/`，注意不要只打开外层父目录）作为工作区，AI 在回答与 **AntdUI / WinForms / Ant Design 桌面端** 相关的问题时，就会**自动激活**该技能。

### 方式二：安装到全局技能（所有项目通用）

如果你希望在任何工作区中，AI 都能随时自动调用该技能，请将 `antdui` 文件夹复制到 Antigravity 全局配置目录 **`~/.gemini/config/skills/antdui`**：

- **Windows（PowerShell）**：
  ```powershell
  $target = "$env:USERPROFILE\.gemini\config\skills\antdui"
  New-Item -ItemType Directory -Force -Path (Split-Path $target) | Out-Null
  Copy-Item -Recurse -Force ".agents\skills\antdui" $target
  ```
- 复制完成后，无论你在哪个项目目录与 AI 对话，AI 都能自动发现并调用此技能。

### 方式三：安装到你自己的 WinForms 项目中

如果你要在新的或已有的 WinForms 工程里引入该 Skill：
1. 把本仓库的 `.agents` 文件夹直接复制到你的 WinForms 解决方案根目录下（与 `.git` 同级）。
2. 提交到你的 Git 仓库即可与团队成员共享。

---

## 💡 提示词（Prompt）提问示例

你可以直接对 AI 提出如下需求，AI 会自动依据 Skill 知识库生成规范的最新 AntdUI 代码：

### 示例 1：创建现代化登录窗口
> *"帮我用 AntdUI 编写一个现代风格的登录窗口，要求继承 Window，包含账号、密码输入框（带前缀图标）、记住密码、圆角主色登录按钮，并加入空值验证和 Message 提示。"*

### 示例 2：行级可编辑表格（EditableTable）
> *"用 AntdUI 的 EditableTable 帮我写一个员工信息行级编辑表格，支持新增行、复制行、内置编辑/保存/取消/删除操作列，并对姓名必填、年龄范围和角色下拉进行校验。"*

### 示例 3：AI 流式对话界面（ChatList + Markdown）
> *"用 AntdUI 编写一个支持 AI 流式逐字输出的聊天窗口，使用 ChatList 或 Markdown 控件实时渲染代码块和表格。"*

### 示例 4：自适应响应式后台布局（防止窗体缩放变形）
> *"帮我设计一个 AntdUI 运营数据中台：顶部用 PageHeader 做标题栏，左侧 Menu 在窗口小于 768px 时自动折叠，中间 GridPanel 统计卡片随宽度自动调整 Span 列数，下方 Table 使用 ColumnsMode.Fill 自适应铺满，并集成 Chart 趋势图。"*

### 示例 5：.NET 10 系统深浅色联动与 AOT 发布
> *"如何在 .NET 10 WinForms 项目中让 AntdUI 跟随 Windows 深浅色自动切换，并配置 Table 的 AOT 零反射绑定？"*

---

## 📂 技能仓库文件结构

```text
Antd-Skill/
├── README.md                                  # 🏠 仓库首页与使用教程（本文档）
└── .agents/
    └── skills/
        └── antdui/
            ├── SKILL.md                       # ⚡ 技能主入口（快速参考、自适应铁律、速查表）
            └── references/
                ├── adaptation.md              # 📐 自适应与响应式布局完全指南（DPI+窗口缩放）
                ├── controls.md                # 📖 全控件属性清单（60+ 控件参数、方法与枚举）
                └── patterns.md                # 🛠️ 18 大实用场景完整可运行模板
```

---

## 📚 文档导航

- [查看技能主定义与速查 (SKILL.md)](.agents/skills/antdui/SKILL.md)
- [查看自适应与响应式完全指南 (references/adaptation.md)](.agents/skills/antdui/references/adaptation.md)
- [查看所有控件详细属性 (references/controls.md)](.agents/skills/antdui/references/controls.md)
- [查看企业级场景代码模板 (references/patterns.md)](.agents/skills/antdui/references/patterns.md)
- [AntdUI 官方源码仓库 (GitHub)](https://github.com/AntdUI/AntdUI)
