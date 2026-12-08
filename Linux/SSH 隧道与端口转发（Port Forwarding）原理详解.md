# **SSH 隧道与端口转发（Port Forwarding）原理详解**

首先需要区分 SSH 的两个参数，它们大小写不同，作用也完全不同：

| 参数           | 英文               | 作用                       |
| -------------- | ------------------ | -------------------------- |
| `-l`（小写 L） | Login Name         | 指定 SSH 登录用户名        |
| `-L`（大写 L） | Local Forwarding   | 本地端口转发               |
| `-R`           | Remote Forwarding  | 远程端口转发               |
| `-D`           | Dynamic Forwarding | 动态端口转发（SOCKS 代理） |

例如：

```
ssh -L 3307:127.0.0.1:3306 root@192.168.1.100
```

通过这条命令，你可以访问本地的 `127.0.0.1:3307`，间接访问远程服务器的 `127.0.0.1:3306` MySQL 服务，即使远程服务器没有对外开放 3306 端口。

# **一、什么是 SSH 隧道？**

SSH 全称 Secure Shell，是一种加密的网络通信协议，默认使用 TCP 22 端口。

SSH 不仅可以用于远程登录，还可以用于：

- 远程执行命令
- 文件传输（SCP、SFTP）
- 本地端口转发
- 远程端口转发
- 动态 SOCKS 代理
- 跳板机访问
- 通过加密连接传输其他应用层协议的数据

SSH 隧道（SSH Tunnel）的本质是：**将其他 TCP 连接的数据封装到 SSH 协议的加密通信通道中进行传输，然后在另一端解封装并转发给目标服务。**

![alt text](/images/Linux/ssh%20隧道与端口转发/image-1.png)

MySQL 客户端不需要理解 SSH 协议，SSH 客户端和服务端负责加密、解密以及数据转发。

SSH 隧道并不是修改操作系统的路由表，也不是通过 iptables 实现 NAT，而是由 SSH 客户端和服务端在应用层建立 TCP 连接，并在连接之间转发字节流。

# **二、SSH -L 命令语法详解**

```
ssh -L [bind_address:]port:host:hostport user@ssh_server
```

| 参数           | 含义                         |
| -------------- | ---------------------------- |
| `bind_address` | 本地监听的 IP 地址           |
| `port`         | 本地监听的端口               |
| `host`         | SSH 服务端需要访问的目标主机 |
| `hostport`     | 目标主机的服务端口           |
| `user`         | SSH 登录用户名               |
| `ssh_server`   | SSH 服务器地址               |

OpenSSH 官方文档明确说明，`-L` 会在客户端创建监听 Socket，并由远程机器建立到目标服务的连接。

例如：

```
ssh -L 127.0.0.1:3307:192.168.1.200:3306 \
    root@192.168.1.100
```

这条命令涉及三台机器：

| 机器 | 地址          | 作用                   |
| ---- | ------------- | ---------------------- |
| A    | 本地计算机    | SSH 客户端             |
| B    | 192.168.1.100 | SSH 服务端、中转服务器 |
| C    | 192.168.1.200 | MySQL 数据库服务器     |

**B 和 C 可以是同一台服务器，也可以是不同的服务器。**

只要 B 能够访问 C 的 3306 端口，就可以通过 SSH 隧道进行转发。

# **三、SSH 隧道底层实现原理**

## **3.1 建立 SSH TCP 连接**

执行：

```
ssh -N -L 3307:192.168.1.200:3306 \
    root@192.168.1.100
```

SSH 客户端首先与 SSH 服务端建立 TCP 连接。

假设本地 IP 为 `192.168.1.10`，操作系统分配的临时端口为 `52138`。

```
192.168.1.10:52138
        ↓
192.168.1.100:22
```

这个过程包含：

1. TCP 三次握手。
2. SSH 协议版本协商。
3. 密钥交换与服务器身份验证。
4. 建立加密通信。
5. SSH 用户身份认证。

完成之后，就建立了一条可以持续传输数据的 SSH 连接。

## **3.2 SSH 客户端创建监听 Socket**

SSH 客户端在本地创建 TCP Socket，底层逻辑类似于：

