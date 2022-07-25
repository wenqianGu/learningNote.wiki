### Node.js
* A JavaScript runtime environment build on Chrome's V8 engine
    * 可以用来写一个脚本
* Asynchronous, event driven
    * 异步，事件触发
    * 代码的执行都是通过事件触发，当一个事件完成之后，出发一个逻辑
* Non-blocking I/O
* ofen used for building back-end services
* Fast and scalable

#### CRUD 
* CRUD operation
    * create read update delete
* CRUD service / server 

### 模拟 模块化
* IFFI函数是需要传参数，moduleA / moduleB的，
```javascript
    // IFFI 函数 模拟node.js 如何构建一个个模块 
    // 模块A
    const moduleA = {exports:{}}
    const moduleB = {exports:{}};
    (function(module){
        const msg = 'secret msg';
        function getMsg(){
            return msg;
        }
        module.exports = {getMsg};
    })( );
    // object ->{key:value} 如果key value 字面一样的话，可以简写

    //创建另外一个moduleB
    (function(module){
        const msg = 'another msg';
        function getMsg() {
            return msg;
        }
        module.exports = {getMsg};
    })(moduleB); // fun(moduleB) 把module B传入到第二个module模块里面去

    moduleA.exports.getMsg();
    moduleB.exports.getMsg();
```

### 实际上模块化Node.js 代码 
* Node.js 自动传参，传参包括：module, require, __dirname, __filename
* messageA.js
    * 在相应的模块，进行导出操作
```javascript
    const msg = 'secret msgA';
    function getMsg(){
        return msg;
    }
    module.exports = {getMsg};
```
* messageB.js
```javascript
    const msg = 'another msgB';
    function getMsg() {
        return msg;
    }
    module.exports = {getMsg}; // 导出的时候，常用导出一个对象
                            // module.exports = getMsg 也可以直接导出一个函数
```

* index.js 文件里面
    * 在使用的文件里面，做导入操作
```javascript
//  const {getMsg getMsgA} 解构赋值 导出了getMsg的函数
// 如果用这种方法导入，const getMsgA
    const {getMsg:getMsgA} = require('./messageA');
    const {getMsg:getMsgB} = require('./messageB');
    getMsgA();
    getMsgB();
    console.log(__dirname); //C:\Users\wegu\Desktop\workspace
    console.log(__filename); // C:\Users\wegu\Desktop\workspace\index.js
```

### Server
* 导入三个模块，http - 构建server 启动server，做端口监听
* file system fs对本地文件系统，进行文件读取操作的；
* path 控制文件路径的 - 拼接文件路径
* 之后的开发是根据一个框架，做server端的开发
* 返回的页面 -> server-side rendering
* 返回数据，让前端做拼接 -> client-side rendering
```javascript
    const http = require('http'); // 
    const fs = require('fs');
    const path = require('path');
    // 导入两个html页面
    const homePage = fs.readFileSync(path.join(__dirname,'home.html'));
    const otherPage = fs.readFileSync(path.join(__dirname,'other.html'));
    // create server 传入一个回调函数，->相当于一个事件监听； 当有请求访问到我们的server的时候，触发这个回调函数
    //这个回调函数，监听不同的路径，如果是/根路，返回home page
    const server = http.createServer((req,res) =>{
        console.log(req.url, req.headers, req.method);
        
        if(req.url === '/'){
            res.write(homePage);
            res.end(); // 请求完毕
            return; // return 是停止当前func的运行
        }
        ////这个回调函数，监听不同的路径，如果不是/根路，返回other page
        if(req.url === '/other'){
            res.write(otherPage);
            res.end();
            return;
        }
    });
    // 监听不同的端口
    server.listen(8080);
```

