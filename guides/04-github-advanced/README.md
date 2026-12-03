# 04 · GitHub 进阶指南

写给「已经会 add / commit / push，但一遇到冲突、误删、强推就慌」的人：从 Git 的内部结构讲起，把分支、合并、撤销、救火、协作、版本发布、Actions 一次性讲通。

**PDF 文件：** [`GitHub进阶指南.pdf`](GitHub进阶指南.pdf) · 38 页 · 8 章 + 附录 A/B · 内容核对 2026-11

> 本目录下的 PDF 文件名固定为 `GitHub进阶指南.pdf`，与仓库其他位置的引用一一对应，改名会导致链接失效。

---

## 读之前

- **建议先读完 [01 · GitHub 新手学生使用指南](../01-github-beginner/)**。本书默认你已经在用 Git——会提交、会推送，知道工作区和暂存区大概是什么，只是没深想过它们为什么这么设计。
- 需要：一台装好 Git 的电脑（Windows 用 Git Bash 即可）。书中的命令与输出在 macOS zsh（Git 2.43）下实测，Git 命令在 Linux 和 Windows Git Bash 下用法与输出一致，个别依赖系统工具的命令已在文中标注平台差异。
- 不需要：团队协作经验。冲突、rebase、fork 这些概念书里都是从零讲起。
- 第 8 章的 Actions 需要仓库里有一个能跑的测试（Python 为例），其余章节不依赖任何外部服务。

## 章节速览

| 章 | 内容 | 关键结论 |
|:-:|---|---|
| 1 | 看懂 Git 的内部世界：blob / tree / commit 三种对象、分支与 HEAD 的真面目、四个区域三条流水线 | **commit 不可变，分支只是一个可移动的指针**——所以开分支几乎零成本，merge / rebase / reset 本质都是在挪指针 |
| 2 | 分支与合并进阶：fast-forward、`--no-ff`、合并冲突五步解决、rebase | fast-forward 不留合并痕迹，看不出这里开过分叉；`--no-ff` 强制留一个合并提交，历史更诚实 |
| 3 | 撤销的艺术：`reset` 三种模式、`revert`、交互式 rebase、`cherry-pick`、detached HEAD、Vim 逃生 | **已发布的历史用 `revert`，不要用 `reset`**；`reset` 只处理还没推出去的东西 |
| 4 | 救火与保命：`stash`、`reflog`、一张应对 90% 事故的决策树、`stash pop` 冲突 | `reflog` 是最后一道保险——`reset --hard` 丢掉的提交也能在这里找回来 |
| 5 | 远程协作进阶：`fetch` 与 `pull` 的差别、push 被拒（non-fast-forward）、`--force-with-lease`、GitHub Flow、fork + upstream | 强推一律用 `--force-with-lease`，它会在覆盖前检查远程是不是你上次见到的样子 |
| 6 | 标签与版本发布：轻量标签与附注标签、发布流程 | 正式发布用**附注标签**（带人、时间、说明），已发布的标签不要重打 |
| 7 | 排查问题与效率工具：`diff` 三种比法、`blame`、`alias`、`.gitignore` 与 `.gitattributes` | `diff` 的区别只在「比哪两个区域」；`.gitignore` 只对**还没被跟踪**的文件生效 |
| 8 | GitHub Actions 入门实战：一个能直接用的 Python CI、学生账号还能拿 Actions 做什么 | 放一个 `.github/workflows/ci.yml` 就能跑；学生认证后私有仓库每月有 3000 分钟免费额度 |
| 附录 A | 进阶命令速查表 | 按用途归类，可直接抄 |
| 附录 B | FAQ | `switch` 与 `checkout`、改提交信息、SSH 与 HTTPS 怎么选、哈希为什么和书里不一样、大文件怎么处理 |

## 五条最容易出事的地方

1. **rebase 已经 push 出去的公共分支**。你的提交会变成新的哈希，队友手里的旧提交"对不上号"，下次合并会冒出一堆重复提交。只 rebase 还没推出去的本地提交。
2. **`git reset --hard` 之前不看 `git status`**。工作区里未提交的修改会被直接丢掉，且无法通过文件恢复，只能靠 `reflog` 找回提交（未提交的内容找不回来）。
3. **用 `--force` 强推**。如果队友刚 push 了新提交，你会毫不知情地覆盖掉。用 `--force-with-lease`，远程变了它就拒绝。
4. **`.gitignore` 加了但没生效**。它只对还没被跟踪的文件有效；已经 commit 过的文件要先 `git rm --cached` 移出索引，否则规则形同虚设。
5. **Windows 上不做换行符归一**。不配 `.gitattributes`，同一个文件可能因为 CRLF 被整篇标成"已修改"，diff 里全是噪音。配完历史文件还要 `git add --renormalize .` 再提交一次。

## 与另外几篇的关系

- **是 01 的续篇，不是独立入口**。01 讲「怎么把东西交上去」，本篇讲「交上去之后出了事怎么办、多人怎么协作」。没读过 01 直接看本篇，前两章还能跟，第 5 章起会吃力。
- **与 02、03 无关**。云服务器和模型 API 是另外两套东西，账号体系也不通。
- 本书末尾提到配套的《GitHub 新手学生使用指南》2026-10-30 版，即本仓库的 01 分册。

## 勘误

发现错漏或某一步在你的环境走不通，[提 Issue](https://github.com/syxyhx/beginner-guides/issues/new/choose) 选「教程勘误」，注明章节号（如 3.2）。
