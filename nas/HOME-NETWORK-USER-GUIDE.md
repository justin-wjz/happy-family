# 家庭网络日常使用手册

> **适用环境**：华硕 RT-BE86U 主路由（`192.168.1.1`）+ Ubuntu NAS `xlucky`（`192.168.1.182`）+ 旁路由 `side-gateway`（`192.168.1.2`）+ 全屋去广告 DNS `adguardhome`（`192.168.1.3`）  
> **最后更新**：2026-12-14  
> **安全提示**：本文档面向日常使用，不含任何密码、私钥或节点凭据。详细底层运维与 LLM 交接见 `HAPPY-FAMILY-DEPLOYMENT.md`，性能调研与优化路线见 `HOME-NETWORK-AUDIT-REPORT.md`。

---

## 1. 全屋常用入口一览

| 服务 | 局域网地址（家中 Wi-Fi / WireGuard） | 公网直连地址 | 用途说明 |
| --- | --- | --- | --- |
| **旁路由控制面板** | `http://192.168.1.2:9090/ui/` | 仅内网 / VPN | 可视化测速、一键切换海外节点（`MetaCubeXD`，自动连接） |
| **全屋去广告 DNS** | `http://192.168.1.3` | 仅内网 / VPN | AdGuard Home：查看全屋访问日志、广告拦截与青少年过滤 |
| **华硕主路由后台** | `http://192.168.1.1` / `https://192.168.1.1:8443` | 仅内网 / VPN | Wi-Fi、在线设备、AiProtection 家长控制、WireGuard VPN |
| **Nextcloud 家庭云盘** | `https://gavin-nas.dns.army:8443` | `https://gavin-nas.dns.army:8443` | 照片（Memories）、家庭文件同步备份（公网直连，无需 VPN） |
| **Jellyfin 家庭影院** | `http://192.168.1.182:8096` | 仅内网 / VPN | 电影、剧集、家庭视频点播（Intel UHD 620 硬件转码） |
| **NAS 文件共享 (SMB3)** | `\\192.168.1.182\media` / `\shared` | 仅内网 / VPN | Windows/Mac 拷贝电影到 4TB 硬盘或家庭临时文件共享 |

---

## 2. 旁路由智能分流（手机 / 电脑 / PS5）

家里网络采用**按设备白名单（opt-in）**策略：
- **未加入白名单的所有家庭设备**：默认直接走主路由 `192.168.1.1` + AdGuard `192.168.1.3`，国内满速、零额外跳点；
- **接入旁路由的设备**：自动按规则分流——**国内网站、微信/抖音、大文件下载全部走本地宽带直连**，仅**海外流量**走新加坡 Azure 节点，同时拦截广告。

### 2.1 控制面板使用（`http://192.168.1.2:9090/ui/`）

手机或电脑打开 `http://192.168.1.2:9090/ui/` 即可自动连上控制面板（左下角地球图标可切换简体中文），进入左侧 **Proxies（代理）** 页面：

#### 三个分组分别代表什么？
| 分组名 | 作用范围 | 日常怎么用 |
| --- | --- | --- |
| **`proxy`** | 所有接入旁路由的**手机、电脑**海外流量 | **平时换节点只点这里** |
| **`ps5-game`** | 固定 IP **`192.168.1.5`（PS5）** 海外联机与商店流量 | 可与手机分开选节点；不想加速时直接点 `direct` |
| **`GLOBAL`** | 内核自带全局组 | 左下角处于 `Rule`（规则分流）模式时**完全不生效**，平时无需理会 |

#### 怎么看哪个节点更快、更稳？
1. 点击顶部 **Test All Groups**（闪电图标）**连续测 2~3 次**：选 **ms 更低且数值波动更小** 的节点（出现 `Timeout` 表示当前协议丢包/限速严重）。
2. 结合真实速率判断（切到左侧 **Overview** 看实时下行速度）：

| 节点 | 协议 | 特点与推荐场景 |
| --- | --- | --- |
| **`azure-hy2-game`** | Hysteria2 (UDP 443) | **默认首选**：单连接多路复用、极抗中国移动晚高峰丢包（高峰吞吐通常比 TCP 快数倍） |
| **`azure-vless-reality`** | VLESS + Reality (TCP 8443) | **最佳备选**：伪装度最高、完全不怕 UDP 限速；若某晚移动限速 UDP 导致 Hysteria2 转圈或超时，一键切到这里 |
| **`trojan-out`** | 旧 Trojan (TCP 443) | 过渡期兜底回退节点 |