```
socket(AF_INET, SOCK_STREAM, 0);

bind(socket_fd, "127.0.0.1:3307");

listen(socket_fd, backlog);

accept(socket_fd, ...);
```

以上是简化的 C 语言伪代码，并不是 OpenSSH 的实际源码。

此时，本地 SSH 进程开始监听 3307 端口。

可以通过以下命令验证：

```
ss -lntp | grep 3307
```

输出示例：

```
LISTEN 0 128 127.0.0.1:3307 0.0.0.0:* users:(("ssh",pid=12345,fd=5))
```

注意监听 3307 端口的进程是 `ssh`，而不是 `mysqld`。

此时，远程 SSH 服务端通常还没有连接 MySQL，因为本地还没有客户端访问 3307 端口。

## **3.3 MySQL 客户端连接本地端口**

执行：

```
mysql -h 127.0.0.1 -P 3307 -u root -p
```

MySQL 客户端认为自己正在连接：

```
127.0.0.1:3307
```

实际上接收这个 TCP 连接的是 SSH 客户端。

SSH 客户端通过 `accept()` 接收连接，然后通过已经建立的 SSH 加密连接，通知远程 SSH 服务端建立目标连接。

## **3.4 SSH 客户端发送 Channel Open 请求**

这是理解 SSH 隧道最核心的部分。

SSH 协议中存在一个概念：**Channel（逻辑通道）**。

对于 `ssh -L`，SSH 客户端会发送类型为 `direct-tcpip` 的通道建立请求。

根据 RFC 4254 第 7.2 节，简化后的消息结构如下：

```
SSH_MSG_CHANNEL_OPEN

channel type: direct-tcpip

sender channel: 1

initial window size: ...

maximum packet size: ...

host to connect: 192.168.1.200

port to connect: 3306

originator IP address: 127.0.0.1

originator port: 52139
```

这个消息相当于 SSH 客户端告诉 SSH 服务端：

> 请帮我连接 192.168.1.200:3306，并为这个连接建立一个独立的数据传输通道。

## **3.5 SSH 服务端连接目标服务**

SSH 服务端收到 `direct-tcpip` 请求后，检查是否允许端口转发。

如果允许，则创建一个新的 TCP Socket，并连接：

```
192.168.1.200:3306
```

底层逻辑类似于：

```
socket(AF_INET, SOCK_STREAM, 0);

connect(socket_fd, "192.168.1.200:3306");
```

连接成功后，SSH 服务端向 SSH 客户端返回：

```
SSH_MSG_CHANNEL_OPEN_CONFIRMATION
```

如果连接失败，则返回：

```
SSH_MSG_CHANNEL_OPEN_FAILURE
```

例如目标服务没有启动，就可能看到：

```
channel 2: open failed: connect failed: Connection refused
```

## **3.6 开始双向数据转发**

连接建立完成之后，SSH 客户端和服务端分别负责读取 Socket 数据、封装 SSH 消息、解封装并写入另一个 Socket。

下面是完整的时序图。

![alt text](/images/Linux/ssh%20隧道与端口转发/image-2.png)

以 MySQL 为例：目标服务先发送 MySQL 握手消息，随后客户端和服务端通过隧道进行认证及 SQL 数据交互。

之后的数据传输会一直持续，直到应用连接关闭或 SSH 隧道断开。

# **四、实际上建立了几个 TCP 连接？**

这是 SSH 隧道非常重要的一个知识点。

假设只有一个 MySQL 客户端连接，那么总共涉及三个独立的 TCP 连接。

![alt text](/images/Linux/ssh%20隧道与端口转发/image-3.png)

| TCP 连接 | 源地址              | 目标地址           |
| -------- | ------------------- | ------------------ |
| 连接 1   | 127.0.0.1:52139     | 127.0.0.1:3307     |
| 连接 2   | 192.168.1.10:52138  | 192.168.1.100:22   |
| 连接 3   | 192.168.1.100:48216 | 192.168.1.200:3306 |

这三个 TCP 连接拥有各自独立的：

- TCP 三次握手
- Socket 文件描述符
- TCP 序列号
- 发送缓冲区和接收缓冲区
- TCP 流量控制
- TCP 拥塞控制
- TCP 连接状态

