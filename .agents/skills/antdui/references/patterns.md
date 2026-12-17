# AntdUI 常用场景代码模板

> 所有模板均已按 AntdUI 2.4.24 实测 API 校准：继承 `Window` / `BaseForm`、使用 `PageHeader` 标题栏、内置 SVG 图标名字符串、事件参数与容器属性。
> **工程文件规范**：实际创建 WinForms 窗体或 `UserControl` 时，请遵循 **第 0 节的三文件规范**（`*.cs` + `*.Designer.cs` + `*.resx`），下方第 3~15 节为节省篇幅聚焦业务逻辑与核心控件配置，落地到项目时静态控件树应放入对应 `*.Designer.cs` 的 `InitializeComponent()` 中。

---

## 0. WinForms 标准三文件模板（`.cs` + `.Designer.cs` + `.resx`）

Visual Studio WinForms 设计器要求每个 `Form` / `UserControl` 由 **3 个配套文件**组成（SDK 风格的 `.NET 6/8/10+` `.csproj` 开启 `<UseWindowsForms>true</UseWindowsForms>` 后会自动嵌套它们；传统 `.NET Framework` 工程则在 `.csproj` 中用 `<DependentUpon>MainForm.cs</DependentUpon>` 关联）。

### ① `MainForm.cs`（业务逻辑与动态交互）

```csharp
using System;
using System.Windows.Forms;

namespace MyApp
{
    // 铁律：文件中第一个类必须是该窗体/控件本身，且声明为 partial
    public partial class MainForm : AntdUI.Window
    {
        public MainForm()
        {
            InitializeComponent();
            InitMenuItems();
        }

        private void InitMenuItems()
        {
            sideMenu.Items.Add(new AntdUI.MenuItem("首页", "HomeOutlined") { Tag = "home" });
            var sys = new AntdUI.MenuItem("系统设置", "SettingOutlined");
            sys.Sub.Add(new AntdUI.MenuItem("用户管理") { Tag = "users" });
            sideMenu.Items.Add(sys);
        }

        private void SideMenu_SelectChanged(object sender, AntdUI.MenuSelectEventArgs e)
        {
            panelContent.Controls.Clear();
            Control page = e.Value.Tag switch
            {
                "users" => new UsersPage { Dock = DockStyle.Fill },
                _       => new AntdUI.Label
                {
                    Text = $"当前页面：{e.Value.Text}",
                    Dock = DockStyle.Fill,
                    TextAlign = System.Drawing.ContentAlignment.MiddleCenter,
                },
            };
            panelContent.Controls.Add(page);
        }
    }
}
```

### ② `MainForm.Designer.cs`（设计器托管的控件树与静态布局）

```csharp
namespace MyApp
{
    partial class MainForm
    {
        /// <summary>
        /// Required designer variable.
        /// </summary>
        private System.ComponentModel.IContainer components = null;

        /// <summary>
        /// Clean up any resources being used.
        /// </summary>
        protected override void Dispose(bool disposing)
        {
            if (disposing && (components != null))
            {
                components.Dispose();
            }
            base.Dispose(disposing);
        }

        #region Windows 窗体设计器生成的代码

        private void InitializeComponent()
        {
            pageHeader = new AntdUI.PageHeader();
            sideMenu = new AntdUI.Menu();
            panelContent = new AntdUI.Panel();
            SuspendLayout();
            // 
            // pageHeader
            // 
            pageHeader.DividerShow = true;
            pageHeader.Dock = System.Windows.Forms.DockStyle.Top;
            pageHeader.DragMove = true;
            pageHeader.Location = new System.Drawing.Point(0, 0);
            pageHeader.Name = "pageHeader";
            pageHeader.ShowButton = true;
            pageHeader.ShowIcon = true;
            pageHeader.Size = new System.Drawing.Size(1100, 48);
            pageHeader.TabIndex = 0;
            pageHeader.Text = "业务管理系统";
            // 
            // sideMenu
            // 
            sideMenu.Dock = System.Windows.Forms.DockStyle.Left;
            sideMenu.Indent = true;
            sideMenu.Location = new System.Drawing.Point(0, 48);
            sideMenu.Name = "sideMenu";
            sideMenu.Size = new System.Drawing.Size(220, 672);
            sideMenu.TabIndex = 1;
            sideMenu.Unique = true;
            sideMenu.SelectChanged += SideMenu_SelectChanged;
            // 
            // panelContent
            // 
            panelContent.AutoScroll = true;
            panelContent.Dock = System.Windows.Forms.DockStyle.Fill;
            panelContent.InnerPadding = new System.Windows.Forms.Padding(16);
            panelContent.Location = new System.Drawing.Point(220, 48);
            panelContent.Name = "panelContent";
            panelContent.Radius = 0;
            panelContent.Size = new System.Drawing.Size(880, 672);
            panelContent.TabIndex = 2;
            // 
            // MainForm
            // 
            AutoScaleDimensions = new System.Drawing.SizeF(96F, 96F);
            AutoScaleMode = System.Windows.Forms.AutoScaleMode.Dpi;
            ClientSize = new System.Drawing.Size(1100, 720);
            Controls.Add(panelContent);
            Controls.Add(sideMenu);
            Controls.Add(pageHeader);
            MinimumSize = new System.Drawing.Size(800, 560);
            Mode = AntdUI.TAMode.Auto;
            Name = "MainForm";
            Text = "业务管理系统";
            ResumeLayout(false);
        }

        #endregion

        private AntdUI.PageHeader pageHeader;
        private AntdUI.Menu sideMenu;
        private AntdUI.Panel panelContent;
    }
}
```