> **Azure 100 GB/月免费出站流量保护**：已内置大包下载直连规则，`dl.playstation.net`（PSN 游戏下载）、`steamcontent.com`（Steam）、Windows Update 与 Apple 系统更新均**自动走本地宽带直连**，不消耗 Azure 免费流量额度。

---

### 2.2 设备接入旁路由的 3 种方式

#### 方式 A：路由器按设备自动下发（最省心，推荐手机/个人电脑/PS5）
设备保持默认的 **自动获取 IP（DHCP）**，只要加入主路由 RT-BE86U 白名单，连上家里 Wi-Fi 或插上网线即自动生效：
- **当前已在白名单中的设备**：`Gavin-iPhone17Pro`、`Vivo-V2429`
- **手机端唯一前提**：在家里 Wi-Fi `TP-LINK_GAVIN` 详情页关闭一次“随机 MAC”（iPhone 叫**私有无线局域网地址 → 关闭**；Android 叫**隐私 → 使用设备 MAC**），否则换 MAC 后路由器无法识别。
- **在路由器上增删白名单设备**（SSH 登录 `gavinadmin@192.168.1.1`）：
  ```sh
  vi /jffs/configs/dnsmasq.conf.add
  # 新增一行（普通设备）:
  #   dhcp-host=AA:BB:CC:DD:EE:FF,set:sidegw,DeviceName
  # 新增一行（PS5 固定 .5 自动走 ps5-game）:
  #   dhcp-host=AA:BB:CC:DD:EE:FF,set:sidegw,192.168.1.5,PS5
  service restart_dnsmasq
  ```
  修改后，目标设备**断开重连一次 Wi-Fi** 立即生效；删除对应行再重载即可恢复默认直连。

#### 方式 B：PS5 游戏加速（固定 IP `192.168.1.5`）
如需在 PS5 本机直接设置（或以后把 PS5 MAC 加入上方路由器白名单实现零配置）：
- 路径：**设定 → 网络 → 设定 → 设定互联网连接 → 有线 LAN → Options → 高级设定**
  - **IPv4 地址**：`192.168.1.5`（必须为 `.5` 才会命中 `ps5-game` 分组；位于路由器 DHCP 池 `.10~.254` 之外，不会冲突）
  - **子网掩码**：`255.255.255.0`
  - **默认网关**：`192.168.1.2`
  - **主 DNS**：`192.168.1.2`（次 DNS：`192.168.1.1`）
  - **代理服务器**：不使用

#### 方式 C：办公电脑安全接入（不干扰公司 VPN / Global Secure Access）
装有企业 VPN 或 Microsoft Global Secure Access 的工作电脑，**建议不要加入路由器透明旁路由白名单**，按需使用代理端口即可：
- **浏览器扩展（ZeroOmega / SwitchyOmega）或系统代理**：填入 **`192.168.1.2`**，端口 **`7890`**（同时支持 HTTP 与 SOCKS5）。不用时一键关闭，零副作用。

---

## 3. 家庭影音（Jellyfin + SMB 共享）

- **观看入口**：浏览器或手机/电视 App 访问 **`http://192.168.1.182:8096`**（已启用 Intel UHD 620 核显硬解）。
- **如何添加影片**：在 Windows 资源管理器打开 `\\192.168.1.182\media`（macOS 用 `smb://192.168.1.182/media`）：
  - `movies/` → **电影**库
  - `tv/` → **剧集**库
  - `family/` → **家庭视频 / 学习视频**库（已关闭在线刮削，最适合个人视频、课程录像、家庭拍摄素材）
- **新影片没立刻出现时**：在 Jellyfin 后台点击 **控制台 → 媒体库 → 扫描所有媒体库** 即可刷新。
- **关于元数据刮削**：电影/剧集库默认尝试从 TMDB 拉取海报与简介；因国内直连 TMDB 偶发超时，个人/学习视频建议直接放进 `family/` 目录。

---

## 4. 家庭云盘与自动备份（Nextcloud）

- **访问入口**：`https://gavin-nas.dns.army:8443`（手机 Nextcloud / Memories App、电脑网页均使用此地址，家庭内网与外网通用）。
- **数据安全机制**：
  - 1.8TB 用户文件盘本身为硬件 **RAID 1 双盘镜像**，避免重复拷贝占空间；
  - 系统每周日凌晨 `03:30` 自动将内置 SSD 上的 **MariaDB 数据库与核心服务配置**备份到 4TB 扩展盘 `/mnt/hdd-4t/backups/`，自动保留 60 天。
