# AntdUI 常用场景代码模板

> 所有模板均已按 AntdUI 2.4.21+ 实测 API 校准：继承 `Window` / `BaseForm`、使用 `PageHeader` 标题栏、内置 SVG 图标名字符串、事件参数与容器属性。

---

## 1. 完整登录窗口

```csharp
public partial class LoginForm : AntdUI.Window
{
    private AntdUI.Input inputUser;
    private AntdUI.Input inputPwd;
    private AntdUI.Checkbox cbRemember;
    private AntdUI.Button btnLogin;

    public LoginForm()
    {
        InitializeComponent();
        BuildUI();
    }

    void BuildUI()
    {
        Mode = AntdUI.TAMode.Auto;
        Size = new Size(400, 480);
        Text = "用户登录";

        var header = new AntdUI.PageHeader
        {
            Dock = DockStyle.Top,
            Height = 42,
            Text = "用户登录",
            ShowButton = true,
            MaximizeBox = false,
            DragMove = true,
        };

        var panel = new AntdUI.Panel
        {
            Dock = DockStyle.Fill,
            Radius = 0,
            InnerPadding = new Padding(36, 20, 36, 24),
        };

        var title = new AntdUI.Label
        {
            Text = "欢迎登录",
            Font = new Font("微软雅黑", 18F, FontStyle.Bold),
            Dock = DockStyle.Top,
            Height = 56,
            TextAlign = ContentAlignment.MiddleCenter,
        };

        inputUser = new AntdUI.Input
        {
            PlaceholderText = "请输入用户名",
            PrefixSvg = "UserOutlined",
            AllowClear = true,
            Dock = DockStyle.Top,
            Margin = new Padding(0, 0, 0, 12),
            Height = 40,
        };

        inputPwd = new AntdUI.Input
        {
            PlaceholderText = "请输入密码",
            PrefixSvg = "LockOutlined",
            UseSystemPasswordChar = true,
            Dock = DockStyle.Top,
            Margin = new Padding(0, 0, 0, 12),
            Height = 40,
        };

        cbRemember = new AntdUI.Checkbox
        {
            Text = "记住密码",
            Dock = DockStyle.Top,
            Height = 32,
            Margin = new Padding(0, 0, 0, 16),
        };

        btnLogin = new AntdUI.Button
        {
            Text = "登 录",
            Type = AntdUI.TTypeMini.Primary,
            Dock = DockStyle.Top,
            Height = 44,
            Shape = AntdUI.TShape.Round,
        };
        btnLogin.Click += BtnLogin_Click;

        panel.Controls.AddRange(new Control[]
        {
            btnLogin, cbRemember, inputPwd, inputUser, title
        });
        Controls.Add(panel);
        Controls.Add(header);
    }

    private async void BtnLogin_Click(object? sender, EventArgs e)
    {
        if (string.IsNullOrWhiteSpace(inputUser.Text))
        {
            inputUser.Status = AntdUI.TType.Error;
            AntdUI.Message.warn(this, "请输入用户名");
            return;
        }
        inputUser.Status = AntdUI.TType.None;

        if (string.IsNullOrWhiteSpace(inputPwd.Text))
        {
            inputPwd.Status = AntdUI.TType.Error;
            AntdUI.Message.warn(this, "请输入密码");
            return;
        }
        inputPwd.Status = AntdUI.TType.None;

        btnLogin.Loading = true;
        try
        {
            bool ok = await AuthService.LoginAsync(inputUser.Text, inputPwd.Text);
            if (ok)
            {
                AntdUI.Message.success(this, "登录成功");
                new MainForm().Show();
                Hide();
            }
            else
            {
                AntdUI.Message.error(this, "用户名或密码错误");
            }
        }
        finally
        {
            btnLogin.Loading = false;
        }
    }
}
```

---

## 2. 主窗口布局（PageHeader + 侧边 Menu + 内容区）

