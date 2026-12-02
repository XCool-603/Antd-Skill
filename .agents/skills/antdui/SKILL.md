---
name: antdui
description: >-
  AntdUI WinForms UI 组件库的专家技能（同步至 AntdUI 2.4.21+ / .NET 4.0~11.0）。当用户需要使用 AntdUI（基于 Ant Design 的 WinForms 界面库）开发桌面应用程序时激活此技能。
  包括：安装配置、全部 60+ 控件使用（Table/EditableTable/Chart/Markdown/ChatList/Descriptions/Statistic/DockPanel/VirtualPanel/SelectMultiple/PageHeader 等）、主题定制与 .NET 10 跟随系统、自适应表单与栅格布局、SVG 图标、DPI 适配、AOT 发布等全部功能。
  Use this skill when the user asks about AntdUI controls, WinForms UI with Ant Design style,
  building desktop applications, configuring themes, using SVG icons, DPI adaptation, or publishing AOT with AntdUI library.
---

# AntdUI WinForms 界面库

基于 [Ant Design](https://ant-design.antgroup.com/components/overview-cn) 设计语言的现代 WinForms UI 界面库，采用纯 GDI 矢量绘图，无需图片资源，全面支持深浅主题、高 DPI 与原生 AOT，支持 `.NET Framework 4.0+` 至 `.NET 10 / 11.0`。

- **官方仓库**：https://github.com/AntdUI/AntdUI
- **NuGet 包**：`AntdUI`
- **协议**：Apache 2.0
- **QQ 群**：328884096

---

## 🚀 快速开始

### 安装

```powershell
# NuGet PM 命令
Install-Package AntdUI

# dotnet CLI
dotnet add package AntdUI
```

### Program.cs 基础配置（DPI 适配、高质量渲染与主题）

```csharp
[STAThread]
static void Main()
{
    // ① .NET 10+ 跟随系统颜色模式（必须在首次访问 AntdUI.Config 之前调用！）
    // Application.SetColorMode(SystemColorMode.System);

    // ② DPI 适配（.NET 6+ 推荐在 .csproj 设置 <ApplicationHighDpiMode>PerMonitorV2</ApplicationHighDpiMode> 并调用 ApplicationConfiguration.Initialize()）
    Application.SetHighDpiMode(HighDpiMode.PerMonitorV2);
    Application.EnableVisualStyles();
    Application.SetCompatibleTextRenderingDefault(false);

    // ③ 开启高质量抗锯齿文字与字体垂直居中修正
    AntdUI.Config.TextRenderingHighQuality = true;
    AntdUI.Config.SetCorrectionTextRendering("Microsoft YaHei UI", "宋体");

    // ④ 颜色模式与品牌主题（可选）
    AntdUI.Config.Mode = AntdUI.TMode.Light; // TMode 只有 Light / Dark；跟随系统用窗口的 Mode = TAMode.Auto
    AntdUI.Style.SetPrimary(Color.FromArgb(22, 119, 255)); // 自动生成悬停/按下等完整色卡
    AntdUI.Config.Theme()
        .Light("#ffffff", "#000000")
        .Dark("#141414", "#ffffff");

    Application.Run(new MainForm());
}
```

> ⚠️ **注意**：`WindowBar` 控件已被官方移除，请统一使用 `AntdUI.PageHeader`（设置 `ShowButton = true` 和 `DragMove = true`）作为自定义标题栏。

---

## 🏗️ WinForms 标准三文件工程规范（铁律）

> **每次创建新窗体（`Window` / `BaseForm` / `BorderlessForm`）或自定义控件（`UserControl`）时，必须生成标准的 WinForms 三件套文件，严禁只写单个 `.cs` 文件并在 `BuildUI()` 中硬编码全部界面！**（仅当用户明确要求单文件代码片段/最小演示时例外。）

每个页面或窗体必须包含以下 3 个文件（以 `MainForm` 为例，命名空间保持一致）：

| 文件 | 职责 | 关键要求 |
|:---|:---|:---|
| `MainForm.cs` | 业务逻辑、事件处理、数据绑定、动态刷新 | `public partial class MainForm : AntdUI.Window`，第一行定义的类必须是该窗体/控件本身（否则 VS 设计器报错）；构造函数调用 `InitializeComponent();` |
| `MainForm.Designer.cs` | 静态控件树、布局属性、`InitializeComponent()`、`Dispose` | `partial class MainForm`，包含 `IContainer components`、`Dispose(bool)`、`#region Windows 窗体设计器生成的代码`、`SuspendLayout()` / `ResumeLayout(false)` / `PerformLayout()` 与字段声明 |
| `MainForm.resx` | WinForms 标准资源文件 | 包含标准 `microsoft-resx` 2.0 XML 头，确保 Visual Studio 自动嵌套文件并可正常打开可视化设计器 |

> **布局与数据分离原则**：
> - 窗口静态骨架（`PageHeader`、`Menu`、`Panel`、`GridPanel`、`Table`、`Pagination`、`Button`、`Input` 及其 `Dock` / `Anchor` / `Span` / `Padding` / `Margin` / `Name`）放在 `*.Designer.cs` 的 `InitializeComponent()` 中。
> - 运行时动态数据（`Table.Columns` 复杂委托/`DataSource` 绑定、`ChartDataset`、网络请求、`Modal`/`Drawer`/`Message` 交互）放在 `*.cs` 中（构造函数 `InitializeComponent()` 之后或 `Load` 事件中）。
> - 详细三文件完整模板（含标准 `.resx` XML 内容与 `.csproj` 配置）见 → [常用场景代码模板 · 标准三文件规范](./references/patterns.md#0-winforms-标准三文件模板cs--designercs--resx)。

---

## ⚡ 核心设计铁律：必须做到自适应！

> **无论用户提出何种界面开发需求，生成的代码必须做到自适应（DPI 自适应 + 窗口/分辨率自适应）**。
> 详见 [自适应与响应式布局完全指南](./references/adaptation.md)。

1. **必须继承 AntdUI 窗口基类**：
   - 所有主窗口与子窗口**必须继承 `AntdUI.BaseForm`**（或 `AntdUI.Window`、`AntdUI.BorderlessForm`），不要直接继承原生 `System.Windows.Forms.Form`。基类已默认开启 `AutoHandDpi = true`，通过 `Mode`（`TAMode.Auto / Light / Dark`）自动响应主题切换（⚠️ `Dark` 属性已过时，请使用 `Mode`）。
2. **严禁硬编码绝对坐标**：
   - **禁止** `Location = new Point(120, 240)` 这类固定像素坐标。
   - **必须**使用 `Dock`（`DockStyle.Fill / Top / Left / Bottom`）、`Anchor`、`Margin`、`Padding` 实现控件随窗口拉伸自动伸缩。
3. **AntdUI 弹性布局容器选型**：
   - **表单/卡片栅格**：使用 `AntdUI.GridPanel`，通过 **`Span` 字符串**划分行列（如 `Span = "50% 50%;50% 50%"` 或 `"36:50% 50%"`，用 `;` 分行、空格分列）。
   - **流式标签/按钮排版**：使用 `AntdUI.FlowPanel`（自动流式折行，通过 `Align = TAlignFlow.LeftCenter` 和 `Gap` 控制对齐与间距）。
   - **工具栏/线性堆叠**：使用 `AntdUI.StackPanel`（`Vertical = false/true`、`Gap`、`ItemSize`）。
   - **大量卡片/瀑布流**：使用 `AntdUI.VirtualPanel`（`Wrap = true`、`Waterfall = true`，虚拟化渲染 `VirtualItem`）。
   - **IDE 多面板停靠**：使用 `AntdUI.DockPanel`；**左右/上下可拖拽切分**：使用 `AntdUI.Splitter`（继承 `SplitContainer`，支持 `Orientation`、`SplitterDistance`、`CollapsePanel`）。
4. **工作区内容防溢出滚动（AutoScroll）**：
   - 中间主体容器（`DockStyle.Fill`）建议开启 `AutoScroll = true`，保证小窗口或低分辨率屏幕下不会裁切内容。
5. **表格列宽自适应（`ColumnsMode.Fill`）**：
   - `Table` / `EditableTable` 设置 `AutoSizeColumnsMode = AntdUI.ColumnsMode.Fill`，让未固定列铺满表格宽度；仅在 ID、状态、操作等列设置 `Width = "80"`（字符串）和 `Fixed = true`。
6. **响应式断点监听**：
   - 监听窗体 `SizeChanged`：窗口宽度 `< 768` 时自动 `menu.Collapsed = true`，并将 `GridPanel.Span` 从多列（如 `"33.3% 33.3% 33.3%"`）切换为单列（`"100%"`）。

---

## 📐 控件分类总览

| 分类 | 控件 |
|:---|:---|
| **通用** | `Button`, `ButtonShadow`, `FloatButton` |
| **布局** | `Divider`, `StackPanel`, `FlowPanel`, `GridPanel`, `VirtualPanel`, `Splitter`, `DockPanel` |
| **导航** | `Breadcrumb`, `Dropdown`, `Menu`, `PageHeader`（替代已移除的 `WindowBar`）, `TabHeader`, `Pagination`, `Steps`, `OutlookBar`, `Ribbon` |
| **数据录入** | `Checkbox`, `HyperlinkCheckbox`, `ColorPicker`, `DatePicker`, `DatePickerRange`, `Input`, `InputNumber`, `Radio`, `Rate`, `Select`, `SelectMultiple`, `SelectNumber`, `Slider`, `SliderRange`, `Switch`, `TimePicker`, `Transfer`, `UploadDragger`, `PuzzleCaptcha` |
| **数据展示** | `Avatar`, `Badge`, `Calendar`, `Carousel`, `Collapse`, `CollapseGroup`, `Descriptions`, `Statistic`, `Chart`, `Markdown`, `ChatList`, `MsgList`, `Label`, `LabelTime`, `LabelLed`, `HyperlinkLabel`, `Image3D`, `Preview`, `ImagePreview`, `Segmented`, `Table`, `EditableTable`, `Tag`, `Timeline`, `Tooltip`, `Tree`, `Tour` |
| **反馈** | `Alert`, `Drawer`, `Message`, `Modal`, `Notification`, `Progress`, `Spin`, `Watermark` |
| **窗体与菜单** | `BaseForm`, `Window`, `BorderlessForm`, `ContextMenuStrip` |

> 完整属性、方法、事件参见 → [references/controls.md](./references/controls.md)

---

## 🎨 主题与全局配置

### 颜色模式与 .NET 10 系统联动

```csharp
AntdUI.Config.Mode = AntdUI.TMode.Light;   // 浅色
AntdUI.Config.Mode = AntdUI.TMode.Dark;    // 深色

// 跟随系统：TMode 里没有 Auto（2.4.21 / 2.4.22 实测都只有 Light、Dark）。
// Auto 在 TAMode 上，只用于窗口基类（BaseForm / Window / BorderlessForm）：
//     public partial class MainForm : AntdUI.BaseForm { public MainForm() { Mode = AntdUI.TAMode.Auto; } }
bool isDark = AntdUI.Config.IsDark;

// .NET 10+ 跟随 Windows 深浅色：必须在首次访问 AntdUI.Config 之前调用
// Application.SetColorMode(SystemColorMode.System);
```

### 品牌色与窗体级主题配置

```csharp
// 自动计算生成完整色彩体系（含悬浮/按下等派生色）
AntdUI.Style.SetPrimary(Color.FromArgb(0, 173, 154));

// 或通过配置文件字典批量加载
AntdUI.Style.LoadCustom(new Dictionary<string, string>
{
    { "Primary", "#1677FF" },
    { "Success", "#52C41A" },
    { "Warning", "#FAAD14" },
    { "Error",   "#F5222D" },
});

// 在 BaseForm / Window / BorderlessForm 中定制主题切换联动
Theme()
    .Dark("#141414", "#ffffff")
    .Light("#ffffff", "#000000")
    .Header(pageHeader, Color.FromArgb(245, 245, 245), Color.FromArgb(31, 31, 31))
    .Button(btnTheme)
    .FormBorderColorPrimary();
```

### 动画、阴影与触屏/键盘配置

```csharp
AntdUI.Config.Animation = true;
AntdUI.Config.DisableAnimation("Button"); // 按控件类型禁用动画
AntdUI.Config.ShadowEnabled = true;
AntdUI.Config.ShowInWindow = true;        // Message / Notification 在窗口内弹出
AntdUI.Config.TouchKeyboard = AntdUI.TouchKeyboardMode.Accessibility; // Disabled / Accessibility / OpenOsk
```

---

## 🪟 窗体（Form）与标题栏

```csharp
using AntdUI;

// 可选基类：AntdUI.BaseForm / AntdUI.Window（隐藏系统标题栏的原生无边框窗口） / AntdUI.BorderlessForm（GDI 阴影无边框）
public partial class MainForm : AntdUI.Window
{
    public MainForm()
    {
        InitializeComponent();
        Mode = AntdUI.TAMode.Auto; // 跟随全局主题（勿使用已过时的 Dark 属性）

        var header = new AntdUI.PageHeader
        {
            Dock = DockStyle.Top,
            Height = 44,
            Text = "应用标题",
            ShowIcon = true,
            ShowButton = true, // 显示最小化/最大化/关闭按钮
            DragMove = true,   // 支持拖拽窗口
            DividerShow = true,
        };
        Controls.Add(header);
    }
}
```

---

## 🧩 核心控件正确写法速查

### Button 按钮

```csharp
var btn = new AntdUI.Button
{
    Text = "提交",
    Type = AntdUI.TTypeMini.Primary, // Default / Primary / Success / Error / Warn / Info
    Shape = AntdUI.TShape.Default,   // Default / Round / Circle
    Radius = 6,
    WaveSize = 4,
    Ghost = false,
    Loading = false,
    IconSvg = "CheckOutlined",       // 直接传内置 Ant Design 图标名或 <svg> 字符串
};
btn.Click += (s, e) => AntdUI.Message.success(this, "提交成功");
```

### Input 输入框

```csharp
var input = new AntdUI.Input
{
    PlaceholderText = "请输入用户名",
    PrefixSvg = "UserOutlined",
    AllowClear = true,
    Radius = 6,
    Status = AntdUI.TType.None,        // None / Success / Info / Warn / Error
    Variant = AntdUI.TVariant.Outlined // Outlined / Underlined
};

var pwd = new AntdUI.Input
{
    PlaceholderText = "请输入密码",
    PrefixSvg = "LockOutlined",
    UseSystemPasswordChar = true,
    PasswordCopy = false,
};

var memo = new AntdUI.Input
{
    Multiline = true,
    WordWrap = true,
    AcceptsEnter = true,
    AutoScroll = true,
    Height = 120,
};
```

### Select & SelectMultiple 下拉选择

```csharp
var select = new AntdUI.Select
{
    PlaceholderText = "请选择",
    AllowClear = true,
    MaxCount = 6,
    Placement = AntdUI.TAlignFrom.BL,
};
select.Items.Add(new AntdUI.SelectItem("选项一", "1").SetIcon("AppstoreOutlined"));
select.Items.Add(new AntdUI.DividerSelectItem());
select.Items.Add(new AntdUI.SelectItem("选项二", "2"));
select.SelectedValueChanged += (s, e) => Console.WriteLine(e.Value);

// 多选下拉（SelectMultiple）
var multi = new AntdUI.SelectMultiple
{
    PlaceholderText = "请选择标签",
    CheckMode = true,
    MaxChoiceCount = 5,
};
multi.Items = new object[] { "C#", "WinForms", "AntdUI", "AOT" };
multi.SelectedValueChanged += (s, e) => Console.WriteLine(string.Join(",", e.Value));
```

### Table & EditableTable 表格

```csharp
var table = new AntdUI.Table
{
    Dock = DockStyle.Fill,
    Bordered = true,
    FixedHeader = true,
    AutoSizeColumnsMode = AntdUI.ColumnsMode.Fill,
    ShowTip = true,
    EditMode = AntdUI.TEditMode.None,
};

table.Columns = new AntdUI.ColumnCollection
{
    new AntdUI.Column("Id", "ID") { Width = "60", Fixed = true, Align = AntdUI.ColumnAlign.Center },
    new AntdUI.Column("Name", "姓名") { Width = "150" },
    new AntdUI.Column("Status", "状态") { Width = "100" },
    new AntdUI.Column("Action", "操作") { Width = "140", Fixed = true },
};

// 推荐使用 BindingList<T> + table.Binding(list) 自动响应增删刷新
table.DataSource = myDataList;
table.CellClick += (s, e) => Console.WriteLine($"行:{e.RowIndex} 列:{e.ColumnIndex}");
table.CellButtonClick += (s, e) => Console.WriteLine($"点击按钮:{e.Btn.Text}");
```

### Modal / Message / Notification / Drawer / Spin

```csharp
// ① Modal（支持同步与异步 OnOkAsync）
var res = AntdUI.Modal.open(new AntdUI.Modal.Config(this, "确认删除", "此操作不可恢复，确认吗？")
{
    OkType = AntdUI.TTypeMini.Error,
    OkText = "删除",
    CancelText = "取消",
    Icon = AntdUI.TType.Warn,
    CloseIcon = true,
});

// ② Message（AutoClose 单位为秒，0 为不自动关闭）
AntdUI.Message.success(this, "操作成功");
AntdUI.Message.loading(this, "处理中...", async cfg =>
{
    await DoWorkAsync();
    cfg.OK("处理完成");
});

// ③ Notification（Align 控制弹出位置，AutoClose 单位为秒）
AntdUI.Notification.open(new AntdUI.Notification.Config(this, "上传成功", "文件已上传")
{
    Icon = AntdUI.TType.Success,
    Align = AntdUI.TAlignFrom.TR,
    AutoClose = 5,
});

// ④ Drawer（宽度/高度通过内容控件的 Size 控制）
var panel = new Panel { Width = 400 };
AntdUI.Drawer.open(new AntdUI.Drawer.Config(this, panel)
{
    Align = AntdUI.TAlignMini.Right,
    MaskClosable = true,
    Padding = 24,
    Dispose = true,
});

// ⑤ Spin（异步任务自动遮罩并在结束后自动关闭）
await AntdUI.Spin.open(this, "正在加载...", async cfg =>
{
    var data = await FetchDataAsync();
    this.Invoke(() => table.DataSource = data);
});
```

### Menu / Tree / Tabs

```csharp
// Menu
var menu = new AntdUI.Menu { Dock = DockStyle.Left, Width = 220, Unique = true, Indent = true };
menu.Items.Add(new AntdUI.MenuItem("首页", "HomeOutlined"));
var sys = new AntdUI.MenuItem("系统管理", "SettingOutlined");
sys.Sub.Add(new AntdUI.MenuItem("用户管理"));
menu.Items.Add(sys);
menu.SelectChanged += (s, e) => Console.WriteLine(e.Value.Text);

// Tree
var tree = new AntdUI.Tree { Dock = DockStyle.Left, Width = 220, Checkable = true };
var root = new AntdUI.TreeItem("根节点") { Expand = true, IconSvg = "FolderOutlined" };
root.Sub.Add(new AntdUI.TreeItem("子节点1") { IconSvg = "FileOutlined" });
tree.Items.Add(root);
tree.SelectChanged += (s, e) => Console.WriteLine(e.Item?.Text);

// Tabs
var tabs = new AntdUI.Tabs { Dock = DockStyle.Fill, Alignment = TabAlignment.Top };
var page1 = new AntdUI.TabPage { Text = "首页", IconSvg = "HomeOutlined" };
var page2 = new AntdUI.TabPage { Text = "设置", IconSvg = "SettingOutlined" };
tabs.Pages.Add(page1);
tabs.Pages.Add(page2);
tabs.SelectedIndexChanged += (s, e) => Console.WriteLine(tabs.SelectedTab?.Text);
```

---

## 🦜 SVG 图标（SvgDb 与内置名称）

AntdUI 的 `SvgExtend` 支持 3 种 SVG 传入方式（直接赋给 `IconSvg` / `ImageSvg` / `PrefixSvg` / `SuffixSvg`）：

1. **直接传内置 Ant Design 图标名称字符串**（自动从 `AntdUI.SvgDb.Custom` 查找）：
   ```csharp
   btn.IconSvg = "SearchOutlined";
   menuItem.IconSvg = "HomeOutlined";
   input.PrefixSvg = "UserOutlined";
   ```
2. **使用 `AntdUI.SvgDb` 静态常量**（如 `SvgDb.IcoSuccess`、`SvgDb.IcoInfo`、`SvgDb.IcoWarn`、`SvgDb.IcoError`、`SvgDb.IcoClose`、`SvgDb.IcoDate`、`SvgDb.IcoTime`、`SvgDb.IcoLeft`、`SvgDb.IcoRight`、`SvgDb.IcoAppClose` 等）。
3. **传入完整 `<svg>...</svg>` 字符串或 `data:image/svg+xml;base64,...` 字符串**（自定义 SVG 注意移除会覆盖配色的固定 `fill` 属性）。

---

## 🦺 AOT 发布

- **`.NET 10.0+`**：WinForms 已内置 AOT 支持，**无需**引用 `WinFormsComInterop`，只需在 `.csproj` 中设置 `<PublishAot>true</PublishAot>`。
- **`.NET 9.0 及以下**：需引入 `WinFormsComInterop` 并在 `.csproj` 配置 `<_SuppressWinFormsTrimError>true</_SuppressWinFormsTrimError>`、`<BuiltInComInteropSupport>true</BuiltInComInteropSupport>`、`<PublishAot>true</PublishAot>`。
- **`Table` AOT 绑定**：避免反射，推荐通过 `Column` 的 `GetValue` / `SetValue` 委托绑定，或实体类继承 `NotifyProperty` 并配合源生成 JSON 序列化（`JsonSerializerContext`）。

---

## 📚 参考资料

- [自适应与响应式布局完全指南](./references/adaptation.md) — DPI 缩放适配、`GridPanel.Span` / `FlowPanel` / `StackPanel` / `VirtualPanel` / `DockPanel` 与响应式断点
- [控件完整属性参考](./references/controls.md) — 全部 60+ 控件（含 `Chart`、`Markdown`、`ChatList`、`EditableTable`、`Descriptions`、`Statistic`、`SelectMultiple`、`Ribbon`、`OutlookBar` 等）属性、方法与枚举
- [常用场景代码模板](./references/patterns.md) — 15 个可运行业务模板（登录、后台骨架、CRUD、EditableTable、Chart、AI 流式 Markdown 对话、AOT 绑定等）
- [官方中文文档](https://github.com/AntdUI/AntdUI/blob/main/doc/wiki/zh/Home.md) ・ [更新日志](https://github.com/AntdUI/AntdUI/blob/main/doc/wiki/zh/UpdateLog.md) ・ [枚举参考](https://github.com/AntdUI/AntdUI/blob/main/doc/wiki/zh/Control/Enum.md)
