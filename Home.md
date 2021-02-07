# 欢迎使用EnhancedRibbon

## 1. 整体介绍
EnhancedRibbon继承了原生的Netflix Ribbon实现本地负载均衡，同时使用Nacos-Client想Nacos注册中心注册、发送心跳，拉去服务列表。最后通过RestTemlate向远端的实例发送Http请求。如下图：
![](http://a1.qpic.cn/psc?/V129XLnR19YSP8/05RlWl8gsTOH*Z17MtCBzItOl.W9pLVxePXuBdjpuQk5ideRGk2GbizLNKnXaZpZA3i774w1UXXz5Jul7W77MQ!!/b&ek=1&kp=1&pt=0&bo=tASjArQEowIDACU!&tl=1&vuin=412827619&tm=1612688400&sce=50-1-1&rf=4-0)