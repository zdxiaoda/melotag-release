# 音签 Melotag：星火应用商店提交物料

> 状态说明：本目录是提交准备材料。仓库中存在对应文件，不代表应用已经在星火应用商店提交、审核通过或上架；实际状态以投稿器、星火审核结果和商店上架结果为准。

## 1. 本次提交用到的安装包

星火应用商店的 deb 在干净系统上需要能一键安装，因此使用自带 .NET 运行时的独立包：

- 包名（pkgname）：`melotag-standalone`
- 文件名：`melotag-standalone_<ver>_amd64.deb`
- 来源：主仓库 `Melotag` 的 release 工作流中 `Build self-contained .deb (Spark Store)` 步骤，产物随 GitHub Release 上传
- 当前版本参考：`2.0.0`（以 `Directory.Build.props` 的 `Version` 和实际 deb 为准）

不要投递小体积的 `melotag_<ver>_amd64.deb`：那个包是框架依赖版，需要用户另外安装 .NET 10 运行时，审核在干净系统上测试会失败。

## 2. 投稿器字段对照

以下字段适用于星火投稿器的「投稿应用」窗口，按顺序填写或复制：

| 投稿器字段 | 填写值 |
| --- | --- |
| 安装包（deb） | `melotag-standalone_<ver>_amd64.deb`（来自对应版本的 GitHub Release） |
| 应用名称 | 音签 Melotag |
| 包名（pkgname） | melotag-standalone |
| 版本号 | 2.0.0（以实际 deb 和 `Directory.Build.props` 为准） |
| 作者（原作者信息） | zdxiaoda |
| 官网地址 | https://github.com/zdxiaoda/Melotag |
| 贡献者 | zdxiaoda <xiaoda@duck.com> |
| 联系邮箱 | xiaoda@duck.com |
| 分类 | 音乐（music） |

### 图标与截图

路径均相对本仓库根目录；投稿器支持 PNG，图标分辨率需在 128×128 到 512×512 之间，截图 1 到 5 张。

| 素材 | 文件 | 说明 |
| --- | --- | --- |
| 应用图标 | `store/images/melotag-logo.png` | 512×512 PNG |
| 截图 1 | `store/images/screenshots/zh-CN/01-main.png` | 1600×900 PNG，主界面（作词字段、已修改状态配色） |
| 截图 2 | `store/images/screenshots/zh-CN/02-match.png` | 批量自动匹配（置信度阈值、指纹优先） |
| 截图 3 | `store/images/screenshots/zh-CN/03-lyrics.png` | 歌词面板（对齐时间戳） |
| 截图 4 | `store/images/screenshots/zh-CN/04-rename.png` | 重命名 |
| 截图 5 | `store/images/screenshots/zh-CN/05-settings.png` | 设置（界面页、关闭到托盘） |

截图按 01 → 02 → 03 → 04 → 05 的顺序拖入投稿器。现有截图采自 2.0.0 界面（见 `store/README.md` 第 5.2 节）。投稿器最多接受 5 张，正好全部使用；界面再次变化时需先重新采集同名文件。

### 标签

投稿器下拉列表中的可选值与建议：

| 标签 | 值 | 本次是否勾选 | 说明 |
| --- | --- | --- | --- |
| 社区开发 | community | 勾选 | 源码公开项目（MIT + NO CLAUDE License，MITNC-1.0），GitHub 仓库地址 https://github.com/zdxiaoda/Melotag |
| Ubuntu | ubuntu | 实测后勾选 | 表示在 Ubuntu 22.04 上测试通过；未测就不要勾 |
| Debian | debian | 实测后勾选 | 表示在 Debian stable 上测试通过；未测就不要勾 |
| deepin | deepin | 实测后勾选 | 表示在 deepin 23 上测试通过；未测就不要勾 |
| ACE Debian 12 / 13 / SID、ACE deepin 23 | amber-ce-* | 不勾 | 正常桌面应用，直接安装到主机即可，不需要容器标签 |
| 必须安装到主机 | native | 不勾 | 本应用不是输入法、主题或需要系统服务的程序；若审核建议可再勾 |
| Wine 软件 | dwine5 | 不勾 | 原生 .NET / Avalonia 应用，不是 Wine 打包 |

标签规则参考星火 wiki 的「投递指南」：不确定是否在对应发行版通过测试时，只保留「社区开发」。

### 应用描述

直接复制下面的正文到投稿器的「应用描述」栏（已按星火要求使用中文、不含 Emoji）：

