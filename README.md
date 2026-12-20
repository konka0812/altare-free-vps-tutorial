# Altare 免费服务器搭建双协议节点教程（Reality + Hysteria2）

用 Altare 的永久免费套餐，零成本搭一台带 Reality + Hysteria2 双协议、Clash 订阅的节点。
本文所有参数均为占位符，替换成你自己的。

> 注册入口：https://console.altare.gg/register?ref=R-HRVW
> （通过邀请链接注册并在 48 小时内开启奖励，你得 20 Bolts，我得 10 Bolts，双赢）

## 用到的软件（下载链接）

| 软件 | 用途 | 下载 |
|---|---|---|
| Clash Meta for Android | 手机客户端（支持 Reality/Hysteria2） | https://github.com/MetaCubeX/ClashMetaForAndroid/releases |
| Mihomo 内核 | Clash Meta 的核心，桌面端可用 | https://github.com/MetaCubeX/mihomo/releases |
| Xray-core | Reality 服务端（**锁 v25.8.3**） | https://github.com/XTLS/Xray-core/releases/tag/v25.8.3 |
| Hysteria2 | Hysteria2 服务端 | https://github.com/apernet/hysteria/releases |
| Altare 控制台 | 注册、买端口、签到 | https://console.altare.gg |

客户端注意：必须用支持 Reality 的内核（Clash Meta / Mihomo），老 Clash 内核测速会空白。


## 适合谁 / 不适合谁

适合：想零成本要一台海外机器、轻度上网、跑机器人/脚本/小网站、做备用节点的人。
不适合：追求低延迟打游戏、4K 刷剧、跑大流量下载、放重要数据的人。波特兰到国内物理延迟摆在那，晚高峰还会波动。

## 开始前准备

- 一个邮箱（Google 登录最省事）
- 一个 Discord 账号（关联领 Bolts、开奖励的前提；老账号新账号都行）
- 一部能收验证码的手机（关联手机是建免费服务器的前提）
- 电脑或手机上有 SSH 工具：Windows 用 PowerShell/Windows Terminal 自带 ssh，macOS/Linux 用终端，手机可用 Termius
- SSH 密钥一对（没有的话下面有生成命令）

生成 SSH 密钥（本地电脑执行，一路回车即可）：
```bash
ssh-keygen -t ed25519 -C "altare"
cat ~/.ssh/id_ed25519.pub   # 这一行公钥，建服务器时粘贴进去
```
私钥 `id_ed25519` 自己保管好，不要发给任何人、不要传到服务器上。

## 一、Altare 是什么，免费套餐给什么

Altare（console.altare.gg）提供永久免费套餐（Always Free），无试用期、不过期：

| 资源 | 免费额度 |
|---|---|
| 内存 | 4 GiB |
| CPU | 125%（1.25 核） |
| 磁盘 | 15 GiB |
| 服务器数量 | 1 台 |
| 快照槽位 | 3 个 |
| 端口分配 | 1 个免费（SSH 占用），额外端口用 Bolts 买 |

注意：它是沙盒容器（PID 1 是 tini），不是完整虚拟机。没有 systemd，Docker/Podman 跑不了，
所有服务用二进制 + nohup 运行。共享 IP + 分配的高端口，没有 80/443。
控制台未明示月流量上限，不等于无限，正常使用、别跑 PT/大文件下载。

## 二、Bolts 是什么，怎么攒

Bolts 是 Altare 的平台积分，只能在平台内消费（买端口、磁盘、CPU、内存等永久升级），
不能提现。250 Bolts ≈ 1 美元（购买价）。

赚取方式：
- 关联 Discord：一次性 +50
- 关联手机：一次性奖励（免费托管的硬性要求）
- 每日签到：基础 13.33/天，连签每天 +0.67，约 10 天封顶 20/天；断签重来。
  入口 console.altare.gg/billing/rewards/daily，UTC 0 点刷新（北京时间 8 点）

![每日签到](images/daily-rewards-1.png)
- 控制台挂机活跃：0.04/分钟
- 邀请好友：好友 +20，你 +10

商店价格（控制台实测，2026-12）：
- 端口槽位 11.25 Bolts/个（永久，可复用）
- 磁盘 52.24 Bolts/GiB
- CPU 6.99 Bolts/1%
- 内存 508.56 Bolts/GiB（很贵，别买）
- 快照槽位 18 Bolts/个（免费已有 3 个，够用）

