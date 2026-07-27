# zing

一个用于构建数据报并与网络交互的小型 Zig 工具，基于 IETF 规范。

# 概览
本项目是一项实验，旨在通过使用 Zig 语言实现 IETF 规范的部分内容，来深入学习网络数据报（帧 Frames、数据包 Packets 和段 Segments/UDP 数据报 Datagrams）的工作基础。这是 [packt-lib](https://github.com/00JCIV00/packt-lib)（一个用 Kotlin 编写的类似项目）的延续。我转向使用 Zig 是为了帮助自己理解网络编程底层细节以及位/字节操作。理想情况下，该工具将允许用户通过库、DSL（.json, .toml?, 以及 .zon?）或交互式 shell 直接操作网络。

# 目标
- [x] 复现基础网络报头：
	- [x] IP
	- [x] ICMP
	- [x] UDP
	- [x] TCP
	- [x] Ethernet
- [ ] 复现基础网络地址：
	- [x] IPv4
	- [ ] IPv6
	- [x] MAC
- [x] 向网络报头添加数据以创建数据报
- [x] 在接口上构建并发送数据报：

| 数据报 | 层级 | 构建 | 发送 |
|---|---|---|---|
| Ethernet | 2 | Y | Y |
| WiFi | 2 | Y | N |
| Bluetooth | 2 | N | N |
| IP | 3 | Y | Y |
| ICMP | 3 | Y | Y |
| ARP | 3 | Y | Y |
| UDP | 4 | Y | Y |
| TCP | 4 | Y | Y |

- [ ] 实现发送数据报流
- [x] 实现接收数据报
- [x] 实现基础连接协议处理
	- [x] ICMP
	- [x] ARP
	- [x] TCP
	
- [x] 网络扫描工具
- [ ] 文件传输工具

# 资源
- [IP](https://datatracker.ietf.org/doc/html/rfc791)
- [ARP](https://datatracker.ietf.org/doc/html/rfc826)
- [ICMP](https://datatracker.ietf.org/doc/html/rfc792)
- [UDP](https://datatracker.ietf.org/doc/html/rfc768)
- [TCP](https://www.ietf.org/rfc/rfc9293.html)