SSH 不会把原始 TCP/IP 数据包直接转发给目标服务器，而是读取 TCP 中的应用层字节流，再通过 SSH 通道传输。

**因此，SSH 端口转发本质上是一种加密的 TCP 代理。**

# **五、SSH Channel 多路复用机制**

假设你同时打开了三个 MySQL 客户端，或者你的 .NET 程序通过数据库连接池创建了多个数据库连接。

SSH 是否需要重新建立多个 22 端口连接？

答案是：**不需要，同一个 SSH 隧道可以承载多个独立的逻辑通道。**

![alt text](/images/Linux/ssh%20隧道与端口转发/image-4.png)

多个独立的 Channel 共享一条底层 SSH TCP 连接。

SSH 协议通过 Channel ID 区分不同连接的数据，并为每个 Channel 提供独立的窗口流量控制。

这也是为什么一个 SSH 隧道就可以供多个应用连接使用。

不过，多路复用也存在一个缺点：所有 Channel 共享底层 TCP 连接，如果底层 TCP 出现丢包、重传或断开，多个 Channel 都可能受到影响。

# **六、SSH -L 实战 Demo**

## **6.1 访问远程 MySQL**

假设远程 MySQL 只监听：

```
127.0.0.1:3306
```

外部机器无法直接访问。

建立 SSH 隧道：

```
ssh -N \
    -L 3307:127.0.0.1:3306 \
    root@192.168.1.100
```

本地连接：

```
mysql -h 127.0.0.1 -P 3307 -u root -p
```

这里有两个 `127.0.0.1`，但含义不同。

```
ssh -L 127.0.0.1:3307:127.0.0.1:3306 root@192.168.1.100
```

| 地址               | 含义                    |
| ------------------ | ----------------------- |
| 第一个 `127.0.0.1` | 本地 SSH 客户端所在机器 |
| 第二个 `127.0.0.1` | 远程 SSH 服务端所在机器 |

这是初学 SSH 隧道时最容易混淆的地方。

## **6.2 通过跳板机访问内网数据库**

```
ssh -N \
    -L 3307:10.0.0.20:3306 \
    admin@203.0.113.10
```

然后本地连接：

```
mysql -h 127.0.0.1 -P 3307 -u dbuser -p
```

这样不需要给 RDS 开放公网访问权限，但需要允许跳板机访问 RDS 的内网端口。

## **6.3 访问远程 Redis**

```
ssh -N \
    -L 6380:127.0.0.1:6379 \
    root@192.168.1.100
```

本地访问：

```
redis-cli -h 127.0.0.1 -p 6380
```

## **6.4 访问远程 PostgreSQL**

```
ssh -N \
    -L 5433:127.0.0.1:5432 \
    root@192.168.1.100
```

本地访问：

```
psql -h 127.0.0.1 -p 5433 -U postgres
```

## **6.5 访问远程 Web 服务**

假设远程服务器运行了一个 ASP.NET Core Web API：

```
http://127.0.0.1:5000
```

建立隧道：

```
ssh -N \
    -L 8080:127.0.0.1:5000 \
    root@192.168.1.100
```

本地浏览器访问：

```
http://127.0.0.1:8080
```

或者：

```
curl http://127.0.0.1:8080/api/users
```

不需要配置 Nginx，也不需要对外开放 Kestrel 的 5000 端口。

## **6.6 一次映射多个端口**

假设这些服务都监听在 SSH 服务器本机：

```
ssh -N \
    -L 13306:127.0.0.1:3306 \
    -L 16379:127.0.0.1:6379 \
    -L 19200:127.0.0.1:9200 \
    -L 19530:127.0.0.1:19530 \
    -L 15672:127.0.0.1:15672 \
    -L 19000:127.0.0.1:9000 \
    -L 19001:127.0.0.1:9001 \
    root@192.168.1.100
```

| 服务              | 本地访问端口 | 远程端口 |
| ----------------- | ------------ | -------- |
| MySQL             | 13306        | 3306     |
| Redis             | 16379        | 6379     |
| Elasticsearch     | 19200        | 9200     |
| Milvus            | 19530        | 19530    |
| RabbitMQ 管理界面 | 15672        | 15672    |
| MinIO API         | 19000        | 9000     |
| MinIO Console     | 19001        | 9001     |

