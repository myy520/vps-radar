# 自建 VPN 完整教程（2027 年版）

更新 2027-01-01。仅供个人学习自用，遵守所在地法律法规，不分享不转售，密钥不外发。

## 选服务器
1核1GB足够。RackNerd 1GB $21.99/年有货置顶；搬瓦工 Basic $52.99/6个月起有货；DMIT 洛杉矶 TINY $11.90/月缺货盯补货。库存与下单 https://myy520.github.io/vps-radar/ 推广披露：含联盟链接，佣金不影响你的价格。系统 Debian 12。

## 协议对比
VLESS+REALITY（Xray-core，MPL-2.0）：TCP，快，借真实网站 TLS 握手无需域名证书，抗探测，主力首选。
Hysteria2（apernet，MIT）：UDP/QUIC，弱网快，伪装 HTTP/3，晚高峰备用。
TUIC v5：UDP/QUIC 低延迟 0-RTT，客户端面略窄。
WireGuard：内核实现极快（官方旧基准千兆打满，官方注明较旧），特征明显，适合组网。
Trojan/Shadowsocks2022：兼容备用。
结论：REALITY 主力 + Hysteria2 备用。

## 一键搭建
路线A 3X-UI 面板（GPL-3.0 约5.2万star）：按官方仓库 MHSanaei/3x-ui 的 README 快速开始命令安装，保存随机账号密码路径，面板添加 VLESS+REALITY 入站（443）与 Hysteria2 入站（UDP），复制节点链接导入客户端，防火墙放行端口。
路线B fscarmen/sing-box（GPL-3.0 约6200star，2026-12仍更新）：按仓库 README 一键脚本安装，选 Reality+Hysteria2，保存节点与订阅。
脚本安全：只用开源可审计长期维护仓库，勿用来源不明一键包。

## 域名证书
REALITY 不需域名证书。Hysteria2/TUIC 需 TLS 证书，有域名用 ACME 申请，自签需客户端跳过验证只作临时。

## 客户端
iOS Shadowrocket/sing-box；Android v2rayNG/NekoBox；Windows v2rayN/Clash Verge；macOS Clash Verge。导入链接或订阅，连上查出口 IP。

## 安全
SSH密钥登录，面板强密码随机路径，链接不外发，每月更新，数据异地备份，自用守法。

## 来源
github.com/xtls/xray-core；github.com/XTLS/REALITY；github.com/apernet/hysteria；github.com/tuic-protocol/tuic；github.com/SagerNet/sing-box；wireguard.com/performance；github.com/MHSanaei/3x-ui；github.com/fscarmen/sing-box
