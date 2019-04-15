## What is FasS ?

FasS 全称 Function as a Service，即函数服务，开发者只需编写函数并托管给服务商，由服务商来负责其它所有的事情。

FasS 与 PasS(Platform as a Service) 由于都只需关注业务代码，无需关心运维和底层，因此并称 Serverless。

![Fass示意图](https://user-images.githubusercontent.com/215433/56105409-a8876e80-5f6e-11e9-9f37-363db9434a56.jpg)

## Why Serverless ?

* 专注业务逻辑，由服务商全权托管底层和运维
* 自动伸缩，按使用量计费，节约成本

## Why not PasS but FasS ?

* PasS 的应用通常基于各类 MVC 框架，有一定的学习成本和使用门槛
* PasS 无法避开随着应用复杂度的提升，导致扩展成本急剧升高的问题
* FasS 由于粒度细化到 Function 层级，重构时可以轻易找到最小切入点，进行低成本重构
* FasS 的函数互相之间独立运行，极大的降低了单点故障的影响范围
* FasS 可以提供更细粒度的自动伸缩和成本优化，并直观体现业务的使用频率等运营数据
* FasS 可以极大降低多人同时开发一个应用时导致的代码冲突