```csharp
public partial class MainForm : AntdUI.Window
{
    private AntdUI.PageHeader pageHeader;
    private AntdUI.Menu menu;
    private AntdUI.Panel panelContent;

    public MainForm()
    {
        InitializeComponent();
        BuildLayout();
    }

    void BuildLayout()
    {
        Mode = AntdUI.TAMode.Auto;
        Size = new Size(1200, 800);
        MinimumSize = new Size(860, 600);

        pageHeader = new AntdUI.PageHeader
        {
            Dock = DockStyle.Top,
            Height = 48,
            ShowIcon = true,
            ShowButton = true,
            DragMove = true,
            DividerShow = true,
            Text = "管理系统",
        };

        menu = new AntdUI.Menu
        {
            Dock = DockStyle.Left,
            Width = 220,
            Unique = true,
            Indent = true,
        };
        BuildMenu();
        menu.SelectChanged += Menu_SelectChanged;

        panelContent = new AntdUI.Panel
        {
            Dock = DockStyle.Fill,
            AutoScroll = true,
            Radius = 0,
            InnerPadding = new Padding(16),
        };

        Controls.Add(panelContent);
        Controls.Add(menu);
        Controls.Add(pageHeader);
    }

    void BuildMenu()
    {
        menu.Items.Add(new AntdUI.MenuItem("首页", "HomeOutlined") { Tag = "home" });

        var dataMenu = new AntdUI.MenuItem("数据管理", "DatabaseOutlined");
        dataMenu.Sub.Add(new AntdUI.MenuItem("用户列表") { Tag = "users" });
        dataMenu.Sub.Add(new AntdUI.MenuItem("订单管理") { Tag = "orders" });
        menu.Items.Add(dataMenu);

        var sysMenu = new AntdUI.MenuItem("系统设置", "SettingOutlined");
        sysMenu.Sub.Add(new AntdUI.MenuItem("基础配置") { Tag = "config" });
        sysMenu.Sub.Add(new AntdUI.MenuItem("权限管理") { Tag = "roles" });
        menu.Items.Add(sysMenu);
    }

    void Menu_SelectChanged(object sender, AntdUI.MenuSelectEventArgs e)
    {
        panelContent.Controls.Clear();
        Control page = e.Value.Tag switch
        {
            "home"   => new HomePage(),
            "users"  => new UsersPage(),
            "orders" => new OrdersPage(),
            _        => new AntdUI.Label { Text = "页面建设中...", Dock = DockStyle.Fill, TextAlign = ContentAlignment.MiddleCenter },
        };
        page.Dock = DockStyle.Fill;
        panelContent.Controls.Add(page);
    }
}
```

---

## 3. 数据表格 CRUD 页面（Table + Pagination + Spin）

