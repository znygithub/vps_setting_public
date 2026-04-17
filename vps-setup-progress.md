# VPS 科学上网完整教程

> 创建时间：2026-03-22
> 域名：example.com
> VPS提供商：Vultr
> 方案：V2Ray (VMess + WebSocket + TLS) + Nginx + Cloudflare CDN
>
> **说明（公开分享版）**：文中域名、公网 IP、VMess UUID、邮箱等均为占位示例（`example.com`、`203.0.113.10` 等），请部署时全部替换为你自己的值。

---

## 一、架构概览

```
客户端（小火箭 / Clash）
    │
    ▼ (VMess + WebSocket + TLS)
Cloudflare CDN（橙色云朵，隐藏真实 IP）
    │
    ▼ (HTTPS)
Nginx（443 端口，处理 TLS，反向代理 /ray 路径）
    │
    ▼ (WebSocket)
V2Ray（Docker 容器，127.0.0.1:10000，VMess 协议）
    │
    ▼
Internet
```

优势：
- 所有主流客户端（小火箭、Clash、Quantumult）原生支持 VMess+WS+TLS，无需额外客户端
- 走 Cloudflare CDN，即使 VPS IP 被墙也能继续使用
- Nginx 伪装为普通网站，非 WebSocket 请求返回 nginx 欢迎页

---

## 二、前置条件与购买

### 2.1 需要准备的东西

| 序号 | 项目 | 说明 |
|------|------|------|
| 1 | **VPS 服务器** | 推荐 Vultr（按小时计费，日本东京机房延迟低） |
| 2 | **域名** | 任意域名即可（本例用 example.com，阿里云购买） |
| 3 | **Cloudflare 账号** | 免费，用于 CDN 和 DNS 托管 |
| 4 | **iOS 客户端** | Shadowrocket（小火箭），App Store 付费下载 |
| 5 | **Mac 客户端** | Clash for Windows（免费） |

### 2.2 购买 Vultr VPS

1. 注册 Vultr：https://www.vultr.com/
2. 充值（支持支付宝）
3. 创建服务器：
   - **Choose Server**: Cloud Compute - Shared CPU
   - **Server Location**: Tokyo, Japan（东京，延迟最低）
   - **Server Image**: Ubuntu 22.04 LTS
   - **Server Size**: 最低配（$6/月：1 vCPU / 1GB RAM / 25GB SSD / 1TB流量）
4. 点击 Deploy Now，等待状态变为 Running
5. 记录下 **IP 地址** 和 **密码**

### 2.3 购买域名（如已有可跳过）

在阿里云（万网）、Namesilo、GoDaddy 等任一平台购买即可。便宜的 .com 域名大约 ¥55/年。

---

## 三、服务器信息（当前配置）

| 项目 | 值 |
|------|-----|
| **IP地址** | 203.0.113.10 |
| **机房位置** | 日本东京 (Tokyo, Japan) |
| **用户名** | root |
| **操作系统** | Ubuntu 22.04 LTS |
| **配置** | 1 vCPU / 1GB RAM / 25GB SSD |
| **流量** | 1TB/月 |

---

## 四、域名迁移到 Cloudflare（DNS 托管）

> **为什么用 Cloudflare？** Cloudflare 提供免费 CDN，开启后所有流量先经过 Cloudflare，外界看不到你的真实 VPS IP，即使 IP 被封也能通过 CDN 继续访问。

### 4.1 添加域名到 Cloudflare

1. 登录 https://dash.cloudflare.com/
2. 点击 **Add a site**，输入你的域名（如 `example.com`）
3. 选择 **Free** 计划
4. Cloudflare 会自动扫描现有 DNS 记录，确认后继续

### 4.2 修改域名的 NS 记录

Cloudflare 会给你两个 NS 服务器地址，例如：
```
xxx.ns.cloudflare.com
yyy.ns.cloudflare.com
```

