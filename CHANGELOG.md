# 更新记录

格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，按日期倒序记录。本仓库不单独维护版本号——PDF 的具体版本以 git 提交历史为准。

## 2026-12-03

### 新增

- **新增 04 分册《GitHub 进阶指南》**（[`guides/04-github-advanced/`](guides/04-github-advanced/)，38 页，8 章 + 附录 A/B）。从 Git 内部结构（blob / tree / commit）讲起，覆盖分支与合并、reset / revert / rebase / cherry-pick、stash 与 reflog 救火、fetch 与 pull、`--force-with-lease`、GitHub Flow 与 fork + upstream、标签与版本发布、diff / blame / alias、`.gitignore` 与 `.gitattributes`、GitHub Actions 入门。示例环境 Git 2.43（macOS zsh），文末标注 CI 示例使用 `actions/checkout@v7` 与 `actions/setup-python@v7`（截至发布时两个主版本均已核实为当前最新）。
- 分册 README 按仓库统一结构编写，含五条「最容易出事的地方」：rebase 公共分支、`reset --hard` 前不看 `git status`、用 `--force` 强推、`.gitignore` 对已跟踪文件无效、Windows 不做换行归一。

### 变更

- 仓库从「三份教程」扩展为「四份」，顶层 `README.md` 与 [`guides/README.md`](guides/README.md) 的索引表、阅读顺序图、处境对照表同步更新。
- **04 编号排在最后，但阅读顺序在 01 之后**——01~03 已发布且编号不复用，故新增篇目只能取 04。两处索引均已注明「04 是 01 的续篇」。
- `STRUCTURE.md` 的目录树补入 `04-github-advanced/`，命名规则里的示例编号由 `04-docker-basic` 顺延为 `05-docker-basic`。

## 2026-11-10

### 变更

- **删除归档仓库 `syxyhx/cloud-guide`**。内容与 PDF 早已并入本仓库 [`guides/02-server-dsh/`](guides/02-server-dsh/)（PDF 逐字节相同），旧地址不再重定向。
- **02 分册修订重发**：修改 Word 源文件后重新导出 PDF，页数 21 → 24（页脚 1–21，前 3 页为封面与目录）。上一版确认的 19 处问题已全部修进正文，不再依赖勘误文件承载。如果你手上的 PDF 是 10 月版，请重新下载。
- **[`guides/02-server-dsh/errata.md`](guides/02-server-dsh/errata.md) 由「勘误清单」改为「修订记录」**：只记录改了什么，改法已写进 PDF。保留页码换算与验证路径。

### 修正

本次修订涉及的全部条目（详见 errata.md）：

- **会让部署直接失败 7 处**：npm 全局 prefix 指向错误导致 `dsh` 不在 PATH；4.2 未说明要 root；`npm install -g @deepseek-ai/dsh` 不锁版本（latest 要求 Node ≥ 24.9，与教程的 22.19 冲突）；缺 pnpm（`dsh plugin` 硬依赖）；环境变量名 `LLM_API_KEY` 等在 dsh 里不存在且 `/etc/environment` 对 systemd 无效；root 试启动导致 DSH_HOME 属主错误；4.9 的 `HarnessAgent` / `run_task` 不存在。
- **跑不通或方案不可行 5 处**：`dsh plugin` 缺 `--profile`（且必须紧跟 `plugin` 后）；`dsh run` 不是子命令（`run` 会被当作 profile 名）；4.7 缺 `--trusted-host`；1.4 未说明 Caddy 要放行 80 / 443；「公网 IP + 端口直连」物理上无法实现（dsh 拒绝 `0.0.0.0`，公网 IP 是 NAT 映射），已删除该行。
- **会卡住 4 处**：4.5 让读者在自己电脑上访问 `127.0.0.1`（改为 `curl -I` + SSH 隧道）；4.4 方式 A 排在 4.5 启动之前；1.6 的 `adduser` 是交互式（改非交互）；4.10 只给备份不给恢复（补恢复命令与属主处理）。
- **表述与数据 5 处**：4.6 关于 systemd 查找 PATH 的解释；「deepseek-v4-pro 已并入 V4.1-Flash 计费」不成立；附录 A 升级命令缺 `sudo` 且会破坏版本锁定；4.11 排查表残留「临时直连」表述（与 4.7 删除直连方案矛盾），已改写并补两条新增故障行；4.4「方式 B」标题名不副实、附录 B 的 `npx web` 与「3080 暴露公网」两处不准确，一并改正。
- **排版**：4.6 单元文件首行 `Description` 与 `After` 粘连已分行；4.7 标题同步改为「两种可行方式」。
- 顶层 README 与 `guides/README.md` 的 02 页数标注为「24（含 1 页空白）」，状态改为「已发布」。
- 行为准则：删去仓库未启用的 Discussions 和实际不可用的「发邮件」渠道。
- Issue 模板：位置一栏改为以章节号为主，并注明 PDF 页脚页码比阅读器页号小 3 页。
- 01 分册：说明表 5 是截至 2026 年 10 月的作者进度快照，避免与第二章「必须装系统 Git 并进 PATH」被误读为矛盾。


