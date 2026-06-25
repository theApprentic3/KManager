# KManager - Code Wiki

> **项目简介**：KManager（战网账号管家）是一款面向 Battle.net 多账号玩家的 Windows 桌面工具，通过保存并切换 Battle.net 客户端的本地登录配置，实现多账号之间的快速切换。  
> **当前版本**：v1.1.4  
> **技术栈**：C# WPF + WebView2 + Next.js + React + TypeScript + Tailwind CSS  
> **开源协议**：MIT License

---

## 目录

1. [项目整体架构](#1-项目整体架构)
2. [目录结构](#2-目录结构)
3. [KManager-Client（C# WPF 桌面壳）](#3-kmanager-clientc-wpf-桌面壳)
4. [KManager-UI（Next.js 前端）](#4-kmanager-uinextjs-前端)
5. [前后端通信机制](#5-前后端通信机制)
6. [数据模型与存储](#6-数据模型与存储)
7. [关键业务流程](#7-关键业务流程)
8. [依赖关系](#8-依赖关系)
9. [构建与运行方式](#9-构建与运行方式)
10. [配置说明](#10-配置说明)

---

## 1. 项目整体架构

```
┌─────────────────────────────────────────────────────────────┐
│                    KManager 整体架构                         │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────────┐      ┌─────────────────────────┐  │
│  │   KManager-Client   │      │      KManager-UI        │  │
│  │   (C# WPF + WebView2)│      │   (Next.js + React)     │  │
│  │                     │      │                         │  │
│  │  • 桌面窗口管理      │◄────►│  • 账号/分组 UI          │  │
│  │  • 系统托盘驻留      │      │  • 主题/动画交互         │  │
│  │  • 进程管理          │      │  • 拖拽排序              │  │
│  │  • 本地数据读写      │      │  • 模态框表单            │  │
│  │  • 注册表操作        │      │                         │  │
│  └─────────────────────┘      └─────────────────────────┘  │
│           ▲                            │                    │
│           │      Host Object Bridge    │                    │
│           └────────────────────────────┘                    │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              Battle.net 客户端                       │   │
│  │         (进程启停 + 配置文件替换)                     │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### 架构特点

- **混合架构**：C# WPF 提供原生桌面能力（窗口、托盘、进程管理），WebView2 嵌入 Next.js 前端提供现代化 UI。
- **单实例运行**：通过 Mutex 和 EventWaitHandle 实现单实例约束，重复打开时唤起已有窗口。
- **本地数据优先**：所有账号数据、分组信息、登录配置均存储在本地，不上传云端。
- **内存优化**：最小化或隐藏到托盘时主动回收内存，限制 WebView2 渲染进程数量和 V8 堆大小。

---

## 2. 目录结构

```
KManager/
├── KManager-Client/              # C# WPF 桌面客户端
│   ├── Core/
│   │   └── BattleNetCore.cs      # 核心业务逻辑（账号/分组/配置管理）
│   ├── wwwroot/                  # 前端构建产物（Next.js 静态导出）
│   ├── Resources/
│   │   └── MicrosoftEdgeWebview2Setup.exe  # WebView2 安装引导程序
│   ├── App.xaml / App.xaml.cs    # 应用入口、单实例控制
│   ├── MainWindow.xaml / .xaml.cs # 主窗口、WebView2 初始化、托盘
│   ├── WebBridge.cs              # JS ↔ C# 桥接对象
│   ├── AssemblyInfo.cs           # 程序集主题资源
│   └── KManager.csproj           # .NET 项目文件
│
├── KManager-UI/                  # Next.js 前端应用
│   ├── app/
│   │   ├── layout.tsx            # 根布局（字体、元数据）
│   │   ├── page.tsx              # 主页面（账号/分组完整交互）
│   │   └── globals.css           # 全局样式、Tailwind 导入
│   ├── lib/
│   │   ├── bridge.ts             # 桥接层（MockBridge + 真实 Bridge）
│   │   └── utils.ts              # 工具函数（cn 合并类名）
│   ├── hooks/
│   │   └── use-mobile.ts         # 移动端检测 Hook
│   ├── package.json              # Node.js 依赖
│   ├── next.config.ts            # Next.js 配置（静态导出）
│   ├── tsconfig.json             # TypeScript 配置
│   └── postcss.config.mjs        # PostCSS 配置
│
├── installer/
│   ├── KManager.iss              # Inno Setup 安装包脚本
│   └── ChineseSimplified.isl     # 简体中文语言文件
│
├── docs/images/                  # 文档图片
├── README.md                     # 项目说明
└── LICENSE                       # MIT 许可证
```

---

## 3. KManager-Client（C# WPF 桌面壳）

### 3.1 模块职责

| 文件 | 职责 |
|------|------|
| `App.xaml.cs` | 应用程序生命周期、单实例互斥、跨进程窗口唤起 |
| `MainWindow.xaml.cs` | 主窗口尺寸适配、WebView2 初始化/容错、系统托盘、内存回收 |
| `WebBridge.cs` | 暴露给 JavaScript 的 Host Object，转发前端调用到 `BattleNetCore` |
| `Core/BattleNetCore.cs` | 账号增删改查、分组管理、Battle.net 配置文件的保存/切换/恢复 |

### 3.2 关键类详解

#### `App`（[App.xaml.cs](file:///workspace/KManager-Client/App.xaml.cs)）

- **单实例机制**：启动时创建命名 Mutex `Local\KManager.SingleInstance`，若已存在则通过 EventWaitHandle `Local\KManager.ShowMainWindow` 通知已有实例显示窗口，然后当前实例退出。
- **资源清理**：`OnExit` 中注销 ThreadPool 等待句柄、释放 Mutex。

```csharp
// 伪代码流程
OnStartup:
  创建 Mutex
  if Mutex 已存在:
     发送 ShowMainWindow 事件信号
     Shutdown()
     return
  注册 EventWaitHandle 回调 → 调用 ShowMainWindow()
  创建并显示 MainWindow
```

#### `MainWindow`（[MainWindow.xaml.cs](file:///workspace/KManager-Client/MainWindow.xaml.cs)）

| 方法/成员 | 说明 |
|-----------|------|
| `ApplyResponsiveWindowSize()` | 根据屏幕工作区计算窗口尺寸（宽度 82%~94%，高度 86%~90%，限制在 900×680 ~ 1180×780） |
| `InitializeWebViewAsync()` | 检测 WebView2 Runtime → 安装/修复 → 启动 WebView2 |
| `StartWebViewAsync()` | 配置缓存目录、禁用 GPU/限制渲染进程、映射虚拟主机 `app.local`、注入 `WebBridge` Host Object |
| `EnsureWebView2RuntimeAsync()` | 检测不到 Runtime 时弹窗引导用户联网安装 |
| `OfferWebView2RepairAsync()` | WebView2 启动失败时提供修复/重装选项 |
| `OnClosing()` | 非真正退出时取消关闭，改为 `Hide()` 并调用 `TrimMemory()` |
| `OnStateChanged()` | 最小化时触发内存回收 |
| `TrimMemory()` | 强制 GC + `SetProcessWorkingSetSize` 回收工作集 |
| `ShowAndActivate()` | 显示、还原、置顶、激活窗口 |

**WebView2 启动参数**：
```
--disable-gpu
--renderer-process-limit=1
--disable-features=Translate
--js-flags="--max-old-space-size=128"
```

#### `WebBridge`（[WebBridge.cs](file:///workspace/KManager-Client/WebBridge.cs)）

通过 `[ClassInterface(ClassInterfaceType.AutoDual)]` 和 `[ComVisible(true)]` 暴露给 JavaScript，所有方法均为**同步或异步触发**（C# 侧不阻塞 UI 线程）。

| 方法 | 对应 `BattleNetCore` 方法 | 说明 |
|------|--------------------------|------|
| `GetAccounts()` | `GetAccounts()` | 获取账号列表（JSON 字符串） |
| `GetGroups()` | `GetGroups()` | 获取分组列表（JSON 字符串） |
| `CreateGroup(name)` | `CreateGroup(name)` | 创建分组 |
| `RenameGroup(id, name)` | `RenameGroup(id, name)` | 重命名分组 |
| `DeleteGroup(id)` | `DeleteGroup(id)` | 删除分组（组内账号移至默认分组） |
| `MoveAccountToGroup(accountId, groupId)` | `MoveAccountToGroup(...)` | 移动账号到指定分组 |
| `UpdateAccountInfo(id, remark, battleTag)` | `UpdateAccountInfo(...)` | 更新账号备注和战网 ID |
| `SaveCurrentAccount(remark, battleTag)` | `SaveCurrentAccount(...)` | 保存当前登录状态到默认分组 |
| `SaveCurrentAccountToGroup(...)` | `SaveCurrentAccountToGroup(...)` | 保存当前登录状态到指定分组 |
| `SwitchAccount(id)` | `SwitchAccountAsync(id)` | 切换账号（关闭 BNet → 替换配置 → 启动 BNet） |
| `DeleteAccount(id)` | `DeleteAccount(id)` | 删除账号及对应配置目录 |
| `AddNewAccount()` | `AddNewAccountAsync()` | 清除当前配置并启动 BNet 以登录新账号 |
| `GetAutoStart()` | `GetAutoStartStatus()` | 获取开机自启状态 |
| `SetAutoStart(enabled)` | `SetAutoStart(enabled)` | 设置开机自启（写入注册表 `Run` 键） |
| `OpenExternalUrl(url)` | — | 仅允许打开 `github.com` 域名链接 |
| `DragWindow()` | — | 调用 Win32 API 实现无边框窗口拖拽 |
| `MinimizeApp()` | — | 最小化主窗口 |
| `CloseApp()` | — | 关闭主窗口（实际会进入托盘） |

#### `BattleNetCore`（[Core/BattleNetCore.cs](file:///workspace/KManager-Client/Core/BattleNetCore.cs)）

**数据实体**：

```csharp
public class AccountInfo
{
    public string Id { get; set; } = Guid.NewGuid().ToString("N");
    public string Remark { get; set; } = "";
    public string Username { get; set; } = "";
    public DateTime LastUsed { get; set; } = DateTime.Now;
    public string GroupId { get; set; } = "default";
}

public class GroupInfo
{
    public string Id { get; set; } = Guid.NewGuid().ToString("N");
    public string Name { get; set; } = "";
    public DateTime CreatedAt { get; set; } = DateTime.Now;
}
```

**核心路径**：

| 路径变量 | 实际位置 | 用途 |
|----------|----------|------|
| `_appDataPath` | `%APPDATA%\Battle.net` | Battle.net 官方配置目录 |
| `_dataDir` | `%LOCALAPPDATA%\KManager\Data` | KManager 数据存储目录 |
| `_legacyDataDir` | 程序所在目录 `\Data` | v1.0 旧版数据目录（用于迁移） |
| `_accountsJsonPath` | `%LOCALAPPDATA%\KManager\Data\accounts.json` | 账号元数据 |
| `_groupsJsonPath` | `%LOCALAPPDATA%\KManager\Data\groups.json` | 分组元数据 |
| `_configFilePath` | `%APPDATA%\Battle.net\Battle.net.config` | 当前 Battle.net 登录配置 |

**关键方法**：

| 方法 | 职责 |
|------|------|
| `GetAccounts()` / `SaveAccounts()` | 读写 `accounts.json`，自动归一化分组关联 |
| `GetGroups()` / `SaveGroups()` | 读写 `groups.json`，确保默认分组始终存在且置顶 |
| `CreateGroup(name)` | 创建分组，同名分组自动返回已有实例 |
| `RenameGroup(id, name)` | 重命名，禁止修改默认分组，禁止重名 |
| `DeleteGroup(id)` | 删除分组，组内账号移至默认分组 |
| `SaveCurrentAccountToGroup(...)` | 复制当前 `Battle.net.config` 到账号专属目录，写入账号元数据 |
| `SwitchAccountAsync(id)` | 结束 BNet/Agent 进程 → 等待 1.5s → 删除当前配置 → 复制目标配置 → 更新 `LastUsed` → 启动 BNet |
| `AddNewAccountAsync()` | 结束 BNet/Agent → 删除当前配置 → 启动 BNet（让用户登录新账号） |
| `MigrateLegacyDataIfNeeded()` | 从旧版目录迁移数据到 `%LOCALAPPDATA%\KManager\Data` |
| `MergeLegacyData(...)` | 合并旧版分组、账号、配置目录，自动去重并恢复孤立配置 |

**进程管理**：
- `KillProcess(name)`：通过 `Process.GetProcessesByName` 获取并结束进程，等待最多 1 秒。
- `LaunchBattleNet()`：优先使用固定路径 `C:\Program Files (x86)\Battle.net\Battle.net.exe`，若不存在则从注册表 `Uninstall\Battle.net` 读取安装位置。

---

## 4. KManager-UI（Next.js 前端）

### 4.1 模块职责

| 文件/目录 | 职责 |
|-----------|------|
| `app/layout.tsx` | 根布局，配置 Inter 字体、页面元数据、HTML lang |
| `app/page.tsx` | 唯一主页面，包含完整的账号/分组管理 UI、状态逻辑、交互处理 |
| `app/globals.css` | 导入 Tailwind CSS，定义拖拽区域、滚动条隐藏、透明背景等工具类 |
| `lib/bridge.ts` | 定义 `Account`/`Group` 接口，提供 `MockBridge` 和 `getBridge()` 获取真实桥接对象 |
| `lib/utils.ts` | `cn()` 工具函数，合并 `clsx` 和 `tailwind-merge` |
| `hooks/use-mobile.ts` | `useIsMobile` Hook，基于窗口宽度和 `matchMedia` 检测移动端 |

### 4.2 关键代码详解

#### `lib/bridge.ts`（[bridge.ts](file:///workspace/KManager-UI/lib/bridge.ts)）

```typescript
// 数据接口
export interface Account {
  Id: string;
  Remark: string;
  Username: string;
  LastUsed: string;
  GroupId: string;
}

export interface Group {
  Id: string;
  Name: string;
  CreatedAt: string;
}
```

**桥接获取逻辑**：

```typescript
export const getBridge = () => {
  // 生产环境：WebView2 注入的 hostObjects.bridge
  if (typeof window !== 'undefined' && window.chrome?.webview?.hostObjects?.bridge) {
    return window.chrome.webview.hostObjects.bridge;
  }
  // 开发环境：使用 MockBridge（内存数据，支持完整 CRUD）
  if (typeof window !== 'undefined') {
    if (!window.mockBridge) window.mockBridge = new MockBridge();
    return window.mockBridge;
  }
  return new MockBridge(); // SSR 兜底
};
```

`MockBridge` 实现了与真实 `WebBridge` 完全一致的方法签名，便于在浏览器中独立开发和调试前端。

#### `app/page.tsx`（[page.tsx](file:///workspace/KManager-UI/app/page.tsx)）

这是整个前端的核心，单文件实现了所有业务 UI 和状态逻辑。

**主要 State**：

| State | 说明 |
|-------|------|
| `accounts` | 账号列表 |
| `groups` | 分组列表 |
| `expandedGroupIds` | 当前展开的分组 ID 集合（持久化到 `localStorage`） |
| `loading` | 初始加载状态 |
| `autoStart` | 开机自启开关状态 |
| `isModalOpen` / `modalMode` | 模态框开关及模式（`select`/`save`/`edit`） |
| `isDarkMode` | 深色/浅色主题（默认跟随系统 `prefers-color-scheme`） |
| `avatars` | 账号头像缓存（`localStorage` 读取） |
| `remark` / `battleTag` / `saveGroupId` | 表单字段 |
| `editingAccountId` | 当前编辑的账号 ID |
| `draggingAccountId` | 当前拖拽的账号 ID |

**核心计算属性（useMemo）**：

- `orderedGroups`：确保默认分组存在，并按创建时间排序（默认分组始终在最前）。
- `accountsByGroup`：将账号按分组 ID 分桶，无效分组 ID 归到默认分组。
- `visibleAccounts`：仅包含展开分组内的账号。

**主要交互函数**：

| 函数 | 说明 |
|------|------|
| `loadData()` | 并行调用 `GetAccounts()` + `GetGroups()`，解析后排序并更新状态 |
| `toggleGroup(groupId)` | 展开/折叠分组，持久化到 `localStorage` |
| `createGroup()` | `window.prompt` 输入名称，调用桥接创建后刷新数据 |
| `renameGroup(group)` | 重命名分组，禁止修改默认分组 |
| `deleteGroup(group)` | 删除分组，确认后调用桥接，组内账号移至默认分组 |
| `moveAccountToGroup(accountId, groupId)` | 移动账号，乐观更新 UI 后调用桥接 |
| `openEditAccount(account)` | 打开编辑模态框，预填充表单 |
| `updateAccountInfo()` | 保存账号信息，若分组变更则同时调用移动分组 |
| `saveCurrentAccount()` | 保存当前 Battle.net 登录状态为新账号 |
| `switchAccount(id)` | 切换账号，乐观更新 `LastUsed` 排序，2.5 秒后重新加载数据 |
| `deleteAccount(id)` | 删除账号，清理 `localStorage` 头像缓存 |
| `handleDrop(groupId, e)` | 拖拽释放，将账号移动到目标分组 |

**UI 结构**：

```
page.tsx
├── header（可拖拽标题栏）
│   ├── 窗口控制按钮（主题切换、开机自启、最小化、关闭）
│   └── 品牌标识 + macOS 风格三色圆点
├── main
│   ├── 页面标题 + 操作按钮（新建分组、添加账号）
│   ├── 空状态展示（无账号时）
│   └── 分组列表（可展开/折叠/拖拽）
│       └── 账号卡片网格（2~4 列响应式）
│           ├── 账号菜单（编辑、移动到分组）
│           ├── Active 标签
│           ├── 头像/Logo
│           ├── 备注 + 战网 ID
│           └── 操作按钮（切换、复制、删除）
└── 模态框（添加/编辑账号）
    ├── 模式选择（保存当前状态 / 前往登录新号）
    └── 表单（备注、战网 ID、分组选择）
```

**动画效果**：
- 使用 `motion`（Framer Motion）实现：
  - 分组展开/折叠的 `height` + `opacity` 动画
  - 账号卡片的 `layout` 动画（位置变化时平滑过渡）
  - 卡片进入/退出的 `scale` + `opacity` 动画
  - 模态框的淡入淡出

**主题系统**：
- 基于 Tailwind CSS 的 `dark` 类切换。
- 深色模式：`bg-[#050505]`、`text-[#F5F5F7]`、白色半透明边框。
- 浅色模式：`bg-[#FAFAFC]`、`text-[#1D1D1F]`、黑色半透明边框。
- 所有过渡使用 `transition-colors duration-500`。

---

## 5. 前后端通信机制

### 5.1 通信架构

```
┌────────────────────────────────────────┐
│           JavaScript (前端)             │
│  getBridge() → window.chrome.webview   │
│                .hostObjects.bridge      │
└────────────────────────────────────────┘
                   │
                   ▼
┌────────────────────────────────────────┐
│      WebView2 Host Object Bridge       │
│  [ComVisible] WebBridge 实例            │
│  通过 ClassInterfaceType.AutoDual 暴露 │
└────────────────────────────────────────┘
                   │
                   ▼
┌────────────────────────────────────────┐
│           C# 业务层                     │
│  BattleNetCore (数据 + 文件 + 进程)     │
└────────────────────────────────────────┘
```

### 5.2 调用方式

前端通过 `getBridge()` 获取桥接对象，直接调用 C# 方法：

```typescript
const bridge = getBridge();
const accountsJson = await bridge.GetAccounts();
const accounts = JSON.parse(accountsJson) as Account[];
```

> **注意**：虽然方法在 C# 侧定义为同步返回字符串，但 WebView2 的 Host Object 调用在 JavaScript 侧表现为异步（返回 Promise），因此前端统一使用 `await`。

### 5.3 开发环境 Mock

在非 WebView2 环境（如浏览器开发、静态预览）下，`getBridge()` 自动回退到 `MockBridge`，所有数据保存在内存中，支持完整的前端交互开发和 UI 调试。

---

## 6. 数据模型与存储

### 6.1 数据文件结构

```
%LOCALAPPDATA%\KManager\Data\
├── accounts.json          # 账号元数据数组
├── groups.json            # 分组元数据数组
└── {accountId}\           # 每个账号的独立目录
    └── Battle.net.config  # 该账号的登录配置副本
```

### 6.2 JSON 结构示例

**accounts.json**：
```json
[
  {
    "Id": "a1b2c3...",
    "Remark": "我的大号",
    "Username": "Player#1234",
    "LastUsed": "2025-06-25T10:30:00",
    "GroupId": "default"
  }
]
```

**groups.json**：
```json
[
  {
    "Id": "default",
    "Name": "默认分组",
    "CreatedAt": "0001-01-01T00:00:00"
  },
  {
    "Id": "g1d2e3...",
    "Name": "小号",
    "CreatedAt": "2025-06-20T08:00:00"
  }
]
```

### 6.3 数据一致性保障

- **默认分组保护**：`DefaultGroupId = "default"`，禁止删除、禁止重命名，始终置顶。
- **分组删除兜底**：删除分组时，组内所有账号的 `GroupId` 自动重置为 `"default"`。
- **账号分组校验**：读取账号列表时，`NormalizeAccounts()` 自动将无效/空 `GroupId` 修正为默认分组。
- **分组名称归一化**：`NormalizeGroupName()` 去除首尾空白，空名称自动替换为 `"未命名分组"`。

### 6.4 数据迁移（v1.0 → v1.1+）

`MigrateLegacyDataIfNeeded()` 在 `BattleNetCore` 构造时自动执行：

1. 扫描多个可能的旧版数据目录（程序目录、注册表记录的安装目录等）。
2. 若新版目录尚无数据，则将旧版 `groups.json`、`accounts.json` 及账号配置目录合并迁移。
3. 自动去重（按 ID），对于无元数据但有配置目录的账号自动恢复为 `"恢复账号 N"`。

---

## 7. 关键业务流程

### 7.1 保存当前账号

```
用户点击"添加账号" → 选择"保存当前状态"
  ↓
前端打开模态框，输入备注、战网 ID、选择分组
  ↓
调用 bridge.SaveCurrentAccountToGroup(remark, battleTag, groupId)
  ↓
C# 侧检查 %APPDATA%\Battle.net\Battle.net.config 是否存在
  ↓
创建新 AccountInfo，生成 GUID
  ↓
创建 %LOCALAPPDATA%\KManager\Data\{id}\ 目录
  ↓
复制 Battle.net.config 到该目录
  ↓
追加账号到 accounts.json
  ↓
返回 true → 前端刷新数据
```

### 7.2 切换账号

```
用户双击账号卡片 或 点击"切换此号"
  ↓
调用 bridge.SwitchAccount(id)
  ↓
C# 侧查找对应账号目录下的 Battle.net.config
  ↓
结束 Battle.net 和 Agent 进程
  ↓
等待 1.5 秒
  ↓
删除 %APPDATA%\Battle.net\Battle.net.config
  ↓
复制目标账号的配置到原位置
  ↓
更新该账号的 LastUsed
  ↓
启动 Battle.net 客户端
  ↓
返回 true → 前端乐观更新排序
```

### 7.3 登录新账号

```
用户点击"添加账号" → 选择"前往登录新号"
  ↓
调用 bridge.AddNewAccount()
  ↓
结束 Battle.net 和 Agent 进程
  ↓
等待 1.5 秒
  ↓
删除当前 Battle.net.config
  ↓
启动 Battle.net 客户端（无登录状态，显示登录界面）
  ↓
用户在 BNet 登录后，再次"保存当前状态"
```

---

## 8. 依赖关系

### 8.1 C# 侧依赖（NuGet）

| 包名 | 版本 | 用途 |
|------|------|------|
| `Microsoft.Web.WebView2` | 1.0.3967.48 | 嵌入 Chromium 内核渲染前端 |
| `Hardcodet.NotifyIcon.Wpf` | 2.0.1 | WPF 系统托盘图标和上下文菜单 |
| `System.Drawing.Common` | 10.0.8 | 提取程序图标用于托盘和窗口 |

### 8.2 前端依赖（npm）

**运行时依赖**：

| 包名 | 版本 | 用途 |
|------|------|------|
| `next` | 15.4.9 | React 框架，App Router，静态导出 |
| `react` / `react-dom` | 19.2.1 | UI 库 |
| `motion` | 12.23.24 | Framer Motion，动画效果 |
| `lucide-react` | 0.553.0 | 图标库 |
| `tailwind-merge` / `clsx` / `class-variance-authority` | 最新 | 类名合并与变体管理 |
| `@hookform/resolvers` | 5.2.1 | 表单校验（项目中预留） |

**开发依赖**：

| 包名 | 版本 | 用途 |
|------|------|------|
| `typescript` | 5.9.3 | 类型系统 |
| `tailwindcss` | 4.1.11 | 原子化 CSS 框架 |
| `@tailwindcss/postcss` | 4.1.11 | Tailwind v4 PostCSS 插件 |
| `eslint` / `eslint-config-next` | 最新 | 代码检查 |

### 8.3 模块依赖图

```
KManager-Client
├── Microsoft.Web.WebView2
│   └── 加载 KManager-UI 静态资源
│   └── 注入 WebBridge Host Object
├── Hardcodet.NotifyIcon.Wpf
│   └── MainWindow 系统托盘
└── System.Drawing.Common
    └── 图标提取

KManager-UI
├── Next.js (App Router)
│   ├── React 19
│   ├── 静态导出 (output: 'export')
│   └── 图片非优化 (unoptimized: true)
├── Tailwind CSS v4
│   ├── @tailwindcss/postcss
│   └── autoprefixer
├── motion (Framer Motion)
│   └── page.tsx 动画
└── lucide-react
    └── 全站图标
```

---

## 9. 构建与运行方式

### 9.1 环境要求

- **.NET 8.0 SDK**（用于构建 WPF 客户端）
- **Node.js 18+**（用于构建前端）
- **Windows 10/11**（运行目标平台）
- **Inno Setup**（可选，用于打包安装程序）

### 9.2 构建步骤

#### 步骤 1：构建前端

```bash
cd KManager-UI
npm install
npm run build
```

输出目录：`KManager-UI/out`（Next.js 静态导出）。

#### 步骤 2：复制前端资源到客户端

将 `KManager-UI/out` 下的所有文件复制到 `KManager-Client/wwwroot`。

#### 步骤 3：构建 Windows 客户端

```bash
cd KManager-Client
dotnet publish -c Release -r win-x64 --self-contained true
```

输出目录：`KManager-Client/bin/Release/net8.0-windows/win-x64/publish`

#### 步骤 4：（可选）打包安装程序

```bash
# 需要安装 Inno Setup，并确保 iscc 在 PATH 中
iscc installer/KManager.iss
```

输出：`../ReleaseAssets/KManager_Setup_v1.1.4.exe`

### 9.3 开发调试

**前端独立开发**：
```bash
cd KManager-UI
npm run dev
```
浏览器访问 `http://localhost:3000`，此时使用 `MockBridge`，所有操作在内存中完成。

**客户端调试**：
使用 Visual Studio 或 VS Code 打开 `KManager-Client/KManager.csproj`，调试启动。确保 `wwwroot` 目录已包含前端构建产物。

---

## 10. 配置说明

### 10.1 Next.js 配置（[next.config.ts](file:///workspace/KManager-UI/next.config.ts)）

```typescript
const nextConfig: NextConfig = {
  reactStrictMode: true,
  eslint: { ignoreDuringBuilds: true },
  typescript: { ignoreBuildErrors: false },
  images: { unoptimized: true },      // 静态导出必须禁用图片优化
  output: 'export',                    // 静态 HTML 导出
  transpilePackages: ['motion'],       // 转译 motion 包
  webpack: (config, {dev}) => {
    // 支持 DISABLE_HMR=true 禁用热更新（自动化编辑场景）
    if (dev && process.env.DISABLE_HMR === 'true') {
      config.watchOptions = { ignored: /.*/ };
    }
    return config;
  },
};
```

### 10.2 C# 项目配置（[KManager.csproj](file:///workspace/KManager-Client/KManager.csproj)）

```xml
<PropertyGroup>
  <OutputType>WinExe</OutputType>
  <TargetFramework>net8.0-windows</TargetFramework>
  <UseWPF>true</UseWPF>
  <Version>1.1.4</Version>
  <!-- 启用并发工作站 GC，降低内存占用 -->
  <ServerGarbageCollection>false</ServerGarbageCollection>
  <ConcurrentGarbageCollection>true</ConcurrentGarbageCollection>
</PropertyGroup>
```

### 10.3 安装包配置（[KManager.iss](file:///workspace/installer/KManager.iss)）

- **安装目标**：`{localappdata}\Programs\KManager`（用户级安装，无需管理员权限）
- **架构**：x64 compatible
- **数据迁移**：安装后自动从旧版安装目录的 `Data` 文件夹迁移数据（仅当新版目录无数据时）
- **桌面图标**：可选创建

---

## 附录：文件索引

| 文件路径 | 类型 | 说明 |
|----------|------|------|
| [KManager-Client/App.xaml.cs](file:///workspace/KManager-Client/App.xaml.cs) | C# | 应用入口、单实例控制 |
| [KManager-Client/MainWindow.xaml.cs](file:///workspace/KManager-Client/MainWindow.xaml.cs) | C# | 主窗口、WebView2、托盘 |
| [KManager-Client/WebBridge.cs](file:///workspace/KManager-Client/WebBridge.cs) | C# | JS ↔ C# 桥接 |
| [KManager-Client/Core/BattleNetCore.cs](file:///workspace/KManager-Client/Core/BattleNetCore.cs) | C# | 核心业务逻辑 |
| [KManager-Client/KManager.csproj](file:///workspace/KManager-Client/KManager.csproj) | XML | .NET 项目配置 |
| [KManager-UI/app/page.tsx](file:///workspace/KManager-UI/app/page.tsx) | TSX | 前端主页面 |
| [KManager-UI/lib/bridge.ts](file:///workspace/KManager-UI/lib/bridge.ts) | TS | 桥接层与数据接口 |
| [KManager-UI/next.config.ts](file:///workspace/KManager-UI/next.config.ts) | TS | Next.js 配置 |
| [installer/KManager.iss](file:///workspace/installer/KManager.iss) | ISS | Inno Setup 安装脚本 |
| [README.md](file:///workspace/README.md) | MD | 项目说明文档 |

---

*本文档基于 KManager v1.1.4 代码生成。*
