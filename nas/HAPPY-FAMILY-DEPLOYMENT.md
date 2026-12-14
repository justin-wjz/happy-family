# 家庭网络与服务器部署、运维与 LLM 接手说明

> **状态基线：2026-12-14，Asia/Shanghai（UTC+8）。**
> 2026-12-13 完成全屋网络升级（阶段 1~8），2026-12-14 完成旁路由 `side-gateway` 升级（对接 Azure `VLESS+Reality` / `Hysteria2` / `Trojan` 三协议、大包下载直连保护、海外 QUIC 拒绝与 MTU 1400 调优、本地内嵌 `MetaCubeXD` 控制面板 `:9090/ui/`）及主路由 RT-BE86U 按设备 MAC 自动下发旁路由白名单（`/jffs/configs/dnsmasq.conf.add`）。
> 对象：
> - 家庭网络核心：华为 OptiXstar V271-20（纯桥接光猫）+ 华硕 RT-BE86U（Asuswrt-Merlin `3.0.0.6.102.9_0` 主路由，`192.168.1.1`，开启 WireGuard VPN Server + AiProtection Pro + 网页历史/流量分析 + DNS Director + `dnsmasq` 按 MAC 定向下发旁路由，Broadcom L2/L3 硬件 NAT 加速保持全开）+ 客厅 TP-Link TL-XDR1860（纯二层交换机，`192.168.1.207`）。
> - NAS 生产主机：`xlucky@192.168.1.182`（弱电箱 A 无显示器 Headless 运行，Nextcloud 35.0.2 + Caddy HTTPS + dynv6 DDNS + 1.8TB USB 3.0 生产盘 + 4TB USB 3.0 影音/备份盘 + Jellyfin 核显硬解 + Samba SMB3 + 每周自动备份 + 旁路由 `side-gateway` `192.168.1.2` + 全屋 DNS `adguardhome` `192.168.1.3`）。
> - 日常面向家庭成员的精炼操作手册见同目录 `HOME-NETWORK-USER-GUIDE.md`；网络调研与优化报告见 `HOME-NETWORK-AUDIT-REPORT.md`。
>
> 这是**已运行系统的交接文档，不是一键重装脚本**。其中版本、动态公网 IP、证书期限和状态是快照，未来操作前必须重新核实。文档不包含密码、Token、私钥、宽带账号、数据库口令或会话 Cookie；仅凭本文件不能恢复这些凭据。
>
> 目标 GitHub 仓库为公开仓库。本文保留了部署所需的主机名、局域网地址、用户名和目录结构，上传前请确认接受公开这些基础设施信息。不要附加服务器或路由器上的原始私密配置、日志或备份。

## 1. 给接手 LLM 的首要约束

1. **唯一推荐的 Nextcloud 外部访问入口是 `https://gavin-nas.dns.army:8443`。** 用户已明确关闭 HTTP。不要恢复主机 80 端口发布或路由器的 80/8081 映射，也不要为了证书验证开放 HTTP；主路由 RT-BE86U 对公网仅开放 **`TCP 8443 -> 192.168.1.182:443`（Nextcloud HTTPS）** 与 **`UDP 51820`（路由器原生 WireGuard VPN Server `wgs1`）**。
2. **原始 1.8TB USB 3.0 数据盘已迁移至 `xlucky` 本机直连（`2026-12-13` 完成），并新增 4TB USB 3.0 扩展盘。** 1.8TB 生产盘以 ext4（UUID `c484abec-7a27-4b05-8a9a-d72d0e4c5778`）直连 `/dev/sdb`；4TB 扩展盘以 ext4（卷标 `HappyFamily`，UUID `9ef5d4ca-832a-450b-9345-26a83aa17501`）通过 `nofail` 挂载于 `/mnt/hdd-4t`，用于 Jellyfin 影音库、局域网 SMB3 共享与 Nextcloud 每日凌晨自动本地备份。旧存储主机 `firefly@192.168.1.114` 已安全关机退役，不要恢复旧 SMB 挂载。
3. 只有 `xlucky` 上的 Nextcloud 应写入 1.8TB 生产数据。拔 1.8TB 盘前必须执行 `/usr/local/bin/nextcloud-usb-eject`；拔 4TB 盘前必须执行 `sudo /usr/local/sbin/hdd-4t-safe-eject.sh`。
4. **网络速度与低延时是第一优先级。** 任何变更后都必须确认 RT-BE86U `fc status` 保持 `HW Acceleration <Enabled>`（L2 & L3）；AdGuard Home（`192.168.1.3`）严禁开启依赖海外 API 的云端 `safebrowsing`/`parental` 检查（会造成国内解析超时），且必须保持 DHCP 主 `192.168.1.3` + 备 `192.168.1.1` 容灾策略；**PS5 与 Switch 游戏机绝不纳入游戏屏蔽规则**。
5. MariaDB、应用、缓存、临时文件和日志尽量放内置磁盘。不要把数据库移到 USB；也不要承诺 USB 一定能休眠，索引、预览、同步和后台任务仍可能唤醒它。
6. **区分两套代理服务**：
   - **旁路由透明代理容器 `side-gateway`（`192.168.1.2`，Docker `lan-macvlan`）**：随 Docker 开机自启（`restart: unless-stopped`），采用**按设备白名单（opt-in）**策略；家中绝大多数设备默认仍走主路由 `192.168.1.1` 直连上网，仅路由器 `/jffs/configs/dnsmasq.conf.add` 白名单内设备（自动 DHCP 下发）或手动指向 `192.168.1.2` / `:7890` 的设备走透明分流代理。不要私自修改主路由全屋默认 DHCP 网关为 `192.168.1.2`。
   - **宿主机 `trojan-vpn.service`**：继续保持**手动开关、开机默认关闭（inactive、boot disabled）**。当前 DDNS 已兼容宿主机 VPN 开启（网卡已切换至 `enp2s0`）。
7. **弱电箱 Headless 冷启动约束**：`xlucky` 处于无显示器、无 HDMI 欺骗器运行状态（`multi-user.target` + `GRUB_TERMINAL=console` + `GRUB_GFXPAYLOAD_LINUX=text` + 禁止休眠 + `enp2s0` WoL 开启）。不要把 GRUB 改回图形模式 `gfxterm`（会触发 Legacy BIOS Intel VBE 无 EDID 卡死），也不要解除睡眠 target 屏蔽。
8. 证书机构继续使用 **Let’s Encrypt**，DNS 使用 **dynv6**。不要未经授权切换 CA、购买域名、开通付费服务或修改 Azure 资源。
9. 不要输出 `.env`、完整 `config.php`、完整 sing-box 配置（含 `/etc/trojan-vpn/config.json` 与 `/srv/side-gateway/config/config.json`）、ACME 账户配置、路由器密码或 PPPoE 凭据。
10. 不要为了排错运行 `docker compose down -v`、删除卷、递归 `chown/chmod` 用户数据，或执行历史迁移脚本。迁移已完成至 Nextcloud 35，不应重跑。
11. 本文中的读操作通常安全；重启、重建容器、改路由器 NVRAM、改 DNS、换密钥、升级和恢复备份都属于变更操作，需要先评估影响。不要把“阅读交接文档”视为变更授权。

## 2. 快速状态表

| 项目 | 当前配置 / 最后确认状态（2026-12-14） |
| --- | --- |
| 光猫 | 华为 OptiXstar V271-20（`LAN1` 2.5G 纯桥接 `2_INTERNET_B_VID_10`；Wi-Fi 已关闭；`LAN2` 保留 IPTV；`LAN3/LAN4` 保留本地管理） |
| 主路由 | 华硕 **RT-BE86U**，`192.168.1.1`，Asuswrt-Merlin `3.0.0.6.102.9_0`（PPPoE IPv4+IPv6 拨号 + 全屋 Wi-Fi `TP-LINK_GAVIN` + `/jffs/configs/dnsmasq.conf.add` 按设备 MAC 定向下发旁路由） |
| 客厅交换机 | TP-Link TL-XDR1860，`192.168.1.207`（纯二层交换模式，Wi-Fi 与 DHCP 均已关闭，经 A↔B CAT5E 上联主路由 `eth2`） |
| NAS 主机 | `xlucky@192.168.1.182`，主机名 `xlucky`（Intel Core i7-8565U / UHD 620，弱电箱 A 内无显示器运行） |
| NAS 系统 | Ubuntu 24.04.4 LTS，Linux `6.8.0-155-generic`，x86_64 |
| NAS 网络接口 / 网关 | **有线 `enp2s0`**（静态 `192.168.1.182/24` + RT-BE86U DHCP 静态绑定，MAC `00:e0:4c:e3:0b:9e`，1000M，WoL 开启）/ `192.168.1.1`；Wi-Fi `wlp1s0` 已禁用 |
| 旁路由透明代理 | Docker 容器 `side-gateway`（`192.168.1.2`，`lan-macvlan` on `enp2s0`，`sing-box 1.14.2`，国内与大包下载直连 + 海外 Azure `Hysteria2` UDP 443 / `VLESS+Reality` TCP 8443 / 旧 `Trojan` TCP 443 三协议可切换 + 广告拦截 + 海外 QUIC 拒绝 + 内嵌 `MetaCubeXD` 面板 `http://192.168.1.2:9090/ui/`） |
| 全屋 DNS 与监控 | Docker 容器 `adguardhome`（`192.168.1.3`，`lan-macvlan` on `enp2s0`，30 万+ 本地广告规则、北京移动+阿里/腾讯并行竞速 + 乐观缓存、7 天实时访问日志 + 青少年屏蔽模板；DHCP 下发主 `.3` + 备 `.1`） |
| WireGuard VPN | RT-BE86U 原生 `wgs1`（`10.6.0.1/32`，公网 `UDP 51820`，`gavin-nas.dns.army:51820`，已配置 `phone` `.2` / `laptop` `.3`） |
| 家长控制与硬件加速 | RT-BE86U AiProtection Pro + 网页历史（`bwdpi_wh_enable=1`）+ 流量分析（`bwdpi_db_enable=1`）+ DNS Director（`custom1=192.168.1.3`）；实测 Broadcom `HW Acceleration <Enabled>`（L2 & L3）全开；PS5/Switch 不受限 |
| 4TB 扩展盘与影音/备份 | 4TB USB 3.0 ext4（`/dev/sdc2`，卷标 `HappyFamily`，UUID `9ef5d4ca-832a-450b-9345-26a83aa17501`，`/mnt/hdd-4t`，`nofail`）：Jellyfin（`:8096`，Intel UHD 620 `/dev/dri` 硬解）+ Samba SMB3（仅内网 IPv4 `\\192.168.1.182\{media,shared}`）+ `nextcloud-backup.timer`（每周日 03:30 仅备份内置 SSD 上的 MariaDB 数据库与服务配置，保留 60 天；2TB RAID 1 用户文件不重复备份） |
| Docker / Compose | Docker `29.5.3` / Docker Compose `v5.1.4` |
| Nextcloud | 显示版本 **`35.0.2`**，内部版本 `35.0.2.2`；`installed=true`、`maintenance=false`、`needsDbUpgrade=false` |
| 公网访问 | `https://gavin-nas.dns.army:8443`（Memories: `/apps/memories/`，Photos: `/apps/photos/`） |
| 家庭公网 IPv4 / IPv6 PD | 最后确认 `120.245.102.107` / `2409:8a00:24d2:2300::/60`（**动态地址，不是配置常量**） |
| dynv6 zone | `gavin-nas.dns.army`，zone ID `6040363`，目前只更新 IPv4 A 记录 |
| HTTP | 公网和 LAN 的 Nextcloud HTTP 均已关闭 |
| TLS | Caddy `2.11.7` + acme.sh `3.1.6` + Let’s Encrypt DNS-01（已自动续期，当前有效期至 `2027-03-08 UTC`） |
| DDNS | systemd 定时器 `nextcloud-ddns.timer`，每 5 分钟执行，开机自动调度 |
| 证书检查 | systemd 定时器 `nextcloud-cert-renew.timer`，每天 04:00 起加最多 2 小时随机延迟，支持补执行 |
| USB 数据存储 | 1.8TB ext4（UUID `c484abec-7a27-4b05-8a9a-d72d0e4c5778`）直连 `xlucky` `/dev/sdb`（USB 3.0 `5000M`，1.1T 已用 / 686G 可用 / 61%） |
| 宿主机 Trojan 客户端 | `trojan-vpn.service`（sing-box `1.14.2`）；手动开关，inactive、boot disabled |
| 旧存储主机 | `firefly@192.168.1.114`（已关机退役，RT-BE86U 仍保留其静态绑定 `E6:D1:9E:A3:93:07`） |
| 上游海外节点 | Azure 东南亚 `gavin-happyfamily.southeastasia.cloudapp.azure.com`（`4.194.215.55`）：`Hysteria2` UDP 443 + `VLESS+Reality` TCP 8443 + 旧 `Trojan` TCP 443（BBR + Accelerated Networking 已开）；仅用于代理出口，不是 Nextcloud 反代 |