```csharp
public class UsersPage : UserControl
{
    private AntdUI.Table table;
    private AntdUI.Input searchInput;
    private AntdUI.Button btnAdd, btnRefresh;
    private AntdUI.Pagination pagination;

    private List<UserRow> allData = new();
    private int pageSize = 20;

    public UsersPage()
    {
        BuildUI();
        LoadData(1, pageSize);
    }

    void BuildUI()
    {
        var toolbar = new AntdUI.StackPanel
        {
            Dock = DockStyle.Top,
            Height = 52,
            Gap = 8,
            Padding = new Padding(0, 8, 0, 8),
        };

        searchInput = new AntdUI.Input
        {
            Width = 240,
            PlaceholderText = "搜索用户名...",
            SuffixSvg = "SearchOutlined",
            AllowClear = true,
        };
        searchInput.TextChanged += (s, e) => DoSearch();

        btnRefresh = new AntdUI.Button
        {
            Text = "刷新",
            IconSvg = "ReloadOutlined",
        };
        btnRefresh.Click += (s, e) => LoadData(pagination.Current, pageSize);

        btnAdd = new AntdUI.Button
        {
            Text = "新增用户",
            Type = AntdUI.TTypeMini.Primary,
            IconSvg = "PlusOutlined",
        };
        btnAdd.Click += BtnAdd_Click;

        toolbar.Controls.AddRange(new Control[] { searchInput, btnRefresh, btnAdd });

        table = new AntdUI.Table
        {
            Dock = DockStyle.Fill,
            Bordered = true,
            FixedHeader = true,
            AutoSizeColumnsMode = AntdUI.ColumnsMode.Fill,
            ShowTip = true,
        };
        table.Columns = new AntdUI.ColumnCollection
        {
            new AntdUI.Column("Id", "ID") { Width = "70", Fixed = true, Align = AntdUI.ColumnAlign.Center },
            new AntdUI.Column("Name", "姓名") { Width = "120" },
            new AntdUI.Column("Email", "邮箱") { Width = "200" },
            new AntdUI.Column("Role", "角色") { Width = "100" },
            new AntdUI.Column("StatusTag", "状态") { Width = "90", Align = AntdUI.ColumnAlign.Center },
            new AntdUI.Column("Btns", "操作") { Width = "150", Fixed = true, Align = AntdUI.ColumnAlign.Center },
        };
        table.CellButtonClick += Table_CellButtonClick;

        pagination = new AntdUI.Pagination
        {
            Dock = DockStyle.Bottom,
            Height = 44,
            Total = 0,
            PageSize = pageSize,
            ShowSizeChanger = true,
        };
        pagination.ValueChanged += (s, e) => LoadData(e.Current, e.PageSize);

        Controls.Add(table);
        Controls.Add(pagination);
        Controls.Add(toolbar);
    }

    async void LoadData(int page, int size)
    {
        await AntdUI.Spin.open(this, "加载中...", async cfg =>
        {
            var result = await UserService.GetPageAsync(page, size);
            this.Invoke(() =>
            {
                allData = result.Items;
                table.DataSource = allData;
                pagination.Total = result.Total;
            });
        });
    }

    void DoSearch()
    {
        string kw = searchInput.Text.Trim();
        table.DataSource = allData
            .Where(u => string.IsNullOrEmpty(kw) || u.Name.Contains(kw, StringComparison.OrdinalIgnoreCase))
            .ToList();
    }

    async void BtnAdd_Click(object? sender, EventArgs e)
    {
        var editForm = new UserEditForm();
        var result = await AntdUI.Modal.openAsync(
            new AntdUI.Modal.Config(FindForm()!, "新增用户", editForm)
            {
                Width = 520,
                OkText = "保存",
                CloseIcon = true,
                OnOk = _ => editForm.Validate(),
            }
        );
        if (result == DialogResult.OK)
        {
            await UserService.CreateAsync(editForm.GetModel());
            LoadData(1, pageSize);
            AntdUI.Message.success(FindForm()!, "用户创建成功");
        }
    }

    async void Table_CellButtonClick(object sender, AntdUI.TableButtonEventArgs e)
    {
        if (e.Record is not UserRow row) return;

        if (e.Btn.Id == "edit")
        {
            var editForm = new UserEditForm(row);
            var result = await AntdUI.Modal.openAsync(
                new AntdUI.Modal.Config(FindForm()!, "编辑用户", editForm)
                {
                    Width = 520,
                    OkText = "保存",
                    OnOk = _ => editForm.Validate(),
                }
            );
            if (result == DialogResult.OK)
            {
                await UserService.UpdateAsync(editForm.GetModel());
                LoadData(pagination.Current, pageSize);
            }
        }
        else if (e.Btn.Id == "delete")
        {
            var confirm = AntdUI.Modal.open(
                new AntdUI.Modal.Config(FindForm()!, "确认删除", $"确定删除用户 {row.Name} 吗？")
                {
                    OkType = AntdUI.TTypeMini.Error,
                    OkText = "删除",
                    Icon = AntdUI.TType.Warn,
                }
            );
            if (confirm == DialogResult.OK)
            {
                await UserService.DeleteAsync(row.Id);
                LoadData(pagination.Current, pageSize);
                AntdUI.Notification.open(new AntdUI.Notification.Config(FindForm()!, "删除成功", $"用户 {row.Name} 已删除")
                {
                    Icon = AntdUI.TType.Success,
                    Align = AntdUI.TAlignFrom.TR,
                    AutoClose = 4,
                });
            }
        }
    }
}
```