去你的域名购买商（如阿里云）的域名管理页面：
1. 找到 **DNS 修改** 或 **修改 DNS 服务器**
2. 将原来的 NS 服务器改为 Cloudflare 给的这两个
3. 保存，等待生效（通常 10 分钟 ~ 24 小时，一般很快）

### 4.3 添加 DNS 记录

在 Cloudflare 的 DNS 页面添加：

| 类型 | 名称 | 内容 | 代理状态 |
|------|------|------|----------|
| A | blog | 你的VPS IP（如 203.0.113.10） | **先设为 DNS only（灰色云朵）** |

> **重要**：先设灰色云朵！申请 SSL 证书需要域名直接解析到 VPS，走 CDN 会导致 certbot 验证失败。证书申请成功后再改为橙色云朵。

### 4.4 Cloudflare 重要设置

申请完证书、服务端配好后，再做以下设置：

1. **DNS** -> blog 记录改为 **Proxied（橙色云朵）**
2. **SSL/TLS** -> 加密模式设为 **Full**
   - 不能选 Flexible（会导致 Nginx 和 Cloudflare 之间无限重定向）
   - 不能选 Full (Strict)（Let's Encrypt 证书在 Strict 模式下可能有问题）
3. **Security** -> Settings -> Security Level 设为 **Essentially Off**
   - 默认的 Medium 会对可疑请求弹验证码，导致代理流量被拦截

---

## 五、服务端完整搭建教程

> 以下所有命令在 VPS 上执行。可以通过 SSH 客户端（如 Terminal、PuTTY）连接，也可以让 Claude Code 代为操作（见第八节）。

### 5.1 SSH 连接到服务器

```bash
ssh root@203.0.113.10
```
输入 Vultr 控制台显示的密码。

### 5.2 基础环境

```bash
apt update && apt upgrade -y

apt install -y docker.io
systemctl start docker
systemctl enable docker

echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
sysctl -p

sysctl net.ipv4.tcp_congestion_control
```

最后一条命令应输出 `net.ipv4.tcp_congestion_control = bbr`，确认 BBR 已开启。

> **BBR** 是 Google 开发的 TCP 拥塞控制算法，能显著提升高延迟网络的传输速度。

### 5.3 申请 SSL 证书

> **前提**：确保 Cloudflare 的 blog 记录是**灰色云朵（DNS only）**，且 80 端口未被占用。

```bash
apt install -y certbot

certbot certonly --standalone -d blog.example.com --agree-tos --no-eff-email -m admin@example.com
```

成功后证书保存在：
- 证书链：`/etc/letsencrypt/live/blog.example.com/fullchain.pem`
- 私钥：`/etc/letsencrypt/live/blog.example.com/privkey.pem`

> 如果失败，检查：
> 1. Cloudflare 是否为灰色云朵（不能是橙色）
> 2. 防火墙是否放行了 80 端口：`ufw allow 80`
> 3. 是否有其他程序占用 80 端口：`ss -tlnp | grep :80`

### 5.4 安装和配置 Nginx

```bash
apt install -y nginx
```

创建配置文件：

```bash
cat > /etc/nginx/sites-available/v2ray.conf << 'EOF'
server {
    listen 443 ssl;
    listen [::]:443 ssl;

    server_name blog.example.com;

    ssl_certificate       /etc/letsencrypt/live/blog.example.com/fullchain.pem;
    ssl_certificate_key   /etc/letsencrypt/live/blog.example.com/privkey.pem;
    ssl_session_timeout 1d;
    ssl_session_cache shared:MozSSL:10m;
    ssl_session_tickets off;

    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;

    location /ray {
        if ($http_upgrade != "websocket") {
            return 404;
        }
        proxy_redirect off;
        proxy_pass http://127.0.0.1:10000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location / {
        root /var/www/html;
        index index.html;
    }
}

server {
    listen 80;
    listen [::]:80;
    server_name blog.example.com;
    return 301 https://$host$request_uri;
}
EOF
```

创建伪装首页（让网站看起来像普通站点）：

