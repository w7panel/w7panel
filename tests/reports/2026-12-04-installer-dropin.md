# 2026-12-04 安装器 Docker 回归

## 环境与目标

- 独立特权 systemd 容器：`w7panel-installer-dropin-20261204`，镜像 `ghcr.registry.cdn.w7.cc/w7panel/sysbox-deploy-k3s:v0.7.1-32`；容器与宿主的挂载命名空间不同，未使用宿主网络。
- K3s：`v1.37.3+k3s1`；安装命令设置 `LOCAL_MOCK=true`、`K3S_SNAPSHOTTER=fuse-overlayfs`。`LOCAL_MOCK` 仅是安装命令环境，未验证 Helm 面板 Pod 使用该模式。
- 使用容器内可信 mkcert HTTPS 发布当前 `installer/`。脚本、manifest 和 Chart 从 HTTPS 下载后与仓库资产哈希一致。安装脚本 SHA-256：`68f59ccbbd4938dfbd52c932d166f2944ec45df0047e2b4af264b63837ca8911`。
- 本轮验证移除 `k3s.service.d/override.conf` 后的安装；未修改运行中宿主 K3s。

## 第一轮：旧 registry 配置

- 容器内首次安装使用旧 `registries.yaml`，SHA-256 为 `9de4acb04a42b998e62eedf2a1beb5bdfec8eff00921e4704ed0ca92c7c45a33`。
- 安装脚本等待面板 600 秒后退出 `1`。Cilium 和 cert-manager webhook 镜像拉取较慢；webhook 尚无可用端点时，面板 Helm 安装及升级 Job 曾因 cert-manager webhook 调用失败而重试。
- 退出时节点已 `Ready`，Cilium 和 cert-manager webhook 最终均已运行，但面板 Job 未完成、面板 HTTP 未就绪。未生成 `/etc/systemd/system/k3s.service.d/override.conf`，K3s `NRestarts=0`。
- 日志与集群证据保存在 `/tmp/w7panel-dropin-20261204/round1/`。随后在本轮专用容器内执行官方 `k3s-uninstall.sh`，确认 K3s 二进制和数据目录均已移除。

## 第二轮：更新后的 registry 配置

- 从全新工作目录重新下载安装脚本及资源。实际下载的 `registries.yaml` SHA-256 为 `1f7c48f3c519bf1d1bbf37e9e8eb4cc4cb8e66da682df2fbc6d6550be2f629de`，与仓库中用户更新的版本一致。
- 安装脚本退出 `0`，耗时 259 秒。节点 `server1` 为 `Ready`；`helm-install-w7panel-offline` 与 `w7panel-offline-1-upgrade-sdmky` 均为 `Complete 1/1`。
- 面板 Pod `w7panel-offline-57895c9d98-5s59z` 为 `1/1 Running`，Agent Pod 为 `1/1 Running`；容器内访问 `http://172.20.0.3:9090` 返回 HTTP `200`。
- 安装结束后再次检查，Cilium、CoreDNS、cert-manager（含 lego webhook）、Higress、面板和 Agent 的长期 Pod 均为 `Running/Ready`，面板 HTTP 仍为 `200`。
- `/etc/systemd/system/k3s.service.d/override.conf` 不存在；K3s `NRestarts=0`。启动过程中 webhook 尚未就绪时曾有 Helm/升级 Job 重试，最终 Job 均完成。
- 日志与集群证据保存在 `/tmp/w7panel-dropin-20261204/round2/`。测试容器保留供复查；容器 IP 仅在该 Docker 网络内可达。公网访问、发布镜像及线上安装资源未在本轮验证。