`.182` 的局域网地址已通过**双保险固定**：`xlucky` 本机 NetworkManager 有线连接静态配置为 `192.168.1.182/24`，同时主路由 RT-BE86U 已配置 DHCP 静态绑定（`00:E0:4C:E3:0B:9E -> 192.168.1.182`）。主路由 DHCP 地址池已收缩为 `192.168.1.10 ~ 192.168.1.254`，将 `192.168.1.2 ~ 192.168.1.9` 保留给旁路由及基础设施静态使用。

## 3. 家庭网络总体拓扑、IP 规划与服务总览

### 3.1 全屋网络拓扑（120㎡ 户型）

```text
中国移动光纤入户（弱电箱 A）
  │
  ▼
华为 OptiXstar V271-20 光猫 [纯桥接模式，Wi-Fi 已关闭]
  ├─ LAN1 (2.5G, 2_INTERNET_B_VID_10) ══ 2500M ══▶ RT-BE86U eth1 (2.5G WAN, PPPoE IPv4+IPv6)
  ├─ LAN2 (1G,  3_IPTV_B_VID_1010) ──────────────▶ 保留给 IPTV
  └─ LAN3/LAN4 (1G) ─────────────────────────────▶ 保留本地管理口
                                                     │
  ┌──────────────────────────────────────────────────┘
  ▼
华硕 RT-BE86U 主路由 [192.168.1.1 /24 | Merlin 3.0.0.6.102.9_0 | 弱电箱 A]
  │  DHCP 池: 192.168.1.10 ~ 192.168.1.254（1.2 ~ 1.9 为静态基础设施保留段）
  │  DHCP DNS: 主 192.168.1.3 (AdGuard Home) + 备 192.168.1.1 (路由器兜底)；移除 IPv6 option6:23 旁路
  │  公网入站: TCP 8443 -> 192.168.1.182:443 (Nextcloud) | UDP 51820 -> WireGuard Server wgs1 (10.6.0.1/32)
  │  性能与管控: Broadcom L2/L3 硬件加速全开 | AiProtection Pro + 网页历史 + 流量分析 + DNS Director
  │
  ├─ eth0 (10G WAN/LAN 桥接入 br0) ══ 1000M ══▶ xlucky NAS [192.168.1.182 | enp2s0 | 弱电箱 A]
  │                                               ├─ 本机直连 USB 3.0 (5000M) 1.8TB ext4 生产盘 (/dev/sdb，硬件 RAID 1 双盘镜像)
  │                                               ├─ 本机直连 USB 3.0 (5000M) 4TB ext4 扩展盘 (/dev/sdc2 -> /mnt/hdd-4t)
  │                                               │    ├─ Jellyfin 影音库 (:8096, Intel UHD 620 /dev/dri 硬解)
  │                                               │    ├─ Samba SMB3 共享 (仅 LAN IPv4: \\192.168.1.182\{media,shared})
  │                                               │    └─ 每周日 03:30 仅备份内置 SSD 的 MariaDB + 配置快照 (保留 60 天，不备份 RAID1 用户文件)
  │                                               ├─ Nextcloud 35.0.2 + Caddy HTTPS + DB/Redis/Cron/go-vod (6 容器)
  │                                               ├─ DDNS / 证书自动续期 / USB 热插拔安全弹出 / 每日备份 (systemd)
  │                                               ├─ Docker lan-macvlan 旁路由: side-gateway [192.168.1.2]
  │                                               │    └─ 国内与大包直连 / 广告拦截 / 海外 Azure Hysteria2 + VLESS+Reality + Trojan (TUN + :53 + :7890 + :9090/ui/)
  │                                               └─ Docker lan-macvlan DNS 监控: adguardhome [192.168.1.3]
  │                                                    └─ 全屋去广告 (30万+本地规则) + 7天实时查询日志 + 青少年模板 (PS5/Switch 豁免)
  │
  ├─ eth2 (2.5G LAN2, A↔B CAT5E) ════ 1000M ══▶ 客厅电视柜 B: TP-Link TL-XDR1860 [192.168.1.207]
  │                                               └─ 纯二层交换机（Wi-Fi/DHCP 关闭）──▶ 电视 / PS5 / 机顶盒
  │
  ├─ eth3 (2.5G LAN3) ═══════════════ 1000M ══▶ 智能家居面板 (Smart_HomePanel_10, 192.168.1.242) 等
  │
  ├─ eth4 (2.5G LAN4) ═══════════════ 1000M ══▶ 有线桌面终端 (DESKTOP-AR2SLN1, 192.168.1.251)
  │
  └─ Wi-Fi: TP-LINK_GAVIN (Smart Connect 2.4G Ch11/20MHz + 5G Ch149/80MHz, WPA2/WPA3)
       └── 覆盖次卧 C / 主卧 D / 书房 E / 客卧工作间 F / 厨房 G / 卫 H, J（20+ 手机/电脑/家电终端）
```

### 3.2 核心设备与 IP 分配表

| 位置 | 设备 / 实例 | 角色 | 接口 / MAC | IP 地址 | 状态 |
| --- | --- | --- | --- | --- | --- |
| 弱电箱 A | 华为 OptiXstar V271-20 | 纯桥接光猫 | `LAN1` (2.5G 桥接) | 桥接透传（LAN3/4 本地管理 `192.168.1.1`） | 在线 |
| 弱电箱 A | 华硕 RT-BE86U | 主路由 / 拨号 / DHCP / DNS / Wi-Fi | `eth1` WAN / `br0` LAN | **`192.168.1.1`**（WAN IPv4/IPv6 动态） | 在线 |
| 弱电箱 A | `side-gateway`（Docker `lan-macvlan`） | 旁路由透明代理（按需接入） | `enp2s0` macvlan 虚拟网卡 | **`192.168.1.2`**（静态保留段） | 在线 |
| 弱电箱 A | `adguardhome`（Docker `lan-macvlan`） | 全屋 DNS 去广告 / 实时域名监控 / 青少年模板 | `02:42:c0:a8:01:03` (`enp2s0` macvlan) | **`192.168.1.3`**（静态保留段） | 在线 |
| 弱电箱 A | `xlucky`（Ubuntu 24.04） | NAS 生产服务器（Headless） | `enp2s0` / `00:e0:4c:e3:0b:9e` | **`192.168.1.182`**（本机静态 + DHCP 绑定） | 在线 |
| 客厅 B | TP-Link TL-XDR1860 | 纯二层千兆交换机 | `60:3a:7c:62:3c:5e` | `192.168.1.207`（DHCP，仅管理用） | 在线 |
| 弱电箱 / 室内 | 智能家居面板 / 有线终端 | 有线局域网设备 | `eth3` / `eth4` | `192.168.1.242` / `192.168.1.251`（DHCP） | 在线 |
| 退役备存 | `firefly` | 旧 SMB 存储主机（已关机） | `eth0` / `e6:d1:9e:a3:93:07` | `192.168.1.114`（保留 DHCP 静态绑定） | 已关机退役 |
| Azure 东南亚 | 上游海外多协议节点 | 海外代理出口（Hysteria2 / VLESS+Reality / Trojan） | 公网 | `4.194.215.55`（UDP 443 / TCP 8443 / TCP 443） | 在线 |

### 3.3 路由器（RT-BE86U `192.168.1.1`）运行的服务与端口

| 服务 / 进程 | 监听端口 / 协议 | 作用域 | 说明 |
| --- | --- | --- | --- |
| Web 管理界面（`httpd` / `httpds`） | `TCP 80` / `TCP 8443` | 仅 LAN（`192.168.1.1`） | 路由器管理后台，外网访问已关闭 |
| Dropbear SSH（`dropbear`） | `TCP 22` | 仅 LAN（`sshd_enable=2`） | 已配置 ED25519 公钥登录 |
| DNS + DHCP（`dnsmasq`） | `UDP/TCP 53`、`UDP 67` | LAN (`br0`) | `192.168.1.10 ~ 1.254` DHCP 分配；默认下发主 DNS `192.168.1.3` + 备 DNS `192.168.1.1`（`dhcpd_dns_router=0`）；`/jffs/scripts/dnsmasq.postconf` 移除 IPv6 `option6:23` 旁路，原生 IPv6 正常保留；`/jffs/configs/dnsmasq.conf.add` 通过 `tag:lan,tag:sidegw` 为白名单设备（当前含 `Gavin-iPhone17Pro`、`V2429`）自动下发网关与 DNS `192.168.1.2` |
| WireGuard Server（`wgs1`） | `UDP 51820`（隧道网段 `10.6.0.1/32`） | WAN → LAN | 路由器原生内核级 VPN，公网入口 `gavin-nas.dns.army:51820`，已建 `phone`（`.2`）/ `laptop`（`.3`）两端 |
| AiProtection Pro + 监控 + DNS Director | 本地 DPI / `iptables` | LAN | 开启恶意网站拦截（`wrs_protect_enable=1`）、网页与 App 过滤（`wrs_app_enable=1`）、流量分析（`bwdpi_db_enable=1`）、网页历史（`bwdpi_wh_enable=1`）与 DNS Director（全局不重定向，`custom1=192.168.1.3` 供按 MAC 锁定青少年设备）；**Broadcom L2/L3 硬件 NAT 加速保持全开** |
| PPPoE 拨号 & IPv6 Native | `eth1` (2.5G WAN) | WAN | 中国移动宽带 PPPoE IPv4 + IPv6 DHCP-PD `/60`（LAN SLAAC/DHCPv6） |
| 端口转发（NAT Virtual Server） | **仅 `WAN TCP 8443 -> 192.168.1.182:443`**（外加路由器本机 `UDP 51820`） | WAN → LAN | Nextcloud HTTPS 与 WireGuard 入站通道；`80` / `8081` / `443` 均未放行 |
| 安全与脚本开关 | — | 全局 | IPv4 防火墙 ON、IPv6 防火墙 ON、UPnP OFF、WPS OFF、JFFS 自定义脚本 ON |
| 无线网络（`wl0` / `wl1`） | 2.4GHz + 5GHz | 全屋 Wi-Fi | SSID `TP-LINK_GAVIN`，Smart Connect 双频合一，WPA2/WPA3-Personal (AES) |

