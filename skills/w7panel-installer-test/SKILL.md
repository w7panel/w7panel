---
name: w7panel-installer-test
description: 使用 mkcert 为 w7panel.com 启动本地 HTTPS，在独立 systemd Docker 中回归 W7Panel installer 的 K3s 安装、故障修复、官方卸载和重新安装，并更新测试证据。支持用户明确要求的宿主安装验收，适用于本仓库安装器联调。
---

# W7Panel 安装器回归

按 [回归操作与故障处理](references/docker-regression.md) 准备环境、执行和取证；本轮历史证据在仓库 `tests/reports/2026-11-06-installer.md`。历史通过不能替代当前版本回归。

2026-11-25 K3s `v1.37.2+k3s1` 回归见 `tests/reports/2026-11-25-installer-k3s-1.37.md`：安装器当前引用的面板镜像 `1.1.106` 中，升级 Job 因旧 Higress CRD 与 Helm 的 `.spec.versions` 字段冲突而 `Failed 0/1`。2026-11-27 本地镜像回归见 `tests/reports/2026-11-27-installer-k3s-1.37-local-image.md`：面板自有 CRD 加 `--force-conflicts` 且跳过 HelmChart 管理的 Gateway API CRD 后，完整重装的安装器退出 0、官方升级 Job Complete 1/1、面板 HTTP 200；lego webhook 镜像拉取仍未完成。修复镜像未发布，正式安装器仍引用 `1.1.106`。

2026-12-04 移除安装器的 K3s systemd drop-in 后，按本 Skill 在独立 Docker 容器中执行安装、官方卸载和全新工作目录重装。第一轮使用旧 registry 配置，因 cert-manager webhook 镜像就绪过晚，安装器等待面板 600 秒超时；第二轮使用用户更新的 registry 配置，安装器退出 0、面板 Helm Job 与升级 Job 均 Complete 1/1、面板 Pod Running 1/1、HTTP 200，且没有生成 drop-in。详见 `tests/reports/2026-12-04-installer-dropin.md`。测试容器保留供复查。

同日报告的全新容器回归补充了资源限制：原样 installer 因并行测试容器的 I/O 负载和磁盘压力超时，镜像 GC 删除了预导入的本地镜像；隔离负载、调整该测试容器的 GC 阈值并重导入镜像后，Chart Helm Job Complete。首次升级 Job 因 cert-manager webhook 尚未就绪失败；同一 Chart 再次 Helm 升级产生的官方 Job Complete，面板 HTTP 200。此轮不算零干预的 installer 安装通过。

- 优先独立、可丢弃的 privileged systemd Docker，不挂载宿主根目录，不使用宿主网络。镜像先确认 `/sbin/init` 存在。
- 默认优先 Docker；用户明确要求宿主测试，或 Docker 确实受环境限制且用户已授权时，可转宿主。先确认宿主无业务集群，已有授权不重复询问；无法确认现有集群用途时，不覆盖安装或卸载。宿主准备见参考文档的“宿主测试”一节。
- 安装器会修改防火墙、网络、systemd 与 K3s 状态；卸载仅作用于本轮专用环境。`mount --make-rshared /` 仅在测试容器的独立挂载命名空间执行。
- HTTPS 叶子证书私钥放在文档根之外；mkcert 私钥和根 CA 私钥不入库；只向测试容器导入根证书，保留 HTTPS 证书验证，不用 `curl -k`。
- 默认测试命令携带 `LOCAL_MOCK=true`，但此变量不会自动进入 Helm 创建的面板 Pod。分别记录命令环境和 Pod 实际环境，不将两者等同；需要验证 mock 面板时明确配置并核查 Pod 环境。
- 等待安装、导出等进程真正完成后再执行依赖操作。工具返回 `session_id` 表示进程尚未结束，不能立即卸载。
- 验收同时覆盖脚本退出码、K3s Ready、网络组件、Helm 安装、面板响应与初始化 Job Complete。HTTP 200 单独不能判定通过。
- 修复后更新本地 Chart 包及版本/路径引用，并重新同步 HTTPS 发布资产、核对哈希。执行官方卸载后，从全新工作目录再次获取安装器重装，避免复用旧 `w7panel/` 缓存；旧目录保留取证，区分在线安装与镜像缓存测试。
- 测试结束更新报告与本 Skill 的已验证事实、故障处理和限制；未完成、超时、手动补救必须明确记录。

## 自己运行本机安装测试

用 [scripts/local-https.py](scripts/local-https.py) 将本机 `w7panel.com` 映射到当前仓库，
只发布 `installer/`，修改仓库文件立即生效。适用于 Debian/Ubuntu + systemd，需 root、
Python 3.9+、mkcert、curl、ca-certificates；脚本不安装或卸载 K3s。

从仓库根目录执行：

```bash
sudo python3 skills/w7panel-installer-test/scripts/local-https.py start
sudo python3 skills/w7panel-installer-test/scripts/local-https.py status

# 在 root 的 Bash 终端执行；避免代理绕过本机 hosts。
export NO_PROXY="${NO_PROXY:+$NO_PROXY,}w7panel.com,127.0.0.1,localhost"
export no_proxy="$NO_PROXY"
export LOCAL_MOCK=true
set -o pipefail
# 每轮全新目录，避免安装器复用旧资源。
cd "$(mktemp -d /tmp/w7panel-manual.XXXXXX)"
curl -sfL https://w7panel.com/installer/install.sh | bash -s --
```

推荐使用 Bash。已修复当前 Debian 13 sh 下的 SECONDS 空值和 [[ 判断问题；旧版 sh 可能不支持 pipefail，仍应使用 Bash。已有 K3s 会拒绝重复安装；
需要重装时先自行确认并运行该测试集群的 `/usr/local/bin/k3s-uninstall.sh`，等待完成。
本工具只准备下载服务，不会代替用户执行安装或卸载。`LOCAL_MOCK` 不会自动注入 Helm Pod。

```bash
# 回到仓库根目录，结束映射（不卸载 K3s）
sudo python3 skills/w7panel-installer-test/scripts/local-https.py stop
```

服务仅监听 `127.0.0.1:443`，用 systemd transient unit `w7panel-local-https.service` 托管；
重启宿主后需重新 start。证书和独立 CA 在 `/var/lib/w7panel-local-https/`，不入库。
stop 仅删除本工具标记的 hosts 行和 CA 信任，刷新信任库；保留证书目录供再次启动。
已有 443 服务或其他 w7panel.com hosts 行时拒绝覆盖，请先处理旧测试映射。
代理环境必须在执行安装的终端设置 NO_PROXY/no_proxy，脚本无法修改父终端环境。
status 会验证系统 TLS 信任，并比较 HTTPS 安装脚本与当前仓库内容。