- **拔出 USB 硬盘前必做（严禁直接断电拔盘）**：
  - 拔 1.8TB Nextcloud 生产盘：`ssh xlucky@192.168.1.182` 后运行 `sudo /usr/local/bin/nextcloud-usb-eject`
  - 拔 4TB 影音/备份盘：运行 `sudo /usr/local/sbin/hdd-4t-safe-eject.sh`

---

## 5. 从外网远程连接回家（手机 & PC 详细步骤）

家庭网络对外仅开放两个强加密入口，共用动态域名 **`gavin-nas.dns.army`**（由 NAS `nextcloud-ddns.timer` 每 5 分钟自动更新公网 IPv4，宽带重拨换 IP 后无需修改任何客户端配置）：

| 通道 | 公网入口 | 适用场景 | 是否需开 VPN |
| --- | --- | --- | :---: |
| **方式一：Nextcloud HTTPS 直连** | `https://gavin-nas.dns.army:8443` | 手机自动备份照片、Memories 看相册、随手读写云盘文档 | **不需要**（开箱直连） |
| **方式二：WireGuard VPN 回家** | `gavin-nas.dns.army:51820` (UDP) | 看 Jellyfin 影视、读写 SMB 共享盘、开路由器/AdGuard/旁路由面板、SSH 运维、公共 Wi-Fi 安全上网 | **需要**（一键开关） |

### 5.1 WireGuard 客户端配置与两种模式

客户端 `.conf` 文件已离线保存在个人电脑本地安全目录（**切勿上传至 GitHub 或公网明文云盘**），包含两种模式与两个预配设备：
- **设备分配（一机一 IP，不可同账号同时在线）**：`phone`（`10.6.0.2/32`）、`laptop`（`10.6.0.3/32`）。若需多台手机同时远程回家，需在 RT-BE86U 后台新建独立客户端（如 `10.6.0.4/32`）。
- **`*-lan-only.conf`（仅回家分流，日常首选）**：`AllowedIPs = 192.168.1.0/24, 10.6.0.0/24`。仅访问家里设备走隧道，其他流量继续走当地 5G/Wi-Fi，**速度快、省电、不冲突公司 VPN**。
- **`*-full.conf`（全局回流，公共 Wi-Fi 备用）**：`AllowedIPs = 0.0.0.0/0, ::/0`。所有流量加密回流到家里宽带出去（同步享受 AdGuard 去广告），适合酒店、机场、咖啡厅等陌生 Wi-Fi。
- **注意**：优先导入离线 `.conf` 文件（其 `Endpoint` 已设为动态域名 `gavin-nas.dns.army:51820`），避免直接扫码导入带旧固定 IP 的默认配置。

### 5.2 手机端配置步骤（iPhone / Android）

1. **只备份照片 / 查文档（免 VPN）**：安装官方 **Nextcloud** App → 服务器填 `https://gavin-nas.dns.army:8443` → 登录后开启 **自动上传（Auto Upload）**。
2. **连回家访问全部内网服务（WireGuard）**：
   - **安装客户端**：Android 从官网/Google Play 安装官方 **WireGuard**；iPhone 从外区 App Store 安装官方 **WireGuard**（或使用支持 WireGuard 协议的客户端导入同一份 `.conf`）。
   - **传输与导入**：在家连着家庭 Wi-Fi，通过数据线、AirDrop / Nearby Share 或 Nextcloud 私人目录将 `phone-lan-only.conf`（按需加 `phone-full.conf`）传到手机，打开 WireGuard 点 **`+` → 从文件或压缩包创建** 导入（导入后删除中转副本）。
   - **连接与验证**：**关闭手机 Wi-Fi 切到 4G/5G 蜂窝网络**，打开隧道开关；进入隧道详情看到 **`最新握手时间（Latest handshake）`** 为几秒前且 **已接收（RX）** 有流量即成功。
   - **连回家后的手机用法**：
     - **看电影**：Jellyfin / Swiftfin / Infuse App，服务器填 `http://192.168.1.182:8096`（外网自动硬件降码率流畅播放）。
     - **看 SMB 共享盘**：iPhone「文件」App → 连接服务器 → `smb://192.168.1.182`（访问 `media` / `shared`）。
     - **管设备**：手机浏览器打开 `https://192.168.1.1:8443`（主路由）、`http://192.168.1.2:9090/ui/`（旁路由面板）、`http://192.168.1.3`（AdGuard）。