### 3.4 NAS 服务器（`xlucky`）运行的服务、容器与端口总览

#### 宿主机（`192.168.1.182`）系统服务与监听端口

| 服务 / 单元 | 监听地址与端口 / 触发方式 | 状态 | 用途 |
| --- | --- | --- | --- |
| `ssh.service`（OpenSSH） | `0.0.0.0:22`、`[::]:22`（仅 LAN 可达） | active | 远程运维管理（公钥登录） |
| `nextcloud-data.service` | 开机 / USB 热插拔触发（`oneshot`） | active | 挂载 1.8TB USB 3.0 ext4 并校验 `.ncdata` 守护文件 |
| `nextcloud.service` | 依赖 `nextcloud-data` + `docker` | active | 管理 Nextcloud 5 个核心业务容器 |
| `nextcloud-https.service` | 依赖 `nextcloud` + `docker` | active | 管理 Caddy TLS 终止容器 |
| `nextcloud-ddns.timer` | 每 5 分钟触发 `nextcloud-ddns.service` | active (waiting) | 双源校验家庭公网 IPv4 并更新 dynv6 `gavin-nas.dns.army` |
| `nextcloud-cert-renew.timer` | 每日 04:00 (+0~2h 随机延迟) | active (waiting) | 通过 acme.sh + dynv6 DNS-01 自动续期 Let's Encrypt 证书 |
| `nextcloud-usb-hotplug/unplug.service` | udev `99-nextcloud-usb.rules` 触发 | static (按需) | USB 盘热插拔自动启停挂载与服务；手动拔盘用 `nextcloud-usb-eject` |
| `smbd.service`（Samba SMB3） | 仅 **`192.168.1.182:445/139`**（禁用 IPv6 与 `nmbd`） | active | 局域网读写 4TB 扩展盘 `\\192.168.1.182\media` 与 `\shared`（不含 `backups`） |
| `nextcloud-backup.timer` | 每周日 03:30 (+0~10m 随机延迟，`ionice -c3` / `nice -n 19`) | active (waiting) | 仅备份内置 SSD 上的 MariaDB 数据库（~59MB）与服务配置快照（保留 60 天约 8 份）；2TB RAID 1 用户文件不重复备份 |
| `trojan-vpn.service` | 手动 `trojan-vpn on/off` | **inactive (disabled)** | 宿主机级手动 Trojan TUN 客户端（已改为绑定 `enp2s0`，默认关闭） |
| `docker.service` | 本地 socket | active | 运行全部常驻容器（Nextcloud 6 个 + `side-gateway` + `adguardhome` + `jellyfin`） |

#### Docker 容器服务总表（共 9 个常驻容器）

| 容器名 | 所属 Compose / 网络 | 对外 IP 与端口 | 镜像 | 用途 |
| --- | --- | --- | --- | --- |
| **`nextcloud-https-caddy-1`** | `/srv/nextcloud-https/` (`nextcloud-frontend`: `172.19.0.10`) | **`192.168.1.182:443 -> 8443/tcp`**<br>**`192.168.1.182:8443 -> 8443/tcp`** | `alpine@sha256:a2d49ea...` + Caddy `2.11.7` | 唯一对外 HTTPS 入口与 TLS 终止 |
| **`nextcloud-app-1`** | `/srv/nextcloud/` (`frontend` + `backend`) | 仅容器内 `80/tcp`（不对外发布） | `nextcloud-local:35.0.2-video-php8.5.12-20261026` | Nextcloud 35.0.2 Apache/PHP 主应用 |
| **`nextcloud-cron-1`** | `/srv/nextcloud/` (`frontend` + `backend`) | 仅容器内 | 同 `app` | Nextcloud `/cron.sh` 后台任务 |
| **`nextcloud-db-1`** | `/srv/nextcloud/` (`nextcloud-backend`) | 仅内网 `3306/tcp` | `mariadb:10.11`（digest 固定） | Nextcloud 数据库（落盘 `/srv/nextcloud/db-10.11`） |
| **`nextcloud-redis-1`** | `/srv/nextcloud/` (`nextcloud-backend`) | 仅内网 `6379/tcp` | `redis:6.2-alpine`（digest 固定） | 内存缓存与文件锁 |
| **`nextcloud-go-vod-1`** | `/srv/nextcloud/` (`nextcloud-backend`) | 仅内网 `47788/tcp` | `nextcloud-local/go-vod:0.7.3-nc35-php8.5.12-20261206` | Memories 视频 HLS 转码服务 |
| **`side-gateway`** | `/srv/side-gateway/` (**`lan-macvlan`**) | **`192.168.1.2:53/udp+tcp`**（分流 DNS）<br>**`192.168.1.2:7890/tcp`**（HTTP/SOCKS5）<br>**`192.168.1.2:9090/tcp`**（Clash API + 内嵌 `MetaCubeXD` 面板 `/ui/`）<br>**`tun0` (`172.19.0.1/30`, MTU 1400)** L3 透明网关 | `side-gateway/sing-box:1.14.2`（本地构建） | 局域网按设备白名单透明代理旁路由（国内/大包直连 + 海外 Azure Hysteria2 / VLESS+Reality / Trojan + 去广告 + 海外 QUIC 拒绝） |
| **`adguardhome`** | `/srv/adguard/` (**`lan-macvlan`**) | **`192.168.1.3:53/udp+tcp`**（全屋主 DNS）<br>**`192.168.1.3:80/tcp`**（Web 监控面板） | `adguard/adguardhome:latest` | 全屋低延时去广告（30 万+本地规则、并行竞速 + 乐观缓存、禁用云端 API 阻塞）、7 天实时访问日志与青少年模板（PS5/Switch 豁免） |
| **`jellyfin`** | `/srv/jellyfin/` (`bridge`) | **`192.168.1.182:8096/tcp`**<br>**`192.168.1.182:7359/udp`**（局域网发现） | `jellyfin/jellyfin:latest` | 家庭影音中心（挂载 `/mnt/hdd-4t/media`，透传 Intel UHD 620 `/dev/dri` 硬件转码，上限 4 核 / 4GB 内存） |

### 3.5 Nextcloud 请求路径与 Docker 网络

```text
用户浏览器 / Nextcloud 客户端
  │ DNS: gavin-nas.dns.army -> 家庭当前公网 IPv4（LAN 内通过 RT-BE86U NAT Loopback）
  │ HTTPS TCP 8443
  ▼
华硕 RT-BE86U 主路由 (192.168.1.1)
  │ NAT: 公网 TCP 8443 -> 192.168.1.182:443
  ▼
xlucky 192.168.1.182:443（LAN 也可直连 :8443）
  │ Docker 发布到 Caddy 容器 :8443
  ▼
Caddy (nextcloud-https-caddy-1, 172.19.0.10)
  │ Let's Encrypt 正式证书，TLS 在此终止；转发 Docker 内部 HTTP
  ▼
Nextcloud Apache/PHP (nextcloud-app-1)
  ├─ MariaDB 10.11       [内置 SSD: /srv/nextcloud/db-10.11]
  ├─ Redis 6.2           [Docker 内部网络]
  ├─ cron                [相同应用和数据挂载]
  └─ go-vod 0.7.3        [内部网络，原始媒体只读，转码缓存内置 SSD]
  │
  ▼
/mnt/nextcloud-usb-data
  │ bind mount -> /mnt/nextcloud-usb-root/data
  ▼
本机 USB 3.0 直连 1.8TB ext4 硬盘 (/dev/sdb, 5000M SuperSpeed)
```

| Docker 网络 | 驱动 / 范围 | 用途 |
| --- | --- | --- |
| `nextcloud-frontend` | `bridge`，`172.19.0.0/16`，gateway `.1`，`internal=false` | `app`、`cron`、`Caddy`（固定 `172.19.0.10`） |
| `nextcloud-backend` | `bridge`，`172.18.0.0/16`，gateway `.1`，`internal=true` | `app`、`cron`、`db`、`redis`、`go-vod` |
| `lan-macvlan` | `macvlan`，`parent=enp2s0`，`192.168.1.0/24`，gw `192.168.1.1` | 专供 `side-gateway` 容器占用独立 LAN IP `192.168.1.2`，与宿主机 `.182` 隔离 |

Caddy 固定地址为 **`172.19.0.10`**，Nextcloud 信任代理配置依赖它；Caddy 上游使用 `nextcloud-app-1:80`。HTTPS 与旁路由均为独立 Compose 项目；Nextcloud 主应用 systemd 单元只读取明确指定的主 Compose 文件，**不会自动应用任意另存的 override 文件**。

## 4. 数据存储与弱电箱 Headless 运行配置

### 4.1 本机 USB 3.0 ext4 直连挂载与热插拔机制

原始 1.8TB USB 硬盘已于 `2026-12-13` 从旧机 `firefly@192.168.1.114` 物理搬迁至弱电箱 A 内 `xlucky` 主机直连，彻底消除中间 SMB 网络跳点。

| 位置 | 含义 |
| --- | --- |
| `/dev/disk/by-uuid/c484abec-7a27-4b05-8a9a-d72d0e4c5778` | 原始 1.8TB ext4 USB 3.0 数据盘（`/dev/sdb`，SuperSpeed `5000M`） |
| `/mnt/nextcloud-usb-root` | USB 盘根目录挂载点（`ext4`，`rw,nosuid,nodev,noexec,relatime`） |
| `/mnt/nextcloud-usb-data` | 生产数据 bind 挂载（来自 `/mnt/nextcloud-usb-root/data`，保留 `uid/gid 33:33` `www-data` 属主） |
| `app`/`cron` `/var/www/html/data` | 绑定 `/mnt/nextcloud-usb-data`，保持容器内数据路径不变 |
| `go-vod` `/var/www/html/data` | 绑定 `/mnt/nextcloud-usb-data`（只读 `ro`） |
| `/home/xlucky/nextcloud-readonly` | 给普通用户浏览用的独立只读 bind 挂载（`ro`） |

核心保护与热插拔组件：

- `/srv/nextcloud-migration/mount-data.sh`：最多等待 30 秒检测 UUID 设备，挂载 `/mnt/nextcloud-usb-root`，bind 挂载生产数据与只读视图，并校验 `.ncdata` 中包含 `# Nextcloud data directory` 守护标记；若盘未接入则拒绝启动 Nextcloud，防止把空目录初始化为新实例。
- `/srv/nextcloud-migration/umount-data.sh`：按顺序卸载只读视图、生产数据 bind 挂载与根挂载点。
- `/etc/udev/rules.d/99-nextcloud-usb.rules`：设置 `UDISKS_AUTO=0`（防止桌面自动挂载抢占），插盘触发 `nextcloud-usb-hotplug.service` 自动挂载并拉起 Nextcloud + HTTPS，意外断盘触发 `nextcloud-usb-unplug.service` 清理状态。
- `/usr/local/bin/nextcloud-usb-eject`：计划内安全拔盘命令（顺序停止 HTTPS → Nextcloud → 卸载挂载点 → `sync` → `udisksctl power-off` 停转磁头）。

### 4.1.1 4TB 扩展盘（`/mnt/hdd-4t`）、SMB3 共享与数据库/配置每周备份

4TB USB 3.0 扩展盘（`/dev/sdc2`，卷标 `HappyFamily`，`ext4`，UUID `9ef5d4ca-832a-450b-9345-26a83aa17501`）已通过 `/etc/fstab`（`defaults,noatime,nofail,x-systemd.device-timeout=15`）永久挂载至 `/mnt/hdd-4t`，即使拔盘也不会阻塞宿主机开机。