```bash
cat > /var/www/html/index.html << 'EOF'
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
body { width: 35em; margin: 0 auto; font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and working.</p>
</body>
</html>
EOF
```

启用配置：

```bash
ln -sf /etc/nginx/sites-available/v2ray.conf /etc/nginx/sites-enabled/v2ray.conf
rm -f /etc/nginx/sites-enabled/default
nginx -t
systemctl restart nginx
```

`nginx -t` 应输出 `syntax is ok` 和 `test is successful`。

### 5.5 部署 V2Ray Docker 容器

创建配置目录和文件：

```bash
mkdir -p /etc/v2ray

cat > /etc/v2ray/config.json << 'EOF'
{
  "inbounds": [
    {
      "port": 10000,
      "listen": "0.0.0.0",
      "protocol": "vmess",
      "settings": {
        "clients": [
          {
            "id": "00000000-0000-4000-8000-000000000001",
            "alterId": 0
          }
        ]
      },
      "streamSettings": {
        "network": "ws",
        "wsSettings": {
          "path": "/ray"
        }
      }
    }
  ],
  "outbounds": [
    {
      "protocol": "freedom",
      "settings": {}
    }
  ]
}
EOF
```

> **注意 `"listen": "0.0.0.0"`**：这不是写错了。因为 V2Ray 运行在 Docker 容器内，`127.0.0.1` 指的是容器内部的 loopback，外部流量进不来。`0.0.0.0` 让容器接受所有来源，而 Docker 的 `-p 127.0.0.1:10000:10000` 保证只有宿主机本地能访问，安全性由 Docker 保障。

> **UUID** 可以用 `cat /proc/sys/kernel/random/uuid` 生成新的。如果要换 UUID，这里和客户端配置都要同步修改。

启动容器：

```bash
docker pull v2fly/v2fly-core

docker run -d --name v2ray \
  -e TZ=Asia/Shanghai \
  -v /etc/v2ray:/etc/v2ray \
  -p 127.0.0.1:10000:10000 \
  --restart always \
  v2fly/v2fly-core run -c /etc/v2ray/config.json
```

### 5.6 开启 Cloudflare CDN

服务端全部配置完成后：
1. 回到 Cloudflare 的 DNS 页面
2. 将 blog 记录的代理状态从灰色云朵改为 **橙色云朵（Proxied）**
3. 确认 SSL/TLS 模式为 **Full**
4. 确认 Security Level 为 **Essentially Off**

### 5.7 验证一切正常

```bash
docker ps | grep v2ray

docker logs v2ray

ss -tlnp | grep -E '(443|10000)'
```

预期输出：
- `docker ps` 应显示 v2ray 容器状态为 `Up`
- `docker logs` 应显示 V2Ray 启动成功，无错误
- `ss` 应显示 443（nginx）和 10000（docker-proxy）都在监听

从外部验证 CDN 是否生效：

```bash
curl -I https://blog.example.com
```

返回头中应有 `server: cloudflare`，说明流量已经过 CDN。

### 5.8 证书自动续期

Let's Encrypt 证书有效期 90 天，需要定时续期：

```bash
crontab -e
```

在打开的编辑器中添加以下两行（选 nano 编辑器最简单）：

```
0 0 1 * * /usr/bin/certbot renew --pre-hook "systemctl stop nginx" --post-hook "systemctl start nginx" --quiet
```

> **说明**：每月1号凌晨自动续期。`--pre-hook` 先停 nginx 释放 80 端口给 certbot，`--post-hook` 续期完再启动 nginx。比分两条 cron 更可靠。

---

## 六、操作顺序总结（Checklist）

按照以下顺序操作，不要跳步：