---

## 4. 带验证的弹性表单（GridPanel.Span + Select）

```csharp
public class UserEditForm : UserControl
{
    private AntdUI.Input inputName, inputEmail;
    private AntdUI.Select selectRole;
    private AntdUI.Switch swStatus;
    private AntdUI.DatePicker dpBirthday;
    private AntdUI.InputNumber numAge;

    public UserEditForm(UserRow? user = null)
    {
        Height = 280;
        BuildForm();
        if (user != null) FillData(user);
    }

    void BuildForm()
    {
        var layout = new AntdUI.GridPanel
        {
            Dock = DockStyle.Fill,
            Span = "50% 50%;50% 50%;50% 50%",
            Gap = 16,
            Padding = new Padding(12),
        };

        layout.Controls.Add(CreateField("姓名 *", inputName = new AntdUI.Input { PlaceholderText = "请输入姓名" }));
        layout.Controls.Add(CreateField("邮箱 *", inputEmail = new AntdUI.Input { PlaceholderText = "请输入邮箱" }));

        selectRole = new AntdUI.Select { PlaceholderText = "请选择角色" };
        selectRole.Items.Add(new AntdUI.SelectItem("管理员", "admin"));
        selectRole.Items.Add(new AntdUI.SelectItem("普通用户", "user"));
        layout.Controls.Add(CreateField("角色 *", selectRole));

        layout.Controls.Add(CreateField("生日", dpBirthday = new AntdUI.DatePicker { Format = "yyyy-MM-dd" }));
        layout.Controls.Add(CreateField("年龄", numAge = new AntdUI.InputNumber { Minimum = 1, Maximum = 120, Value = 18 }));
        layout.Controls.Add(CreateField("启用状态", swStatus = new AntdUI.Switch { Checked = true, CheckedText = "启用", UnCheckedText = "禁用" }));

        Controls.Add(layout);
    }

    Panel CreateField(string label, Control ctrl)
    {
        var p = new Panel { Height = 68 };
        var lbl = new AntdUI.Label { Text = label, Dock = DockStyle.Top, Height = 24 };
        ctrl.Dock = DockStyle.Bottom;
        ctrl.Height = 36;
        p.Controls.Add(ctrl);
        p.Controls.Add(lbl);
        return p;
    }

    void FillData(UserRow user)
    {
        inputName.Text = user.Name;
        inputEmail.Text = user.Email;
        selectRole.SelectedValue = user.Role;
        dpBirthday.Value = user.Birthday;
        numAge.Value = user.Age;
        swStatus.Checked = user.IsActive;
    }

    public bool Validate()
    {
        bool ok = true;
        if (string.IsNullOrWhiteSpace(inputName.Text))
        {
            inputName.Status = AntdUI.TType.Error;
            ok = false;
        }
        else inputName.Status = AntdUI.TType.None;

        if (!IsValidEmail(inputEmail.Text))
        {
            inputEmail.Status = AntdUI.TType.Error;
            ok = false;
        }
        else inputEmail.Status = AntdUI.TType.None;

        if (selectRole.SelectedValue == null)
        {
            selectRole.Status = AntdUI.TType.Error;
            ok = false;
        }
        else selectRole.Status = AntdUI.TType.None;

        return ok;
    }

    public UserRow GetModel() => new UserRow
    {
        Name = inputName.Text.Trim(),
        Email = inputEmail.Text.Trim(),
        Role = selectRole.SelectedValue?.ToString() ?? "user",
        Birthday = dpBirthday.Value,
        Age = (int)numAge.Value,
        IsActive = swStatus.Checked,
    };

    static bool IsValidEmail(string email) =>
        System.Text.RegularExpressions.Regex.IsMatch(email, @"^[^@\s]+@[^@\s]+\.[^@\s]+$");
}
```