| 目录 / 脚本 | 用途 |
| --- | --- |
| `/mnt/hdd-4t/media/{movies,tv,family}` | Jellyfin 家庭影音库与 Samba `[media]` 共享目录 |
| `/mnt/hdd-4t/shared` | 家庭内网大文件共享 Samba `[shared]` 目录 |
| `/mnt/hdd-4t/backups/nextcloud/{db,config}` | 内置 SSD 上的 MariaDB 数据库与服务配置每周备份（**严禁**通过 Samba 共享） |
| `/usr/local/sbin/hdd-4t-safe-eject.sh` | 4TB 盘计划内安全弹出脚本（停 Jellyfin + Samba → `umount /mnt/hdd-4t` → `udisksctl power-off`） |
| `/usr/local/sbin/nextcloud-backup.sh` + `nextcloud-backup.timer` | 每周日 `03:30`（`Nice=19`、`IOSchedulingClass=idle`）执行 MariaDB 一致性逻辑备份（~59MB，约 6 秒）+ Nextcloud/Caddy/AdGuard/Jellyfin 配置快照（保留 60 天约 8 份）；2TB Nextcloud 盘已是硬件 RAID 1 双盘镜像，不重复备份用户文件 |

Samba SMB3（`smbd.service`）仅监听局域网 IPv4（`interfaces = 127.0.0.1 192.168.1.182`、`bind interfaces only = yes`，禁止公网 IPv6 监听并禁用 `nmbd`），`hosts allow = 192.168.1.0/24 10.6.0.0/24 127.0.0.1`（仅内网与 WireGuard VPN 可达）。

### 4.2 内置磁盘上的实际目录

| 路径 | 用途 |
| --- | --- |
| `/srv/nextcloud/html` | 运行中的 Nextcloud 应用、config、custom_apps 等 |
| **`/srv/nextcloud/db-10.11`** | 当前 MariaDB 10.11 实际数据目录 |
| `/srv/nextcloud/logs` | Nextcloud/audit 日志，容器内 `/var/log/nextcloud` |
| `/srv/nextcloud/memories-cache` | go-vod 转码缓存，容器内 `/cache` |
| `/srv/nextcloud-migration` | 迁移记录、历史快照、USB 挂载/卸载脚本、备份（含 `pre-usb-direct-20261212` / `pre-headless-20261213`） |
| `/srv/nextcloud-https` | HTTPS、DDNS、ACME、证书、相关备份 |
| `/srv/side-gateway` | 旁路由透明代理 Compose、Dockerfile、本地 `.srs` 规则集与 sing-box 配置 |
| `/srv/adguard` | AdGuard Home（`192.168.1.3`）Compose、配置、本地规则与 7 天查询日志 |
| `/srv/jellyfin` | Jellyfin（`:8096`）Compose、配置与转码缓存 |
| Docker 本地卷 `/data` | Redis 当前使用本地匿名卷；不要误删 |

旧交接文档可能写 `/srv/nextcloud/db`。**当前数据库绑定是 `db-10.11`**，不要把旧目录当现用数据库恢复或删除。

### 4.3 只读视图与账号权限

- `/home/xlucky/nextcloud-readonly` 由 `mount-data.sh` 以只读 bind 方式提供（已移除旧 CIFS systemd `.mount` 单元，消除启动循环依赖）。
- 此前用户授权将 `xlucky` 加入 `www-data` 组，因此 `xlucky` 账号本身**并非全局只读**；日常仍应通过 Nextcloud 管理文件，避免在宿主机直接改动原始照片、版本与回收站。

### 4.4 弱电箱无显示器（Headless）冷启动加固

`xlucky` 硬件为 Intel Core i7-8565U（UHD 620）+ Legacy BIOS（AMI 5.13），此前默认图形化 GRUB（`gfxterm`）在无显示器/无 EDID 时会卡死在内核启动前。已通过纯软件配置彻底解决，**无需插 HDMI 欺骗器**，并已通过拔掉显示器后的真实远程 `sudo reboot` 冷启动验证（20 秒内 1000M 重新上线）：

- systemd 默认目标切换为 `multi-user.target`（开机不启动图形桌面 `gdm3`）。
- 屏蔽全部睡眠目标：`sleep.target`、`suspend.target`、`hibernate.target`、`hybrid-sleep.target`。
- `/etc/default/grub` 关键项：`GRUB_TERMINAL=console`、`GRUB_GFXPAYLOAD_LINUX=text`、`GRUB_TIMEOUT=2`、`GRUB_RECORDFAIL_TIMEOUT=3`、`GRUB_CMDLINE_LINUX_DEFAULT=""`（内核启动后仍正常加载 `i915` 核显驱动，不影响后续硬件转码）。
- 有线网卡 `enp2s0` 已开启 Wake-on-LAN（`Wake-on: g`，MAC `00:e0:4c:e3:0b:9e`）；无线网卡 `wlp1s0` 已通过 `nmcli radio wifi off` 关闭。

## 5. Nextcloud 容器、镜像与启动依赖

主配置：

```text
/srv/nextcloud/compose.yaml
/srv/nextcloud/.env                  # 私密，不得公开
/srv/nextcloud/nextcloud-launch
```

| Compose service / 容器 | 镜像 | 用途 |
| --- | --- | --- |
| `app` / `nextcloud-app-1` | `nextcloud-local:35.0.2-video-php8.5.12-20261026` | Apache/PHP 8.5.12，Nextcloud 35.0.2 |
| `cron` / `nextcloud-cron-1` | 同 `app` | `/cron.sh` 后台任务 |
| `db` / `nextcloud-db-1` | `mariadb:10.11`，有 digest 固定 | 数据库 |
| `redis` / `nextcloud-redis-1` | `redis:6.2-alpine`，有 digest 固定 | 缓存/锁相关服务 |
| `go-vod` / `nextcloud-go-vod-1` | `nextcloud-local/go-vod:0.7.3-nc35-php8.5.12-20261206` | Memories 视频转码 |

固定的上游镜像：

```text
mariadb:10.11@sha256:dc9dd57be7f46ad6f350c598a331d64f295899c4abac3ec5652eff831fc38a6c
redis:6.2-alpine@sha256:b362b5dff9d14d961dc3352db4776aba6a8c53ca2661d7c74ad2c121f82cdaea
```

自定义视频镜像的 Dockerfile：

```text
/srv/nextcloud/images/video/Dockerfile
/srv/nextcloud/images/video/Dockerfile.transcoder
```

它们不是官方仓库可以直接拉取的同名镜像。重建新主机前应在私有备份中保存构建上下文或导出相应镜像；只有文档中的标签不足以恢复这些镜像。

主服务使用 `restart: "on-failure:5"`。app 等待 db、redis 健康，cron/go-vod 依赖 app 启动。app/cron 通过保护入口脚本启动，不要绕过它。

### 5.1 systemd 生命周期

```text
本地存储与 udev 就绪（local-fs.target + systemd-udev-settle.service）
  └─ nextcloud-data.service（等待并挂载本机 USB 3.0 ext4 + 校验 .ncdata）
       └─ nextcloud.service（主 Compose）
            └─ nextcloud-https.service（独立 HTTPS Compose）
```

关键行为：

- `nextcloud-data.service` 已移除对网络/CIFS 的依赖，改为依赖本机存储就绪。
- `nextcloud.service`：Requires Docker 和数据单元；BindsTo 数据单元；PartOf Docker。
- `nextcloud-https.service`：Requires Docker 和 Nextcloud；PartOf Docker/Nextcloud。
- 这些是 `Type=oneshot`、`RemainAfterExit=yes`，正常显示 `active (exited)`；长期工作的实际进程在容器内。
- 启用的 systemd 单元负责开机启动；不能仅凭容器的 restart policy 推断完整开机行为。
- 停止/重启 Nextcloud 可能连带影响 HTTPS，不应把它当成无感操作。

主应用的 Compose 命令必须使用完整参数：

```bash
sudo docker compose \
  --env-file /srv/nextcloud/.env \
  -f /srv/nextcloud/compose.yaml \
  ps
```

读取配置结构时，优先 `config --quiet` 做语法检查。完整 `docker compose config` 可能展开 secret 环境变量，**不要把输出贴到聊天或提交到 GitHub**。

## 6. Nextcloud 配置优先级与 HTTPS 代理

运行中配置目录：

```text
/srv/nextcloud/html/config/
```

必须同时考虑：

- `config.php`
- 镜像/应用提供的 `*.config.php`
- `reverse-proxy.config.php`
- 历史迁移文件 `zz-migration.config.php`
- 此次新增的 `zzzz-https.config.php`

`zz-migration.config.php` **包含敏感配置**，不得因为要检查一个 URL 就整体打印它。

曾出现 `occ config:system:set overwrite.cli.url` 已成功写入主 `config.php`，但实际读取仍是旧 HTTP URL 的问题：后加载的迁移配置覆盖了它。最终新增只含下列内容的 `zzzz-https.config.php`，没有改写整个迁移文件：

```php
<?php
$CONFIG = [
    'overwrite.cli.url' => 'https://gavin-nas.dns.army:8443',
];
```

文件属主 www-data:www-data、权限 0640；已分别在 app 和 cron 容器用 `occ` 验证有效值。

### 6.1 当前关键有效设置

```text
trusted_domains 包含 gavin-nas.dns.army
trusted_proxies = ["172.19.0.10"]
forwarded_for_headers = ["HTTP_X_FORWARDED_FOR"]
overwritehost = gavin-nas.dns.army:8443
overwriteprotocol = https
overwritecondaddr = ^172\.19\.0\.10$
overwrite.cli.url = https://gavin-nas.dns.army:8443
```

历史 trusted_domains 中还保留旧域名、IP。允许某个 Host 不等于发布了相应网络入口；当前 HTTP 已由 Docker/NAT 层关闭。

条件覆盖仅对真正的 Caddy 地址生效，避免强行覆盖 Docker 内部请求。不要把 `trusted_proxies` 放宽为所有来源或整个互联网。

Apache 当前配置了 `RemoteIPHeader X-Real-IP`，且信任若干私网范围。Caddy 因而必须删除客户端伪造的 `X-Real-IP`；同时删除 `Forwarded` 和 `X-Forwarded-Port`，由 Caddy 正常生成受控的 X-Forwarded 信息。

### 6.2 历史保留策略

```text
versions_retention_obligation = disabled
trashbin_retention_obligation = disabled
activity_expire_days = 10000
```

前两项在这里表示关闭自动过期清理策略，不是禁用文件版本/回收站功能。不要为了释放空间擅自改变它们。

## 7. Photos、Memories 与视频转码

| 项目 | 版本 / 状态 |
| --- | --- |
| Photos | 8.0.0 |
| Memories | 9.0.1 |
| Preview Generator | 5.15.0 |
| FFmpeg | 7.1.5（容器包版本 `7.1.5-0+deb13u1`） |
| go-vod | 本地镜像 `0.7.3-nc35-php8.5.12-20261206`，当前健康 |
| 硬件加速 | VAAPI=false、NVENC=false；当前主要是 CPU 转码 |

关键设置：

```text
memories.vod.external = true
memories.vod.connect = go-vod:47788
memories.vod.path = /var/www/html/custom_apps/memories/bin-ext/go-vod-amd64
```

`vod.path` 不表示应在 app 里再手工启动一个服务；当前实际使用独立 go-vod 容器。

重要页面区别：