- [ ] 1. 购买 VPS，记录 IP 和密码
- [ ] 2. 购买域名（如已有可跳过）
- [ ] 3. 注册 Cloudflare，添加域名，修改 NS 服务器
- [ ] 4. 在 Cloudflare 添加 A 记录（blog -> VPS IP），**灰色云朵**
- [ ] 5. SSH 登录 VPS
- [ ] 6. 更新系统、安装 Docker、开启 BBR
- [ ] 7. 申请 SSL 证书（certbot，需要灰色云朵 + 80端口空闲）
- [ ] 8. 安装 Nginx，写入配置，创建伪装首页
- [ ] 9. 创建 V2Ray 配置（注意 listen 为 `0.0.0.0`）
- [ ] 10. 启动 V2Ray Docker 容器
- [ ] 11. 验证 Nginx 和 V2Ray 都正常
- [ ] 12. Cloudflare 改为**橙色云朵**，设置 SSL=Full，Security=Essentially Off
- [ ] 13. 配置客户端（小火箭 / Clash），测试连接
- [ ] 14. 设置证书自动续期 crontab

---

## 七、踩过的坑

### 坑1：V2Ray Docker 容器内 listen 地址问题

**现象**：Nginx 报 `upstream prematurely closed connection`，V2Ray 日志无任何请求记录。

**原因**：V2Ray 配置里 `"listen": "127.0.0.1"` 指的是容器内部的 loopback，不是宿主机的。Docker `-p 127.0.0.1:10000:10000` 映射进来的流量到达的是容器的外部网卡（`0.0.0.0`），所以被 V2Ray 拒绝了。

**解决**：将 V2Ray 配置的 `listen` 改为 `"0.0.0.0"`。Docker 的 `-p 127.0.0.1:10000:10000` 已经保证了只有宿主机本地才能访问，所以不存在安全问题。

### 坑2：Cloudflare 防火墙拦截代理流量

**现象**：走 CDN 时完全无法连接，不走 CDN 时正常。

**原因**：Cloudflare 的 Security Level 默认是 Medium，会对可疑 IP/请求弹验证码。

**解决**：Cloudflare -> Security -> Settings -> Security Level 设为 **Essentially Off**。

### 坑3：申请证书时 Cloudflare 必须是灰色云朵

**现象**：`certbot certonly --standalone` 失败，报域名验证错误。

**原因**：橙色云朵开启后，certbot 的 HTTP 验证请求会被 Cloudflare CDN 拦截，无法到达 VPS 的 80 端口。

**解决**：申请证书前将 Cloudflare DNS 记录设为灰色云朵（DNS only），申请成功后再改回橙色。

### 坑4：SSL/TLS 模式不能选 Flexible

**现象**：浏览器访问 `https://blog.example.com` 报 ERR_TOO_MANY_REDIRECTS（重定向过多）。

**原因**：Flexible 模式下 Cloudflare 到你服务器之间用 HTTP，但 Nginx 配置了 80 端口强制跳转 443，形成死循环：Cloudflare(HTTP) -> Nginx(80) -> 301到443 -> Cloudflare(HTTP) -> Nginx(80) -> ...

**解决**：SSL/TLS 模式必须设为 **Full**，这样 Cloudflare 到你服务器之间也走 HTTPS。

### 坑5：SSH 密码含特殊字符导致连接失败

**现象**：使用 `sshpass` 传密码时，密码中的 `!`、`}`、`(` 等字符被 shell 解释。

**解决**：使用单引号包裹密码，或在 Vultr 控制台重置为简单密码。

### 坑6：Gost 方案的局限（已弃用）

**现象**：最初使用 Gost `http2` 协议，无法走 Cloudflare CDN；改用 `mwss` 后，iOS 小火箭不支持该协议。

**解决**：放弃 Gost，迁移到 V2Ray (VMess + WebSocket + TLS) + Nginx 方案。所有主流客户端原生支持。

---

## 八、Claude Code SSH 远程操作 VPS 的方法

Claude Code 可以通过 Bash 工具执行 SSH 命令，直接操作远程 VPS。如果你不熟悉 Linux 命令行，可以让 Claude Code 代为操作。

### 8.1 安装 sshpass

Mac 上 SSH 命令行无法交互输入密码，需要 `sshpass`：

