# sherryby777.github.io

Hexo 8 静态站点 · GitHub Actions 自动构建 · GitHub Pages 托管

- 站点地址：<https://sherryby777.github.io>
- 本地路径：`E:\workbuddy\2026-12-01-11-52-53\blog`
- 本机已验证：Node 22.22.2 / npm 10.9.7 / Git 2.55，`npx hexo generate` 构建通过

---

## 已经做好的部分

| 项 | 说明 |
| --- | --- |
| 生成器 | Hexo 8（官方 starter），主题 landscape（npm 包，无需手动下载主题） |
| 自动部署 | `.github/workflows/pages.yml`：push 到 `main` → `npm ci` → `hexo generate` → 发布 Pages |
| 页面 | 首页、归档、分类、标签、RSS、`/projects/` 项目索引、`/about/` 关于我 |
| 菜单 | 首页 / 项目 / 关于 / 归档，右上角 GitHub 图标 |
| 首篇文章 | `source/_posts/airline-customer-segmentation.md`（7 段骨架，标了「待填」） |
| 写作模板 | `写作模板.md`（查阅用）；`scaffolds/post.md`（新建文章时自动套用） |
| 操作手册 | `操作手册.md`：改内容 / 加项目 / 编辑发布的逐步说明 |
| git | 已 `git init` 并完成首次提交 |

> 骨架里的「**待填**」和示范句子**不是你的真实结论**，发布前必须换成自己跑出来的数据和结论并删掉提示块。课程项目要注明「基于教材公开数据集」，不要写成企业实战。

---

## 本地预览

```bash
cd "E:/workbuddy/2026-12-01-11-52-53/blog"
npm run server
```

浏览器打开 <http://localhost:4000>，`Ctrl + C` 停止。

只看构建结果不启服务：`npm run build`。清理缓存：`npm run clean`。

---

## 第一次上线（4 步）

### 1. 建仓库

登录 GitHub → **New repository**：

- Repository name **必须精确填写**：`sherryby777.github.io`（少一个字符就不是个人站点）
- 选 **Public**
- **不要**勾选 Add a README / .gitignore / license（本地已有文件，勾了会冲突）

### 2. 改 Pages 的部署来源（最容易漏）

仓库 → **Settings** → **Pages** → `Build and deployment` → **Source 选 `GitHub Actions`**。

默认的 `Deploy from a branch` 不适配本工作流，会一直不出站。

### 3. 推送

```bash
cd "E:/workbuddy/2026-12-01-11-52-53/blog"
git remote add origin https://github.com/sherryby777/sherryby777.github.io.git
git branch -M main
git push -u origin main
```

### 4. 验收

仓库 **Actions** 标签页看工作流跑绿（约 1–2 分钟），然后打开 <https://sherryby777.github.io>。

---

## 以后写文章

**完整操作步骤见 [`操作手册.md`](操作手册.md)**：改现有内容 / 增加一个完整新项目 / 用什么编辑 / 图片怎么放 / 出错怎么办，都在里面。

最常用的一条链（命令里用英文短名，中文标题在 `title:` 里改）：

```bash
cd "E:/workbuddy/2026-12-01-11-52-53/blog"
npx hexo new post "sql-window-functions"   # 自动生成带 7 段模板的新文章
# 编辑 source/_posts/sql-window-functions.md；做完项目再去 source/projects/index.md 加一行
npm run server                             # 本地预览 http://localhost:4000
git add .
git commit -m "post: 文章标题"
git push                                   # push 完自动构建发布，不用手动 generate / deploy
```

`scaffolds/post.md` 是新建文章的模板，`hexo new post` 会自动套用；想改模板改它一个文件即可。

---

## 关键文件

| 文件 | 作用 | 改它时注意 |
| --- | --- | --- |
| `_config.yml` | 站点标题、作者、语言、`url` | `url` 保持 `https://sherryby777.github.io`，不要带仓库名 / 末尾斜杠 / 改成 http |
| `_config.landscape.yml` | 菜单、侧栏、副标题、GitHub 链接 | 菜单路径要和 `source/` 下的目录名一致 |
| `.github/workflows/pages.yml` | 自动构建发布 | 分支名是 `main`，改名要同步这里 |
| `source/_posts/` | 所有文章 | 文件名建议用英文，中文文件名会产生 URL 编码 |
| `source/about/index.md` | 关于我 | 姓名、邮箱、简历链接待填 |
| `source/projects/index.md` | 项目索引 | 每做完一个项目补一行结论和链接 |
| `写作模板.md` | 7 段文章模板 | 复制用，不发布 |
| `.gitignore` | 排除 `node_modules/`、`public/`、`db.json` | 不要删 |

---

## 不要做的事

- 不要 `git add node_modules/` 或 `public/`（`.gitignore` 已排除，别用 `git add -f`）
- 不要用 `hexo deploy`：本站由 Actions 发布，`_config.yml` 里 `deploy.type` 故意留空
- 不要改 `url`（改错会导致 CSS / JS 全部 404，页面只剩裸 HTML）
- 不要直接发布带「待填」的骨架文章
- 不要把课程作业写成企业实战、把模拟数据写成真实数据

---

## 故障排查

| 现象 | 原因 / 处理 |
| --- | --- |
| Actions 红叉，`npm ci` 报错 | `package-lock.json` 没提交；确认 `git add package-lock.json` 后重推 |
| 页面能开但没样式 | `_config.yml` 的 `url` 写错，改回 `https://sherryby777.github.io` |
| 打开是 404 | Settings → Pages → Source 没选 `GitHub Actions` |
| 菜单「项目 / 关于」404 | `source/projects/index.md`、`source/about/index.md` 没提交 |
| Actions 一直不触发 | 推送的分支不是 `main`，或工作流文件不在 `.github/workflows/` |
| 本地预览是旧内容 | 先 `npm run clean` 再 `npm run server` |

---

## 换电脑 / 重新部署（完整命令）

```bash
git clone https://github.com/sherryby777/sherryby777.github.io.git
cd sherryby777.github.io
npm ci
npm run server
```

---

## 待你确认的信息

- 站点 `title`、About 里的姓名与联系方式我用了中性占位（`sherryby777` / `数据分析学习笔记与作品集`），按自己喜好改。
- 首次 git 提交用了局部配置 `user.name = sherryby777`、`user.email = sherryby777@users.noreply.github.com`（GitHub 标准 noreply 格式）。换成你常用邮箱：

```bash
git config user.name "你的名字"
git config user.email "你的邮箱"
```