这样可以减少中间件管理端口暴露在公网中的风险。

以上使用的是示例地址和常见服务端口，实际需要根据 Docker 端口映射、RDS 地址以及服务监听配置进行调整。

# **七、SSH 隧道常用参数**

| 参数   | 作用                         |
| ------ | ---------------------------- |
| `-L`   | 本地端口转发                 |
| `-R`   | 远程端口转发                 |
| `-D`   | 动态端口转发                 |
| `-N`   | 不执行远程命令               |
| `-f`   | 认证后进入后台运行           |
| `-T`   | 禁止分配伪终端               |
| `-C`   | 启用 SSH 数据压缩            |
| `-g`   | 允许其他主机访问本地转发端口 |
| `-p`   | 指定 SSH 服务端端口          |
| `-i`   | 指定 SSH 私钥                |
| `-v`   | 输出调试信息                 |
| `-vvv` | 输出更详细的调试信息         |
| `-o`   | 指定 SSH 配置选项            |
| `-J`   | 指定 SSH 跳板机              |

## **7.1 后台运行 SSH 隧道**

```
ssh -fNT \
    -L 3307:127.0.0.1:3306 \
    root@192.168.1.100
```

其中：

```
-f：后台运行
-N：不执行远程命令
-T：不分配伪终端
```

## **7.2 SSH 心跳检测**

```
ssh -fNT \
    -o ServerAliveInterval=30 \
    -o ServerAliveCountMax=3 \
    -o ExitOnForwardFailure=yes \
    -L 3307:127.0.0.1:3306 \
    root@192.168.1.100
```

| 配置                       | 作用                                            |
| -------------------------- | ----------------------------------------------- |
| `ServerAliveInterval=30`   | 一段时间未收到服务器数据时，发送 SSH 层探测消息 |
| `ServerAliveCountMax=3`    | 连续多次探测未得到响应后断开                    |
| `ExitOnForwardFailure=yes` | 无法建立所请求的端口转发时退出                  |

注意，`ExitOnForwardFailure=yes` 可以检测本地端口绑定失败等问题，但不能保证目标 MySQL 服务一定能够连接成功。

# **八、bind_address 监听地址详解**

## **8.1 只允许本机访问**

```
ssh -N \
    -L 127.0.0.1:3307:127.0.0.1:3306 \
    root@192.168.1.100
```

监听：

```
127.0.0.1:3307
```

只有当前机器能够访问。

## **8.2 允许其他机器访问**

```
ssh -N -g \
    -L 0.0.0.0:3307:127.0.0.1:3306 \
    root@192.168.1.100
```

监听：

```
0.0.0.0:3307
```

假设本地计算机 IP 为 `192.168.1.10`，其他局域网机器就可以通过：

```
mysql -h 192.168.1.10 -P 3307 -u root -p
```

访问远程数据库。

不过这相当于将本地计算机变成了一个 TCP 转发代理。通常建议绑定 `127.0.0.1`，避免不必要的端口暴露。

# **九、SSH -L、-R、-D 的区别**

-L 本地转发-R 远程转发-D 动态转发

ssh -N -R 18080:127.0.0.1:8080 user\@server

在远程监听端口，由本地 SSH 客户端连接固定目标。

## **9.1&#x20;**`-L`**&#x20;本地端口转发**

```
ssh -N -L 3307:127.0.0.1:3306 user@server
```

适用场景：本地访问远程内网服务。

## **9.2&#x20;**`-R`**&#x20;远程端口转发**

```
ssh -N -R 18080:127.0.0.1:8080 user@server
```

适用场景：远程服务器访问本地开发环境。

例如本地启动了一个 ASP.NET Core 服务：

```
127.0.0.1:8080
```

远程服务器执行：

```
curl http://127.0.0.1:18080
```

就可以通过隧道访问本地开发服务。

这也是一种反向隧道，可以用于授权的内网穿透场景。

## **9.3&#x20;**`-D`**&#x20;动态端口转发**

```
ssh -N -D 1080 user@server
```

