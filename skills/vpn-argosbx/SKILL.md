# vpn-argosbx: 一键部署 VLESS Reality VPN

## 概述

用 Argosbx 一键脚本在 VPS 上搭建 VPN，基于 VLESS + Reality + Vision 协议，自带 BBR
加速、WARP 解锁、防火墙规则配置，一行命令搞定全部。

适合场景：新买 VPS → 立刻能用 VPN。

---

## 前置条件

- 一台 VPS（推荐 Ubuntu 22.04 x64）
- VPS 的 IP 地址、root 密码（或 SSH 密钥）
- 本地 Windows 机器上已有 SSH 客户端
- Windows 客户端需下载安装 [v2rayN](https://github.com/2dust/v2rayN/releases)

---

## 快速开始（从零到能用）

### 第一步：购买 VPS

以 Vultr 为例（其他厂商流程类似）：
1. 登录 [my.vultr.com](https://my.vultr.com) → Deploy New Server
2. 选 **Ubuntu 22.04 x64**，区域建议 **Los Angeles**，套餐最便宜的就行
3. 添加 SSH 公钥（如果用密码登录则跳过）
4. 部署完成后拿到 IP 地址和 root 密码

### 第二步：SSH 登录 VPS

`powershell
ssh root@<你的VPS_IP>
`

输入密码（或使用 SSH 密钥自动登录）。

### 第三步：一键安装 Argosbx

SSH 连上 VPS 后，执行以下命令：

`ash
vlpt="443" bash <(curl -Ls https://raw.githubusercontent.com/yonggekkk/argosbx/main/argosbx.sh)
`

解释：
- lpt="443" 指定端口号，443 是 HTTPS 默认端口，不容易被运营商 QoS
- 脚本会自动安装 Xray 核心、生成 UUID 和 Reality 密钥对、配置 BBR、开放防火墙
- 安装完成后，终端会输出 **vless:// 分享链接**，复制保存

### 第四步：Windows 客户端配置

1. 下载 [v2rayN](https://github.com/2dust/v2rayN/releases) → 解压运行 2rayN.exe
2. 点击菜单栏 **服务器** → **从剪贴板导入分享链接**
3. 右键系统托盘 v2rayN 图标 → **系统代理** → **开启系统代理**
4. 浏览器打开 [google.com](https://www.google.com) 测试连通

---

## 常用管理命令

所有管理命令通过 gsbx 执行：

| 命令 | 功能 |
|------|------|
| gsbx | 查看管理菜单 |
| gsbx upx | 一键更新 Xray 核心和 Argosbx 脚本 |
| gsbx rep | 重置/更换配置（选协议、端口等） |
| gsbx log | 查看运行日志 |
| gsbx status | 查看当前配置和运行状态 |

---

## 网络优化（部署后可执行）

连接 VPN 后，如果在 VPS 上执行以下 sysctl 优化可进一步提升速度：

`ash
# SSH 到 VPS 执行
cat >> /etc/sysctl.conf << 'EOF'

# 开启服务端 Fast Open（减少握手次数）
net.ipv4.tcp_fastopen = 3

# 放大内存缓冲上限（大文件下载更快）
net.core.rmem_max = 134217728
net.core.wmem_max = 134217728

# 空闲后不重置慢启动窗口（反复连接更流畅）
net.ipv4.tcp_slow_start_after_idle = 0

# 开启 MTU 探测（防止某些线路卡顿）
net.ipv4.tcp_mtu_probing = 1
EOF

# 立即生效
sysctl -p
`

### BBR 状态检查

`ash
# 确认 BBR 已开启
sysctl net.ipv4.tcp_congestion_control
# 应输出: net.ipv4.tcp_congestion_control = bbr

# 确认 fq 队列
sysctl net.core.default_qdisc
# 应输出: net.core.default_qdisc = fq
`

---

## WARP 解锁（可选）

Argosbx 内置了 15 种 WARP 出站模式，可以在管理菜单中配置，用于解锁：
- ChatGPT
- Netflix / Disney+
- 其他流媒体区域限制

使用方法：运行 gsbx → 选择 WARP 配置选项。

---

## 常见问题

**Q: 连上后打不开 Google？**
- 检查 VPS 防火墙：ufw status（如果启用了 ufw，需放行端口：ufw allow 443）
- 检查 v2rayN 是否开启了系统代理（右键托盘图标检查）
- 浏览器可能需要关闭之前设置的代理，或使用无痕模式

**Q: 速度不理想可以怎么优化？**
- 先确认 BBR 已开启（上面有检查命令）
- 执行上面的 sysctl 优化参数
- 增加一个端口（如 8443），有时 443 会被 QoS
- 在 v2rayN 里更换不同的 Reality 流控（Vision / xtls-rprx-vision）

**Q: 怎么更新？**
- gsbx upx — 一键更新

**Q: 配置出错要重新来？**
- gsbx rep — 重置配置

---

## 安全提示

- 不要把这个 VPS 的 IP 和端口分享给不信任的人
- Reality 协议本身有流量伪装，但服务器被扫描到开放端口后仍可能被探测
- 如果不再使用，建议在 VPS 上运行 gsbx 卸载，或在 Vultr 后台销毁服务器