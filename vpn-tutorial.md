# 自建 VPN 完整教程（2027 年版 · 小白照做版）

> 更新：2027-01-01。上一版太薄已作废，这一版每一步写清：填什么、敲什么、看到什么算成功。
> 仅供个人学习自用，遵守所在地法律法规，不分享、不转售，节点链接和密钥不外发。
> 全程约 20–40 分钟。你需要：一台海外 VPS、一台能 SSH 的电脑、手机。域名可选。

## 先看懂全貌

```
你的手机/电脑 ──加密隧道──> 你自己的海外 VPS ──> 目标网站
```

- 主力 VLESS + REALITY：TCP 443，借真实网站 TLS 握手伪装，不需要域名和证书。
- 备用 Hysteria2：UDP/QUIC，弱网晚高峰往往更快，需要 TLS 证书（自签或域名证书）。
- 两条路线二选一，不要同机都装：路线 A 3X-UI 面板（推荐小白）；路线 B fscarmen/sing-box 一键脚本。
- 搭完得到 vless:// / hysteria2:// 节点链接或订阅链接，导入客户端即可。

## 第 1 步：选服务器

1 核 / 1GB / 10GB 足够。系统选 Debian 12（Ubuntu 24.04 也可）。机房优先离你近、线路优化的（如洛杉矶 CN2 GIA / Premium）。

> 推广披露：下面链接含联盟参数，你下单我可能得佣金，你的价格不变。库存价格以下单页为准。全部套餐：https://myy520.github.io/vps-radar/

| 选项 | 价格（2027-01-01 核查） | 状态 | 链接 |
|---|---|---|---|
| RackNerd 1GB KVM | $21.99/年 | 有货 | https://www.racknerd.com/aff.php?aff=23124 |
| 搬瓦工 Basic | $52.99/6 个月起 | 有货 | https://bandwagonhost.com/aff.php?aff=86747 |
| DMIT 洛杉矶 Premium TINY | $11.90/月 | 缺货盯补货 | https://www.dmit.io/aff.php?aff=32996 |

下单注意：镜像选 Debian 12；记下 IP、root 密码、SSH 端口（一般 22）；状态 Active 后再往下。
预期结果：手里有 IP + root 密码。

## 第 2 步：SSH 登录

Windows 按 Win+R 输入 powershell；macOS 打开终端。执行（IP 换成你的）：

    ssh root@1.2.3.4

首次问 yes/no 输入 yes。输密码时屏幕不显示字符，正常，输完回车。
预期结果：看到 root@hostname:~# 提示符。之后命令都在这个窗口敲。
登不上查：IP 抄错、服务未 Running、密码带空格、SSH 端口非 22 时用 ssh -p 端口 root@IP。

## 第 3 步：系统更新与 BBR

逐条执行，等跑完再下一条：

    apt update
    apt upgrade -y
    apt install -y curl wget socat ufw

upgrade 中途弹配置确认选默认。装完开 BBR：

    echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
    echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
    sysctl -p
    sysctl net.ipv4.tcp_congestion_control

预期结果：最后一行输出 bbr。

## 第 4 步：路线 A —— 3X-UI 面板（推荐小白）

开源面板 GPL-3.0，约 5.2 万 star，网页管理 Xray-core。官方仓库 https://github.com/MHSanaei/3x-ui

### 4.1 安装

打开官方仓库，复制 README 里 Quick Start 一节的那条安装命令，粘贴到 SSH 窗口回车（2027-01-01 实开核验：该命令下载并运行仓库 master 分支的 install.sh；想先审脚本，可先在仓库里点开 install.sh 通读）。
安装提问这样答：数据库选默认 SQLite 直接回车；其余一路回车默认。
预期结果：结束时打印 Username / Password / Port / WebBasePath / Access URL。
立刻抄到记事本：用户名、密码、端口、访问路径。丢了在 SSH 敲 x-ui 打开菜单可查看或重置（官方 README 写明）。

### 4.2 放行端口

把 2053 换成你的面板端口：

    ufw allow 22/tcp
    ufw allow 2053/tcp
    ufw allow 443/tcp
    ufw allow 443/udp
    ufw --force enable
    ufw status

预期结果：status 列出几条 ALLOW。SSH 端口非 22 时第一条改你的端口再 enable，否则锁自己。商家后台若有云防火墙，同样放行这些端口。