```text
音签 Melotag 是一款本地音乐标签编辑与曲库整理工具，适合整理下载的音乐、补全专辑信息，以及为本地曲库统一封面与歌词。可拖入文件或文件夹，逐首编辑标题、艺术家、专辑、专辑艺术家、年份、音轨、碟号、流派、注释、作曲、作词、歌词与封面，并查看格式、时长、码率、采样率、声道和文件大小。支持 MP3、FLAC、APE、WavPack、MPC、OGG、Opus、M4A、MP4、WAV、AIFF、WMA、DSF 等格式；DFF 与 TTA 暂不支持，多音轨文件会被跳过，MP4/WMA/AIFF 不写作词。

主要功能：
- 标签编辑与批量操作：支持 ID3v2.3/2.4、保留文件修改时间、歌词写入标签与封面替换；批量编辑可对选中或全部文件统一设为固定值、添加前后缀或字段内查找替换，执行前实时预览；全部保存前可预览改动字段并勾选保存。
- 在线匹配与确认队列：网易云音乐、QQ 音乐、酷狗、酷我、MusicBrainz、AcoustID、Cover Art Archive、iTunes、Last.fm、LRCLIB；候选带匹配置信度，可设自动应用阈值，其余进入确认队列逐条对比后采纳或跳过；结果可按来源筛选，批量自动匹配只处理选中的行。
- AcoustID 音频指纹：没有标签或文件名错乱时按声音内容识别；指纹在本机计算，只发送指纹与时长，不上传音频；批量匹配支持只按指纹查询的「指纹优先」模式。
- 专辑匹配：按文件夹分组挑选 MusicBrainz 发行版，预览每首文件对应的曲目（可手动调整），整组写回专辑、专辑艺术家、年份、曲名、音轨号、碟号与专辑封面。
- 歌词与封面：搜索 LRC 歌词，整理时间标签、一键对齐时间戳（等宽格式，打开时默认自动对齐），按多种编码导入导出；封面可在线查找、本地选择、导出、移除与批量提取，并按体积、宽高自动缩放。
- 重命名：支持 @0-@8 字段模板、默认“歌手 - 歌名”规则与正则捕获组，实时预览并按重名自动编号，可连带处理 .lrc 与封面；反向模式可从文件名写回标签。
- 标签体检与乱码修复：按缺字段、封面分辨率过低、音轨跳号、文件名与标签不一致、疑似重复分组并提供一键修复；乱码字段按多种编码重新读取后列出结果供选择，默认不改动文件。
- 历史、托盘与简繁：保存或重命名前把标签快照写入本地数据库，可查看、恢复或清空；桌面端可关闭窗口时最小化到托盘；标签、文件名及同名 .lrc 与封面支持简繁转换。
- 界面：简体中文、繁體中文、日本語、English；深色与浅色主题可跟随系统或手动切换，强调色取品牌配色；列可自定义显示与顺序并按任意列排序。

安装包已自带 .NET 运行时，无需另外安装。标签读写与保存都在本地完成，不联网也可编辑；在线匹配与歌词搜索需要网络，结果取决于第三方服务的可用性。DSF 写入已用真实 DSD 样本验证；DFF/TTA 暂不支持，多音轨文件会被跳过。Linux 上 AcoustID 指纹解码依赖系统 GStreamer 及解码插件（如 gstreamer1.0-libav），缺失时会在源列表报错并提示安装。
```

### 测试情况

提交前请按实际测试环境修改下面正文；未测过的发行版不要写「通过」，也不要勾选对应标签：

```text
Ubuntu 24.04 x64：使用 apt 安装 melotag-standalone_<ver>_amd64.deb 成功，应用可启动，能够打开本地音频文件并读取、编辑、保存标签、封面与歌词，卸载后无残留；安装包自带 .NET 运行时，无需额外安装依赖。未在 Ubuntu 22.04、Debian stable、deepin 23 上实测。
```

## 3. 提交步骤

1. 确认对应版本的 GitHub Release 已包含 `melotag-standalone_<ver>_amd64.deb`（由主仓库 release 工作流生成）。
2. 打开星火投稿器，把该 deb 拖入「安装包（deb）」区域；包名、版本号、官网地址、作者和应用描述会自动填充，若未自动填写则按第 2 节表格手动补齐。
3. 填写应用名称、贡献者、联系邮箱；上传图标与 5 张截图；粘贴应用描述、填写测试情况、选择分类「音乐」和标签「社区开发」。
4. 点击「提交投稿」，等待星火审核邮件；审核通过后会在每日凌晨 01:30（GMT+8）上架。
5. 后续版本首次上架后，可在主仓库 release 工作流中接入 `spark-store-submitter-cli --auto --deb` 自动更新（该工具会复用商店里已有的图标、截图和简介）；首次上架仍需按本节手动提交。

## 4. 审核前自查

- deb 包名、`.desktop` 文件名与包名一致：`melotag-standalone.desktop`，位于 `/usr/share/applications/`；`Exec` 指向 `/usr/bin/melotag-standalone`。
- control 必填字段 `Package`、`Version`、`Architecture`、`Maintainer`、`Description` 齐全，且不带中文文件名。
- 图标为 512×512 PNG，截图 1 到 5 张 PNG；描述为中文、不含 Emoji。
- 安装包自带 .NET 运行时，不再依赖 `dotnet-runtime-10.0`；`Recommends` 仅保留 `gstreamer1.0-libav`。