```bash
HOMEBREW_NO_AUTO_UPDATE=1 brew install hudochenkov/sshpass/sshpass
```

> `HOMEBREW_NO_AUTO_UPDATE=1` 是为了跳过 Homebrew 自动更新，否则可能卡很久。

### 8.2 SSH 命令模板

```bash
sshpass -p '你的VPS密码' ssh -o StrictHostKeyChecking=no \
  -o PreferredAuthentications=password \
  -o PubkeyAuthentication=no \
  root@你的VPS_IP "要执行的命令"
```

### 8.3 执行多行命令（用 heredoc）

```bash
sshpass -p '你的VPS密码' ssh -o StrictHostKeyChecking=no \
  -o PreferredAuthentications=password \
  -o PubkeyAuthentication=no \
  root@你的VPS_IP << 'REMOTE_EOF'
echo "第一条命令"
echo "第二条命令"
cat > /path/to/file << 'EOF'
文件内容
EOF
REMOTE_EOF
```

### 8.4 注意事项

- 密码含特殊字符时**必须**用单引号包裹（双引号会解释 `!` 等特殊字符）
- `-o PreferredAuthentications=password -o PubkeyAuthentication=no` 强制使用密码认证
- heredoc 方式可以在远程创建文件、写入配置
- 每次 SSH 调用是独立的，不保持会话状态
- 更安全的方式是配置 SSH 密钥认证（`ssh-keygen` + `ssh-copy-id`），避免密码出现在命令行中

---

## 九、客户端配置

### 9.1 连接参数汇总

#### CDN 模式（推荐，抗封锁）
| 项目 | 值 |
|------|-----|
| **协议** | VMess |
| **地址** | blog.example.com |
| **端口** | 443 |
| **UUID** | 00000000-0000-4000-8000-000000000001 |
| **alterId** | 0 |
| **加密** | auto |
| **传输** | WebSocket |
| **Path** | /ray |
| **TLS** | 开启 |

#### 直连模式（更快，但 IP 被封就不可用）
| 项目 | 值 |
|------|-----|
| **协议** | VMess |
| **地址** | 203.0.113.10 |
| **端口** | 443 |
| **UUID** | 00000000-0000-4000-8000-000000000001 |
| **alterId** | 0 |
| **加密** | auto |
| **传输** | WebSocket |
| **Host** | blog.example.com |
| **Path** | /ray |
| **TLS** | 开启 |
| **允许不安全** | 是（因为直连 IP，证书域名不匹配） |

### 9.2 iOS 小火箭 (Shadowrocket) 配置

#### CDN 模式节点（一步步来）
1. 打开小火箭，点右上角 **+** 新建
2. 类型：选 **VMess**
3. 地址：`blog.example.com`
4. 端口：`443`
5. UUID：`00000000-0000-4000-8000-000000000001`
6. 额外 ID（alterId）：`0`
7. 算法：`auto`
8. 点进 **传输方式**，选 **websocket**
   - Host：`blog.example.com`
   - 路径（Path）：`/ray`
9. 返回上一页，打开 **TLS** 开关
10. 点右上角 **保存**
11. 回到主页面，选中这个节点，点顶部开关连接

#### 直连模式节点
操作同上，但以下字段不同：
- 地址改为：`203.0.113.10`
- 传输方式里 Host 填：`blog.example.com`（必须填，用于 TLS SNI）
- TLS -> **允许不安全：打开**（因为证书是颁发给域名的，直连 IP 会报证书不匹配）

### 9.3 Mac Clash for Windows 配置

#### 方法：通过文件导入

1. 将下面的 YAML 内容保存为一个 `.yaml` 文件（如 `VPS-Tokyo.yaml`）
2. 打开 Clash for Windows
3. 切换到 **Profiles** 页面
4. 点击 **Import** 按钮，选择刚保存的文件
5. 导入后点击该配置使其**选中**（高亮状态）
6. 切换到 **General** 页面，打开 **System Proxy**
7. 在 **Proxies** 页面可以切换 CDN / 直连 / 直连模式