---

## 5. 实时搜索与防抖过滤

```csharp
// 本地过滤
searchInput.TextChanged += (s, e) =>
{
    string kw = searchInput.Text.Trim();
    table.DataSource = string.IsNullOrEmpty(kw)
        ? originalData
        : originalData.Where(x => x.Name.Contains(kw, StringComparison.OrdinalIgnoreCase)).ToList();
};

// 服务端防抖搜索
System.Windows.Forms.Timer searchTimer = new() { Interval = 400 };
searchTimer.Tick += async (s, e) =>
{
    searchTimer.Stop();
    await LoadDataAsync(1, pageSize, searchInput.Text.Trim());
};
searchInput.TextChanged += (s, e) =>
{
    searchTimer.Stop();
    searchTimer.Start();
};
```

---

## 6. 拖拽上传与进度显示（UploadDragger + Progress 0F~1F）

```csharp
var dragger = new AntdUI.UploadDragger
{
    Dock = DockStyle.Top,
    Height = 140,
    Text = "点击或拖拽文件到此区域上传",
    TextDesc = "支持单个或批量上传",
    Multiselect = true,
};

var progress = new AntdUI.Progress
{
    Dock = DockStyle.Top,
    Height = 16,
    Value = 0F, // 注意：AntdUI Progress 的 Value 范围是 0F ~ 1F
    Shape = AntdUI.TShapeProgress.Round,
    ShowInTaskbar = true,
    Visible = false,
};

dragger.DragChanged += (s, e) =>
{
    if (e.Value.Length == 0) return;
    string filePath = e.Value[0];
    progress.Visible = true;
    progress.Value = 0F;

    AntdUI.Message.loading(mainForm, $"上传 {Path.GetFileName(filePath)}...", async cfg =>
    {
        try
        {
            await UploadService.UploadAsync(filePath, ratio01 =>
            {
                this.Invoke(() => progress.Value = ratio01);
            });
            cfg.OK("上传成功");
        }
        catch (Exception ex)
        {
            cfg.Error($"上传失败: {ex.Message}");
        }
        finally
        {
            this.Invoke(() => progress.Visible = false);
        }
    });
};
```

---

## 7. Tree 文件浏览器

```csharp
var tree = new AntdUI.Tree
{
    Dock = DockStyle.Left,
    Width = 240,
    Draggable = false,
};

void LoadDirectory(string path)
{
    tree.Items.Clear();
    var root = new AntdUI.TreeItem(Path.GetFileName(path))
    {
        Expand = true,
        IconSvg = "FolderOpenOutlined",
        Tag = path,
    };
    LoadSubItems(root, path);
    tree.Items.Add(root);
}

void LoadSubItems(AntdUI.TreeItem parent, string dirPath)
{
    foreach (var dir in Directory.GetDirectories(dirPath))
        parent.Sub.Add(new AntdUI.TreeItem(Path.GetFileName(dir)) { IconSvg = "FolderOutlined", Tag = dir });

    foreach (var file in Directory.GetFiles(dirPath))
        parent.Sub.Add(new AntdUI.TreeItem(Path.GetFileName(file)) { IconSvg = "FileOutlined", Tag = file });
}

tree.SelectChanged += (s, e) =>
{
    if (e.Item?.Tag is not string path) return;
    if (File.Exists(path)) OpenFile(path);
    else if (e.Item.Sub.Count == 0) LoadSubItems(e.Item, path);
};
```

---

## 8. 主题切换（浅色/深色 & .NET 10 系统联动）

```csharp
var sw = new AntdUI.Switch
{
    CheckedText = "深色",
    UnCheckedText = "浅色",
    Checked = AntdUI.Config.IsDark,
};
sw.CheckedChanged += (s, e) =>
{
    AntdUI.Config.Mode = e.Value ? AntdUI.TMode.Dark : AntdUI.TMode.Light;
    // 继承 BaseForm / Window / BorderlessForm（Mode = TAMode.Auto）的窗口会自动刷新
};
```

