# WTOffline MOD Workshop

**Windows x64 · v0.4.2 · SKY Tuan**　|　[English](#english) · [简体中文](#chinese)

**[Download for Windows / 下载 Windows 成品](https://github.com/duduyagame/WTOffline-MOD-Workshop/releases/download/v0.4.2/WTOffline-MOD-Manager-0.4.2-win-x64.zip)**



<a id="english"></a>
## English

A free, standalone mod manager for WTOffline. Install a ZIP, choose which mods a game copy will load, arrange their order and tune supported parameters without editing TypeScript.

**Updates:** Workshop 0.4.0 and newer automatically check the project's public Releases at startup and offer a manual **Check for updates** button. Confirm **Update & restart** to install an available version, or skip just that version. Switch from 0.3.1 or older by replacing the EXE manually once.

1. Download the Windows ZIP from GitHub Releases, extract it, then run **WTOffline-MOD-Manager.exe**. No installer, account or Python is required. Requires Windows 10/11 x64 and the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).
2. Select your WTOffline launcher and the game copy **registered in that launcher**. Confirm that the Mods repository is the one the launcher uses.
3. Open **Install MOD**, drop a trusted ZIP into the dashed box or choose it manually, and confirm the preview. Select the mod and use the pill switch in its details: **on** includes it in this copy's next launch; **off** excludes it. Turning a mod off does not uninstall it, and does not change any other copy. A fresh install is off by default.
4. Stop the current game and its local server, then start the same copy through WTOffline for the change to take effect; this is not hot reload. The launcher can reject an invalid mod set, e.g. if a required dependency is missing. Do not edit the same configuration in two apps at once.

**Using the mod library:** The **Load state** column shows **Enabled**, **Disabled**, or **Unknown** for this game copy, independently of version compatibility. An unbound copy is **Unknown**, not Disabled. Scroll inside the list to browse a collection of 100 mods, or search by name, ID or type. To reorder, clear the search, hold the **left mouse button** on the six-dot grip beside the row number and release at the insertion line. Move up / down is also available when the search is empty and the copy is writable. Reordering does not change activation. To remove a mod, select it, then use **Remove** in its details and confirm.

Click **Sort by dependencies**, left of **Install MOD**, to order the entire library using `requires`, `load_after` and `load_before`. When several mods are eligible, their current positions break ties. The selected copy’s load order is saved for the launcher; refresh or reopen its Mods view if already open. Missing or disabled requirements are reported, not installed or enabled. A dependency cycle leaves the order untouched.

**Free download; no activation fees.** The upstream WTOffline project is free and open source. This independent Workshop release is distributed as a free binary under its own terms; its source is not published here. If someone sold you this project as a paid download or activation, request a refund. This is not an official Gaijin product.

<a id="chinese"></a>
## 简体中文

WTOffline 的免费独立 MOD 管理工具：安装 ZIP，选择某个游戏副本下次要加载哪些 MOD，调整顺序，也能直接修改已适配的参数，无需手改 TS。

**工具更新：**从 0.4.0 起，启动时会自动检测；也可按顶栏的 **检测更新**。发现新版可选择「更新并重启」「稍后」「不再提示此版本」。0.3.1 或更旧版本须先手动替换一次 EXE。

1. 从 GitHub Releases 下载 Windows 成品 ZIP，解压后运行 **WTOffline-MOD-Manager.exe**。无需安装 Python、注册或激活；需要 Windows 10/11 x64 和 [微软 WebView2 运行时](https://developer.microsoft.com/microsoft-edge/webview2/)。
2. 首次选择 WTOffline 启动器和**已在启动器登记的客户端副本**，核对底部 Mods 仓库是否与启动器一致。
3. 点 **安装 MOD**，将可信的 ZIP 拖入虚线框或手动选择，核对后确认。选中模组，在详情里点击胶囊开关。**启用**：该副本下次启动时纳入加载；**禁用**：下次跳过，但保留 MOD 文件和参数。新装默认禁用，不影响其他副本。
4. 正在运行的游戏不会热切换。结束当前游戏及本地服务端，从 WTOffline 重新启动同一个副本；若有缺失依赖等问题，启动器仍可能拒绝这套组合。不要同时在两个程序中编辑同一配置。

**使用模组库：** 每行的**加载状态**（已启用／已禁用／未知）与版本兼容性分开显示。未绑定时是**未知**，不是已禁用。安装了 100 个 MOD 也能在列表内滚动，或用名称、ID、类型搜索。排序时先清空搜索，按住行号左侧的六点拖柄，用**鼠标左键**拖至插入线处松开。已绑定可写副本且未筛选时，也可以使用「上移 / 下移」。排序不影响是否启用。需要移除时，选中模组，再用详情中的「移除 MOD」并确认。

点击「安装 MOD」左侧的「按依赖排序」，即使正在搜索也会排序整个模组库。根据 `requires`、`load_after`、`load_before` 调整顺序；当多个 MOD 都可排到下一位时，优先保留原先在前的。结果写入当前副本，启动器刷新或重新打开模组页后读取。缺少依赖或依赖未启用时只提示；循环依赖不会改动原顺序。

**免费下载，没有激活费。** WTOffline 离线项目开源、免费；这款独立管理工具也免费，本版采用单独的成品授权，本仓库不发布其源码。如果有人向你收取本项目的下载费或激活费，请向卖家申请退款。本工具非 Gaijin 官方产品。

### Verify your download / 核对下载

SHA-256 · `WTOffline-MOD-Manager-0.4.2-win-x64.zip`

```text
3fdac76db4349964d6f1bb761a503c255828ba9137e61d4d3d719f2c7306278c
```

[MOD development manual / 开发手册](https://wto-project.net/mod-docs) · [Community Discord / 社区频道](https://discord.gg/P566xWNpEs)

Binary license and third-party notices are in the ZIP under **Licenses/**. 成品使用许可和第三方声明随包提供，见 **Licenses/**。