### ③ `MainForm.resx`（标准 WinForms XML 资源文件）

```xml
<?xml version="1.0" encoding="utf-8"?>
<root>
  <xsd:schema id="root" xmlns="" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
    <xsd:import namespace="http://www.w3.org/XML/1998/namespace" />
    <xsd:element name="root" msdata:IsDataSet="true">
      <xsd:complexType>
        <xsd:choice maxOccurs="unbounded">
          <xsd:element name="metadata">
            <xsd:complexType>
              <xsd:sequence>
                <xsd:element name="value" type="xsd:string" minOccurs="0" />
              </xsd:sequence>
              <xsd:attribute name="name" use="required" type="xsd:string" />
              <xsd:attribute name="type" type="xsd:string" />
              <xsd:attribute name="mimetype" type="xsd:string" />
              <xsd:attribute ref="xml:space" />
            </xsd:complexType>
          </xsd:element>
          <xsd:element name="assembly">
            <xsd:complexType>
              <xsd:attribute name="alias" type="xsd:string" />
              <xsd:attribute name="name" type="xsd:string" />
            </xsd:complexType>
          </xsd:element>
          <xsd:element name="data">
            <xsd:complexType>
              <xsd:sequence>
                <xsd:element name="value" type="xsd:string" minOccurs="0" msdata:Ordinal="1" />
                <xsd:element name="comment" type="xsd:string" minOccurs="0" msdata:Ordinal="2" />
              </xsd:sequence>
              <xsd:attribute name="name" type="xsd:string" use="required" />
              <xsd:attribute name="type" type="xsd:string" />
              <xsd:attribute name="mimetype" type="xsd:string" />
              <xsd:attribute ref="xml:space" />
            </xsd:complexType>
          </xsd:element>
          <xsd:element name="resheader">
            <xsd:complexType>
              <xsd:sequence>
                <xsd:element name="value" type="xsd:string" minOccurs="0" msdata:Ordinal="1" />
              </xsd:sequence>
              <xsd:attribute name="name" type="xsd:string" use="required" />
            </xsd:complexType>
          </xsd:element>
        </xsd:choice>
      </xsd:complexType>
    </xsd:element>
  </xsd:schema>
  <resheader name="resmimetype">
    <value>text/microsoft-resx</value>
  </resheader>
  <resheader name="version">
    <value>2.0</value>
  </resheader>
  <resheader name="reader">
    <value>System.Resources.ResXResourceReader, System.Windows.Forms, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089</value>
  </resheader>
  <resheader name="writer">
    <value>System.Resources.ResXResourceWriter, System.Windows.Forms, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089</value>
  </resheader>
</root>
```

> **提示**：创建 `UserControl`（如 `UsersPage.cs` + `UsersPage.Designer.cs` + `UsersPage.resx`）同样遵循上述三文件结构，仅将基类改为 `UserControl`、去掉窗体专属属性（如 `Mode`、`MinimumSize`）。

---

## 1. 完整登录窗口（标准三文件拆分布局）

> 配套还需生成标准 `LoginForm.resx`（格式同第 0 节）。

### `LoginForm.cs`

```csharp
public partial class LoginForm : AntdUI.Window
{
    public LoginForm()
    {
        InitializeComponent();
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

### `LoginForm.Designer.cs`

```csharp
partial class LoginForm
{
    private System.ComponentModel.IContainer components = null;

    protected override void Dispose(bool disposing)
    {
        if (disposing && (components != null)) components.Dispose();
        base.Dispose(disposing);
    }

    #region Windows 窗体设计器生成的代码

