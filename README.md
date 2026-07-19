# Shuangle Li · Homepage

流体波浪首屏 + vcard 风格单页内容（教育 / 实习 / 项目 / 论文 / 获奖）。

## 预览
```powershell
cd C:\Users\admin\Desktop\my-homepage
python -m http.server 8080
# 浏览器打开 http://localhost:8080
```
直接双击 `index.html` 用 `file://` 打开也可，但建议用上面的本地服务器。

## 文件结构
```
my-homepage/
├─ index.html              所有页面结构（在这里改文字）
├─ me.jpg                  你的头像照片（首屏 + 侧边栏都用它）
├─ assets/
│  ├─ css/style.css        主题色、字体、布局（在这里改配色）
│  ├─ js/script.js         WebGL 流体动画 + 页面切换 + 交互
│  ├─ images/              favicon、项目图等占位资源
│  └─ videos/              放项目演示视频（demo.mp4）
```

---

# 在哪里改文字？

## 一、首屏渲染页（流体动画那一页）—— `index.html` 的 `<!-- 首屏 INTRO -->` 段

| 内容 | 在 index.html 里找 | 改成什么 |
|---|---|---|
| 浏览器标签标题 | `<title>...</title>` | 你的名字 |
| 头像照片 | `<img src="./me.jpg">`（首屏 `.intro-avatar` 里） | 换成你的照片路径 |
| 大名字 | `<h1 class="intro-name">` | 你的名字 |
| 名字下小字 | `<p class="intro-tagline">` | 身份/方向 |
| 按钮文字 | `<span>PRESS START</span>` | 可改成「进入」等 |
| 按钮下提示 | `<p class="intro-hint">` | 进入提示 |

## 二、点进去之后的内容页 —— `index.html` 的 `<!-- 内容区 CONTENT -->` 段

### 1) 左侧栏（头像/姓名/联系方式）—— `<!-- 侧边栏 -->`
- 头像：`.avatar-box` 里的 `<img src="./me.jpg">`
- 姓名：`<h1 class="name">`
- 头衔：`<p class="title">`
- 联系方式（邮件/电话/生日/地址）：`<ul class="contacts-list">` 下每个 `<li class="contact-item">`
- 社交链接：`<ul class="social-list">` 下每个 `.social-item` 的 `href`

### 2) 顶部 Tab 导航 —— `<nav class="navbar">`
- 每个按钮的文字要与对应 `<article>` 的 `data-page` 值对应（见下）。

### 3) 各内容板块（每块是一个 `<article data-page="xxx">`）

| 板块 | data-page | 在 index.html 找 | 怎么改 |
|---|---|---|---|
| 关于 About | `about` | `<article class="about" data-page="about">` | `.about-text` 段落；`.service-list` 下的技能卡片 |
| 教育 Education | `education` | `data-page="education"` | `.timeline-list` 下每个 `.timeline-item`：`<h4>` 学校/学位、`<span>` 时间、`<p>` 说明 |
| 实习 Internship | `internship` | `data-page="internship"` | 同上结构（学校换成公司/岗位） |
| 项目 Projects | `projects` | `data-page="projects"` | 见下方「项目里加视频/图片」 |
| 论文 Publications | `publications` | `data-page="publications"` | 同 timeline 结构，`<a>` 可加 Paper/Code 链接 |
| 获奖 Awards | `awards` | `data-page="awards"` | 同 timeline 结构 |
| 联系 Contact | `contact` | `data-page="contact"` | 表单占位符文字 |

> 每条经历都是一个 `<li class="timeline-item">`：复制粘贴即可增删条目。

### 4) 项目板块怎么加视频/图片
在 `data-page="projects"` 的 `<ul class="project-list">` 下：

- **加视频（本地 mp4）**：把视频放到 `assets/videos/`，用
  ```html
  <div class="project-video">
    <video controls poster="./assets/images/project-poster.svg">
      <source src="./assets/videos/你的视频.mp4" type="video/mp4">
    </video>
  </div>
  ```
- **加 YouTube/B 站嵌入**：用 `<iframe>`（替换 src 为分享嵌入链接）
  ```html
  <div class="project-video"><iframe src="https://www.youtube.com/embed/XXXX" ...></iframe></div>
  ```
- **加图片/动图**：
  ```html
  <a href="#" class="project-card-link">
    <figure class="project-img"><img src="./assets/images/xxx.png"></figure>
    <h3 class="project-title">项目名</h3>
    <p class="project-category">分类</p>
  </a>
  ```
- 筛选标签（All/Web/AI）：`.filter-list` 下按钮文字 + 项目 `data-category` 对应。

---

# 在哪里改配色？—— `assets/css/style.css` 顶部 `:root`

```css
:root {
  --bg: hsl(42, 45%, 96%);        /* 米白背景，想更白调到 hsl(0,0%,100%)，更暖调高饱和度 */
  --surface: ...;                  /* 卡片底 */
  --accent-1: hsl(190, 95%, 45%);  /* 青色强调 */
  --accent-2: hsl(265, 85%, 60%);  /* 紫色强调 */
  --accent-grad: linear-gradient(135deg, var(--accent-1), var(--accent-2));
}
```
改 `--accent-1` / `--accent-2` 的 HSL 即可换主题色（如粉紫 `hsl(320,80%,60%)`、蓝绿 `hsl(160,70%,45%)`）。

流体首屏背景色在 `assets/js/script.js` 的 `config.BACK_COLOR`（当前 `{r:249,g:247,b:240}` 米白），改它要和 `--bg` 保持一致才无缝。

---

# 头像照片
- 现用 `./me.jpg`（项目根目录，194KB JPEG）。
- 换图：直接替换 `me.jpg`，或在 `index.html` 把两处 `src="./me.jpg"` 改成新路径。
- 首屏头像为圆形，侧边栏为方形，会自动裁剪（`object-fit: cover`），建议用接近 1:1 的正方形照片。

---

# 部署到 GitHub Pages
```powershell
cd C:\Users\admin\Desktop\my-homepage
git init
git add -A
git commit -m "init homepage"
git remote add origin https://github.com/你的用户名/你的用户名.github.io.git
git push -u origin main
```
然后仓库 Settings → Pages → Source 选 `main` 分支，几分钟后访问 `https://你的用户名.github.io`。

> 注意：`me.jpg` 在根目录，部署后路径 `https://你的用户名.github.io/me.jpg`，无需改动。

## 已知说明
- 流体动画需 WebGL（现代浏览器均支持）。
- 首屏鼠标移动会产生彩色光点；点击「PRESS START」/回车/滚轮进入内容页，进入后流体自动停止以省性能。
