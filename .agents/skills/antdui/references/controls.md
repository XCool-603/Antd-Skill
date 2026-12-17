# AntdUI 控件完整属性参考

> 文档来源：https://github.com/AntdUI/AntdUI/tree/main/doc/wiki/zh/Control 与最新源码（已同步至 AntdUI `2.4.24`）
> `DefaultProperty` / `DefaultEvent` 标注为设计器默认属性与默认事件。
> 所有 `IconSvg` / `ImageSvg` / `PrefixSvg` / `SuffixSvg` 均支持：**① 内置图标名称字符串**（如 `"SearchOutlined"`、`"HomeOutlined"`，自动查 `SvgDb.Custom`）、**② `AntdUI.SvgDb` 静态常量**（如 `SvgDb.IcoSuccess`）、**③ `<svg>...</svg>` 或 `base64` SVG 字符串**。

---

## 一、通用控件（General）

### Button 按钮

> DefaultProperty: `Text`，DefaultEvent: `Click`

| 属性 | 说明 | 类型 | 默认值 |
|:---|:---|:---|:---|
| `Text` / `LocalizationText` | 显示文字 / 国际化文本 | string? | null |
| `Type` | 按钮类型 | `TTypeMini` | Default |
| `Shape` | 形状 | `TShape` | Default |
| `Radius` | 圆角半径 | int | 6 |
| `BorderWidth` | 边框宽度 | float | 0F |
| `Ghost` | 幽灵按钮（透明背景） | bool | false |
| `IsLink` / `ShowArrow` | 箭头链接样式 / 显示箭头 | bool | false |
| `DisplayStyle` | 显示图标/文字/两者 | `TButtonDisplayStyle` | Default |
| `AutoSize` / `AutoSizeMode` | 自动大小 / 模式 | bool / `TAutoSize` | false / None |
| `Icon` / `IconSvg` | 位图图标 / SVG 图标 | Image? / string? | null |
| `IconHover` / `IconHoverSvg` | 悬停位图 / 悬停 SVG | Image? / string? | null |
| `IconPosition` / `IconRatio` / `IconGap` | 图标位置 / 比例 / 间距 | `TAlignMini` / float / float | Left / 0.7F / 0.25F |
| `WaveSize` / `WaveColor` / `WaveShadow` | 点击波浪大小 / 颜色 / 投影 | int / Color? / bool | 4 / null / false |
| `AutoToggle` / `Toggle` / `ToggleText` | 点击自动切换 / 选中状态 / 切换文字 | bool / bool / string? | false / false / null |
| `Loading` / `LoadingValue` / `LoadingSvg` | 加载中（true 屏蔽点击）/ 进度 `0F-1F` / SVG | bool / float / string? | false / 0.3F / null |
| `LoadingWaveValue` / `LoadingWaveColor` | 水波进度 `0F-1F` / 水波颜色 | float / Color? | 0F / null |
| `JoinMode` | 组合模式 | `TJoinMode` | None |
| `BackColor` / `BackExtend` / `BackHover` / `BackActive` | 背景 / 渐变 / 悬停 / 激活背景 | Color? / string? | null |
| `ForeColor` / `ForeHover` / `ForeActive` | 文字 / 悬停 / 激活文字颜色 | Color? | null |

方法：`AnimationBlink(interval, colors)`、`AnimationBlinkTransition(interval, colors)`、`StopAnimationBlink()`

```csharp
var btn = new AntdUI.Button
{
    Text = "保存",
    Type = AntdUI.TTypeMini.Primary,
    Shape = AntdUI.TShape.Round,
    IconSvg = "SaveOutlined",
};
btn.Click += async (s, e) =>
{
    btn.Loading = true;
    await Task.Delay(800);
    btn.Loading = false;
    AntdUI.Message.success(FindForm()!, "保存成功");
};
```

### ButtonShadow 阴影按钮

> 继承自 `Button`，自带阴影外观。

| 属性 | 说明 | 类型 | 默认值 |
|:---|:---|:---|:---|
| `Shadow` | 阴影大小 | int | - |
| `ShadowColor` | 阴影颜色 | Color? | null |
| `ShadowOffsetX` / `ShadowOffsetY` | 阴影 X/Y 偏移 | int | 0 |
| `ShadowOpacity` | 阴影透明度 | float | - |

### FloatButton 悬浮按钮

> 静态方法：`AntdUI.FloatButton.open(new AntdUI.FloatButton.Config(...))`

| `FloatButton.Config` 属性 | 说明 | 类型 | 默认值 |
|:---|:---|:---|:---|
| `Target` / `Form` | 所属目标 / 窗口 | Target / Form | 必填 |
| `Btns` | 按钮配置集合 | `ConfigBtn[]` | 必填 |
| `Call` | 点击回调 | `Action<ConfigBtn>` | 必填 |
| `Align` | 停靠方向 | `TAlign` | BR |
| `Size` / `Gap` / `MarginX` / `MarginY` | 大小 / 间距 / X 边距 / Y 边距 | int | 40 / 40 / 24 / 24 |
| `Vertical` / `TopMost` | 垂直排列 / 置顶 | bool | true / false |

`ConfigBtn` 常用属性：`Name`、`Text`、`Type` (`TTypeMini`)、`IconSvg`、`Tooltip`、`Badge`、`BadgeSvg`、`Loading`、`Round`、`Enabled`。

---

## 二、布局控件（Layout）

### Divider 分割线

| 属性 | 说明 | 类型 | 默认值 |
|:---|:---|:---|:---|
| `Text` / `LocalizationText` | 文字内容 / 国际化 | string? | null |
| `Orientation` | 文字对齐方向 | `TOrientation` | None（居中） |
| `Vertical` | 是否垂直分割线 | bool | false |
| `ColorSplit` | 分割线颜色 | Color? | null |

### StackPanel 堆栈布局

> DefaultProperty: `Vertical`

| 属性 | 说明 | 类型 | 默认值 |
|:---|:---|:---|:---|
| `Vertical` | 是否垂直排列 | bool | false |
| `Gap` | 子控件间距（px） | int | 0 |
| `ItemSize` | 统一子项尺寸表达式 | string? | null |
| `AutoScroll` | 显示滚动条 | bool | false |
| `PauseLayout` | 暂停布局更新 | bool | false |
| `AutoContainerBgTransparent` | 内部容器背景透明 | bool | false |

### FlowPanel 流动布局

> DefaultProperty: `Align`，按行自动排列并在超宽时自动换行。

| 属性 | 说明 | 类型 | 默认值 |
|:---|:---|:---|:---|
| `Align` | 布局方向 | `TAlignFlow` | LeftCenter |
| `Gap` | 间距 | int | 0 |
| `AutoScroll` | 显示滚动条 | bool | false |
| `PauseLayout` | 暂停布局更新 | bool | false |
| `AutoContainerBgTransparent` | 内部容器背景透明 | bool | false |

### GridPanel 格栅布局

> DefaultProperty: `Span`。使用 `;` 或回车分行，空格分列；每行 `:` 前可写自定义行高（如 `"40:50% 50%;fill:33.3% 33.3% 33.3%"`）。行高/列宽只支持 `百分比%`、固定像素和 `fill`，**不支持 `1*` / `2*` 这类星号写法**；`_N` 后缀表示空占位。

| 属性 | 说明 | 类型 | 默认值 |
|:---|:---|:---|:---|
| `Span` | 栅格跨度表达式（`;`/回车分行、空格分列；行首可写 `高度:`，高度支持 `百分比%` / 固定像素 / `fill`，**不支持 `1*`**；`_N` 后缀为空占位） | string | `"50% 50%;50% 50%"` |
| `Gap` | 间距 | int | 0 |
| `PauseLayout` | 暂停布局更新 | bool | false |
| 扩展属性 `Index` | 子控件排序（`grid.SetIndex(ctrl, i)`） | int | - |

### VirtualPanel 虚拟化流式/瀑布流容器

> 用于高性能渲染大量 `VirtualItem` 卡片，避免创建过多原生控件句柄。

| 属性 | 说明 | 类型 | 默认值 |
|:---|:---|:---|:---|
| `Items` | 虚拟子项集合 | `VirtualCollection` | [] |
| `Wrap` / `Waterfall` | 自动换行 / 瀑布流模式 | bool | - |
| `Gap` / `Radius` / `Shadow` | 间距 / 圆角 / 阴影 | int | - |
| `ShadowOpacity` / `ShadowOpacityHover` / `ShadowOpacityAnimation` | 阴影透明度及悬停动画 | float / bool | - |
| `Empty` / `EmptyText` / `EmptyImage` | 空状态显示 / 文案 / 图片 | bool / string? / Image? | - |
| `PauseLayout` | 暂停布局更新 | bool | false |

