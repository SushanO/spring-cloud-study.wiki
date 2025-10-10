> 视频链接: [[Spring Cloud 快速通关](https://www.bilibili.com/video/BV1UJc2ezEFU/)](https://www.bilibili.com/video/BV1UJc2ezEFU/)
>
> 采用 JDK21 实现，更推荐使用 JDK17。使用 JDK17 时，需要额外调整 pom 文件配置与相关 API。

# 1. Nacos

## 1.1 简介与下载

Nacos 是 Dynamic Naming and Configuration Service 的首字母简称，一个更易于构建云原生应用的动态服务发现、配置管理和服务管理平台。

官网：[[Nacos官网](https://nacos.io/)](https://nacos.io/)

安装：

- 下载最新的 Nacos 安装包，本文使用 Nacos-2.5.1
- 启动命令：`startup.cmd -m standalone`

下载好最近的安装包后，解压到非中文目录，进入 `bin` 目录，执行启动命令。
