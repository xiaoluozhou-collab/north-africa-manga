# 周先生的北非奇妙冒险 · 全八章漫画阅读站

在线阅读全部 8 章（119 页，含 16 页「印记见闻录 · 历史风土 × 地道美食」），并支持一键下载各章原始 PDF。

## 在线地址
- 站点：https://xiaoluozhou-collab.github.io/north-africa-manga/
- 仓库：https://github.com/xiaoluozhou-collab/north-africa-manga

## 目录结构
- `index.html`：网站主入口（无框画报风首页 + 在线阅读器 + 印记见闻录图鉴）
- `hero.jpg`：首页主视觉大图
- `pages/`：全部 8 章 119 页高清阅读图
- `pdfs/`：8 份完整章节原始 PDF（单个约 8.4–10.9 MB）
- `.nojekyll`：告知 GitHub Pages 直接发布静态文件

## 部署到 GitHub Pages
1. 在 GitHub 新建一个 **Public** 仓库（例如 `north-africa-manga`）。
2. 解压本文件夹后，在本目录打开终端执行：
   ```bash
   git init
   git add .
   git commit -m "Deploy North Africa manga site"
   git branch -M main
   git remote add origin https://github.com/<你的用户名>/<仓库名>.git
   git push -u origin main
   ```
3. 打开仓库 **Settings → Pages**，在 **Build and deployment** 下选择：
   - Source: **Deploy from a branch**
   - Branch: **main** / **/(root)**，点击 **Save**。
4. 等待约 1 分钟，即可通过 `https://<你的用户名>.github.io/<仓库名>/` 在线观看并下载 PDF。