方法：`LoadLayout()`；事件：`ItemClick`。需继承抽象类 `VirtualItem` 实现 `Size(Canvas g, VirtualPanelArgs e)` 与 `Paint(Canvas g, VirtualPanelArgs e)`。

### Splitter 分隔面板

> 继承自 `SplitContainer`，DefaultEvent: `SplitterMoved`

| 属性 | 说明 | 类型 | 默认值 |
|:---|:---|:---|:---|
| `Orientation` | 拆分方向 | `Orientation` | Vertical |
| `SplitterDistance` | 分隔条位置 | int | - |
| `Panel1MinSize` / `Panel2MinSize` | Panel1 / Panel2 最小尺寸 | int | 25 |
| `SplitterSize` / `SplitterWidth` | 滑块大小 / 拆分器粗细 | int | 20 / 4 |
| `CollapsePanel` | 点击收起的 Panel | `ADCollapsePanel` | None |
| `SplitPanelState` | 当前折叠状态 | bool | true |
| `Lazy` | 延时渲染 | bool | true |

方法：`Collapse()`、`Expand()`；事件：`SplitPanelStateChanged`。

### DockPanel 多窗格停靠面板

> IDE 风格停靠布局容器，支持停靠、浮动、自动隐藏、最大化与布局 XML 持久化。

| 常用成员 | 说明 |
|:---|:---|
| `Locked` / `AllowMaximize` / `CycleSwitcherEnabled` | 锁定布局 / 允许最大化 / Ctrl+Tab 切换器 |
| `AutoHideStripSize` / `SplitterSize` | 自动隐藏条尺寸 / 分隔条尺寸 |
| `ShowContent(IDockContent, DockPosition)` | 显示并停靠内容 |
| `ActivateContent` / `HideContent` / `AutoHideContent` / `RemoveContent` | 激活 / 隐藏 / 自动隐藏 / 移除 |
| `GetLayoutXml()` / `LoadLayoutXml(xml, resolver)` | 导出与恢复 XML 布局 |
| 事件：`ActiveContentChanged`、`ContentDocked`、`BeforeContentClosed`、`ContentClosed`、`MaximizedPaneChanged` | 停靠生命周期事件 |

### Panel 面板

> DefaultProperty: `Text`，DefaultEvent: `Click`

| 属性 | 说明 | 类型 | 默认值 |
|:---|:---|:---|:---|
| `Radius` / `RadiusAlign` | 圆角半径 / 圆角方向 | int / `TAlignRound` | 0 / - |
| `InnerPadding` | 内容区内边距 | Padding | 0 |
| `Shadow` / `ShadowColor` / `ShadowOffsetX` / `ShadowOffsetY` / `ShadowOpacity` | 阴影大小 / 颜色 / 偏移 / 透明度 | int / Color? / int / int / float | - |
| `ShadowOpacityAnimation` / `ShadowOpacityHover` / `ShadowAlign` / `ShadowDelay` | 阴影悬停动画 / 悬停透明度 / 阴影方向 / 延迟 | bool / float / `TAlignMini` / int | - |
| `Back` / `BackExtend` | 背景色 / 背景渐变色 | Color? / string? | null |
| `BorderWidth` / `BorderColor` / `BorderStyle` | 边框宽度 / 颜色 / 线型 | float / Color? / DashStyle | 0 / null / Solid |
| `ArrowSize` / `ArrowAlign` | 箭头大小 / 方向（气泡面板） | int / `TAlign` | - |
| `AutoContainerBgTransparent` / `AutoScroll` | 内部容器背景透明 / 自动滚动 | bool / bool | false / false |

---

## 三、导航控件（Navigation）

### Breadcrumb 面包屑

> DefaultProperty: `Items`，DefaultEvent: `ItemClick`

| 属性 | 说明 | 类型 | 默认值 |
|:---|:---|:---|:---|
| `Items` | 数据集合 | `BreadcrumbItemCollection` | [] |
| `Separator` | 自定义分隔符 | string | `"/"` |
| `Gap` / `Radius` | 间距 / 圆角 | int | 12 / 4 |
| `ForeColor` / `ForeActive` | 文字颜色 / 激活文字颜色 | Color? | null |

```csharp
var bc = new AntdUI.Breadcrumb();
bc.Items.Add(new AntdUI.BreadcrumbItem("首页") { IconSvg = "HomeOutlined" });
bc.Items.Add(new AntdUI.BreadcrumbItem("列表"));
bc.ItemClick += (s, e) => Console.WriteLine(e.Item.Text);
```

### Dropdown 下拉菜单

> 继承自 `Button`，DefaultProperty: `Text`，DefaultEvent: `SelectedValueChanged`

| 属性 | 说明 | 类型 | 默认值 |
|:---|:---|:---|:---|
| `Items` | 数据项（支持 `SelectItem`、`DividerSelectItem`、string） | `BaseCollection` | - |
| `SelectedValue` | 选中值 | object? | null |
| `Trigger` | 触发方式 | `Trigger` | Click |
| `Placement` | 弹出位置 | `TAlignFrom` | BL |
| `MaxCount` / `DropDownArrow` / `ListAutoWidth` | 最大显示行数 / 下拉箭头 / 自动宽 | int / bool / bool | 4 / false / true |
| `ClickEnd` / `Empty` | 仅末端可点 / 空列表也下拉 | bool | false |

事件：`SelectedValueChanged`、`ItemClick`、`DrawItem`

```csharp
var dd = new AntdUI.Dropdown { Text = "更多操作" };
dd.Items.Add(new AntdUI.SelectItem("编辑", "edit").SetIcon("EditOutlined"));
dd.Items.Add(new AntdUI.DividerSelectItem());
dd.Items.Add(new AntdUI.SelectItem("删除", "delete").SetIcon("DeleteOutlined"));
dd.SelectedValueChanged += (s, e) => Console.WriteLine(e.Value);
```

### Menu 导航菜单

> DefaultProperty: `Items`，DefaultEvent: `SelectChanged`

| 属性 | 说明 | 类型 | 默认值 |
|:---|:---|:---|:---|
| `Items` | 菜单集合（`MenuItem`） | `MenuItemCollection` | [] |
| `Mode` | 菜单类型 | `TMenuMode` | Inline |
| `Collapsed` / `AutoCollapse` | 是否折叠 / 自动折叠 | bool | false |
| `Unique` | 只保持一个子菜单展开 | bool | false |
| `Trigger` | 下拉触发方式（支持 Click 折叠菜单和子菜单） | `Trigger` | Hover |
| `Indent` / `InlineIndent` | 树形缩进 / 缩进宽度 | bool / int? | false / null |
| `HorizontalAlign` | 水平对齐（水平模式） | `TOrientation` | Left |
| `FocusMode` / `FocusModeAlign` / `FocusModeColor` | 焦点指示模式 / 方向 / 颜色 | `TFocusMode` / `TAlignMini` / Color? | None / None / null |
| `Radius` / `Round` / `ShowSubBack` | 圆角 / 胶囊 / 子菜单背景 | int / bool / bool | 6 / false / false |

事件：`SelectChanged(sender, MenuSelectEventArgs e)`（通过 `e.Value` 取 `MenuItem`）、`ItemClick`、`SelectChanging`、`CustomButtonClick`、`ItemPaintBegin`、`ItemPaint`、`NonItemClick`

`MenuItem` 常用属性/链式方法：`Text`、`IconSvg`、`SubText`、`RightText`、`Reverse`、`Sub`、`Badge`、`SetIcon`、`SetSub`、`SetRightText`、`SetBadge`。

### PageHeader 页头（替代已移除的 WindowBar）

> DefaultProperty: `Text`，DefaultEvent: `Click`

