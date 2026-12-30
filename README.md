<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-zh-dark.png">
    <img alt="精确制导 · 选好落点，练准每一投" src=".github/assets/banner-zh-light.png" width="860">
  </picture>
</p>

# 精确制导 — Line Them Up

**简体中文** | [English](README.en.md)

精确制导是一款《无畏契约》点位训练工具。在 13 张地图里选好站位和落点，就能查看投掷路线，比较飞行时间和容错，再切回第一人称试投。你也可以从社区挑一组猎枭双箭，跟着地面指引换位，把两次出箭连起来练。

## 安装

**[下载 Windows x64 安装包](https://github.com/tonyDango/LineThemUp/releases/latest/download/LineupLab-Setup-x64.exe)** · [版本记录与校验值](https://github.com/tonyDango/LineThemUp/releases) · [夸克网盘](https://pan.quark.cn/s/03f2485ed4e2)

- **系统**　64 位 Windows，支持 Direct3D 11 的显卡，以及 [Microsoft Edge WebView2 运行时](https://developer.microsoft.com/microsoft-edge/webview2/)。
- **游戏**　请先安装并更新《无畏契约》国服或 VALORANT 国际服。精确制导会从本机游戏目录读取地图资源。

运行 `LineupLab-Setup-x64.exe`，确认安装目录后开始安装。更新时先退出客户端，再在原目录选择 **更新安装**。本机点位、设置和登录档案都会保留。

当前安装包未做 Windows 代码签名。若系统显示「未知发布者」，请先核对下载来源，并将文件的 SHA-256 与对应版本发布页中的校验值比对。

## 先练一条路线

1. 选好地图和英雄，点击 **开始训练**。站到准备投掷的位置，按 **J** 选落点。
2. 在右侧比较推荐路线，点击 **试投**。按 **N** 放大瞄点，投出后按 **V** 切换视角，查看技能在哪儿反弹、最终落在哪里。
3. 按 **R** 重试。自由练习时，等技能落地后按 **F9** 保存点位，按 **O** 找回。

想直接练别人的点位？按 **G** 打开社区广场，点英雄名右侧的技能图标，再按难度、标签或单／双点位筛选。以上均为默认键位。

### 投喂作者

如果精确制导帮你练会了一条常用路线，可以在客户端首页右上角选择 **投喂作者**。

## 反馈与建议

欢迎通过 [GitHub Issues](https://github.com/tonyDango/LineThemUp/issues) 提交问题或建议。描述落点偏差时，请附上客户端版本、地图、英雄、技能和复现步骤。如果方便，也可以附上站位与瞄点截图。

公开反馈前请遮挡个人信息。需要附带本机点位时，可以在客户端使用 **上报 Bug**，报告仅开发者可见。

## 常见问题

**必须登录才能练习吗？**\
本机训练和保存点位可以离线使用。浏览社区、上传点位和同步收藏需要联网登录。

**地图加载失败怎么办？**\
先确认游戏已更新，再点击首页右下角的区服文件夹，核对当前区服和游戏目录。

**怎么让画面比例和游戏一致？**\
在显示设置中选择与游戏相同的分辨率和缩放方式。例如在 16∶10 屏幕上使用 16∶9 分辨率时，选择「适应」会保留上下黑边。

**以后怎么更新？**\
点击首页右下角的「检查更新」。兼容更新可直接在客户端应用。提示需要完整安装时，请下载新版安装包。

**为什么 GitHub 上的 Source code 里没有客户端？**\
本仓库用于发布安装包、说明和收集反馈。GitHub 自动生成的源码归档只包含仓库文档和图片，请在 Releases 的 Assets 中选择 `.exe` 文件。

## 项目说明

精确制导是独立开发的玩家训练工具，与 Riot Games 或腾讯游戏没有隶属关系。《无畏契约》、VALORANT 及相关游戏内容的权利归各自权利人所有。