---

## 2026-11-09

### 变更

- **两个仓库合并为本仓库 `beginner-guides`**，原 `github-guide`（3 star）作为合并基线，原 `cloud-guide` 的内容并入。`cloud-guide` 已于 2026-11-10 删除，对应内容见 [`guides/02-server-dsh/`](guides/02-server-dsh/)。
- 目录重整为 `guides/NN-slug/` 结构，两篇已有教程的 PDF 移入各自目录，根目录不再堆文件。
- 重写顶层 `README.md`：改为三篇教程的统一导航，含「不知道怎么选」的处境对照表与阅读顺序。

### 新增

- 新增教程 **03 · 阿里云百炼学生券与 API 密钥获取教程**（13 页，8 章 + 附录）。内容：学生认证、领取 300 元无门槛抵扣金、在百炼「千问小助手」获取 API 密钥与 Base URL、`curl` 验真、费用控制、常见问题。本文档为全新重写版，勘误了旧版若干表述并重新排版。
- 新增 `CONTRIBUTING.md`、`CODE_OF_CONDUCT.md`、`STRUCTURE.md`、`CHANGELOG.md`。
- 新增 `.github/` 下的 Issue 模板（教程勘误 / 内容建议）与 PR 模板。
- 新增 `guides/README.md` 教程总索引，含文件对照表和勘误记录表。

### 修正

- 命名规范：PDF 文件名固定化，索引与分册 README 全部按固定路径引用，避免改名断链。
- 三篇导读按 PDF 原文逐章校正：01 第五章实为命令行进阶而非「建仓库→克隆→改→提交→推送」；删去 PDF 中不存在的「全程约 90 分钟」；学生认证材料更正为学校邮箱 / 学生证照片 / 学信网报告三选一；01 补齐「与另外两篇的关系」一节。
- 顶层 README 删去「GitHub 与阿里云共用实名」的错误说法，明确两套学生认证彼此独立。
- 章节数校正：02 为 5 部分 25 节 + 附录 A/B（原误写 38 节）；03 为 8 章 + 附录。
- 02 分册预算改为按原文数据的 ¥49–199/年 区间；03 分册「读之前」不再要求预先实名（第 2 章从零教注册）。
- 二次复核再校正：01 第三章实为 7 个概念（含 Star），第五章覆盖四条工作区域到撤销回退的完整流程（此前一度只写了两节）；01 的「三种使用姿势」更正为 PDF 原文的 A 只用桌面端 / B 想认真学命令行 / C 手机应急（原文没有「网页」这一条）；02 的 4.7 优先级更正为 Tailscale → Caddy 反代 + HTTPS → 公网直连；03 的领券次数更正为「同一身份证或手机号，一年内限领一次」。
- 顶层 README 删除与 `STRUCTURE.md` 重复的「仓库结构」目录树，改为一行指路：目录结构只保留一个事实源，避免两处不同步。

---

## 2026-10-30（原 cloud-guide）

### 修正

- 3080 端口放行口径统一：1.4 与 4.11 改为只放行组网网段 `100.64.0.0/10`，不再对 `0.0.0.0/0` 开放。

### 新增

- 首版 **服务器选购搭建与 dsh 接入完全手册**（21 页，5 部分 25 节 + 附录 A/B）。

---

## 2026-10-30（原 github-guide）

### 修正

- 全文校对：新增目录页；修正桌面端 Git 与提交身份两处说法。

### 新增

- 首版 **GitHub 新手学生使用指南**（23 页，7 章 + 附录），含学生认证免费领取教育福利一节与附录命令速查表。