| 属性 | 说明 | 类型 | 默认值 |
|:---|:---|:---|:---|
| `Text` / `SubText` / `Description` | 标题 / 副标题 / 描述 | string? | null |
| `ShowBack` / `BackIcon` | 显示返回按钮 / 返回图标 | bool / string? | false / null |
| `ShowIcon` / `Icon` / `IconSvg` | 显示图标 / 位图 / SVG | bool / Image? / string? | false / null |
| `ShowButton` / `MaximizeBox` / `MinimizeBox` / `FullBox` | 显示标题栏控制按钮（替代 WindowBar） | bool | false / true / true / false |
| `EnableButtonTooltip` | 标题栏按钮显示提示 | bool | - |
| `DragMove` / `EnableDoubleClickMaximize` | 允许拖拽移动窗体 / 双击最大化 | bool | true |
| `Loading` / `LoadingSvg` / `LoadingIcon` | 加载状态 / 加载图标 | bool / string? / Image? | false / null |
| `DividerShow` / `DividerColor` / `DividerThickness` | 显示底部分割线 / 颜色 / 粗细 | bool / Color? / float | false / null / 1F |
| `ColorScheme` | 色彩模式（继承自 `IControl`；`PageHeader` **没有** `Mode` 属性） | `TAMode` | Auto |

### TabHeader 多标签页头

> 继承自 `PageHeader`，DefaultProperty: `SelectedIndex`，DefaultEvent: `TabChanged`。

| 属性 | 说明 | 类型 | 默认值 |
|:---|:---|:---|:---|
| `Items` | 标签集合（`TagTabItem`） | `TagTabItem[]` | [] |
| `SelectedIndex` / `SelectedItem` | 选中索引 / 选中项 | int / `TagTabItem?` | 0 / null |
| `ShowAdd` / `AddIconSvg` | 显示新建按钮 / 按钮 SVG | bool / string? | false / null |
| `DragSort` | 允许拖拽排序 | bool | false |

方法：`AddTab`、`InsertTab`、`RemoveTab`、`Select`；事件：`AddClick`、`TabChanged`、`TabSelectedItemChanged`、`TabClosing`。

### Tabs & TabPage 多标签页

> DefaultProperty: `Pages`，DefaultEvent: `SelectedIndexChanged`

| 属性 | 说明 | 类型 | 默认值 |
|:---|:---|:---|:---|
| `Pages` | 标签页集合（`TabCollection`，`Pages.Add(new AntdUI.TabPage { ... })`） | `TabCollection` | [] |
| `SelectedIndex` / `SelectedTab` | 选中索引 / 选中页 | int / `TabPage` | 0 / null |
| `Alignment` / `Type` / `TypExceed` | 标签栏位置（`TabAlignment`） / 风格（`TabType`: Line/Card/Card2） / 超出样式（`TabTypExceed`） | `TabAlignment` / `TabType` / `TabTypExceed` | Top / Line / None |
| `Centered` / `TextCenter` / `Gap` / `ItemSize` | 居中 / 文字居中 / 间距 / 固定项尺寸 | bool / bool / int / Size? | false / false / - / null |
| `DragOrder` / `Rotate` / `EnableSwitch` | 拖拽排序 / 旋转方向（`TRotate`） / 键盘切换 | bool / `TRotate` / bool | false / None / - |
| `TabMenuVisible` / `IconRatio` / `IconGap` | 标签菜单按钮 / 图标比例 / 图标间距 | bool / float / float | - |
| `CloseDisposePage` / `EnablePageScrolling` / `EnablePageCloseByMouseMiddle` / `EnablePageCloseByMouseDoubleClick` | 关闭即释放 / 滚轮翻页 / 中键关闭 / 双击关闭 | bool | - |
| `ForeColor` / `Fill` / `FillHover` / `FillActive` / `ScrollBack` / `ScrollFore` 等 | 颜色主题属性 | Color? | null |

方法：`SelectTab(int)`、`SelectTab(TabPage)`、`SelectTab(string)`、`AddTabSelect(TabPage)`；事件：`SelectedIndexChanged(sender, IntEventArgs e)`、`SelectedIndexChanging`、`TabClick`、`NonTabClick`、`ClosingPage`。

`TabPage`：`Text` / `LocalizationText`、`Icon` / `IconSvg`、`Badge` / `BadgeSize` / `BadgeBack` / `BadgeOffsetX` / `BadgeOffsetY`、`Dock`（`DockStyle`，页面内容容器）、`ReadOnly`、`Showed`（只读）；事件：`ShowedChanged`。

### Pagination 分页

> DefaultProperty: `Current`，DefaultEvent: `ValueChanged`

| 属性 | 说明 | 类型 | 默认值 |
|:---|:---|:---|:---|
| `Total` / `PageSize` / `Current` | 数据总数 / 每页条数 / 当前页 | int | 0 / 10 / 1 |
| `PageTotal` | 总页数（只读） | int | 1 |
| `ShowSizeChanger` / `PageSizeOptions` | 显示每页条数切换 / 可选条数数组 | bool / int[]? | false / null |
| `TextDesc` | 主动显示描述（非空时 `ShowTotalChanged` 失效） | string? | null |
| `ForeColor` / `Fill` / `Radius` | 文字色 / 主题填充色 / 圆角 | Color? / Color? / int | null / null / 6 |

方法：`InitData(current, pageSize)`；事件：`ValueChanged(sender, PagePageEventArgs e)`（`e.Current`、`e.Total`、`e.PageSize`、`e.PageTotal`）、`ShowTotalChanged`。

### Steps 步骤条

> DefaultProperty: `Current`，DefaultEvent: `ItemClick`

| 属性 | 说明 | 类型 | 默认值 |
|:---|:---|:---|:---|
| `Items` | 步骤项集合（`StepsItem[]`） | `StepsItem[]` | [] |
| `Current` / `Status` | 当前步骤（从 0 开始）/ 状态 | int / `TStepState` | 0 / Process |
| `Vertical` | 垂直方向 | bool | false |
| `MilestoneMode` / `MilestoneType` / `MilestoneAnimation` | 里程碑模式 / 时间类型 / 动画 | bool / `TMilestoneType` / bool | false / Day / true |
| `Type` / `TitlePlacement` / `Percent` | 步骤形态（`TStepType`: Default/Dot/Milestone） / 标题位置（`TStepTitlePlacement`: Horizontal/Vertical） / 进度 | `TStepType` / `TStepTitlePlacement` / float? | Default / Horizontal / null |

### OutlookBar / Ribbon 导航栏

- **`OutlookBar`**：Outlook 风格左侧可折叠分组导航栏。属性：`HeaderHeight`、`ItemHeight`、`FooterHeight`、`Expanded`、`CollapsedWidth`、`SelectedIndex`、`PanelsVisible`；事件：`SelectedPanelChanged`、`ExpandedChanged`、`ItemClick`、`SelectedItemChanged`。
- **`Ribbon`**：Office 风格顶部功能区容器（`RibbonTabPage` / `RibbonItemGroup` / `RibbonItem`）。属性：`TabHeight`、`QuickAccessHeight`、`ContentHeight`、`ShowCollapseToggle`、`Collapsed`、`SelectedIndex`；方法：`GetPreferredHeight()`；事件：`SelectedTabChanged`、`CollapsedChanged`、`ItemClick`。

---

## 四、数据录入控件（Data Entry）

### Checkbox & HyperlinkCheckbox

- **`Checkbox`**：DefaultProperty `Checked`，DefaultEvent `CheckedChanged(sender, BoolEventArgs e)`。属性：`Text`、`Checked`、`AutoCheck`、`CheckState`（支持半选 `Indeterminate`）、`AutoSize`、`Fill`、`ForeColor`。
- **`HyperlinkCheckbox`**：带超链接文本的复选框（如“我已阅读并同意《用户协议》”）。

### ColorPicker 颜色选择器

> DefaultProperty: `Value`，DefaultEvent: `ValueChanged`

| 属性 | 说明 | 类型 | 默认值 |
|:---|:---|:---|:---|
| `Value` | 当前颜色 | Color | 主题色 |
| `Mode` | 颜色格式 | `TColorMode` | Hex（`Hex` / `Rgb`） |
| `ShowText` / `AllowClear` / `DisabledAlpha` | 显示 Hex 文本 / 允许清除 / 禁用透明度 | bool | false / false / false |
| `Presets` | 预设颜色数组 | `Color[]?` | null |
| `Trigger` / `Placement` | 触发方式 / 弹出方向 | `Trigger` / `TAlignFrom` | Click / BL |

方法：`ClearValue()`；事件：`ValueChanged`、`ValueFormatChanged`。

### DatePicker & DatePickerRange & TimePicker

