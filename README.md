# 虞飞带你学路由交换

<div align="center">

**路由交换技术期末复习神器 · 6 大模块 · 50 张翻转卡片 · 命令速查表**

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/zh-CN/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/zh-CN/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript)
[![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)](https://www.android.com/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](LICENSE)
[![Maintenance](https://img.shields.io/badge/maintained-yes-brightgreen.svg?style=flat-square)]()
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)]()

</div>

---

## 项目简介

**虞飞带你学路由交换** 是一款专为路由交换技术期末复习打造的轻量级学习工具，同时提供 **Web（单文件 HTML）** 和 **Android APK** 双端版本。涵盖课程全部核心考点，支持智能搜索、进度跟踪、翻转卡片背诵、命令速查等实用功能，帮助你在考试前高效冲刺。

> 适合人群：网络工程 / 通信工程 / 计算机相关专业学生，华为 ICT 认证备考者，网络技术自学者。

## 核心特性

| 特性 | 说明 |
| --- | --- |
| **6 大知识模块** | 网络基础 / 路由协议 / VRP 命令 / 协议与技术 / 重点问答 / 重点速记 |
| **6 大命令分组** | 系统基础、VLAN+Trunk+Eth-Trunk、路由、STP、VRRP、ACL+NAT+DHCP |
| **50 张翻转卡片** | 协议、概念、对比、判断等多种题型，支持左右滑动 / 分类筛选 |
| **智能全局搜索** | 跨模块、命令、卡片毫秒级检索，结果关键字高亮 |
| **三态进度跟踪** | 未看 / 看过 / 已掌握 状态切换，进度数据本地持久化 |
| **深色 / 浅色主题** | 护眼双主题，记住用户偏好 |
| **响应式设计** | 移动端、平板、桌面三端自适应，触控 / 鼠标 / 键盘均友好 |
| **零依赖离线运行** | Web 版单文件可离线使用；APK 装好即用，无网络要求 |

## 快速开始

### 方式一：Web 版（推荐）

Web 版为单文件 HTML，零依赖、即开即用。

**1. 克隆仓库**
```bash
git clone https://github.com/Ftory1531/flytory-routeswitch.git
cd flytory-routeswitch
```

**2. 打开应用**

直接双击 `路由交换.html`，或根据系统选择命令：

```bash
# macOS
open 路由交换.html

# Linux
xdg-open 路由交换.html

# Windows (CMD)
start 路由交换.html

# Windows (PowerShell)
Invoke-Item 路由交换.html
```

> 也可部署到任何静态网站托管平台（GitHub Pages、Vercel、Netlify、Nginx 等），将 `路由交换.html` 设为默认入口即可。

### 方式二：Android APK

**1. 下载 APK**

从本仓库 [Releases](../../releases) 页面下载最新版 `虞飞带你学路由交换.apk`，或直接使用本仓库根目录下的 APK 文件。

**2. 安装到手机**

- 将 APK 传到手机，打开文件管理器点击安装
- 若系统提示"未知来源"，前往 **设置 → 安全 → 安装未知应用** 授予对应应用权限
- 安装完成后，在桌面找到"虞飞带你学路由交换"图标即可启动

**3. 最低系统要求**

- Android 5.0 (API 21) 及以上
- 约 5MB 存储空间
- 无需任何运行时权限

## 功能演示

### Web 版截图（占位）

| 首页 | 知识模块 | 翻转卡片 |
| --- | --- | --- |
| *（稍后补充）* | *（稍后补充）* | *（稍后补充）* |

> 截图建议尺寸：375×812（iPhone）或 360×800（Android），放入 `docs/screenshots/` 目录后引用。

## 知识模块概览

### 模块 1：网络基础与以太网
OSI 七层模型、以太网帧结构、交换机工作原理、VLAN、STP 生成树选举规则、冲突域与广播域。

### 模块 2：路由协议（RIP / OSPF）
静态路由、距离矢量与链路状态对比、RIP 防环机制、OSPF 邻居建立 5 条件、DR/BDR 选举、Area 0 骨干区域。

### 模块 3：华为 VRP 系统命令
系统基础、VLAN/Trunk/链路聚合、路由配置、STP、VRRP、ACL/NAT/DHCP 全套配置命令。

### 模块 4：主流协议与技术
GVRP、LACP、VRRP、DHCP 中继、ACL、Easy IP vs NAT Server、Access/Trunk/Hybrid 接口对比、三层交换机跨 VLAN 通信。

### 模块 5：重点问答（8 道大题）
LACP vs 手工聚合、OSPF 邻居条件、三层交换跨 VLAN、Easy IP vs NAT Server、RIP 特点、静态 vs OSPF、接口类型、二层交换原理。

### 模块 6：重点速记（30 条必背）
按 **必考 / 重要 / 了解** 三档分级，覆盖 PDF 所有重点记忆内容。

## 命令速查表速览

```
系统基础    : system-view / sysname / save / reboot / display current-configuration ...
VLAN+Trunk  : vlan batch / port link-type / port trunk allow-pass / eth-trunk ...
路由配置    : ip route-static / ospf router-id / area 0 / network / rip / version 2 ...
STP         : stp mode / stp priority / stp root primary / stp cost / stp edged-port ...
VRRP        : vrrp vrid / virtual-ip / priority / preempt-mode / track interface ...
ACL+NAT+DHCP: acl number / rule permit/deny / nat server / dhcp enable / ip pool ...
```

详细命令及说明见 `路由交换.html` 内 **命令速查表** 模块。

## 项目结构

```
flytory-routeswitch/
├── 路由交换.html              # Web 版单文件应用（HTML + CSS + JS + 数据）
├── 虞飞带你学路由交换.apk     # Android 安装包
├── README.md                  # 项目说明文档
├── LICENSE                    # MIT 开源协议
└── .gitignore                 # Git 忽略配置
```

## 技术栈

**Web 版**
- 纯 HTML5 / CSS3 / 原生 JavaScript（ES5+）
- CSS 变量驱动的主题系统
- `localStorage` 本地持久化
- 3D Transform 翻转卡片动画
- 移动端手势支持（Touch Events）

**Android 版**
- 基于 WebView 容器封装
- 兼容 Android 5.0+
- 离线运行，无需后端服务

## 浏览器兼容性

| 浏览器 | 最低版本 | 状态 |
| --- | --- | --- |
| Chrome / Edge | 80+ | 完美支持 |
| Firefox | 75+ | 完美支持 |
| Safari (macOS / iOS) | 13+ | 完美支持 |
| 微信内置浏览器 | - | 支持 |
| IE 11 | - | 不支持 |

## 路线图

- [x] Web 单文件应用
- [x] Android APK 封装
- [x] 6 大知识模块 + 50 张翻转卡片
- [x] 全局智能搜索
- [x] 进度跟踪 + 主题切换
- [ ] iOS 端（ipa 封装）
- [ ] 错题本 / 收藏功能
- [ ] 学习数据云同步
- [ ] 模拟考试模式
- [ ] 多课程支持（数通、安全、云计算等）

## 贡献指南

欢迎贡献内容、提交 Bug、提出新功能建议！

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 提交 Pull Request

## 开源协议

本项目基于 [MIT License](LICENSE) 开源，您可以自由使用、修改、分发。

## 致谢

- 数据整理与内容编写：**虞飞 / flytory**
- Web 前端架构与实现：开源贡献者
- 灵感来源：华为 ICT 认证体系 / HCIA-Datacom 教学大纲

## 联系方式

- Issue 区：[提交 Issue](../../issues)
- 讨论区：[GitHub Discussions](../../discussions)
- 邮件：1130509533@qq.com

---

<div align="center">

**如果这个项目对你有帮助，请给个 Star 支持一下！**

Made with dedication by 虞飞 & Contributors

</div>
