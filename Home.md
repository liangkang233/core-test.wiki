# Core、Emane 介绍
[官方文档](https://coreemu.github.io/core/) 

## 一句话概括:
    CORE侧重于模拟如网络层传输层、会话层和应用层，提供了用户构建虚拟网络的图形用户界面；在一台或多台计符机上进行网络模拟的工具，实时运行的模拟。这些模拟的网络可以实时连接到物理网络和路由器，可以在使用相对廉价的硬件的前提下，保证在模拟网络上运行实时的应用程序的真实性。
    
    EMANE主要针对物理层和数据链路层工作，为模拟链路层和物理层的无线网络提供了必需的可插拔框架。关于网络层路由协议选用OSPF MDR协议。

## Core 
[Core源码](https://github.com/coreemu/core)

通用开放式研究仿真器（Common Open Research Emulator）是一种构建虚拟网络的工具。作为模拟器，CORE 构建了实时运行的真实计算机网络的表示，而不是使用抽象模型的模拟。实时运行的仿真可以连接到物理网络和路由器。它提供了运行真实应用程序和协议的环境，利用了 Linux 操作系统提供的工具。

CORE 通常用于网络和协议研究、演示、应用程序和平台测试、评估网络场景、安全研究以及增加物理测试网络的规模。
| 主题                                                        | 描述                        | 总结或翻译 |
| :----------------------------------------------------------- | :--------------------------------- | ------------------------------------------------------------ |
| [Architecture](https://coreemu.github.io/core/architecture.html) | 体系结构概述  | [架构](./Core Doc/Architecture.md) |
| [Installation](https://coreemu.github.io/core/install.html) | CORE的安装方法及要求               | [环境搭建](./Core Doc/Installation.md) |
| [GUI](https://coreemu.github.io/core/gui.html) | 如何使用GUI                        | [界面教程](./Core Doc/Gui.md) |
| [(BETA) Python GUI](https://coreemu.github.io/core/pygui.html) | 如何使用基于BETA Python的GUI       |  |
| [Python API](https://coreemu.github.io/core/python.html)     | 介绍如何使用Python直接控制Core |  |
| [gRPC API](https://coreemu.github.io/core/grpc.html)         | 介绍如何使用gRPC控制Core       |  |
| [Distributed](https://coreemu.github.io/core/distributed.html) | 在多个服务器上运行CORE的分布式细节 | [分布式](./Core Doc/Distributed.md) |
| [Node Types](https://coreemu.github.io/core/nodetypes.html) | CORE支持的节点类型概述             | [节点类型](./Core Doc/Nodetypes.md) |
| [CTRLNET](https://coreemu.github.io/core/ctrlnet.html)       | 如何控制网络从主机与节点通信       | [控制网络](./Core Doc/Ctrlnet.md)      |
| [Core Emane](https://coreemu.github.io/core/emane.html) | CORE中运行和使用EMANE的高级主题和示例 | [Emane](./Core Doc/Emane.md) |

## 基础内容学习

- [TLV编码格式详解](https://zhuanlan.zhihu.com/p/62317518) 

- [了解 gRPC协议](https://zhuanlan.zhihu.com/p/27595419)

- [什么是GRE隧道](https://www.cloudflare.com/zh-cn/learning/network-layer/what-is-gre-tunneling/
  )

- OSPF MDR
    OSPF即开放最短路径优先(Open Shortest Path First)是为有线网络设计的标准路由协议。
    
    每个自治系统AS（Autonomous System）内部的路由选路协议，位于网络层。

    OSPF MDR即OSPF指定路由器移动自组网协议（OSPF MANET Designated Routers）也是美国海军研究实验室(NRL)开发，其[源码](https://github.com/USNavalResearchLaboratory/ospf-mdr)在这可以找到。Quagga 中OSPFv3的OSPF MDR是依照移动自组织网络(MANETs: Mobile Ad Hoc Networks)中有效路由的 [RFC 5614](https://tools.ietf.org/html/rfc5614) (OSPF MDR), [RFC 5243](https://tools.ietf.org/html/rfc5243) (OSPF Database Exchange Optimization), 和 [RFC 5838](https://tools.ietf.org/html/rfc5838) (OSPFv3 Address Families)来实现的。
    
    该软件基于开源的Quagga路由套件，最初由Richard Ogier和波音幻影工程公司开发，现在由NRL的移动路由项目维护。
    
- [**Linux基础网络设备详解**](https://zhuanlan.zhihu.com/p/366618167)：Core的链路实现就是依赖这些虚拟网络设备，利用[Linux命名空间](https://www.jianshu.com/p/2a14fe583cdf)特性创建各个独立的虚拟节点。

# 源码分析

# 常见问题：
- 无法使用子节点终端的图形界面：
    ```bash
        # 报错提示
        No protocol specified
        Error: Can't open display: :0
    ```
    解决：Xserver默认情况下，不允许别的用户的图形程序的图形显示在当前屏幕上。在图形正常的用户终端中输入 xhost +
    ```bash
        xhost +  # access control enabled, only authorized clients can connect
        xhost -  # access control disabled, only authorized clients can connect
    ```
- Tcpdump 抓包不刷新问题：



