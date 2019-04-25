http 触发器用于接收来自于 API 网关触发的网络请求事件。

## 步骤函数格式规范

### 支持的配置项

* **method** 请求方法，如 `POST`
* **path** 请求路径，以 `/` 开头，如 `/page`
* **param** 入参设置，支持入参校验和格式转换

#### 入参设置支持的的配置项

* **required** `boolean` 是否必填

例：

```javascript
param: {
  user_id: {
    required: true
  }
}
```

### 入参

入参为一个 Object 类型的对象，包含以下 key：

* **method** 请求方法，如 `POST`
* **header** 请求头，如 `{ "Content-Type":"application/json; charset=UTF-8" }`
* **query** 请求参数，如 `{ key: "value" }`
* **body** 请求体，若 Content-Type 为 json，会自动转换成对象
* **param** 经过入参设置处理后的入参数据，入参设置中未配置的参数将不会出现在这里

### 出参

出参支持三种情况：

1. 无出参：`undefined` 或 `null`
2. 正常出参：内容将被 `JSON.stringify` 处理
3. 异常出参：必须为 `Error` 对象

## HTTP 请求规范

### Headers

* **Content-Type**: application/json; charset=UTF-8

### Method

统一为 `POST`。

### Path

请求路径默认与项目中的目录名和文件名一致，若在流程配置中配置了 `path` 参数，则以配置的参数为准。

### Query

不建议使用，入参请通过 Body 传值。

### Body

为空或 JSON 格式。

## 响应规范

### Headers

* **Content-Type**: application/json; charset=UTF-8

#### StatusCode

* **200** 请求成功且有返回信息
* **201** 请求成功但没有返回信息
* **500** 请求失败

其它状态可根据具体业务情况添加。

### Body

#### 200 状态

* **data** 必有，返回业务信息
* **meta** 可选，返回额外信息

例：

```json
{
  "data": "value"
}
```
```json
{
  "data": {
    "key": "value"
  }
}
```

### 201 状态

无 body 内容。

### 500 状态

* **error** 必有，Error 对象
  * **message** 必有，错误信息内容

例：

```json
{
  "error": {
    "message": "出错啦"
  }
}
```