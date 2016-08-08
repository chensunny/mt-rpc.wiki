#mtcro是一个基于grpc的rpc框架
满足我们业务场景的同时，侧重于服务治理，  
同时提供完善的服务发现和fail的机制
![](http://i2.piimg.com/567571/19df0cabad5dd2ad.png)


##服务的通信

为了去中心化，rpc框架内网不采用中心代理节点的方案，而采用client＋logic－proxy和server端去实现。  
logic－proxy可能在client内部实现，也可能是一个local proxy（php场景），也可能是给第三方应用使用是的中心代理。  
是从领域抽象出的一个角色。

### 序列化
要实现服务的通信，必须有序列化和反序列化的过程我们采用基于protocol  buffer的grpc作做序列化和传输层，
同时让protocol  buffer定义接口的规范。
这里主要比较Dubbo和开源的motan、mirco等，主流的rpc框架要么自己实现序列化，要么使用thrift和grpc，
这里选择grpc原因是解决多语言和多端的问题，主动生成的代码比较清晰，同时支持plugin形式的代码生成。
这样代码生成方面，就可以实现飞主动式的嵌入

### 服务发现
http://blog.csdn.net/zdy0_2004/article/details/48463805  
参考Dubbo等框架，比较流行的是使用zk和consul，但是基于我们部门对golang和etcd的运营情况，我们选择ectd作为配置中心
。从运维和可控层面会有比较高的优势。
服务发现我们采用etcd作为同一个的注册和配置中心，通过etcd的ttl实现服务的心跳，同时采用etcd作为统一的配置中心，
实现client和server的服务节点列表

### 负载均衡 
参考motan和dubbo做减法
Random
随机，按权重设置随机概率。
在一个截面上碰撞的概率高，但调用量越大分布越均匀，而且按概率使用权重后也比较均匀，有利于动态调整提供者权重。

#### RoundRobin
轮循，按公约后的权重设置轮循比率

#### Consistent
一致性Hash，相同参数的请求总是发到同一提供者。
当某一台提供者挂时，原本发往该提供者的请求，基于虚拟节点，平摊到其它提供者，不会引起剧烈变动。  
**第一期现实现Random**


##以下是整体的模块图

![](http://i1.piimg.com/567571/f65c567b12022602.png)
针对我们场景的业务场景，做相应的服务治理
同时，采用grpc和etcd作通信组件和配置中心，采用protocol buffer 做IDL和序列化，同时解决目前团队异构系统比较普遍的问题
提供服务发现和动态调整权重的的负载均衡策略


# 服务的治理

### 服务的保护

主要解决几个问题

#### 1雪崩问题

```
由于微服务间通过RPC来进行数据交换，所以我们可以做一个假设：  
在IO型服务中，假设服务A依赖服务B和服务C，而B服务和C服务有可能继续依赖其他的服务，  
继续下去会使得调用链路过长，技术上称1->N扇出。  
如果在A的链路上某个或几个被调用的子服务不可用或延迟较高，  
则会导致调用A服务的请求被堵住，堵住的请求会消耗占用掉系统的线程、io等资源，  
当该类请求越来越多，占用的计算机资源越来越多的时候，会导致系统瓶颈出现，  造成其他的请求同样不可用，  
最终导致业务系统崩溃，又称：雪崩效应。
```

#### 造成的原因

* 某几个机器故障：例如机器的硬驱动引起的错误，或者一些特定的机器上出现一些的bug（如，内存中断或者死锁）。
* 服务器负载发生变化：某些时候服务会因为用户行为造成请求无法及时处理从而导致雪崩，例如阿里的双十一活动，若没有提前增加机器预估流量则会造服务器压力会骤然增大挂掉。
* 人为因素：比如代码中的路径在某个时候出现bug

#### 2资源隔离问题

多个服务同时依赖一个服务，其中一个服务流量暴涨，导致其他的服务不能访问的

#### 3过载保护
    
    访问的频率超过了自身的容量导致出现问题

### 解决的方法

### 1流量限制

#### 1.1解决隔离问题

主要是服务端的限速，服务端承诺对每个接入的服务提供一个默认可配置的限制（一般是qps）
例如 serviceA－－>serviceB （100qps），serviceC －－>serviceB（200qps），那么当流量到达limit会触发报警，流量到达 limit＋buffer 会触发限速。
流量限制还提供涉及到单个接口的整体限速。
从而起到保护服务端和上层业务的作用，避免一个业务受到大流量的冲击，影响其他业务的运行

#### 1.2过载保护

 主要通过设置每个权重点的最高qps，还有单个接口每个权重点的qps，那么当流量到达limit会触发报警，流量到达 limit＋buffer 会触发限速。
 起到节点下线或其他原因导致的节点过载，引起的雪崩问题


### 2熔断

在熔断的设计主要参考了hystrix的做法。
其中最重要的是三个模块：熔断请求判断算法、熔断恢复机制、熔断报警
熔断请求判断机制算法：使用无锁循环队列计数，每个熔断器默认维护10个bucket，每1秒一个bucket，每个blucket记录请求的成功、失败、超时、拒绝的状态，默认错误超过50%且10秒内超过20个请求进行中断拦截。
熔断恢复：对于被熔断的请求，每隔5s允许部分请求通过，若请求都是健康的（RT<250ms）则对请求健康恢复。
熔断报警：对于熔断的请求打日志，异常请求超过某些设定则报警


### 3降级

服务的降级分为主动降级和被动降级
主动降级：通过某个 ‘服务－接口’ 的降级开关，主动返回预定好的mock
被动降级：配合熔断和流量限制和容错机制，返回预定好的mock。


## 客服端的保护
 当服务端出现异常时，例如网络的抖动，服务端自身的时延等，客服端的机制去保证上层业务不受影响，或减少所受的影响
 由客户端根据业务去选择相应的fail机制和超时机制

### fail机制

__Failover Cluster__
失败自动切换，当出现失败，重试其它服务器。(缺省)
通常用于读操作，但重试会带来更长延迟。
可通过retries="2"来设置重试次数(不含第一次)。正是文章刚开始说的那种情况.

__Failfast Cluster__
快速失败，只发起一次调用，失败立即报错。
通常用于非幂等性的写操作，比如新增记录。

第一期现实现  Failover Cluster

### 超时机制
主要提供超时时间的设置，还有超时重试的次数两种策略


## 服务的链路

 服务链路主要解决几个问题：描绘服务拓扑，描绘链路耗时。
 再微服务架构中，会出现 服务连过长，服务环绕的问题，例如 serviceA->serivceB—>serviceC
 在一个服务平台如果没有服务链路的拓扑去描绘，使用的人就没有一个清新的概念。或者只有团队中极少数人能够把控服务的脉路。
 这样是不利于团队的整体把控，同时对调用链中耗时没有明确的认识，不利于性能调优

实现服务的链路。会在客户端每次调用时附加‘上自身服务的系统和对方服务的信息’等隐藏信息，形成链状的结构，定期异步的上报到monitor center
在minotor center中分析并形成调用拓扑为调用平均耗时


##服务的监控
服务监控主要解决 ‘发现’和’定位’ 问题的。  
主要提供多维度的统计和服务状态的监控  

服务调用时延  
服务的调用统计  
服务的被调用的统计（总量和每个接口、每台机器）  
服务调用日志  


## 服务的规范

服务有唯一的标示、命名范：{产品线}.{子系统}.{模块}  P.S.M，公司有很多部门，我们不希望部门之间沟通起来有差异，所以需要有全局规划去追溯它；  
业务服务使用 protocol buffer 描述接口、必须传递标准参数。如果用弱的描述数据，没有强约束，在客户端的数据可能会出现类型错误；
RPC 使用统一收敛的库；  

服务的文档  
服务负责人  



## 参考比较

### dubbo
 http://javatar.iteye.com/blog/1345073    http://blog.kazaff.me/2015/02/02/dubbo%E7%9A%84%E6%9C%8D%E5%8A%A1%E6%B2%BB%E7%90%86%E7%BB%86%E8%8A%82/
 http://shiyanjun.cn/archives/325.html
	
### vip	
http://h2ex.com/1030

### Motan

http://www.infoq.com/cn/articles/weibo-rpc-practice
http://tech.sina.com.cn/i/2016-05-10/doc-ifxryhhh1869879.shtml
https://github.com/weibocom/motan/wiki/zh_userguide#%E7%AE%A1%E7%90%86%E5%90%8E%E5%8F%B0
http://weibo.com/ttarticle/p/show?id=2309403951077522312320

### jsf（京东）
http://res.infoq.com/downloads/pdfdownloads/presentations-ch%2F20150425Qcon-beijing-lixin.pdf
 http://www.infoq.com/cn/presentations/build-a-solid-service-platform-Jingdong-service-framework-practice

### go-micro
https://github.com/micro/go-micro  
A pluggable RPC microservice framework  
 https://blog.micro.mu/2016/03/28/go-micro.html

###Hystrix
https://github.com/Netflix/Hystrix/wiki
http://hot66hot.iteye.com/blog/2155036

### 今日头条
http://h2ex.com/1235

### protoc buffer序列化
http://www.cnblogs.com/esingchan/p/3917368.html?utm_source=tuicool&utm_medium=referral

### http2
http://httpwg.org/specs/rfc7540.html

###grpc
http://www.grpc.io/

## etcd
http://www.infoq.com/cn/articles/etcd-interpretation-application-scenario-implement-principle