### 4.3 登录面板

浏览器打开 Access URL，输入用户名密码。右上角可切简体中文。
预期结果：进入首页，Xray 状态运行中。建议在面板设置改强密码并存好。

### 4.4 添加主力入站 VLESS + REALITY

入站列表 → 添加入站，逐项填：

| 项目 | 填什么 | 说明 |
|---|---|---|
| 备注 | REALITY-443 | 自己认得出即可 |
| 协议 | vless | 下拉选 |
| 监听 IP | 留空 | 监听全部 |
| 端口 | 443 | 被占用换 8443 并 ufw 放行 |
| 传输 | tcp (Raw) | 默认 |
| 安全 | reality | 选了才出现下面设置 |
| Dest | www.microsoft.com:443 | 借用真实站，须支持 TLS1.3+HTTP/2；也可 www.apple.com:443 |
| SNI/ServerNames | www.microsoft.com | 与 Dest 域名一致 |
| 公钥/私钥 | 点生成 | 不要手改，私钥只留服务器 |
| ShortId | 默认/点生成 | 保持默认 |

添加客户端：备注 myphone；UUID 自动生成不改；Flow 选 xtls-rprx-vision；流量到期留空不限。点创建。
预期结果：入站列表出现 REALITY-443，启用，端口 443。

### 4.5 添加备用入站 Hysteria2

添加入站：备注 HY2-443；协议 hysteria（Hysteria2）；端口 443（UDP，与 TCP 443 不冲突）；证书无域名选面板自签生成，有域名按第 6 步填路径；混淆 obfs 可选，开启记下密码；添加客户端备注 myphone，密码自动生成不改。保存。确认已放行 443/udp。
自签代价：客户端要开跳过证书验证，见第 7 步。

### 4.6 导出链接

入站列表点分享/二维码图标，复制 vless:// 主力链接与 hysteria2:// 备用链接；或用面板订阅功能拿订阅链接一次导入全部。
预期结果：链接存记事本。含密钥，不要外发截图。

## 第 5 步：路线 B —— sing-box 一键脚本（与路线 A 二选一）

fscarmen/sing-box，GPL-3.0，约 6200 star，2026-12 仍更新。官方仓库 https://github.com/fscarmen/sing-box
特点（仓库 README 核验）：多协议可选、无需域名、生成多客户端订阅、自定义端口。

### 5.1 交互安装（推荐，跟着问答选）

打开仓库，复制 README 第 3 节「Sing-box for VPS 运行脚本」里首次运行的那条命令，粘贴到 SSH 回车（2027-01-01 实开核验）。
问答这样选：
1. 语言：选中文。
2. 协议：多选只勾 Reality（XTLS）+ Hysteria2 两个就够；全选会开一堆端口，没必要。参数表里 b=XTLS+reality、c=hysteria2。
3. 起始端口：回车默认，或填 443 起（注意别和已有服务冲突）。
4. 服务器地址：填你的 VPS 公网 IP（脚本一般自动识别，核对无误回车）。
5. 订阅：开启（默认），后面导入客户端省事。
6. Argo 隧道、CDN、WARP 等进阶项：小白全部选否/回车跳过。

预期结果：安装结束打印节点列表与订阅链接（分客户端：Mihomo / V2rayN / Shadowrocket / sing-box 等）。整段复制存记事本。
再次运行敲 sb 打开菜单；sb -n 显示节点；sb -d 改参数；sb -v 升级；sb -u 卸载（仓库参数表核验）。

### 5.2 无交互极速安装（可选）

仓库 README 第 4 节方式 1：中文快速安装命令加 -l 参数，一条命令自动补全参数装全部协议。快但端口多、配置不透明，小白优先 5.1。
进阶传参示例（只装 Reality+Hysteria2）：在首次运行命令后加参数 --LANGUAGE c --CHOOSE_PROTOCOLS bc --SUBSCRIBE true（参数含义见仓库参数说明表，2027-01-01 核验）。

### 5.3 放行端口

脚本一般自动处理防火墙；若客户端连不上，按节点列表里的端口逐个放行，例如：

    ufw allow 443/tcp
    ufw allow 443/udp
    ufw status

商家云防火墙同样放行。

## 第 6 步：域名与证书（可选，Hysteria2 用真证书时做）

