# 目录结构说明

本文件规定本仓库的目录布局、命名规则与新增教程的落地方式。改结构前请先读这一份。

## 全貌

```
beginner-guides/
├── README.md                     仓库门面：四份教程总览、阅读顺序、阅读约定
├── LICENSE                       MIT 许可证
├── CONTRIBUTING.md               贡献指南：提什么、怎么提、审核标准
├── CODE_OF_CONDUCT.md            行为准则
├── CHANGELOG.md                  更新记录（按日期倒序）
├── STRUCTURE.md                  本文件
├── .gitattributes                行尾规范化 + 二进制文件声明
├── .gitignore                    忽略项
├── .editorconfig                 编辑器统一配置
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── content-error.yml     教程勘误表单
│   │   ├── content-suggestion.yml 内容建议表单
│   │   └── config.yml            Issue 入口配置
│   └── PULL_REQUEST_TEMPLATE.md  PR 模板
└── guides/
    ├── README.md                 教程总索引：四篇的页数、章节数、文件对照、勘误记录
    ├── 01-github-beginner/
    │   ├── README.md             分册导读：章节速览、读前准备、易踩的坑
    │   └── GitHub新手学生使用指南.pdf
    ├── 02-server-dsh/
    │   ├── README.md
    │   ├── errata.md             修订记录（2026-11-10 版改了什么）
    │   └── 服务器选购搭建与dsh接入完全手册.pdf
    ├── 03-bailian-api/
    │   ├── README.md
    │   └── 阿里云百炼学生券与API密钥获取教程.pdf
    └── 04-github-advanced/
        ├── README.md
        └── GitHub进阶指南.pdf
```

## 三条分层原则

| 层级 | 放什么 | 不放什么 |
|---|---|---|
| 仓库根 | 面向「整个仓库」的东西：许可证、贡献指南、行为准则、更新记录、结构说明 | 任何单篇教程的内容 |
| `guides/` | 只放索引（`README.md`）和教程目录 | 教程正文文件、图片素材 |
| `guides/NN-slug/` | **一篇教程的全部资产**：PDF 主文件、分册 README、后续的配图与勘误 | 其他教程的东西 |

这样分层的好处：加一篇新教程 = 新增一个目录 + 在两张索引表各加一行，不碰任何已有文件。

## 命名规则

### 教程目录

```
guides/NN-slug/
```

- `NN`：两位数字，从 `01` 起，**按阅读顺序递增**。编号一经分配不再复用——某篇教程删除后它的编号空着，不要用后面的编号回填。
- `slug`：小写英文 + 连字符，2~4 个词，能看出主题。例：`01-github-beginner`、`05-docker-basic`。
- 不用中文目录名——URL 会变成一长串百分号编码，不好分享。

### PDF 主文件

- **每个教程目录下只有一个 PDF 主文件**，直接放在目录里，不建 `pdf/` 之类的子目录。
- 文件名用中文全称，与教程标题一致；不加版本号、不加日期（版本信息交给 `CHANGELOG.md` 和 git 历史）。允许标题与文件名有极小的出入（例如封面多一个限定词），但以文件名作为唯一标识，所有引用一律用文件名。
- **文件名一旦发布就不再改**——顶层 `README.md`、`guides/README.md`、分册 `README.md` 三处都在引用它，改名会断链。

### 分册 README

固定结构，顺序不要乱：

1. 一句话定位（这篇写给谁、解决什么）
2. **PDF 文件行**：文件名 + 页数 + 章节数 + 内容核对月份
3. 放置位置说明（提醒文件名固定）
4. 读之前（需要什么、不需要什么；原文给出了耗时再写，没有依据就不要自己估）
5. 章节速览表（章 / 内容 / 关键结论）
6. 「容易踩的坑」3~5 条
7. 与另外几篇的关系
8. 勘误入口

## 新增一篇教程

1. 建目录 `guides/NN-slug/`。
2. 放 PDF，放 `README.md`（照上面 8 段结构写）。
3. 在 `guides/README.md` 的「教程总索引」表和「文件对照」表各加一行。
4. 在顶层 `README.md` 的「四份教程」表加一行，并检查「不知道从哪篇开始」和「仓库结构」两处是否需要更新。
5. 在 `CHANGELOG.md` 顶部加一条记录。
6. 提 PR。

## 后续可能出现的目录

这些位置现在没有，将来需要时按这个约定建，不要临时起名字：

| 路径 | 用途 |
|---|---|
| `guides/NN-slug/assets/` | 该篇教程的配图、示例文件、可下载的配置模板 |
| `guides/NN-slug/errata.md` | 该篇的独立勘误文件——**已启用**，见 `guides/02-server-dsh/errata.md` |
| `examples/` | 跨教程共用的示例代码（如多篇都用到的 `docker-compose.yml`） |

## 不放进仓库的东西

- 真实密钥、真实服务器 IP、真实个人信息（含截图里的）。
- 单文件超过 50 MB 的资产——GitHub 单文件硬上限 100 MB，接近上限时仓库会变得难以克隆。
- Office 临时文件 `~$*`（已在 `.gitignore` 里）。
