let的hoisting，不让在声明之前使用，所以会报错
```javascript 
   console.log(fruit);
   let fruit = 'apple';
```


#### function expression 
* 在声明之前不可以调用 
 ```javascript
 const foo = function(){}
  ```
#### function declaration
  * function declaration 会直接提升变量到最上面，在声明之前可以调用
    ```javascript
    function foo(){}
    ```
3. 

* SetTimeout 是一个异步函数 
* for loop 里面的var i 是一个变量，（因为需要等1s之后再执行console.log的操作）循环到最后，i的值是4， arr[4] 是undefined 
* output： Index: 4, element: undefined
```javascript 
  var arr = [10,12,13,14]
  for (var i = 0; i < arr.length; i++){
    setTimeout(function(){
        console.log(`Index: ${i}, element: ${arr[i]}`)
    },1000)
  }
```
* For loop  里面的 Let 变量，在每一次循环的时候，都会生成一个i，并且不会销毁
* output will be  
    * Index: 0, element: 10
    * Index: 1, element: 12
    * Index: 2, element: 13
    * Index: 3, element: 14
```javascript
var arr = [10,12,13,14]
  for (let i = 0; i < arr.length; i++){
    setTimeout(function(){
        console.log(`Index: ${i}, element: ${arr[i]}`)
    },1000)
  }
```

###  Templating String
* also named, template literal, string interpolation 
```javascript 
    const name = 'lisa'
    const hobbit = 'reading'
    //es5
    console.log('My name is ' + name + ', and I like ' + hobbit)
    // es6
    console.log(`My name is ${name}, and I like ${hobbit}`)
```
### Spread operator
* 展开字符串
* 创建一个新的array，需要用到之前的array的值
```javascript 
const array = [1,2]
const newArray = [...array,3,4];
console.log(newArray) //[1, 2, 3, 4]
```
```javascript 
const fruit ={name:'apple',color:'green'};
let newFruit ={...fruit, color:'red'};
// 前面展开，会被后面的color 赋值 覆盖
console.log(newFruit); // {name: 'apple', color: 'red'}
newFruit = {color:'red',...fruit};
// 后面展开要覆盖前面的值,但是顺序会变化
console.log(newFruit);  //{color: 'green', name: 'apple'}
```

### Destructuring
* 解构赋值，右边是被解构的对象，左边的解构要和右边的一致;
* 把原本的解构拆解开，获取里面的值
* Object destructing extracts property from object and assigns it to variable. One way would be using the dot notion
```javascript 
    const fruit = {name:'apple',color:'red'};
    const name = fruit.name; // apple
    const color = fruit.color; // red
```
* with the new syntx, we don't need to repeatly refer to the fruit object
```javascript  
    const fruit = {name: 'apple', color:'red'};
    //解构等号右边的值，左侧的解构要和fruit的一致；顺序无所谓
    const {name, color} = fruit;
    console.log(name);// apple
    console.log(color); // red
    // object keys
```
 * we can also rename the variable
```javascript 
    const fruit = {name: 'apple', color:'red'};
    // 重命名变量
    const {name:fruitName, color: fruitColor} = fruit;
    console.log(fruitName); // apple
    console.log(fruitColor); // red
```
* or desctructing an array
```javascript 
    const fruits = [
        {name:'apple',color:'red'},
        {name:'pear', color:'green'}
    ];
    const [apple, pear] = fruits;
    console.log(apple);  //{name: 'apple', color: 'red'}
    console.log(pear);   // {name: 'pear', color: 'green'}
    // 解构 左侧的数据类型要和右侧完全一直，前面是[] 里面包含的是{}
    const [{color.appleColor},{color:pearColor}] = fruit;
    console.log(appleColor)；
    console.log(pearColor)；
```
* more complated use cases
```javascript
  const [foo,[bar],baz] = [1,[2],3];
  console.log(foo);
  console.log(bar);
  console.log(baz);
```
* 前面两个占位符，这样解构一致，可以获取到third的值
```javascript 
  const [,,third] = ['foo','bar','baz'];
  console.log(third); // baz
```
* rest must be the last element
```javascript 
  const [head, ...tail] = [1,2,3,4];
  console.log(head); //1
  console.log(tail); // [2, 3, 4]
```
* 解构的时候，可以赋一个默认值
```javascript 
  const [missing = true] = [];
  console.log(missing); // true
```