- `/apps/photos/`：原 Photos 应用。
- `/apps/photos/memories`：Photos 的回顾页面，**不是独立 Memories 应用**。
- `/apps/memories/`：独立 Memories，可使用现有转码链路。

Windows 浏览器曾对 HEVC MOV/MP4 出现“有声音、无画面”；原始文件未损坏，也没有被替换。Memories 通过 HLS/H.264 转码实现播放，Gavin 的 timelinePath 配为 `/Photos`。

2026-10-07：

- 已通过 HTTPS 完整播放一个此前有问题的约 7.6 秒 MOV：230 解码帧、0 掉帧、无播放器错误。
- go-vod 对原始数据是只读，缓存写到内置盘。
- 全量 Gavin Photos 索引的历史临时单元为 `nextcloud-memories-index-gavin-20261007.service`。
- 后续查看日志确认其成功退出，但日志注明 **2 个失败文件被跳过，可用 `--retry` 重试**；尚未逐个处理这两个文件。
- 临时单元消失、`LoadState=not-found` 不代表任务没运行；应结合 journal 判读。

不要因页面无缩略图就盲目重复全量索引；它会读取大量媒体、唤醒 USB。重试失败文件应先检查日志和 `occ memories:index --help`。

## 8. Caddy HTTPS 部署

目录与主要文件：

```text
/srv/nextcloud-https/
  compose.yaml
  Caddyfile
  bin/caddy
  certs/fullchain.pem
  certs/key.pem
  data/
  config/
  reload.sh
/etc/systemd/system/nextcloud-https.service
```

Caddy 2.11.7 为官方发布二进制，下载时使用官方 SHA512 校验清单验证。运行在本地已有的 Alpine 基础镜像中：

```text
alpine@sha256:a2d49ea686c2adfe3c992e47dc3b5e7fa6e6b5055609400dc2acaeb241c829f4
```

这里**没有安装 Caddy dynv6 DNS 插件**。先前自定义下载接口不支持该模块，因此最终选择标准 Caddy 加独立 acme.sh。

### 8.1 Caddyfile

```caddyfile
{
    auto_https off
    admin 127.0.0.1:2019
    servers {
        protocols h1 h2
    }
}

https://gavin-nas.dns.army:8443 {
    tls /certs/fullchain.pem /certs/key.pem
    header Strict-Transport-Security "max-age=15552000"
    redir /.well-known/carddav /remote.php/dav/ 301
    redir /.well-known/caldav /remote.php/dav/ 301
    reverse_proxy nextcloud-app-1:80 {
        header_up -X-Real-IP
        header_up -Forwarded
        header_up -X-Forwarded-Port
    }
}
```

`auto_https off` 只关闭 **Caddy 自动申请证书/自动重定向机制**，并不关闭上面显式配置的 TLS。证书由 acme.sh 管理。

### 8.2 容器运行约束

- UID/GID `10001:10001`，只读 root filesystem。
- `cap_drop: ALL`、`no-new-privileges:true`。
- 二进制、Caddyfile、证书目录只读挂载。
- data/config 为专用可写目录，`/tmp` 使用受限 tmpfs。
- 管理 API 只监听容器内 `127.0.0.1:2019`，没有宿主机端口发布。
- 健康检查访问内部管理 API；它只能证明 Caddy 进程正常，不能单独证明 Nextcloud/存储/公网可用。
- 日志使用 json-file，单个日志上限 10 MiB、最多 3 个文件。
- 仅 TCP、HTTP/1.1 和 HTTP/2；没有部署 HTTP/3 UDP 转发。

## 9. Let’s Encrypt 证书与自动续期

### 9.1 为什么采用 DNS-01

家庭公网 80/443 不可依赖，而且已按用户要求移除了 HTTP 入口。DNS-01 通过 dynv6 API 添加 `_acme-challenge` TXT 验证域名控制权，不要求对公网开放 80/443。

固定证书身份：`gavin-nas.dns.army`。证书不绑定某个公网 IP，DDNS 更新地址不需要重新签发证书。

最近正式证书（已于 2026-12-08 自动完成首次续期验证）：

```text
生效时间（NotBefore）：2026-12-08 20:09:01 UTC
到期时间（NotAfter） ：2027-03-08 20:09:00 UTC
Issuer：Let's Encrypt / YE2
SAN：gavin-nas.dns.army
```

未来读取 live certificate 为准。没有使用自签或 staging 证书作为正式入口。

### 9.2 文件与命令角色

| 路径 | 作用 |
| --- | --- |
| `/srv/nextcloud-https/acme/` | acme.sh 3.1.6，官方固定版本解包安装 |
| `acme-state/` | 正式 ACME 账户、域名状态和内部证书文件；含敏感信息 |
| `acme-state-staging/` | 独立测试账户/证书状态，不可用于正式服务 |
| `certificate.sh` | `issue-staging`、`issue`、`renew`、`install`、`install-with-reload` |
| `certs/fullchain.pem`、`certs/key.pem` | 通过 `--install-cert` 部署的稳定路径 |
| `reload.sh` | 检查证书链、主机名、公私钥匹配，调整权限，强制重载 Caddy |
| `secrets/dynv6-token` | DNS API 凭据；DDNS 与 ACME 共用 |
| `logs/production-issue.log` | 首次自动签发的日志，不应未经检查公开 |

证书密钥和部署证书权限为 0600，属主是 Caddy 使用的数字 UID/GID 10001。宿主机上没有同名账号时 `stat` 显示 UNKNOWN 不代表属主丢失。

初次签发使用 EC P-256、`dns_dynv6` hook、`--dnssleep 90` 和明确的 Let’s Encrypt endpoint。90 秒等待不是 DNS 全网传播的保证。

### 9.3 正常续期

```ini
# /etc/systemd/system/nextcloud-cert-renew.timer
[Unit]
Description=Daily automatic Nextcloud certificate renewal

[Timer]
OnCalendar=*-*-* 04:00:00
RandomizedDelaySec=2h
Persistent=true
Unit=nextcloud-cert-renew.service

[Install]
WantedBy=timers.target
```

对应 service 以 root 运行 `certificate.sh renew`，超时 900 秒。acme.sh 根据证书状态和 CA 的 ARI 信息决定是否实际续期；每天运行不等于每天重新签发。

2026-10-07 的手动正常检查成功，因未到期而跳过；当时计划续期时间是 `2026-12-06T23:01:04Z`，这是快照而非承诺。

### 9.4 已结束的首次部署重试

曾遇到 Let’s Encrypt 对共享注册域 `dns.army` 的 50 张/168 小时额度限制。更换本地网络或开 Trojan 无法解除这类域名额度。

相关历史文件/单元仍保留：

```text
provision.sh
issue-not-before
provision-complete
provision.lock
nextcloud-https-provision.service
nextcloud-https-provision.timer
```

首次正式部署成功后，`nextcloud-https-provision.timer` 已自动停止并禁用。**不要把这个历史引导脚本作为日常续期任务重新启用**。它不是当前所有后续变更的完整重建脚本，尤其不能代替 HTTPS-only 配置和最后的配置覆盖文件。

## 10. dynv6 DDNS 的完整运行机制

### 域名与管理入口

- **DDNS 域名：`gavin-nas.dns.army`**，zone ID：`6040363`。
- **dynv6 官方接入说明页：<https://dynv6.com/zones/6040363/instructions>**。需要使用有权管理该 zone 的 dynv6 账号登录。
- DNS 记录管理页：<https://dynv6.com/zones/6040363/records>。
- 用户访问 Nextcloud 的地址：<https://gavin-nas.dns.army:8443>。上面的 dynv6 管理页面不是 Nextcloud 入口。

官方接入说明页用于查阅可用的更新方式；这台机器实际采用本文记录的 systemd + `ddns.py` + REST API 方案。不要把页面上可能包含 Token 的个性化更新 URL、命令或截图复制到公开仓库，也不要直接用通用示例覆盖现有 VPN 直连保护。

### 10.1 运行位置和调度

它运行在 `.182` **宿主机上**，不是路由器插件、不是 Docker 容器、不是需要常驻 SSH 的终端程序。

```text
nextcloud-ddns.timer
  -> nextcloud-ddns.service
     -> /usr/bin/python3 /srv/nextcloud-https/ddns.py
        -> 检查路由和分流策略
        -> HTTPS 获取两个一致的公网 IPv4
        -> GET 当前 dynv6 zone
        -> 有变化才 PATCH ipv4address
        -> GET 验证更新结果
```

路由器仍有其独立的 ORAY/花生壳 DDNS，但 **`gavin-nas.dns.army` 不依赖 `gavin-nas.qicp.vip`**，也不是通过 HTTP 跳转或 CNAME 指向它。不要给 DNS 记录填写 `http://`、路径或端口。

### 10.2 当前 IP 查询来源

按顺序尝试：

```text
https://ip.3322.net/
https://checkip.amazonaws.com/
https://ipinfo.io/ip
```

这些服务返回请求方的公网出口 IP。Trojan 分流保证这些特定请求从家庭网络直连。

算法细节：

- 使用 Python 标准库 HTTPS，验证证书与主机名，只查询 IPv4，不采用环境中的 HTTP proxy。
- 只允许预定义站点；当前还允许 API 目标 `dynv6.com`。
- 至少两个独立来源成功且一致，才继续；如果已经观察到冲突，不用“多数票”掩盖它。
- 前两个一致时即可停止，第三个主要是备用；并非每次必须查询三个。
- 拒绝私网/非公网 IPv4，也显式拒绝上游 Trojan 的已知出口 `4.194.215.55`。
- 请求失败会记录错误；不足两个可靠来源则退出失败，不写 DNS。
- 检查允许的路由接口；VPN 过渡/失败状态拒绝更新。
- VPN 活跃时验证预期的专用直连/DNS策略存在；不再简单地一律暂停。

### 10.3 dynv6 API

```text
Zone ID：6040363
Zone name：gavin-nas.dns.army
GET/PATCH https://dynv6.com/api/v2/zones/6040363
认证：HTTP Authorization 请求头采用 Bearer 方案，凭据从 root 私有文件读取，不写入命令行
更新内容：{"ipv4address": "<检测到的家庭公网 IPv4>"}
```

调用前检查返回的 zone ID 和名字匹配。地址未变则不 PATCH；PATCH 后再 GET 确认。IPv6 尚未部署，不会借此更新 AAAA。

### 10.4 实际 systemd 定义

```ini
# /etc/systemd/system/nextcloud-ddns.service
[Unit]
Description=Update the Nextcloud hostname with the home broadband IPv4 address
Wants=network-online.target
After=network-online.target
ConditionPathExists=/srv/nextcloud-https/secrets/dynv6-token

[Service]
Type=oneshot
UMask=0077
ExecStart=/usr/bin/python3 /srv/nextcloud-https/ddns.py
TimeoutStartSec=120
NoNewPrivileges=true
PrivateTmp=true
ProtectHome=true
ProtectSystem=strict
CapabilityBoundingSet=
```

```ini
# /etc/systemd/system/nextcloud-ddns.timer
[Unit]
Description=Check the home broadband address every five minutes

[Timer]
OnBootSec=2min
OnUnitActiveSec=5min
RandomizedDelaySec=30s
Unit=nextcloud-ddns.service

[Install]
WantedBy=timers.target
```

没有显式 User 时是 root 系统服务；CapabilityBoundingSet 为空不等于使用普通用户，root 仍按文件权限读取私有配置。

这是一次性任务。service 执行成功后 `inactive (dead)` 正常；timer 应是 `active (waiting)`，且 `enabled`。

