# 你的 GitHub Pages 站点

## 三步上线

### 1. 在 GitHub 创建仓库

- 仓库名必须叫 `你的用户名.github.io`（比如你叫 `zhangsan`，仓库名就是 `zhangsan.github.io`）
- 设为 Public
- 不要勾选 "Initialize with README"

### 2. 把这些文件推上去

```bash
cd github-pages-site
git init
git remote add origin https://github.com/你的用户名/你的用户名.github.io.git
git add .
git commit -m "init: HDR blog site with minima theme"
git branch -M main
git push -u origin main
```

### 3. 等 1-2 分钟，访问你的网站

打开浏览器，访问 `https://你的用户名.github.io`

你的第一篇博客已经在线了。

## 文件说明

```
_config.yml                          # 站点配置（主题、标题、描述）
about.md                             # 关于页面
_posts/2026-07-09-hdr-...md          # 第一篇博客（你的HDR文章）
assets/img/                          # 图片目录（放配图用）
README.md                            # 本文件
```

## 之后怎么发新文章

在 `_posts/` 目录下新建文件，文件名格式必须是 `YYYY-MM-DD-标题.md`，开头写：

```markdown
# 文章标题

正文内容...
```

push 到 GitHub，自动更新上线。

## 换主题

编辑 `_config.yml`，把 `theme: minima` 改成其他名字，比如：

- `theme: jekyll-theme-cayman`
- `theme: jekyll-theme-slate`
- `theme: jekyll-theme-architect`

push 后自动切换，不用改其他任何东西。

完整主题列表：https://pages.github.com/themes/

## 注意

- `_config.yml` 里的 `title`、`author`、`description` 改成你自己的
- `about.md` 里的 GitHub 链接和 Email 改成你自己的
- 文章里的图片放到 `assets/img/`，用 `![](../assets/img/xxx.png)` 引用
