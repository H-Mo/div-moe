# div.moe

`div.moe` 是一个由 Nginx 托管的静态网站。网站文件位于 `site/`，推送到 GitHub 的 `main` 分支后会通过 GitHub Actions 自动同步到服务器。

## 本地预览

需要 Python 3：

```bash
python3 -m http.server 8080 --directory site
```

打开 <http://localhost:8080> 预览。

## 目录说明

- `site/`：网站实际发布文件
- `deploy/nginx/div.moe.conf.example`：脱敏后的 Nginx 配置示例
- `.github/workflows/deploy.yml`：GitHub Actions 部署流程
- `back/`：本地备份目录，不提交到 Git

## 发布

提交并推送到 `main`：

```bash
git add site README.md deploy .github .gitignore
git commit -m "Update website"
git push origin main
```

工作流会将 `site/` 同步到服务器上的 `DEPLOY_PATH`，然后检查并重新加载 Nginx。服务器只保留一个网站目录；需要回滚时，在 GitHub 上通过 `git revert` 创建回滚提交并再次推送即可。

## GitHub Actions 配置

在仓库的 **Settings > Secrets and variables > Actions** 中添加以下 Secrets：

- `DEPLOY_HOST`：服务器域名或 IP
- `DEPLOY_PORT`：SSH 端口，例如 `22`
- `DEPLOY_USER`：部署用户
- `DEPLOY_SSH_KEY`：部署用户的 SSH 私钥
- `DEPLOY_PATH`：服务器网站目录，例如 `/var/www/div.moe`

部署用户需要具备写入 `DEPLOY_PATH` 的权限，并能够执行 `sudo nginx -t` 和 `sudo systemctl reload nginx`。如果服务器不允许该用户使用无密码 sudo，应按服务器安全策略配置受限 sudo 权限，或调整工作流中的远程命令。

首次部署前，将 `deploy/nginx/div.moe.conf.example` 复制为服务器上的 Nginx 配置，按实际证书路径和服务器目录调整，然后执行：

```bash
sudo nginx -t
sudo systemctl reload nginx
```

SSL 证书、私钥、Nginx 日志和服务器配置不提交到此仓库。
