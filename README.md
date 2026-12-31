# DingSheng Cheng's Homepage

基于 [AcadHomepage](https://github.com/RayeRen/acad-homepage.github.io)（Jekyll 模板）搭建的个人学术主页。

- 线上地址：https://orbitcheng.github.io
- 部署方式：推送到 `main` 分支后由 GitHub Pages 自动构建发布

## 主要文件位置

| 内容 | 文件路径 |
| --- | --- |
| 主页正文（About Me、News、Honors、Education 等） | `_pages/about.md` |
| 顶部导航栏 | `_data/navigation.yml` |
| 站点与个人信息（姓名、头像、简介、邮箱、GitHub） | `_config.yml` |
| 头像与网页图标等图片资源 | `images/` |
| 网页图标、第三方样式等自定义 head 配置 | `_includes/head/custom.html` |
| 下载用简历 PDF | `files/cv.pdf` |

## 本地预览

需要安装 Ruby、Bundler 及 Jekyll 依赖（`bundle install`），然后在仓库根目录运行：

```bash
bash run_server.sh
```

浏览器打开 `http://127.0.0.1:4000`。注意：修改 `_config.yml` 后需要重启本地服务才能生效。

## 更新简历

简历使用 LaTeX 编写（本地 `CV/` 目录已加入 `.gitignore`，不会推送到本仓库）。更新并编译出新 PDF 后，将其复制覆盖到网站的 `files/cv.pdf`：

```bash
cp CV/resume/resume/resume.pdf files/cv.pdf
```

## 提交发布

```bash
git add .
git commit -m "Update homepage content"
git push origin main
```
