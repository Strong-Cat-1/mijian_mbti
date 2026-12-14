# MBTI 十六人格 · 深度测试

一个纯静态页面项目：主页面为 `mijian_mbti.html`，所需图片均放在同一目录下，通过相对路径引用。

## 项目结构

- `mijian_mbti.html` — 页面入口
- `logo.png` — 站点 Logo
- `q_*.png` — 题目 / 人格展示图片
- `k_*.png` — 人格卡片图片
- `.gitignore` — 忽略系统及临时文件

## 本地预览

直接用浏览器打开 `mijian_mbti.html` 即可。

## 推送到 GitHub

1. 在 GitHub 新建空仓库（不要勾选初始化 README）。
2. 在项目目录执行：

   ```bash
   git remote add origin <你的仓库地址>
   git push -u origin main
   ```

3. 如需开启 GitHub Pages：Settings → Pages → Source 选择 `main` 分支。
   访问地址格式为 `https://<用户名>.github.io/<仓库名>/mijian_mbti.html`。
   若把 HTML 重命名为 `index.html`，则可直接访问 `https://<用户名>.github.io/<仓库名>/`。

## 说明

本仓库未包含任何依赖或构建步骤，适合作为静态站点直接托管。