### 5.3 PC 端配置步骤（Windows / macOS）

1. **只读写网盘（免 VPN）**：浏览器打开 `https://gavin-nas.dns.army:8443`（相册时间线 `/apps/memories/`），或安装 **Nextcloud Desktop Client** 做目录自动同步。
2. **接入家里全内网（WireGuard）**：
   - **安装客户端**：Windows 从 [wireguard.com/install](https://www.wireguard.com/install/) 下载安装；macOS 从 Mac App Store 安装官方 **WireGuard**。
   - **导入并连接**：点击 **从文件导入隧道** 导入 `laptop-lan-only.conf`（与备用的 `laptop-full.conf`）；外出连上手机热点或外部 Wi-Fi 后点击 **连接（Activate）**，出现绿色状态与 **最新握手时间** 即通。
   - **连回家后的电脑用法**：
     - **读写 SMB3 共享盘**：Windows 按 `Win + R` 输入 `\\192.168.1.182\media` 或 `\shared`（可映射网络驱动器）；macOS 访达 `Cmd + K` 输入 `smb://192.168.1.182/media`。
     - **看影视 / 管服务**：浏览器访问 `http://192.168.1.182:8096`（Jellyfin）、`https://192.168.1.1:8443`（路由）、`http://192.168.1.3`（AdGuard）、`http://192.168.1.2:9090/ui/`（旁路由面板）。
     - **远程 SSH 运维**：`ssh xlucky@192.168.1.182`、`ssh gavinadmin@192.168.1.1`。
     - **外网借用家里旁路由（可选）**：连上 WireGuard 后，在浏览器/应用里设置代理 `192.168.1.2:7890`（HTTP/SOCKS5）。
   - **办公电脑防冲突提示**：同时开启公司 **Global Secure Access / 企业 VPN** 时，只使用 `laptop-lan-only`；如公司内网域名解析变慢，在 WireGuard 中编辑该隧道删掉 `DNS = 192.168.1.1` 一行保存即可。

### 5.4 远程测试与排障要点
- **切勿在自家 Wi-Fi 下测试 WireGuard**（同网段路由/NAT 回流会冲突）：请用手机 **4G/5G 蜂窝网络**，电脑连 **手机 5G 热点** 验证。
- **握手超时（RX = 0 B）**：① 宽带刚换公网 IP 时等待最多 5 分钟让 DDNS 自动刷新；② 部分公司/酒店 Wi-Fi 封禁 `UDP 51820`，切手机 5G 热点即可确认。
- **安全红线**：切勿在路由器上直接映射 Jellyfin (`8096`)、Samba (`445`)、SSH (`22`)、AdGuard (`80`) 或路由管理口到公网，所有内网服务始终通过 WireGuard 访问。

---

## 6. 常见故障快速处理

| 现象 | 快速排查与解决 |
| --- | --- |
| **海外网站变慢或 YouTube 转圈** | 打开 `http://192.168.1.2:9090/ui/` → **Proxies** → 点 **Test All Groups** → 在 `proxy` 组切换 `azure-hy2-game` ↔ `azure-vless-reality` |
| **手机加入白名单后未生效** | 检查手机对 `TP-LINK_GAVIN` 是否关闭了“随机 MAC”，然后开关一次飞行模式（3 秒）重拿 DHCP；确认 Wi-Fi 详情里路由器和 DNS 显示为 `192.168.1.2` |
| **某台白名单手机临时想彻底退出旁路由** | 临时应急：手机 Wi-Fi 改手动网关 `192.168.1.1`、DNS `192.168.1.3`；长期退出：在路由器 `/jffs/configs/dnsmasq.conf.add` 删除该行并 `service restart_dnsmasq` |
| **NAS 重启/断电期间上网情况** | 未进旁路由白名单的设备**完全不受影响**（AdGuard 断连时自动降级到备用 DNS `192.168.1.1`）；白名单设备待 NAS 约 20 秒冷启动恢复后自动连通 |
| **公网突然连不上 Nextcloud / WireGuard** | 家宽 PPPoE 重拨换了公网 IP，等待最多 5 分钟 DDNS 自动刷新；若持续不通，检查家庭宽带拨号状态 |
