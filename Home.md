# 欢迎使用EnhancedRibbon

## 1. 整体介绍
EnhancedRibbon继承了原生的Netflix Ribbon实现本地负载均衡，同时使用Nacos-Client想Nacos注册中心注册、发送心跳，拉去服务列表。最后通过RestTemlate向远端的实例发送Http请求。如下图：
![](https://github.com/berbatov001/EnhancedRibbon/blob/main/1.png)
