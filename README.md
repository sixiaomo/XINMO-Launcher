# 小寞启动器 XINMO 6.0

给 **GTA6（Windows 10/11 x64）** 用的多引擎一键启动器：统一管理 VODKA / dilih / LarpCity / CNF-MNK 等引擎，内置画质档位、分辨率预设、缓存管理、键位设置、修改器注入与窗口化，选好引擎点一下即可进游戏。

启动器完全免费，只有打赏，没有付费版。

---

## 下载

> 6.0 安装包体积较大（zip 约 560MB、安装版约 708MB），GitHub 仓库单文件提交上限 100MB，因此安装包放在 **Releases 资产**中，不在仓库文件树内。

| 版本 | 说明 | 下载 |
| --- | --- | --- |
| **绿色免安装 zip** | 解压即用，已剔除备份与日志（560.27 MiB） | [XINMO-6.0.0-portable.zip](https://github.com/sixiaomo/Victory-Launcher-Xiaomo/releases/download/v6.0.0/XINMO-6.0.0-portable.zip) |
| **安装版 setup.exe** | Inno 向导安装，含完整引擎与公共运行库（708.48 MiB，已签名） | [gta6-xiaomo-site · v6.0.0 Release](https://github.com/sixiaomo/gta6-xiaomo-site/releases/tag/v6.0.0) |

- 绿色 zip SHA256：`bc1fb9b107dd346cbd9a972579531c5af19e74c8854d83ae11079ccd469b31ff`
- 安装版 setup SHA256：`621f0f023ef3b310f47bd0819bafab03ba3e6906257942de3f34a9903cfeba88`

也可从官网下载直链获取安装版：
<https://xiaomo-launcher-d3fnx19n106399e8-1320062521.tcloudbaseapp.com/downloads/XINMO-6.0.0-setup.exe>

> 安装版使用自签名代码签名证书（CN=Xiaomo Launcher），全新电脑首次运行 SmartScreen 可能提示“未知发布者”，点「更多信息 → 仍要运行」即可。

---

## 快速开始（绿色 zip）

1. 把 `XINMO-6.0.0-portable.zip` 解压到非系统盘目录（例如 `D:\Games\`，不要直接放 C 盘根目录）；
2. 进入 `XINMO 6.0-win32-x64\`，双击 **`XINMO 6.0.exe`**；
3. 首次启动选择引擎 / 游戏目录，选好画质档位后点「启动游戏」；
4. 修改器需在进入单机剧情后再注入，一次只开一个（互斥）。

安装版则双击 `setup.exe` 按向导下一步，默认装到 `%LOCALAPPDATA%\Programs\XINMO6.0`，自动创建开始菜单与桌面快捷方式，可在「应用与功能」卸载。

---

## 6.0 主要特性

- **多引擎统一管理**：VODKA、dilih-stable、LarpCity（含 AMD 线 larp-amd）、CNF-MNK 等，引擎安装 / 更新 / 回滚在启动器内完成。
- **窗口化**：标题栏右上角新增窗口化按钮，支持窗口 / 全屏切换与位置记忆。
- **画质与分辨率**：1K / 2K / 4K 预设修复（dilih 分辨率环境变量注入、画质预设下拉归一化），DLSS / FSR / 帧生成等运行库随包。
- **缓存管理**：更换缓存目录生效并正确回显，可一键清理着色器 / 临时缓存。
- **键位设置**：键位保存与回读修复，按引擎路由写入、未知键防污染、保存后回读校验；支持启动自动切换英文键盘。
- **修改器**：内置 GTAVI Master、小寞 K6、ViceX、小洛 WorldSmith 四套组件，互斥运行、自动卸载冲突项，注入状态与日志可见。
- **Mods 与存档**：Mods 随引擎自动加载，支持存档备份 / 恢复与用户数据持久化。
- **界面**：深色玻璃质感工作台，启动 / 画质 / 修改器 / 工作台 / 设置分屏，内置诊断与日志。

> 引擎与修改器的具体版本以启动器内「引擎仓库 / 修改器页」显示为准；本包为 Windows 10/11 x64。

---

## 目录与技术说明

XINMO 6.0 采用 **Electron 前端 + 本地 C#/.NET 桥（XiaomoLauncher5.UI）** 架构：

- 前端：Electron 页面（`app/`：启动、画质、修改器、工作台、设置等）；
- 本地桥：C# WPF 程序，负责引擎拉起、注入、键位、缓存、Mods 与诊断；
- 引擎与运行库：`engines/`（VODKA / dilih / Larp / CNF-MNK）、`runtime/`（D3D12Core、DLSS、FSR、shader-replace）、`tools/`（修改器组件）。

本仓库中保留的 **4.4 旧版内容**（`launcher/` 单文件 C# WinForms 启动器、`engine/` Rust 汉化引擎、`release/XiaomoDesk-4.4.zip`、`docs/` 截图与 `CHANGELOG.md`）为历史版本，仅供回溯；**6.0 下载以本页 Releases 为准**。

---

## 说明

- 本启动器完全免费，只有打赏，没有付费版；**严禁倒卖牟利**。
- 只提供启动器与工具，不提供游戏本体，请自备正版游戏。
- 使用风险自负；修改器 / 改存档前建议先备份存档。
- 联系 QQ：**3221546354**
