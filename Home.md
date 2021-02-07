# 欢迎使用EnhancedRibbon

## 1. 整体介绍
EnhancedRibbon继承了原生的Netflix Ribbon实现本地负载均衡，同时使用Nacos-Client想Nacos注册中心注册、发送心跳，拉去服务列表。最后通过RestTemlate向远端的实例发送Http请求。如下图：

## 2. 如何使用
### 2.1引入依赖
`
<dependency>
    <groupId>com.github.berbatov001</groupId>
    <artifactId>enhanced-ribbon</artifactId>
    <version>1.0-SNAPSHOT</version>
</dependency>
`