REALITY 不需要域名证书。只有 Hysteria2/TUIC 想用真证书（免客户端跳过验证）才做这步。
前提：你有一个域名，能改 DNS 解析。

1. DNS 加一条 A 记录：主机名 vpn，指向 VPS IP。等几分钟生效，本地 ping vpn.你的域名 能解析到 VPS IP 再继续。
2. 安装 acme.sh（官方仓库 https://github.com/acmesh-official/acme.sh ，README 核验）：

    curl https://get.acme.sh | sh -s email=你的邮箱@example.com

   装完关闭 SSH 重连，让 acme.sh 别名生效（官方说明）。
3. 申请证书（standalone 模式会临时占用 80 端口，先确保 80 没被占用并放行）：

    ufw allow 80/tcp
    ~/.acme.sh/acme.sh --issue -d vpn.你的域名 --standalone

   预期结果：输出 Cert success，证书在 ~/.acme.sh/vpn.你的域名/ 下。
4. 安装证书到固定路径（官方要求用 --install-cert 拷贝，不要直接引用 ~/.acme.sh 内部文件）：

    mkdir -p /etc/vpn-cert
    ~/.acme.sh/acme.sh --install-cert -d vpn.你的域名 --key-file /etc/vpn-cert/key.pem --fullchain-file /etc/vpn-cert/fullchain.pem

5. 回到 3X-UI 的 Hysteria2 入站，证书路径填 /etc/vpn-cert/fullchain.pem，私钥填 /etc/vpn-cert/key.pem，SNI 填 vpn.你的域名，保存重启入站。客户端导入时域名用 vpn.你的域名，不再需要跳过验证。
6. 续期：acme.sh 自动加了每日 cron 检查续期（官方说明），不用管；续期后若面板没自动加载，重启一次入站。

## 第 7 步：四端客户端导入

通用原则：优先导入订阅链接（改配置后客户端刷新即可）；没有订阅就逐条导入节点链接。导入后先选 REALITY 节点测试，再测 Hysteria2。

### iOS（Shadowrocket / sing-box）
1. Shadowrocket：右上角 + → 类型选 Subscribe 粘贴订阅链接保存；或直接复制节点链接，打开 App 会提示从剪贴板导入，点确定。
2. 自签 Hysteria2 节点：点节点右侧 i → 打开「允许不安全 / Allow Insecure」。
3. 回首页选中节点，打开顶部开关，系统弹 VPN 权限点允许。
预期：状态栏出现 VPN 图标，浏览器打开 ip 查询站显示 VPS 的 IP 与所在地。

### Android（v2rayNG / NekoBox）
1. v2rayNG：右上角 + → 从剪贴板导入（先复制节点链接）；订阅则进「订阅分组」添加订阅链接后更新。
2. 自签 Hysteria2：编辑节点，打开 allowInsecure / 跳过证书验证。
3. 选中节点点右下角连接按钮，系统 VPN 权限点确定。
预期：通知栏出现 VPN 图标，出口 IP 变成 VPS IP。

### Windows（v2rayN / Clash Verge）
1. v2rayN：复制节点链接 → 菜单「服务器」→「从剪贴板导入批量 URL」；订阅在「订阅分组」添加后更新。
2. 选中节点回车设为活动，底部系统代理选「自动配置系统代理」。
3. Clash Verge：订阅页粘贴订阅链接导入，选中配置，开启系统代理。
预期：浏览器出口 IP 变为 VPS IP；关掉系统代理即恢复直连。

### macOS（Clash Verge / sing-box）
1. Clash Verge：订阅页导入订阅链接，启用配置，打开系统代理开关。
2. 自签节点在配置里确认 skip-cert-verify 为 true（订阅生成时一般已带）。
预期：菜单栏图标变色，出口 IP 为 VPS IP。

## 第 8 步：测速与排错清单

### 先测三件事
1. 出口 IP：连上后查 IP，显示 VPS 所在地 = 隧道通了。
2. 延迟：客户端里对节点测延迟，洛杉矶到国内一般 150–250ms 属正常（普通线路晚高峰更高）。
3. 速度：连上后跑测速站；再断开对比。慢先分清是 VPS 带宽、线路还是本地宽带问题。

