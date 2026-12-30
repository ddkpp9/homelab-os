# HomeLab OS — li 的部署（iStoreOS + CT3003）

这是 [imetn/homelab-os](https://github.com/imetn/homelab-os) 的 fork，`li-adapt` 分支是适配我家网络的版本。原项目说明在下方。

## 我的网络

| 设备 | 地址 | 说明 |
|---|---|---|
| 软路由（网关） | `10.0.0.1` | x86_64 iStoreOS 25.12.6，4 网口鳍片机箱，PPPoE 拨号（eth0），LAN `10.0.0.0/24`，eth1 接 AP，eth3 空闲作逃生口 |
| AP | `10.0.0.207` | 思创 CT3003（MT7981B），官方 OpenWrt 25.12.6，哑 AP 桥接，DHCP/IPv6 全由主路由负责 |
| Wi-Fi | SSID `aa` | 只开 5G（phy1-ap0，CH36 / 80MHz），2.4G 关闭 |

## 控制台

- 控制台：https://homelab.josd.top:8444 （DNS A 记录指向 `10.0.0.1`，灰云，仅局域网可达；Caddy 用 8444，因为 443 被 LuCI 占着）
- 测速域名：`speed.josd.top` → `10.0.0.1`
- 救援页：https://10.0.0.1:4443
- 证书：Let's Encrypt，经 Cloudflare DNS-01 签发（josd.top 域，token 只放在路由器 `.env` 里，不进仓库）
- 数据目录：`/mnt/nvme0n1p4/apps/hl-home`（site.json、auth.json、deploy/.env、dist）
- 程序：`/usr/local/bin/homelab-agent` + `/usr/local/bin/homelab-guard`，监听 `127.0.0.1:4180`，Caddy 反代
- 装前备份：`/mnt/nvme0n1p4/backup-before-homelab-202612302351.tar.gz`
- 原版 agent 备份：`/usr/local/bin/homelab-agent.bak-20261231`；原版 dist 备份：`dist.bak-20261231`

## AP 无线数据怎么来的

原版只认小米 AP（`wl0/wl1` + trafficd）。我的 CT3003 是官方 OpenWrt，所以 `li-adapt` 改了 `agent/collect_wireless.go`：

- 接口认 `phy1-ap0`（5G）/ `phy0-ap0`（2.4G）
- 解析 OpenWrt iwinfo assoclist 格式（信号、SNR、RX/TX 协商速率）
- 没有 trafficd 时不报错，退回 iwinfo 数据
- SSH 接受 ed25519 主机密钥（AP 是 Dropbear）

路由器到 AP 用免密 SSH 轮询：路由器 `/root/.ssh/id_os2`（OpenSSH 格式，路由器上装了 openssh-client/keygen；Dropbear 客户端公钥认证对这台 AP 不通），AP 的 `/etc/dropbear/authorized_keys` 只留这一把。`site.json` 里 `apNodes[0].sshKeyPath` 指向它。

## 其他适配

- 机箱图换成我这台 4 网口鳍片机箱照片 `public/chassis-user.png`，网口只显示 ETH0–ETH3
- 没开 2.4G 时隐藏 2.4G 信道卡片
- AP 软件源换清华镜像（`mirrors.tuna.tsinghua.edu.cn/openwrt`），已装中文语言包；AP 有不死 U-Boot（default 布局），刷的是官方 sysupgrade 镜像

## 重新部署

本地改完后：

```bash
pnpm install --frozen-lockfile && pnpm build
cd agent && CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o ../deploy/bin/homelab-agent-linux-amd64 .
# 把 dist/ 和二进制拷到路由器，覆盖 /mnt/nvme0n1p4/apps/hl-home/dist 和 /usr/local/bin/homelab-agent
/etc/init.d/homelab-agent restart
curl -s http://127.0.0.1:4180/api/v1/health
```

注意：直接用上游原版部署会丢掉上面的适配（无线、机箱图），要用本分支代码构建。

---

# HomeLab OS

<a href="https://trendshift.io/repositories/431583" target="_blank" rel="noopener noreferrer">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://trendshift.io/api/badge/trendshift/repositories/431583/daily?language=Go&amp;theme=dark" />
    <img src="https://trendshift.io/api/badge/trendshift/repositories/431583/daily?language=Go" alt="imetn/homelab-os | Trendshift" width="250" height="55" />
  </picture>
</a>

跑在 OpenWrt 家用网关上的控制台：看清每台设备在做什么，随手管控，改网络也不会把自己锁在外面。一个 Go 程序加一套网页，不需要外部数据库，也不需要云账号。

中文 | [English](README.en.md) | [Tiếng Việt](README.vi.md)

**[在线演示](https://homelab-os.yizhe.me)**：数据全是虚构的，可以随便点，刷新就还原。

![电脑和手机上的概览页，图中均为虚构数据](docs/images/overview-zh.png)

## 能做什么

- **网络**：各网口和设备的实时网速、延迟、Wi-Fi、拓扑、户型图，以及回看发生过什么的时光机
- **设备管控**：暂停上网、限速、每周排期、每日配额，由网关的 nftables 执行
- **代理**：Mihomo 策略组、节点测速、按设备和国家统计流量，可选自动切换出口
- **测速**：外网、内网、代理，带历史
- **存储与容器**：磁盘健康、文件、Samba、Docker
- **宿主机服务与 AI 接入**：在每台设备与网关下登记内网服务，支持受控作用域令牌、默认关闭的无状态 MCP 接口（`/mcp`）与标准 Agent Skills（见 [`docs/AI_ADAPTATION.md`](docs/AI_ADAPTATION.md)）
- **安全改动**：网络改动先备份，没确认就由独立的守护进程回滚，另有 `:4443` 救援页面

手机和电脑都能用，支持中文、英文、越南语和深浅色。

## 安装之前

**不承诺在你的环境里直接完美运行。** 它是围绕我家这一套设备写的，也只在这套设备上完整验证过。换了硬件或网络，多半要改一改。遇到问题，让你的 AI 助手读代码、查原因、帮你适配，这也是推荐的用法。

### 我用的硬件

| 角色 | 设备 | 负责什么 |
| --- | --- | --- |
| 网关（软路由） | BKHD H31XF-N150，x86-64，六网口，OpenWrt | 拨号、路由、DHCP、DNS、代理，控制台也跑在这里 |
| 无线 AP | 小米 BE6500 Pro（RD08），原厂固件，已开 SSH | 有线 AP 模式，只负责 Wi-Fi |

```text
光猫 ── 网关 ══ 网线 ══ 无线 AP ── 手机、电脑、智能家居
         └── SSH 只读查询 ──┘
```

### 网关怎么拿到 Wi-Fi 数据

网速、流量、限速和代理都在网关上完成，和 AP 无关。但设备连的是哪个频段、信号多强，只有 AP 自己知道。所以网关会用 SSH 密钥登录 AP，运行 `trafficd`、`iwinfo`、`iw` 这类只读命令，不改 AP 的任何设置。

- **小米路由器默认不开 SSH，要先自己解锁。** 方法因型号和固件版本而异，解锁有变砖和失去保修的风险，升级固件后也可能失效。
- 有多台 AP 组 Mesh 时，只需解锁主 AP。
- 网关上要装 `openssh-client`，OpenWrt 自带的 SSH 客户端不行。再把 AP 的地址和密钥路径写进 `site.json` 的 `apNodes`。
- 不解锁也能用，只是没有信号、频段和漫游这些 Wi-Fi 数据。
- TP-Link Deco 不用 SSH，在 `site.json` 里把主 AP 的 `source` 设为 `deco`，再给一个存放拥有者密码的文件即可，见[配置说明](agent/SITE_CONFIG.md#tp-link-deco)。Deco 不提供单台设备的信号强度。
- 别的品牌要适配 [`agent/collect_wireless.go`](agent/collect_wireless.go)，它按小米固件的输出格式解析。

### 环境要求

| | |
| --- | --- |
| 架构 | x86-64，或 arm64（如树莓派 4B，只在模拟环境装过，[先看安装说明](docs/INSTALL.md#arm64-网关)）。机箱图按上面那台网关绘制 |
| 系统 | OpenWrt，fw4（nftables），cgroup v2，并装好 `curl` |
| 网络 | 通过 netifd 的 `wan` 接口识别 PPPoE、DHCP 或静态 IPv4，LAN 为 `br-lan` |
| 时区 | 每日统计和排期用北京时间 |
| HTTPS | 自带的 Caddy 配置需要一个托管在 Cloudflare 的域名 |
| 可选 | Docker、Mihomo（Nikki）、Home Assistant、开了 SSH 的小米 AP 或 TP-Link Deco |

没装可选组件时，对应页面没有数据，其余照常。

## 让 AI 帮你装

把下面这段复制给能在你电脑上运行命令的 AI 编程助手，比如 Claude Code 或 Codex：

```text
帮我把 HomeLab OS 装到我的软路由上：https://github.com/imetn/homelab-os

1. 下载项目，读完 README.md、docs/INSTALL.md、SECURITY.md 和 agent/SITE_CONFIG.md。
2. 问我软路由的地址，用 SSH 登录。先只看不改：查清型号、CPU 架构、系统版本、网口、WAN 和 LAN、磁盘、Docker、代理和无线 AP。如果 AP 是小米路由器，先问我有没有解锁 SSH；没有就说明方法和风险，由我决定要不要做，不解锁就跳过 Wi-Fi 数据。
3. 对照 README 里已验证的环境，告诉我哪些能直接用、哪些要适配、哪些用不了，以及你打算改什么。不适合装就直说。等我同意再动手。
4. 先备份路由器配置并下载到我的电脑，再按真实情况写好 site.json，用项目自带的脚本部署。不要格式化磁盘，不要改动我现有的拨号、防火墙和代理设置。
5. 需要设置密码或填写令牌时，告诉我在自己的终端里怎么操作，不要让我发到聊天里。
6. 装完逐个模块检查：网络、设备管控、代理、测速、存储、容器、救援页面。拿页面数据和路由器上的实际情况对比，有问题就读代码、找原因、改到能用，再查一遍。这个项目不保证适配我的环境，适配是你的工作。会断网或影响其他设备的测试，先问我。
7. 最后列一张表：每个模块是正常、缺少硬件或服务，还是没有验证。没测过的不要说正常。再告诉我怎么打开控制台、怎么更新、怎么卸载。
```

想自己动手，看[安装步骤](docs/INSTALL.md)。仓库也在 [`skills/`](skills/) 目录提供了安装、宿主机服务同步与只读排障三套标准 Skill，详见 [AI 接入与硬件适配说明](docs/AI_ADAPTATION.md)。

控制台以 root 运行，只放在局域网或可信 VPN 里，不要暴露到公网。详见 [SECURITY.md](SECURITY.md)。

## 参与开发

`pnpm install && pnpm dev` 启动网页，`pnpm test` 跑测试。代码结构和约定见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 许可证

[MIT License](LICENSE)。版权所有 (c) 2026 HomeLab OS contributors。

包含 [Liquid Glass UI](vendor/liquid-glass)（MIT）和 Natural Earth 地图数据（公有领域）。产品名称与标志归各自所有者，仅用于识别，本项目与它们没有关联。