- **`DatePicker`**（继承 `Input`）：`Value` (`DateTime?`)、`Format` (`"yyyy-MM-dd"` 或 `"yyyy-MM-dd HH:mm:ss"`)、`MinDate`、`MaxDate`、`Picker` (`TDatePicker`: Date/Month/Year)、`ShowIcon`、`ShowButtonToDay`、`Presets`；方法 `ValueToString()`；事件 `ValueChanged`、`PresetsClickChanged`、`ExpandDropChanged`。
- **`DatePickerRange`**（继承 `Input`）：`Value` (`DateTime[]?`)、`PlaceholderStart`、`PlaceholderEnd`、`SwapSvg`、`InteractiveReset`；事件 `ValueChanged`。
- **`TimePicker`**（继承 `Input`）：`Value` (`TimeSpan` / `TimeSpan?`)、`Format` (`"HH:mm:ss"`)、`ShowButtonNow`、`ValueTimeHorizontal`；方法 `ValueToString()`；事件 `ValueChanged`。

### Input 输入框

> DefaultProperty: `Text`，DefaultEvent: `TextChanged`

| 属性 | 说明 | 类型 | 默认值 |
|:---|:---|:---|:---|
| `Text` / `PlaceholderText` | 文本 / 占位符 | string / string? | "" / null |
| `AllowClear` / `ReadOnly` | 清除按钮 / 只读 | bool | false |
| `Multiline` / `WordWrap` / `AutoScroll` | 多行 / 自动换行 / 滚动条 | bool | false / true / false |
| `AcceptsTab` / `AcceptsEnter` / `AcceptsEscape` | 允许 Tab / 回车 / Esc | bool | false |
| `UseSystemPasswordChar` / `PasswordChar` / `PasswordCopy` / `PasswordPaste` | 密码框相关 | bool / char | false / `\0` / false / true |
| `Status` / `Variant` | 校验状态 (`TType`) / 变体 (`TVariant`: Outlined/Underlined) | `TType` / `TVariant` | None / Outlined |
| `Radius` / `Round` / `BorderWidth` | 圆角 / 胶囊 / 边框宽 | int / bool / float | 6 / false / 1F |
| `Prefix` / `PrefixSvg` / `PrefixText` | 前缀图 / SVG / 组合文本 | Image? / string? | null |
| `Suffix` / `SuffixSvg` / `SuffixText` | 后缀图 / SVG / 组合文本 | Image? / string? | null |
| `Loading` / `LoadingValue` / `LoadingWaveValue` | 加载状态 / 进度 / 水波进度 | bool / float / float | false / 0.3F / 0F |
| `JoinMode` | 组合模式 | `TJoinMode` | None |

### InputNumber & SelectNumber

- **`InputNumber`**（继承 `Input`）：`Value` (`decimal`)、`Minimum` / `Maximum` (`decimal?`)、`Increment` (`decimal`, 默认 1)、`DecimalPlaces`、`ThousandsSeparator`、`Hexadecimal`、`ShowControl`、`AlwaysShowControl`、`KeyboardModifyEnabled`、`WheelModifyEnabled`；事件 `ValueChanged`、`ValueFormatter`。
- **`SelectNumber`**：数字下拉选择器，属性与 `InputNumber` 基本一致并带下拉列表与 `SelectedIndexChanged`、`PrefixClick`、`SuffixClick`、`ClearClick`、`DrawItem` 事件。

### Radio / Rate / Switch

- **`Radio`**：DefaultProperty `Checked`，DefaultEvent `CheckedChanged`。同一容器内的多个 `Radio` 自动互斥。
- **`Rate`**：`Value` (`float`), `Count` (5), `AllowHalf`, `AllowClear`, `Character` (自定义 SVG), `Tooltips` (`string[]?`)；事件 `ValueChanged`。
- **`Switch`**：`Checked`, `AutoCheck`, `CheckedText`, `UnCheckedText`, `Loading`, `WaveSize`, `Gap`；事件 `CheckedChanged`。

### Select & SelectMultiple

- **`Select`**（继承 `Input`）：`Items`（支持 `SelectItem`、`DividerSelectItem`、string）、`SelectedIndex` (`int`)、`SelectedValue` (`object?`)、`MaxCount` (4)、`Placement` (`TAlignFrom.BL`)、`List`、`ListAutoWidth`、`ClickEnd`、`Empty`、`WheelModifyEnabled`、`EnterDropDown`、`ArrowKeyDropDown`、`DropDownRadius`、`AutoPrefixSvg`、`CloseIcon`；事件 `SelectedIndexChanged`、`SelectedValueChanged`、`FilterChanged`、`ClosedItem`、`DrawItem`、`ExpandDropChanged`、`PrefixClick`、`SuffixClick`。
- **`SelectMultiple`**（继承 `Input`）：`Items` (`BaseCollection`，用 `Items.Add(...)` / `Items.AddRange(...)` 填充，**不能直接赋 `object[]`**)、`SelectedValue` (`object[]`)、`AutoHeight`、`CanDelete`、`CheckMode`、`MaxChoiceCount`、`ShowIcon`、`ListAutoWidth`、`MaxCount`、`Placement`、`MaxTagCount`、`MaxTagTextLength`、`TagPlaceholder`、`TagHeight`、`TagRadius`、`TagPadding`、`TagBordered`、`TagBack`、`TagFore`、`TagBorderColor`、`TagCloseSvg`、`Gap`、`List`、`Empty`、`Expand`、`ExpandDrop`；`SelectItem` 支持 `Sub` 多层级子选项（悬停展开、级联勾选）；方法 `SelectAllItems()`、`ClearSelect()`；事件 `SelectedValueChanged(sender, ObjectsEventArgs e)`（`e.Value` 为 `object[]`）、`DrawTag`。

```csharp
var multi = new AntdUI.SelectMultiple
{
    CheckMode = true,
    MaxChoiceCount = 5,
    MaxTagCount = 2,
    TagPlaceholder = "+{0}",
};
multi.Items.Add(new AntdUI.SelectItem("编程语言", "lang").SetSub(new object[]
{
    new AntdUI.SelectItem("C#", "cs"),
    new AntdUI.SelectItem("Python", "py"),
}));
multi.SelectedValueChanged += (s, e) => Console.WriteLine(string.Join(",", e.Value));
```

### TreeSelect & TreeSelectMultiple 树选择（2.4.23+）

> `TreeSelect` 继承 `Input`，DefaultProperty: `Text`，DefaultEvent: `SelectedValueChanged`；`TreeSelectMultiple` 继承 `TreeSelect`，DefaultEvent: `SelectedValuesChanged`。

**`TreeSelect` 属性**：`Items` (`TreeSelectItemCollection`)、`SelectedItem` (`TreeSelectItem?`)、`SelectedValue` (`object?`)、`AutoText` (true)、`DefaultExpandAll` (false)、`Empty` (false)、`List` (false)、`ClickSwitchDropdown` (true)、`ShowIcon` (true)、`MaxCount` (0，0 不限制)、`DropDownMaxHeight` (400)、`Placement` (`TAlignFrom.BL`)、`DropDownRadius` (int?)、`DropDownArrow` (false)、`DropDownPadding` (`12, 5`)、`ListAutoWidth` (false)、`Expand` / `ExpandDrop` (bool)。事件：`SelectedValueChanged(sender, ObjectNEventArgs e)`（`e.Value`）、`ExpandDropChanged`、`LoadData(sender, TreeSelectLoadEventArgs e)`（节点 `IsLeaf = false` 且无子节点时展开触发，异步加载完成后调用 `e.Complete(children)`，失败调用 `e.Fail()`）。方法：`RefreshItems()`、`ExpandAllItems(bool value = true)`、`SetChildItems(item, children)`（线程安全）、`IsSelected(item)`。

**`TreeSelectItem`**：`ID`、`Text` / `LocalizationText` / `Title`、`Value` / `Tag`（为空回退为 `Text`）、`Icon` / `IconSvg` / `IconRatio`、`SubTitle` / `LocalizationSubTitle`、`Enable` / `Enabled`、`Visible`、`Expand`、`IsLeaf`（`bool?`，异步加载时设为 `false` 显示箭头）、`IsLoading` / `NeedLoad` / `CanExpand`（只读）、`CheckState` / `Checked`、`Fore` / `ForeSub` / `Back`、`Items`（子节点集合）；链式方法 `SetText`、`SetValue`、`SetIcon`、`SetSubTitle`、`SetEnable`、`SetVisible`、`SetExpand`、`SetLeaf`、`SetChecked`、`SetFore`、`SetBack`。构造：`new TreeSelectItem("文本", "值")` 或 `new TreeSelectItem()` 后链式设置。

