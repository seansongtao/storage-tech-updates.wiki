Ceph一句话介绍，Ceph是开源存储软件，运行在Linux上，用Linux主机就可以实现分布式的、大规模、自治的、大规模存储系统。

Ceph的基本模块：
一个基本概念：RADOS: Reliable Autonomous Distributed Object Store
两个基本daemon: Object Storage Daemon和Monitor Daemon
一个Ceph Storage Cluster包含至少三种类型的主机：Ceph OSD、Ceph Monitor, Ceph Manager,
第四种类型主机：Ceph Metadata Server，这个仅用于输出文件系统（也就是说block Device和Object Storage不用）

由Ceph构建起来的层次结构如下图：
![Ceph Stack](http://docs.ceph.com/docs/master/_images/stack.png)
