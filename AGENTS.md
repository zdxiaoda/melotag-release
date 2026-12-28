# AGENTS.md

面向开发者和自动化代理的 `melotag-release` 仓库说明。用户文档见 [README](README.md)；商店提交步骤与字段对照见 [store/README.md](store/README.md) 与 [store/spark/README.md](store/spark/README.md)。

## 仓库结构

```
packaging/  打包脚本（由主仓库 CI checkout 到 packaging/ 路径使用）：Inno Setup、MSIX、RPM、Flatpak
store/      商店物料：三语 listing、隐私政策、星火应用商店提交说明、截图/图标/poster/hero、Remotion 宣传片
```

应用本体在 [zdxiaoda/Melotag](https://github.com/zdxiaoda/Melotag)。版本号以主仓库 `Directory.Build.props` 的 `Version` 为准。

## 商店文案写作指南

以下规则适用于 `store/listing/*/listing.md`、`store/README.md`、`store/spark/README.md`、宣传片文案（`store/trailer/src/data/captions.ts`）与海报文案（`store/tools/Generate-StoreArt.py`）。改动商店文案前先通读本节。

### 总体风格

- **用户视角、事实陈述**：只写用户能感知到的行为与结果，不写实现细节（库名、类名、帧名、程序集版本、色值、样本来源等）。
- **不夸大、不做性能承诺**：不写「极速」「秒开」等宣传语，不引用未经验证的结论；有限制或尚不支持的能力必须如实保留限制说明。
- **不宣称状态**：不写已上架、已通过认证或已获得某评级；实际状态以商店返回为准。
- **短句为主**：一条文案一个要点，尽量单句。中文界面文案统一用「」标注（如「对齐时间戳」），与软件内实际文字一致。
- **三语同步**：`zh-CN` / `ja-JP` / `en-US` 表达同一组事实，按各语言自然的界面用词书写，不逐字硬译。

### listing.md 字段规范

Microsoft Store listing 只保留以下字段，**不提供「详细说明 / Description / 詳細説明」**（商店不需要详细说明，简短说明 + 产品功能已足够）：

| 字段 | 规则 |
| --- | --- |
| 产品名称 / 简短标题 | 中文「音签 Melotag」，日文/英文「Melotag」 |
| 简短说明 | 单段，**不超过 270 字符**（三语都要校对字符数）；概括定位与 2–3 个核心卖点，写明本地处理、不上传音频 |
| 产品功能 | 固定 **10 条**，**每条精简为一行短句**，不写长段落、不堆技术细节；格式限制（DFF/TTA 不支持、多音轨跳过）简短保留 |
| 搜索关键词 | 7 条，每条 ≤40 字符，不带编号 |
| 截图说明 | 每张一行，「文件名前缀：描述」；与 `store/images/screenshots/<lang>/` 文件一一对应 |
| 更新说明（What's New） | **精简且带换行**：每段标题一行，其下每个要点单独一行（中文「· 」开头、日文「・」、英文「• 」）；不要写成整段长文；保留当前版本与历史备用文本（如 2.0.0 / 1.8.2 / 1.7.0）。粘贴到 Partner Center 时不带字段标题行 |
| 附加系统要求 / 支持 URL / 网站 / 版权 / 开发者 | 按现有口径保持不变（MIT + NO CLAUDE License (MITNC-1.0) / 2026 zdxiaoda / zdxiaoda / GitHub 链接） |

### 版本与物料同步

- 更新版本时同步：三语 listing（版本号相关描述、更新说明）、`store/README.md`（版本表、物料整理日期、字段对照、截图映射、图片尺寸统计、复现命令）、`store/spark/README.md`（版本、截图清单、应用描述）。
- 涉及界面变化时重截 `store/images/screenshots/<lang>/`：每语言 5 张，命名固定 `01-main / 02-match / 03-lyrics / 04-rename / 05-settings`，1600×900，浅色主题；演示曲库必须为虚构内容（曲名、艺术家、歌词、封面），不含真实曲库或用户文件；「已修改」等演示状态只存在内存中，不写回文件。
- 宣传片与海报文案（`captions.ts`、`Generate-StoreArt.py` 的 `POSTER_SPECS`）同样遵守上述精简与三语同步规则；改动后重新渲染缩略图/成片并校验。
- 合规约定见 `store/README.md` 第 4、5.3 节：字体分工（得意黑 / 思源黑体 / Noto Sans，OFL-1.1）、BGM 署名、不使用平台标识、结尾卡不写商店下载字样。

### 改完商店文案后的检查清单

1. 三语 listing 字段齐全，**没有详细说明字段**；简短说明 ≤270 字符；关键词 ≤40 字符。
2. 产品功能 10 条均为单行短句；更新说明为分行的短句列表（保留换行）。
3. 三语版本号、截图数量与命名、物料日期与 `store/README.md` 一致；无旧截图文件名（`02-lyrics` / `03-rename` / `04-settings`）残留引用。
4. 格式与限制声明和当前实现一致（如 DFF/TTA 不支持、DSF 写入已验证、多音轨跳过）。
5. 复查 `git diff`：无实现细节、无未经证实的宣传语。

## 构建与验证

本仓库主要是脚本与素材，没有需要构建的代码；修改后按以下方式自查：

- 商店图：`uv run --offline --with pillow python store/tools/Generate-StoreArt.py`（脚本自带尺寸/字形/字体校验）。
- 宣传片：`cd store/trailer && npx remotion render src/index.ts trailer-<lang> out/Melotag-trailer-<lang>.mp4` 与 `still` 渲染缩略图，再用 `store/trailer/scripts/validate.sh out/*.mp4` 校验（成片 `out/` 不入库）。
- 打包脚本（`packaging/`）改动后须与主仓库 `release.yml` 的路径约定保持一致。