SSH 客户端会在本地创建 SOCKS 代理。

```
curl --socks5-hostname 127.0.0.1:1080 https://example.com
```

与 `-L` 不同，`-D` 不需要提前指定目标 IP 和端口，而是由应用程序通过 SOCKS 协议动态指定。

## **9.4 三种方式对比**

| 特性             | -L             | -R               | -D               |
| ---------------- | -------------- | ---------------- | ---------------- |
| 监听位置         | 本地           | 远程             | 本地             |
| 目标连接发起位置 | 远程           | 本地             | 远程             |
| 目标地址         | 固定           | 固定             | 动态             |
| SOCKS 代理       | 否             | 普通固定转发时否 | 是               |
| 访问内网数据库   | 适合           | 视场景而定       | 视客户端支持而定 |
| 远程访问本地服务 | 不适合典型场景 | 适合             | 不适合典型场景   |
| 数据传输         | 双向           | 双向             | 双向             |

这里的本地转发、远程转发，指的是**监听端口的位置**，并不是数据只能从一个方向传输。

# **十、SSH 服务端相关配置**

SSH 服务端配置文件：

```
vim /etc/ssh/sshd_config
```

常见配置：

```
AllowTcpForwarding yes

GatewayPorts no

PermitOpen any

PermitListen any

DisableForwarding no
```

| 配置                 | 作用                             |
| -------------------- | -------------------------------- |
| `AllowTcpForwarding` | 是否允许 TCP 端口转发            |
| `GatewayPorts`       | 控制远程转发端口的监听地址       |
| `PermitOpen`         | 限制本地转发允许连接的目标地址   |
| `PermitListen`       | 限制远程转发允许监听的地址和端口 |
| `DisableForwarding`  | 禁止转发功能                     |

例如，只允许访问指定的 MySQL 服务：

```
Match User tunneluser
    AllowTcpForwarding local
    PermitOpen 127.0.0.1:3306
    X11Forwarding no
    AllowAgentForwarding no
    PermitTTY no
```

修改后，先检查配置语法：

```
sshd -t
```

查看实际生效配置：

```
sshd -T | grep -Ei 'forwarding|gatewayports|permitopen|permitlisten'
```

重新加载服务：

```
# CentOS / RHEL
systemctl reload sshd

# Debian / Ubuntu
systemctl reload ssh
```

远程修改 SSH 配置时，建议保留当前 SSH 会话，验证新连接正常之后再退出，避免配置错误导致无法登录。

# **十一、使用 \~/.ssh/config 管理隧道**

如果经常使用 SSH 隧道，不需要每次输入很长的命令。

```
vim ~/.ssh/config
```

配置：

```
Host dev-tunnel
    HostName 192.168.1.100
    User admin
    Port 22

    IdentityFile ~/.ssh/id_ed25519

    LocalForward 3307 127.0.0.1:3306
    LocalForward 6380 127.0.0.1:6379
    LocalForward 8080 127.0.0.1:5000

    ServerAliveInterval 30
    ServerAliveCountMax 3
    ExitOnForwardFailure yes
```

启动：

```
ssh -NT dev-tunnel
```

后台启动：

```
ssh -fNT dev-tunnel
```

以后需要修改端口映射，直接修改 SSH 配置文件即可，重新建立隧道后生效。

# **十二、使用 Linux 命令验证底层原理**

可以做一个完整的实验，观察 SSH 隧道创建 TCP 连接的过程。

## **12.1 远程启动 HTTP 服务**

在远程 Linux 服务器上：

```
mkdir -p /tmp/ssh-tunnel-demo

cd /tmp/ssh-tunnel-demo

echo "Hello SSH Tunnel" > index.html

python3 -m http.server 8000 --bind 127.0.0.1
```

## **12.2 本地建立 SSH 隧道**

```
ssh -vvv -NT \
    -L 18000:127.0.0.1:8000 \
    root@192.168.1.100
```

可以观察到类似调试日志：

```
Local forwarding listening on 127.0.0.1 port 18000.

channel 0: new port-listener
```

## **12.3 本地发起 HTTP 请求**

另外打开一个终端：

```
curl http://127.0.0.1:18000
```

