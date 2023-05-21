# 1.原理介绍
## 概览
在 Sentinel 里面，所有的资源都对应一个资源名称以及一个 Entry。Entry 可以通过对主流框架的适配自动创建，也可以通过注解的方式或调用 API 显式创建；每一个 Entry 创建的时候，同时也会创建一系列功能插槽（slot chain）。这些插槽有不同的职责，例如:
* NodeSelectorSlot 负责收集资源的路径，并将这些资源的调用路径，以树状结构存储起来，用于根据调用路径来限流降级；
* ClusterBuilderSlot 则用于存储资源的统计信息以及调用者信息，例如该资源的 RT, QPS, thread count 等等，这些信息将用作为多维度限流，降级的依据；
* StatisticSlot 则用于记录、统计不同纬度的 runtime 指标监控信息；
* FlowSlot 则用于根据预设的限流规则以及前面 slot 统计的状态，来进行流量控制；
* AuthoritySlot 则根据配置的黑白名单和调用来源信息，来做黑白名单控制；
* DegradeSlot 则通过统计信息以及预设的规则，来做熔断降级；
* SystemSlot 则通过系统的状态，例如 load1 等，来控制总的入口流量；
<div  align="center">  
 <img src="https://github.com/CharlesChen1991/Sentinel/assets/25970916/9d5c4704-f399-4bef-9aa7-5bef4334667f" width = "600"  alt="图片名称" align=center />  
</div>
Sentinel 将 ProcessorSlot 作为 SPI 接口进行扩展（1.7.2 版本以前 SlotChainBuilder 作为 SPI），使得 Slot Chain 具备了扩展的能力。您可以自行加入自定义的 slot 并编排 slot 间的顺序，从而可以给 Sentinel 添加自定义的功能。
<div  align="center">  
 <img src="https://github.com/CharlesChen1991/Sentinel/assets/25970916/48048ed0-5af7-419a-a921-bfb438ae97af" width = "600"  alt="图片名称" align=center />  
</div>
这里我拿大家最耳熟能详的dubbo来举例逐码：
<img width="966" alt="image" src="https://github.com/CharlesChen1991/Sentinel/assets/25970916/a16fdb5c-fc96-4c08-9191-8cd765bc8a86">
一般来说，sentinel 会通过拦截器织入到我们工程中，这里我们重点看invoke的代码
<img width="941" alt="image" src="https://github.com/CharlesChen1991/Sentinel/assets/25970916/f8fe4907-17d4-417b-8089-7cd123f206ab">
可以看到，在dubbo中，具备interface 和 method 两种资源的划分