```yaml
mixed-port: 7890
allow-lan: true
mode: Rule
log-level: info
external-controller: 127.0.0.1:9090

proxies:
  - name: "Tokyo-VMess-CDN"
    type: vmess
    server: blog.example.com
    port: 443
    uuid: 00000000-0000-4000-8000-000000000001
    alterId: 0
    cipher: auto
    tls: true
    network: ws
    ws-opts:
      path: /ray

  - name: "Tokyo-VMess-Direct"
    type: vmess
    server: 203.0.113.10
    port: 443
    uuid: 00000000-0000-4000-8000-000000000001
    alterId: 0
    cipher: auto
    tls: true
    skip-cert-verify: true
    network: ws
    ws-opts:
      path: /ray
      headers:
        Host: blog.example.com

proxy-groups:
  - name: "🚀 节点选择"
    type: select
    proxies:
      - Tokyo-VMess-CDN
      - Tokyo-VMess-Direct
      - DIRECT

  - name: "📹 YouTube"
    type: select
    proxies:
      - "🚀 节点选择"

  - name: "🌎 国外媒体"
    type: select
    proxies:
      - "🚀 节点选择"

  - name: "🍎 苹果服务"
    type: select
    proxies:
      - DIRECT
      - "🚀 节点选择"

  - name: "🎯 全球直连"
    type: select
    proxies:
      - DIRECT
      - "🚀 节点选择"

  - name: "🐟 漏网之鱼"
    type: select
    proxies:
      - "🚀 节点选择"
      - DIRECT

rules:
  - DOMAIN-SUFFIX,local,DIRECT
  - IP-CIDR,127.0.0.0/8,DIRECT
  - IP-CIDR,172.16.0.0/12,DIRECT
  - IP-CIDR,192.168.0.0/16,DIRECT
  - IP-CIDR,10.0.0.0/8,DIRECT
  - DOMAIN-SUFFIX,apple.com,🍎 苹果服务
  - DOMAIN-SUFFIX,icloud.com,🍎 苹果服务
  - DOMAIN-SUFFIX,youtube.com,📹 YouTube
  - DOMAIN-SUFFIX,googlevideo.com,📹 YouTube
  - DOMAIN-SUFFIX,ytimg.com,📹 YouTube
  - DOMAIN-SUFFIX,netflix.com,🌎 国外媒体
  - DOMAIN-SUFFIX,netflix.net,🌎 国外媒体
  - DOMAIN-SUFFIX,nflxvideo.net,🌎 国外媒体
  - DOMAIN-SUFFIX,google.com,🚀 节点选择
  - DOMAIN-SUFFIX,gmail.com,🚀 节点选择
  - DOMAIN-SUFFIX,github.com,🚀 节点选择
  - DOMAIN-SUFFIX,twitter.com,🚀 节点选择
  - DOMAIN-SUFFIX,x.com,🚀 节点选择
  - DOMAIN-SUFFIX,openai.com,🚀 节点选择
  - DOMAIN-SUFFIX,chatgpt.com,🚀 节点选择
  - DOMAIN-SUFFIX,anthropic.com,🚀 节点选择
  - DOMAIN-SUFFIX,claude.ai,🚀 节点选择
  - DOMAIN-SUFFIX,cn,🎯 全球直连
  - DOMAIN-SUFFIX,baidu.com,🎯 全球直连
  - DOMAIN-SUFFIX,taobao.com,🎯 全球直连
  - DOMAIN-SUFFIX,jd.com,🎯 全球直连
  - DOMAIN-SUFFIX,alipay.com,🎯 全球直连
  - DOMAIN-SUFFIX,weibo.com,🎯 全球直连
  - DOMAIN-SUFFIX,zhihu.com,🎯 全球直连
  - GEOIP,CN,🎯 全球直连
  - MATCH,🐟 漏网之鱼
```

> **注意**：不要手动编辑 Clash 的 `~/.config/clash/profiles/` 目录下的文件，Clash 重启后会覆盖你的修改。必须通过 Import 导入。