```javascript 
  const fruit = {name:'apple', price:12, color:'green'}
  const {name, ...rest} = fruit;
  console.log(name); // apple
  console.log(rest); //{price: 12, color: 'green'}
```
## Shallow copy & Deep copy
* shallow copy / deep copy
* shallow copy
  * 浅拷贝可能会污染之前的数据，拷贝了reference
* Deep copy
  * 对所有的层级数据做一次浅拷贝，把值拷贝进来
  * 会涉及 算法的操作，递归等
  * lodash 第三方成熟的libraries 来实现深 copy / small firm. 
```javascript 
  const fruit = {name:'apple', price:12, color:'green', location:{city:'brisbane'}}
  // shallow copy,浅copy 拷贝的是 value of name, price 和 location 的reference 
  const newFruit = {...fruit};
  newFruit.location.city = 'sydney'
  //因为是浅拷贝，loaction是reference，所以改变newFruit的location的city，也会改变 fruit里面loction的city
  // fruit.loction.city => sydney
  console.log(fruit.location.city); // sydney
```

## Default parameters 
* 默认值
```javascript 
  function sum(a =1, b =1){
    return a + b;
  }
  console.log(sum()); //1
  console.log(sum(undefined, 2)); // 3
  console.log(sum(3,4)); // 7
``` 

## Arrow function
```javascript
  const add = function (x,y){
    return x + y;
  }

  const add = (x,y) => {
    return x + y;
  }
  // equals
  const add = (x,y) => x + y;
```

```javascript
  const add = function (x,y){
    return x + y;
  }

  const add = (x,y) => {
    return {sum: x + y};
    //返回一个object
  }
  // equals
  const add = (x,y) => ({sum:x + y});
  // 返回的值是object的时候，{} 与函数本身符号冲突，加上（） 来做区分
```

## Callback
*  当我们把一个函数A，传给另外一个函数B的时候，被传入的A就是回调函数；
* Explain in a simple way, pass the function as a parameter and when some event happened (addEventListener), execute this function. Frequently used for async or sequential purpose. 
* why？ 
  * 碰到异步的情况， setTimeout / addEventListener，  事件触发的时候，才会执特定的函数
  * 或者保证代码执行的顺序。 A函数先执行，传给A的B函数再执行
* 实际开发使用场景
  * 导入导出，导入到一个函数里面，然后再调用导入的函数； 做调用的时候，sum 模块依赖于 logger 模块。 这样就绑定在一起了。 耦合- 

```javascript
  function logger(param){
    console.log(param);
  }
  function sum(x,y,callback){
  setTimeout(function (){ // setTimeout 模拟 sum需要1s时间才能执行完
    const total = x + y;
    callback(total);
  },1000);
  }
  sum(1,2,logger);

````
### Callback with arrow function
```javascript
  setTimeout( function(){
    console.log('normal function');
  },1000);

  setTimeout(() => {
    console.log(`arrow function`);
  } ,1000);
````
## Closure
* 当我们想要访问一个变量，但是该变量在该（当前）作用域下不存在，所以需要查找上级作用域，是否存在的时候, 涉及到这种跨域操作的情况，称为闭包； 
* Closure are everywhere in JS. A closure is when a function has access to its lexical scope even when it is called outside of it. Closures are created every time a function is created, at function creation time. 
* A few complex, but common closure cases: 
    * 闭包的形成，在我们写出代码的时候就形成了。 非运行之后
    * lexical scope: 词法作用域，foo在写下的时候，就决定了会去取全局变量 number = 1;
    * 是在写下时候的变量去获取，书写上级作用域，而不是执行时去寻找，执行上级作用域（不是执行上级作用域）；

1. a function was passed to another function as param
```javascript
 // we normally don't write this code 
 const number =1; // 这里不定义，会报错，变量未声明 -Uncaught ReferenceError: number is not defined
  function foo(){
    console.log(number); // 我们在foo这个fun里面找number，需要向上级作用域查找 number =1;
  }
  function bar(fn){
    const number = 2;
    fn(); // 这里调用的? 为啥不去取 bar里面的number = 2 ！ 因为函数foo声明（书写的）的时候，上级作用域就是指number =1这里；
  }
  bar(foo); //1
```
#### 如何定义全局变量
 * 开一个单独的文件，文件里面列出来全局变量，全局变量会和环境变量（程序运行的环境） 混合在一起。
 * 有时候会从环境变量读取出来，作为全局变量 
 * 提取出来，单独放一个文件里面
2. a function was returned by another function 
```javascript
function foo(){
  const number = 1;
  return () => {
    console.log(number);
  };
}
const number = 100;
foo()(); // 


````
we can use this technique to hide some data