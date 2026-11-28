# 才华恒毅的 blog

> 网络工程 · 课程设计 · 一点折腾记录

📖 在线访问：**https://codeshy-1119.github.io**

一个用 [Pelican](https://getpelican.com/) 生成、托管在 GitHub Pages 上的静态博客。内容主要是网络方向的学习笔记与实验记录：交换与路由、高可用、BGP、VPN，以及若干课程设计和 AI 小项目。

---

## 技术栈

| 组件 | 说明 |
|---|---|
| 生成器 | Pelican 4.11 + Python 3.10 |
| 内容 | Markdown（front matter 用 Pelican 原生元数据） |
| 主题 | [flex](https://github.com/alexandrevicenzi/Flex) 深度定制（首页卡片抽屉、固定标题栏、关于页证书墙） |
| 搜索 | 自建：`generate_search.py` 扫描文章生成 `search.json`，首页原生 JS 检索，无需后端 |
| 部署 | 本地构建 → 推送到本仓库 → GitHub Pages 自动发布 |

## 仓库说明

**本仓库存放的是构建产物（`output` 目录的内容），不是源码。** 源码（Markdown、模板、脚本）保存在本地 `my-blog` 目录中，因此：

- 不要在网页上直接改这里的 HTML / JSON，下次部署会被覆盖；
- 想改文章、样式或搜索逻辑，请改本地源码后重新构建并推送。

## 目录结构

```
.
├── index.html              # 首页（标题栏 + 搜索框 + 文章抽屉）
├── archives.html           # 归档
├── categories.html         # 分类
├── tags.html               # 标签
├── author/                 # 关于页（含证书墙）
├── search.json             # 搜索索引（脚本生成，勿手改）
├── <slug>/index.html       # 每篇文章，URL 形如 /<slug>/
├── posts/<slug>/           # 文章图片等静态资源（封面.png 等）
├── images/                 # 站点公共图片与视频
├── certificates/           # 证书文件（PDF / 图片）
└── theme/                  # 主题静态资源（CSS、JS、字体）
```

## 文章

| 日期 | 分类 | 标题 |
|---|---|---|
| 2026-11-28 | 网络技术 | [企业网综合实验：MSTP + VRRP、多区域 OSPF、跨 AS BGP 与 GRE over IPsec 主备隧道](https://codeshy-1119.github.io/enterprise-vpn-bgp-lab/) |
| 2026-08-01 | 网络技术 | [网络培训笔记：从交换到高可用的全栈知识体系](https://codeshy-1119.github.io/network-training-notes/) |
| 2026-07-15 | 网络自动化 | [网络自动化实战：用 Python + ENSP 搭建企业级网络运维系统](https://codeshy-1119.github.io/network-automation/) |
| 2026-06-25 | 数据库 | [物资管理信息系统 —— 数据库课程设计完整报告](https://codeshy-1119.github.io/database-design/) |
| 2026-06-23 | 网络技术 | [网络综合设计与仿真实现](https://codeshy-1119.github.io/network-design/) |
| 2026-02-14 | 人工智能 | [译言译行 —— 聋哑人第一人称 AI 手语翻译眼镜](https://codeshy-1119.github.io/sign-language-glasses/) |

## 本地构建与部署

源码目录结构（位于本地）：

```
my-blog/
├── content/
│   ├── posts/<slug>/index.md   # 文章正体 + front matter
│   ├── images/                 # 公共图片
│   └── certificates/           # 证书
├── themes/flex/                # 定制主题
├── pelicanconf.py              # 站点配置（URL 规则、导航、证书列表）
├── generate_search.py          # 生成搜索索引
├── deploy.bat                  # 一键：构建 → 生成索引 → 提交推送
└── venv/                       # 虚拟环境
```

构建与部署，Windows 下直接双击根目录的 `一键推送.bat`，等价于：

```bash
# 1. 生成静态站点
venv/Scripts/python.exe -m pelican content -o output -s pelicanconf.py

# 2. 生成搜索索引（必须在上一步之后执行）
venv/Scripts/python.exe generate_search.py

# 3. 推送到 GitHub Pages
cd output
git add .
git commit -m "post: 新文章"
git push origin main
```

> `output/` 本身是一个独立的 Git 仓库（即本仓库），`content/`、`themes/` 不参与提交。
> 本地预览可以 `pelican --listen`，改完 Markdown 刷新即可。

## 新增一篇文章

在 `content/posts/` 下新建目录，目录名即 URL 的 slug，放入 `index.md`：

```markdown
Title: 文章标题
Date: 2026-11-28 20:00
Category: 网络技术
Tags: 网络, 路由, 实验
Summary: 一两句话摘要，会显示在首页卡片和搜索结果里。
Slug: my-new-post
Image: /posts/my-new-post/封面.png

# 正文标题

正文……
```

图片放在同目录下，正文用 `/posts/my-new-post/xxx.png` 引用；封面图命名 `封面.png`，与 `Image:` 字段一致。

## 搜索索引

`generate_search.py` 递归扫描 `content/posts/**/index.md`，抽取以下字段写入 `output/search.json`：

| 字段 | 来源 | 用途 |
|---|---|---|
| `title` | front matter `Title` | 匹配 + 结果标题 |
| `url` | front matter `Slug`（缺省用目录名） | 结果跳转 |
| `summary` | front matter `Summary`（缺省取正文首段） | 匹配 + 结果摘要 |
| `tags` | front matter `Tags` | 匹配（只写在标签里的关键词也能搜到） |
| `keywords` | 正文各级 `#` 标题 | 匹配（控制索引体积，不索引全文） |
| `image` | front matter `Image` | 预留封面 |

新增或修改文章后**必须重跑该脚本**，否则首页搜不到新内容；索引只覆盖标题、摘要、标签和小标题，正文全文不参与检索。

## 许可

文章内容采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh) 许可，转载请注明出处。
站点基于 Pelican 与 Flex 主题构建，二者遵循各自的开源许可。

---

<p align="right">Made with ☕ and a lot of <code>show ip route</code></p>