本教程需要买 3 个端口，共 33.75 Bolts，注册送的加签到几天就够。

## 三、注册与建服务器

1. console.altare.gg 注册（支持 Google 登录）
2. 关联 Discord（赚/花 Bolts 的前提）
3. 关联手机（建免费服务器的前提）：按控制台引导扫码/填验证码
4. 开启奖励（Rewards）：不开启的话签到、邀请的 Bolts 都不发
5. 创建服务器：应用类型选 Sandbox/服务器，镜像选 Ubuntu 24.04，规格选免费档（4 GiB / 125% CPU / 15 GiB）
6. 区域：免费档只有部分区域可选，新加坡/洛杉矶常无货，波特兰通常有货；没货就换个时间再试，别硬等
7. SSH 密钥：把上面生成的公钥粘贴进去并选中，密码登录默认关闭
8. 创建后等状态变 Running，记下 SSH 地址，形如 `ssh root@us-pdx01.altare.global -p 25512`
9. 本地登录验证：`ssh root@us-pdx01.altare.global -p 25512`，能进 root shell 就对了

进系统后先做三件小事：
```bash
apt-get update -y && apt-get install -y curl unzip openssl python3 procps
df -h /        # 看磁盘，免费 15G
free -h        # 看内存，免费 4G
```

![服务器概览](images/server-overview-1.png)

## 四、买端口（关键坑：买完要重启）

操作顺序（照着点）：
1. 控制台进你的服务器 → 网络/Network 页，看当前端口（免费的 1 个是 SSH 的）
2. 进商店/升级（Upgrades）→ 端口槽位（Port slot）→ 买 3 个（每个 11.25 Bolts，永久）
3. 回到网络页，把 3 个新端口分配给这台服务器，记下分配到的端口号
4. **重启服务器**（电源菜单 → Restart），等它 Running
5. 重新 SSH 登录，继续后面的部署

分配是同号端口：分配到 25520，服务就在机器里监听 25520，
外部访问 `节点域名:25520`，没有内外端口映射、不能改号、不能选协议（TCP/UDP 都走这个号，实测 UDP 通）。

**新买的端口必须重启服务器才生效。**建议 3 个端口一次买齐再重启，
避免反复重启。重启后所有自启服务都会停（无 systemd），需要手动拉起，见第八节。

![端口分配](images/ports-1.png)

端口规划示例：
- 25512 SSH（免费的那个）
- 25520 Reality
- 25524 Clash 订阅
- 25532 Hysteria2（UDP 已验证支持）

## 五、部署 Reality（Xray 二进制）

**版本坑：Xray 26.x 与 Clash Meta（mihomo）内核的 Reality 不兼容**，
表现为 Clash 日志 `REALITY authentication failed`，Xray 客户端却能连。
锁定稳定版 v25.8.3，不要升级。

```bash
mkdir -p /usr/local/xray && cd /usr/local/xray
curl -fsSL -o x.zip https://github.com/XTLS/Xray-core/releases/download/v25.8.3/Xray-linux-64.zip
unzip -o -q x.zip && chmod +x xray

UUID=$(cat /proc/sys/kernel/random/uuid)
KEYS=$(./xray x25519)
PRIV=$(echo "$KEYS" | grep -i private | awk '{print $NF}')
PUB=$(echo "$KEYS" | grep -i public | awk '{print $NF}')
SID=$(openssl rand -hex 8)
echo "UUID=$UUID PUB=$PUB SID=$SID"   # 记下来，写订阅要用

cat > config.json <<EOF
{"log":{"loglevel":"warning"},"inbounds":[{"listen":"0.0.0.0","port":25520,"protocol":"vless","settings":{"clients":[{"id":"$UUID","flow":"xtls-rprx-vision"}],"decryption":"none"},"streamSettings":{"network":"tcp","security":"reality","realitySettings":{"show":false,"dest":"dl.google.com:443","xver":0,"serverNames":["dl.google.com"],"privateKey":"$PRIV","shortIds":["$SID"]}},"sniffing":{"enabled":true,"destOverride":["http","tls","quic"]}}],"outbounds":[{"protocol":"freedom","tag":"direct"}]}
EOF

nohup ./xray run -config config.json > /tmp/x.log 2>&1 &
```

伪装目标（dest/serverNames）选支持 TLS 1.3 的大站，如 dl.google.com。