公网 IP 改变后，检测周期加 DNS 缓存传播会造成短暂不可达。Linux 主机关机/断网时不会更新，但此时 Nextcloud 本身也不在线。

### 10.5 文件清单

```text
/srv/nextcloud-https/ddns.py
/srv/nextcloud-https/vpn_policy.py
/srv/nextcloud-https/check-ddns.py
/srv/nextcloud-https/configure-ddns-routing.py
/srv/nextcloud-https/verify-ddns-vpn.sh
/srv/nextcloud-https/store-dynv6-token.py
/srv/nextcloud-https/secrets/dynv6-token
```

- `ddns.py`：生产更新程序。
- `vpn_policy.py`：预期域名/直连/DNS策略及校验，**本身不是 sing-box 配置文件**。
- `check-ddns.py`：模拟测试，覆盖错误地址、来源冲突、错误 zone、PATCH/验证及 VPN 策略，不实际改 DNS。
- `configure-ddns-routing.py`：本次受控配置变更工具，会检查所提供的旧配置 SHA256、备份、运行 sing-box check 后原子替换。它不是可以盲目重复运行的通用安装器。
- `verify-ddns-vpn.sh`：会真的开启 VPN 的验证脚本，有恢复 trap 和独立延时关闭保障；**不是只读健康检查**，需要新的执行授权。
- `store-dynv6-token.py`：隐藏输入凭据，验证只授权预期 zone，写 root 0600；已有目标文件时拒绝覆盖。

## 11. Trojan / sing-box 客户端

### 11.1 用户命令与文件

```bash
trojan-vpn on
trojan-vpn off
trojan-vpn status
trojan-vpn logs
```

`on/off` 会在需要时调用 sudo。`on` 启动服务并检查 `trojan0` 的 DNS 就绪；若未就绪会停止服务恢复普通联网。命令不改变 boot enable 状态。

```text
/usr/local/bin/trojan-vpn
/usr/local/bin/sing-box
/etc/trojan-vpn/config.json            # 含密码；绝不公开
/etc/systemd/system/trojan-vpn.service
/var/lib/trojan-vpn/
```

客户端连接现有 Azure Trojan 服务：

```text
服务器 IPv4：4.194.215.55
服务器端口：443
关联域名：gavin-happyfamily.southeastasia.cloudapp.azure.com
密码：仅保存在私有运行配置中，本文故意不包含
```

保留现有 TLS 校验及 server_name 设置，不要为了连接成功开启 insecure/跳过证书校验。此次只修改客户端分流，未修改 Azure 上游服务。

Trojan 本质上是代理协议；这里由 sing-box 的 TUN/路由/DNS 集成提供接近系统 VPN 的使用方式。

### 11.2 原有路由骨架

- TUN 名称 `trojan0`，tag `tun-in`。
- TUN 地址：`172.28.255.1/30`、`fdfe:dcba:9876::1/126`。
- auto_route、auto_redirect、strict_route 开启，dns_mode 为 hijack。
- LAN、loopback、link-local 和 Azure 上游地址等有排除规则，避免 LAN 失联/代理回环。
- 默认 outbound：`trojan-out`。
- 普通 DNS：`tunnel-dns`，通过 Trojan 访问 `1.1.1.1` 的 DoH，TLS server_name 为 `cloudflare-dns.com`，IPv4-only。
- service 使用 `Restart=on-failure`，但 **没有 enable 开机启动**。

### 11.3 为 DDNS 新增的精确分流

当前精确域名集合：

```text
ip.3322.net
checkip.amazonaws.com
ipinfo.io
dynv6.com
```

新增 outbound（2026-12-12 有线迁移后已由 `wlp1s0` 切换为 `enp2s0`）：

```json
{
  "type": "direct",
  "tag": "ddns-direct",
  "bind_interface": "enp2s0",
  "domain_resolver": "ddns-dns"
}
```

新增 DNS server：

```json
{
  "type": "https",
  "tag": "ddns-dns",
  "server": "223.5.5.5",
  "server_port": 443,
  "path": "/dns-query",
  "tls": {
    "enabled": true,
    "server_name": "dns.alidns.com"
  },
  "detour": "ddns-direct"
}
```

这些域名的 DNS 规则置于优先位置，指向 `ddns-dns`。路由开头依次是：

```json
[
  {"port": 53, "action": "hijack-dns"},
  {
    "network": "tcp",
    "port": 443,
    "action": "sniff",
    "sniffer": ["tls"],
    "timeout": "1s"
  },
  {
    "domain": ["ip.3322.net", "checkip.amazonaws.com", "ipinfo.io", "dynv6.com"],
    "action": "route",
    "outbound": "ddns-direct"
  }
]
```

之后保留原有私网直连和默认 Trojan。TLS sniff 用来在透明 TUN 流量中识别域名，并不解密 HTTPS 内容。

以上是**配置片段，不是完整可运行的 config.json**。直接覆盖现有配置会丢失密码、TLS、TUN 和其余路由设置。

仅使用 `curl --interface wlp1s0` 曾不足以绕过 sing-box 的 nftables 重定向，因此最终使用 sing-box 内部的专用 direct outbound，而不是只在调用方绑定网卡。

### 11.4 已验证行为与维护边界

2026-10-07 18:45–18:46，经用户批准临时开启 VPN：

| 检查 | 结果 |
| --- | --- |
| 普通 `https://icanhazip.com` 请求 | 返回 Azure 出口 `4.194.215.55` |
| 三个 DDNS 白名单 IP 查询 | 全部返回家庭出口 `120.245.103.202` |
| `ddns.py --check-only`，VPN 开启 | 成功，vpn_active=true |
| 实际 `nextcloud-ddns.service`，VPN 开启 | 成功；IP 未变，无需写 A 记录 |
| Google `generate_204` | HTTP 204 |
| VPN 关闭后的 DDNS | 成功，仍是家庭出口 |
| 最后状态 | VPN inactive、boot disabled；DDNS timer 启用 |

先前用 `ipv4.icanhazip.com`/`api.ipify.org` 作为直连来源不够稳定，出现超时/重置，已从当前 DDNS 白名单移除。不要把旧列表重新覆盖回来。

VPN 活跃时的安全检查读取磁盘上的预期策略，不是万能的运行态证明。修改 sing-box 文件后，要先 `sing-box check`，再在批准的维护窗口重启活跃的服务并验证。只改文件、不重载，可能导致磁盘和运行态不一致。

如果更改网卡接口（当前 `enp2s0`）、上游 VPN 地址、域名列表或 sing-box 规则顺序，需要同时检查 `vpn_policy.py` 和 `ddns.py`，不能只改其中一个。

### 11.5 旁路由透明代理容器（`side-gateway`，`192.168.1.2`）

2026-12-13 在 `xlucky` 上部署独立 Docker `macvlan` 旁路由容器 **`side-gateway`**，2026-12-14 升级为多协议架构与本地可视化面板，与宿主机 `.182` 及 Nextcloud HTTPS（8443）完全网络隔离：

- **工作目录与镜像**：`/srv/side-gateway/`（`compose.yaml`、`entrypoint.sh`、`build/Dockerfile`、`rules/*.srs`、`ui/` 内嵌 `MetaCubeXD` 静态文件与 `config.js`、`data/cache.db`、`config/config.json` 权限 `0600`）；本地构建镜像 `side-gateway/sing-box:1.14.2`（含 `with_utls` 与 `with_quic`）。
- **网络与 IP**：独立外部 Docker 网络 `lan-macvlan`（`driver=macvlan`, `parent=enp2s0`, `subnet=192.168.1.0/24`, `gateway=192.168.1.1`），容器固定 IP **`192.168.1.2`**，位于主路由 RT-BE86U 预留的静态段（DHCP 池 `192.168.1.10 ~ 1.254`），`restart: unless-stopped` 开机自启。
- **防单臂重定向与 MTU 调优**：容器内关闭 `send_redirects=0` 与 `rp_filter=0`；`tun0`（`172.19.0.1/30`）MTU 设为 **`1400`**，避免中国移动 PPPoE（1492）叠加代理隧道产生 UDP 分片。受 Linux `macvlan` 内核隔离特性影响，宿主机 `xlucky`（`.182`）无法直接访问 `.2`，保证 Nextcloud 与 DDNS 零干扰。
- **提供端口与管理界面**：
  - L3 透明网关：`tun0` + `auto_route` + `auto_redirect`（`nftables inet sing-box` prerouting）
  - 分流 DNS：`192.168.1.2:53`（UDP/TCP，全局 `strategy: ipv4_only` 防止 IPv6 绕过代理）
  - 混合 HTTP/SOCKS5 代理：`192.168.1.2:7890`（TCP，适合装有企业 VPN / GSA 的办公电脑按浏览器接入）
  - 本地 Web 控制面板与 Clash API：**`http://192.168.1.2:9090/ui/`**（挂载 `/srv/side-gateway/ui:/etc/sing-box/ui:ro`，预置 `config.js` 自动连接 `http://192.168.1.2:9090`，无外网依赖）
- **上游多协议出站与分组**（均指向 Azure 东南亚 `gavin-happyfamily.southeastasia.cloudapp.azure.com` / `4.194.215.55`）：
  - `azure-hy2-game`：`Hysteria2` UDP 443（正式 Let's Encrypt 证书，ALPN `h3`，单隧道多路复用；晚高峰实测吞吐显著优于 TCP 节点）
  - `azure-vless-reality`：`VLESS + Reality` TCP 8443（`xtls-rprx-vision` + uTLS `chrome`，抗封锁与抗 UDP 限速主力备选）
  - `trojan-out`：旧 `Trojan` TCP 443（回退保留）
  - **可切换选择组（`:9090/ui/` 持久化在 `cache.db`）**：
    - `proxy`（日常手机/电脑海外主力组）：可选 `azure-vless-reality` / `azure-hy2-game` / `trojan-out`（当前活跃 `azure-hy2-game`）
    - `ps5-game`（PS5 `192.168.1.5/32` 专用游戏组）：默认 `azure-hy2-game`，可选 `azure-vless-reality` / `trojan-out` / `direct`
- **智能分流、大包保护与加速规则**（按优先级自上而下）：
  1. **广告拦截**：`geosite-category-ads-all.srs` → DNS 与路由层直接 `reject`。
  2. **大包下载直连（保护 Azure 100 GB/月免费出站额度）**：`dl.playstation.net`、`steamcontent.com`、`dl.delivery.mp.microsoft.com`、`swcdn.apple.com`、`updates-http.cdn-apple.com` → DNS 走 `cn-dns`，路由走 `direct`。
  3. **内网与国内直连**：私网 IP、`gavin-nas.dns.army`、`gavin-happyfamily.southeastasia.cloudapp.azure.com`、`geosite-cn.srs`、`geosite-geolocation-cn.srs`、`geoip-cn.srs` → `direct`（DNS 走 AliDNS DoH `223.5.5.5`）。
  4. **PS5 专属规则**：`source_ip_cidr: ["192.168.1.5/32"]` → `ps5-game`（保留游戏 UDP 加速）。
  5. **海外浏览器 QUIC 立即拒绝**：`protocol: "quic"` 与 `network: "udp", port: 443` → `reject`（位于国内直连和 PS5 规则之后，消除 Safari/Chrome 访问 Google/YouTube 时 QUIC 卡顿回退，国内 App QUIC 与 PS5 不受影响）。
  6. **其余海外流量**：兜底走 `proxy`（DNS 走经由 `proxy` 的 Cloudflare DoH `1.1.1.1`）。
