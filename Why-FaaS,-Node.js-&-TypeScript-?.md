## What is FaaS ?

![Fass示意图](https://user-images.githubusercontent.com/215433/56105409-a8876e80-5f6e-11e9-9f37-363db9434a56.jpg)

如上图所示，Serverless 是指由服务商来完全托管服务底层的服务，托管对象可以是函数或者应用。

FaaS(Function as a Service)是专指 Serverless 服务中的函数服务，开发者上传函数后，由服务商来负责按需执行和横向扩容等事情。

当托管对象为应用时，我们一般称为 PaaS（Platform as a Service）。

## Why Serverless ?

* 专注业务逻辑，由服务商全权托管底层和运维
* 自动伸缩，按使用量计费，节约成本

## Why not PaaS but FaaS ?

* PaaS 的应用通常基于各类 MVC 框架，有一定的学习成本和使用门槛
* PaaS 无法避开随着应用复杂度的提升，导致扩展成本急剧升高的问题
* FaaS 由于粒度细化到 Function 层级，重构时可以轻易找到最小切入点，进行低成本重构
* FaaS 的函数互相之间独立运行，极大的降低了单点故障的影响范围
* FaaS 可以提供更细粒度的自动伸缩和成本优化，并直观体现业务的使用频率等运营数据
* FaaS 可以极大降低多人同时开发一个应用时导致的代码冲突

## What is Node.js ?

Node.js 是一个能够在服务器端运行 JavaScript 的开放源代码、跨平台 JavaScript 运行环境。

## Why Node.js ?

* JavaScript 是一个通行于前后端的编程语言，且易于上手
* Node.js 的插件管理工具 npm 已有近百万插件，易于使用和开发

## What is TypeScript ?

TypeScript 是 JavaScript 的一个严格超集，并添加了可选的静态类型和基于类的面向对象编程。

## Why TypeScript ?

* 弥补 JavaScript 的缺陷
* 提升代码质量
* 开发时可以享有更好的代码提示及类型检查