部署完自检：
```bash
ss -tlnp | grep 25520        # 看到 xray 在监听才算起来
tail -20 /tmp/x.log          # 没报错
```
参数保存：UUID、PublicKey、shortId 这三个写订阅要用，存到本地记事本，别只留在服务器里。

## 六、部署 Hysteria2

```bash
mkdir -p /usr/local/hysteria && cd /usr/local/hysteria
curl -fsSL -o hysteria https://github.com/apernet/hysteria/releases/latest/download/hysteria-linux-amd64
chmod +x hysteria
openssl req -x509 -nodes -newkey ec:<(openssl ecparam -name prime256v1) \
  -keyout key.pem -out cert.pem -subj "/CN=www.bing.com" -days 3650

cat > config.yaml <<EOF
listen: :25532
tls:
  cert: /usr/local/hysteria/cert.pem
  key: /usr/local/hysteria/key.pem
auth:
  type: password
  password: 你的密码
masquerade:
  type: proxy
  proxy:
    url: https://www.bing.com
    rewriteHost: true
EOF

nohup ./hysteria server -c config.yaml > hy2.log 2>&1 &
```

密码自己设一个长的随机串（`openssl rand -hex 12`），config.yaml 和订阅里填同一个。
自检：`ss -ulnp | grep 25532` 能看到 hysteria 在 UDP 监听；`tail hy2.log` 无报错。
注意 Hysteria2 走 UDP，客户端网络/运营商封 UDP 时连不上，这时切 Reality。

## 七、Clash 订阅服务

订阅就是一个 clash.yaml 用 HTTP 发出去。路径加一串随机码防白嫖：

```bash
TOKEN=$(openssl rand -hex 8)
mkdir -p /usr/local/sub/$TOKEN
# 把下面的 clash.yaml 放到 /usr/local/sub/$TOKEN/clash.yaml
cd /usr/local/sub && nohup python3 -m http.server 25524 > sub.log 2>&1 &
# 订阅地址：http://节点域名:25524/$TOKEN/clash.yaml
```

clash.yaml 模板（占位符替换成你的）：

```yaml
mixed-port: 7890
allow-lan: false
mode: rule
log-level: info
ipv6: false
unified-delay: true
tcp-concurrent: true

dns:
  enable: true
  listen: 0.0.0.0:1053
  enhanced-mode: redir-host
  nameserver: [223.5.5.5, 119.29.29.29]
  proxy-server-nameserver: [223.5.5.5, 119.29.29.29]

proxies:
  - name: "Altare-Hysteria2"
    type: hysteria2
    server: 服务器IP
    port: 25532
    password: 你的密码
    sni: www.bing.com
    skip-cert-verify: true
    up: "20 Mbps"
    down: "100 Mbps"
  - name: "Altare-Reality"
    type: vless
    server: 服务器IP
    port: 25520
    uuid: 你的UUID
    network: tcp
    tls: true
    udp: true
    flow: xtls-rprx-vision
    servername: dl.google.com
    client-fingerprint: chrome
    reality-opts:
      public-key: 你的PublicKey
      short-id: "你的shortId"

proxy-groups:
  - name: PROXY
    type: select
    proxies: [Altare-Hysteria2, Altare-Reality, DIRECT]
    url: https://www.gstatic.com/generate_204
    interval: 300

rules:
  - IP-CIDR,192.168.0.0/16,DIRECT,no-resolve
  - IP-CIDR,10.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,172.16.0.0/12,DIRECT,no-resolve
  - MATCH,PROXY
```

把订阅导入手机 Clash Meta：
1. 打开 Clash Meta for Android → 配置 → 新建 → 从 URL 导入
2. 粘贴订阅地址 `http://节点域名:25524/你的TOKEN/clash.yaml`，保存
3. 选中这个配置 → 启动 → 代理页选 Hysteria2 或 Reality → 测速有数字就通了

要点：
- 节点地址写 IP 不写域名，绕开 DNS 解析问题
- DNS 用 redir-host，不要 fake-ip（节点域名容易解析出问题）
- 规则里别写 GEOIP/GEOSITE，客户端要下载数据库，下载失败整个配置起不来

## 八、看门狗（进程挂了自动拉起）

没有 systemd，写个循环脚本守护三个服务：