- **接入方式（默认全屋直连 `192.168.1.1`，按设备白名单 opt-in）**：
  - **方式 A（推荐，路由器免配置自动下发）**：在 RT-BE86U `/jffs/configs/dnsmasq.conf.add` 中添加 `dhcp-host=<MAC>,set:sidegw,<Name>` 并执行 `service restart_dnsmasq`，终端保持 DHCP 自动获取即可（手机需对家里 Wi-Fi 关闭随机 MAC）。
  - **方式 B（PS5 专用静态配置或路由器固定 `.5`）**：IP `192.168.1.5/24`、网关 `192.168.1.2`、DNS `192.168.1.2`（备 `192.168.1.1`）。
  - **方式 C（办公电脑仅代理端口）**：不改网关，浏览器/系统代理指向 **`192.168.1.2:7890`**，避免与企业 VPN / Global Secure Access 冲突。
- **修改配置重载注意**：`/srv/side-gateway/config/config.json` 为单文件只读挂载，修改前先 `sing-box check` 校验，替换文件后需执行 `sudo docker compose -f /srv/side-gateway/compose.yaml up -d --force-recreate` 刷新 inode 绑定。

## 12. 日常维护：建议直接使用的命令

下列为 Linux 主机内执行的命令；从其他电脑先连接：

```bash
ssh xlucky@192.168.1.182
```

### 12.1 只读巡检

```bash
systemctl show nextcloud.service nextcloud-data.service nextcloud-https.service \
  -p Id -p ActiveState -p SubState -p UnitFileState

systemctl list-timers --all nextcloud-ddns.timer nextcloud-cert-renew.timer
systemctl show nextcloud-ddns.service -p Result -p ExecMainStatus
trojan-vpn status

sudo docker compose --env-file /srv/nextcloud/.env \
  -f /srv/nextcloud/compose.yaml ps
sudo docker compose -f /srv/nextcloud-https/compose.yaml ps
sudo docker compose -f /srv/side-gateway/compose.yaml ps

findmnt /mnt/nextcloud-usb-root /mnt/nextcloud-usb-data /home/xlucky/nextcloud-readonly
sudo docker exec -u www-data nextcloud-app-1 php occ status

# 计划内安全拔出 USB 硬盘（务必使用此脚本，切勿直接断电拔盘）
sudo /usr/local/bin/nextcloud-usb-eject

# 查看旁路由日志与健康状态
sudo docker compose -f /srv/side-gateway/compose.yaml logs --tail 50 side-gateway

curl --fail --show-error --silent \
  https://gavin-nas.dns.army:8443/status.php

sudo openssl x509 -in /srv/nextcloud-https/certs/fullchain.pem \
  -noout -subject -issuer -dates -ext subjectAltName
```

不要使用 `curl -k` 证明 HTTPS 正常。主机域名 DNS 故障时，可诊断性地绕过 DNS，仍验证 TLS 主机名：

```bash
curl --fail --show-error --silent \
  --resolve gavin-nas.dns.army:8443:192.168.1.182 \
  https://gavin-nas.dns.army:8443/status.php
```

这只能验证本地 TLS/应用，不证明公网 DNS/NAT 正常。

### 12.2 日志

```bash
sudo journalctl -u nextcloud-ddns.service -n 50 --no-pager
sudo journalctl -u nextcloud-cert-renew.service -n 50 --no-pager
sudo journalctl -u nextcloud-https.service -n 50 --no-pager
sudo journalctl -u nextcloud-data.service -n 50 --no-pager
trojan-vpn logs

sudo docker compose -f /srv/nextcloud-https/compose.yaml logs --tail 50 caddy
sudo docker compose --env-file /srv/nextcloud/.env \
  -f /srv/nextcloud/compose.yaml logs --tail 50 app go-vod
```

日志可能含用户文件名、路径、IP、订单 URL 等，分享前应裁剪和脱敏。不要开启 ACME debug 后把整份日志公开。

### 12.3 DDNS 手动检查、执行、暂停

```bash
# 只读检查，不写 DNS
sudo python3 /srv/nextcloud-https/ddns.py --check-only

# 本地模拟测试，不开启 VPN、不写 DNS
sudo python3 /srv/nextcloud-https/check-ddns.py

# 立即执行一次，有变化才更新
sudo systemctl start nextcloud-ddns.service

# 暂停自动调度；已在执行的 service 不会仅因此被中断
sudo systemctl disable --now nextcloud-ddns.timer

# 恢复调度
sudo systemctl enable --now nextcloud-ddns.timer
```

修改 service/timer 后：

```bash
sudo systemctl daemon-reload
sudo systemctl restart nextcloud-ddns.timer
```

修改 Python 文件后，下次启动会加载新代码。编辑前做私有备份，同时检查配套 policy，避免生产脚本与 VPN 配置不匹配。

### 12.4 证书检查与代理重载

```bash
# 正常续期检查；未到期会跳过，不强制签发
sudo systemctl start nextcloud-cert-renew.service
sudo journalctl -u nextcloud-cert-renew.service -n 30 --no-pager

# 校验当前 Caddy 配置
sudo docker compose -f /srv/nextcloud-https/compose.yaml exec -T caddy \
  /usr/local/bin/caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile

# 检查证书及公私钥匹配后重载，不需要重启整套 Nextcloud
sudo systemctl reload nextcloud-https.service
```

禁止为了“试一下”反复 `--force` 签发；可能触发共享域名额度或失败验证限制。

### 12.5 必须重建单个 app 时

仅在已经批准变更且完成备份后：

```bash
sudo docker compose --env-file /srv/nextcloud/.env \
  -f /srv/nextcloud/compose.yaml config --quiet

sudo docker compose --env-file /srv/nextcloud/.env \
  -f /srv/nextcloud/compose.yaml up -d --no-deps \
  --wait --wait-timeout 180 app
```

此操作会短暂影响请求。升级应用镜像还需协调 cron 使用相同版本，不能机械套用“只重建 app”。升级 Nextcloud、MariaDB 或 Redis 前另做升级计划，不要直接 pull latest。

## 13. 密钥管理、备份与恢复范围

### 13.1 不得公开的文件

```text
/srv/nextcloud/.env
/srv/nextcloud/html/config/config.php
/srv/nextcloud/html/config/zz-migration.config.php
/srv/nextcloud-migration/secrets/
/srv/nextcloud-https/secrets/
/srv/nextcloud-https/acme-state/
/srv/nextcloud-https/acme-state-staging/
/srv/nextcloud-https/certs/key.pem
/srv/nextcloud-https/backups/
/etc/trojan-vpn/config.json
/srv/side-gateway/config/config.json
/srv/adguard/conf/AdGuardHome.yaml
```

尤其不要把“整个 `/srv/nextcloud-https` 打包上传 GitHub”当成部署文档交付。它包含 Token、ACME 账户密钥、TLS 私钥以及带口令的备份。

`secrets/dynv6-token` 为 root:root 0600，父目录受限；token 名称为 `nextcloud-gavin-nas-https`，授权限定到当前 zone。

### 13.2 Token 轮换原则

1. 在 dynv6 创建仅授权本 zone 的新 token，不扩大为所有 zones。
2. 暂停 DDNS 和证书续期调度，并确认相关 service 已完成，避免轮换时并发读取。
3. 在 root 私有位置备份旧凭据；不要打印旧值。
4. 使用隐藏输入方式验证新 token，再原子替换凭据文件并保持 0600/root 所有权。
5. 现有 `store-dynv6-token.py` **拒绝覆盖已有文件**；它是初次配置 helper，不能无准备地当轮换器运行。
6. 确认 DDNS 只读检查成功、正式 ACME 使用新 token；wrapper 会从同一文件导出 DYNV6_TOKEN。ACME 内部还可能保存历史账户配置，不要公开它。
7. 恢复两个 timer，再撤销旧 token。

轮换可能影响 DNS 更新和证书续期，建议作为独立维护任务，不在无授权的故障排查中顺手执行。

### 13.3 现有备份与限制

历史迁移快照和记录主要在：

```text
旧机 /var/backups/nextcloud-migration/
新机 /srv/nextcloud-migration/source-snapshot/
新机 /srv/nextcloud-migration/final-20261006/
新机 /srv/nextcloud-migration/migration-state.json
```

HTTPS/路由变更前的私有备份示例：

```text
/srv/nextcloud-https/backups/nextcloud-compose.before.yaml
/srv/nextcloud-https/backups/config.before.php
/srv/nextcloud-https/backups/config.before-canonical-https.php
/srv/nextcloud-https/backups/nextcloud-compose.before-https-only.yaml
/srv/nextcloud-https/backups/ddns.before-vpn-direct.py
/srv/nextcloud-https/backups/trojan-config.before-ddns-direct.json
/srv/nextcloud-https/backups/trojan-config.before-0c7a07e02aea.json
```

这些是历史回滚材料，**不是已经验证的持续备份制度**。一些旧 Compose/配置仍包含 HTTP 入口或旧数据库路径；恢复时必须理解差异，不能整体覆盖现状。

用户数据、数据库、应用和身份配置必须形成一致的恢复点。不要单独恢复一个很旧的数据库到当前 USB 数据上，也不要在数据库在线时直接复制 MariaDB 数据目录冒充一致备份。

### 13.4 新机器恢复的必要前提

本文不足以独立重建生产系统，还需要私有材料：

- 有效的应用配置和数据库一致性备份，以及匹配的用户数据。
- 原始 Nextcloud 身份信息及 secrets；不能用“新装同版本”替代原实例。
- SMB、数据库、Trojan、dynv6/ACME 所需凭据。
- 自定义 Nextcloud/go-vod 镜像或完整可重建的构建上下文。
- 正式 TLS 证书/私钥，或重新执行合法 DNS-01 签发的能力。
- 先恢复受保护的数据挂载，再恢复主 Compose，最后恢复 HTTPS 和 timers。

不要直接运行 `provision.sh` 假定它会完成数据库恢复、迁移或所有后续加固。

## 14. 常见故障定位

| 现象 | 优先检查 | 不要做 |
| --- | --- | --- |
| `http://...:8081` 打不开 | 这是 HTTPS-only 后的预期行为 | 不要恢复 HTTP 映射 |
| 不带 `:8443` 的域名打不开 | 公网 443 历史上不可用，使用完整 HTTPS URL | 不要认为证书出错 |
| 域名无法解析，但 `--resolve` HTTPS 正常 | dynv6 A、家庭解析器、DDNS journal、权威 DNS | 不要立刻重签证书 |
| 域名指向旧家庭 IP | `.182` 是否在线、timer 是否启用、双源是否一致、API 是否成功 | 不要把 VPN IP 手工写入 A |
| DDNS service 是 inactive | 看上次 Result/退出码及 timer 状态 | 不要为 oneshot 强加常驻循环 |
| DDNS 报策略不匹配 | sing-box 实际配置与 `vpn_policy.py` 是否一致、服务是否已重载 | 不要删掉保护检查硬写 DNS |
| VPN 开启后 IP 查询异常 | 白名单精确域名、TLS sniff、ddns-direct、直连 DoH、网卡名 | 不要只靠 curl 绑定接口 |
| HTTPS 502 | app 是否就绪、Docker network、上游名字、数据挂载、DB/Redis | 不要只重载证书 |
| 数据目录缺失 / 容器拒绝启动 | 本机 USB 3.0 连接（`lsblk` / `lsusb -t`）、UUID、`/mnt/nextcloud-usb-root` 挂载和 `.ncdata` | 不要新建空数据目录或删除保护入口 |
| 旁路由无法访问或客户端走不通 | `docker ps`、`side-gateway` 日志、主路由 DHCP 是否冲突、`send_redirects` 是否为 0、Azure `4.194.215.55:443` 连通性 | 不要把全屋默认 DHCP 网关盲目切到 `.2` |
| CLI 链接仍指向旧 HTTP | 用 occ 读取有效值，检查后加载的 config 覆盖文件 | 不要只看主 config.php |
| 视频有声音无画面 | 是否在独立 Memories；go-vod、FFmpeg、HLS、CPU 转码 | 不要批量重编码/覆盖原文件 |
| 证书续期失败 | 正式 CA endpoint、DNS API、TXT 传播、限额、reload hook | 不要用 staging 证书或 curl -k 掩盖 |