    private void InitializeComponent()
    {
        header = new AntdUI.PageHeader();
        panelBody = new AntdUI.Panel();
        lblTitle = new AntdUI.Label();
        inputUser = new AntdUI.Input();
        inputPwd = new AntdUI.Input();
        cbRemember = new AntdUI.Checkbox();
        btnLogin = new AntdUI.Button();
        panelBody.SuspendLayout();
        SuspendLayout();

        header.Dock = DockStyle.Top;
        header.DragMove = true;
        header.MaximizeBox = false;
        header.Name = "header";
        header.ShowButton = true;
        header.Size = new Size(400, 42);
        header.Text = "用户登录";

        panelBody.Dock = DockStyle.Fill;
        panelBody.InnerPadding = new Padding(36, 20, 36, 24);
        panelBody.Name = "panelBody";
        panelBody.Radius = 0;

        lblTitle.Dock = DockStyle.Top;
        lblTitle.Font = new Font("微软雅黑", 18F, FontStyle.Bold);
        lblTitle.Height = 56;
        lblTitle.Name = "lblTitle";
        lblTitle.Text = "欢迎登录";
        lblTitle.TextAlign = ContentAlignment.MiddleCenter;

        inputUser.AllowClear = true;
        inputUser.Dock = DockStyle.Top;
        inputUser.Height = 40;
        inputUser.Margin = new Padding(0, 0, 0, 12);
        inputUser.Name = "inputUser";
        inputUser.PlaceholderText = "请输入用户名";
        inputUser.PrefixSvg = "UserOutlined";

        inputPwd.Dock = DockStyle.Top;
        inputPwd.Height = 40;
        inputPwd.Margin = new Padding(0, 0, 0, 12);
        inputPwd.Name = "inputPwd";
        inputPwd.PlaceholderText = "请输入密码";
        inputPwd.PrefixSvg = "LockOutlined";
        inputPwd.UseSystemPasswordChar = true;

        cbRemember.Dock = DockStyle.Top;
        cbRemember.Height = 32;
        cbRemember.Margin = new Padding(0, 0, 0, 16);
        cbRemember.Name = "cbRemember";
        cbRemember.Text = "记住密码";

        btnLogin.Dock = DockStyle.Top;
        btnLogin.Height = 44;
        btnLogin.Name = "btnLogin";
        btnLogin.Shape = AntdUI.TShape.Round;
        btnLogin.Text = "登 录";
        btnLogin.Type = AntdUI.TTypeMini.Primary;
        btnLogin.Click += BtnLogin_Click;

        panelBody.Controls.AddRange(new Control[] { btnLogin, cbRemember, inputPwd, inputUser, lblTitle });

        AutoScaleDimensions = new SizeF(96F, 96F);
        AutoScaleMode = AutoScaleMode.Dpi;
        ClientSize = new Size(400, 480);
        Controls.Add(panelBody);
        Controls.Add(header);
        Mode = AntdUI.TAMode.Auto;
        Name = "LoginForm";
        Text = "用户登录";
        panelBody.ResumeLayout(false);
        ResumeLayout(false);
    }

    #endregion

    private AntdUI.PageHeader header;
    private AntdUI.Panel panelBody;
    private AntdUI.Label lblTitle;
    private AntdUI.Input inputUser;
    private AntdUI.Input inputPwd;
    private AntdUI.Checkbox cbRemember;
    private AntdUI.Button btnLogin;
}
```

---

## 2. 主窗口布局（PageHeader + 侧边 Menu + 内容区）

> 采用标准三文件结构：静态骨架见 [第 0 节 `MainForm.Designer.cs` / `MainForm.resx`](#0-winforms-标准三文件模板cs--designercs--resx)，此处展示在 `MainForm.cs` 中动态填充二级菜单与切换子页面：

```csharp
public partial class MainForm : AntdUI.Window
{
    public MainForm()
    {
        InitializeComponent();
        BuildMenu();
    }

    void BuildMenu()
    {
        sideMenu.Items.Add(new AntdUI.MenuItem("首页", "HomeOutlined") { Tag = "home" });

        var dataMenu = new AntdUI.MenuItem("数据管理", "DatabaseOutlined");
        dataMenu.Sub.Add(new AntdUI.MenuItem("用户列表") { Tag = "users" });
        dataMenu.Sub.Add(new AntdUI.MenuItem("订单管理") { Tag = "orders" });
        sideMenu.Items.Add(dataMenu);

        var sysMenu = new AntdUI.MenuItem("系统设置", "SettingOutlined");
        sysMenu.Sub.Add(new AntdUI.MenuItem("基础配置") { Tag = "config" });
        sysMenu.Sub.Add(new AntdUI.MenuItem("权限管理") { Tag = "roles" });
        sideMenu.Items.Add(sysMenu);
    }