---

## 9. AOT 安全的 Table 数据绑定（零反射）

```csharp
// 使用 Column 的 GetValue / SetValue 委托 + BindingList<T>（100% AOT 安全，无需反射）
public class UserDto : AntdUI.NotifyProperty
{
    public int Id { get; set; }

    string name = "";
    public string Name
    {
        get => name;
        set
        {
            if (name == value) return;
            name = value;
            OnPropertyChanged();
        }
    }
}

table.Columns = new AntdUI.ColumnCollection
{
    new AntdUI.Column("Id", "ID") { Width = "60", GetValue = row => ((UserDto)row).Id },
    new AntdUI.Column("Name", "姓名")
    {
        Width = "140",
        GetValue = row => ((UserDto)row).Name,
        SetValue = (row, val) => ((UserDto)row).Name = val?.ToString() ?? "",
    },
};

var list = new BindingList<UserDto> { new UserDto { Id = 1, Name = "张三" } };
table.Binding(list); // Binding() 自动监听列表增删改并局部刷新
```

---

## 10. 跨线程 UI 更新模板

```csharp
void SafeInvoke(Action action)
{
    if (IsDisposed) return;
    if (InvokeRequired) Invoke(action);
    else action();
}

Task.Run(async () =>
{
    for (int i = 0; i <= 100; i++)
    {
        await Task.Delay(30);
        SafeInvoke(() =>
        {
            progress.Value = i / 100F;
            label.Text = $"进度: {i}%";
        });
    }
    SafeInvoke(() => AntdUI.Message.success(this, "处理完成！"));
});
```

---

## 11. 高分屏与响应式后台骨架