---

## 十、CDN 模式 vs 直连模式性能对比

| 指标 | 直连 VPS | 走 CDN | 说明 |
|------|---------|--------|------|
| **Ping** | ~73ms | ~192ms | CDN 多一跳 |
| **TCP 连接** | ~77ms | ~232ms | |
| **HTTPS 总耗时** | ~246ms | ~975ms | |
| **抗封锁** | IP 被封就挂 | Cloudflare 不封就能用 | CDN 核心价值 |
| **适用场景** | 日常速度优先 | 稳定性优先/IP 被封时 | |

建议同时保留两种模式，通过 Clash / 小火箭随时切换。

---

## 十一、常用运维命令

```bash
# 查看 V2Ray 状态
docker ps | grep v2ray
docker logs v2ray

# 重启 V2Ray
docker restart v2ray

# 查看 Nginx 状态
systemctl status nginx
tail -20 /var/log/nginx/error.log

# 重启 Nginx
systemctl restart nginx

# 查看端口监听（确认 443 和 10000 都在）
ss -tlnp | grep -E '(443|80|10000)'

# 更新 V2Ray 镜像
docker pull v2fly/v2fly-core
docker stop v2ray && docker rm v2ray
docker run -d --name v2ray \
  -e TZ=Asia/Shanghai \
  -v /etc/v2ray:/etc/v2ray \
  -p 127.0.0.1:10000:10000 \
  --restart always \
  v2fly/v2fly-core run -c /etc/v2ray/config.json

# 手动续期证书（需要先暂时关闭 Cloudflare 橙色云朵改为灰色）
systemctl stop nginx
certbot renew
systemctl start nginx
# 续期完毕后记得把 Cloudflare 改回橙色云朵

# 查看证书过期时间
certbot certificates
```

---

## 十二、故障排查流程

连不上了？按以下顺序排查：

### Step 1：确认 VPS 是否存活
```bash
ping 203.0.113.10
```
如果 ping 不通，可能 VPS 被墙或 VPS 宕机，登录 Vultr 控制台查看。

### Step 2：确认服务是否运行
```bash
docker ps | grep v2ray
systemctl status nginx
```

### Step 3：检查 Nginx 错误日志
```bash
tail -50 /var/log/nginx/error.log
```
如果看到 `upstream prematurely closed connection`，说明 V2Ray 没有正确接收请求，检查 V2Ray 配置中的 `listen` 是否为 `0.0.0.0`。

### Step 4：检查 V2Ray 日志
```bash
docker logs --tail 50 v2ray
```

### Step 5：检查 Cloudflare 设置
- SSL/TLS 是否为 Full？
- Security Level 是否为 Essentially Off？
- DNS 记录是否为橙色云朵？

### Step 6：证书是否过期？
```bash
certbot certificates
```
如果过期了，参照上面的手动续期步骤。

---

## 十三、如果要换一台新 VPS

如果当前 IP 被封或者要迁移，只需要：

1. 在 Vultr 新建一台 VPS，记录新 IP
2. 按第五节从头配置新 VPS（所有命令都可以直接复制粘贴）
3. 在 Cloudflare 更新 blog 的 A 记录为新 IP
4. 客户端配置**不需要改**（CDN 模式的地址是域名，不是 IP）
5. 只需更新直连模式节点的 IP 地址

> 这就是走 CDN 的最大优势：换 IP 后客户端无感切换。

---

## 十四、参考文档

- 原教程（左耳朵耗子）：https://github.com/haoel/haoel.github.io
- V2Ray 教程：v2ray-step-by-step-transifex/zh_CN/
- V2Ray 官方文档：https://www.v2fly.org/
- Cloudflare CDN 配置：v2ray-step-by-step-transifex/zh_CN/advanced/cdn.md
- Certbot 文档：https://certbot.eff.org/

---

*文档由 Claude Code 生成*
*最后更新：2026-03-22*