**`TreeSelectMultiple` 额外成员**：`SelectedValue` (`object[]`)、`SelectedItems` / `SelectedTexts`（只读）、`Multiple` / `CheckMode`（恒为 true）、`CheckStrictly`、`MaxChoiceCount`、`CanDelete`、`AutoHeight`、`Gap`、`MaxTagCount`、`MaxTagTextLength`、`TagPlaceholder`、`TagHeight`、`TagRadius`、`TagPadding`、`TagBordered`、`TagBack`、`TagFore`、`TagCloseSvg`；方法 `SelectAllItems()`、`ClearSelect()`、`RemoveItem(item)`、`IsSelected(item)`；事件 `SelectedValuesChanged(sender, ObjectsEventArgs e)`。

```csharp
var treeSelect = new AntdUI.TreeSelect { Dock = DockStyle.Top, Width = 240, DefaultExpandAll = true };
var zj = new AntdUI.TreeSelectItem("浙江", "zj").SetExpand();
zj.Items.Add(new AntdUI.TreeSelectItem("杭州", "hz"));
treeSelect.Items.Add(zj);
treeSelect.SelectedValueChanged += (s, e) => Console.WriteLine(e.Value);
treeSelect.LoadData += (s, e) =>
{
    // 异步加载子节点（e.Item 为展开的节点），完成后：
    e.Complete(new AntdUI.TreeSelectItem("子节点", "child"));
};
```

### Slider & SliderRange

- **`Slider`**：`Value` (`int`), `MinValue` (0), `MaxValue` (100), `Increment` (`int`, 步长 >=1), `Dots`, `Marks` (`SliderMarkItem[]`), `Align` (`TAlignMini`), `ShowValue`, `KeyboardModifyEnabled`, `WheelModifyEnabled`；事件 `ValueChanged`、`ValueFormatChanged`。
- **`SliderRange`**（继承 `Slider`）：双滑块范围选择，新增 `Value2` (`int`) 与 `Value2Changed` 事件。

### Transfer 穿梭框

属性：`Items`、`SourceTitle`、`TargetTitle`；方法：`Reload()`、`GetSourceItems()`、`GetTargetItems()`、`SetSourceSearchText()`、`SetTargetSearchText()`、`SetTargetItems(...)`。

### UploadDragger 拖拽上传

| 属性 | 说明 | 类型 | 默认值 |
|:---|:---|:---|:---|
| `Text` / `TextDesc` | 主文案 / 描述文案 | string? | null |
| `IconSvg` | 图标 SVG | string? | `"InboxOutlined"` |
| `Filter` / `Multiselect` / `ClickHand` | 筛选器 / 多选 / 点击上传 | string? / bool / bool | null / true / true |

方法：`ManualSelection()`、`SetFilter(FilterType)`；事件：`DragChanged(sender, StringsEventArgs e)`（`e.Value` 为 `string[]` 文件路径数组）。

### PuzzleCaptcha 滑块拼图验证码

属性：`Image`、`PuzzleSize`；方法：`ResetPuzzle()`；事件：`StateChanged`、`VerificationCompleted(sender, PuzzleCaptchaEventArgs e)`（`e.Success`）。

---

## 五、数据展示控件（Data Display）

### Avatar / Badge / Calendar / Carousel

- **`Avatar`**：`Text`, `Image`, `ImageSvg`, `ImageFit` (`TFit.Cover`), `Round`, `Radius`, `Square`, `Loading`, `LoadingProgress`, `EnableHover`, `HoverImageSvg`, `PlayGIF`, `Shadow` 系列。
- **`Badge`**：`Text`, `State` (`TState`: Primary/Default/Success/Error/Processing/Warn), `Fill`, `ForeColor`, `DotRatio` (0.4F), `Gap`, `AutoSize`。
- **`Calendar`**：`Value` (`DateTime`), `MinDate`, `MaxDate`, `ShowButtonToDay`, `ShowChinese`, `Full`, `Radius`；方法 `LoadBadge`、`SetBadge`、`SetMinMax`；事件 `DateChanged`。
- **`Carousel`**：`Image` (`CarouselItemCollection`), `ImageFit` (`TFit.Cover`), `Autoplay`, `Autodelay` (4s), `SelectIndex`, `DotPosition` (`TAlignMini`), `DotSize`, `DotFocusedColor`, `Touch`；事件 `SelectIndexChanged`。

### Collapse & CollapseGroup 折叠面板

- **`Collapse`**：`Items` (`CollapseItemCollection` of `CollapseItem`), `Unique`, `UniqueFull`, `EnableResizing`, `ResizingLineColor`, `ResizingLineThickness`, `AnimationSpeed` (100), `HeaderPadding`, `ContentPadding`, `HeaderBg`；事件 `ExpandChanged`、`ExpandingChanged`、`ButtonClick`。
- **`CollapseGroup`**：支持分组与多列（`ColumnCount`、`Unique`）及带输入/开关的子按钮（`CollapseGroupButton`）。

### Descriptions 描述列表 & Statistic 统计数值

- **`Descriptions`**：`Items` (`DescriptionsItemCollection`), `Title`, `TitleIconSvg`, `Column` (3), `Bordered`, `ItemLayout` (`Horizontal`/`Vertical`), `ColumnWidth` (`Auto`/`Equal`/`Content`), `Colon`。`DescriptionsItem` 支持 `Label`、`Text`、`Value`、`Format`、`Span`（<=0 铺满剩余列）、`ContentType` (`Text`/`Badge`)、`State` (`TState`)。
- **`Statistic`**：`Text`, `Value`, `Back`, `BackExtend`, `BorderWidth`, `BorderColor`, `Radius`, `ChartPieData` (`float?`), `ChartPieColor`, `ChartPieBg`, `ChartLineData` (`double[]?`), `ChartLineColor`。

### Chart 图表（16 种图表）

| 属性/方法/事件 | 说明 |
|:---|:---|
| `ChartType` | `TChartType`: `Area`, `Bar`, `Bubble`, `Doughnut`, `HorizontalBar`, `Line`, `Pie`, `PolarArea`, `Radar`, `Scatter`, `Spline`, `SplineArea`, `StackedBar`, `StackedHorizontalBar`, `SteppedArea`, `SteppedLine` |
| `Title` / `TitleColor` / `ShowLegend` / `ShowGrid` / `ShowAxes` | 标题 / 图例 / 网格 / 坐标轴 |
| `ShowTooltip` / `ShowCursorAxisValue` / `EnablePieHoverValue` / `ShowRadarValues` | 悬浮提示 / 游标轴值 / 饼图悬停 / 雷达值 |
| `EnableAnimation` / `AnimationDuration` | 动画开关与时长（默认 200ms） |
| `AddDataset(ChartDataset)` / `RemoveDataset` / `ClearDatasets` / `RefreshChart` | 数据集管理 |
| 事件：`PointClick`、`AreaClick`、`PointHover` | 交互事件 |

### AxisChart 坐标图（2.4.24+）

> 轻量数值坐标图控件（纯 GDI+，无第三方绘图库）：支持线性 / 对数（log10、log2）坐标、优先数系刻度、折线系列、旋转文字注释与 x / y 选择十字线。与 `Chart` 分工：`Chart` 用类目轴，`AxisChart` 用**真实数值轴**做精确读数（工程曲线、选型图）。DefaultProperty: `Text`，DefaultEvent: `SelectionChanged`。

