# 去中心组网

绝大多数组网软件是中心化的，所有设备必须与中心服务器建连才可组网。

EasyTier 是去中心化的，不区分服务器和客户端，只要一个设备可以与虚拟网中任意一个节点通信，就可以加入虚拟网。

## 双节点组网 {#two-nodes}

假设双节点的网络拓扑如下：

```mermaid
flowchart LR
subgraph 节点 A [物理网卡IP: 22.1.1.1]
  nodeA[EasyTier<br/>虚拟 IP: 10.144.144.1]
end
subgraph 节点 B [物理网卡IP: 33.1.1.1]
  nodeB[EasyTier<br/>虚拟 IP: 10.144.144.2]
end
nodeA <-----> nodeB
```

### 步骤

1. 在节点 A 上运行以下命令：

   ```sh
   sudo easytier-core -i 10.144.144.1
   ```

   - `-i` 指定虚拟网的 IP 地址。

   该节点启动后会默认监听以下端口：

   | 协议          | 默认端口    |
   | ------------- | ----------- |
   | TCP           | 11010 (TCP) |
   | UDP           | 11010 (UDP) |
   | WebSocket     | 11011 (TCP) |
   | WebSocket SSL | 11012 (TCP) |
   | WireGuard     | 11011 (UDP) |
   | QUIC          | 11012 (UDP) |
   | FakeTCP       | 11013       |

   可以通过 `-l` 参数指定监听端口，例如：

   | 参数示例                    | 说明                                                                                                                         |
   | --------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
   | `-l 12345`                  | 将端口的基准端口改为 12345，则监听端口为：TCP: 12345, UDP: 12345, WebSocket: 12346, WebSocket SSL: 12347, WireGuard: 12348   |
   | `-l tcp:11010 -l udp:11011` | 将 TCP 端口改为 11010，UDP 端口改为 11011，仅监听这两个端口。支持的协议有 `tcp`、`udp`、`ws`、`wss`、`wg`、`quic`、`faketcp` |
   | `--no-listener`             | 禁止监听端口，会影响非打洞连接的建立。                                                                                       |

### 传输协议说明

| 协议       | 底层传输 | 线缆外观                                     | 适用场景                                             |
| ---------- | -------- | -------------------------------------------- | ---------------------------------------------------- |
| `tcp`      | 标准 TCP | 标准 TCP 数据包 + EasyTier 二进制帧 + Noise 握手（非 TLS） | 默认协议，绝大多数网络可直连                     |
| `udp`      | 标准 UDP | EasyTier UDP 帧（自带多路复用与保活）        | 打洞/直连常用，延迟低                                 |
| `ws`       | TCP + WebSocket | HTTP `Upgrade: websocket`              | 穿透对流量做深度检测、仅放行 HTTP 的防火墙/代理       |
| `wss`      | TCP + TLS + WebSocket | 标准 TLS 握手（自签名证书）+ WebSocket 升级 | 需要"看起来像 TLS"以绕过基于 DPI 的封锁               |
| `wg`       | UDP + WireGuard | WireGuard 协议                              | 与 WireGuard 客户端互通（VPN Portal）                 |
| `quic`     | UDP + QUIC | QUIC（TLS 1.3）                            | 高丢包网络下替代 UDP                                  |
| `faketcp`  | 原始套接字模拟 TCP | 模拟 TCP 数据包                            | 完全封锁 UDP 的网络（需 root/管理员权限）             |

要点：

- `tcp`/`udp` 监听器发出的是**标准 TCP/UDP 数据包**（由操作系统协议栈生成），只是应用层使用 EasyTier 自己的二进制帧格式（4 字节长度 + 协议头 + Noise 加密数据），因此不会被"只放行标准 TCP/UDP"的防火墙丢弃。
- 如果你的网络运营商或防火墙对应用层做深度包检测（DPI），且仅放行常见协议（HTTP/TLS），可以改用 `wss://`（或 `ws://`）作为监听/连接协议，让流量以标准 TLS/HTTP 外观传输。
- 监听端口支持 `tls`、`http` 等扩展协议时，可通过 `-l <protocol>://<ip>:<port>` 指定；具体以 `easytier-core --help` 中 `--listeners` 的说明为准。


2. 在节点 B 上运行以下命令：

   ```sh
   sudo easytier-core -d -p udp://22.1.1.1:11010
   ```

   - `-d` 表示 DHCP 模式，自动分配虚拟 IP。
   - `-p` 指定节点 A 的公网地址和端口。

## 三节点组网

基于双节点组网，第三个节点 C 可以连接到节点 A 或节点 B 加入虚拟网。

假设通过连接到节点 A 组网，网络拓扑如下：

```mermaid
flowchart LR
subgraph 节点 A [物理网卡IP: 22.1.1.1]
  nodeA[EasyTier<br/>虚拟 IP: 10.144.144.1]
end
subgraph 节点 C [新加入]
  nodeC[EasyTier<br/>虚拟 IP: 10.144.144.3]
end
subgraph 节点 B [物理网卡IP: 33.1.1.1]
  nodeB[EasyTier<br/>虚拟 IP: 10.144.144.2]
end
nodeA <-----> nodeB
nodeC <-----> nodeA
```

### 步骤

1. 在节点 C 上运行以下命令：

   ```sh
   sudo easytier-core -d -p udp://22.1.1.1:11010
   ```

   - `-d` 表示 DHCP 模式，自动分配虚拟 IP。
   - `-p` 指定节点 A 的公网地址和端口。

随后节点 C 即可与节点 A 和节点 B 通过虚拟网通信。