参见 [adaptive 参考指南中的完整实战代码](./adaptation.md#八完整自适应响应式界面实战代码)。

---

## 12. EditableTable 行级可编辑表格与校验

```csharp
public class EmployeeRow
{
    public string Name { get; set; } = "";
    public int Age { get; set; } = 18;
    public string Role { get; set; } = "开发";
}

var editTable = new AntdUI.EditableTable
{
    Dock = DockStyle.Fill,
    BuiltinActions = true, // 自动追加编辑/复制/删除/保存/取消操作列
    AutoSizeColumnsMode = AntdUI.ColumnsMode.Fill,
    DataSource = new BindingList<EmployeeRow>
    {
        new EmployeeRow { Name = "张三", Age = 28, Role = "开发" },
        new EmployeeRow { Name = "李四", Age = 32, Role = "测试" },
    },
};

editTable.Columns = new AntdUI.ColumnCollection
{
    new AntdUI.Column("Name", "姓名"),
    new AntdUI.Column("Age", "年龄") { Width = "100" },
    new AntdUI.Column("Role", "角色") { Width = "140" },
};

// 配置行级编辑器与校验规则
editTable.SetEditor("Name", AntdUI.TEditorType.Text).SetRequired(true, "姓名不能为空").SetMaxLength(20);
editTable.SetEditor("Age", AntdUI.TEditorType.Number).SetRange(18, 65);
editTable.SetEditor("Role", AntdUI.TEditorType.Select).SetItems("开发", "测试", "产品", "运维");

// 保存拦截与校验
editTable.RowSaving += (s, e) =>
{
    if (e.Record is EmployeeRow emp && emp.Name == "admin")
    {
        AntdUI.Message.warn(FindForm()!, "不允许使用保留名称 admin");
        e.Cancel = true;
    }
};

// 点击工具栏“新增”按钮即可调用：editTable.AddRecord(new EmployeeRow());
```

---

## 13. Chart 数据可视化图表

```csharp
var chart = new AntdUI.Chart
{
    Dock = DockStyle.Fill,
    ChartType = AntdUI.TChartType.Spline, // 支持 Line/Spline/Area/Bar/Pie/Doughnut/Radar 等 16 种
    Title = "近 7 日访问与订单趋势",
    ShowLegend = true,
    ShowGrid = true,
    ShowTooltip = true,
    ShowCursorAxisValue = true,
    EnableAnimation = true,
};

var dsVisits = new AntdUI.ChartDataset("访问量", Color.FromArgb(22, 119, 255));
dsVisits.AddPoint("周一", 1, 120);
dsVisits.AddPoint("周二", 2, 185);
dsVisits.AddPoint("周三", 3, 150);
dsVisits.AddPoint("周四", 4, 240);
dsVisits.AddPoint("周五", 5, 310);

var dsOrders = new AntdUI.ChartDataset("成交单", Color.FromArgb(82, 196, 26));
dsOrders.AddPoint("周一", 1, 32);
dsOrders.AddPoint("周二", 2, 48);
dsOrders.AddPoint("周三", 3, 41);
dsOrders.AddPoint("周四", 4, 65);
dsOrders.AddPoint("周五", 5, 88);

chart.AddDataset(dsVisits);
chart.AddDataset(dsOrders);
```

---

## 14. Markdown + ChatList AI 流式对话

```csharp
// 方式 A：独立 Markdown 控件进行流式输出渲染
var md = new AntdUI.Markdown
{
    Dock = DockStyle.Fill,
    AutoScroll = true,
    Selectable = true,
};

// 流式输出阶段
md.Clear();
await foreach (var chunk in aiStream)
{
    this.Invoke(() => md.Append(chunk));
}
this.Invoke(() => md.CompleteStreaming());

// 方式 B：使用 ChatList 渲染多轮对话（含普通 TextChatItem 与 Markdown MdChatItem）
var chatList = new AntdUI.ChatList { Dock = DockStyle.Fill };
chatList.AddToBottom(new AntdUI.Chat.TextChatItem("你好，请介绍 AntdUI", null, "我") { Me = true });

var aiMsg = new AntdUI.Chat.MdChatItem("", null, "AI 助手") { Me = false };
chatList.AddToBottom(aiMsg);
// 逐段追加到 aiMsg.Text 并刷新，最后 ToBottom() 滚动到底部
```

---

## 15. Descriptions + Statistic 详情看板

```csharp
var statGrid = new AntdUI.GridPanel
{
    Dock = DockStyle.Top,
    Height = 140,
    Span = "50% 50%",
    Gap = 16,
};
statGrid.Controls.Add(new AntdUI.Statistic
{
    Text = "本月销售额",
    Value = "¥ 128,600",
    Radius = 8,
    BorderWidth = 1F,
    ChartPieData = 0.72F,
    ChartPieColor = Color.FromArgb(22, 119, 255),
});
statGrid.Controls.Add(new AntdUI.Statistic
{
    Text = "七日活跃趋势",
    Value = "8,942",
    Radius = 8,
    BorderWidth = 1F,
    ChartLineData = new double[] { 12, 28, 19, 35, 42, 38, 56 },
    ChartLineColor = Color.FromArgb(19, 194, 194),
});

var desc = new AntdUI.Descriptions
{
    Dock = DockStyle.Top,
    Height = 180,
    Title = "服务运行详情",
    TitleIconSvg = "CloudServerOutlined",
    Bordered = true,
    Column = 3,
};
desc.Items.Add(new AntdUI.DescriptionsItem { Label = "节点名称", Text = "prod-win-01" });
desc.Items.Add(new AntdUI.DescriptionsItem { Label = "运行状态", Text = "运行中", ContentType = AntdUI.TDescriptionsContentType.Badge, State = AntdUI.TState.Processing });
desc.Items.Add(new AntdUI.DescriptionsItem { Label = "运行时长", Text = "42 天 18 小时" });
desc.Items.Add(new AntdUI.DescriptionsItem { Label = "备注信息", Text = "已启用 PerMonitorV2 与 AOT 编译", Span = 3 });
```
