# http 触发器

http 触发器用于接收来自于 API 网关触发的网络请求事件。

## 请求规范

### Headers

* **Content-Type**: application/json; charset=UTF-8

### Method

统一为 `POST`。

### Path

请求路径默认与项目中的目录名和文件名一致，若在流程配置中配置了 `path` 参数，则以配置的参数为准。

### Query

请求参数无特殊规定。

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

* **errors** 必有，Error 对象的数组
  * **message** 必有，错误信息内容

例：

```json
{
  "errors": [
    {
      "message": "出错啦"
    }
  ]
}
```