输出：

```
Hello SSH Tunnel
```

SSH 调试日志可能出现：

```
Connection to port 18000 forwarding to 127.0.0.1 port 8000 requested.

channel 2: new direct-tcpip
```

具体 Channel 编号和日志格式取决于 OpenSSH 版本。

## **12.4 查看 Socket 连接**

本地执行：

```
ss -lntp | grep 18000

ss -ntp | grep ssh
```

如果是 macOS：

```
lsof -nP -iTCP:18000

lsof -nP -iTCP -sTCP:ESTABLISHED
```

远程执行：

```
ss -ntp | grep 8000
```

由于 `curl` 请求可能很快结束，可以使用 `nc 127.0.0.1 18000` 保持连接，以便观察 Socket 状态。

## **12.5 使用 tcpdump 抓包**

本地 Linux：

```
# 查看 SSH 加密通信
tcpdump -i any -nn 'host 192.168.1.100 and tcp port 22'
```

```
# 查看本地 HTTP 通信
tcpdump -i lo -nn -A tcp port 18000
```

远程 Linux：

```
# 查看 SSH 服务端与 HTTP 服务的通信
tcpdump -i lo -nn -A tcp port 8000
```

你会发现：

| 抓包位置        | 能否看到原始 HTTP 内容         |
| --------------- | ------------------------------ |
| 本地 18000 端口 | 可以                           |
| SSH 22 端口     | 无法直接看到加密后的 HTTP 内容 |
| 远程 8000 端口  | 可以                           |

这说明 SSH 的加密范围只覆盖 SSH 客户端到 SSH 服务端之间的通信。

如果 SSH 服务端和目标服务不在同一台机器上，服务端到目标服务之间的连接是否加密，取决于目标应用协议本身，例如 HTTPS、MySQL TLS 等。

# **十三、从 C#.NET Socket 编程角度理解**

如果不考虑 SSH 协议本身的认证、加密和 Channel 多路复用，单纯实现 TCP 端口转发，其实就是一个 TCP Proxy。

可以通过 `TcpListener`、`TcpClient`、`NetworkStream` 和异步任务实现一个简化版本。

```
using System.Net;
using System.Net.Sockets;

var listener = new TcpListener(
    IPAddress.Loopback, 3307);

listener.Start();

Console.WriteLine("Listening on 127.0.0.1:3307");

while (true)
{
    var client = await listener.AcceptTcpClientAsync();

    _ = ForwardAsync(client);
}

static async Task ForwardAsync(TcpClient client)
{
    using (client)
    using (var target = new TcpClient())
    {
        try
        {
            await target.ConnectAsync(
                "192.168.1.200", 3306);

            using var clientStream = client.GetStream();
            using var targetStream = target.GetStream();

            // 客户端 -> 目标服务器
            var upload = clientStream.CopyToAsync(
                targetStream);

            // 目标服务器 -> 客户端
            var download = targetStream.CopyToAsync(
                clientStream);

            await Task.WhenAny(upload, download);
        }
        catch (Exception ex)
        {
            Console.WriteLine(ex.Message);
        }
    }
}
```

这段代码实现了最基础的 TCP 双向转发：

```
MySQL Client
      ↕
C# TcpListener :3307
      ↕
C# TcpClient
      ↕
MySQL Server :3306
```

但是它不是完整的 SSH 隧道，因为它没有实现：

- SSH 身份认证与密钥交换
- 数据加密和完整性校验
- SSH Channel 多路复用
- Channel 窗口流量控制
- 完整的 TCP 半关闭处理
- 连接超时、取消及资源限制

而且这个示例在任意一个方向复制结束后就关闭整个连接，可能丢弃另一个方向尚未传输完毕的数据，因此仅适合用于学习 TCP 代理原理，不适合直接用于生产环境。

OpenSSH 可以理解为在 TCP 代理的基础上，实现了一套完整的安全通信协议及多通道管理机制。

# **十四、SSH 隧道与其他转发技术对比**

