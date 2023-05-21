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

***

详细看到entry 方法；目前支撑到的资源分类有以下几种
* COMMON
* COMMON_WEB（web调用）
* COMMON_RPC（rpc调用）
* COMMON_API_GATEWAY（网关调用）
* COMMON_DB_SQL（SQL调用）
<img width="893" alt="image" src="https://github.com/CharlesChen1991/Sentinel/assets/25970916/6ae4b97c-d6b8-4b34-add8-96d562caf28d">

***

其中，Env中的sph对象记录着每一个资源的slotchain，相同的resource， 使用同样的chain
<img width="800" alt="image" src="https://github.com/CharlesChen1991/Sentinel/assets/25970916/4e7af345-57fc-4dbd-b30e-d624d7434fff">

***

而Evn类还有一个类级别静态的初始化方法，我们以一个官方的dubbo的demo工程来看下具体初始化信息；

<img width="1325" alt="image" src="https://github.com/CharlesChen1991/Sentinel/assets/25970916/95d91698-9546-48cf-a56c-be0a473079d8">

***

而至于具体要加载哪些类进行初始化，则是根据maven 依赖所添加的sentinel工程；会读取工程中metainf 信息进行类加载；比如说，假如依赖了transport 模块，那么以下类会被加载:
<img width="1330" alt="image" src="https://github.com/CharlesChen1991/Sentinel/assets/25970916/6498318c-d0cd-4d42-9743-d80aa19d084d">

***


每次请求进入，最重要的信息为上下文以及处理链（如下）；上下文包括了入口节点信息（秒级/分钟级计数器），子节点列表等等；而处理链（slotchain）在第一次调用时会进行初始化
<img width="1517" alt="image" src="https://github.com/CharlesChen1991/Sentinel/assets/25970916/343b7420-30ad-4642-9cc0-960a7628f94e">

***

默认的slotchain初始化链路如下，是一个链表：
<img width="1484" alt="image" src="https://github.com/CharlesChen1991/Sentinel/assets/25970916/8d60d164-055d-4a83-8464-d33ff460ac8b">

***

我们再看到process slot的定义，具体的执行流程如下

<img width="382" alt="image" src="https://github.com/CharlesChen1991/Sentinel/assets/25970916/c86fc669-051b-45a3-81d2-a3c8142aae97">

<img width="564" alt="image" src="https://github.com/CharlesChen1991/Sentinel/assets/25970916/8522715f-f1a2-4a9a-938d-0cf86afd4989">

1. 初始化first和end的slot，
1. 开始执行entry
1. 开始执行fireEntry并查询是否下一个slot，如果有则执行第2步
1. 开始执行exit
1. 开始执行fireExit并查询是否有下一个slot，如果有则执行第4步
1. 结束

***


第一个Slot为NodeSelectorSlot 。
NodeSelectorSlot 主要负责收集资源的路径，并将这些资源的调用路径，以树状结构存储起来，用于根据调用路径来限流降级；（注意：这里是绑定到一个上下文中的，也就是这里的调用都归属于同一个资源请求，所以才能构造出调用树）

<img width="1506" alt="image" src="https://github.com/CharlesChen1991/Sentinel/assets/25970916/d2aed826-8ff5-4d9b-8a9c-dbe645677e17">

举个例子：

<img width="761" alt="image" src="https://github.com/CharlesChen1991/Sentinel/assets/25970916/6a00f720-b5cb-4d10-9d5a-c1ef3bbfabe4">

上述代码通过 ContextUtil.enter() 创建了一个名为 entrance1 的上下文，同时指定调用发起者为 appA；接着通过 SphU.entry()请求一个 token，如果该方法顺利执行没有抛 BlockException，表明 token 请求成功。
以上代码将在内存中生成以下结构：

<img width="764" alt="image" src="https://github.com/CharlesChen1991/Sentinel/assets/25970916/23ca590e-a692-4028-96a4-e33d5ff314aa">

注意：每个 DefaultNode 由资源 ID 和输入名称来标识。换句话说，一个资源 ID 可以有多个不同入口的 DefaultNode。

<img width="757" alt="image" src="https://github.com/CharlesChen1991/Sentinel/assets/25970916/148b2250-d75c-4728-a070-1c012d2643d4">

以上代码将在内存中生成以下结构：

<img width="763" alt="image" src="https://github.com/CharlesChen1991/Sentinel/assets/25970916/0ad27d90-39c8-423c-a715-bc3cc42d175a">



***

第二个为StatisticNode，他是最为基础的统计节点，包含秒级和分钟级两个滑动窗口结构。
首先修改 资源/Node级别/Entry级别的计数

<img width="1370" alt="image" src="https://github.com/CharlesChen1991/Sentinel/assets/25970916/77300d9f-35ee-4874-8be3-ced3f5946776">

这个Slot会先执行后续的链路，然后再根据执行结果来最终更新metric；更新逻辑如下：

<img width="973" alt="image" src="https://github.com/CharlesChen1991/Sentinel/assets/25970916/a77b3824-4c74-4271-9ac0-cf647f4a269d">

总而言之，StatisticSlot 是 Sentinel 的核心功能插槽之一，用于统计实时的调用数据。

* clusterNode：资源唯一标识的 ClusterNode 的 runtime 统计
* origin：根据来自不同调用者的统计信息
* defaultnode: 根据上下文条目名称和资源 ID 的 runtime 统计
* entry：入口的统计

Sentinel 底层采用高性能的滑动窗口数据结构 LeapArray 来统计实时的秒级指标数据，可以很好地支撑写多于读的高并发场景。

![image](https://github.com/CharlesChen1991/Sentinel/assets/25970916/118982ed-fdd9-4d32-8677-ba6c05cb3d6c)

