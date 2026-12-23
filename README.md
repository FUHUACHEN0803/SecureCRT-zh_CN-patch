# SecureCRT 9.6.3 简体中文汉化补丁（macOS）

适用于 macOS 版 **SecureCRT 9.6.3（Intel / x86_64）** 的简体中文汉化补丁，当前版本 **v4（完整设置版）**。

## 下载

- 直接下载：[`SecureCRT-9.6.3-zh_CN-patch-v4.zip`](./SecureCRT-9.6.3-zh_CN-patch-v4.zip)

## 安装

1. 先完全退出 SecureCRT（⌘Q）。
2. 解压压缩包，在终端进入目录执行：

```bash
chmod +x install.sh uninstall.sh
./install.sh
```

如果 SecureCRT 不在 `/Applications`，可传入应用路径：

```bash
./install.sh "/Applications/SecureCRT.app"
```

3. 重新打开 SecureCRT。

安装脚本会自动：

- 备份原始主程序、原始 `SecureCRT_fr.qm` 到 `~/Library/Application Support/VanDyke/SecureCRT/zh-cn-patch-backup/`（只备份一次，避免覆盖原始备份）；
- 设置 `Global.ini` 的 `S:"Locale"=fr_CA`，并保留原 Locale 行到 `Global.ini.zh-cn.locale.orig`；
- 规范会话配置里的 `GB18030 简体中文` 编码名（有备份）；
- 重新进行本地 ad-hoc 签名。

## 卸载还原

先退出 SecureCRT，然后执行：

```bash
./uninstall.sh
```

脚本会恢复原主程序、原语言包、原 Locale 及被规范化的会话编码名，并重新签名。

## v4 修复与更新

1. **修复"全局选项 / 会话选项里的设置页还是英文"**
   - 设置类界面由 `libClientConfigUiQt.dylib`、`libCommonUiQt.dylib`、`libSSH2ClientQt.dylib` 通过 Qt `.qm` 翻译加载；v4 重新构建完整中文语言包 `SecureCRT_zh_CN.qm`（14.6 万条翻译），补齐三个插件库中的设置页、复选框、按钮、提示、凭据、防火墙、SSH2、关键字高亮、外观、日志、打印、端口转发等字符串。
   - 安装脚本会确保 `Global.ini` 中 `S:"Locale"=fr_CA`，让插件正常读取中文 `.qm`。
2. **修复"点击连接转圈"**
   - 定位到连接时弹出的隐藏模态框：会话配置里使用了 Windows 格式的字符编码名 `GB18030 简体中文`，macOS 版 SecureCRT 不识别该名称，会弹出"系统不支持字符编码"对话框。安装脚本自动扫描 `Sessions/**/*.ini` 进行规范化。
3. **补齐其他界面**
   - 主窗口、顶部菜单栏、右键菜单、命令管理器、快速连接、会话管理器、全局选项 17 个分类页、会话选项 21 个分类页、管理已保存的凭据、管理代理密钥、键位映射编辑器、新建会话向导等均已汉化。

## 已知保留项（非漏译）

以下属于产品名、协议/技术术语、主题/配色方案专名、认证方式名或配置数据标识，保留原文不影响使用；其中状态栏项目名是程序内部配置 ID，改成中文会导致状态栏项目失效，因此不做修改：

- 协议/仿真/字体/主题名：`SecureCRT`、`SSH2`、`SFTP`、`Xterm`、`ANSI with 256color`、`Menlo 11pt`、`Courier New 10pt`、`Chalkboard`、`Solarized` 等配色方案名；
- 认证方式名：`PublicKey`、`Password`、`GSSAPI`、`Keyboard Interactive`；
- 用户配置/内部标识：`Sessions`、`Commands` 根目录名，状态栏可用项目 `Protocol Information`、`Cursor Position` 等，防火墙项 `None`；
- 关键字高亮的匹配样式值 `Whole words`、日志/路径/正则表达式等用户数据。

## 免责声明

- 本补丁仅供学习交流与个人使用，**不包含任何破解或授权修改**，请在使用正版授权的前提下安装。
- SecureCRT 及其相关商标、版权归 VanDyke Software 所有。