### 连不上，按顺序查
1. VPS 还活着吗：SSH 能登 = 活着；登不上先去商家后台看状态，必要时重启。
2. 服务在跑吗：路线 A 看面板 Xray 状态；路线 B 敲 sb 看菜单状态，或 sb -n 重新导出节点核对链接有没有抄错。
3. 端口放行了吗：服务器 ufw status 查 443 tcp/udp；商家云防火墙同样查。本地网络也可能封 UDP，Hysteria2 不通先换 REALITY 测。
4. 链接对吗：重新从面板/脚本导出再导入，手工改过 UUID、公钥、ShortId、SNI 的一律还原。REALITY 的 SNI 必须与 Dest 域名一致。
5. 时间对吗：服务器与手机时间差超过几分钟会导致握手失败，开启自动同步时间。
6. 证书问题：Hysteria2 自签没开跳过验证必连不上；真证书查域名解析与证书过期（第 6 步）。
7. 端口被封/被干扰：换端口（如 8443、2053）并同步放行、重新导出链接；换 Dest 域名（如 www.apple.com:443）再测；两个协议轮换用。

### 慢，按顺序查
1. 晚高峰慢、白天快：线路问题，换 Hysteria2 试；长期慢考虑换优化线路机房（第 1 步）。
2. 一直慢：查 VPS 带宽上限与流量是否用尽（商家后台）；查本地宽带直连速度。
3. BBR 开了吗：第 3 步验证命令再跑一次。
4. 客户端分流：确认不是全局代理把国内流量也绕海外，日常用规则分流模式。

## 第 9 步：安全加固（做完再长期用）

1. SSH 改密钥登录：本地生成密钥对，公钥加到服务器 ~/.ssh/authorized_keys，确认能密钥登录后再禁用密码登录。改之前保留一个已登录窗口别关，防锁死。
2. 面板：强密码、随机访问路径不要改回简单路径；面板端口可改高位随机端口并同步 ufw。
3. 节点链接等于钥匙：不外发、不截图、不发群；怀疑泄露就删客户端重建，UUID/密码全换。
4. 系统每月 apt update && apt upgrade -y；3X-UI 在面板或 x-ui 菜单更新，sing-box 用 sb -v 升级。
5. 备份：面板数据库 /etc/x-ui/x-ui.db（官方 README 写明默认位置）定期下载备份；订阅与节点链接存密码管理器。
6. 合规：自用守法，不分享不转售，不跑滥用流量；商家条款禁止的用途不要做。

## 协议对比表

| 协议 | 传输 | 要域名证书 | 特点 | 适合 |
|---|---|---|---|---|
| VLESS+REALITY | TCP | 否 | 借真实站 TLS 握手，抗探测，稳 | 主力首选 |
| Hysteria2 | UDP/QUIC | 是（可自签） | 弱网丢包下快，伪装 HTTP/3 | 晚高峰备用 |
| TUIC v5 | UDP/QUIC | 是 | 低延迟 0-RTT，客户端面略窄 | 进阶备用 |
| WireGuard | UDP | 否 | 内核实现极快，特征明显 | 组网/回连内网 |
| Trojan / Shadowsocks2022 | TCP/UDP | Trojan 需证书 | 兼容面广 | 老客户端备用 |

结论：REALITY 主力 + Hysteria2 备用，覆盖绝大多数个人场景。

## 来源（2027-01-01 实开核验）

- 3X-UI：https://github.com/MHSanaei/3x-ui （GPL-3.0，Quick Start 安装命令、x-ui 菜单、SQLite 默认库路径）
- fscarmen/sing-box：https://github.com/fscarmen/sing-box （GPL-3.0，首次运行命令、sb 菜单参数、协议传参表）
- acme.sh：https://github.com/acmesh-official/acme.sh （GPL-3.0，安装与 --install-cert 用法）
- Xray-core / REALITY：https://github.com/XTLS/Xray-core 、https://github.com/XTLS/REALITY
- Hysteria：https://github.com/apernet/hysteria
- TUIC：https://github.com/tuic-protocol/tuic
- sing-box：https://github.com/SagerNet/sing-box
- WireGuard：https://www.wireguard.com

> 推广披露（重申）：文中服务器链接含联盟参数，下单可能产生佣金，你的价格不变。库存价格以下单页为准：https://myy520.github.io/vps-radar/
