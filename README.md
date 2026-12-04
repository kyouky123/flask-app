# Flask CI/CD 示例

一个可直接上传到 GitHub 的 Flask 项目，包含首页、健康检查、3 个单元测试、Dockerfile 和 GitHub Actions 流水线。

## 上传到 GitHub

1. 打开 GitHub 仓库的 Code → Add file → Upload files。
2. 在 Windows 文件资源管理器打开 `E:\虚拟化与云计算\flask-app`。
3. 将这个目录里面的全部文件和文件夹拖入上传区，不要拖外层 flask-app 文件夹。
4. 确认上传列表有 app.py、Dockerfile、requirements.txt、requirements-dev.txt、tests/test_app.py，以及 .github/workflows/ci-cd.yml。
5. 如仓库已有 README.md、.gitignore，本次同路径文件会更新它们。
6. 点击 Commit changes，提交到 main。
7. 如果浏览器没有上传 .github 文件夹，使用 Add file → Create new file，在文件名栏填写 `.github/workflows/ci-cd.yml`，复制本地同名文件的全部内容并提交。

首次上传只自动安装依赖和运行测试；未配置 ENABLE_DEPLOY=true 时，推送镜像和部署任务显示 Skipped（跳过），这是预期行为。

## 本地运行（可选）

在项目目录打开 PowerShell：

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt -r requirements-dev.txt
.\.venv\Scripts\python.exe -m pytest tests/ -v
.\.venv\Scripts\python.exe app.py
```

访问 http://127.0.0.1:5000 ，健康检查地址为 http://127.0.0.1:5000/health 。

## 启用完整自动部署

先在 Docker Hub 创建 flask-app 仓库，并生成具有 Read & Write 权限的 Personal Access Token。

在 GitHub **仓库 Settings → Secrets and variables → Actions → Secrets → New repository secret** 逐项添加：

| 名称 | 内容 |
| --- | --- |
| DOCKERHUB_USERNAME | Docker Hub 用户名 |
| DOCKERHUB_TOKEN | Docker Hub 的 Read & Write Token |
| SERVER_HOST | 服务器公网 IP 或域名，不带 http:// |
| SERVER_USER | SSH 部署用户名 |
| SERVER_PORT | SSH 端口，通常为 22 |
| SERVER_SSH_KEY | 无口令的部署专用 SSH 私钥全文，公钥需安装在服务器部署用户的 authorized_keys |
| SERVER_HOST_FINGERPRINT | 从可信服务器控制台获取的主机 SHA256 指纹 |

同一页面切换到 **Variables → New repository variable**，添加：

| 名称 | 内容 |
| --- | --- |
| DOCKERHUB_REPOSITORY | flask-app（仅仓库名） |
| ENABLE_DEPLOY | 服务器准备完成后填写 true，启用镜像推送和部署 |

Ubuntu 服务器需安装 Docker。以下将 deploy 替换为实际已有的部署用户名：

```bash
sudo apt-get update
sudo apt-get install -y docker.io
sudo systemctl enable --now docker
sudo usermod -aG docker deploy
```

重新登录部署用户后执行 `docker ps`，确认有权限。docker 用户组具有接近 root 的权限，应使用专用部署账号。

服务器公钥指纹可从可信控制台运行以下命令获取，复制 SHA256: 开头的字段：

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub -E sha256
```

私有 Docker Hub 仓库还需以部署用户执行 `docker login --username 你的DockerHub用户名`，输入专用 Read Token。

服务器需允许 GitHub Actions 连接 SSH 端口，并对外开放 TCP 80；80 端口需空闲。此示例默认服务器为 x86_64，ARM 服务器需要调整 workflow 的 platforms。此演示应用无需 .env 文件或数据库。

配置完成后，Actions → Flask CI/CD → Run workflow → 选择 main → Run workflow。以后 push 到 main 会自动测试、构建、推送和部署。成功后访问 http://服务器公网IP 。

镜像以 commit SHA 标记。部署会短暂停机，启动失败会报告错误，但此简化示例不会自动恢复旧容器。请勿上传私钥、Token、.env、.venv 或缓存文件。
