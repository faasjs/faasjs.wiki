注：目前仅支持腾讯云，欢迎贡献其它云服务商的适配插件。

## 配置文件名及位置

配置文件名必须为 `faas.yaml`，配置内容会按照最靠近云函数文件（.func.ts）逐级读取，越靠近云函数文件的配置文件优先级越高，会覆盖父目录或或祖目录的配置内容。

## 配置文件格式

### 一级节点：环境名

* **defaults** 默认环境，必须存在，用于设置全局默认配置
* **local** 默认本地开发环境
* **testing** 默认线上测试环境
* **production** 默认线上正式环境

### 二级节点：服务商和插件

* **providers** 服务商配置，用于配置服务商的 Token 等全局信息。
* **plugins** 插件默认配置，各个插件会读取此处的配置作为默认配置。

### 服务商节点

服务商名字可以自行设定，若在一个服务商里有多个账户，或者多个可用区时，建议分开设为多个服务商节点。

* **type** 服务商类型，与 npm 的名字保持一致
* **config** 具体配置项，不同的服务商类型有不同的可配置项

例：

```yaml
providers:
  first:
    type: @faasjs/tencentcloud
    config:
      app_id: 1
  second:
    type: @faasjs/tencentcloud
    config:
      app_id: 2
```

### 插件节点

插件配置名可自行设定，多个同类插件可以设定为多个插件配置。

此外支持 `defualts` 节点，即当使用插件时未配置插件配置名时，会查找 defaults 节点中的默认配置名及其对应的配置内容。

* **type** 插件类型
* **provider** 服务商名字，即 providers 中设置的 key；对于非服务商云资源（如数据库），此项不填写
* **config** 具体配置项，不同类型有不同的可配置项

例：

```yaml
plugins:
  defaults:
    function: second_faas
  first_faas:
    provider: first
    type: faas
    config:
      MemorySize: 128
  second_faas:
    provider: second
    type: faas
    config:
      MemorySize: 256
  mysql:
    type: mysql
    config:
      host: 127.0.0.1
```