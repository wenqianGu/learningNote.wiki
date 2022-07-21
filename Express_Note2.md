# Express
* Fast, unopinionated,minimalist web framework for Node.js
* Alternative 
    * koa
    * 语法和解构比较像express 
* Framework build from express
    * loopback, keystoneJS 
* 其他大型的框架，很多是基于express 或者 依赖于express的 ->解构和语法比较类似
```javascript
const express = require('express');
var app = express();
// 参数 req,res,next
// applicaiton.method(path, callback function - also named router handler) 
//我们对‘/’路径，
//app.post(), app.put, app.delete
app.get('/',(req,res)=>{
    res.send('Hello,World!!!ee'); // 这个函数会直接返回一个response
});
//这里的意思是，对路径'/'监听他的到get，当有符合条件的请求进来的时候，我们用这个函数的（call back）来处理这个请求。
app.listen(3000); 
```
* applicaiton.method(path, callback function - also named router handler) 
    * 我们对这个路径，path ->用 callback function里面的方法处理
* 是否加return 
    * 代码偏好问题；
    * 建议使用
        ```javascript
        const express = require('express');
        var app = express();
        app.get('/',(req,res)=>{
            res.send('Hello,World!!!ee');  
            return; // 如果有if 循环，必须要写return
                    // express的语法，没有return，底层用的还是http 的module
        });

        app.listen(3000);
        ```
* typeScript
    * 如果做了typeScript的检查, res.send() ->应该返回一个response。
    * 这个函数应该返回【undefined】
    * 如果加了 return，就会再返回一个结果；typeScript的检查会不通过
    ```javascript
    res.send('Hello,World');// 只有这个返回，会发送给请求方；
    return 123; //这个返回，不会发送给请求方；
    ```
    * 这里的return 只会对类型检查有影响； 并没有其他函数接收这个return的value；
    * 请求方只能收到实际传过去的内容res.send()，并不接受return内容
## app.post
* 数据传输 -> middleware实验的 
    * API post是一个json格式，接收的也是一个json格式
    * 数据发送的时候，是一个chunk 一个chunk发送的，然后最后再拼接
* 课外拓展：不使用middleware，直接从req里面传输数据
* express.json()这个函数,得到js的object，把这个obj 赋值到req.body上
```javascript
    app.post('/:id',(req,res) =>{
        const {name} = req.body;
        //{name:name} = {name} ES6->简写形式
        cosnt {age} =req.body;
        const {title} = req.query;
        const {id} = req.params; // 保证和路径上的名字一致
         let key ='a';
        key = 'b';
        const obj ={[key]:name};
        res.send({name,age,title,id,obj,...obj});
        // 取到变量的值，在返回的语法是[key]:"333"
        //返回的值必须是key value的object
    });
```
* Postman请求：localhost:3000/abc123?title=miss 
    * request body: 
  ```json
    {
    "name":"Lisa",
    "age":"30"}
  ``` 

```json
    {
        "name": "Lisa",
        "age": "30",
        "title": "miss",
        "id": "abc123",
        "obj": {
            "b": "Lisa"
        },
        "b": "Lisa"
    }
```
* Postman 发送GET POST  请求测试
* Express API Server 获取数据的方式 （from JSON）
    * 在post里面取数据是非常常见，从reqest里面取出来，添加到数据里面
     1. body -> POST, PUT, PATCH
        * req.body 取数据 （必须要使用express.json() middleware）
        * express.json()这个函数,得到js的object，把这个obj 赋值到req.body上
     2. query param -> GET 请求(?) ->只在url里面取
     3. route param  ->GET, POST, PUT, DELETE (大多数都是ID)
        * /:id 
* 取图片数据，表单数据，等
    * 比如图片有专门的package，需要根据特定package取数据

## 数据返回 
* res.json {name:"lisa"} ->默认200 status code / res.send('Hello world')
* res.send() ->默认200的status code
    * 发送的时候会做一个判断，如果是object，会调用res.json method
* 只返回状态码
    * res.sendStatus(204);->只发送status code到请求方
    * 只设置status code
        * res.status(201);
    * 再返回body的数据 res.status(201).json({});

## Swagger
* 按照写文档的形式，写API请求，自动转换成接口
* task
    * 如何创建一个express的server 
    * 如何监听post get请求
    * 如何从不同的地方取数据
    * 如何返回相应不同的记过
* 参照五个不同的路径（），写一个express的server 
    * server上需要一个地方去存task的数据 
    * const tasks = []; // 没有数据库暂时的方案 
    * let id = 1; 自动一步步网上增加
    * http://jr-todos.herokuapp.com/api-docs/#/
    