```bash
cat > /usr/local/watchdog.sh <<'EOF'
#!/bin/bash
while true; do
  pgrep -f "xray run" > /dev/null || (cd /usr/local/xray && nohup ./xray run -config config.json > /tmp/x.log 2>&1 &)
  pgrep -f "http.server 25524" > /dev/null || (cd /usr/local/sub && nohup python3 -m http.server 25524 > sub.log 2>&1 &)
  pgrep -f "hysteria server" > /dev/null || (cd /usr/local/hysteria && nohup ./hysteria server -c config.yaml > hy2.log 2>&1 &)
  sleep 30
done
EOF
chmod +x /usr/local/watchdog.sh
nohup /usr/local/watchdog.sh > /tmp/wd.log 2>&1 &
```

注意：服务器重启后看门狗本身也不会自启，重启后手动跑一次
`nohup /usr/local/watchdog.sh > /tmp/wd.log 2>&1 &`，三个服务会被它拉起
（实测有时要等一轮 30 秒，或手动逐个启动）。

## 九、日常维护

- **每天签到**：北京时间 8 点后去签到页点一下，连签奖励越攒越多；可以设个手机闹钟
- **重启后恢复**：Altare 重启/维护后服务全停，SSH 登录跑 `nohup /usr/local/watchdog.sh > /tmp/wd.log 2>&1 &`，等 30 秒自检三个端口都在监听
- **看日志**：Reality 看 `/tmp/x.log`，Hysteria2 看 `/usr/local/hysteria/hy2.log`，订阅看 `/usr/local/sub/sub.log`
- **换参数**：订阅链接泄露就换 TOKEN 目录名；节点密码泄露就改 config 后重启对应进程
- **磁盘**：`df -h` 定期看，日志别无限涨（`> /tmp/x.log` 可清空）
- **Bolts 花费优先级**：端口 > 磁盘 > CPU，内存别买（508 Bolts/GiB 太贵）；自动快照会扣 1.67 Bolts/天，没需要别开

## 十、常见问题 FAQ

**Q：免费的会不会突然没了？**
A：官方写 Always Free 无过期，但免费额度规则改过（2026 年 11 月新团队额度调整过，老团队保留原额度）。当备用机用，别放唯一数据。

**Q：流量有限制吗？**
A：控制台没有流量上限显示，也不等于无限。正常上网看视频没事，PT/批量下载有被限/封风险。

**Q：连不上先查什么？**
A：顺序：端口买完重启了吗 → 服务进程在吗（ss 看监听）→ Clash 日志报什么 → 手机时间自动同步开了吗 → 换另一个协议试。

**Q：测速空白但能打开网页？**
A：多半是测速地址或 DNS 问题，看 Clash 日志；配置按本文的 redir-host + 无 GEO 规则写。

**Q：能装 Docker 吗？**
A：不能，沙盒容器没有 Docker/Podman，也没有 systemd。所有服务二进制 + nohup + 看门狗。

**Q：能跑网站/机器人吗？**
A：能。4G 内存跑小站、TG/QQ 机器人、定时脚本都够；对外网站用分配的高端口，没有 80/443，域名解析到节点 IP 再带端口访问。

## 十一、踩坑清单

1. **新端口不重启不生效**：买完端口先重启再部署，3 个一次买齐
2. **Xray 版本锁 25.8.3**：26.x 与 mihomo Reality 不兼容，日志报 authentication failed，
   不是手机时间问题（先排查时间自动同步，再怀疑版本）
3. **Clash 更新订阅失败**：Clash 开着时更新请求会被转发进节点绕圈。
   先停 Clash，再更新配置，再启动
4. **测速空白先看日志**：Clash 日志页会写具体错误，比瞎猜快
5. **SSH 连不上先试直连**：某些代理环境会重置连接，直连反而通
6. **订阅链接和节点参数别外传**：谁拿到谁能用你的节点
7. **免费机别放唯一数据**：免费额度规则可能变，重要东西别只存这里

## 十二、实测表现（波特兰节点，2026-12）

- YouTube / X / Instagram / Gemini / ChatGPT 均可访问，首字节 0.5–2 秒
- 下载约 18 Mbps：YouTube 1080p 流畅，1440p 基本能看，4K 够呛
- Hysteria2 弱网/晚高峰通常优于 Reality，两个都留着互为备份


---

作者：抖音「AI整活家」。教程基于 2026-12 实测，Altare 规则和价格可能变化，以控制台为准。
