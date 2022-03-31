## RESTFUL
RESTFUL是一种网络应用程序的设计风格和开发方式，基于HTTP，可以使用XML格式定义或JSON格式定义。

## 请求方式

客户端使用GET、POST、PUT、DELETE4个表示操作方式的动词对服务端资源进行操作：
- GET用来获取资源
- POST用来新建资源
- PUT用来更新资源
- DELETE用来删除资源

PUT、DELETE 可用 POST 替代。**GET 不可用于修改数据**。

[RESTFul接口定义模板](https://github.com/844485538/normalize/blob/main/RESTful-API%E7%A4%BA%E4%BE%8B/RestFulApiController.java)

## 统一接口返回对象

所有接口需返回同一个类对象，使用FastJSON对对象进行解析。

此对象可放入工程内直接使用，需引入FastJSON，如无需使用删除@JSONType注解即可:
```Java
// 此注解只用于定义属性在返回值中的顺序。
@JSONType(orders = { "code", "message", "data"})
```


[返回值对象模板](https://github.com/844485538/normalize/blob/main/RESTful-API%E7%A4%BA%E4%BE%8B/ResponseTemplate.java)