| 属性 / 方法 / 事件 | 说明 |
|:---|:---|
| `Text` / `XAxis` / `YAxis` / `Selection` / `Theme` | 标题 / X 轴配置（`AxisOption`） / Y 轴配置 / 选择十字线（`AxisSelection`） / 主题（`AxisTheme?`，默认跟随 AntdUI） |
| `AllowSelect` / `EnableZoom` / `EnablePan` / `EnableDoubleClickReset` / `ReadOnlyView` / `ZoomFactor` | 点击设置选择点 / 滚轮缩放 / 拖拽平移 / 双击复位 / 只读视图 / 缩放系数（0.82F） |
| `ShowCrosshair` / `ShowLegend` / `ShowGrid` / `ShowMinorGrid` / `EmptyText` | 鼠标十字线 / 图例 / 网格 / 次网格 / 空数据提示 |
| `AddLine(name, double[] xs, double[] ys[, Color color])` | 添加折线，返回 `AxisSeries`（`ShowMarkers`、`MarkerShape`、`LineStyle` 等可设） |
| `AddText(text, double x, double y)` | 添加注释，返回 `AxisAnnotation`（`SetRotation(-45)`、`SetStyle(...)`） |
| `Clear()` / `AutoScale()` / `ResetView()` / `RefreshData()` / `RenderImage(w, h, scale)` / `SaveImage(path, w, h, scale)` | 清空 / 重新计算范围 / 复位视图 / 数据就地修改后刷新 / 渲染位图 / 导出 PNG |
| 事件 `SelectionChanged(sender, AxisSelectionEventArgs e)` | `e.X`、`e.Y`（真实数据值）、`e.ChangedX`、`e.ChangedY`、`e.Finished` |
| 事件 `PointPicked(sender, AxisPickEventArgs e)` | `e.X`、`e.Y`、`e.Series`、`e.PointIndex`、`e.HasPoint` |

`AxisOption`：`Scale` (`AxisScale`: Linear/Log10/Log2)、`Min` / `Max`（数据值，自动）、`SetLimits(min, max)` / `ClearLimits()`、`Title`、`NumberFormat`（`0.###`）、`KiloSuffix`、`Formatter`、`Ticks`、`TickSeries` (`PreferredNumberSeries`: None/R5/R10/R20/R40)、`ShowLabels` / `ShowGrid` / `ShowMinorGrid` / `ShowAxisLine` / `ShowTickMarks`、`LabelColor` / `TitleColor` / `GridColor` / `MinorGridColor` / `AxisColor` 等。
`AxisSelection`：`Visible`、`X` / `Y`、`Set(x, y)` / `SetX(x)` / `SetY(y)` / `Hide()`、`ShowVertical` / `ShowHorizontal` / `ShowPoint` / `ShowLabel`、`LabelFormat`（`{0}`=X、`{1}`=Y）、`Draggable`。
`AxisTheme`：`CreateDefault()` / `CreateDark()`；`AxisSeries`：`Name`、`X`、`Y`、`Color`、`LineWidth`、`LineStyle`、`DashPattern`、`ShowLine`、`ShowMarkers`、`MarkerShape`、`MarkerSize`、`Visible`、`Tag`；`AxisAnnotation`：`Text`、`X`、`Y`、`Color`、`Font`、`Rotation`、`Alignment`、`BackColor`、`BorderColor`、`Padding`、`CornerRadius`、`OffsetX`、`OffsetY`、`Visible`、`Tag`。

```csharp
var chart = new AntdUI.AxisChart
{
    Dock = DockStyle.Fill,
    Text = "普通 V 带选型",
};
chart.XAxis.Scale = AntdUI.AxisScale.Log10;
chart.YAxis.Scale = AntdUI.AxisScale.Log10;
chart.XAxis.Title = "计算功率 Pca/kW";
chart.YAxis.Title = "小带轮转速 n1(r/min)";
chart.XAxis.SetLimits(0.8, 250);
chart.YAxis.SetLimits(100, 5000);
chart.XAxis.TickSeries = AntdUI.PreferredNumberSeries.R10;
chart.YAxis.TickSeries = AntdUI.PreferredNumberSeries.R10;

var z = chart.AddLine("Z", new double[] { 0.8, 5.0, 5.74 }, new double[] { 370, 2596, 3816.3 }, Color.FromArgb(40, 167, 69));
z.ShowMarkers = true;
chart.AddText("dd1=50~71mm", 1.6, 1600).SetRotation(-45);
chart.Selection.LabelFormat = "Pca = {0} kW\r\nn1 = {1} r/min";
chart.Selection.Set(5.0, 1500);
chart.SelectionChanged += (s, e) => Console.WriteLine($"{e.X}, {e.Y}");
chart.PointPicked += (s, e) => Console.WriteLine($"{e.HasPoint} {e.Series?.Name} #{e.PointIndex}");
```

### Markdown / ChatList / MsgList

- **`Markdown`**：支持标题、表格、代码块（含 Diff 高亮）、引用、GitHub 提示块及 AI 流式渲染。
  - 属性：`Text`, `AutoScroll` (true), `Selectable` (true), `BasePath`, `LinkNavigation`, `StreamInterval` (30ms) 等颜色主题属性。
  - 方法：`SetMarkdown(md, resetScroll)`, `Append(text)`, `AppendLine(text)`, `CompleteStreaming()`, `Clear()`, `LoadDocument(path, anchor)`, `ScrollToBottom()`, `ScrollToAnchor(anchor)`, `SetImage(url, bytes)`, `Copy()`, `SelectAll()`。
  - 事件：`LinkClick`, `ImageRequest`。
- **`ChatList`**（全名 `AntdUI.Chat.ChatList`，注意命名空间）：聊天气泡列表（`AntdUI.Chat.TextChatItem` / `AntdUI.Chat.MdChatItem` / `TipChatItem`），支持 `AddToBottom`、`ToBottom()`、`ScrollLine`、`IconLess`、`ItemClick`、`ItemIconClick`、`ItemImageClick`。
- **`MsgList`**（全名 `AntdUI.Chat.MsgList`）：会话/消息列表（`MsgItem` 支持 `Icon`、`Name`、`Text`、`Badge`、`Count`、`Time`）；事件 `ItemSelected`、`ItemClick`、`ItemDoubleClick`、`NonItemClick`。

### Label / LabelTime / LabelLed / HyperlinkLabel

- **`Label`**：`Text`, `TextAlign`, `TextMultiLine` (true), `AutoSize`, `AutoEllipsis`, `ShowTooltip`, `Prefix` / `PrefixSvg` / `PrefixColor`, `Suffix` / `SuffixSvg` / `SuffixColor`, `BorderColor` / `BorderWidth` / `Radius` / `BorderAlign`, `ColorExtend`, `Shadow`, `Rotate`。
- **`LabelTime`**：实时/格式化时间文本显示。
- **`LabelLed`**：LED 点阵风格文本显示（`TextAlign` 等）。
- **`HyperlinkLabel`**：支持超链接片段点击与样式定制的文本控件。

### Preview / ImagePreview / Image3D

- **`Preview`**：静态方法 `AntdUI.Preview.open(new AntdUI.Preview.Config(form, images) { Loop = true, MaskClosable = true })`，支持缩放、旋转、翻转、自定义按钮及 `ImageTextContent`。
- **`ImagePreview`**：嵌入式图片预览控件。
- **`Image3D`**：支持 3D 翻转/倾斜、边框、`ShowText`、`TextAlign` 的图片展示控件。

### Segmented 分段控制器

> DefaultProperty: `Items`，DefaultEvent: `SelectIndexChanged`

属性：`Items` (`SegmentedItem[]`), `SelectIndex` (0), `TextAlign` (`TAlignFlow`), `IconAlign` (`TAlignMini`), `Full`, `Vertical`, `Radius`, `Round`, `BarPosition` (`TAlignMini`)；事件：`SelectIndexChanged(sender, IntEventArgs e)`、`ItemClick`。

### Table & EditableTable 表格

> DefaultProperty: `Columns`，DefaultEvent: `CellClick`

| 属性 | 说明 | 类型 | 默认值 |
|:---|:---|:---|:---|
| `DataSource` | 数据源（`List<T>`、`DataTable`、或用 `Binding(BindingList<T>)`） | object? | null |
| `Columns` | 列集合 | `ColumnCollection` | null |
| `AutoSizeColumnsMode` | 列宽自动模式（`Auto` / `Fill`） | `ColumnsMode` | Auto |
| `Bordered` / `BorderRenderMode` | 列边框 / 渲染模式 (`TableBorderMode`) | bool / enum | false / None |
| `FixedHeader` / `VisibleHeader` | 固定表头 / 显示表头 | bool | true / true |
| `VirtualMode` | 虚拟模式（大数据仅渲染可见行） | bool | false |
| `EditMode` / `EditInputStyle` / `EditSelection` / `EditAutoHeight` | 编辑模式 / 输入样式 / 选中 / 自动行高 | enum / bool | None / Default / None / false |
| `EnableHeaderResizing` / `ColumnDragSort` | 手动调列宽 / 列拖拽排序 | bool | false |
| `MultipleRows` / `SelectedIndex` / `SelectedIndexs` | 多选行 / 选中索引 | bool / int / int[] | false / -1 |
| `CellFocusedStyle` / `EnableFocusNavigation` | 焦点单元格样式 (`TableCellFocusedStyle`) / 自动跳转 | enum / bool | null / false |
| `StackedHeaderRows` / `Summary` / `SummaryCustomize` | 堆叠表头 / 汇总栏 / 内置汇总定制 | - | null / null / false |
| `ShowTip` / `ScrollBarAvoidHeader` | 省略提示 / 滚动条避开表头 | bool | true / false |

