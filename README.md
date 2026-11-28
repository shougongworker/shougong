# 手工活咨询

静态网站源码，使用 GitHub Pages 发布。

- 网站地址：https://shougongworker.github.io/shougong/
- 首次部署：在仓库 Settings → Pages 中将 Source 设为 GitHub Actions 并保存，再推送一次到 `main` 触发构建。
- 后续更新：推送到 `main` 分支后，由 `.github/workflows/static.yml` 自动部署。
- 页面底部的累计访问量由不蒜子统计；计数依赖访问者浏览器加载其统计脚本。
