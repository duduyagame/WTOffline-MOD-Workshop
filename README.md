# WTOffline MOD Workshop

**Windows x64 · v0.5.7 · SKY Tuan**　|　[English](#english) · [简体中文](#chinese)

**[Download for Windows / 下载 Windows 成品](https://github.com/duduyagame/WTOffline-MOD-Workshop/releases/download/v0.5.7/WTOffline-MOD-Manager-0.5.7-win-x64.zip)** · **[Download tool source / 下载工具源码](https://github.com/duduyagame/WTOffline-MOD-Workshop/releases/download/v0.5.7/WTOffline-MOD-Manager-0.5.7-source.zip)**



<a id="english"></a>
## English

A free, standalone mod manager for WTOffline. Install a ZIP, choose which mods a game copy will load, arrange their order and tune supported parameters without editing TypeScript.

Open **Creative Workshop** in the title bar to browse the public community catalog. Open a card for its instructions, author repository and version. Install or update a trusted mod into the bound Mods folder; the downloaded ZIP is not kept. A new mod is not automatically enabled. For your own local ZIP, use **Home → Install MOD**; your original archive is never deleted. Authors can use **Share MOD** to submit a listing for review. The catalog is separate from the tool release repository.

**Updates on Home:** When the catalog verifies a newer release for the same MOD ID, Home shows the installed and available versions and an Update button. Confirm the change before anything downloads. The button disappears after updating. Only copies installed or updated by Creative Workshop have an Open in Workshop button; it jumps to that specific listing and opens its details. Side-loaded copies can still show available updates without being labeled as Workshop installs. An offline snapshot cannot authorize an update.

**Updates:** Workshop 0.4.0 and newer automatically check the project's public Releases at startup and offer a manual **Check for updates** button. Confirm **Update & restart** to install an available version, or skip just that version. Switch from 0.3.1 or older by replacing the EXE manually once.

1. Download the Windows ZIP from GitHub Releases, extract it, then run **WTOffline-MOD-Manager.exe**. No installer, account or Python is required. Requires Windows 10/11 x64 and the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).
2. Select your WTOffline launcher and the game copy **registered in that launcher**. Confirm that the Mods repository is the one the launcher uses.
3. Open **Install MOD**, drop a trusted ZIP into the dashed box or choose it manually, and confirm the preview. Select the mod and use the pill switch in its details: **on** includes it in this copy's next launch; **off** excludes it. Turning a mod off does not uninstall it, and does not change any other copy. A fresh install is off by default.
4. Stop the current game and its local server, then start the same copy through WTOffline for the change to take effect; this is not hot reload. The launcher can reject an invalid mod set, e.g. if a required dependency is missing. Do not edit the same configuration in two apps at once.

**Configure and bind:** Launcher compatibility warnings do not prevent saving validated mod parameters. Missing saved launcher or game client paths open Paths on startup.

**Using the mod library:** The **Load state** column shows **Enabled**, **Disabled**, or **Unknown** for this game copy, independently of version compatibility. An unbound copy is **Unknown**, not Disabled. Scroll inside the list to browse a collection of 100 mods, or search by name, ID or type. To reorder, clear the search, hold the **left mouse button** on the six-dot grip beside the row number and release at the insertion line. Move up / down is also available when the search is empty and the copy is writable. Reordering does not change activation. To remove a mod, select it, then use **Remove** in its details and confirm.

Click **Sort by dependencies**, left of **Install MOD**, to order the entire library using `requires`, `load_after` and `load_before`. When several mods are eligible, their current positions break ties. The selected copy’s load order is saved for the launcher; refresh or reopen its Mods view if already open. Missing or disabled requirements are reported, not installed or enabled. A dependency cycle leaves the order untouched.

**Free download; no activation fees.** The upstream WTOffline project is free and open source. This independent Workshop release is distributed as a free binary under its own terms; the matching tool source is available as a separate Releases asset, with bilingual build instructions and third-party notices. This does not grant a new open-source license. If someone sold you this project as a paid download or activation, request a refund. This is not an official Gaijin product.

<a id="chinese"></a>
## 简体中文

WTOffline 的免费独立 MOD 管理工具：安装 ZIP，选择某个游戏副本下次要加载哪些 MOD，调整顺序，也能直接修改已适配的参数，无需手改 TS。

从顶栏进入**创意工坊**。点卡片查看用法、作者仓库和版本；确认来源可信后，可直接安装或更新到已绑定的 Mods 目录，不保留下载的 ZIP。新装不等于启用，需要时请回首页打开该 MOD 的开关。自己保存的 ZIP 仍从「首页 → 安装 MOD」导入，工具不会删除原件。作者可用「分享 MOD」提交条目供审核；工坊目录与工具本体的发行仓库相互独立。

**首页更新提醒：** 当前目录核实同一 MOD ID 有新版时，首页会显示版本变化和「更新」；点击确认后才下载，更新成功按钮自动消失。只有实际通过创意工坊安装或更新过的 MOD 才显示「前往创意工坊」：点击会定位到对应卡片并自动打开详情。手动装的 MOD 也能提示新版，但不会仅因同名或同 ID 被标为来自工坊。离线缓存不用于确认更新。

**工具更新：**从 0.4.0 起，启动时会自动检测；也可按顶栏的 **检测更新**。发现新版可选择「更新并重启」「稍后」「不再提示此版本」。0.3.1 或更旧版本须先手动替换一次 EXE。

1. 从 GitHub Releases 下载 Windows 成品 ZIP，解压后运行 **WTOffline-MOD-Manager.exe**。无需安装 Python、注册或激活；需要 Windows 10/11 x64 和 [微软 WebView2 运行时](https://developer.microsoft.com/microsoft-edge/webview2/)。
2. 首次选择 WTOffline 启动器和**已在启动器登记的客户端副本**，核对底部 Mods 仓库是否与启动器一致。
3. 点 **安装 MOD**，将可信的 ZIP 拖入虚线框或手动选择，核对后确认。选中模组，在详情里点击胶囊开关。**启用**：该副本下次启动时纳入加载；**禁用**：下次跳过，但保留 MOD 文件和参数。新装默认禁用，不影响其他副本。
4. 正在运行的游戏不会热切换。结束当前游戏及本地服务端，从 WTOffline 重新启动同一个副本；若有缺失依赖等问题，启动器仍可能拒绝这套组合。不要同时在两个程序中编辑同一配置。

**配置与绑定：** 启动器兼容提示不限制编辑和保存通过校验的模组参数。已绑定的启动器或客户端路径失效时，工具启动会弹出路径设置。

**使用模组库：** 每行的**加载状态**（已启用／已禁用／未知）与版本兼容性分开显示。未绑定时是**未知**，不是已禁用。安装了 100 个 MOD 也能在列表内滚动，或用名称、ID、类型搜索。排序时先清空搜索，按住行号左侧的六点拖柄，用**鼠标左键**拖至插入线处松开。已绑定可写副本且未筛选时，也可以使用「上移 / 下移」。排序不影响是否启用。需要移除时，选中模组，再用详情中的「移除 MOD」并确认。

点击「安装 MOD」左侧的「按依赖排序」，即使正在搜索也会排序整个模组库。根据 `requires`、`load_after`、`load_before` 调整顺序；当多个 MOD 都可排到下一位时，优先保留原先在前的。结果写入当前副本，启动器刷新或重新打开模组页后读取。缺少依赖或依赖未启用时只提示；循环依赖不会改动原顺序。

**免费下载，没有激活费。** WTOffline 离线项目开源、免费；这款独立管理工具也免费，本版成品许可不变；工具源码以独立附件公开，含中英文构建说明及第三方声明。本次公开不另行授予开源许可。如果有人向你收取本项目的下载费或激活费，请向卖家申请退款。本工具非 Gaijin 官方产品。

### Verify your download / 核对下载

SHA-256 · `WTOffline-MOD-Manager-0.5.7-win-x64.zip`

```text
763c0048c8cbb9dcd289dc4b29aa252f4e464882e239a36c626c191337b351ae
```

[MOD development manual / 开发手册](https://wto-project.net/mod-docs) · [Workshop catalog / 工坊目录](https://github.com/duduyagame/WTOffline-Workshop-Catalog) · [Community Discord / 社区频道](https://discord.gg/P566xWNpEs)

Binary license and third-party notices are in the Windows ZIP under **Licenses/**. 成品许可和第三方声明见 Windows ZIP 内的 **Licenses/**。

SHA-256 · `WTOffline-MOD-Manager-0.5.7-source.zip`

```text
6a671ba96654109a094024c9537c32116601da687981068cdef837c180b545c1
```

The repository tag auto-generated archive is not the tool source package. GitHub 标签自动生成的 `Source code (zip)` 不是工具源码；请下载上面列出的附件。