常用方法：`Binding(BindingList<T>)`、`Refresh()`、`SelectedIndexsReal()`、`SelectedsReal()`、`SelectedsTree()`、`GetVisibleRange()`、`ScrollLine()`、`ScrollColumn()`、`EnterEditMode()`、`ExpandAll()`、`AddMergedRegion()`、`ToDataTable()`。

常用事件：`CellClick`、`CellDoubleClick`、`CellClickBegin`、`CellButtonClick(sender, TableButtonEventArgs e)`（按钮为 `e.Btn`）、`CheckedChanged`、`SetRowStyle`、`SortModeChanged`、`FilterDataChanged`、`SelectIndexChanged`、`CellBeginEdit`、`CellEndEdit`、`CellEditComplete`、`ColumnWidthChanged`（手动拖拽调列宽后，`e.Column`、`e.Index`、`e.OldWidth`、`e.Width`）、`RowBeginDragging` / `RowEndDragging`（行拖拽，`e.IndexOrigin` / `e.IndexNew` / `e.Record`，Begin 可 `e.Cancel = true`）、`ColumnBeginDragging` / `ColumnEndDragging`（列拖拽，`e.IndexOrigin` / `e.IndexNew` / `e.Column`，Begin 可取消）。

**`Column` 核心属性**：`Key`、`Title`、`Width` (`string?`)、`MinWidth` / `MaxWidth` (`string?`)、`Fixed`、`Align` (`ColumnAlign`)、`ColAlign`、`SortOrder`、`SortMode`、`Filter` (`FilterOption`)、`Ellipsis`、`LineBreak`、`Wrap` / `WrapCount` / `SetWrap()`、`Render` (`Func<object?, object, int, object?>?`，插槽：返回自定义单元格对象)。**`Column` 没有 `GetValue` / `SetValue` 属性**（`Table` 对普通 POCO 行通过 `TypeDescriptor` 反射取值，AOT 下请改用 `AntItem` / `AntList<T>`，见下）。派生列：`ColumnCheck`、`ColumnRadio`、`ColumnSwitch`、`ColumnSort`、`ColumnSelect`。

**AOT 安全绑定（官方推荐）**：使用 `AntdUI.AntItem[]` 作为行数据（或 `AntList<AntItem[]>` 获得增删改通知），**完全不需要反射**；`DataSource` 赋 `List<AntItem[]>` 或 `table.Binding(new AntList<AntItem[]>())` 均可：

```csharp
var rows = new List<AntdUI.AntItem[]>
{
    new AntdUI.AntItem[]
    {
        new AntdUI.AntItem("Id", 1),
        new AntdUI.AntItem("Name", "张三"),
        new AntdUI.AntItem("Status", new AntdUI.CellBadge(AntdUI.TState.Success, "启用")),
    },
};
table.DataSource = rows;                       // 或 table.Binding(new AntdUI.AntList<AntdUI.AntItem[]>(rows));
table.Columns = new AntdUI.ColumnCollection
{
    new AntdUI.Column("Id", "ID") { Width = "60" },
    new AntdUI.Column("Name", "姓名"),
    new AntdUI.Column("Status", "状态"),
};
```

> 普通实体类 + `table.Binding(BindingList<T>)` 在运行时可用（通过 `TypeDescriptor` 反射），但**不是零反射**，AOT 下会丢失列值；实体类继承 `NotifyProperty` 只解决属性变更通知，不解决反射取值。列级自定义渲染用 `Column.Render`。

**`ICell` 单元格组件**：`CellText`、`CellBadge`、`CellTag`、`CellImage`、`CellButton`、`CellLink`、`CellProgress`、`CellDivider`、`CellCheckbox`、`CellRadio`、`CellSwitch`。

**`EditableTable`**（继承 `Table`，PR #182）：行级编辑表格。`BuiltinActions = true` 启用内置操作列；`SetEditor(key, TEditorType).SetRequired(...).SetMaxLength(...).SetRange(...).SetItems(...)`；方法 `AddRecord(record, int position = -1)`、`CopyRecord(record)`、`BeginRowEdit(record)`、`SaveRow()`、`CancelRow()`、`DeleteRow(record, bool confirm = true)`；事件 `RowSaving`（`e.Cancel = true` 拦截）、`RowSaved`、`RowCanceled`、`RowDeleted`、`RowAdded`。

### Tag / Timeline / Tooltip / Tree / Tour

- **`Tag`**（`2.4.21` 对齐了大部分 `Button` 属性）：`Text`, `Type` (`TTypeMini`), `Image`, `ImageSvg`, `CloseIcon` (`bool`), `BorderWidth`, `Radius`, `AutoSize`, `TextAlign`, `TextMultiLine`；事件：`CloseChanged`。
- **`Timeline`**：`Items` (`TimelineItem[]`), `Gap`, `FontDescription`；`TimelineItem(text, description)` 支持 `Type` (`TTypeMini`), `IconSvg`, `DescriptionFore`；事件 `ItemClick`。
- **`Tooltip`**：静态方法 `AntdUI.Tooltip.open(ctrl, "提示文本", TAlign.Top)` 或 `AntdUI.Tooltip.open(new AntdUI.Tooltip.Config(ctrl, "提示文本") { ... })`；或作为组件 `TooltipComponent` 挂在设计器控件上。
- **`Tree`**：`Items` (`TreeItemCollection`), `SelectItem`, `Checkable`, `CheckStrictly`, `Multiple`, `BlockNode`, `Draggable`, `DragHandleVisible`, `DragAutoExpandDelay`, `VirtualMode`, `EmptyText`。`TreeItem` 通过 `Sub.Add(...)` / `.SetSub(...)` 添加子节点，支持 `Expand`、`Checked`、`IconSvg`、`SetBadge`。事件：`SelectChanged` (`e.Item`)、`CheckedChanged`、`BeforeExpand`、`AfterExpand`、`Drop`、`DropDone`。
- **`Tour`**：漫游式引导：`AntdUI.Tour.open(this, result => { switch(result.Index) { case 0: result.Set(ctrl1); break; ... } })`。

---

## 六、反馈控件（Feedback）

### Alert 警告提示

| 属性 | 说明 | 类型 | 默认值 |
|:---|:---|:---|:---|
| `Text` / `TextTitle` | 内容 / 标题 | string? | null |
| `Icon` / `IconSvg` / `IconCustom` | 状态类型 (`TType`) / 自定义 SVG / 图片 | `TType` / string? / Image? | None / null / null |
| `CloseIcon` | 显示关闭按钮 | bool | false |
| `Loop` / `LoopOverflow` / `LoopSpeed` | 文本轮播 / 溢出轮播 / 速率 | bool / bool / int | false / false / 10 |
| `TextColor` / `TextTitleColor` / `Radius` / `BorderWidth` | 自定义文字色 / 圆角 / 边框 | Color? / int / float | null / 6 / 0F |

### Drawer 抽屉

> `Drawer.Config` 无 `Width` 属性，大小由 `Content` 控件自身的 `Width` / `Height` 决定。

`Drawer.Config(Form form, Control content)`：`Align` (`TAlignMini`: Left/Right/Top/Bottom)、`Padding` (24)、`Mask` (true)、`MaskClosable` (true)、`DisplayDelay` (100)、`Dispose` (true)、`ColorScheme` (`TAMode`)、`OnLoad`、`OnClose`。支持异步等待：`await AntdUI.Drawer.wait(form, control, TAlignMini.Right)`。

### Message / Notification / Modal / Spin / Watermark