### 14.1 DNS 传播的历史问题

曾出现 dynv6 三个权威节点中一个缺失 A 的情况。2026-10-07 18:19 以后从 Azure 直接 TCP 查询三个节点均返回正确 A：

```text
95.216.144.82
159.69.43.243
5.45.100.251
```

这些是当时诊断用的节点 IP，不应写死为系统长期 DNS。此前家庭路由器 IPv4 DNS `192.168.1.1` 仍偶发 `NOERROR` 但无 A；紧接着系统正常解析和 HTTPS 又成功，尚未彻底定因。

域名已恢复并不等于免费 DNS 有 SLA。今后有故障要重新区分权威记录、缓存解析器、DDNS 进程、NAT 和应用层。

### 14.2 已知待办与已完成里程碑

**2026-12-13 已完成并实测验证的里程碑**：

- [x] 光猫华为 V271-20 改纯桥接（2.5G `LAN1`）并关闭光猫 Wi-Fi，主路由华硕 RT-BE86U 刷原版梅林 `3.0.0.6.102.9_0` 接管 PPPoE IPv4+IPv6 拨号与全屋 Wi-Fi。
- [x] 客厅 B TP-Link TL-XDR1860 改为纯二层交换机（关闭 Wi-Fi/DHCP），经 A↔B CAT5E 上联 RT-BE86U `eth2`。
- [x] `.182` 已切换有线 `enp2s0` 并在本机与 RT-BE86U 完成双重静态 IP 绑定（`00:E0:4C:E3:0B:9E -> 192.168.1.182`）。
- [x] 1.8TB USB 3.0 数据盘已物理迁移至 `xlucky` 本机直连（5000M SuperSpeed），配置 udev 热插拔与安全弹出脚本，旧机 `.114` 安全退役。
- [x] `xlucky` 完成无显示器、无 HDMI 欺骗器的弱电箱 Headless 冷启动加固，实测远程重启 20 秒恢复上线。
- [x] Let's Encrypt 证书已通过自动续期定时任务成功续期至 `2027-03-08 UTC`。
- [x] 部署隔离的 Docker `macvlan` 旁路由透明代理 `side-gateway`（`192.168.1.2`），完成国内直连 / 海外 Trojan / 去广告实测验证。
- [x] 开启 RT-BE86U 原生 WireGuard VPN Server `wgs1`（`10.6.0.1/32`，`UDP 51820`），生成 `phone`/`laptop` 双模式客户端配置（私密存放本地，不入库）。
- [x] 4TB USB 3.0 扩展盘（`/dev/sdc2`，UUID `9ef5d4ca-832a-450b-9345-26a83aa17501`）格式化为 `ext4` 并配置 `nofail` 永久挂载（`/mnt/hdd-4t`）、仅内网 IPv4 Samba SMB3 共享（`media`/`shared`）、Jellyfin 核显硬解影音库（`:8096`）以及每周日 03:30 仅备份内置 SSD 的 MariaDB 数据库与服务配置（保留 60 天，实测 6 秒完成，不重复备份 2TB 硬件 RAID 1 用户文件）。
- [x] 部署 `adguardhome`（`192.168.1.3`，`lan-macvlan`）接管全屋主 DNS（30 万+ 本地规则、并行竞速 + 乐观缓存、禁用云端 API 阻塞），RT-BE86U 下发主 `.3` + 备 `.1` 容灾并移除 IPv6 `option6:23` 旁路，同时开启 AiProtection Pro + 网页历史 + 流量分析 + DNS Director（`custom1=192.168.1.3`）并预建青少年屏蔽模板（显式豁免 PS5 与 Switch）；实测 Broadcom `HW Acceleration <Enabled>`（L2 & L3）保持全开。

- [x] **2026-12-14**：升级 `side-gateway` 对接 Azure `gavin-ubuntu` 三协议（`Hysteria2` UDP 443 + `VLESS+Reality` TCP 8443 + 旧 `Trojan` 回退），新增 `proxy` / `ps5-game` 可切换组、大包下载直连（保护 Azure 100GB/月免费出站）、海外 QUIC 拒绝与 `tun0` MTU 1400 调优，并在容器内部署本地 `MetaCubeXD` 控制面板（`http://192.168.1.2:9090/ui/`）。
- [x] **2026-12-14**：在 RT-BE86U 启用 `/jffs/configs/dnsmasq.conf.add`（`tag:lan,tag:sidegw`）按设备 MAC 自动下发旁路由网关与 DNS，已接入 `Gavin-iPhone17Pro` 与 `V2429` 测试通过，其余全屋设备保持默认直连不受影响。

**剩余待办 / 可选后续优化（不要说成已经完成）**：

- **RT-BE86U 2.4G IoT 独立 Wi-Fi（`GAVIN-IoT`）**：因 Merlin 3006.x 使用新版 SDN 多表联动架构，建议直接在路由器 Web 后台 `网络（Guest Network Pro）→ 添加 IoT 网络` 创建仅 2.4GHz 的 `GAVIN-IoT`，避免手工改底层 `sdn_rl` 影响现有 `TP-LINK_GAVIN`。
- **青少年设备绑定**：拿到青少年手机/平板/电脑的 MAC 与固定 IP 后，在 RT-BE86U `AiProtection → 家长控制 → 网页与 App 过滤器` 勾选成人+游戏、在 `LAN → DNS Director` 锁定 `Custom 1 (192.168.1.3)`，并将 AdGuard Home 中 `Teen-Template` 的占位 IP `192.168.1.9` 替换为该设备 IP（PS5 与 Switch 勿加入）。
- **PS5 接入路由器自动名单**：待获取 PS5 网卡 MAC 后，可直接在 `/jffs/configs/dnsmasq.conf.add` 添加固定 `192.168.1.5` + `set:sidegw`，实现 PS5 零配置开机自动加速。
- `/srv/side-gateway/rules/*.srs` 规则集目前为静态下载，尚未配置自动定期更新任务。
- 全屋单路由 Wi-Fi 信号尚未在次卧 C / 主卧 D / 书房 E / 客卧工作间 F 完成逐房测速（若弱覆盖，再评估是否购置副路由组有线回程 AiMesh，A↔D 预埋网线水晶头待做）。
- Memories 全量索引跳过的 2 个失败文件尚未逐项处理。
- 失败会进入 journal/systemd 状态；未配置邮件、短信或即时消息告警。

## 15. 迁移历史：仅用于理解，不可直接执行

旧主机原先运行 ARM64 Nextcloud 18.0.4；后经阶段交接和逐个主要版本升级到 Nextcloud 35（当前 35.0.2）。用户选择 Docker Compose，而非 Kubernetes。

旧交接文件：

```text
/home/xlucky/nextcloud-migration-handoff.md
/srv/nextcloud-migration/HANDOFF.md
```

其中部分内容停留在 Nextcloud 18.0.14 阶段，不是当前运行状态。以本文件的复核时间和主机实际状态为准。

迁移时重点保留账号、分享、评论、通讯录、活动、版本和回收站。历史基线曾包括 3 个用户、8 个分享、49 条评论、3 个联系人、978 个版本文件和 2533 个回收站文件。

这些是**历史迁移检查点**，不是现在必须完全相等的计数；用户后续使用会使数据变化。不能仅因为今天不同就判定迁移失败，也不能未经核对宣称新一轮完整一致性审计已完成。

## 16. 文件指纹与来源

以下为 2026-10-07 初始基线的 SHA256 记录（其中 `ddns.py` 与 `vpn_policy.py` 已于 2026-12-12 有线迁移时由 `wlp1s0` 更新为 `enp2s0`，其余核心文件保持原框架；实际巡检以服务器实时状态为准）：

| `/srv/nextcloud-https/` 内文件 | SHA256 |
| --- | --- |
| `ddns.py` | `f4ac9002807c107003778c03fcf06e5c8316581504836c060da2694753fc31f3` |
| `vpn_policy.py` | `e9547efeda177f308217e12a92eb7760fbc862129b3197870da60ae717669b8d` |
| `certificate.sh` | `4bc40c3aae0207c735abc5e783f2bca6f60fd8d2653bd39e350b5f038a8ed5e9` |
| `reload.sh` | `c9b02217f37c85ab148cfe649a6a059b3c681b98eced8975aefca7e2ce856f7e` |
| `Caddyfile` | `356d59eb18cb9784844adc1101fab5f93184fca3183c33fc206d9e08656b2e0a` |
| `compose.yaml` | `db160018f981ed26bec760baa87df90bcec20cbea5926f49bae18b0e115286c8` |

官方参考：

- Nextcloud 反向代理：<https://docs.nextcloud.com/server/latest/admin_manual/configuration_server/reverse_proxy_configuration.html>
- dynv6 API：<https://dynv6.github.io/api-spec/>
- acme.sh：<https://github.com/acmesh-official/acme.sh>
- Caddy：<https://github.com/caddyserver/caddy>
- sing-box route action：<https://sing-box.sagernet.org/configuration/route/rule_action/>
- Let’s Encrypt 限额：<https://letsencrypt.org/docs/rate-limits/>

## 17. 建议给新 LLM session 的开场任务

> 请先阅读 `nas/HAPPY-FAMILY-DEPLOYMENT.md`，把它作为 2026-12-13（Stage 8 后）的部署快照而非实时事实。
>
> 先做只读检查并报告与文档的差异：RT-BE86U 拨号、端口转发、WireGuard `wgs1`、DHCP DNS（主 `.3` 备 `.1`）、Broadcom `fc status` 硬件加速（必须保持 `<Enabled>`）、Nextcloud 版本与 maintenance/needsDbUpgrade、双 USB 3.0 盘挂载（1.8TB `/mnt/nextcloud-usb-root` 与 4TB `/mnt/hdd-4t`）、Docker 全部 9 个容器（Nextcloud 6 个 + `side-gateway` + `adguardhome` + `jellyfin`）、Samba IPv4-only 监听、HTTPS 证书有效期、DDNS/续期/备份 timers 和宿主机 `trojan-vpn` 状态。
>
> 不要输出任何凭据（路由器密码、PPPoE、`.env`、Trojan/sing-box/WireGuard/AdGuard Home 配置、dynv6 token），不要恢复 HTTP，不要重跑历史迁移，不要恢复旧 `.114` SMB 挂载，不要删除卷或修改原始媒体，不要开启 AdGuard Home 云端 `safebrowsing`/`parental`（国内会阻塞 DNS），不要对 PS5/Switch 施加游戏屏蔽，不要把全屋默认 DHCP 网关擅自改到 `192.168.1.2`，也不要将 `xlucky` GRUB 改回图形模式。
>
> 最后只执行本次用户明确要求的变更，验证结果，更新本文件的状态日期、相关章节和待办事项；不要把历史检查结果写成新的实测结果。

---

维护本文时，优先更新“当前配置/拓扑/服务与 IP/待办/复核日期”，保留有用的故障背景。不要把调试过程中的临时地址或任何凭据写入公开仓库。