| 特性       | SSH 隧道           | Nginx Stream       | iptables DNAT | SOCKS5         | VPN        |
| ---------- | ------------------ | ------------------ | ------------- | -------------- | ---------- |
| 实现方式   | 加密 TCP 代理      | TCP/UDP 代理       | 网络地址转换  | 应用层代理协议 | 虚拟网络   |
| 默认加密   | SSH 链路加密       | 否                 | 否            | 否             | 通常加密   |
| 转发 TCP   | 支持               | 支持               | 支持          | 支持           | 支持       |
| 转发 UDP   | 普通端口转发不支持 | 支持               | 支持          | 协议支持       | 支持       |
| 修改路由表 | 不需要             | 不需要             | 通常不需要    | 不需要         | 通常需要   |
| 多路复用   | SSH Channel        | 非 SSH 式多路复用  | 不适用        | 通常独立连接   | 取决于协议 |
| 适用场景   | 安全访问远程服务   | 服务代理、负载均衡 | 网络端口映射  | 动态代理       | 网络互联   |

# **十五、常见问题排查**

| 错误                          | 原因                                   |
| ----------------------------- | -------------------------------------- |
| `Address already in use`      | 本地监听端口已被占用                   |
| `Permission denied`           | SSH 身份认证失败或监听端口权限不足     |
| `Connection refused`          | SSH 服务或目标服务未监听、主动拒绝连接 |
| `Connection timed out`        | 网络不通、防火墙拦截等                 |
| `administratively prohibited` | SSH 服务端禁止该转发请求               |
| `Broken pipe`                 | SSH 底层连接中断                       |
| `Could not resolve hostname`  | 主机名解析失败                         |

排查时可以按照以下顺序：

```
# 1. 检查 SSH 连接
ssh -v user@server

# 2. 检查本地监听端口
ss -lntp | grep 3307

# 3. 检查 SSH 服务端能否访问目标
# 在 SSH 服务端执行
nc -vz 192.168.1.200 3306

# 4. 查看详细的 SSH 隧道日志
ssh -vvv -NT \
    -L 3307:192.168.1.200:3306 \
    user@server
```

# **十七、总结**

SSH `-L` 端口转发主要涉及以下核心知识：

```
SSH Port Forwarding
├── TCP Socket
│   ├── socket()
│   ├── bind()
│   ├── listen()
│   ├── accept()
│   └── connect()
├── SSH Protocol
│   ├── Transport Layer
│   ├── Key Exchange
│   ├── Authentication
│   └── Connection Protocol
├── SSH Channel
│   ├── direct-tcpip
│   ├── Channel ID
│   ├── Multiplexing
│   └── Flow Control
└── Data Forwarding
    ├── Read
    ├── Encrypt
    ├── Decrypt
    └── Write
```

最重要的是理解以下四点：

1. SSH 客户端在本地创建监听 Socket。
2. SSH 服务端负责建立到目标服务的 TCP 连接。
3. SSH 客户端与服务端通过加密 Channel 转发应用层字节流。
4. 多个业务 TCP 连接可以复用同一个 SSH TCP 连接。

如果想进一步深入研究底层实现，推荐阅读以下资料：

| 资料                                                                               | 学习内容                        |
| ---------------------------------------------------------------------------------- | ------------------------------- |
| [RFC 4251](https://www.rfc-editor.org/rfc/rfc4251?utm_source=chatgpt.com)          | SSH 协议整体架构                |
| [RFC 4252](https://www.rfc-editor.org/rfc/rfc4252?utm_source=chatgpt.com)          | SSH 用户认证协议                |
| [RFC 4253](https://www.rfc-editor.org/rfc/rfc4253?utm_source=chatgpt.com)          | SSH 传输层协议                  |
| [RFC 4254](https://www.rfc-editor.org/rfc/rfc4254?utm_source=chatgpt.com)          | SSH Channel、端口转发、多路复用 |
| [OpenSSH 源码](https://github.com/openssh/openssh-portable?utm_source=chatgpt.com) | 具体实现                        |
| [SSH 官方命令手册](https://man.openbsd.org/ssh?utm_source=chatgpt.com)             | 命令参数及使用方式              |

其中，**RFC 4254 的第 5 章 Channel Mechanism 和第 7 章 TCP/IP Port Forwarding**，是研究 SSH 隧道与端口转发底层原理最值得阅读的部分。