- **`Message`**：静态方法 `info/success/warn/error(targetOrForm, text, font?, autoClose?)`、`loading(targetOrForm, text, Func<Config, Task> call)`（回调内调用 `config.OK(...)` / `config.Error(...)`）、`close_all()`、`close_id(id)`。`Message.Config`：`AutoClose`（秒，默认 6）、`Align` (`TAlignFrom`)、`ShowInWindow`、`ClickClose`、`EnableSound`、`TopMost`。
- **`Notification`**：`Notification.open(new Notification.Config(targetOrForm, title, text, TType.Success, TAlignFrom.TR) { AutoClose = 5 })`（**没有** `(Form, string, string)` 三参构造；`Icon` / `Align` 由带 `TType` / `TAlignFrom` 的构造参数传入，也可用 `Notification.success/info/warn/error(form, title, text, align, font, autoClose)`）。支持 `Link` / `Links` 超链接、`OnClose`、`close_all()`、`close_id()`。
- **`Modal`**：`Modal.open(new Modal.Config(targetOrForm, title, content) { ... })`（返回 `DialogResult`）。**没有 `openAsync`**：需要异步确认时用 `Config.OnOkAsync` / `Config.OnBtnsAsync`（返回 `Task<bool>`），或用 `Spin.open` 包住后续异步逻辑。常用配置：`Width` (416)、`OkText`、`CancelText`、`OkType` (`TTypeMini`)、`Icon` (`TType`)、`CloseIcon`、`MaskClosable`、`Keyboard`、`Resizable`、`Btns`、`OnOk`、`OnOkAsync`、`OnBtns`、`OnBtnsAsync`、`LoadingDisableCancel`。
- **`Spin`**：所有 `IControl` 支持 `.Spin(cfg => { ... }, () => { ... })`；静态方法 `await AntdUI.Spin.open(ctrl, "加载中...", async cfg => { ... })`（执行完自动关闭，无需手动调用 close）。
- **`Watermark`**：控件形式或静态 `Watermark.open(this, "主水印", "副水印")` / `Watermark.open(new Watermark.Config(this, "...")...)`，支持 `Opacity`、`Rotate`、`Gap`、`IsScreen`、`ImageSvg`。

---

## 七、窗体、右键菜单与状态组件

- **窗体基类**：
  - `AntdUI.BaseForm`：DPI 基础窗口（`AutoHandDpi`, `Mode` (`TAMode`), `DisableTheme`, `IsMax`, `IsFull`, `EnableHitTest`, `Theme()`, `AutoDpi()`）。
  - `AntdUI.Window`：继承 `BaseForm`，隐藏系统标题栏的原生无边框窗口（`Resizable`, `BorderColor`, `DraggableMouseDown()`）。
  - `AntdUI.BorderlessForm`：继承 `BaseForm`，GDI 阴影无边框窗口（`UseDwm`, `Radius`, `Shadow`, `ShadowColor`, `BorderWidth`, `BorderColor`）。
  - ⚠️ **过时提醒**：`Dark` 属性已标记 `[Obsolete("use Mode")]`，请统一使用 `Mode = AntdUI.TAMode.Auto / Light / Dark`。
- **`ContextMenuStrip`**：`AntdUI.ContextMenuStrip.open(new AntdUI.ContextMenuStrip.Config(target, call, items))`（构造参数顺序为 `target, call, items, sleep = 0`），支持 `ContextMenuStripItem`（含 `Sub`、`SubText`、`IconSvg`、`BackExtend`）、`ContextMenuStripItemDivider`、`ContextMenuStripItemButtons`。
- **状态指示组件**：`Battery`（电量）、`Signal`（信号强度）、`Shield`（徽章标签）。

---

## 八、枚举类型完整参考

| 枚举 | 值 | 用途 |
|:---|:---|:---|
| `TMode` | `Light`, `Dark` | 全局颜色模式（无 `Auto`，跟随系统用 `TAMode.Auto`） |
| `TAMode` | `Auto`, `Light`, `Dark` | 窗体/控件级色彩模式 |
| `TTypeMini` | `Default`, `Primary`, `Success`, `Error`, `Warn`, `Info` | 按钮/Tag/Modal 按钮类型（注意是 `Warn`） |
| `TType` | `None`, `Success`, `Info`, `Warn`, `Error` | 状态/校验/通知类型 |
| `TState` | `Primary`, `Default`, `Success`, `Error`, `Processing`, `Warn` | Badge / Descriptions 状态 |
| `TShape` | `Default`, `Circle`, `Round` | 控件形状 |
| `TShapeProgress` | `Default`, `Circle`, `Round`, `Mini`, `Steps` | Progress 形状 |
| `TAlign` | `None`, `TL`, `Top`, `TR`, `RT`, `Right`, `RB`, `BR`, `Bottom`, `BL`, `LB`, `Left`, `LT` | 12 方向定位 |
| `TAlignMini` | `None`, `Top`, `Right`, `Bottom`, `Left` | 四方向 |
| `TAlignFrom` | `TL`, `Top`, `TR`, `BR`, `Bottom`, `BL` | 弹出位置 |
| `TAlignFlow` | `LeftCenter`, `Left`, `Center`, `RightCenter`, `Right` | FlowPanel 对齐 |
| `TFit` | `Fill`, `Contain`, `Cover`, `None` | 图片缩放布局 |
| `TAutoSize` | `None`, `Auto`, `Width`, `Height` | 自动尺寸 |
| `TVariant` | `Outlined`, `Underlined` | Input 形态变体 |
| `TOrientation` | `None`, `Left`, `Right` | Divider / Menu 对齐 |
| `TJoinMode` | `None`, `Left`, `Right`, `LR`, `Top`, `Bottom`, `TB` | 组合控件拼接方向 |
| `TEditMode` | `None`, `Click`, `DoubleClick` | Table 编辑触发方式 |
| `ColumnsMode` | `Auto`, `Fill` | Table 列宽模式 |
| `TableBorderMode` | `None`, `Pen`, `High` | Table 边框渲染模式 |
| `TableCellFocusedStyle` | `None`, `Dash`, `Solid` | Table 焦点单元格样式 |
| `TableTreeStyle` | `Button`, `Arrow`, `ArrowFill` | Table 树形箭头样式 |
| `TMenuMode` | `Inline`, `Vertical`, `Horizontal`, `Horizontal_Arrow`, `InlineNoText` | Menu 模式 |
| `TFocusMode` | `None`, `Has`, `Line`, `Border` | Menu 焦点样式 |
| `Trigger` | `Click`, `Hover`, `DoubleClick` | 触发方式 |
| `TColorMode` | `Hex`, `Rgb` | ColorPicker 颜色格式 |
| `TDatePicker` | `Date`, `Month`, `Year` | DatePicker 颗粒度 |
| `TStepState` | `Wait`, `Process`, `Finish`, `Error` | Steps 步骤状态 |
| `TabType` | `Line`, `Card`, `Card2` | Tabs 风格 |
| `TabTypExceed` | `None`, `Button`, `LR`, `LR_Shadow` | Tabs 超出样式 |
| `TRotate` | `None`, `Clockwise_90`, `CounterClockwise_90` | 旋转方向 |
| `TreeDropMode` | `Before`, `After`, `Into` | Tree 拖拽放置模式 |
| `TouchKeyboardMode` | `Disabled`, `Accessibility`, `OpenOsk` | 触屏屏幕键盘模式 |
| `DpiMode` | `Default`, `Compatible` | DPI 缩放策略 |
| `TChartType` | `Area`, `Bar`, `Bubble`, `Doughnut`, `HorizontalBar`, `Line`, `Pie`, `PolarArea`, `Radar`, `Scatter`, `Spline`, `SplineArea`, `StackedBar`, `StackedHorizontalBar`, `SteppedArea`, `SteppedLine` | Chart 图表类型 |
| `AxisScale` | `Linear`, `Log10`, `Log2` | AxisChart 刻度类型 |
| `MarkerShape` | `None`, `Circle`, `Square`, `Diamond` | AxisSeries 标记形状 |
| `PreferredNumberSeries` | `None`, `R5`, `R10`, `R20`, `R40` | 对数轴优先数系刻度 |
| `TStepType` | `Default`, `Dot`, `Milestone` | Steps 步骤形态 |
| `TStepTitlePlacement` | `Horizontal`, `Vertical` | Steps 标题位置 |
| `TEditInputStyle` | `Default`, `Full`, `Excel` | Table 编辑输入框样式 |
| `TEditSelection` | `None`, `First`, `Last`, `All` | Table 编辑文本选择 |
| `TableWrapGap` | `Fixed`, `SpaceBetween` | Column 换行间距模式 |
