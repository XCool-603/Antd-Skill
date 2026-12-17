# AntdUI 自适应与响应式布局完全指南

在 WinForms 开发中，“自适应”包含两大关键维度：
1. **DPI 硬件自适应**：高分屏（1080P/2K/4K）、系统缩放（125%、150%、200%）、多显示器不同 DPI 拖拽不模糊、文字不发虚、组件不重叠。
2. **窗口与屏幕尺寸自适应**：用户随意拉伸窗口、最大化、最小化、分屏或在不同分辨率屏幕上运行时，界面元素自动伸缩、按比例分布、流式换行，杜绝空白溢出或内容被截断。

---

## 目录
- [一、强制执行的自适应设计铁律](#一强制执行的自适应设计铁律)
- [二、高 DPI 硬件级自适应配置](#二高-dpi-硬件级自适应配置)
- [三、窗口与分辨率自适应机制](#三窗口与分辨率自适应机制)
- [四、AntdUI 专用自适应容器选型与实践](#四antdui-专用自适应容器选型与实践)
- [五、Table 表格列宽与数据自适应](#五table-表格列宽与数据自适应)
- [六、响应式断点（Responsive Breakpoints）](#六响应式断点responsive-breakpoints)
- [七、弹窗与抽屉（Modal & Drawer）自适应](#七弹窗与抽屉modal--drawer自适应)
- [八、完整自适应响应式界面实战代码](#八完整自适应响应式界面实战代码)

---

## 一、强制执行的自适应设计铁律

在编写任何 AntdUI 界面代码时，必须遵守以下规范：

| 规范项 | ❌ 严禁做法 | ✅ 正确做法 |
| :--- | :--- | :--- |
| **窗体继承** | 继承原生 `System.Windows.Forms.Form` | **必须继承 `AntdUI.BaseForm` / `AntdUI.Window` / `AntdUI.BorderlessForm`** |
| **标题栏控件** | 使用已移除的 `WindowBar` | **使用 `AntdUI.PageHeader`**（设置 `ShowButton = true`、`DragMove = true`） |
| **控件定位** | 硬编码绝对坐标 `Location = new Point(120, 350)` | 使用 `Dock`、`Anchor`、`Margin`、`Padding` 及布局容器 |
| **控件尺寸** | 随意给内部控件定死绝对像素宽度 | 父级使用 `DockStyle.Fill`，宽度由容器自适应填充 |
| **内容超长** | 固定面板尺寸，超出部分被直接裁切截断 | 主工作区容器设置 `AutoScroll = true` 自动出滚动条 |
| **栅格与排版** | 编造 `GridPanel.Column` 或手工算坐标 | 使用 `GridPanel.Span`（如 `"50% 50%;50% 50%"`）、`FlowPanel`、`StackPanel` |
| **表格排版** | 所有列写死固定 Width，窗体放大后右侧空白 | 设置 `AutoSizeColumnsMode = ColumnsMode.Fill`，仅在 ID/操作列设 `Fixed = true` |
| **字体渲染** | 默认 GDI 渲染导致高 DPI 下边缘发虚 | 开启 `AntdUI.Config.TextRenderingHighQuality = true` |

---

## 二、高 DPI 硬件级自适应配置

### 1. 窗体基类开启 DPI 处理
`AntdUI.BaseForm`、`AntdUI.Window` 与 `AntdUI.BorderlessForm` 内置了完整的 DPI 缩放逻辑：
```csharp
public partial class MainForm : AntdUI.Window
{
    public MainForm()
    {
        InitializeComponent();
        // BaseForm 默认即为 true，在窗口创建及跨屏 DPI 变化时自动缩放
        this.AutoHandDpi = true;
    }
}
```

### 2. 入口程序与项目配置

#### .NET 6 / 8 / 9 / 10 / 11 推荐配置：
在 `.csproj` 中声明：
```xml
<PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net10.0-windows</TargetFramework>
    <UseWindowsForms>true</UseWindowsForms>
    <ApplicationHighDpiMode>PerMonitorV2</ApplicationHighDpiMode>
</PropertyGroup>
```

`Program.cs` 配置：
```csharp
internal static class Program
{
    [STAThread]
    static void Main()
    {
        // .NET 10+ 跟随系统浅色/深色（必须在首次访问 AntdUI.Config 之前调用）
        // Application.SetColorMode(SystemColorMode.System);

        ApplicationConfiguration.Initialize(); // 内部自动应用 ApplicationHighDpiMode

        // 若未用 ApplicationConfiguration.Initialize()，需在创建窗体前显式调用：
        // Application.SetHighDpiMode(HighDpiMode.PerMonitorV2);

        // 开启 AntdUI 高质量抗锯齿字体渲染与常见字体垂直居中修正
        AntdUI.Config.TextRenderingHighQuality = true;
        AntdUI.Config.SetCorrectionTextRendering("Microsoft YaHei UI", "宋体");

        Application.Run(new MainForm());
    }
}
```

#### .NET Framework (4.7+) 配置：
在 `App.config` 中声明 `PerMonitorV2`（同时建议在 `app.manifest` 声明 `<supportedOS Id="{8e0f7a12-bfb3-4fe8-b9a5-48fd50a15a9a}" />`）：
```xml
<configuration>
  <System.Windows.Forms.ApplicationConfigurationSection>
    <add key="DpiAwareness" value="PerMonitorV2" />
  </System.Windows.Forms.ApplicationConfigurationSection>
</configuration>
```

### 3. VS 设计器缩放说明
- **AntdUI 2.2.10 及以上**：已适配 `AutoScaleMode.Dpi` 和 `AutoScaleMode.Font`，可直接在当前系统 DPI 下设计窗体，无需强制 100% 缩放。
- **AntdUI 2.2.10 以下或旧项目兜底**：可在 `.csproj` 添加 `<ForceDesignerDPIUnaware>true</ForceDesignerDPIUnaware>`，或清理 `.Designer.cs` 中异常的 `AutoScaleDimensions`。

### 4. 运行时 DPI 兼容模式与手工换算
```csharp
// 当特殊环境下需要整体 Scale 缩放兜底时：
AntdUI.Config.DpiMode = AntdUI.DpiMode.Compatible;

// 获取当前全局 DPI 缩放倍率（1=100%, 1.25=125%, 1.5=150%）
float dpi = AntdUI.Config.Dpi;
int scaledGap = (int)(16 * AntdUI.Config.Dpi);

// 或手动覆盖/恢复全局 DPI（一般无需修改）
// AntdUI.Config.SetDpi(1.5F);
// AntdUI.Config.SetDpi(null);
```

---

## 三、窗口与分辨率自适应机制

### 1. 经典三段式 / 左右式自适应骨架（Dock 体系）

在根窗体或主页面中，使用 `DockStyle` 划分互不干扰的自适应区域（**注意添加顺序：先 `Fill`，后 `Left/Right/Top/Bottom`**，或使用 `Controls.Add` 倒序排列）：

```csharp
// 顶部标题栏（替代已移除的 WindowBar）：Top（高度固定，宽度 100% 自适应）
var header = new AntdUI.PageHeader
{
    Dock = DockStyle.Top,
    Height = 46,
    Text = "业务管理系统",
    ShowIcon = true,
    ShowButton = true, // 自带最小化/最大化/关闭按钮
    DragMove = true,   // 支持拖拽移动窗口
    DividerShow = true,
};

// 底部状态/分页栏：Bottom
var footer = new AntdUI.Pagination
{
    Dock = DockStyle.Bottom,
    Height = 44,
};

// 左侧导航菜单：Left
var leftNav = new AntdUI.Menu
{
    Dock = DockStyle.Left,
    Width = 220,
};

// 中间工作区：Fill（占据剩余全部空间，开启 AutoScroll 防小屏截断）
var contentPanel = new AntdUI.Panel
{
    Dock = DockStyle.Fill,
    AutoScroll = true,
    Radius = 0,
};

// WinForms Dock 优先级规则：后添加的靠外停靠，先添加 Fill 再添加边界控件
this.Controls.Add(contentPanel);
this.Controls.Add(leftNav);
this.Controls.Add(footer);
this.Controls.Add(header);
```

### 2. 局部浮动组件（Anchor 体系）
```csharp
// 靠右下角固定的操作按钮
btnSubmit.Anchor = AnchorStyles.Bottom | AnchorStyles.Right;

// 横向拉伸的进度条（高度固定，左右随容器自适应拉伸）
progressBar.Anchor = AnchorStyles.Top | AnchorStyles.Left | AnchorStyles.Right;
```

---

## 四、AntdUI 专用自适应容器选型与实践

### 1. `GridPanel`：栅格自适应布局（最适合表单、仪表盘卡片）
`GridPanel` 通过 **`Span` 字符串**精确描述行列比例：`;` 或回车分割行，空格分割列，行前加 `高度:` 可指定固定行高（如 `48:50% 50%;fill:50% 50%`）。高度/宽度支持 `百分比%`、固定像素和 `fill` 三种写法，**不支持 `1*` / `2*` 星号语法**；`_N` 后缀表示空占位。
```csharp
var grid = new AntdUI.GridPanel
{
    Dock = DockStyle.Top,
    Height = 160,
    Span = "50% 50%;50% 50%", // 2行×2列等分自适应
    Gap = 16,
    Padding = new Padding(16),
};

// 按顺序加入子控件即可自动填充对应单元格，也可通过 grid.SetIndex(ctrl, index) 指定排序
grid.Controls.Add(nameInput);
grid.Controls.Add(emailInput);
grid.Controls.Add(phoneInput);
grid.Controls.Add(deptSelect);
```

### 2. `FlowPanel`：自适应流式换行（最适合标签、筛选条件、按钮组）
子控件超出当前容器宽度时会自动折行，支持滚动与对齐方向设置：
```csharp
var flow = new AntdUI.FlowPanel
{
    Dock = DockStyle.Top,
    Align = AntdUI.TAlignFlow.LeftCenter, // LeftCenter / Left / Center / RightCenter / Right
    Gap = 8,
    AutoScroll = true,
    Padding = new Padding(8),
};

foreach (var tagText in new[] { "全部", "进行中", "已完成", "已延期" })
{
    flow.Controls.Add(new AntdUI.Tag { Text = tagText, Size = new Size(72, 28) });
}
```

### 3. `StackPanel`：线性堆叠布局
按水平或垂直方向紧致排列子控件，支持 `ItemSize` 统一尺寸与 `AutoScroll`：
```csharp
var stack = new AntdUI.StackPanel
{
    Dock = DockStyle.Top,
    Height = 48,
    Vertical = false,   // false=水平排列，true=垂直排列
    Gap = 12,
    ItemSize = null,    // 可选指定子项尺寸，如 "120"
    Padding = new Padding(8),
};
stack.Controls.Add(searchInput);
stack.Controls.Add(btnSearch);
stack.Controls.Add(btnReset);
```

### 4. `Splitter`：可拖拽双栏分割（继承 `SplitContainer`）
```csharp
var split = new AntdUI.Splitter
{
    Dock = DockStyle.Fill,
    Orientation = Orientation.Vertical, // Vertical=左右分隔，Horizontal=上下分隔
    SplitterDistance = 260,
    Panel1MinSize = 160,
    Panel2MinSize = 200,
    CollapsePanel = AntdUI.Splitter.ADCollapsePanel.Panel1, // 支持一键折叠左侧面板
};
split.Panel1.Controls.Add(leftTree);
split.Panel2.Controls.Add(rightDetail);
```

### 5. `VirtualPanel`：虚拟化流式/瀑布流卡片容器
当需要展示成百上千个自适应卡片时，使用 `VirtualPanel` + 自定义 `VirtualItem` 避免 WinForms 控件句柄过多卡顿：
```csharp
var vpanel = new AntdUI.VirtualPanel
{
    Dock = DockStyle.Fill,
    Wrap = true,
    Waterfall = false, // true 时自动切换为瀑布流布局
    Gap = 12,
    Radius = 8,
    Shadow = 4,
    Empty = true,
    EmptyText = "暂无数据",
};
```

### 6. `DockPanel`：IDE 级多窗格停靠布局
适合需要左右/底部停靠、标签页合并、浮动窗口、自动隐藏与 XML 布局持久化的复杂桌面工作台（`ShowContent`、`AutoHideContent`、`GetLayoutXml()`、`LoadLayoutXml()`）。

---

## 五、Table 表格列宽与数据自适应

### 1. 全宽自适应列配置（`ColumnsMode.Fill`）
`Column.Width` 为 `string?` 类型（支持像素数字字符串如 `"80"`、百分比或留空自适应）：
```csharp
var table = new AntdUI.Table
{
    Dock = DockStyle.Fill,
    Bordered = true,
    FixedHeader = true,
    AutoSizeColumnsMode = AntdUI.ColumnsMode.Fill, // 自动填充剩余宽度
    EnableHeaderResizing = true,
    ShowTip = true, // 列宽缩窄出现省略号时，悬停自动提示完整内容
};

table.Columns = new AntdUI.ColumnCollection
{
    new AntdUI.Column("Id", "ID") { Width = "60", Fixed = true, Align = AntdUI.ColumnAlign.Center },
    new AntdUI.Column("Title", "任务标题") { Align = AntdUI.ColumnAlign.Left, MinWidth = "150" },
    new AntdUI.Column("Remark", "备注描述") { Align = AntdUI.ColumnAlign.Left, Ellipsis = true },
    new AntdUI.Column("Action", "操作") { Width = "140", Fixed = true, Align = AntdUI.ColumnAlign.Center },
};
```

---

## 六、响应式断点（Responsive Breakpoints）

在桌面端执行**分屏（半屏操作）**或小屏使用时，通过 `SizeChanged` 动态切换菜单折叠与 `GridPanel.Span` 列数：

```csharp
public partial class ResponsiveMainForm : AntdUI.Window
{
    private AntdUI.Menu sideMenu;
    private AntdUI.GridPanel cardGrid;

    public ResponsiveMainForm()
    {
        InitializeComponent();
        this.SizeChanged += ResponsiveMainForm_SizeChanged;
    }

    private void ResponsiveMainForm_SizeChanged(object? sender, EventArgs e)
    {
        int w = this.ClientSize.Width;

        if (w < 768)
        {
            // 小屏/半屏：收缩侧边栏，卡片切换为单列
            if (!sideMenu.Collapsed) sideMenu.Collapsed = true;
            cardGrid.Span = "100%;100%;100%";
            cardGrid.Height = 320;
        }
        else if (w < 1100)
        {
            // 中等屏幕：展开菜单，卡片两列
            if (sideMenu.Collapsed) sideMenu.Collapsed = false;
            cardGrid.Span = "50% 50%;100%";
            cardGrid.Height = 220;
        }
        else
        {
            // 宽屏 / 4K：三列平铺
            if (sideMenu.Collapsed) sideMenu.Collapsed = false;
            cardGrid.Span = "33.3% 33.3% 33.3%";
            cardGrid.Height = 110;
        }
    }
}
```

---

## 七、弹窗与抽屉（Modal & Drawer）自适应

### 1. Modal 弹窗自适应父窗体
```csharp
int modalWidth = Math.Min(560, (int)(this.ClientSize.Width * 0.9));

AntdUI.Modal.open(new AntdUI.Modal.Config(this, "自适应弹窗", myEditControl)
{
    Width = modalWidth,
    MaskClosable = true,
    Resizable = true, // 支持拖拽调整弹窗大小
});
```

### 2. Drawer 抽屉宽度自适应
`Drawer.Config` 本身不设 `Width` 属性，抽屉弹出时的宽度（`Left`/`Right`）或高度（`Top`/`Bottom`）由传入 `Content` 控件自身的 `Width` / `Height` 决定：
```csharp
int drawerWidth = Math.Min(420, (int)(this.ClientSize.Width * 0.8));
myDetailPanel.Width = drawerWidth;

AntdUI.Drawer.open(new AntdUI.Drawer.Config(this, myDetailPanel)
{
    Align = AntdUI.TAlignMini.Right,
    MaskClosable = true,
    Padding = 24,
});
```

---

## 八、完整自适应响应式界面实战代码

```csharp
using System;
using System.Drawing;
using System.Windows.Forms;
using AntdUI;

public class FullyAdaptiveForm : AntdUI.Window
{
    private AntdUI.PageHeader pageHeader;
    private AntdUI.Menu menu;
    private AntdUI.Panel bodyPanel;
    private AntdUI.GridPanel summaryGrid;
    private AntdUI.Table dataTable;
    private AntdUI.Pagination pagination;

    public FullyAdaptiveForm()
    {
        this.AutoHandDpi = true;
        this.Mode = AntdUI.TAMode.Auto;
        this.Size = new Size(1100, 720);
        this.MinimumSize = new Size(640, 480);
        this.Text = "自适应业务管理中心";

        BuildResponsiveUI();
        this.SizeChanged += (s, e) => HandleResponsiveBreakpoints();
    }

    private void BuildResponsiveUI()
    {
        // 1. 顶部标题栏（替代 WindowBar）
        pageHeader = new AntdUI.PageHeader
        {
            Dock = DockStyle.Top,
            Height = 46,
            ShowIcon = true,
            ShowButton = true,
            DragMove = true,
            DividerShow = true,
            Text = this.Text,
        };

        // 2. 左侧菜单
        menu = new AntdUI.Menu
        {
            Dock = DockStyle.Left,
            Width = 200,
            Unique = true,
        };
        menu.Items.Add(new AntdUI.MenuItem("数据概览", "DashboardOutlined"));
        menu.Items.Add(new AntdUI.MenuItem("用户管理", "UserOutlined"));
        menu.Items.Add(new AntdUI.MenuItem("配置中心", "SettingOutlined"));

        // 3. 主体工作区（Fill + AutoScroll）
        bodyPanel = new AntdUI.Panel
        {
            Dock = DockStyle.Fill,
            AutoScroll = true,
            Radius = 0,
            InnerPadding = new Padding(16),
        };

        // 4. 统计卡片栅格（Span 动态自适应）
        summaryGrid = new AntdUI.GridPanel
        {
            Dock = DockStyle.Top,
            Height = 120,
            Span = "33.3% 33.3% 33.3%",
            Gap = 16,
            Margin = new Padding(0, 0, 0, 16),
        };
        summaryGrid.Controls.Add(CreateStatCard("今日活跃", "12,840", new double[] { 10, 18, 14, 24, 30 }));
        summaryGrid.Controls.Add(CreateStatCard("订单成交", "￥89,400", new double[] { 20, 22, 28, 25, 36 }));
        summaryGrid.Controls.Add(CreateStatCard("待处理异常", "3 件", new double[] { 5, 4, 6, 2, 3 }));

        // 5. 分页器
        pagination = new AntdUI.Pagination
        {
            Dock = DockStyle.Bottom,
            Height = 44,
            Total = 300,
            PageSize = 10,
            ShowSizeChanger = true,
        };

        // 6. 表格（Fill + ColumnsMode.Fill）
        dataTable = new AntdUI.Table
        {
            Dock = DockStyle.Fill,
            Bordered = true,
            FixedHeader = true,
            AutoSizeColumnsMode = AntdUI.ColumnsMode.Fill,
            ShowTip = true,
        };
        dataTable.Columns = new AntdUI.ColumnCollection
        {
            new AntdUI.Column("Id", "ID") { Width = "60", Fixed = true, Align = AntdUI.ColumnAlign.Center },
            new AntdUI.Column("Title", "业务标题") { Align = AntdUI.ColumnAlign.Left },
            new AntdUI.Column("User", "经办人") { Width = "120" },
            new AntdUI.Column("Time", "更新时间") { Width = "160" },
            new AntdUI.Column("Status", "状态") { Width = "90", Fixed = true },
        };

        bodyPanel.Controls.Add(dataTable);
        bodyPanel.Controls.Add(pagination);
        bodyPanel.Controls.Add(summaryGrid);

        this.Controls.Add(bodyPanel);
        this.Controls.Add(menu);
        this.Controls.Add(pageHeader);
    }

    private Control CreateStatCard(string title, string value, double[] trend)
    {
        return new AntdUI.Statistic
        {
            Radius = 8,
            BorderWidth = 1F,
            Text = title,
            Value = value,
            ChartLineData = trend,
        };
    }

    private void HandleResponsiveBreakpoints()
    {
        int width = this.ClientSize.Width;

        if (width < 768)
        {
            menu.Collapsed = true;
            summaryGrid.Span = "100%;100%;100%";
            summaryGrid.Height = 320;
        }
        else if (width < 1024)
        {
            menu.Collapsed = false;
            summaryGrid.Span = "50% 50%;100%";
            summaryGrid.Height = 220;
        }
        else
        {
            menu.Collapsed = false;
            summaryGrid.Span = "33.3% 33.3% 33.3%";
            summaryGrid.Height = 120;
        }
    }
}
```