    void SideMenu_SelectChanged(object sender, AntdUI.MenuSelectEventArgs e)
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
        var result = AntdUI.Modal.open(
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
            var result = AntdUI.Modal.open(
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
                AntdUI.Notification.open(new AntdUI.Notification.Config(FindForm()!, "删除成功", $"用户 {row.Name} 已删除", AntdUI.TType.Success, AntdUI.TAlignFrom.TR)
                {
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
        var p = new System.Windows.Forms.Panel { Height = 68 };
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

> ⚠️ `Column` **没有** `GetValue` / `SetValue` 属性，网上常见的“委托绑定”写法在 AntdUI 2.4.21 ~ 2.4.24 均无法编译。`Table` 对普通 POCO 行通过 `TypeDescriptor` 反射取值，AOT 下会显示空白。官方方案是用 `AntItem[]` 行数据（零反射），配合 `AntList<T>` 获得增删改通知：

```csharp
// 行数据用 AntItem[] 描述（key 对应 Column.Key），完全不反射
var rows = new List<AntdUI.AntItem[]>
{
    new AntdUI.AntItem[]
    {
        new AntdUI.AntItem("Id", 1),
        new AntdUI.AntItem("Name", "张三"),
        new AntdUI.AntItem("Status", new AntdUI.CellBadge(AntdUI.TState.Success, "启用")),
        new AntdUI.AntItem("Action", new AntdUI.CellLink[]
        {
            new AntdUI.CellButton("edit", "编辑", AntdUI.TTypeMini.Primary),
            new AntdUI.CellButton("delete", "删除", AntdUI.TTypeMini.Error),
        }),
    },
};

table.Columns = new AntdUI.ColumnCollection
{
    new AntdUI.Column("Id", "ID") { Width = "60" },
    new AntdUI.Column("Name", "姓名") { Width = "140" },
    new AntdUI.Column("Status", "状态") { Width = "100" },
    new AntdUI.Column("Action", "操作") { Width = "140" },
};

// 方式 A：直接赋 List<AntItem[]>（无增删改通知）
table.DataSource = rows;

// 方式 B：AntList<AntItem[]> + Binding，增删改自动刷新局部行
var list = new AntdUI.AntList<AntdUI.AntItem[]>(rows);
table.Binding(list);
list[0][1].value = "李四";  // 修改单元格值后调用 table.Refresh(list)
table.Refresh(list);

// 列级自定义渲染用 Column.Render（value=当前值, record=行元数据, rowIndex=行号）
var statusColumn = new AntdUI.Column("Status", "状态")
{
    Render = (value, record, rowIndex) => new AntdUI.CellBadge(AntdUI.TState.Success, value?.ToString() ?? ""),
};
```

> 非 AOT 的普通业务表仍可用实体类 + `table.Binding(new BindingList<T>())`（运行时反射取值，体验最好）；`NotifyProperty` 只负责属性变更通知，不能替代反射取值。JSON 序列化请使用源生成（`JsonSerializerContext`）。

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
var chatList = new AntdUI.Chat.ChatList { Dock = DockStyle.Fill };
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

---

## 16. 坐标图 AxisChart（2.4.24+ 工程曲线 / 对数坐标）

```csharp
// 与 Chart 的分工：Chart 用类目轴回答「哪个比哪个高」；
// AxisChart 用真实数值轴回答「x 等于某值时 y 是多少」，支持对数坐标、优先数系刻度与精确读数。
var axisChart = new AntdUI.AxisChart
{
    Dock = DockStyle.Fill,
    Text = "普通 V 带选型",
    ShowLegend = false,
    ShowGrid = true,
    ShowMinorGrid = true,
};

axisChart.XAxis.Scale = AntdUI.AxisScale.Log10;
axisChart.YAxis.Scale = AntdUI.AxisScale.Log10;
axisChart.XAxis.Title = "计算功率 Pca/kW";
axisChart.YAxis.Title = "小带轮转速 n1(r/min)";
axisChart.XAxis.SetLimits(0.8, 250);
axisChart.YAxis.SetLimits(100, 5000);
axisChart.XAxis.NumberFormat = "0.###";
axisChart.YAxis.NumberFormat = "0";
axisChart.XAxis.TickSeries = AntdUI.PreferredNumberSeries.R10;
axisChart.YAxis.TickSeries = AntdUI.PreferredNumberSeries.R10;

// X / Y 传真实数据值，对数换算由轴负责
var z = axisChart.AddLine("Z", new double[] { 0.8, 5.0, 5.74 }, new double[] { 370, 2596, 3816.3 }, Color.FromArgb(40, 167, 69));
z.ShowMarkers = true;
z.MarkerShape = AntdUI.MarkerShape.Circle;

var boundary = axisChart.AddLine("Axu", new double[] { 0.8, 7.96, 8.71 }, new double[] { 158.3, 2028, 3094.5 }, Color.FromArgb(100, 100, 100));
boundary.LineStyle = System.Drawing.Drawing2D.DashStyle.Dash;

// 旋转文字注释（x / y 为数据值）
axisChart.AddText("dd1=50~71mm", 1.6, 1600).SetRotation(-45);

// 选择十字线（点击绘图区或代码设置）
axisChart.Selection.LabelFormat = "Pca = {0} kW\r\nn1 = {1} r/min";
axisChart.Selection.Set(5.0, 1500);
axisChart.SelectionChanged += (s, e) => Console.WriteLine($"{e.X}, {e.Y}, finished={e.Finished}");
axisChart.PointPicked += (s, e) => Console.WriteLine($"{e.HasPoint} {e.Series?.Name} #{e.PointIndex}");

// 只读视图（关闭缩放/平移/双击复位）与导出
axisChart.ReadOnlyView = true;
// axisChart.SaveImage(@"D:\axis-chart.png", axisChart.Width, axisChart.Height, 2f);
```

---

## 17. TreeSelect 树形下拉（2.4.23+，含异步加载）

```csharp
var treeSelect = new AntdUI.TreeSelect
{
    Dock = DockStyle.Top,
    Width = 260,
    PlaceholderText = "请选择地区",
    DefaultExpandAll = true,
    MaxCount = 8,
};

var zhejiang = new AntdUI.TreeSelectItem("浙江", "zj").SetExpand();
zhejiang.Items.Add(new AntdUI.TreeSelectItem("杭州", "hz"));
zhejiang.Items.Add(new AntdUI.TreeSelectItem("宁波", "nb"));
treeSelect.Items.Add(zhejiang);

// 异步加载：节点 IsLeaf = false 且无子节点时，展开触发 LoadData
var country = new AntdUI.TreeSelectItem("国家/地区", "country").SetLeaf(false).SetIcon("FolderOutlined");
treeSelect.Items.Add(country);
treeSelect.LoadData += (s, e) =>
{
    Task.Run(async () =>
    {
        await Task.Delay(300);
        e.Complete(
            new AntdUI.TreeSelectItem("中国", e.Item.Value + "-cn").SetLeaf(true),
            new AntdUI.TreeSelectItem("美国", e.Item.Value + "-us").SetLeaf(true));
    });
};
treeSelect.SelectedValueChanged += (s, e) => Console.WriteLine(e.Value);

// 多选版：TreeSelectMultiple（标签展示、级联勾选）
var treeMulti = new AntdUI.TreeSelectMultiple
{
    Dock = DockStyle.Top,
    Width = 260,
    MaxChoiceCount = 3,
    MaxTagCount = 2,
    TagPlaceholder = "+{0}",
};
treeMulti.Items.Add(new AntdUI.TreeSelectItem("前端", "fe").SetChecked(true));
treeMulti.Items.Add(new AntdUI.TreeSelectItem("后端", "be"));
treeMulti.SelectedValuesChanged += (s, e) => Console.WriteLine(string.Join(",", e.Value));
```

---

## 18. Table 2.4.24 新增交互（列宽变化 / 行列拖拽）

```csharp
table.EnableHeaderResizing = true;   // 允许手动拖拽调整列宽
table.ColumnDragSort = true;         // 允许拖拽列排序

table.ColumnWidthChanged += (s, e) =>
{
    // e.Column / e.Index / e.OldWidth / e.Width
    Console.WriteLine($"{e.Column.Key}: {e.OldWidth} -> {e.Width}");
};

table.RowBeginDragging += (s, e) =>
{
    // e.Record / e.IndexOrigin；可取消
    if (e.Record is AntdUI.AntItem[] row && row[0].value?.ToString() == "1") e.Cancel = true;
};
table.RowEndDragging += (s, e) =>
{
    // e.Record / e.IndexOrigin / e.IndexNew
    Console.WriteLine($"行 {e.IndexOrigin} -> {e.IndexNew}");
};

table.ColumnBeginDragging += (s, e) =>
{
    if (e.Column.Key == "Id") e.Cancel = true; // 禁止拖拽固定列
};
table.ColumnEndDragging += (s, e) =>
{
    Console.WriteLine($"列 {e.IndexOrigin} -> {e.IndexNew} ({e.Column.Key})");
};
```
