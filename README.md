# Codex Proxy RS · JnmHub

[最新正式版](https://github.com/JnmHub/codex-proxy-rs/releases/latest) · [全部发行版本](https://github.com/JnmHub/codex-proxy-rs/releases)

这里提供 JnmHub 维护的二进制发行包和在线更新索引。基于 [Codex Proxy RS](https://github.com/zyycn/codex-proxy-rs)，增加账号导入、质量检测、请求风控与风险审计。许可及修改说明见 [LICENSE](LICENSE) 和 [NOTICE](NOTICE)

## 安装

1. 准备 PostgreSQL 16 或更高版本、独立数据库和可访问的 Redis
2. 下载 `codex-proxy-rs_<版本>_<系统>_<架构>.tar.gz` 和 `checksums.txt`，核对压缩包 SHA-256 后解压。系统选 `linux`、`darwin`（macOS）或 `windows`，架构选 `amd64`（Intel / AMD x64）或 `arm64`（含 Apple 芯片）
3. 首次安装将 `deploy/config.example.yaml` 复制为 `deploy/config.yaml`。填写 `store.database`、`store.redis` 连接信息与密码，设置 `admin.default_password`（至少 12 个字符且不含 `$`）
4. 将 `api.asset_directory` 改为 `../web/dist`，在已有 `host` 下设置 `system_update.deployment_mode: binary`。需要在管理端重启时设置 `system_update.self_restart_enabled: true`，参考下方配置
5. 在解压目录运行 `./codex-proxy-rs`，Windows 使用 `./codex-proxy-rs.exe`。访问 `http://127.0.0.1:8080`，用 `admin@cpr.local` 和设置的密码登录

## 在线更新

更新前先备份数据库和部署文件。JnmHub 发行包默认使用本仓库。已有部署如指定了其他来源，请合并以下配置并重启服务，然后在管理端选择「系统更新 → 检查更新」

```yaml
host:
  system_update:
    deployment_mode: binary
    update_repository: JnmHub/codex-proxy-rs
    self_restart_enabled: true
api:
  asset_directory: '../web/dist'
```

更新器读取 [版本索引](release/version.yaml)，按当前平台下载发行包并核对 SHA-256。只安装同一大版本中符合所选通道的更高版本。源码构建请先手动部署完整发行包
