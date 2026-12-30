# 从铅与火，到光与电

一个关于印刷技术演进的单页静态网站。所有图片、样式和脚本均已内嵌，无需安装依赖，也无需执行构建命令。

## 文件说明

- `index.html`：完整网站，GitHub Pages 的入口文件。
- `.nojekyll`：让 GitHub Pages 按静态文件直接发布，不进行 Jekyll 处理。
- `README.md`：本说明。

## 通过 GitHub 网页端发布

1. 先解压部署包。不要只上传 ZIP 文件，GitHub Pages 不会自动解压并运行它。
2. 登录 GitHub，点击右上角 `+`，选择 **New repository**。
3. 输入仓库名，例如 `printing-history`，可见性选择 **Public**，然后创建仓库。
4. 打开仓库，选择 **Add file → Upload files**。
5. 将解压后的 `index.html`、`.nojekyll` 和 `README.md` 上传到仓库根目录，并提交更改。
6. 打开仓库的 **Settings → Pages**。
7. 在 **Build and deployment** 中：
   - **Source** 选择 **Deploy from a branch**。
   - **Branch** 选择 `main`。
   - 文件夹选择 `/(root)`。
   - 点击 **Save**。
8. 等待部署完成，刷新 Pages 页面，点击 **Visit site**。

项目仓库的公开网址通常为：

```text
https://你的GitHub用户名.github.io/仓库名/
```

例如用户名为 `octocat`、仓库名为 `printing-history`：

```text
https://octocat.github.io/printing-history/
```

如果创建仓库时直接使用 `你的GitHub用户名.github.io` 作为仓库名，则网址为：

```text
https://你的GitHub用户名.github.io/
```

部署可能需要几分钟。若超过十分钟仍未更新，请检查仓库 Pages 的发布分支和文件夹是否为 `main` 与 `/(root)`，并确认 `index.html` 位于仓库根目录。

## 官方文档

- GitHub Pages 快速入门：https://docs.github.com/en/pages/quickstart
- 配置发布来源：https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- 上传文件到仓库：https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository
