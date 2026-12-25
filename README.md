<div align="center">

<img src="assets/icon.png" width="128" height="128" alt="Glaude 图标" />

# Glaude

**全方位守护你的 Claude 使用环境**

网络、代理、浏览器、系统，一处配置，持续守护。<br>
内置安全浏览器能力，无需另装内嵌浏览器；原生轻量，安装包仅约 10 MB。

**简体中文** | [English](README.en.md)

[![Download](https://img.shields.io/badge/下载-最新版本-2ea44f?style=flat&logo=apple&logoColor=white)](https://github.com/Rex-xingjl/Glaude-releases/releases/latest) [![Release](https://img.shields.io/github/v/release/Rex-xingjl/Glaude-releases?style=flat&label=版本&color=D97757)](https://github.com/Rex-xingjl/Glaude-releases/releases/latest) [![Downloads](https://img.shields.io/github/downloads/Rex-xingjl/Glaude-releases/total?style=flat&label=下载量&color=blue)](https://github.com/Rex-xingjl/Glaude-releases/releases) ![macOS](https://img.shields.io/badge/macOS-14%2B-000000?style=flat&logo=apple&logoColor=white) ![Apple Silicon](https://img.shields.io/badge/Apple%20Silicon-arm64-555555?style=flat) ![Size](https://img.shields.io/badge/安装包-约%2010%20MB-8A2BE2?style=flat)

</div>

## 全方位守护

Glaude 常驻 macOS 菜单栏，把 Claude 使用环境中可能泄露的每一层都管起来：

| | 守护层 | 守护内容 |
|:---:|---|---|
| 🛡️ | **网络** | PF 防护内核拦截受保护网段的直连，封堵物理网卡公网 IPv6 绕过，每次拦截都有记录 |
| 🧭 | **代理** | 核验 DNS、STUN 3478 规则和出口，发现漂移立即告警，经你确认后做最小修复 |
| 🌐 | **安全浏览器** | 用本机浏览器开启隔离档案：独立数据目录，时区与语言对齐，屏蔽定位，指纹混淆；为主流浏览器安装 WebRTC / DoH 防泄露策略 |
| 💻 | **系统** | 对齐时区、地区和语言，扫描并清理本机 Claude 凭据条目 |
| 🔄 | **持续** | 菜单栏实时显示守护状态；网络切换、休眠唤醒后自动巡检并自愈，开机自动启动 |
| 🩺 | **体检** | 分阶段检查主机、代理、浏览器和防护状态，列出风险并协助修复 |

### 安全浏览器，无需另装浏览器

Glaude 不内嵌浏览器内核，而是直接调用你已安装的 Microsoft Edge、Brave、Vivaldi 或 Google Chrome，在独立档案中启动。档案与你日常使用的浏览器数据完全分开，不改动浏览器本身。Google Chrome 不支持指纹混淆，其余隔离能力照常可用。

### 原生轻量

Glaude 使用 Swift 原生开发，不捆绑浏览器或运行时，安装包仅约 10 MB。它常驻菜单栏，不打扰日常使用。

## 安装

1. 打开 [最新版本](https://github.com/Rex-xingjl/Glaude-releases/releases/latest)，下载 `Glaude-<版本>.dmg`。
2. 打开磁盘映像，把 **Glaude** 拖到 **应用程序** 文件夹。
3. 从「应用程序」启动 Glaude。它会常驻菜单栏。
4. 首次配置时按界面提示输入管理员密码，以安装防护内核。

从 1.0.3 及更早版本升级时，请下载最新安装包，替换「应用程序」中的旧版本。1.0.4 起可在应用内更新。

## 首次使用

1. 先打开并运行本机代理客户端。Glaude 可识别 FlClash、Clash Verge、Mihomo Party、ClashX、ClashX Pro、Clash Nyanpasu，以及自定义 Mihomo。
2. 打开 Glaude 主窗口，使用「一键环境配置」完成防护内核、网段、物理网卡 IPv6、代理 DNS / 3478 规则、出口验证、系统环境和开机启动。
3. 需要安全浏览时，到「浏览器」页创建隔离档案。使用本机已安装的 Microsoft Edge、Brave、Vivaldi 或 Google Chrome 即可。
4. 之后可用「体检」复查当前环境；有风险项时按界面说明处理。

## 更新

Glaude 每天检查一次新版本，也可在「设置 → 软件更新」中立即检查。新版本由你确认后才安装。

## 卸载

1. 打开 Glaude，进入「内核」页，卸载守护进程。这一步会还原 `/etc/pf.conf`。
2. 如已安装浏览器防泄露策略，到「浏览器」页卸载对应描述文件。
3. 退出 Glaude，把「应用程序」中的 Glaude 移到废纸篓。

请先卸载守护进程，再删除应用，避免系统里留下 PF 规则。

## 常见问题

**支持 Intel Mac 或 macOS 13 及更早版本吗？**  
当前版本仅支持 Apple 芯片和 macOS 14 及以上。

**为什么需要管理员密码？**  
防护内核以系统守护进程运行，并写入 PF 规则。安装、升级和卸载都需要你确认授权。

**Glaude 会替换我的代理客户端吗？**  
不会。Glaude 与已安装的 Clash / Mihomo 客户端配合工作，读取其控制器和配置，检查规则与出口，并在你确认后做最小修复。

**更新失败怎么办？**  
先确认网络可以访问 GitHub，再在「设置 → 软件更新」中重试。仍失败时，下载最新安装包，拖入「应用程序」覆盖安装。

**在哪里反馈问题？**  
请到 [Issues](https://github.com/Rex-xingjl/Glaude-releases/issues) 提交，并附上 macOS 版本、Glaude 版本和复现步骤。
